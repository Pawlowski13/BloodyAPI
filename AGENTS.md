# BloodyAPI (`bloody`) — Agent & Maintainer Instructions

BloodyAPI is a **Blood (`anomalyco/blood` v0.0.25)** library package (`name: "bloody"`, `version: "0.3.0"`) providing a Sinatra-style HTTP API layer over `pkg/http` with middleware (`before`/`after`/`use_cors`/`use_cors_with`/`use_security_headers`), cookies/signed sessions, RFC 9457 `problem` JSON, content negotiation, graceful signal serving, and typed mutable shared state (`StateApp<S>`).

Run `blood guide` for Blood language laws, `blood guide std` for stdlib signatures, and `blood guide list` for all topics.

---

## Verification Commands

```sh
blood check                  # typecheck + ownership/borrow check (auto-syncs disk)
blood test --engine vm       # runs all pure, CompiledApp & CompiledStateApp tests without Clang
blood test                   # runs all tests natively including http.call & live TCP (requires Clang 16+)
blood lint                   # soundness & naming lints (must exit 0, 0 findings)
```

> **VM test note:** `bloody_tests.blood` has 2 native-only tests (`App.Layer integrates with pkg/http http.call (native)` and `serve_on answers real TCP HTTP/1.1 requests over loopback (native)`) expected to report `refused: host effects require native execution` under `--engine vm`. All other 20 tests must pass in `--engine vm`, and all 22 tests run natively in GitHub Actions CI.

---

## Architecture & Data Flow

BloodyAPI has **three dispatch paths** sharing `parse_headers`, `context_from_parts`, `path_matches_prefix`, `check_cors_preflight`, `apply_cors_rules`, and the `CORS preflight -> before -> route/fallback -> after -> CORS headers` pipeline:

```text
  Path A: Stateless Live Server / pkg/http (native)
  -------------------------------------------------
  http.serve / http.serve_on / http.serve_on_signals / http.call
        |
        v
  bloody.App.Layer : http.App
    |-- routes(mut b)   -> App.register_routes -> http.RouterBuilder
    `-- handle(mut req) -> App.handle_request  -> context_from_request (parse_headers)
                                               -> run_before -> handler/fallback -> run_after

  Path B: Stateless In-Memory Testing (VM-safe + native, zero sockets)
  --------------------------------------------------------------------
  App.compile() -> CompiledApp { router: http.Router, app: App }
        |
        v
  CompiledApp.call(method, target, headers, body)
    |-- router.match_target_bytes(method, target, mut spans)
    |-- parse_headers + extract_matched_params -> context_from_parts
    `-- run_before -> handler/fallback -> run_after

  Path C: Stateful App (VM-safe tests + live server via `http.Handler`, zero mutexes)
  -----------------------------------------------------------------------------------
  StateApp.compile<S: Storable>(move initial) -> CompiledStateApp<S> { router, app, state }
    |-- CompiledStateApp.call (in-memory tests, mutates `state` in place)
    `-- impl<S: Storable> http.Handler for CompiledStateApp<S> (serve_state / serve_state_on / serve_state_on_signals)
          `-- dispatch_raw -> run_before(mut state) -> handler(mut state) -> run_after(mut state)
                           -> http.write_response (BodyMode.HeadOnly for HEAD)
```

---

## Repository Map

| File | Responsibility |
|---|---|
| `package.blood` / `package.lock` | Package manifest (`name: "bloody"`, `version: "0.3.0"`, `toolchain: "0.0.25"`), `http` dep + transitive grants |
| `blood-lint.json` | Lint configuration (`lexicon: true`, allows `unwired_export` for library exports) |
| `CLAUDE.md` | Auto-load pointer (`@AGENTS.md`) for Claude Code and compatible tools |
| `.github/workflows/ci.yml` | GitHub Actions CI running `blood check`, `blood lint`, native `blood test`, and building both example binaries |
| `app.blood` | Stateless `App`, verb builders, `scope`, middleware, fallback hooks, `App.Layer`, `CompiledApp`, `serve*` |
| `state.blood` | Stateful `StateApp<S: Storable>`, `CompiledStateApp<S>`, `impl http.Handler`, `serve_state*` |
| `middleware.blood` | `CorsOptions`, `path_matches_prefix`, `check_cors_preflight`, `apply_cors_rules`, `cors_preflight`, `cors_headers`, `security_headers` |
| `context.blood` | `Context` struct, `parse_headers`, `context_from_parts`, `context_from_request`, param/query/header/cookie/negotiation/body extractors |
| `response.blood` | `Problem`, response helpers (`text`, `html`, `json`, `problem`, `bytes`, `redirect`, `halt`), cookie helpers (`with_cookie`, `with_signed_cookie`, `clear_cookie`) |
| `pattern.blood` | `priv` pattern compiler (`:id` -> `{id}`, `*` -> `*splat`, `join_pattern`) + `pub fn decode_percent` |
| `examples/demo.blood` | Stateless runnable demo (`blood run bloody.example.main`) in `namespace bloody.example` |
| `examples/todos.blood` | Stateful CRUD Todo server (`blood run bloody.todos.main`) in `namespace bloody.todos` |
| `bloody_tests.blood` | Full unit, integration, and native live TCP test suite (22 tests) |
| `docs/GUIDE.md` | Beginner step-by-step tutorial |

---

## Exact Public API Reference (`namespace bloody`)

### Stateless `App` & Server (`app.blood`, `middleware.blood`)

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
| `App.before` | `(mut app: App, hook: fn(Context) -> Option<http.Response>)` |
| `App.after` | `(mut app: App, hook: fn(Context, move http.Response) -> http.Response)` |
| `App.use_cors` | `(mut app: App)` |
| `App.use_cors_with` | `(mut app: App, options: CorsOptions)` |
| `App.use_security_headers` | `(mut app: App)` |
| `App.not_found` | `(mut app: App, handler: fn(Context) -> http.Response)` |
| `App.method_not_allowed` | `(mut app: App, handler: fn(Context, str) -> http.Response)` |
| `App.compile` | `(move app: App) -> CompiledApp fails { http.RouteConflict }` |
| `App.call` | `(app: App, method: http.Method, target: str, headers: str = "", body: str = "") -> http.Response` |
| `App.Layer` | `pub layer App.Layer(move app: App): http.App` |
| `CorsOptions` | `pub struct CorsOptions { allow_origin, allow_methods, allow_headers, allow_credentials, max_age }` |
| `cors_preflight` | `(ctx: Context) -> Option<http.Response>` |
| `cors_headers` | `(_ctx: Context, move resp: http.Response) -> http.Response` |
| `security_headers` | `(_ctx: Context, move resp: http.Response) -> http.Response` |
| `serve` | `(move app: App, port: u16) needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { std.sys.IoError, http.RouteConflict }` |
| `serve_with` | `(move app: App, port: u16, options: http.ServeOptions, on_tick: u64 -> http.TickAction) needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { std.sys.IoError, http.RouteConflict }` |
| `serve_on` | `(move app: App, listener: std.os.Fd, options: http.ServeOptions, on_tick: u64 -> http.TickAction) needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { std.sys.IoError, http.RouteConflict }` |
| `serve_on_signals` | `(move app: App, port: u16, options: http.ServeOptions = http.ServeOptions {}) needs { std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Signals } fails { std.sys.IoError, http.RouteConflict }` |

### Stateful `StateApp<S: Storable>` & Server (`state.blood`)

| Symbol | Exact Signature |
|---|---|
| `StateApp.new<S: Storable>` | `() -> StateApp<S>` |
| `StateApp.len<S: Storable>` | `(app: StateApp<S>) -> u64` |
| `StateApp.route<S: Storable>` | `(mut app: StateApp<S>, method: http.Method, pattern: str, handler: fn(Context, mut S) -> http.Response) fails { http.RouteConflict }` |
| `StateApp.get<S: Storable>` | `(mut app: StateApp<S>, pattern: str, handler: fn(Context, mut S) -> http.Response) fails { http.RouteConflict }` |
| `StateApp.post<S: Storable>` | `(mut app: StateApp<S>, pattern: str, handler: fn(Context, mut S) -> http.Response) fails { http.RouteConflict }` |
| `StateApp.put<S: Storable>` | `(mut app: StateApp<S>, pattern: str, handler: fn(Context, mut S) -> http.Response) fails { http.RouteConflict }` |
| `StateApp.patch<S: Storable>` | `(mut app: StateApp<S>, pattern: str, handler: fn(Context, mut S) -> http.Response) fails { http.RouteConflict }` |
| `StateApp.delete<S: Storable>` | `(mut app: StateApp<S>, pattern: str, handler: fn(Context, mut S) -> http.Response) fails { http.RouteConflict }` |
| `StateApp.head<S: Storable>` | `(mut app: StateApp<S>, pattern: str, handler: fn(Context, mut S) -> http.Response) fails { http.RouteConflict }` |
| `StateApp.options<S: Storable>` | `(mut app: StateApp<S>, pattern: str, handler: fn(Context, mut S) -> http.Response) fails { http.RouteConflict }` |
| `StateApp.scope<S: Storable>` | `(mut app: StateApp<S>, prefix: str, configure: (mut StateApp<S>) -> () fails E) fails { http.RouteConflict, E }` |
| `StateApp.before<S: Storable>` | `(mut app: StateApp<S>, hook: fn(Context, mut S) -> Option<http.Response>)` |
| `StateApp.after<S: Storable>` | `(mut app: StateApp<S>, hook: fn(Context, mut S, move http.Response) -> http.Response)` |
| `StateApp.use_cors<S: Storable>` | `(mut app: StateApp<S>)` |
| `StateApp.use_cors_with<S: Storable>` | `(mut app: StateApp<S>, options: CorsOptions)` |
| `StateApp.use_security_headers<S: Storable>` | `(mut app: StateApp<S>)` |
| `StateApp.not_found<S: Storable>` | `(mut app: StateApp<S>, handler: fn(Context, mut S) -> http.Response)` |
| `StateApp.method_not_allowed<S: Storable>` | `(mut app: StateApp<S>, handler: fn(Context, mut S, str) -> http.Response)` |
| `StateApp.compile<S: Storable>` | `(move app: StateApp<S>, move initial: S) -> CompiledStateApp<S> fails { http.RouteConflict }` |
| `serve_state<S: Storable>` | `(move app: StateApp<S>, move initial: S, port: u16) needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { std.sys.IoError, http.RouteConflict }` |
| `serve_state_with<S: Storable>` | `(move app: StateApp<S>, move initial: S, port: u16, options: http.ServeOptions) needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { std.sys.IoError, http.RouteConflict }` |
| `serve_state_on<S: Storable>` | `(move app: StateApp<S>, move initial: S, listener: std.os.Fd, options: http.ServeOptions = http.ServeOptions {}) needs { std.sys.Net, std.sys.Poll, std.sys.Clock } fails { std.sys.IoError, http.RouteConflict }` |
| `serve_state_on_signals<S: Storable>` | `(move app: StateApp<S>, move initial: S, port: u16, options: http.ServeOptions = http.ServeOptions {}) needs { std.sys.Net, std.sys.Poll, std.sys.Clock, std.sys.Signals } fails { std.sys.IoError, http.RouteConflict }` |

### `CompiledApp` & `CompiledStateApp<S: Storable>` (In-Memory Test Runners)

| Symbol | Exact Signature |
|---|---|
| `CompiledApp.call` | `(compiled: CompiledApp, method: http.Method, target: str, headers: str = "", body: str = "") -> http.Response` |
| `CompiledApp.{get,delete,head,options}` | `(compiled: CompiledApp, target: str, headers: str = "") -> http.Response` |
| `CompiledApp.{post,put,patch}` | `(compiled: CompiledApp, target: str, body: str = "", headers: str = "") -> http.Response` |
| `CompiledStateApp.call<S: Storable>` | `(mut compiled: CompiledStateApp<S>, method: http.Method, target: str, headers: str = "", body: str = "") -> http.Response` |
| `CompiledStateApp.{get,delete,head,options}<S: Storable>` | `(mut compiled: CompiledStateApp<S>, target: str, headers: str = "") -> http.Response` |
| `CompiledStateApp.{post,put,patch}<S: Storable>` | `(mut compiled: CompiledStateApp<S>, target: str, body: str = "", headers: str = "") -> http.Response` |
| `CompiledStateApp.state<S: Storable>` | `(compiled: CompiledStateApp<S>) -> view S from { compiled }` |
| `CompiledStateApp.into_state<S: Storable>` | `(move compiled: CompiledStateApp<S>) -> S` |

### `Context` (`context.blood`)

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
| Headers/auth | `Context.signed_cookie` | `(ctx: Context, name: str, secret: [u8]) -> Option<str>` |
| Headers/auth | `Context.host` | `(ctx: Context) -> Option<str>` |
| Headers/auth | `Context.user_agent` | `(ctx: Context) -> Option<str>` |
| Negotiation | `Context.content_type` | `(ctx: Context) -> Option<str>` (media type without `; params`) |
| Negotiation | `Context.is_json` | `(ctx: Context) -> bool` (`application/json` or `*+json`) |
| Negotiation | `Context.accepts` | `(ctx: Context, media_type: str) -> bool` (handles `*/*`, `type/*`, `q=0`) |
| Body | `Context.body_bytes` | `(ctx: Context) -> [u8] from { ctx }` |
| Body | `Context.body_text` | `(ctx: Context) -> Option<str>` |
| Body | `Context.form` | `(ctx: Context) -> Vec<(str, str)>` |
| Body | `Context.json<T: std.Json>` | `(ctx: Context) -> T fails { std.json.Bad }` |

### Responses, Cookies & Utilities (`response.blood`, `pattern.blood`)

| Symbol | Exact Signature |
|---|---|
| `Problem` | `pub struct Problem { pub status: u16, pub title: str, pub detail: str = "" }` (`@derive(std.Json, Eq, Show)`) |
| `text` | `(body: str, code: u16 = 200) -> http.Response` |
| `html` | `(body: str, code: u16 = 200) -> http.Response` |
| `json<T: std.Json>` | `(value: T, code: u16 = 200) -> http.Response` |
| `problem` | `(code: u16, title: str, detail: str = "") -> http.Response` (`application/problem+json`) |
| `bytes` | `(move data: Vec<u8>, content_type: str, code: u16 = 200) -> http.Response` |
| `redirect` | `(location: str, code: u16 = 302) -> http.Response` |
| `halt` | `(code: u16, message: str = "") -> http.Response` |
| `with_cookie` | `(move resp: http.Response, name: str, value: str, options: http.CookieOptions = http.CookieOptions {}) -> http.Response` |
| `with_signed_cookie` | `(move resp: http.Response, name: str, value: str, secret: [u8], options: http.CookieOptions = http.CookieOptions {}) -> http.Response` |
| `clear_cookie` | `(move resp: http.Response, name: str, path: str = "/") -> http.Response` |
| `decode_percent` | `(raw: str) -> str` |

---

## Critical Invariants (Do / Don't)

| Do | Don't | Why |
|---|---|---|
| Bound stateful generic `S` with `<S: Storable>` | Leave `<S>` unbounded on `StateApp` / `CompiledStateApp` | Without `Storable`, Blood's alias checker assumes `fn(Context, mut S)` could store a view of local `ctx` inside `S` (`view_escapes`) |
| Store parameterized middleware configs as declarative structs (e.g. `CorsRule`) on `App` / `StateApp` | Try to capture `CorsOptions` inside a stored `fn(...)` pointer | Stored `fn(...)` pointers in Blood cannot capture outer variables |
| Evaluate CORS preflight before user `before` hooks and apply CORS headers after `after` hooks | Block `OPTIONS` preflight behind user auth `before` hooks | Ensures browser CORS preflight succeeds with `204` even on authenticated `/api` scopes |
| Write `fn(Context) -> http.Response` / `fn(Context, mut S) -> http.Response` directly | Write `type Handler = fn(...)` or add `from {}` on `fn(...)` | `type` in Blood is only for `where` refinements; `fn(...)` pointers don't support `from {}` or variable capture |
| Return `handler(ctx).clone()` in internal dispatch | Return `handler(ctx)` directly | Prevents `view_escapes` so user handlers don't need `move ctx` |
| Implement `http.Handler` on `CompiledStateApp<S>` instead of generic `layer` | Write `layer Foo<S>: http.App` | Blood `layer` declarations cannot be generic; `http.Handler` supports generic `impl<S: Storable>` and needs zero mutexes on the single-threaded reactor |
| Mark cross-file internals as plain `priv fn foo(...)` | Use `priv fn Type.foo(...)` for sibling-file helpers | Private companion methods are **file-private** in Blood |
| Mark every item/field explicitly `pub` or `priv` | Leave new items/fields bare | Matches Blood's visibility rules |
| Clone `s[a..b].clone()` when returning, splitting, or pushing to `Vec` | Return/store/split raw `s[a..b]` | `s[a..b]` borrows `s` and propagates views across functions (`view_escapes` / `call_aliases`) |
| Hoist `let next = ...` before `std.mem.replace(mut app.x, move next)` | Read `app.x` inside the same call mutating `app.x` | Avoids `call_aliases` borrow conflicts |
| Return `Option` or `fails` on malformed HTTP data | Trap / index out of bounds / blind unwrap | A runtime trap exits the entire HTTP server process with code `101` |
| Keep `CompiledApp.call` and `CompiledStateApp.call` using `Router.match_target_bytes` | Call `http.next_request` or `http.call` inside in-memory test callers | Keeps in-memory tests working under `blood test --engine vm` without Clang |
| Use `for ... { break true } else { false }` and `expr ?? ""` | Manual bool flag loops or `catch { E { .. } => "" }` | Prevents `manual_for_else` and `empty_catch_swallow` lint warnings |
| Use `let x = ...`, `//` / `///` comments, no trailing `;` | Write `let mut`, `/* */` comments, or trailing `;` | Rejected by Blood parser |

---

## Common Modification Recipes

- **Adding a `Context` extractor:** Add `pub fn Context.<name>` in `context.blood`, reuse `parse_u64_opt`/`parse_i64_opt`/`parse_bool_opt` for typed parsing, never trap on bad UTF-8 or numbers, and add a VM test in `bloody_tests.blood`.
- **Adding a route helper:** Add it to both `App` (`app.blood`) and `StateApp<S>` (`state.blood`) delegating to `.route(...)`, keep `fails { http.RouteConflict }`, and test via `CompiledApp` / `CompiledStateApp`.
- **Adding a built-in middleware helper:** Put shared logic in `middleware.blood` (use declarative config structs if parameterized), expose a convenience method on both `App` and `StateApp<S>` honoring `app.prefix`, and test both global and scoped behavior.
- **When to recommend `@derive(http.Api)` instead of `bloody`:** If a user needs per-handler injected Blood services (`needs { Db, Clock }`) or auto-generated typed HTTP clients, recommend `pkg/http`'s `@derive(http.Api)`.
