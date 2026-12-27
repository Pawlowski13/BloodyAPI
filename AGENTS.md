# BloodyAPI (`bloody`) — Agent & Maintainer Instructions

BloodyAPI is a **Blood (`anomalyco/blood` v0.0.25)** library package (`name: "bloody"`) providing a Sinatra-style HTTP API layer over `pkg/http`.

Run `blood guide` for Blood language laws, `blood guide std` for stdlib signatures, and `blood guide list` for all topics.

---

## Verification Commands

```sh
blood check                  # typecheck + ownership/borrow check (auto-syncs disk)
blood test --engine vm       # runs all pure & CompiledApp tests without Clang
blood test                   # runs all tests natively including http.call (requires Clang 16+)
blood lint                   # soundness & style lints
```

> **VM test note:** `bloody_tests.blood` has 1 native-only test (`App.Layer integrates with pkg/http http.call (native)`) expected to report `refused: host effects require native execution` under `--engine vm`. All other tests must pass in `--engine vm`.

---

## Architecture & Data Flow

BloodyAPI has **two dispatch paths** that share the exact same header parser (`parse_headers`), `Context` builder (`context_from_parts`), and route/error dispatch (`invoke_route`, `dispatch_not_found`, `dispatch_wrong_method`):

```text
  Path A: Live Server / pkg/http (native)
  ---------------------------------------
  http.serve / http.call
        |
        v
  bloody.App.Layer : http.App
    |-- routes(mut b)  -> App.register_routes -> http.RouterBuilder
    `-- handle(mut req)-> App.handle_request  -> context_from_request
                                                  |-- parse_headers
                                                  `-- context_from_parts
                                                -> invoke_route / dispatch_{not_found,wrong_method}

  Path B: Fast In-Memory Testing (VM-safe + native, zero sockets)
  ---------------------------------------------------------------
  App.compile() -> CompiledApp { router: http.Router, app: App }
        |
        v
  CompiledApp.call(method, target, headers, body)
    |-- router.match_target_bytes(method, target, mut spans)
    |-- parse_headers + extract_matched_params -> context_from_parts
    `-- invoke_route / dispatch_{not_found,wrong_method}
```

---

## Repository Map

| File | Responsibility |
|---|---|
| `package.blood` / `package.lock` | Package manifest (`name: "bloody"`, `toolchain: "0.0.25"`), `http` dep + transitive capability grants |
| `blood-lint.json` | Lint configuration (`lexicon: true`, allows `unwired_export` for library exports) |
| `CLAUDE.md` | Auto-load pointer (`@AGENTS.md`) for Claude Code and compatible tools |
| `.github/workflows/ci.yml` | GitHub Actions CI running `blood check`, `blood lint`, native `blood test`, and example `blood build` |
| `app.blood` | `App`, verb builders, `scope`, fallback hooks, shared dispatch, `App.Layer`, `CompiledApp`, `serve`/`serve_with` |
| `context.blood` | `Context` struct, `parse_headers`, `context_from_parts`, `context_from_request`, param/query/header/cookie/body extractors |
| `response.blood` | 6 response helpers (`text`, `html`, `json`, `bytes`, `redirect`, `halt`) |
| `pattern.blood` | `priv` pattern compiler (`:id` -> `{id}`, `*` -> `*splat`, `join_pattern`) + `pub fn decode_percent` |
| `examples/demo.blood` | Runnable demo (`blood run bloody.example.main`) in `namespace bloody.example` |
| `bloody_tests.blood` | Full unit & integration test suite |
| `docs/GUIDE.md` | Beginner step-by-step tutorial |

---

## Exact Public API Reference (`namespace bloody`)

### `App` & Server

| Symbol | Exact Signature |
|---|---|
| `App.new` | `() -> App` |
| `App.len` | `(app: App) -> u64` |
| `App.route` | `(mut app: App, method: http.Method, pattern: str, handler: fn(Context) -> http.Response) fails { http.RouteConflict }` |
| `App.get` | `(mut app: App, pattern: str, handler: fn(Context) -> http.Response) fails { http.RouteConflict }` |
| `App.post` | `(mut app: App, pattern: str, handler: fn(Context) -> http.Response) fails { http.RouteConflict }` |
| `App.put` | `(mut app: App, pattern: str, handler: fn(Context) -> http.Response) fails { http.RouteConflict }` |
| `App.patch` | `(mut app: App, pattern: str, handler: fn(Context) -> http.Response) fails { http.RouteConflict }` |
| `App.delete` | `(mut app: App, pattern: str, handler: fn(Context) -> http.Response) fails { http.RouteConflict }` |
| `App.head` | `(mut app: App, pattern: str, handler: fn(Context) -> http.Response) fails { http.RouteConflict }` |
| `App.options` | `(mut app: App, pattern: str, handler: fn(Context) -> http.Response) fails { http.RouteConflict }` |
| `App.scope` | `(mut app: App, prefix: str, configure: (mut App) -> () fails E) fails { http.RouteConflict, E }` |
| `App.not_found` | `(mut app: App, handler: fn(Context) -> http.Response)` |
| `App.method_not_allowed` | `(mut app: App, handler: fn(Context, str) -> http.Response)` |
| `App.compile` | `(move app: App) -> CompiledApp fails { http.RouteConflict }` |
| `App.call` | `(app: App, method: http.Method, target: str, headers: str = "", body: str = "") -> http.Response` |
| `App.Layer` | `pub layer App.Layer(move app: App): http.App` |
| `serve` | `(move app: App, port: u16) needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { std.sys.IoError, http.RouteConflict }` |
| `serve_with` | `(move app: App, port: u16, options: http.ServeOptions, on_tick: u64 -> http.TickAction) needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { std.sys.IoError, http.RouteConflict }` |

### `CompiledApp` (In-Memory Test Runner)

| Symbol | Exact Signature |
|---|---|
| `CompiledApp.call` | `(compiled: CompiledApp, method: http.Method, target: str, headers: str = "", body: str = "") -> http.Response` |
| `CompiledApp.get` | `(compiled: CompiledApp, target: str, headers: str = "") -> http.Response` |
| `CompiledApp.post` | `(compiled: CompiledApp, target: str, body: str = "", headers: str = "") -> http.Response` |
| `CompiledApp.put` | `(compiled: CompiledApp, target: str, body: str = "", headers: str = "") -> http.Response` |
| `CompiledApp.patch` | `(compiled: CompiledApp, target: str, body: str = "", headers: str = "") -> http.Response` |
| `CompiledApp.delete` | `(compiled: CompiledApp, target: str, headers: str = "") -> http.Response` |

### `Context`

Public fields: `method: http.Method`, `path: str`, `pattern: str`, `raw_query: str`.

| Group | Symbol | Exact Signature |
|---|---|---|
| Path params | `Context.param` | `(ctx: Context, name: str) -> Option<str>` (percent-decoded) |
| Path params | `Context.raw_param` | `(ctx: Context, name: str) -> Option<str>` |
| Path params | `Context.splat` | `(ctx: Context) -> Option<str>` (alias for `param("splat")`) |
| Path params | `Context.param_u64` | `(ctx: Context, name: str) -> Option<u64>` |
| Path params | `Context.param_i64` | `(ctx: Context, name: str) -> Option<i64>` |
| Path params | `Context.param_bool` | `(ctx: Context, name: str) -> Option<bool>` |
| Path params | `Context.params` | `(ctx: Context) -> Map<str, str>` |
| Query string | `Context.query` | `(ctx: Context, name: str) -> Option<str>` (form-decoded, `+` -> space) |
| Query string | `Context.query_all` | `(ctx: Context, name: str) -> Vec<str>` |
| Query string | `Context.query_u64` | `(ctx: Context, name: str) -> Option<u64>` |
| Query string | `Context.query_i64` | `(ctx: Context, name: str) -> Option<i64>` |
| Query string | `Context.query_bool` | `(ctx: Context, name: str) -> Option<bool>` |
| Query string | `Context.queries` | `(ctx: Context) -> Vec<(str, str)>` |
| Unified | `Context.get` | `(ctx: Context, name: str) -> Option<str>` (path param first, then query) |
| Headers/auth | `Context.header` | `(ctx: Context, name: str) -> Option<str>` (ASCII case-insensitive) |
| Headers/auth | `Context.bearer` | `(ctx: Context) -> Option<str>` |
| Headers/auth | `Context.cookie` | `(ctx: Context, name: str) -> Option<str>` |
| Body | `Context.body_bytes` | `(ctx: Context) -> [u8] from { ctx }` |
| Body | `Context.body_text` | `(ctx: Context) -> Option<str>` |
| Body | `Context.form` | `(ctx: Context) -> Vec<(str, str)>` |
| Body | `Context.json<T: std.Json>` | `(ctx: Context) -> T fails { std.json.Bad }` |

### Responses & Utilities

| Symbol | Exact Signature |
|---|---|
| `text` | `(body: str, code: u16 = 200) -> http.Response` |
| `html` | `(body: str, code: u16 = 200) -> http.Response` |
| `json<T: std.Json>` | `(value: T, code: u16 = 200) -> http.Response` |
| `bytes` | `(move data: Vec<u8>, content_type: str, code: u16 = 200) -> http.Response` |
| `redirect` | `(location: str, code: u16 = 302) -> http.Response` |
| `halt` | `(code: u16, message: str = "") -> http.Response` |
| `decode_percent` | `(raw: str) -> str` |

---

## Critical Invariants (Do / Don't)

| Do | Don't | Why |
|---|---|---|
| Write `fn(Context) -> http.Response` directly | Write `type Handler = fn(...)` or add `from {}` on `fn(...)` | `type` in Blood is only for `where` refinements; `fn(...)` pointers don't support `from {}` or variable capture |
| Return `handler(ctx).clone()` in internal dispatch | Return `handler(ctx)` directly | Prevents `view_escapes` so user handlers don't need `move ctx` |
| Mark cross-file internals as plain `priv fn foo(...)` | Use `priv fn Type.foo(...)` for sibling-file helpers | Private companion methods are **file-private** in Blood |
| Mark every item/field explicitly `pub` or `priv` | Leave new items/fields bare | Matches Blood's visibility rules |
| Clone `s[a..b].clone()` when returning or pushing to `Vec` | Return/store raw `s[a..b]` | `s[a..b]` borrows `s` and propagates views across functions (`view_escapes` / `call_aliases`) |
| Hoist `let next = ...` before `std.mem.replace(mut app.x, move next)` | Read `app.x` inside the same call mutating `app.x` | Avoids `call_aliases` borrow conflicts |
| Return `Option` or `fails` on malformed HTTP data | Trap / index out of bounds / blind unwrap | A runtime trap exits the entire HTTP server process with code `101` |
| Keep `CompiledApp.call` using `Router.match_target_bytes` | Call `http.next_request` or `http.call` inside `CompiledApp.call` | Keeps in-memory tests working under `blood test --engine vm` without Clang |
| Use `for ... { break true } else { false }` and `expr ?? ""` | Manual bool flag loops or `catch { E { .. } => "" }` | Prevents `manual_for_else` and `empty_catch_swallow` lint warnings |
| Use `let x = ...`, `//` / `///` comments, no trailing `;` | Write `let mut`, `/* */` comments, or trailing `;` | Rejected by Blood parser |

---

## Common Modification Recipes

- **Adding a `Context` extractor:** Add `pub fn Context.<name>` in `context.blood`, reuse `parse_u64_opt`/`parse_i64_opt`/`parse_bool_opt` for typed parsing, never trap on bad UTF-8 or numbers, and add a VM test in `bloody_tests.blood`.
- **Adding a route helper on `App`:** Delegate to `app.route(method, pattern, handler)?` in `app.blood`, keep `fails { http.RouteConflict }`, and test via `CompiledApp`.
- **When to recommend `@derive(http.Api)` instead of `bloody`:** If a user needs per-handler injected Blood services (`needs { Db, Clock }`) or generated typed HTTP clients, recommend `pkg/http`'s `@derive(http.Api)` (or a custom `http.App` layer).
