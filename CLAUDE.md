# CLAUDE.md — AAC Backend Starter

> This file is the primary reference for Claude (AI assistant) when working in this repository.
> Keep it up-to-date as the project evolves.

---

## ⚡ Skills — Use These First

Before writing any code, check if a skill applies. Skills are in `.claude/skills/` and contain
ready-made templates that eliminate repetitive decisions and minimise token usage.

| Task | Skill to invoke |
|---|---|
| Add a brand-new microservice (full scaffold) | `.claude/skills/make-microservice/SKILL.md` |
| Add a new API endpoint / route / controller / service | `.claude/skills/make-api/SKILL.md` |
| Add a new Mongoose schema / model / repository | `.claude/skills/make-schema/SKILL.md` |
| Add enums, RMQ messages, success/error message strings | `.claude/skills/make-constants/SKILL.md` |
| Protect routes, add @Public(), add role-based @Roles() guard | `.claude/skills/make-route-guard/SKILL.md` |
| Write or edit ANY service method that calls a repository | `.claude/skills/use-abstract-repo/SKILL.md` |

**How to invoke:** Read the relevant SKILL.md file first, then follow its checklist step-by-step.

> **Skill selection guide:**
> - Spinning up a whole new domain service (e.g. `notifications-svc`, `orders-svc`) → **make-microservice**
> - Adding endpoints to an **existing** service → **make-api**
> - Adding a new data model to an existing service → **make-schema**
> - Adding any string constant, enum, or message → **make-constants**
> - Protecting a route, adding @Public(), or restricting by role → **make-route-guard**
> - Writing/editing a service that calls a repository method → **use-abstract-repo** ← read this before every service write

---

## ⛔ Hard Rules — Violations Will Be Rejected

These are non-negotiable constraints enforced on every code change in this repo.

### 1. Always Use AbstractRepository — Never Raw Models

```typescript
// ✅ CORRECT — inject and use the repository
constructor(private readonly userRepository: UserRepository) {}
const user = await this.userRepository.findById(id);

// ❌ WRONG — never inject or use Model directly in services
constructor(@InjectModel(User.name) private userModel: Model<UserDocument>) {}
const user = await this.userModel.findById(id);
```

`AbstractRepository` provides these methods — use the **exact names** below, no others exist:

| Method | Signature summary |
|---|---|
| `create` | `(data) → TDocument` |
| `findOne` | `(filterQuery, projection?, options?) → TDocument \| null` |
| `findById` | `(id: string \| ObjectId, projection?) → TDocument \| null` |
| `find` | `(filterQuery, projection?, options?) → TDocument[]` ← **NOT** `findAll` |
| `findWithPagination` | `(filter, page, limit, sort?, projection?) → { data, total, page, limit }` |
| `updateOne` | `(filterQuery, update, options?) → TDocument \| null` |
| `updateById` | `(id: string \| ObjectId, update) → TDocument \| null` |
| `softDelete` | `(filterQuery: FilterQuery, deletedBy?) → TDocument \| null` ← **NOT** a plain string |
| `deleteOne` | `(filterQuery) → boolean` |
| `count` | `(filterQuery) → number` |
| `exists` | `(filterQuery) → boolean` |

⚠️ **Two rules that have broken builds before:**
- `findAll()` does **not exist** — call `find()` instead
- `softDelete(id)` is **wrong** — call `softDelete({ _id: id })` (it takes a FilterQuery, not a string)

See `.claude/skills/use-abstract-repo/SKILL.md` for full templates.

### 2. No Hardcoded Strings — Always Use Constants

```typescript
// ✅ CORRECT
this.client.send(RMQ_MESSAGES.AUTH.SIGN_IN, payload)
@MessagePattern(RMQ_MESSAGES.AUTH.SIGN_UP)
throw new NotFoundException(ERROR_MESSAGES.USER_NOT_FOUND)
return { message: SUCCESS_MESSAGES.SIGN_IN, ... }

// ❌ WRONG
this.client.send('auth.sign_in', payload)
@MessagePattern('auth.sign_up')
throw new NotFoundException('User not found.')
return { message: 'Signed in successfully.', ... }
```

Constants live in `libs/shared/src/constants/`:
- `enums.ts` — `UserRole`, `UserStatus`, all domain enums
- `rmq-messages.ts` — `RMQ_MESSAGES.*` and `RMQ_QUEUES.*`
- `messages.ts` — `SUCCESS_MESSAGES.*` and `ERROR_MESSAGES.*`

### 3. Throw RpcException in Microservices

```typescript
// ✅ CORRECT — in any apps/user-svc service
catch (err) {
  this.logger.error('method error', err);
  throw new RpcException(err);
}

// ❌ WRONG — plain throw leaks internals and breaks RMQ transport
throw new Error('something failed');
throw err;
```

### 4. Use @shared Path Aliases — No Relative Cross-Lib Imports

```typescript
// ✅ CORRECT
import { UserRepository, SignUpDto, UserRole } from '@shared';
import { RMQ_MESSAGES, RMQ_QUEUES } from '@shared/constants';

// ❌ WRONG
import { UserRepository } from '../../../libs/shared/src/repositories/user.repository';
```

### 5. Use Soft Delete — Never Hard Delete on User-Facing Entities

```typescript
// ✅ CORRECT
await this.featureRepository.softDelete({ _id: id }, deletedBy);

// ❌ WRONG
await this.featureRepository.deleteOne({ _id: id });
```

### 6. Consistent Response Shape

Every endpoint must return this structure — no exceptions:

```typescript
// Single item or action
{ success: true, message: SUCCESS_MESSAGES.XXX, data: <payload> }

// Paginated list
{ success: true, message: SUCCESS_MESSAGES.XXX, data: [...], meta: { total, page, limit } }
```

### 7. All Schemas Must Extend AbstractSchema

```typescript
// ✅ CORRECT
@Schema({ versionKey: false, timestamps: true })
export class Feature extends AbstractSchema { ... }

// ❌ WRONG — missing soft-delete fields and base _id type
export class Feature { ... }
```

### 8. Logger — Never console.log

```typescript
// ✅ CORRECT
private readonly logger = new Logger(FeatureService.name);
this.logger.error('create error', err);

// ❌ WRONG
console.log('error:', err);
console.error(err);
```

### 9. Route Protection — Always Explicit

Every controller route falls into exactly one of these three categories. Be explicit — never leave it ambiguous:

```typescript
// ── Category 1: Public (no token needed) ──────────────────────────────────
@Public()
@Post('sign-in')
signIn() { ... }

// ── Category 2: Authenticated (any valid token) ───────────────────────────
@Get('me')           // no extra decorator — AuthGuard already protects it
getProfile() { ... }

// ── Category 3: Role-restricted ───────────────────────────────────────────
@Roles(UserRole.SUPER_ADMIN)
@Get()
findAllUsers() { ... }
```

Rules:
- **Never hardcode role strings** — always use `UserRole.SUPER_ADMIN`, not `'SUPER_ADMIN'`.
- **Never combine `@Public()` and `@Roles()`** — `@Public()` bypasses auth entirely so `@Roles()` would never run.
- **`APP_GUARD` order is fixed**: `AuthGuard` must be registered before `RolesGuard` in `gateway.module.ts`.
- Use the `make-route-guard` skill to activate or modify guards — do not edit guard files ad-hoc.

---

## Project Overview

**Project:** Air Apple Cart (AAC) — Backend Starter
**Architecture:** NX Monorepo · NestJS Microservices · API Gateway Pattern
**Language:** TypeScript 5.x
**Runtime:** Node.js 20
**Package Manager:** pnpm (preferred) / npm

This is a production-ready NestJS microservice monorepo. The system exposes a single **API Gateway** over HTTP/REST, which routes requests internally via **RabbitMQ** to individual microservices. Currently the repo contains **two apps** and a **shared library**:

| App / Lib | Type | Purpose |
|---|---|---|
| `apps/gateway` | NestJS HTTP App | API Gateway — single entry point for all REST calls |
| `apps/user-svc` | NestJS RMQ Microservice | User authentication and user management |
| `libs/shared` | NX Library | Mongoose schemas, repositories, DTOs, constants, services |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | NestJS 10 |
| Monorepo | NX 18 |
| Database | MongoDB (Mongoose ODM) |
| Message Queue | RabbitMQ (amqplib + @nestjs/microservices RMQ transport) |
| Authentication | JWT (access + refresh token pair) via @nestjs/jwt |
| Validation | class-validator + class-transformer |
| API Docs | Swagger / OpenAPI (@nestjs/swagger) |
| File Storage | AWS S3 (@aws-sdk/client-s3) |
| Testing | Jest + ts-jest |
| Linting | ESLint + @typescript-eslint |
| Formatting | Prettier |
| Containerisation | Docker (multi-stage builds, one Dockerfile per service) |
| Local dev infra | docker-compose (MongoDB + RabbitMQ) |

---

## Repository Structure

```
aac-backend-starter/
├── apps/
│   ├── gateway/                   # API Gateway (HTTP server)
│   │   └── src/
│   │       ├── main.ts            # Bootstrap: Express + NestJS, Swagger, CORS
│   │       └── app/
│   │           ├── gateway.module.ts          # Root module — registers RMQ clients, guards, filters
│   │           ├── controllers/
│   │           │   ├── auth.controller.ts     # POST /auth/* — proxies to user-svc
│   │           │   └── user.controller.ts     # GET|PATCH|DELETE /users/* — proxies to user-svc
│   │           └── shared/
│   │               ├── guards/auth.guard.ts   # JWT guard — calls user-svc verify_token
│   │               ├── decorators/
│   │               │   ├── auth.decorator.ts  # @Public() — bypass auth guard
│   │               │   └── user.decorator.ts  # @CurrentUser() — extract user from request
│   │               └── filters/rpc-exception.filter.ts  # Maps RPC errors → HTTP responses
│   │
│   └── user-svc/                  # User microservice (RabbitMQ consumer)
│       └── src/
│           ├── main.ts            # Bootstrap: NestJS RMQ microservice
│           └── app/
│               ├── user-svc.module.ts         # Root module — SharedModule + JwtModule
│               ├── controllers/
│               │   ├── auth.controller.ts     # @MessagePattern handlers for all auth.* messages
│               │   └── user.controller.ts     # @MessagePattern handlers for all user.* messages
│               └── services/
│                   ├── auth.service.ts        # Business logic: signup, signin, JWT, passwords
│                   └── user.service.ts        # Business logic: CRUD, pagination, soft-delete
│
├── libs/
│   └── shared/                    # Global shared library (imported by all apps)
│       └── src/
│           ├── index.ts           # Barrel export
│           ├── shared.module.ts   # @Global module: MongoDB, Repositories, S3Service
│           ├── config/
│           │   └── mongo.config.ts
│           ├── constants/
│           │   ├── enums.ts       # UserRole, UserStatus, UserGender, SortOrder, etc.
│           │   ├── rmq-messages.ts  # RMQ_MESSAGES & RMQ_QUEUES constants
│           │   └── messages.ts    # SUCCESS_MESSAGES & ERROR_MESSAGES strings
│           ├── schema/
│           │   ├── abstract.schema.ts         # Base schema with soft-delete fields
│           │   └── user-account/user.schema.ts  # Full User Mongoose schema
│           ├── dto/
│           │   ├── pagination.dto.ts
│           │   ├── auth/sign-up.dto.ts
│           │   ├── auth/sign-in.dto.ts
│           │   ├── auth/change-password.dto.ts
│           │   └── user/update-user.dto.ts
│           ├── repositories/
│           │   ├── abstract.repository.ts     # Generic CRUD + pagination base class
│           │   └── user.repository.ts         # User-specific queries (byEmail, byToken, etc.)
│           └── services/
│               └── s3.service.ts              # AWS S3 upload/delete/signed-url helpers
│
├── docker-compose.yml             # Local: MongoDB + RabbitMQ
├── Dockerfile.gateway             # Multi-stage Docker build for gateway
├── Dockerfile.user-svc            # Multi-stage Docker build for user-svc
├── .env.example                   # All required env vars with descriptions
├── package.json                   # Root deps — single node_modules
├── nx.json                        # NX build cache + target defaults
├── nest-cli.json                  # NestJS CLI monorepo config
├── tsconfig.base.json             # Root TS config with @shared/* path aliases
├── jest.config.ts                 # Root Jest — gathers all projects
├── jest.preset.js                 # Shared Jest preset (@nx/jest)
├── .eslintrc.json                 # Root ESLint with NX module boundary rules
└── .prettierrc                    # Prettier config
```

---

## Environment Variables

Copy `.env.example` to `.env` and fill in the values before running anything.

```bash
cp .env.example .env
```

| Variable | Description | Default |
|---|---|---|
| `NODE_ENV` | `development` or `production` | `development` |
| `API_GATEWAY_PORT` | HTTP port for the gateway | `3000` |
| `DATABASE_URL` | MongoDB connection string | — |
| `RABBITMQ_URL` | AMQP connection URL | `amqp://guest:guest@localhost:5672` |
| `JWT_SECRET` | Secret for signing access tokens | — |
| `JWT_EXPIRES_IN` | Access token TTL | `7d` |
| `JWT_REFRESH_SECRET` | Secret for signing refresh tokens | — |
| `JWT_REFRESH_EXPIRES_IN` | Refresh token TTL | `30d` |
| `SWAGGER_USERNAME` | Basic auth user for `/api` (production) | `admin` |
| `SWAGGER_PASSWORD` | Basic auth password for `/api` (production) | — |
| `S3_REGION` | AWS region for S3 | — |
| `S3_AWS_ACCESS_KEY` | AWS access key | — |
| `S3_AWS_SECRET_KEY` | AWS secret key | — |
| `S3_BUCKET_NAME` | S3 bucket name | — |

---

## Local Development

### 1. Start infrastructure
```bash
docker-compose up -d
# MongoDB: mongodb://root:password@localhost:27017
# RabbitMQ Management UI: http://localhost:15672  (guest / guest)
```

### 2. Install dependencies
```bash
pnpm install
# or
npm install
```

### 3. Run services (each in a separate terminal)
```bash
# Terminal 1 — user microservice
nx serve user-svc

# Terminal 2 — API gateway
nx serve gateway
```

### 4. Open API docs
```
http://localhost:3000/api
```

---

## Build Commands

```bash
# Build a single app
nx build gateway
nx build user-svc

# Build all apps
nx run-many --target=build --all

# Serve in dev mode (watch + reload)
nx serve gateway
nx serve user-svc
```

---

## API Endpoints

All requests go through the **gateway** at `http://localhost:3000`.

### Auth (`/auth`)
| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/auth/sign-up` | Public | Register a new user |
| POST | `/auth/sign-in` | Public | Sign in, get JWT tokens |
| POST | `/auth/sign-out` | Bearer | Sign out (clear refresh token) |
| POST | `/auth/refresh-token` | Public | Get new access token |
| POST | `/auth/forgot-password` | Public | Request password reset link |
| POST | `/auth/reset-password` | Public | Reset password with token |
| POST | `/auth/change-password` | Bearer | Change own password |
| POST | `/auth/verify-email` | Public | Verify email address |
| POST | `/auth/resend-verification` | Public | Resend verification email |

### Users (`/users`)
| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/users/me` | Bearer | Get current user profile |
| PATCH | `/users/me` | Bearer | Update own profile |
| GET | `/users` | Bearer | List all users (admin) |
| GET | `/users/:id` | Bearer | Get user by ID |
| PATCH | `/users/:id` | Bearer | Update user by ID (admin) |
| PATCH | `/users/:id/status` | Bearer | Change user status (admin) |
| DELETE | `/users/:id` | Bearer | Soft-delete a user (admin) |

---

## Architecture & Key Patterns

### 1. API Gateway → RabbitMQ → Microservice
```
Client → [HTTP] → Gateway Controller
  → ClientProxy.send(RMQ_MESSAGE, payload)
  → [RabbitMQ]
  → @MessagePattern(RMQ_MESSAGE) in user-svc Controller
  → Service business logic
  → Response back through RabbitMQ to Gateway → Client
```

### 2. Auth Flow
```
POST /auth/sign-in
  → Gateway forwards payload to user-svc via RMQ
  → AuthService validates credentials (bcrypt)
  → Generates access token (JWT_SECRET, 7d) + refresh token (JWT_REFRESH_SECRET, 30d)
  → Stores hashed refresh token in DB
  → Returns { accessToken, refreshToken, user }

Subsequent requests:
  Authorization: Bearer <accessToken>
  → Gateway AuthGuard extracts token
  → Sends auth.verify_token to user-svc
  → user-svc verifies JWT + checks user status in DB
  → Attaches user to request.user
```

### 3. Repository Pattern
All DB access goes through repository classes that extend `AbstractRepository<TDocument>`. Never use Mongoose models directly in services.

```typescript
// ✅ Do this
constructor(private readonly userRepository: UserRepository) {}
const user = await this.userRepository.findById(id);

// ❌ Not this
constructor(@InjectModel(User.name) private userModel: Model<UserDocument>) {}
```

### 4. RMQ Message Naming
All message patterns are defined in `libs/shared/src/constants/rmq-messages.ts`.
Format: `<domain>.<action>` — e.g., `auth.sign_in`, `user.find_all`.

```typescript
// Always use the constant, never hardcode the string
this.client.send(RMQ_MESSAGES.AUTH.SIGN_IN, payload)

@MessagePattern(RMQ_MESSAGES.AUTH.SIGN_IN)
```

### 5. Path Aliases
Use `@shared` path aliases everywhere instead of relative imports across app boundaries.

```typescript
// ✅ Correct
import { UserRepository, SignUpDto, UserRole } from '@shared';
import { RMQ_MESSAGES } from '@shared/constants';

// ❌ Avoid
import { UserRepository } from '../../../libs/shared/src/repositories/user.repository';
```

### 6. Error Handling
- In microservices: throw `new RpcException(error)` — never throw plain errors.
- The gateway's `AllExceptionsFilter` maps `RpcException` → proper HTTP responses.
- Use `ERROR_MESSAGES` constants from `@shared/constants` for all error strings.

```typescript
// In a microservice service:
throw new RpcException(new NotFoundException(ERROR_MESSAGES.USER_NOT_FOUND));
```

### 7. Soft Delete
All entities extend `AbstractSchema` which has `isDeleted`, `deletedBy`, `deletedAt`.
Always filter `{ isDeleted: { $ne: true } }` in queries or use `userRepository.softDelete()`.

---

## Adding a New Microservice

> **Use the skill** — read `.claude/skills/make-microservice/SKILL.md` and follow its 15-step checklist.
> It covers all 14 touch-points (main.ts, module, controller, service, project.json, 3× tsconfig,
> jest.config, gateway module, gateway controller, Dockerfile, package.json scripts) with
> copy-paste templates for each file. Do not scaffold a microservice manually.

---

## Adding a New Schema + Repository

> **Use the skill** — read `.claude/skills/make-schema/SKILL.md` and follow its 7-step checklist.
> It covers schema class, enum usage, indexes, repository class, barrel exports, and SharedModule
> registration — with copy-paste templates for each file.

---

## Testing

Jest is fully configured. No tests are written yet — start here:

```bash
# Run all tests
nx run-many --target=test --all

# Run tests for a single project
nx test gateway
nx test user-svc
nx test shared

# Run with coverage
nx test gateway --coverage
```

Test files go alongside source files as `*.spec.ts`.

---

## Code Style Rules

> The full hard rules are enforced at the top of this file under **⛔ Hard Rules**. Below is a quick checklist.

- **Decorators:** Always use `@nestjs` decorators, not manual metadata.
- **Async/Await:** Use `async/await`, not raw Promises or `.then()` chains.
- **Imports:** Use path aliases (`@shared`, `@shared/constants`, `@shared/dto`) for all cross-lib imports.
- **DTOs:** Every endpoint that accepts a body must have a DTO with `class-validator` decorators.
- **No `any`:** Avoid TypeScript `any` — use proper types or generics. `warn` level ESLint only.
- **Logging:** `new Logger(ClassName.name)` — never `console.log` / `console.error`.
- **Constants:** No hardcoded queue names, message patterns, error/success strings, or enum literals. See `@shared/constants`.
- **Repository:** All DB access via `AbstractRepository` subclasses. No raw `Model<T>` in services.
- **Soft Delete:** `repository.softDelete()` — never `deleteOne()` on user-facing entities.
- **RpcException:** All microservice errors wrapped in `throw new RpcException(err)`.
- **Response shape:** Always `{ success, message, data }` — optionally `meta` for pagination.
- **Commits:** Conventional Commits — `feat(scope): message`, `fix(scope): message`, `chore(scope): message`.

---

## Docker

```bash
# Build images
docker build -f Dockerfile.gateway -t aac-gateway .
docker build -f Dockerfile.user-svc -t aac-user-svc .

# Run containers (ensure DB + RabbitMQ are running first)
docker run -p 3000:3000 --env-file .env aac-gateway
docker run --env-file .env aac-user-svc
```

---

## Reference Project

This project was bootstrapped following the architecture of **AAC-BE-DEV-001** (the production monorepo). Key architectural decisions carried over:
- NX monorepo with `apps/` + `libs/shared/` separation
- API Gateway as the sole HTTP entry point
- RabbitMQ for all inter-service communication
- Repository Pattern for all DB access
- Shared library with barrel exports for zero cross-app direct imports
- Consistent response shape: `{ success, message, data }`

When in doubt, refer to `AAC-BE-DEV-001` as the reference implementation.
