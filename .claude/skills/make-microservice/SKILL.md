---
name: make-microservice
description: >
  Use this skill whenever the user wants to add a brand-new microservice to the AAC backend monorepo.
  Triggers include: "add microservice", "create service", "new service", "add [feature] service",
  "add [domain] microservice", "scaffold service", "create new app", "add [name]-svc".
  ALWAYS use this skill before creating any new app folder, main.ts, or NX project.json for a service.
  This skill covers every file that must exist for a microservice to build, run, and communicate
  correctly — missing any single step will break the build or RabbitMQ wiring.
---

# make-microservice Skill

Follow every step in order. Do not skip or reorder steps.
Replace every occurrence of `feature` / `Feature` / `FEATURE` / `feature-svc` with your actual service name.

---

## Naming Convention

| Form | Example |
|---|---|
| kebab-case (folder, Dockerfile) | `order-svc` |
| PascalCase (class names) | `OrderSvc` |
| UPPER_SNAKE (constants, queue) | `ORDER_SVC` |
| camelCase (variables) | `orderSvc` |

---

## Mandatory Rules (same as all other skills)

1. **No hardcoded strings** in `@MessagePattern()` or `ClientProxy.send()` — use `RMQ_MESSAGES.*`.
2. **No raw `Model<T>`** in services — always inject and use a repository extending `AbstractRepository`.
3. **Throw `RpcException`** for all errors inside microservice services.
4. **Use `@shared` path aliases** — never relative cross-lib imports.
5. **Consistent response shape**: `{ success, message, data }` / `{ success, message, data, meta }`.

---

## Step-by-Step Checklist

### Step 1 — Add Queue Name

File: `libs/shared/src/constants/rmq-messages.ts`

```typescript
export const RMQ_QUEUES = {
  USER_SVC:    'USER_SVC_QUEUE',
  FEATURE_SVC: 'FEATURE_SVC_QUEUE',   // ← add here
} as const;
```

Rule: queue name format is `<SERVICE_NAME>_QUEUE` — all caps, underscore separator.

---

### Step 2 — Add RMQ Message Patterns

In the same file (`rmq-messages.ts`), add the message group for this service:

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

Add only the messages needed — do not pre-create unused patterns.

---

### Step 3 — Create Directory Structure

```
apps/
└── feature-svc/
    ├── src/
    │   ├── main.ts
    │   └── app/
    │       ├── feature-svc.module.ts
    │       ├── controllers/
    │       │   └── feature.controller.ts
    │       └── services/
    │           └── feature.service.ts
    ├── project.json
    ├── tsconfig.json
    ├── tsconfig.app.json
    ├── tsconfig.spec.json
    └── jest.config.ts
```

---

### Step 4 — Create `main.ts`

File: `apps/feature-svc/src/main.ts`

```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe, Logger } from '@nestjs/common';
import { MicroserviceOptions, Transport } from '@nestjs/microservices';
import { ConfigService } from '@nestjs/config';
import { FeatureSvcModule } from './app/feature-svc.module';
import { RMQ_QUEUES } from '@shared/constants';

async function bootstrap() {
  const logger = new Logger('FeatureSvc');

  // Resolve config before wiring transport
  const appContext = await NestFactory.createApplicationContext(FeatureSvcModule);
  const configService = appContext.get(ConfigService);
  const rabbitmqUrl = configService.get<string>('RABBITMQ_URL', 'amqp://guest:guest@localhost:5672');
  await appContext.close();

  const app = await NestFactory.createMicroservice<MicroserviceOptions>(
    FeatureSvcModule,
    {
      transport: Transport.RMQ,
      options: {
        urls: [rabbitmqUrl],
        queue: RMQ_QUEUES.FEATURE_SVC,      // ← uses constant, never a raw string
        queueOptions: { durable: true },
        noAck: false,
        prefetchCount: 10,
      },
    },
  );

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
      transformOptions: { enableImplicitConversion: true },
    }),
  );

  await app.listen();
  logger.log(`🎯 feature-svc is listening on queue: ${RMQ_QUEUES.FEATURE_SVC}`);
}

bootstrap();
```

---

### Step 5 — Create Module

File: `apps/feature-svc/src/app/feature-svc.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { SharedModule } from '@shared';
import { FeatureController } from './controllers/feature.controller';
import { FeatureService } from './services/feature.service';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true, envFilePath: '.env' }),
    SharedModule,                    // gives access to all repositories + S3Service
  ],
  controllers: [FeatureController],
  providers:   [FeatureService],
})
export class FeatureSvcModule {}
```

If this service also needs JWT, add:
```typescript
import { JwtModule } from '@nestjs/jwt';
import { ConfigService } from '@nestjs/config';

JwtModule.registerAsync({
  imports: [ConfigModule],
  inject: [ConfigService],
  useFactory: (cs: ConfigService) => ({
    secret: cs.get<string>('JWT_SECRET'),
    signOptions: { expiresIn: cs.get('JWT_EXPIRES_IN', '7d') },
  }),
}),
```

---

### Step 6 — Create Microservice Controller

File: `apps/feature-svc/src/app/controllers/feature.controller.ts`

```typescript
import { Controller } from '@nestjs/common';
import { MessagePattern, Payload } from '@nestjs/microservices';
import { RMQ_MESSAGES } from '@shared/constants';
import { FeatureService } from '../services/feature.service';
import { CreateFeatureDto, UpdateFeatureDto, PaginationDto } from '@shared';

@Controller()
export class FeatureController {
  constructor(private readonly featureService: FeatureService) {}

  @MessagePattern(RMQ_MESSAGES.FEATURE.CREATE)
  create(@Payload() dto: CreateFeatureDto) {
    return this.featureService.create(dto);
  }

  @MessagePattern(RMQ_MESSAGES.FEATURE.FIND_ALL)
  findAll(@Payload() payload: { pagination: PaginationDto }) {
    return this.featureService.findAll(payload);
  }

  @MessagePattern(RMQ_MESSAGES.FEATURE.FIND_ONE)
  findOne(@Payload() payload: { id: string }) {
    return this.featureService.findOne(payload);
  }

  @MessagePattern(RMQ_MESSAGES.FEATURE.UPDATE)
  update(@Payload() payload: { id: string } & UpdateFeatureDto) {
    return this.featureService.update(payload);
  }

  @MessagePattern(RMQ_MESSAGES.FEATURE.DELETE)
  remove(@Payload() payload: { id: string }) {
    return this.featureService.remove(payload);
  }
}
```

---

### Step 7 — Create Service

> ⚠️ Before writing any repository call, read `.claude/skills/use-abstract-repo/SKILL.md`.
> It lists every exact method name and signature. Wrong calls cause TypeScript build errors.
> Key reminders: the list method is `find()` NOT `findAll()`; `softDelete()` takes `{ _id: id }` NOT a bare string.

File: `apps/feature-svc/src/app/services/feature.service.ts`

```typescript
import { Injectable, Logger, NotFoundException } from '@nestjs/common';
import { RpcException } from '@nestjs/microservices';
import {
  FeatureRepository,
  CreateFeatureDto, UpdateFeatureDto, PaginationDto,
  SUCCESS_MESSAGES, ERROR_MESSAGES,
} from '@shared';

@Injectable()
export class FeatureService {
  private readonly logger = new Logger(FeatureService.name);

  constructor(private readonly featureRepository: FeatureRepository) {}

  async create(dto: CreateFeatureDto) {
    try {
      const doc = await this.featureRepository.create(dto as any);
      return { success: true, message: SUCCESS_MESSAGES.FEATURE_CREATED, data: doc };
    } catch (err) {
      this.logger.error('create error', err);
      throw new RpcException(err);
    }
  }

  async findAll(payload: { pagination: PaginationDto }) {
    try {
      const { page = 1, limit = 10, sortBy = 'createdAt', sortOrder = 'DESC', search } = payload.pagination;
      const filter: any = { isDeleted: { $ne: true } };
      if (search) filter.$or = [{ name: { $regex: search, $options: 'i' } }];
      const sort: Record<string, 1 | -1> = { [sortBy]: sortOrder === 'ASC' ? 1 : -1 };
      const result = await this.featureRepository.findWithPagination(filter, page, limit, sort);
      return {
        success: true,
        message: SUCCESS_MESSAGES.FEATURES_FETCHED,
        data: result.data,
        meta: { total: result.total, page: result.page, limit: result.limit },
      };
    } catch (err) {
      this.logger.error('findAll error', err);
      throw new RpcException(err);
    }
  }

  async findOne(payload: { id: string }) {
    try {
      const doc = await this.featureRepository.findById(payload.id);
      if (!doc || (doc as any).isDeleted) throw new NotFoundException(ERROR_MESSAGES.FEATURE_NOT_FOUND);
      return { success: true, message: SUCCESS_MESSAGES.FEATURE_FETCHED, data: doc };
    } catch (err) {
      this.logger.error('findOne error', err);
      throw new RpcException(err);
    }
  }

  async update(payload: { id: string } & UpdateFeatureDto) {
    try {
      const { id, ...data } = payload;
      const doc = await this.featureRepository.updateById(id, data as any);
      if (!doc) throw new NotFoundException(ERROR_MESSAGES.FEATURE_NOT_FOUND);
      return { success: true, message: SUCCESS_MESSAGES.FEATURE_UPDATED, data: doc };
    } catch (err) {
      this.logger.error('update error', err);
      throw new RpcException(err);
    }
  }

  async remove(payload: { id: string }) {
    try {
      const doc = await this.featureRepository.softDelete({ _id: payload.id });
      if (!doc) throw new NotFoundException(ERROR_MESSAGES.FEATURE_NOT_FOUND);
      return { success: true, message: SUCCESS_MESSAGES.FEATURE_DELETED };
    } catch (err) {
      this.logger.error('remove error', err);
      throw new RpcException(err);
    }
  }
}
```

---

### Step 8 — Create `project.json` (NX config)

File: `apps/feature-svc/project.json`

```json
{
  "name": "feature-svc",
  "$schema": "../../node_modules/nx/schemas/project-schema.json",
  "sourceRoot": "apps/feature-svc/src",
  "projectType": "application",
  "tags": ["scope:feature-svc", "type:app"],
  "targets": {
    "build": {
      "executor": "@nx/webpack:webpack",
      "outputs": ["{options.outputPath}"],
      "defaultConfiguration": "production",
      "options": {
        "target": "node",
        "compiler": "tsc",
        "outputPath": "dist/apps/feature-svc",
        "main": "apps/feature-svc/src/main.ts",
        "tsConfig": "apps/feature-svc/tsconfig.app.json",
        "assets": [],
        "optimization": false,
        "outputHashing": "none",
        "sourceMap": true,
        "extractLicenses": false,
        "generatePackageJson": false
      },
      "configurations": {
        "development": { "optimization": false, "sourceMap": true },
        "production":  { "optimization": true, "extractLicenses": true, "inspect": false }
      }
    },
    "serve": {
      "executor": "@nx/js:node",
      "defaultConfiguration": "development",
      "options": { "buildTarget": "feature-svc:build" },
      "configurations": {
        "development": { "buildTarget": "feature-svc:build:development" },
        "production":  { "buildTarget": "feature-svc:build:production" }
      }
    },
    "lint": {
      "executor": "@nx/eslint:lint",
      "outputs": ["{options.outputFile}"],
      "options": { "lintFilePatterns": ["apps/feature-svc/**/*.ts"] }
    },
    "test": {
      "executor": "@nx/jest:jest",
      "outputs": ["{workspaceRoot}/coverage/{projectRoot}"],
      "options": { "jestConfig": "apps/feature-svc/jest.config.ts" }
    }
  }
}
```

---

### Step 9 — Create TypeScript Configs

**`apps/feature-svc/tsconfig.json`**
```json
{
  "extends": "../../tsconfig.base.json",
  "files": [],
  "include": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.spec.json" }
  ],
  "compilerOptions": { "esModuleInterop": true }
}
```

**`apps/feature-svc/tsconfig.app.json`**
```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "../../dist/out-tsc",
    "module": "commonjs",
    "target": "ES2021",
    "types": ["node"],
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true
  },
  "exclude": ["jest.config.ts", "src/**/*.spec.ts", "src/**/*.test.ts"],
  "include": ["src/**/*.ts"]
}
```

**`apps/feature-svc/tsconfig.spec.json`**
```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "../../dist/out-tsc",
    "module": "commonjs",
    "types": ["jest", "node"]
  },
  "include": ["jest.config.ts", "src/**/*.test.ts", "src/**/*.spec.ts", "src/**/*.d.ts"]
}
```

---

### Step 10 — Create Jest Config

File: `apps/feature-svc/jest.config.ts`

```typescript
export default {
  displayName: 'feature-svc',
  preset: '../../jest.preset.js',
  testEnvironment: 'node',
  transform: {
    '^.+\\.[tj]s$': ['ts-jest', { tsconfig: '<rootDir>/tsconfig.spec.json' }],
  },
  moduleFileExtensions: ['ts', 'js', 'html'],
  coverageDirectory: '../../coverage/apps/feature-svc',
  moduleNameMapper: {
    '^@shared$': '<rootDir>/../../libs/shared/src/index.ts',
    '^@shared/(.*)$': '<rootDir>/../../libs/shared/src/$1/index.ts',
  },
};
```

---

### Step 11 — Register RMQ Client in Gateway Module

File: `apps/gateway/src/app/gateway.module.ts`

```typescript
// 1. Add to ClientsModule.registerAsync([...])
{
  name: RMQ_QUEUES.FEATURE_SVC,            // ← uses constant
  imports: [ConfigModule],
  inject: [ConfigService],
  useFactory: (configService: ConfigService) => ({
    transport: Transport.RMQ,
    options: {
      urls: [configService.get<string>('RABBITMQ_URL', 'amqp://guest:guest@localhost:5672')],
      queue: RMQ_QUEUES.FEATURE_SVC,       // ← uses constant
      queueOptions: { durable: true },
      noAck: false,
      prefetchCount: 1,
    },
  }),
},

// 2. Add gateway controller to controllers: [...]
controllers: [AuthController, FeatureController],
```

---

### Step 12 — Create Gateway Controller

File: `apps/gateway/src/app/controllers/feature.controller.ts`

Follow the `make-api` skill (Step 4) for this file — inject `@Inject(RMQ_QUEUES.FEATURE_SVC)` as the client.

---

### Step 13 — Create Dockerfile

File: `Dockerfile.feature-svc`

```dockerfile
# ── Stage 1: Build ──────────────────────────────────────────────────────────
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json* pnpm-lock.yaml* ./
RUN npm install --frozen-lockfile 2>/dev/null || npm install
COPY . .
RUN npx nx build feature-svc --configuration=production

# ── Stage 2: Production ─────────────────────────────────────────────────────
FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist/apps/feature-svc ./dist/apps/feature-svc
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
ENV NODE_ENV=production
CMD ["node", "./dist/apps/feature-svc/main.js"]
```

---

### Step 14 — Add Start Script to `package.json`

File: `package.json` — add to `"scripts"`:

```json
"start:feature-svc": "nx serve feature-svc",
"build:feature-svc": "nx build feature-svc"
```

---

### Step 15 — Final Verification Checklist

- [ ] `RMQ_QUEUES.FEATURE_SVC` added to `rmq-messages.ts`
- [ ] `RMQ_MESSAGES.FEATURE.*` patterns added to `rmq-messages.ts`
- [ ] `main.ts` uses `RMQ_QUEUES.FEATURE_SVC` — no raw queue string
- [ ] Module imports `SharedModule` (for repository access)
- [ ] Controller uses `@MessagePattern(RMQ_MESSAGES.FEATURE.*)` — no raw strings
- [ ] Service injects repository — no `Model<T>` injection
- [ ] Service wraps all errors in `throw new RpcException(err)`
- [ ] Service uses `SUCCESS_MESSAGES.*` and `ERROR_MESSAGES.*`
- [ ] Service uses `softDelete` — never `deleteOne` for user-facing entities
- [ ] `project.json` created and references correct `main` path
- [ ] All three `tsconfig*.json` files created
- [ ] `jest.config.ts` created with `moduleNameMapper` for `@shared`
- [ ] Gateway `ClientsModule` updated with new client
- [ ] Gateway `controllers` array updated
- [ ] `Dockerfile.<service-name>` created
- [ ] `start:<service-name>` script added to root `package.json`

---

## Files Created Per New Microservice

| # | File | Description |
|---|---|---|
| 1 | `libs/shared/src/constants/rmq-messages.ts` | Add queue + message patterns |
| 2 | `apps/feature-svc/src/main.ts` | RMQ bootstrap |
| 3 | `apps/feature-svc/src/app/feature-svc.module.ts` | Root NestJS module |
| 4 | `apps/feature-svc/src/app/controllers/feature.controller.ts` | Message handlers |
| 5 | `apps/feature-svc/src/app/services/feature.service.ts` | Business logic |
| 6 | `apps/feature-svc/project.json` | NX build targets |
| 7 | `apps/feature-svc/tsconfig.json` | TS base config |
| 8 | `apps/feature-svc/tsconfig.app.json` | TS app config |
| 9 | `apps/feature-svc/tsconfig.spec.json` | TS test config |
| 10 | `apps/feature-svc/jest.config.ts` | Jest config |
| 11 | `apps/gateway/src/app/gateway.module.ts` | Register RMQ client + controller |
| 12 | `apps/gateway/src/app/controllers/feature.controller.ts` | HTTP → RMQ proxy |
| 13 | `Dockerfile.feature-svc` | Docker build |
| 14 | `package.json` | Add start/build scripts |

Total: **14 touch-points** — this skill ensures none are missed.

---

## Token-Saving Tips

- Write all 5 new files (`main.ts`, module, controller, service, project.json`) in parallel — they don't depend on each other.
- Use find-replace on the templates above — do not retype from scratch.
- Only read `gateway.module.ts` for the specific arrays you need to extend — do not re-read the whole file.
- The `tsconfig` and `jest.config.ts` files are identical across services except for the service name — copy and rename.
- After writing, run the final verification checklist mentally before presenting the result.
