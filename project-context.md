# Project Context — Weenggs Tasks API

## Overview

A RESTful Tasks API built with **Express.js + TypeScript** and **PostgreSQL**. Implements CRUD operations for a Tasks entity, JWT-based authentication (access + refresh tokens), request validation, rate limiting, structured logging, Swagger documentation, and unit/integration tests.

---

## Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Runtime | Node.js | 20.x LTS |
| Framework | Express.js | ^4.19.2 |
| Language | TypeScript (strict) | ^5.5.3 |
| Database | PostgreSQL via `pg` | ^8.12.0 |
| Authentication | JWT (`jsonwebtoken`) + `bcryptjs` | ^9.0.2 / ^2.4.3 |
| Validation | `express-validator` | ^7.1.0 |
| Security | `helmet` + `express-rate-limit` | ^8.1.0 / ^8.5.1 |
| Logging | `winston` | ^3.19.0 |
| Documentation | `swagger-jsdoc` + `swagger-ui-express` | ^6.2.8 / ^5.0.1 |
| Testing | Jest + Supertest + ts-jest | ^29.7.0 / ^7.0.0 |
| Linting | ESLint (flat config) + Prettier | ^10.3.0 / ^3.8.3 |
| Git hooks | Husky + lint-staged | ^9.1.7 / ^16.4.0 |
| Dev server | `ts-node-dev` | ^2.0.0 |
| Env config | `dotenv` | ^16.4.5 |

---

## Project Structure

```
weenggs/
├── .github/
│   └── workflows/
│       └── ci.yml                         # GitHub Actions: lint → format → test → build
├── .husky/
│   └── pre-commit                         # Runs lint-staged before every commit
├── migrations/
│   ├── 001_init.sql                       # users + tasks tables, seed user, updated_at trigger
│   └── 002_indexes_refresh_tokens.sql     # Performance indexes + refresh_tokens table
├── postman/
│   └── weenggs-tasks-api.postman_collection.json
├── src/
│   ├── config/
│   │   └── database.ts                    # pg Pool, query() helper, getClient()
│   ├── middlewares/
│   │   ├── auth.middleware.ts             # JWT Bearer token guard
│   │   ├── error.middleware.ts            # Global Express error handler (logs with winston)
│   │   ├── rate-limit.middleware.ts       # Global (100/15min) + auth (10/15min) limiters
│   │   └── request-id.middleware.ts       # Attaches X-Request-ID to every request/response
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.types.ts              # User, LoginDto, JwtPayload, AuthResponse, RefreshDto
│   │   │   ├── auth.service.ts            # login(), generateToken(), verifyToken()
│   │   │   ├── auth.controller.ts         # login, refresh, logout handlers
│   │   │   ├── auth.router.ts             # POST /login, /refresh, /logout
│   │   │   └── refresh-token.service.ts   # generate(), validate(), rotate(), revoke()
│   │   └── tasks/
│   │       ├── task.types.ts              # Task, CreateTaskDto, UpdateTaskDto, PaginatedResult
│   │       ├── task.validation.ts         # express-validator rule chains
│   │       ├── task.service.ts            # findAll, findById, create, update, softDelete
│   │       ├── task.controller.ts         # All 5 route handlers (Swagger-annotated)
│   │       └── task.router.ts             # Mounts routes, applies authMiddleware
│   ├── utils/
│   │   ├── logger.ts                      # Winston structured logger (JSON in prod, pretty in dev)
│   │   └── response.ts                    # sendSuccess, sendCreated, sendError helpers
│   ├── swagger.ts                         # OpenAPI 3.0 spec definition
│   ├── app.ts                             # Express app — helmet, CORS, rate-limit, routes
│   └── server.ts                          # HTTP server, DB ping, graceful shutdown (SIGTERM/SIGINT)
├── tests/
│   ├── auth/
│   │   └── auth.service.test.ts           # 7 unit tests
│   └── tasks/
│       ├── task.service.test.ts           # 12 unit tests
│       └── task.controller.test.ts        # 16 integration tests via Supertest
├── .env                                   # Local env vars (NOT committed — in .gitignore)
├── .env.example                           # Env var template with all required keys
├── .gitignore
├── .prettierrc
├── Dockerfile                             # Multi-stage build (deps → builder → production)
├── docker-compose.yml                     # API + PostgreSQL services
├── eslint.config.js                       # ESLint flat config (typescript-eslint + prettier)
├── jest.config.ts
├── package.json
├── tsconfig.json
└── tsconfig.build.json
```

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `PORT` | No | `3000` | HTTP port |
| `DATABASE_URL` | Yes | — | Full PostgreSQL connection string |
| `JWT_SECRET` | Yes | — | Secret for signing access tokens (min 64 chars in prod) |
| `JWT_EXPIRES_IN` | No | `8h` | Access token expiry (`8h`, `30m`, etc.) |
| `JWT_REFRESH_EXPIRES_IN` | No | `7d` | Refresh token TTL in days (format: `7d`) |
| `ALLOWED_ORIGINS` | No | `http://localhost:3000` | Comma-separated CORS whitelist |
| `LOG_LEVEL` | No | `info` | Winston log level: `error` \| `warn` \| `info` \| `debug` |

Copy `.env.example` to `.env` and fill in your values before running.

---

## Database Schema

### Table: `users`

| Column | Type | Constraints |
|---|---|---|
| `id` | SERIAL | PRIMARY KEY |
| `email` | VARCHAR(255) | UNIQUE NOT NULL |
| `password` | VARCHAR(255) | NOT NULL (bcrypt hash) |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |

**Seed user:** `admin@test.com` / `secret123` — inserted by `001_init.sql`, safe to re-run.

### Table: `tasks`

| Column | Type | Constraints |
|---|---|---|
| `id` | SERIAL | PRIMARY KEY |
| `title` | VARCHAR(255) | NOT NULL |
| `description` | TEXT | nullable |
| `status` | VARCHAR(50) | NOT NULL, DEFAULT `'pending'`, CHECK in (`'pending'`, `'in_progress'`, `'done'`) |
| `completed_at` | TIMESTAMPTZ | nullable — auto-set when status → `done`, auto-cleared otherwise |
| `deleted_at` | TIMESTAMPTZ | nullable — `NULL` = active, non-NULL = soft-deleted |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW(), auto-updated by DB trigger |

**Indexes:** `idx_tasks_status`, `idx_tasks_deleted_at` (added in `002_indexes_refresh_tokens.sql`)

### Table: `refresh_tokens`

| Column | Type | Constraints |
|---|---|---|
| `id` | SERIAL | PRIMARY KEY |
| `user_id` | INTEGER | NOT NULL, FK → `users(id)` ON DELETE CASCADE |
| `token_hash` | VARCHAR(64) | UNIQUE NOT NULL (SHA-256 of the raw token) |
| `expires_at` | TIMESTAMPTZ | NOT NULL |
| `revoked_at` | TIMESTAMPTZ | nullable — NULL = valid, non-NULL = revoked |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() |

**Indexes:** `idx_refresh_tokens_user_id`, `idx_refresh_tokens_token_hash`

---

## API Endpoints

### Base URL: `/api/v1`

### Authentication

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/v1/auth/login` | No | Login — returns access token + refresh token |
| POST | `/api/v1/auth/refresh` | No | Exchange refresh token for new access + refresh tokens |
| POST | `/api/v1/auth/logout` | No | Revoke a refresh token |

> Auth endpoints are rate-limited to **10 requests per 15 minutes** per IP.

### Tasks (all require `Authorization: Bearer <accessToken>`)

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/v1/tasks` | Yes | List all tasks (paginated) |
| GET | `/api/v1/tasks/:id` | Yes | Get single task by ID |
| POST | `/api/v1/tasks` | Yes | Create a new task |
| PATCH | `/api/v1/tasks/:id` | Yes | Update a task (partial) |
| DELETE | `/api/v1/tasks/:id` | Yes | Soft delete a task |

### Other

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check — `{ status: "ok", timestamp }` |
| GET | `/api-docs` | Swagger UI (interactive docs) |

> All endpoints are subject to the **global rate limit: 100 requests per 15 minutes** per IP.
> Every response includes an `X-Request-ID` header for request tracing.

---

## Request / Response Formats

### POST `/api/v1/auth/login`

**Request body:**
```json
{ "email": "admin@test.com", "password": "secret123" }
```

**Success (200):**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "a3f1c2b9...64-char-hex-string...",
    "user": { "id": 1, "email": "admin@test.com", "created_at": "2026-05-11T00:00:00.000Z" }
  }
}
```

---

### POST `/api/v1/auth/refresh`

**Request body:**
```json
{ "refreshToken": "a3f1c2b9...64-char-hex-string..." }
```

**Success (200):** Issues a new access token and rotates the refresh token (old one is revoked).
```json
{
  "success": true,
  "message": "Token refreshed",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "b7e9d4f1...new-64-char-hex..."
  }
}
```

**Failure (401):** `{ "success": false, "message": "Invalid or expired refresh token" }`

---

### POST `/api/v1/auth/logout`

**Request body:**
```json
{ "refreshToken": "a3f1c2b9...64-char-hex-string..." }
```

**Success (200):**
```json
{ "success": true, "message": "Logged out successfully", "data": null }
```

---

### GET `/api/v1/tasks?page=1&limit=10`

**Success (200):**
```json
{
  "success": true,
  "message": "Success",
  "data": {
    "data": [ { "id": 1, "title": "...", "status": "pending", ... } ],
    "total": 25,
    "page": 1,
    "limit": 10,
    "totalPages": 3
  }
}
```

---

### POST `/api/v1/tasks`

**Request body:**
```json
{ "title": "Implement auth", "description": "Add JWT module", "status": "pending" }
```

**Success (201):**
```json
{ "success": true, "message": "Task created successfully", "data": { "id": 5, ... } }
```

---

### PATCH `/api/v1/tasks/:id`

All fields optional — send only what changes:
```json
{ "title": "Updated title", "status": "done" }
```

When `status` → `done`: `completed_at` is set to NOW(). When `status` → anything else: `completed_at` is cleared.

---

### DELETE `/api/v1/tasks/:id`

**Success (200):**
```json
{ "success": true, "message": "Task deleted successfully", "data": null }
```

The row is NOT removed — `deleted_at` is set. Soft-deleted tasks are invisible to all read queries.

---

## Unified Response Shape

```typescript
interface ApiResponse<T> {
  success: boolean;   // true on success, false on error
  data?: T;           // payload (omitted on errors)
  message?: string;   // human-readable status
  errors?: unknown;   // validation error array (on 400s only)
}
```

HTTP status codes: `200`, `201`, `400` (validation), `401` (auth), `404` (not found), `429` (rate limit), `500` (server error).

---

## Authentication Flow

### Login
1. `POST /api/v1/auth/login` with `{ email, password }`
2. `AuthService.login()` queries `users` table, verifies password with `bcrypt.compare()`
3. On success: issues a short-lived **access token** (JWT, default 8h) and a **refresh token** (opaque, 64-char hex, default 7d)
4. Refresh token is **hashed with SHA-256** and stored in the `refresh_tokens` table
5. Client stores both tokens; sends access token as `Authorization: Bearer <token>` on protected routes

### Token Refresh
1. `POST /api/v1/auth/refresh` with `{ refreshToken }`
2. Server hashes the incoming token, looks it up in `refresh_tokens`, checks it is not revoked and not expired
3. On success: **rotates** — old token is revoked (`revoked_at = NOW()`), new tokens are issued
4. Client replaces both stored tokens

### Logout
1. `POST /api/v1/auth/logout` with `{ refreshToken }`
2. Server sets `revoked_at = NOW()` on the matching row — token can never be refreshed again
3. The short-lived access token will naturally expire; for immediate invalidation use a token blocklist (future enhancement)

### Per-Request Auth
- `authMiddleware` reads `Authorization: Bearer <token>`, calls `authService.verifyToken()`
- Decoded payload is attached to `req.user` (`{ sub, email }`)
- Invalid / missing tokens → `401` immediately

---

## TypeScript Interfaces

### Auth module (`src/modules/auth/auth.types.ts`)

```typescript
interface User { id: number; email: string; password: string; created_at: Date; }
interface LoginDto { email: string; password: string; }
interface RefreshDto { refreshToken: string; }
interface JwtPayload { sub: number; email: string; iat?: number; exp?: number; }
interface AuthResponse { token: string; refreshToken: string; user: Omit<User, 'password'>; }
```

### Task module (`src/modules/tasks/task.types.ts`)

```typescript
type TaskStatus = 'pending' | 'in_progress' | 'done';

interface Task {
  id: number; title: string; description: string | null; status: TaskStatus;
  completed_at: Date | null; deleted_at: Date | null; created_at: Date; updated_at: Date;
}
interface CreateTaskDto { title: string; description?: string; status?: TaskStatus; }
interface UpdateTaskDto { title?: string; description?: string; status?: TaskStatus; }
interface PaginationQuery { page: number; limit: number; }
interface PaginatedResult<T> { data: T[]; total: number; page: number; limit: number; totalPages: number; }
```

---

## Middleware Stack (in order)

```
helmet()               → Sets 15+ HTTP security headers (XSS, HSTS, clickjacking, etc.)
cors({ origin: [...] }) → Whitelisted origins only (from ALLOWED_ORIGINS env var)
requestIdMiddleware    → Attaches X-Request-ID (from header or generated UUID) to req + res
globalRateLimiter      → 100 req / 15 min per IP (returns 429 when exceeded)
express.json()
express.urlencoded()
authRateLimiter        → Applied only to /api/v1/auth/* routes: 10 req / 15 min per IP
routes
errorMiddleware        → Catches all thrown errors, logs 500s with request ID
```

---

## Validation Rules

### `loginValidation`
- `email` — valid email format
- `password` — non-empty

### `createTaskValidation`
- `title` — required, trimmed, max 255 chars
- `description` — optional string
- `status` — optional, one of `pending | in_progress | done`

### `updateTaskValidation`
- `id` param — positive integer
- `title` — optional, non-empty if provided, max 255
- `description` — optional string
- `status` — optional, one of `pending | in_progress | done`

### `paginationValidation`
- `page` — optional, positive integer
- `limit` — optional, integer 1–100

All errors return `400` with `errors` array from `express-validator`.

---

## NPM Scripts

| Script | Command | Description |
|---|---|---|
| `npm run dev` | `ts-node-dev --respawn --transpile-only src/server.ts` | Dev server with hot reload |
| `npm run build` | `tsc -p tsconfig.build.json` | Compile TypeScript → `dist/` |
| `npm start` | `node dist/server.js` | Run compiled production build |
| `npm test` | `jest --forceExit --detectOpenHandles` | Run all tests |
| `npm run test:coverage` | `jest --coverage ...` | Tests + HTML coverage report |
| `npm run migrate` | `psql $DATABASE_URL -f migrations/001_init.sql && ...002...` | Apply both DB migrations |
| `npm run lint` | `eslint src` | Lint all TypeScript source files |
| `npm run lint:fix` | `eslint src --fix` | Auto-fix lint errors |
| `npm run format` | `prettier --write "src/**/*.ts"` | Format all source files |
| `npm run format:check` | `prettier --check "src/**/*.ts"` | Check formatting (used in CI) |

---

## Test Coverage

**Total: 35 tests across 3 suites — all passing**

### `tests/auth/auth.service.test.ts` (7 tests)
- `login` — valid credentials returns token + refreshToken + user (no password)
- `login` — unknown email returns null
- `login` — wrong password returns null
- `generateToken` — produces a JWT with correct `sub` and `email`
- `verifyToken` — decodes a valid token correctly
- `verifyToken` — throws on malformed token
- `verifyToken` — throws on expired token

### `tests/tasks/task.service.test.ts` (12 tests)
- `findAll` — paginated result with correct `total`, `page`, `limit`, `totalPages`
- `findAll` — calculates `totalPages` correctly
- `findById` — returns task when found
- `findById` — returns null when not found
- `create` — creates task and returns it
- `create` — sets `completed_at` when status is `done`
- `update` — returns null when task not found
- `update` — updates and returns the task
- `update` — sets `completed_at` when status → `done`
- `update` — clears `completed_at` when status leaves `done`
- `softDelete` — returns `true` when task exists and is deleted
- `softDelete` — returns `false` when task does not exist

### `tests/tasks/task.controller.test.ts` (16 integration tests via Supertest)
- `GET /api/v1/tasks` — 401 without token
- `GET /api/v1/tasks` — 200 with paginated data
- `GET /api/v1/tasks` — 400 on invalid `page` param
- `GET /api/v1/tasks/:id` — 200 task found
- `GET /api/v1/tasks/:id` — 404 task not found
- `GET /api/v1/tasks/:id` — 400 for non-integer id
- `POST /api/v1/tasks` — 201 with valid body
- `POST /api/v1/tasks` — 400 missing title
- `POST /api/v1/tasks` — 400 invalid status
- `POST /api/v1/tasks` — 401 without token
- `PATCH /api/v1/tasks/:id` — 200 successful update
- `PATCH /api/v1/tasks/:id` — 404 task not found
- `PATCH /api/v1/tasks/:id` — 400 invalid status
- `DELETE /api/v1/tasks/:id` — 200 soft deleted
- `DELETE /api/v1/tasks/:id` — 404 task not found
- `DELETE /api/v1/tasks/:id` — 401 without token

All tests mock `src/config/database` at module level — no real PostgreSQL needed.

---

## CI/CD Pipeline (GitHub Actions)

Runs on every push to `main`/`develop` and on all pull requests:

```
1. npm ci
2. npm run lint          → ESLint (TypeScript flat config)
3. npm run format:check  → Prettier format verification
4. npm run test:coverage → Jest (35 tests + coverage report)
5. npm run build         → TypeScript compilation
```

---

## Key Design Decisions

| Decision | Rationale |
|---|---|
| Express over NestJS | Allowed by flexibility clause; same patterns, less boilerplate |
| Raw SQL over ORM | Explicit control, no hidden queries, parameterised `$1/$2` placeholders prevent SQL injection |
| Soft delete via `deleted_at` | Preserves audit trail; `WHERE deleted_at IS NULL` on all reads |
| DB-backed refresh tokens | Tokens can be explicitly revoked (logout, compromise response); hash stored, raw token never persisted |
| Token rotation on refresh | Old refresh token is revoked each time it is used — limits reuse window |
| SHA-256 for token storage | Raw token is never stored — a stolen DB dump cannot replay refresh tokens |
| Opaque refresh + JWT access | Short-lived JWT for stateless auth per-request; revocable opaque token for session management |
| `completed_at` in service layer | Status → `done` sets it; status leaves `done` clears it — enforced consistently |
| Singleton service exports | `export default new TaskService()` — shared instance, simple without a DI container |
| DB mock in tests | `jest.mock('../../src/config/database')` — 35 tests run without a real database |
| Unified response envelope | `{ success, data, message, errors }` — consistent shape for all API consumers |
| `X-Request-ID` on every response | Correlates logs to a specific request without exposing internal state |
| CORS origin whitelist | `ALLOWED_ORIGINS` env var prevents open CORS — defaults to localhost only |
