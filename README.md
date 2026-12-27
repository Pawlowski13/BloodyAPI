# BloodyAPI (`bloody`)

A small, Sinatra-style HTTP API library for **Blood** (`anomalyco/blood`), built on `pkg/http`.

```text
HTTP Request ---> App Router ---> Context (ctx) ---> Your Handler ---> Response
```

## Start Here

| Who you are | Read this |
|---|---|
| **New to Blood or BloodyAPI** | [docs/GUIDE.md](docs/GUIDE.md) — step-by-step tutorial with request/response examples |
| **Want a runnable server** | [examples/demo.blood](examples/demo.blood) — full working API (`blood run bloody.example.main`) |
| **AI agent or contributor** | [AGENTS.md](AGENTS.md) — architecture diagram, exact API tables, and compiler invariants |

## Install

```sh
blood pkg add github:Pawlowski13/BloodyAPI@v0.1.0
blood pkg lock
```

## Smallest Working API

```blood
namespace myapi

pub fn main() fails { std.sys.IoError, http.RouteConflict } {
    provide { std.sys.Host } {
        let app = bloody.App.new()

        app.get("/hello/:name", { ctx =>
            let name = ctx.param("name") ?? "world"
            bloody.text("Hello, $name!")
        })?

        bloody.serve(move app, 8080)?
    }
}
```

```text
GET /hello/ada   -->   200 OK   "Hello, ada!"
GET /missing     -->   404 Not Found
```

## Quick Reference

| Task | How | Details |
|---|---|---|
| Define routes | `app.get("/users/:id", { ctx => ... })?` (`.post`, `.put`, `.patch`, `.delete`, `.scope`) | [GUIDE: Routes & Scopes](docs/GUIDE.md#step-2-url-parameters) |
| Read request | `ctx.param("id")`, `ctx.query_u64("page")`, `ctx.header(...)`, `ctx.json<T>()?` | [GUIDE: Requests](docs/GUIDE.md#step-3-query-strings) |
| Send response | `bloody.text`, `html`, `json`, `bytes`, `redirect`, `halt` | [GUIDE: Responses](docs/GUIDE.md#step-8-all-6-response-helpers) |
| Test in memory | `let srv = app.compile()?` then `srv.get("/hello/ada")` | [GUIDE: Testing](docs/GUIDE.md#step-9-testing-without-a-server) |

## Project Layout

| File | Role |
|---|---|
| [app.blood](app.blood) | `App`, route verbs, `scope`, `CompiledApp`, `App.Layer`, `serve` |
| [context.blood](context.blood) | `Context` — path params, query strings, headers, cookies, body |
| [response.blood](response.blood) | 6 response helpers (`text`, `html`, `json`, `bytes`, `redirect`, `halt`) |
| [pattern.blood](pattern.blood) | Translates `:id` and `*` into `pkg/http` router patterns + `decode_percent` |

## Commands

```sh
blood check                    # typecheck & ownership check
blood test --engine vm         # run tests without Clang
blood test                     # run all tests natively (requires Clang 16+)
blood lint                     # soundness & style lints
blood run bloody.example.main  # start the example server on :8080
```
