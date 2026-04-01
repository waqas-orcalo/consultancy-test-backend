---
name: make-api
description: >
  Use this skill whenever the user wants to add a new API endpoint, route, controller, or service method to the AAC backend project.
  Triggers include: "add endpoint", "create API", "add route", "new controller", "add service method", "make a CRUD for", "add [feature] API".
  ALWAYS use this skill before writing any controller, service, or RMQ handler — it enforces the project's mandatory patterns.
---

# make-api Skill

Strictly follow every step below. Do not skip steps or invent patterns not shown here.

---

## Mandatory Rules (Non-Negotiable)

1. **No hardcoded strings in routes or message patterns** — always use constants from `@shared/constants`.
2. **No direct Mongoose model usage in services** — always inject and use a repository that extends `AbstractRepository`.
3. **No plain `throw new Error()`** — in microservices throw `new RpcException(err)`; in gateway use NestJS HTTP exceptions.
4. **All user-facing strings** (success/error messages) must come from `SUCCESS_MESSAGES` / `ERROR_MESSAGES` in `@shared/constants`.
5. **All imports across app boundaries** use path aliases (`@shared`, `@shared/constants`, `@shared/dto`) — never relative `../../../libs/...` paths.

---

## Step-by-Step Checklist

Work through these in order. Mark each done before moving to the next.

### Step 1 — Add RMQ message constant

File: `libs/shared/src/constants/rmq-messages.ts`

```typescript
export const RMQ_MESSAGES = {
  // existing entries...

  FEATURE_NAME: {
    CREATE:   'feature_name.create',
    FIND_ALL: 'feature_name.find_all',
    FIND_ONE: 'feature_name.find_one',
    UPDATE:   'feature_name.update',
    DELETE:   'feature_name.delete',
  },
} as const;
```

Rules:
- Pattern format: `<domain>.<action>` — all lowercase with underscores.
- Add only the messages needed for THIS feature — do not add unused patterns.
- Export from `libs/shared/src/constants/index.ts` (already re-exported via `export * from './rmq-messages'`).

---

### Step 2 — Add success/error messages

File: `libs/shared/src/constants/messages.ts`

```typescript
export const SUCCESS_MESSAGES = {
  // existing...
  FEATURE_CREATED: 'Feature created successfully.',
  FEATURE_FETCHED: 'Feature fetched successfully.',
  FEATURES_FETCHED: 'Features fetched successfully.',
  FEATURE_UPDATED: 'Feature updated successfully.',
  FEATURE_DELETED: 'Feature deleted successfully.',
};

export const ERROR_MESSAGES = {
  // existing...
  FEATURE_NOT_FOUND: 'Feature not found.',
};
```

---

### Step 3 — Create DTO(s)

Directory: `libs/shared/src/dto/<feature>/`

**create-feature.dto.ts**
```typescript
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';
import { IsNotEmpty, IsOptional, IsString, MaxLength } from 'class-validator';

export class CreateFeatureDto {
  @ApiProperty({ example: 'Example value' })
  @IsNotEmpty()
  @IsString()
  @MaxLength(100)
  name: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsString()
  description?: string;
}
```

**update-feature.dto.ts**
```typescript
import { PartialType } from '@nestjs/swagger';
import { CreateFeatureDto } from './create-feature.dto';

export class UpdateFeatureDto extends PartialType(CreateFeatureDto) {}
```

Then export from `libs/shared/src/dto/index.ts`:
```typescript
export * from './<feature>/create-feature.dto';
export * from './<feature>/update-feature.dto';
```

---

### Step 4 — Create Gateway Controller

File: `apps/gateway/src/app/controllers/<feature>.controller.ts`

```typescript
import {
  Body, Controller, Delete, Get, HttpCode, HttpStatus,
  Inject, Param, Patch, Post, Query,
} from '@nestjs/common';
import { ClientProxy } from '@nestjs/microservices';
import { ApiBearerAuth, ApiOperation, ApiParam, ApiTags } from '@nestjs/swagger';
import { firstValueFrom } from 'rxjs';
import {
  RMQ_MESSAGES, RMQ_QUEUES,
  CreateFeatureDto, UpdateFeatureDto, PaginationDto,
} from '@shared';

@ApiTags('Feature')
@ApiBearerAuth('access-token')
@Controller('features')                         // ← route string is the only allowed hardcode
export class FeatureController {
  constructor(
    @Inject(RMQ_QUEUES.USER_SVC) private readonly client: ClientProxy,
  ) {}

  @Post()
  @HttpCode(HttpStatus.CREATED)
  @ApiOperation({ summary: 'Create a new feature' })
  create(@Body() dto: CreateFeatureDto) {
    return firstValueFrom(this.client.send(RMQ_MESSAGES.FEATURE_NAME.CREATE, dto));
  }

  @Get()
  @ApiOperation({ summary: 'List all features' })
  findAll(@Query() pagination: PaginationDto) {
    return firstValueFrom(this.client.send(RMQ_MESSAGES.FEATURE_NAME.FIND_ALL, { pagination }));
  }

  @Get(':id')
  @ApiParam({ name: 'id' })
  @ApiOperation({ summary: 'Get one feature by ID' })
  findOne(@Param('id') id: string) {
    return firstValueFrom(this.client.send(RMQ_MESSAGES.FEATURE_NAME.FIND_ONE, { id }));
  }

  @Patch(':id')
  @ApiParam({ name: 'id' })
  @ApiOperation({ summary: 'Update a feature' })
  update(@Param('id') id: string, @Body() dto: UpdateFeatureDto) {
    return firstValueFrom(this.client.send(RMQ_MESSAGES.FEATURE_NAME.UPDATE, { id, ...dto }));
  }

  @Delete(':id')
  @HttpCode(HttpStatus.OK)
  @ApiParam({ name: 'id' })
  @ApiOperation({ summary: 'Delete a feature' })
  remove(@Param('id') id: string) {
    return firstValueFrom(this.client.send(RMQ_MESSAGES.FEATURE_NAME.DELETE, { id }));
  }
}
```

Then register in `apps/gateway/src/app/gateway.module.ts`:
```typescript
controllers: [AuthController, FeatureController],   // add here
```

---

### Step 5 — Create Microservice Controller

File: `apps/user-svc/src/app/controllers/<feature>.controller.ts`

```typescript
import { Controller } from '@nestjs/common';
import { MessagePattern, Payload } from '@nestjs/microservices';
import { RMQ_MESSAGES } from '@shared/constants';
import { FeatureService } from '../services/feature.service';
import { CreateFeatureDto, UpdateFeatureDto, PaginationDto } from '@shared';

@Controller()
export class FeatureController {
  constructor(private readonly featureService: FeatureService) {}

  @MessagePattern(RMQ_MESSAGES.FEATURE_NAME.CREATE)
  create(@Payload() dto: CreateFeatureDto) {
    return this.featureService.create(dto);
  }

  @MessagePattern(RMQ_MESSAGES.FEATURE_NAME.FIND_ALL)
  findAll(@Payload() payload: { pagination: PaginationDto }) {
    return this.featureService.findAll(payload);
  }

  @MessagePattern(RMQ_MESSAGES.FEATURE_NAME.FIND_ONE)
  findOne(@Payload() payload: { id: string }) {
    return this.featureService.findOne(payload);
  }

  @MessagePattern(RMQ_MESSAGES.FEATURE_NAME.UPDATE)
  update(@Payload() payload: { id: string } & UpdateFeatureDto) {
    return this.featureService.update(payload);
  }

  @MessagePattern(RMQ_MESSAGES.FEATURE_NAME.DELETE)
  remove(@Payload() payload: { id: string }) {
    return this.featureService.remove(payload);
  }
}
```

---

### Step 6 — Create Microservice Service

> ⚠️ Before writing any repository call, read `.claude/skills/use-abstract-repo/SKILL.md`.
> It lists the exact method names and signatures. Wrong method names cause TypeScript build errors.
> Key reminders: the list method is `find()` NOT `findAll()`; `softDelete()` takes `{ _id: id }` NOT a bare string.

File: `apps/user-svc/src/app/services/<feature>.service.ts`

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
      if (search) {
        filter.$or = [{ name: { $regex: search, $options: 'i' } }];
      }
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

### Step 7 — Register in microservice module

File: `apps/user-svc/src/app/user-svc.module.ts`

```typescript
controllers: [AuthController, FeatureController],   // add controller
providers:   [AuthService,    FeatureService],       // add service
```

---

### Step 8 — Verify

Run these mental checks before finishing:
- [ ] No raw strings in `MessagePattern()` or `ClientProxy.send()` — only `RMQ_MESSAGES.*` constants
- [ ] No `Model<T>` injected anywhere in services — only repository classes
- [ ] All error messages from `ERROR_MESSAGES.*`
- [ ] All success messages from `SUCCESS_MESSAGES.*`
- [ ] DTO exported from `libs/shared/src/dto/index.ts`
- [ ] Controller registered in gateway module
- [ ] Controller + service registered in microservice module
- [ ] Soft-delete used (`softDelete`) — never hard `deleteOne` on user-facing entities

---

## Response Shape (Always Return This)

```typescript
// Success
{ success: true,  message: SUCCESS_MESSAGES.XXX, data: <payload> }

// Success with pagination
{ success: true,  message: SUCCESS_MESSAGES.XXX, data: [...], meta: { total, page, limit } }

// Error (thrown as RpcException — gateway filter converts to HTTP)
throw new RpcException(new NotFoundException(ERROR_MESSAGES.XXX))
```

---

## Token-Saving Tips

- Read only the files you need to change — do not re-read the whole project.
- Check `RMQ_MESSAGES` and `ERROR_MESSAGES` first — add only what's missing.
- Copy the service template above and do a find-replace on `Feature`/`feature`.
- Never regenerate files that don't need changes.
