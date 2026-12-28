# htmx

[htmx](https://htmx.org) 4 for [Hex](https://hex.sh): its attributes, headers and extensions, with types. A request names a route the server has, a target is a value, and a CSS selector is checked by the compiler, so none of them is a string that can drift from the page.

```rescript
open Html

@deriving(Http.Route)
type route =
  | @Http.Route.get("/") Home
  | @Http.Route.post("/likes") Like

let likes = Shared.make(0)

let count = (n: int): Html.t => span([Attr.id("count")], [text(`${n}`)])

let page = (): Html.t =>
  html(
    [],
    [
      head([], [Htmx.script()]),
      body(
        [],
        [
          count(Shared.get(likes)),
          button(
            [
              Htmx.request(Like),
              Htmx.target(Htmx.Id("count")),
              Htmx.swap(Htmx.OuterHTML),
            ],
            [text("Like")],
          ),
        ],
      ),
    ],
  )

let handle = (_req: Http.request, route: route) =>
  switch route {
  | Home => Ok(Http.html(page()))
  | Like => {
    Shared.update(likes, n => n + 1)
    Ok(Http.html(count(Shared.get(likes))))
  }
  }

pub let main = (_args: array<string>): result<unit, Error.t> => {
  try Http.serve(Http.router()->Http.routes(handle), ~port=8080)
  Ok()
}
```

## Install

```sh
hex add github.com/hex-dot-sh/htmx
```

It needs Hex 0.1.0-pre.2 or newer. Until then `Htmx` is a module of Hex itself, and there is nothing to add.

## What is in it

- **Attributes:** `Htmx.request`, `target`, `swap`, `trigger`, `select`, `sync`, `status`, `confirm`, `vals` and the others give an `Attr.t`, for any element of `Html`. `Htmx.inherited` passes one down to the elements inside, which htmx 4 no longer does by itself.
- **Selectors:** `Htmx.Css` is `Html.Css.Selector`: `Htmx.Closest(Htmx.Css.Li)`, `Htmx.Matches(Htmx.Css.Class("alert"))`.
- **Headers:** `Htmx.Request` reads what htmx says of a request, and `Htmx.Response` tells it what to do with the answer.
- **Extensions**, each a module with its own `script()`: `Sse`, `Multipart`, `Ws`, `Preload`, `HistoryCache`, `Head`, `Targets`, `Download`, `Pending`, `Upsert` and `Live`.
- **Components:** `Htmx.Component` keeps a part of the page as a model, messages and a view, on the server.

`Htmx.script()` loads htmx `4.0.2` from a CDN, with its integrity hash; `Htmx.version` is that number. `hex html-to-hex` turns HTML with `hx-*` attributes into code that uses this package, and `PageTest`, in Hex, follows those attributes in a test without a browser.

[The guide](docs/guide.md) says more on each of them.

## Development

```sh
hex test            # the examples of the documentation, and src/*.test.hex
hex test -release
```

## License

MIT or Apache-2.0, at your choice: see `LICENSE-MIT` and `LICENSE-APACHE`.
