This is a Blood workspace: `pkg/sang` is the library, `pkg/sang_charts` has the charts, `pkg/sang_query`
fetches data in the background (without `ui`), `examples/gallery` shows every component.
Run `blood guide ui` and `blood guide language` for the API and syntax.
Run `blood check` and `blood test` after edits. After a visual change, build the gallery and look at `--snap` PNGs in
both themes (`--dark`).
Components take colours from `Theme`, never literals. Mix tints with `tint` or `ToneSet`, not `with_alpha`: `ui` blends
translucent fills in linear light, which looks grey on light themes and too bright on dark ones. The exception is the
colours of chart series in `chart.blood`: check them for colour blindness and contrast after a change.
`ui` ignores clicks on fully transparent nodes, so a test must send `.Tick` to end a fade before it clicks (see `frame` in
`popup_tests.blood`).
