<p align="center">
  <img src="../assets/logo.svg" alt="BloodyAPI Logo" width="84" />
</p>

# BloodyAPI Beginner's Guide

Welcome! This guide teaches you how to build an HTTP API in **Blood** with **BloodyAPI** (`bloody`) from scratch — no prior Blood or Sinatra experience required.

## Contents
- [How BloodyAPI Works](#how-bloodyapi-works)
- [6 Blood Rules to Know First](#6-blood-rules-to-know-first)
- [Step 0: Add `bloody` to Your Project](#step-0-add-bloody-to-your-project)
- [Step 1: Hello World](#step-1-hello-world)
- [Step 2: URL Parameters](#step-2-url-parameters)
- [Step 3: Query Strings](#step-3-query-strings)
- [Step 4: JSON Requests and Responses](#step-4-json-requests-and-responses)
- [Step 5: Headers, Auth Tokens, Cookies, and Forms](#step-5-headers-auth-tokens-cookies-and-forms)
- [Step 6: Grouping Routes with `scope`](#step-6-grouping-routes-with-scope)
- [Step 7: Custom 404 and 405 Handlers](#step-7-custom-404-and-405-handlers)
- [Step 8: Response and Cookie Helpers](#step-8-response-and-cookie-helpers)
- [Step 9: Middleware, CORS, and Security Headers](#step-9-middleware-cors-and-security-headers)
- [Step 10: Shared Mutable State](#step-10-shared-mutable-state)
- [Step 11: Testing Without a Server](#step-11-testing-without-a-server)
- [Troubleshooting](#troubleshooting)

---

## How BloodyAPI Works

Every HTTP request follows one predictable pipeline:

```text
  Incoming Request            App Router                Middleware & Handler
  +-----------------------+   +---------------------+   +----------------------------+
  | GET /users/42?a=true  |-->| matches /users/:id  |-->| 1. matching `before` hooks |
  +-----------------------+   | builds Context(ctx) |   |    (may stop early, e.g.   |
                              +---------------------+   |     401 or CORS 204)       |
                                                        | 2. route handler (or 404)  |
                                                        | 3. matching `after` hooks  |
                                                        +-------------+--------------+
                                                                      |
                                                                      v
                                                        +----------------------------+
                                                        | HTTP Response (200 OK)     |
                                                        +----------------------------+
```

You only need 3 core building blocks:
1. **`App`** (or **`StateApp<S>`** when routes share mutable state) — holds your routes and middleware.
2. **`Context` (`ctx`)** — lets you read URL params, query strings, headers, and request bodies.
3. **Response helpers** — 6 functions (`text`, `html`, `json`, `bytes`, `redirect`, `halt`).

---

## 6 Blood Rules to Know First

If you are brand new to Blood, keep this cheat table handy while reading the examples below:

| Syntax | Plain-English meaning | Example |
|---|---|---|
| `let x = ...` | Variables are already mutable (never write `let mut`) | `let app = bloody.App.new()` |
| `?` | "If this fails, return the error immediately" | `app.get("/", ...)?` |
| `??` | "If this is missing (`None`) or failed, use a fallback" | `let name = ctx.param("name") ?? "world"` |
| `{ ctx => ... }` | An inline handler function | `{ ctx => bloody.text("hi") }` |
| `move x` | Hand ownership of `x` to a function (you won't use `x` after) | `bloody.serve(move app, 8080)?` |
| `"$x"` / `"${e}"` | Insert a variable or expression into a string | `"Hello, $name (${1 + 1})"` |

> [!IMPORTANT]
> Route handlers (`{ ctx => ... }`) are stored as plain function pointers in Blood, so they **cannot read local variables defined outside the `{ ... }` block**. Need shared state (like a list of todos or a counter)? Use `bloody.StateApp<MyStore>` in [Step 10](#step-10-shared-mutable-state) — BloodyAPI passes `mut state` straight into every handler for you!

---

## Step 0: Add `bloody` to Your Project

Install `bloody` from GitHub in your Blood project:

```sh
blood pkg add github:Pawlowski13/BloodyAPI@v0.3.0
blood pkg lock
```

Or add it manually in `package.blood`:

```blood
Package {
    name: "myapi"
    deps: [
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "bloody", source: .Git { url: "https://github.com/Pawlowski13/BloodyAPI", tag: "v0.3.0" } }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Then run `blood pkg lock` once to lock dependencies.

---

## Step 1: Hello World

Create an `App`, add one `GET` route, and start listening on port `8080`:

```blood
namespace myapi

pub fn main() fails { std.sys.IoError, http.RouteConflict } {
    provide { std.sys.Host } {
        let app = bloody.App.new()

        app.get("/", { _ => bloody.text("Hello, world!") })?

        bloody.serve(move app, 8080)?
    }
}
```

```text
Request:   GET /
Response:  200 OK   "Hello, world!"
```

- `{ _ => ... }` uses `_` because this route ignores `ctx`.
- `provide { std.sys.Host } { ... }` grants `main` permission to open network sockets.
- `bloody.serve(move app, 8080)?` listens on `http://127.0.0.1:8080`.

---

## Step 2: URL Parameters

Use `:name` for dynamic path segments and `*` / `*name` for trailing wildcards:

| Route pattern | Example URL | How to read it | Extracted value |
|---|---|---|---|
| `/users/:id` | `/users/42` | `ctx.param_u64("id")` | `.Some(42)` |
| `/repos/:name` | `/repos/my%20app` | `ctx.param("name")` | `.Some("my app")` |
| `/repos/:name` | `/repos/my%20app` | `ctx.raw_param("name")` | `.Some("my%20app")` |
| `/reports/:name.json` | `/reports/q4.json` | `ctx.param("name")` | `.Some("q4")` |
| `/files/*filepath` | `/files/a/b/c.txt` | `ctx.param("filepath")` | `.Some("a/b/c.txt")` |
| `/raw/*` | `/raw/a/b/c.txt` | `ctx.splat()` | `.Some("a/b/c.txt")` |

### Example: Typed path parameter

```blood
app.get("/users/:id", { ctx =>
    let id = ctx.param_u64("id") ?? return bloody.halt(400, "id must be a number")
    bloody.text("User #$id")
})?
```

```text
GET /users/42   -->  200 OK           "User #42"
GET /users/abc  -->  400 Bad Request  "id must be a number"
```

### Example: Wildcard path

```blood
app.get("/files/*filepath", { ctx =>
    let path = ctx.param("filepath") ?? ""
    bloody.text("File: $path")
})?
```

```text
GET /files/docs/intro.md  -->  200 OK  "File: docs/intro.md"
```

> [!TIP]
> Available typed helpers: `ctx.param("k")`, `ctx.param_u64("k")`, `ctx.param_i64("k")`, `ctx.param_bool("k")`, `ctx.splat()`, and `ctx.params()` (all params as a `Map<str, str>`). None of them ever crash on bad input — they safely return `.None`.

---

## Step 3: Query Strings

Read `?key=value` parameters using `ctx.query(...)`, typed helpers, or `ctx.query_all(...)` for repeated keys:

```blood
app.get("/search", { ctx =>
    let q = ctx.query("q") ?? ""
    let page = ctx.query_u64("page") ?? 1
    let active = ctx.query_bool("active") ?? false
    let tags = std.text.join(ctx.query_all("tag"), ", ")
    bloody.text("q=$q page=$page active=$active tags=[$tags]")
})?
```

```text
Request:   GET /search?q=blood+lang&page=2&active=yes&tag=web&tag=fast
Response:  200 OK  "q=blood lang page=2 active=true tags=[web, fast]"
```

### Unified lookup (`ctx.get`)
If you want Sinatra's unified `params[:key]` (checks path params first, then query strings), use `ctx.get("key")`:

```blood
app.get("/items/:id", { ctx =>
    let id = ctx.get("id") ?? ""
    let mode = ctx.get("mode") ?? "full"
    bloody.text("id=$id mode=$mode")
})?
```

```text
Request:   GET /items/99?mode=compact
Response:  200 OK  "id=99 mode=compact"
```

---

## Step 4: JSON Requests and Responses

Mark any `struct` with `@derive(std.Json)` so Blood generates JSON encoding and decoding for you:

```blood
@derive(std.Json)
struct CreateTodo { title: str }

@derive(std.Json)
struct Todo { id: u64, title: str }

app.post("/todos", { ctx =>
    let input = try {
        ctx.json<CreateTodo>()?
    } catch {
        std.json.Bad { .. } => return bloody.halt(422, "invalid JSON body")
    }
    bloody.json(Todo { id: 1, title: input.title }, 201)
})?
```

```text
POST /todos  {"title":"buy milk"}  -->  201 Created               {"id":1,"title":"buy milk"}
POST /todos  {broken json          -->  422 Unprocessable Entity  "invalid JSON body"
```

---

## Step 5: Headers, Auth Tokens, Cookies, and Forms

### Reading headers, Bearer tokens, and cookies

```blood
app.get("/me", { ctx =>
    let token = ctx.bearer() ?? return bloody.halt(401, "missing Bearer token")
    let theme = ctx.cookie("theme") ?? "light"
    let req_id = ctx.header("X-Request-Id") ?? "none"
    bloody.text("token=$token theme=$theme req=$req_id")
})?
```

```text
GET /me
  Authorization: Bearer secret-123
  Cookie: theme=dark
  X-Request-Id: req-7
-->  200 OK  "token=secret-123 theme=dark req=req-7"
```

### Reading form bodies (`application/x-www-form-urlencoded`)

```blood
app.post("/login", { ctx =>
    let form = ctx.form()
    let user = http.Form.get_cloned(form.view_of(), "user") ?? ""
    bloody.text("logged in as $user")
})?
```

> [!NOTE]
> `form.view_of()` creates a read-only slice view of the `Vec<(str, str)>` without copying it, which is what `http.Form.get_cloned` expects.

### Setting and reading cookies & signed sessions

```blood
app.post("/login", { _ctx =>
    let r = bloody.with_cookie(bloody.text("logged in"), "theme", "dark")
    // Keyed-BLAKE3 tamper-evident session cookie:
    bloody.with_signed_cookie(move r, "sid", "user-42", "my-secret-key")
})?

app.get("/account", { ctx =>
    let uid = ctx.signed_cookie("sid", "my-secret-key") ?? return bloody.halt(401, "invalid session")
    bloody.text("signed in as $uid")
})?

app.post("/logout", { _ctx =>
    bloody.clear_cookie(bloody.text("logged out"), "sid")
})?
```

> [!NOTE]
> `http.CookieOptions {}` defaults to `HttpOnly; Secure; SameSite=Lax; Path=/` for safety. For non-HTTPS local testing on a plain IP, pass `http.CookieOptions { secure: false }`.

### Content negotiation & common header shortcuts

```blood
app.get("/data", { ctx =>
    if ctx.accepts("application/json") {
        bloody.json(Greeting { message: "hi", name: ctx.host() ?? "", times: 1 })
    } else if ctx.accepts("text/html") {
        bloody.html("<h1>Hi</h1>")
    } else {
        bloody.problem(406, "Not Acceptable", "Send Accept: application/json or text/html")
    }
})?
```

Other shortcuts: `ctx.content_type()`, `ctx.is_json()`, `ctx.host()`, and `ctx.user_agent()`.

### Setting custom response headers
Chain `.with_header(name, value)` onto any response:

```blood
app.get("/cached", { _ =>
    bloody.text("hello").with_header("Cache-Control", "max-age=60")
})?
```

---

## Step 6: Grouping Routes with `scope`

Use `app.scope("/prefix") { mut group => ... }?` to share a URL prefix across related routes (nesting works too):

```blood
app.scope("/api/v1") { mut api =>
    api.get("/health", { _ => bloody.text("ok") })?
    api.get("/users/:id", { ctx => bloody.text("user ${ctx.param("id") ?? ""}") })?

    api.scope("/admin") { mut admin =>
        admin.get("/stats", { _ => bloody.text("stats") })?
    }?
}?
```

```text
GET /api/v1/health       -->  200 OK  "ok"
GET /api/v1/users/5      -->  200 OK  "user 5"
GET /api/v1/admin/stats  -->  200 OK  "stats"
```

---

## Step 7: Custom 404 and 405 Handlers

Override the default `404 Not Found` and `405 Method Not Allowed` responses:

```blood
app.not_found { ctx =>
    bloody.halt(404, "Sorry, ${ctx.path} does not exist.")
}

app.method_not_allowed { ctx, allow =>
    bloody.text("Method not allowed for ${ctx.path}", 405).with_header("Allow", allow)
}
```

---

## Step 8: Response and Cookie Helpers

Every response helper uses sensible defaults so the common case stays short:

| Helper | Default status | Examples |
|---|---|---|
| `bloody.text(body, code = 200)` | `200` | `bloody.text("ok")`, `bloody.text("created", 201)` |
| `bloody.html(body, code = 200)` | `200` | `bloody.html("<h1>Hello</h1>")` |
| `bloody.json(val, code = 200)` | `200` | `bloody.json(user)`, `bloody.json(user, 201)` |
| `bloody.problem(code, title, detail = "")` | *(required)* | `bloody.problem(422, "Invalid input", "missing title")` (`application/problem+json`) |
| `bloody.bytes(move v, ct, code = 200)` | `200` | `bloody.bytes(move raw, "image/png")` |
| `bloody.redirect(loc, code = 302)` | `302` | `bloody.redirect("/login")`, `bloody.redirect("/v2", 301)` |
| `bloody.halt(code, msg = "")` | *(required)* | `bloody.halt(404, "not found")`, `bloody.halt(204)` |
| `bloody.with_cookie(move r, name, val, opts)` | — | Appends RFC 6265 `Set-Cookie` header |
| `bloody.with_signed_cookie(move r, name, val, secret, opts)` | — | Appends keyed-BLAKE3 signed `Set-Cookie` header |
| `bloody.clear_cookie(move r, name, path = "/")` | — | Expires cookie immediately (`Max-Age=0`) |

---

## Step 9: Middleware, CORS, and Security Headers

Run logic **before** or **after** routes without repeating yourself:

- **`app.before { ctx => ... }`**: return `.None` to keep going, or `.Some(response)` to stop early (like a `401` auth check).
- **`app.after { ctx, move resp => ... }`**: modify every outgoing response (even 401/404/405), e.g. to attach tracing headers.
- **`app.use_cors()`** / **`app.use_cors_with(CorsOptions { ... })`**: handles `OPTIONS` preflight with `204` and adds CORS headers (restricting origins, credentials, and `Max-Age` in production).
- **`app.use_security_headers()`**: sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `Referrer-Policy: no-referrer` (without overwriting headers a route sets explicitly).

All four automatically respect `app.scope(...)` — hooks registered inside `app.scope("/api")` only run for paths under `/api` (and never falsely match `/apiv2`):

```blood
app.use_security_headers()

app.scope("/api") { mut api =>
    api.use_cors_with(bloody.CorsOptions {
        allow_origin: "https://app.example.com",
        allow_credentials: true,
        max_age: .Some(600),
    })

    // Only protects `/api` and `/api/...`
    api.before { ctx =>
        if ctx.bearer() == .Some("secret") {
            .None
        } else {
            .Some(bloody.problem(401, "Unauthorized"))
        }
    }

    api.get("/secret", { _ => bloody.text("top secret") })?
}?
```

```text
GET /api/secret                                -->  401 application/problem+json (+ CORS & security headers)
GET /api/secret  Authorization: Bearer secret  -->  200 OK "top secret"          (+ CORS & security headers)
OPTIONS /api/secret                            -->  204 No Content               (CORS preflight handled before auth)
```

---

## Step 10: Shared Mutable State

Real APIs need to keep data between requests (an in-memory store, counters, caches, config). Use **`bloody.StateApp.new<MyState>()`** — every route and middleware hook receives `mut state` automatically with **zero mutex boilerplate**:

```blood
@derive(std.Json)
struct Todo { id: u64, title: str }

@derive(std.Json)
struct CreateTodo { title: str }

struct TodoStore {
    items: Vec<Todo> = []
}

pub fn main() fails { std.sys.IoError, http.RouteConflict } {
    provide { std.sys.Host } {
        let app = bloody.StateApp.new<TodoStore>()
        app.use_cors()

        app.get("/todos", { _ctx, mut store =>
            bloody.json(store.items)
        })?

        app.post("/todos", { ctx, mut store =>
            let draft = try {
                ctx.json<CreateTodo>()?
            } catch {
                std.json.Bad { .. } => return bloody.halt(422, "invalid json")
            }
            let todo = Todo { id: store.items.len() + 1, title: draft.title }
            store.items.push(todo.clone())
            bloody.json(todo, 201)
        })?

        bloody.serve_state(move app, TodoStore {}, 8080)?
    }
}
```

```text
POST /todos  {"title":"buy milk"}  -->  201 Created  {"id":1,"title":"buy milk"}
GET  /todos                        -->  200 OK       [{"id":1,"title":"buy milk"}]
```

> [!TIP]
> See [examples/todos.blood](../examples/todos.blood) for a complete runnable CRUD Todo server with `GET`, `POST`, `PATCH`, `DELETE`, `before`/`after` request counting, and CORS!

---

## Step 11: Testing Without a Server

Compile your app once and send requests directly in memory — no open ports, no `curl`, and fast enough to run under Blood's VM:

```blood
// Stateless app test:
test "greets the user by name" {
    let app = bloody.App.new()
    app.get("/hello/:name", { ctx =>
        let name = ctx.param("name") ?? "world"
        bloody.text("hi $name")
    })?

    let srv = app.compile()?
    let resp = srv.get("/hello/ada")
    assert resp.status == 200
}

// Stateful app test (state persists across calls, inspect with `srv.state()`):
test "creates and reads back a todo" {
    let srv = bloody.todos.build_app()?.compile(bloody.todos.TodoStore.new())?
    assert srv.post("/todos", r#"{"title":"learn blood"}"#).status == 201
    assert srv.state().items.len() == 1
}
```

| Test helper on `CompiledApp` / `CompiledStateApp<S>` | Purpose |
|---|---|
| `srv.get(target, headers = "")` | Send a `GET` request |
| `srv.post(target, body = "", headers = "")` | Send a `POST` request |
| `srv.put(target, body = "", headers = "")` | Send a `PUT` request |
| `srv.patch(target, body = "", headers = "")` | Send a `PATCH` request |
| `srv.delete(target, headers = "")` | Send a `DELETE` request |
| `srv.head(target, headers = "")` | Send a `HEAD` request |
| `srv.options(target, headers = "")` | Send an `OPTIONS` request |
| `srv.call(method, target, headers = "", body = "")` | Send any `http.Method` |
| `srv.state()` / `srv.into_state()` | Inspect or extract `S` (`CompiledStateApp<S>` only) |

Run your checks and tests:

```sh
blood check               # typecheck & memory safety check
blood test --engine vm    # run tests without needing Clang
blood test                # run all tests natively (needs Clang 16+)
```

---

## Troubleshooting

| Symptom / Error | Why it happens | Fix |
|---|---|---|
| Cannot capture outer variable in `{ ctx => ... }` | Stored `fn(...)` pointers cannot capture local variables | Put shared data in a struct and use `bloody.StateApp.new<MyState>()` (Step 10) |
| `unhandled_failure` on `app.get(...)` | Route registration can fail with `http.RouteConflict` | Add `?` at the end: `app.get("/path", ...)?` |
| Syntax error on `let mut app = ...` | In Blood, `let` bindings are already mutable | Write `let app = bloody.App.new()` |
| Server only reachable from `localhost` | `serve` / `serve_state` bind `127.0.0.1` by default | Pass `http.ServeOptions { addr: http.ANY_ADDR }` to `serve_with`, `serve_on_signals`, `serve_state_with`, or `serve_state_on_signals` |
| Graceful shutdown on Ctrl-C / Docker `SIGTERM` | `serve` / `serve_state` run until cancelled | Use `bloody.serve_on_signals(move app, 8080)?` or `bloody.serve_state_on_signals(move app, init, 8080)?` |
| Want full working examples | — | Read [examples/demo.blood](../examples/demo.blood), [examples/todos.blood](../examples/todos.blood), and [bloody_tests.blood](../bloody_tests.blood) |
