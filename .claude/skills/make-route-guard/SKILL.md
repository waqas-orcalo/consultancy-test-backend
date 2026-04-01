---
name: make-route-guard
description: >
  Use this skill whenever the user wants to protect routes with JWT authentication, mark routes as public,
  add role-based access control (RBAC), or restrict endpoints to specific user roles.
  Triggers include: "protect route", "add auth to route", "make route public", "add role guard",
  "restrict to admin", "only admin can access", "role-based access", "JWT guard", "secure endpoint",
  "add @Public()", "add @Roles()", "authentication middleware", "authorization", "guard",
  "who can access", "only SUPER_ADMIN", "ORG_ADMIN only", "authenticated users only".
  ALWAYS use this skill before touching auth.guard.ts, roles.guard.ts, or any decorator in the
  shared/decorators/ folder.
---

# make-route-guard Skill

This skill has three scenarios. Pick the one that matches the task:

| Scenario | When to use |
|---|---|
| **A — Enable Auth Guard** | Auth guard is currently stubbed (pass-through). Activate real JWT verification. |
| **B — Mark a route @Public()** | A specific endpoint must be accessible without a token. |
| **C — Add Role-Based Access (@Roles)** | An endpoint should only be accessible by specific roles (e.g. SUPER_ADMIN). |

All three scenarios build on each other — complete A before B or C if the guard isn't active yet.

---

## Mandatory Rules

1. **`VERIFY_TOKEN` RMQ message** must exist in `RMQ_MESSAGES.AUTH` before the auth guard can work.
2. **`APP_GUARD`** in `gateway.module.ts` applies the auth guard globally — every route is protected by default.
3. **`@Public()`** is the escape hatch — it bypasses the auth guard for a single route.
4. **`@Roles()`** is an additional layer on top of auth — a user must be authenticated AND have the right role.
5. **Never hardcode role strings** — always use `UserRole` enum from `@shared/constants`.
6. **Never skip the `verifyToken` method in `user-svc`** — the gateway guard delegates token verification to the microservice.

---

## Scenario A — Activate the Auth Guard (Full JWT Protection)

Run all 6 steps in order.

### A1 — Add VERIFY_TOKEN to RMQ messages

File: `libs/shared/src/constants/rmq-messages.ts`

```typescript
export const RMQ_MESSAGES = {
  AUTH: {
    SIGN_UP:      'auth.sign_up',
    SIGN_IN:      'auth.sign_in',
    VERIFY_TOKEN: 'auth.verify_token',   // ← add this
  },
} as const;
```

### A2 — Restore the full AuthGuard

File: `apps/gateway/src/app/shared/guards/auth.guard.ts`

```typescript
import {
  CanActivate, ExecutionContext, Injectable, UnauthorizedException,
} from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { ClientProxy } from '@nestjs/microservices';
import { Inject } from '@nestjs/common';
import { firstValueFrom } from 'rxjs';
import { RMQ_MESSAGES, RMQ_QUEUES } from '@shared/constants';
import { IS_PUBLIC_KEY } from '../decorators/auth.decorator';

@Injectable()
export class AuthGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector,
    @Inject(RMQ_QUEUES.USER_SVC) private readonly userSvcClient: ClientProxy,
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    // ── Skip auth for routes decorated with @Public() ──────────────────────
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) return true;

    // ── Extract Bearer token from Authorization header ──────────────────────
    const request = context.switchToHttp().getRequest();
    const authHeader: string = request.headers?.authorization;

    if (!authHeader?.startsWith('Bearer ')) {
      throw new UnauthorizedException('Access token is required.');
    }

    const token = authHeader.split(' ')[1];
    if (!token) throw new UnauthorizedException('Access token is missing.');

    // ── Delegate verification to user-svc via RabbitMQ ─────────────────────
    try {
      const user = await firstValueFrom(
        this.userSvcClient.send(RMQ_MESSAGES.AUTH.VERIFY_TOKEN, { token }),
      );
      if (!user) throw new UnauthorizedException('Invalid or expired token.');
      request.user = user;   // attach verified user to request
      return true;
    } catch {
      throw new UnauthorizedException('Invalid or expired token.');
    }
  }
}
```

### A3 — Restore the @Public() decorator

File: `apps/gateway/src/app/shared/decorators/auth.decorator.ts`

```typescript
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';

/**
 * Mark a route as public — bypasses the AuthGuard.
 * Use on any sign-up / sign-in / forgot-password style endpoint.
 *
 * @example
 * @Public()
 * @Post('sign-up')
 * signUp() { ... }
 */
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

### A4 — Register AuthGuard globally in GatewayModule

File: `apps/gateway/src/app/gateway.module.ts`

```typescript
import { APP_FILTER, APP_GUARD } from '@nestjs/core';
import { AuthGuard } from './shared/guards/auth.guard';

@Module({
  // ...
  providers: [
    {
      provide: APP_GUARD,
      useClass: AuthGuard,      // ← applies to every route by default
    },
    {
      provide: APP_FILTER,
      useClass: AllExceptionsFilter,
    },
  ],
})
export class GatewayModule {}
```

### A5 — Add verifyToken handler in user-svc controller

File: `apps/user-svc/src/app/controllers/auth.controller.ts`

```typescript
@MessagePattern(RMQ_MESSAGES.AUTH.VERIFY_TOKEN)
verifyToken(@Payload() payload: { token: string }) {
  return this.authService.verifyToken(payload);
}
```

### A6 — Add verifyToken method in AuthService

File: `apps/user-svc/src/app/services/auth.service.ts`

```typescript
async verifyToken(payload: { token: string }) {
  try {
    let decoded: any;
    try {
      decoded = this.jwtService.verify(payload.token, {
        secret: this.configService.get<string>('JWT_SECRET'),
      });
    } catch {
      throw new UnauthorizedException(ERROR_MESSAGES.TOKEN_INVALID);
    }

    const user = await this.userRepository.findById(decoded.sub);
    if (!user)                                    throw new UnauthorizedException(ERROR_MESSAGES.TOKEN_INVALID);
    if ((user as any).isDeleted)                  throw new UnauthorizedException(ERROR_MESSAGES.USER_DELETED);
    if ((user as any).status === UserStatus.BLOCKED) throw new UnauthorizedException(ERROR_MESSAGES.USER_BLOCKED);

    return user;
  } catch (err) {
    throw new RpcException(err);
  }
}
```

Also add to `ERROR_MESSAGES` in `libs/shared/src/constants/messages.ts`:
```typescript
TOKEN_INVALID: 'Token is invalid or has expired.',
```

---

## Scenario B — Mark a Route as @Public()

Use this any time an endpoint must work without an Authorization header (sign-up, sign-in, forgot-password, email verification, etc.).

**Prerequisite:** Scenario A must be complete (guard must be active).

### In the gateway controller:

```typescript
import { Public } from '../shared/decorators/auth.decorator';

@Public()                          // ← add this decorator
@Post('sign-up')
@HttpCode(HttpStatus.CREATED)
signUp(@Body() dto: SignUpDto) {
  return firstValueFrom(this.client.send(RMQ_MESSAGES.AUTH.SIGN_UP, dto));
}
```

Rules:
- `@Public()` can go on a **method** (one endpoint) or on a **class** (all endpoints in that controller).
- A `@Public()` controller-level decorator exempts every route in that controller — use it only for fully public controllers (e.g. a public health-check controller).
- Do NOT put `@Public()` on controllers that mix public and protected routes — decorate individual methods instead.

---

## Scenario C — Restrict a Route to Specific Roles (@Roles)

Use this when a route should only be accessible by users with a specific role (e.g. only `SUPER_ADMIN` can list all users).

**Prerequisite:** Scenario A must be complete (auth guard must be active — `request.user` must be populated).

### C1 — Create the @Roles() decorator

File: `apps/gateway/src/app/shared/decorators/roles.decorator.ts`

```typescript
import { SetMetadata } from '@nestjs/common';
import { UserRole } from '@shared/constants';

export const ROLES_KEY = 'roles';

/**
 * Restrict a route to one or more user roles.
 * The user must be authenticated (pass AuthGuard) AND have one of the specified roles.
 *
 * @example
 * @Roles(UserRole.SUPER_ADMIN)
 * @Get()
 * findAll() { ... }
 *
 * @example — multiple roles allowed
 * @Roles(UserRole.SUPER_ADMIN, UserRole.ORG_ADMIN)
 * @Patch(':id/status')
 * changeStatus() { ... }
 */
export const Roles = (...roles: UserRole[]) => SetMetadata(ROLES_KEY, roles);
```

### C2 — Create the RolesGuard

File: `apps/gateway/src/app/shared/guards/roles.guard.ts`

```typescript
import {
  CanActivate, ExecutionContext, ForbiddenException, Injectable,
} from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { UserRole } from '@shared/constants';
import { ROLES_KEY } from '../decorators/roles.decorator';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    // No @Roles() decorator — any authenticated user can access
    const requiredRoles = this.reflector.getAllAndOverride<UserRole[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!requiredRoles || requiredRoles.length === 0) return true;

    const { user } = context.switchToHttp().getRequest();

    // user is set by AuthGuard — if it's missing, AuthGuard already rejected the request
    if (!user) throw new ForbiddenException('Access denied.');

    const hasRole = requiredRoles.includes(user.role as UserRole);
    if (!hasRole) throw new ForbiddenException('You do not have permission to access this resource.');

    return true;
  }
}
```

### C3 — Register RolesGuard globally in GatewayModule

File: `apps/gateway/src/app/gateway.module.ts`

```typescript
import { APP_FILTER, APP_GUARD } from '@nestjs/core';
import { AuthGuard } from './shared/guards/auth.guard';
import { RolesGuard } from './shared/guards/roles.guard';

providers: [
  { provide: APP_GUARD, useClass: AuthGuard   },  // runs first — sets request.user
  { provide: APP_GUARD, useClass: RolesGuard  },  // runs second — checks user.role
  { provide: APP_FILTER, useClass: AllExceptionsFilter },
],
```

> **Order matters:** `AuthGuard` must be registered BEFORE `RolesGuard` so `request.user` is populated before the role check runs.

### C4 — Use @Roles() on a controller method

```typescript
import { Roles } from '../shared/decorators/roles.decorator';
import { UserRole } from '@shared/constants';

// Only SUPER_ADMIN
@Roles(UserRole.SUPER_ADMIN)
@Get()
findAllUsers() { ... }

// SUPER_ADMIN or ORG_ADMIN
@Roles(UserRole.SUPER_ADMIN, UserRole.ORG_ADMIN)
@Patch(':id/status')
changeStatus() { ... }

// No @Roles() — any authenticated user (AuthGuard still applies)
@Get('me')
getProfile() { ... }

// No auth at all — combine @Public() with no @Roles()
@Public()
@Post('sign-in')
signIn() { ... }
```

---

## Full Access Matrix

| Decorator combo | Who can access |
|---|---|
| `@Public()` | Anyone — no token required |
| _(no decorators)_ | Any authenticated user (valid token) |
| `@Roles(UserRole.X)` | Authenticated users with role X only |
| `@Roles(UserRole.X, UserRole.Y)` | Authenticated users with role X or Y |
| `@Public()` + `@Roles(...)` | ⚠️ Don't combine — `@Public()` bypasses auth entirely, so `@Roles()` would never run |

---

## File Checklist

### Scenario A (Enable Auth Guard)
- [ ] `RMQ_MESSAGES.AUTH.VERIFY_TOKEN` added to `rmq-messages.ts`
- [ ] `ERROR_MESSAGES.TOKEN_INVALID` added to `messages.ts`
- [ ] `auth.guard.ts` fully restored (uses `VERIFY_TOKEN` + sets `request.user`)
- [ ] `auth.decorator.ts` exports `IS_PUBLIC_KEY` and `Public`
- [ ] `APP_GUARD → AuthGuard` registered in `gateway.module.ts`
- [ ] `verifyToken` `@MessagePattern` added to `user-svc` auth controller
- [ ] `verifyToken` method added to `user-svc` auth service

### Scenario B (Public routes)
- [ ] `@Public()` added to every sign-up/sign-in/forgot-password/verify-email style endpoint

### Scenario C (Role-based access)
- [ ] `roles.decorator.ts` created with `@Roles()` and `ROLES_KEY`
- [ ] `roles.guard.ts` created — reads `ROLES_KEY`, checks `request.user.role`
- [ ] `APP_GUARD → RolesGuard` registered AFTER `AuthGuard` in `gateway.module.ts`
- [ ] `@Roles(UserRole.X)` applied to restricted endpoints

---

## Token-Saving Tips

- Do Scenario A once for the whole project — it's a one-time activation, not per-endpoint.
- Scenario B is just adding one decorator line to existing controller methods — no new files needed.
- Scenario C requires two new files (`roles.decorator.ts`, `roles.guard.ts`) plus one gateway module change — copy the templates above directly.
- Never re-read `gateway.module.ts` in full — just grep for `APP_GUARD` to find the right insertion point.
