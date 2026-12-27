<div align="center">
  <img src="assets/banner.svg" alt="BloodyAPI — A Sinatra-style HTTP API library for Blood" width="100%" />

  <p>
    <a href="https://github.com/Pawlowski13/BloodyAPI/actions/workflows/ci.yml">
      <img src="https://github.com/Pawlowski13/BloodyAPI/actions/workflows/ci.yml/badge.svg" alt="CI" />
    </a>
    <a href="https://github.com/Pawlowski13/BloodyAPI/releases/tag/v0.2.0">
      <img src="https://img.shields.io/badge/release-v0.2.0-crimson?style=flat" alt="Release v0.2.0" />
    </a>
    <a href="https://github.com/anomalyco/blood">
      <img src="https://img.shields.io/badge/Blood-v0.0.25-8B001E?style=flat" alt="Blood v0.0.25" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/license-MIT-blue?style=flat" alt="MIT License" />
    </a>
  </p>

  <p>
    <strong>BloodyAPI</strong> (<code>bloody</code>) — a small, Sinatra-style HTTP API library for
    <a href="https://github.com/anomalyco/blood">Blood</a>, built on <code>pkg/http</code>.
  </p>
</div>

```text
HTTP Request -> Router -> before hooks -> Handler (+ optional mut state) -> after hooks -> Response
```

## Start Here

| Who you are | Read this |
|---|---|
| **New to Blood or BloodyAPI** | [docs/GUIDE.md](docs/GUIDE.md) — step-by-step tutorial with request/response examples |
| **Stateless example server** | [examples/demo.blood](examples/demo.blood) — basic routing, JSON, scopes (`blood run bloody.example.main`) |
| **Stateful CRUD example** | [examples/todos.blood](examples/todos.blood) — full Todo API with `StateApp`, `before`/`after`, and CORS (`blood run bloody.todos.main`) |
| **AI agent or contributor** | [AGENTS.md](AGENTS.md) — architecture diagram, exact API tables, and compiler invariants |

## Install

```sh
blood pkg add github:Pawlowski13/BloodyAPI@v0.2.0
blood pkg lock
```

## Smallest Working API

```blood
namespace myapi

pub fn main() fails { std.sys.IoError, http.RouteConflict } {
    provide { std.sys.Host } {
        let app = bloody.App.new()
        app.use_cors()

        app.get("/hello/:name", { ctx =>
            let name = ctx.param("name") ?? "world"
            bloody.text("Hello, $name!")
        })?

        bloody.serve(move app, 8080)?
    }
}
```

```text
GET /hello/ada   -->   200 OK   "Hello, ada!"  (with Access-Control-Allow-Origin: *)
GET /missing     -->   404 Not Found
```

## Quick Reference

| Task | How | Details |
|---|---|---|
| Define routes | `app.get("/users/:id", { ctx => ... })?` (`.post`, `.put`, `.patch`, `.delete`, `.scope`) | [GUIDE: URL Parameters](docs/GUIDE.md#step-2-url-parameters) |
| Read request | `ctx.param("id")`, `ctx.query_u64("page")`, `ctx.header(...)`, `ctx.json<T>()?` | [GUIDE: Query Strings](docs/GUIDE.md#step-3-query-strings) |
| Send response | `bloody.text`, `html`, `json`, `bytes`, `redirect`, `halt` | [GUIDE: Responses](docs/GUIDE.md#step-8-all-6-response-helpers) |
| Middleware & CORS | `app.before(...)`, `app.after(...)`, `app.use_cors()` (all scope-aware) | [GUIDE: Middleware](docs/GUIDE.md#step-9-middleware-and-cors) |
| Shared mutable state | `let app = bloody.StateApp.new<Store>()` + `bloody.serve_state(move app, init, 8080)?` | [GUIDE: Shared State](docs/GUIDE.md#step-10-shared-mutable-state) |
| Test in memory | `let srv = app.compile()?` (or `app.compile(init)?`) then `srv.get("/hello/ada")` | [GUIDE: Testing](docs/GUIDE.md#step-11-testing-without-a-server) |

## Project Layout

| File | Role |
|---|---|
| [app.blood](app.blood) | Stateless `App`, route verbs, `scope`, `before`/`after`/`use_cors`, `CompiledApp`, `App.Layer`, `serve` |
| [state.blood](state.blood) | Stateful `StateApp<S>`, `CompiledStateApp<S>` (`http.Handler`), `serve_state`/`serve_state_with` |
| [middleware.blood](middleware.blood) | Scope prefix matching (`path_matches_prefix`) and built-in CORS hooks |
| [context.blood](context.blood) | `Context` — path params, query strings, headers, cookies, body |
| [response.blood](response.blood) | 6 response helpers (`text`, `html`, `json`, `bytes`, `redirect`, `halt`) |
| [pattern.blood](pattern.blood) | Translates `:id` and `*` into `pkg/http` router patterns + `decode_percent` |
| [assets/logo.svg](assets/logo.svg) / [assets/banner.svg](assets/banner.svg) | Vector emblem and README hero banner |

## Commands

```sh
blood check                    # typecheck & ownership check
blood test --engine vm         # run tests without Clang
blood test                     # run all tests natively (requires Clang 16+)
blood lint                     # soundness & naming lints
blood run bloody.example.main  # start the stateless demo server on :8080
blood run bloody.todos.main    # start the stateful CRUD Todo server on :8080
```
