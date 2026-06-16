---
name: trucky-conventions
version: 1.0.0
description: Architecture, naming, CQRS, HTTP handler layout, JWT auth, error handling, database, and DI conventions for the Trucky Go project (Modular Monolith + Clean Architecture + Gin + go-jet).
license: MIT
compatibility: Kiro, Claude Code, Cursor, Windsurf
metadata:
  category: project-conventions
  complexity: intermediate
---

# Trucky Conventions

## Architecture

Modular Monolith + Clean Architecture. Layer order within every module:

```
domain → app → infra / interface
```

- `domain` — pure business logic, stdlib only
- `app` — use-case orchestration; ports (interfaces) in `app/port/`
- `infra` — concrete port implementations (postgres, jwt, smtp, argon2, ratelimiter)
- `interface` — inbound adapters (Gin handlers + DTOs)

**Module boundary rule:** outside code (e.g. `di.go`, other modules) may only import `internal/<module>/module.go`. Never import sub-packages directly.

---

## Project Layout

```
cmd/api/
  main.go       server bootstrap, middleware, graceful shutdown
  di.go         opens DB, calls NewModule() per module, owns cleanup closure

configs/        Config struct + Load() — envconfig / godotenv / validator

internal/
  <module>/                         e.g. auth/
    module.go                       PUBLIC SURFACE — NewModule, accessors, Close
    router.go                       Gin route registration (owned by the module)
    health.go                       module health checker (registers to health.Registry)
    <feature>/                      e.g. useraccount/
      app/
        command/                    one file per write use-case
        query/                      one file per read use-case
        port/
          repository.go             persistence interfaces
          provider.go               external service interfaces
        unit_of_work.go
        *_service.go                app-layer domain services
      domain/                       entities + value objects (one file per concept)
      infra/<driver>/               e.g. postgres/, jwt/, argon2/, smtp/, ratelimiter/
      interface/http/
        handler.go                  <Domain>Handler struct + constructor only
        command_handler.go          write endpoint methods
        query_handler.go            read endpoint methods
        dto/
          command.go                request/response types for writes
          query.go                  response types for reads

migrations/     .up.sql files only (down files auto-deleted by make migrate-create)

pkg/            shared kernel — utilities only, no module-specific logic
  apperror/     AppError, constructors, SendError
  health/       Registry, Checker interface, Gin handler
  logger/       Logger interface + slog impl
  middleware/   TraceMiddleware, LoggerMiddleware, ErrorHandler, JwtAuthMiddleware
  usercontext/  UserContext struct, Set/Get for Gin context
  safe/         safe.Go — panic-safe goroutine wrapper
  uuid/         UUIDV7 value object
  email/        Email value object
  contextkey/   typed context key constants
```

---

## Module Pattern

Every module has `module.go` with unexported fields, typed accessors, and one constructor:

```go
type Module struct {
    handler      *authhttp.AuthHandler
    tokenAdapter *jwtpkg.TokenAdapter
    cleanup      func(ctx context.Context) error
}

func (m *Module) HTTPHandler() *authhttp.AuthHandler      { return m.handler }
func (m *Module) VerifyToken(token string) (jwt.MapClaims, error) { ... }
func (m *Module) Close(ctx context.Context) error         { return m.cleanup(ctx) }

func NewModule(cfg *configs.Config, db *sql.DB, log logger.Logger, hr *health.Registry) *Module {
    // infra → app services → query handlers → command handlers → http handler
    // hr.Register(&dbChecker{db: db})
}
```

`di.go` is a thin orchestrator — open DB, call `NewModule`, wire cleanup:

```go
db, _ := postgres.NewClient(cfg.PG.DSN)
hr   := health.NewRegistry()
auth := auth.NewModule(cfg, db, log, hr)
cleanup := func(ctx context.Context) error {
    _ = auth.Close(ctx); return db.Close()
}
```

Adding a new module = 2 lines in `di.go` + 1 line in `main.go`. Nothing else changes.

---

## Naming

| Concept | Pattern | Example |
|---|---|---|
| File names | `snake_case`, no hyphens | `reset_password.go` |
| Command struct + handler | `<Action>Command`, `<Action>Handler` | `RegisterAccountCommand` |
| Query struct / result / handler | `<Name>Query`, `<Name>Result`, `<Name>Handler` | `MeQuery`, `MeResult`, `MeHandler` |
| Repository | `<Entity>Repository` | `AccountRepository` |
| HTTP handler struct | `<Domain>Handler` | `AuthHandler` |
| Domain entity / value object | plain concept name | `Account`, `Email` |
| Constructor | `New<Type>(deps) *Type` | `NewAccountRepository(db)` |
| Domain factory (validates) | `New<Type>(raw) (*Type, error)` | `NewPassword("x")` |
| Domain hydration (no validation) | `Hydrate<Type>(fields) *Type` | `HydrateAccount(...)` |
| Error sentinels | `Err<Concept>` | `ErrInvalidPassword` |
| JSON fields | `camelCase` | `"accessToken"`, `"refreshTokenId"` |

---

## CQRS

### `app/command/` — write side
- Defines `<Action>Command` + `<Action>Handler`.
- Depends only on `port` interfaces, never concrete infra types.
- Uses `UnitOfWork.Do()` when multiple repos must write atomically.

### `app/query/` — read side
- Defines `<Name>Query`, `<Name>Result`, `<Name>Handler`.
- Takes `*sql.DB` directly; uses jet without a repository layer.
- Returns flat result structs — never domain entities.
- Select only the columns needed; avoid `AllColumns` unless all are required.

```go
type MeHandler struct{ db *sql.DB }

func (h *MeHandler) Handle(ctx context.Context, q MeQuery) (*MeResult, error) {
    stmt := jet.SELECT(table.User.ID, table.User.Email, table.User.CreatedAt).
        FROM(table.User).
        WHERE(table.User.ID.EQ(jet.String(q.UserID)).AND(table.User.DeletedAt.IS_NULL())).
        LIMIT(1)
    // QueryContext → scan → return &MeResult{...}
}
```

---

## HTTP Handlers

Three files, one `package http`:

| File | Contains |
|---|---|
| `handler.go` | `<Domain>Handler` struct + `New<Domain>Handler` only |
| `command_handler.go` | Write endpoint methods (POST/PUT/PATCH/DELETE) |
| `query_handler.go` | Read endpoint methods (GET) |

DTOs split the same way: `dto/command.go` for write types, `dto/query.go` for read types.

**Write endpoint:**
```go
func (h *AuthHandler) Register(c *gin.Context) {
    var req dto.RegisterAccountRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        apperror.SendError(c, apperror.NewBadRequestError(err.Error())); return
    }
    if err := h.registerAccountHandler.Handle(c.Request.Context(), command.RegisterAccountCommand{
        Username: req.Username, Password: req.Password,
    }); err != nil {
        apperror.SendError(c, err); return
    }
    c.Status(http.StatusCreated)
}
```

**Read endpoint:**
```go
func (h *AuthHandler) Me(c *gin.Context) {
    uc, err := usercontext.Get(c)
    if err != nil { apperror.SendError(c, err); return }

    result, err := h.meHandler.Handle(c.Request.Context(), query.MeQuery{UserID: uc.UserID})
    if err != nil { apperror.SendError(c, err); return }

    c.JSON(http.StatusOK, dto.MeResponse{UserID: uc.UserID, Email: result.Email, ...})
}
```

**Router — public vs protected groups:**
```go
auth.POST("login", h.Login)  // public

protected := auth.Group("")
protected.Use(middleware.JwtAuthMiddleware(m))  // m satisfies TokenVerifier
protected.GET("me", h.Me)
```

**Rules:**
- Always `return` after `apperror.SendError`
- Pass `c.Request.Context()` — never `context.Background()` in handlers
- Use `binding:"required"` tags on request structs

---

## JWT Auth Middleware

`middleware.JwtAuthMiddleware(verifier TokenVerifier)` — the equivalent of NestJS `JwtGuard`:
1. Reads `Authorization: Bearer <token>`
2. Calls `verifier.VerifyToken(token)` → extracts `sub` (userID) + `accountId`
3. Calls `usercontext.Set(c, UserContext{...})`
4. Aborts 401 on any failure

`auth.Module` satisfies `TokenVerifier` via `VerifyToken`. Future module routers that need auth pass the auth module as a dependency.

Access the user in protected handlers:
```go
uc, err := usercontext.Get(c)   // returns typed 401 AppError if missing
uc.UserID    // string
uc.AccountID // string
```

---

## Error Handling

All errors use `pkg/apperror.AppError`. Categories map to HTTP status:

| Category | Status |
|---|---|
| `BAD_REQUEST` | 400 |
| `UNAUTHORIZED` | 401 |
| `FORBIDDEN` | 403 |
| `NOT_FOUND` | 404 |
| `INTERNAL` | 500 |
| `TOO_MANY_REQUESTS` | 429 |

- Use `apperror.SendError(c, err)` in handlers — never write responses directly
- Use constructors: `NewBadRequestError`, `NewNotFoundError`, `NewInternalError`, `NewTooManyRequestsError`
- Custom codes: `&apperror.AppError{Code: "X", Message: "...", Category: apperror.CategoryX}`
- `apperror.IsNotFoundError(err)` for conditional not-found handling

---

## Domain Model

**Entities** — unexported fields, exported getters only:
- `Get<Field>()` for strings/IDs; `IsX() bool` for boolean state
- Business rules as methods returning `error`: `CanLogin() error`, `RequireRotate() bool`

**Value objects** — unexported `value`, `Value()` getter, `New<T>` validates, `Hydrate<T>` skips validation:
- `New*` = user input path (validates)
- `Hydrate*` = persistence path (trusted data, no validation) — never mix the two

---

## Database

- Query builder: `go-jet/jet v2` — type-safe SQL, not an ORM
- Driver: `database/sql` + `lib/pq`
- Generated code in `infra/postgres/gen/` — never edit, regenerate with `make jet-gen`

**Always use explicit aliases — no dot imports:**
```go
import (
    "trucky/.../table"
    jet "github.com/go-jet/jet/v2/postgres"
)
jet.SELECT(table.Account.AllColumns).FROM(table.Account).WHERE(...)
```

- **Transactions:** `UnitOfWork.Do()` injects `*sql.Tx` into context; `txOrDB(ctx, db)` picks it up automatically. Repositories never manage transactions.
- **Soft deletes:** always filter `.AND(table.X.DeletedAt.IS_NULL())`
- **IDs:** UUIDv7 via `uuid.NewUUIDV7()` — never use UUIDv4
- **Migrations:** `.up.sql` only; run with `make migrate`

---

## Health Checks

Each module self-registers a health checker in `NewModule`:
```go
hr.Register(&dbChecker{db: db})   // unexported, implements health.Checker
```

`health.Checker` interface: `Name() string` + `Check(ctx) error`. Checkers run concurrently with a 5s timeout. `GET /health` returns 200 (all ok) or 503 (any failed).

---

## DI Wiring Order (inside `module.go`)

1. Infra clients (UoW, repositories)
2. Adapters (hasher, mailer, token service, rate limiter)
3. App-layer services (`PasswordPolicyService`, etc.)
4. Query handlers (`query.NewMeHandler(db)`)
5. Command handlers (inject port interfaces, not concrete types)
6. HTTP handler
7. Register health checker
8. Return `&Module{...}` with cleanup closure

---

## Misc

**Async:** always `safe.Go(func(){ ... })` — never bare `go func()`

**Logger:** inject `logger.Logger`; never use `log`, `fmt.Print`, or `slog` in business code
```go
log.Info(ctx, "msg", "key", val)
log.Error(ctx, err, "msg")
```

**Config:** add fields to the right sub-struct in `configs/config.go`; pass explicitly — no global singleton

---

## Tooling

| Command | Purpose |
|---|---|
| `make lint` | fmt + vet + golangci-lint |
| `make build` | compile to `cmd/api/trucky-api` |
| `make run` | run dev server |
| `make test` | run all tests with coverage |
| `make migrate` | run DB migrations up |
| `make migrate-create` | create new migration (prompts for name) |
| `make jet-gen` | regenerate jet DB code from live schema |
| `make dependencies` | start Docker services |

---

## Hard Rules

- Never import a module's sub-packages from outside — only `internal/<module>` (module.go surface)
- No dot imports — always alias `table` and `jet` packages
- No global state — everything injected
- No `context.Background()` in handlers — use `c.Request.Context()`
- No bare goroutines — always `safe.Go`
- Never edit `infra/postgres/gen/` — run `make jet-gen`
- `pkg/` is shared kernel only — no module-specific types or business logic
- Query handlers return read models, not domain entities
- Protected routes must be in a separate Gin group with `JwtAuthMiddleware` applied
