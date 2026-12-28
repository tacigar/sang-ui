# sang

A component library for [Blood](https://github.com/anomalyco/blood) desktop apps, in the spirit of MUI. It is built
on Blood's official `ui` package, which does the layout, text, input, accessibility and animation. Unofficial, and at an
early experimental stage.

| | |
|---|---|
| ![Buttons](docs/buttons.png) | ![Inputs](docs/inputs.png) |
| ![Data, dark with a teal accent](docs/data-dark.png) | ![Feedback, dark](docs/feedback-dark.png) |

`ui.kit`, the official set of controls, has two fixed themes. `sang` adds:

- **Your own theme.** Choose the palette, corner radius and font scale. Hover, pressed, soft and text colours are worked
  out from one colour per tone, and text keeps a contrast of at least 4.5:1 whatever colour you choose.
- **The same options everywhere.** `variant`, `tone`, `size` and `disabled` mean the same on every component that has
  them, and you only write the ones you change.
- **More components**, such as steppers, pagination, breadcrumbs, tables, form fields with errors, and an app bar.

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
| `input` | `text_field`, `select`, `checkbox`, `radio`, `radio_group`, `switch`, `slider` |
| `surface` | `paper`, `card`, `app_bar`, `accordion`, `divider` |
| `navigation` | `tabs`, `breadcrumbs`, `pagination`, `stepper`, `nav_item` |
| `data` | `chip`, `chip_action`, `badge`, `avatar`, `table` |
| `feedback` | `alert`, `dialog`, `dialog_actions`, `snackbar`, `linear_progress`, `circular_progress`, `skeleton` |

## Known gaps

- Icon names are SF Symbols, which only macOS has. Other systems need a mapping.
- An empty text field shows its label as the hint. `ui` has one string for both, so there is no separate placeholder.
- An open `select` closes with Escape or its trigger, not with a click elsewhere, and has no arrow keys yet.
- `table` draws every row and holds only text. Use pages for long data.
- If you pass a component's `body` on through a second closure that also uses the theme, the borrow checker may refuse it
  (`view_escapes`). `card` in `surface.blood` shows the way around.
