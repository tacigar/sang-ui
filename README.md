# sang

A component library for [Blood](https://github.com/anomalyco/blood) desktop apps, in the spirit of MUI. It is built
on Blood's official `ui` package, which does the layout, text, input, accessibility and animation. Unofficial, and at an
early experimental stage.

| | |
|---|---|
| ![Buttons](docs/buttons.png) | ![Inputs](docs/inputs.png) |
| ![Pickers](docs/pickers.png) | ![Overlays, dark](docs/overlays-dark.png) |
| ![Data, dark with a teal accent](docs/data-dark.png) | ![Feedback, dark](docs/feedback-dark.png) |
| ![A grid of 10,000 rows](docs/grid.png) | ![The same grid filtered and sorted, dark](docs/grid-dark.png) |
| ![Charts](docs/charts.png) | ![Charts, dark](docs/charts-dark.png) |

`ui.kit`, the official set of controls, has two fixed themes. `sang` adds:

- **Your own theme.** Choose the palette, corner radius and font scale. Hover, pressed, soft and text colours are worked
  out from one colour per tone, and text keeps a contrast of at least 4.5:1 whatever colour you choose.
- **The same options everywhere.** `variant`, `tone`, `size` and `disabled` mean the same on every component that has
  them, and you only write the ones you change.
- **More components**, such as date and time fields, autocomplete, steppers, pagination, breadcrumbs, tables, form fields with
  errors, and an app bar.

## Try it

Needs Blood 0.0.25. Developed on macOS; Linux and Windows are untested.

```sh
blood run gallery.main     # every component, with a theme switch
blood test
blood build gallery.main -o build/gallery
./build/gallery --snap out.png --page 1 --dark    # a page as a PNG, without a window
```

## Use it

```blood
fn draw(s: State, mut v: ui.View<Msg>) {
    let t = sang.Theme.light().with_primary(ui.Color.from_rgb(0x0f766e, 1.0)).with_radius(10.0)
    sang.card(mut v, t, "profile", "Profile", "Visible to your team", .{ elevation: .Raised }) { mut v =>
        sang.text_field(mut v, t, "name", "Name", s.name, |move x| .Name(move x), required: true)
        sang.switch(mut v, t, "news", "Send me news", s.news, .News)
        sang.button(mut v, t, "save", "Save", .Save, start_icon: "checkmark", loading: s.saving)
    }
}
```

The view and the theme come first, then the key, the content and the message. Options come last. Your app owns all state,
as in `ui`: a component draws the value it is given and sends a message.

## Components

| File | Components |
|---|---|
| `theme` | `Theme`, `text` |
| `button` | `button`, `icon_button` |
| `input` | `text_field`, `select`, `multi_select`, `checkbox`, `radio`, `radio_group`, `switch`, `slider` |
| `area` | `text_area`, with its state `TextArea` |
| `code` | `code_area`, with its state `CodeArea`: line numbers, indentation, and colours for YAML and Lua |
| `number` | `number_field`, with its limits `NumberRange` |
| `date` | `date_field`, `calendar` |
| `time` | `time_field`, `clock` |
| `dial` | `dial`, the clock face of `time_field` with `face: .Dial` |
| `popup` | `menu`, `autocomplete`, `toggle_group`, `tooltip`, `drawer` |
| `picks` | `multi_autocomplete`, with its state `Picks` |
| `surface` | `paper`, `card`, `app_bar`, `accordion`, `divider` |
| `navigation` | `tabs`, `breadcrumbs`, `pagination`, `stepper`, `nav_item` |
| `data` | `chip`, `chip_action`, `badge`, `avatar`, `table`, `data_table` |
| `grid` | `data_grid`, with its state `Grid`: many rows, search, filters, and columns to sort, resize, move, hide, and pin while the others scroll sideways |
| `list` | `list` |
| `tree` | `tree`, `check_tree`, with `tree_check` and `tree_flip` for the checkboxes |
| `feedback` | `alert`, `dialog`, `dialog_actions`, `snackbar`, `linear_progress`, `circular_progress`, `skeleton` |

### Charts

`sang_charts` is a package of its own, so that apps without charts need only `sang`.

| File | Contents |
|---|---|
| `bar` | `bar_chart`, side by side or `stacked` |
| `line` | `line_chart`, `area_chart`, and `sparkline` for a number or a table cell |
| `pie` | `pie_chart` and `donut_chart`, of `Slice`s, with a list of the values and shares |
| `scatter` | `scatter_chart`, of groups of `Points` |
| `chart` | `Series`, `ChartProps`, `series_color` |
| `scale` | `Scale`, the round numbers on an axis |

```blood
let sales = [sang_charts.Series { name: "Online", values: [42.0, 51.0, 48.0] }, sang_charts.Series { name: "Stores", values: [38.0, 35.0, 41.0] }]
sang_charts.bar_chart(mut v, t, "sales", "Sales by channel", ["Q1", "Q2", "Q3"], sales, ui.Size { w: 480.0, h: 240.0 }, s.point, |i| .Point(i), prefix: "$")
```

The pointer, or Tab and the arrow keys, choose a label, and a box shows its values. Your app keeps the choice, here in
`s.point`, an `Option<u64>`. Give the same one to several charts to point at all of them together.

The colours of neighbouring series stay apart for people with colour blindness, in light and dark themes. There are eight:
later series are grey, so put them together as "Other". In a scatter chart, where any two colours can meet, the points also
differ in shape. A value that isn't finite is missing.

### Queries

`sang_query` fetches data in the background and keeps it by key, in the spirit of TanStack Query. It needs neither `sang`
nor `ui`: your app does the fetching. The only permission it asks for is `caps: [.Scheduler]` on its `Dep`.

```blood
@derive(Eq)
pub enum Msg { Open(u64), Poll }
pub struct State { users: sang_query.Queries<u64, str, str> = new_users(), open: u64 = 0 }
fn new_users() -> sang_query.Queries<u64, str, str> { sang_query.Queries.new<u64, str, str>(fresh: std.time.seconds(30)) }

fn on(link: sang_query.Link<u64, str, str>, mut s: State, move msg: Msg, mut cmds: ui.Cmds<Msg>) {
    let now = std.perf.now_ns()
    let more = match msg {
        .Open(id) => { s.open = id; s.users.want(link, id, now) }
        .Poll => s.users.collect(link, now)
    }
    if more { cmds.after(sang_query.POLL, .Poll) }
}

pub fn main() {
    let link = sang_query.Link.new<u64, str, str>()
    provide { std.sys.Host, ui.WindowHost, std.tasks.Tasks = std.tasks.PoolTasks } {
        scope {
            // `load` gives a `std.Result<str, str>`. Fork more workers to fetch more at the same time.
            let worker = fork { link.work({ id => load(id) }) }
            let _ = ui.app.run("Users", 400.0, 300.0, State {}, draw, { mut s, move msg, mut cmds => on(link, mut s, move msg, mut cmds) })
            link.close()
            std.tasks.Task.cancel(move worker)
        }
    }
    link.release()
}
```

When you draw, `s.users.status(id)` is `Idle`, `Loading`, `Ready` or `Failed`, and `s.users.get(id)` has the `data`, the
`error`, and whether it is `fetching`.

- `want` fetches a key unless its data is fresh or on its way. Old data stays in view until the new data arrives.
- A fetch that fails is tried three more times, with longer and longer waits. See `QueryProps`.
- `invalidate` marks a key as old, and `put` sets its data. An answer from before such a change doesn't replace the data.
- `Mutation` sends changes. When its `collect` gives `Saved`, `put` the answer or `invalidate` what it changed.

The "Queries" page of the gallery (`examples/gallery/team.blood`) uses all of it.

For a long `data_grid` whose cells are slow to get, fetch only the rows in sight:

```blood
// In `on`, every 200 ms while the grid is shown:
.Look => if s.loads.want_only(link, s.grid.in_sight(size), now) { cmds.after(sang_query.POLL, .Poll) }

// In `main`, up to 100 rows in one request:
let worker = fork { link.work_many(100, { ids => load_many(ids) }) }
```

`want_only` also gives up on rows that scrolled away before their request was sent. Looking on a timer covers scrolling, sorting,
filtering, a new window size and data that is no longer fresh, all in one place. See the "Live rows" page
(`examples/gallery/machines.blood`). To sort by such a column, fetch it for every row first.

## Known gaps

- Icon names are SF Symbols, which only macOS has. Other systems need a mapping.
- An empty text field shows its label as the hint. `ui` has one string for both, so there is no separate placeholder.
- `text_area` has a fixed width and grows with its text: `ui` doesn't tell a component how wide it is. Line ends in pasted
  text become spaces, because `ui` removes them before a component sees the text. An app that can read the clipboard sets
  `pastes`, and gives the text to `TextArea.paste` when `AreaEdit.Paste` comes. The same goes for `code_area`. Screen readers
  get their name and selection, not all of their text.
- `multi_autocomplete` has a fixed width too. Once it has chips, screen readers get its name as its value, because a name would
  show as a hint. Tab stops on each chip.
- Menus, dropdowns, calendars and tooltips always open downwards, even at the bottom of the window. `ui` doesn't tell a
  component where it is.
- A click outside an open menu, dropdown or calendar closes it only within the same scroll area. A click elsewhere, such
  as on a sidebar, does its own work and leaves it open.
- In an open `multi_select`, the first Tab seems to do nothing: it stops at the invisible layer that takes clicks outside.
- A tooltip shows on hover only, not on keyboard focus, and at once.
- Calendars and clocks are labelled in English, and dates are shown as ISO dates.
- `ui` has no tree role, so screen readers hear a `tree` as buttons that are open or closed, without their level.
- `tree` draws every open entry. Entries can't be dragged or renamed, and have at most one button (`action`).
- `table` and `data_table` draw every row and hold only text. Use `data_grid` for long data.
- `data_grid` needs its size: `ui` doesn't tell it how much room there is, so work it out from `v.width()` and `v.height()`. Its columns share that width until
  one would get narrower than its `min`; then they scroll sideways. Only the columns in sight are drawn, so Tab doesn't reach the titles of the others:
  Left and Right scroll while the rows have the focus. Columns can only be pinned at the left. All rows have the same height, cells can't be edited in place, and the selection goes by row number.
- `ui` tells only `draw` how big the window is. To use `in_sight` in `on`, note the size there, as the "Live rows" page does.
- Charts need their size, as `data_grid` does. Screen readers get the range of each series, or the values of the
  label that is pointed at. They expect to stand on `paper`, such as in a `card`.
- If your own component takes a `body` and calls it inside `v.col(...) { ... }`, the borrow checker may refuse it
  (`view_escapes`). Use `open_col` and `end`, as `card` in `surface.blood` does.
- `sang_query` redraws the window about 60 times a second while it fetches or waits to retry. It keeps every key until the app
  ends, and has no polling on an interval, pages that load more, or undo for failed changes yet.
