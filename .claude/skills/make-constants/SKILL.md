---
name: make-constants
description: >
  Use this skill whenever the user wants to add enums, error messages, success messages, RMQ message patterns, queue names,
  route path constants, or any other shared constant to the AAC backend project.
  Triggers include: "add enum", "add constant", "add error message", "add success message", "add RMQ message",
  "add queue", "add route constant", "where do I put this string", "hardcoded string", "magic string".
  ALWAYS use this skill before writing any new string literal that will be reused across files.
---

# make-constants Skill

Every reusable string in the codebase lives in `libs/shared/src/constants/`. Nothing is hardcoded.
Follow the correct file for each type of constant below.

---

## Mandatory Rules

1. **No raw strings** in `@MessagePattern()`, `ClientProxy.send()`, route decorators (`@Controller`, `@Get`, etc.), or error/success messages.
2. **No inline enum values** — always reference the enum member (e.g. `UserStatus.ACTIVE`, not `'ACTIVE'`).
3. **All constants are `as const`** where applicable to get narrowest TypeScript types.
4. **Always export** new constants through the barrel (`constants/index.ts`) — which already does `export * from each file`.

---

## File Map — Which File for Which Constant?

| What you're adding | File |
|---|---|
| User roles, statuses, types, genders | `enums.ts` |
| New domain entity status/type | `enums.ts` |
| RabbitMQ message pattern strings | `rmq-messages.ts` |
| RabbitMQ queue names | `rmq-messages.ts` (`RMQ_QUEUES`) |
| User-facing success strings | `messages.ts` (`SUCCESS_MESSAGES`) |
| User-facing error strings | `messages.ts` (`ERROR_MESSAGES`) |
| HTTP route path segments | `endpoints.ts` (create if needed) |

---

## 1. Enums (`enums.ts`)

```typescript
// ── New entity status ──────────────────────────────────────────────────────
export enum FeatureStatus {
  ACTIVE   = 'ACTIVE',
  INACTIVE = 'INACTIVE',
}

// ── New entity type ────────────────────────────────────────────────────────
export enum FeatureType {
  TYPE_A = 'TYPE_A',
  TYPE_B = 'TYPE_B',
}
```

Usage rules:
- Values MUST be `SCREAMING_SNAKE_CASE` strings equal to the key name.
- Use in Mongoose `@Prop({ enum: FeatureStatus })` — never pass the enum object as a raw array.
- Use in DTO `@IsEnum(FeatureStatus)` validators.

---

## 2. RMQ Message Patterns (`rmq-messages.ts`)

```typescript
export const RMQ_MESSAGES = {
  // existing groups...

  FEATURE: {
    CREATE:   'feature.create',
    FIND_ALL: 'feature.find_all',
    FIND_ONE: 'feature.find_one',
    UPDATE:   'feature.update',
    DELETE:   'feature.delete',
  },
} as const;
```

Naming rules:
- Group key: `UPPER_SNAKE_CASE` noun matching the domain (e.g. `FEATURE`, `ORDER`, `PAYMENT`).
- Pattern string: `<domain>.<action>` — all lowercase, underscores only (e.g. `'feature.find_all'`).
- Keep alphabetical order within groups for easy scanning.

```typescript
// Queue names live in the same file:
export const RMQ_QUEUES = {
  USER_SVC:    'USER_SVC_QUEUE',
  FEATURE_SVC: 'FEATURE_SVC_QUEUE',   // ← add new queue here
} as const;
```

---

## 3. Success & Error Messages (`messages.ts`)

```typescript
export const SUCCESS_MESSAGES = {
  // existing...
  FEATURE_CREATED:  'Feature created successfully.',
  FEATURE_FETCHED:  'Feature fetched successfully.',
  FEATURES_FETCHED: 'Features fetched successfully.',
  FEATURE_UPDATED:  'Feature updated successfully.',
  FEATURE_DELETED:  'Feature deleted successfully.',
};

export const ERROR_MESSAGES = {
  // existing...
  FEATURE_NOT_FOUND:     'Feature not found.',
  FEATURE_ALREADY_EXISTS: 'A feature with this name already exists.',
};
```

Message style rules:
- Success messages: `"<Entity> <past-tense verb> successfully."` — sentence case, period at end.
- Error messages: `"<Entity> <issue>."` — sentence case, period at end.
- Never include variable data (IDs, names) in these constants — they are static templates.

---

## 4. HTTP Route Constants (`endpoints.ts`) — create if missing

When the same route path is referenced in multiple places, extract it:

```typescript
// libs/shared/src/constants/endpoints.ts
export const ENDPOINTS = {
  AUTH: {
    BASE:       'auth',
    SIGN_UP:    'sign-up',
    SIGN_IN:    'sign-in',
  },
  USERS: {
    BASE:       'users',
    ME:         'me',
    BY_ID:      ':id',
    STATUS:     ':id/status',
  },
  FEATURE: {
    BASE:       'features',
    BY_ID:      ':id',
  },
} as const;
```

Usage in controller:
```typescript
import { ENDPOINTS } from '@shared/constants';

@Controller(ENDPOINTS.FEATURE.BASE)
export class FeatureController {
  @Get(ENDPOINTS.FEATURE.BY_ID)
  findOne(@Param('id') id: string) { ... }
}
```

> Note: For simple projects, the route string in `@Controller('features')` is the ONE acceptable hardcode.
> Only create `endpoints.ts` when the same path string appears in 2+ places.

---

## 5. Barrel Export (`constants/index.ts`)

All constants files are already exported via:
```typescript
export * from './enums';
export * from './rmq-messages';
export * from './messages';
// export * from './endpoints';   ← uncomment / add when file is created
```

No changes needed here unless you create a new constants file.

---

## Token-Saving Tips

- Open only the one constants file you need to edit — not all four.
- Append new entries at the end of the relevant object/enum — no need to alphabetise unless the file has a clear order.
- Never duplicate a constant — search the file first with Grep before adding.
