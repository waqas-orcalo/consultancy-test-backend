---
name: make-schema
description: >
  Use this skill whenever the user wants to add a new database model, Mongoose schema, or repository to the AAC backend project.
  Triggers include: "add schema", "create model", "new database entity", "add [entity] schema", "add [entity] table", "create [entity] collection",
  "add repository", "need a model for". ALWAYS use this skill before writing any schema, schema factory, or repository class.
---

# make-schema Skill

Follow every step in order. Do not skip any step.

---

## Mandatory Rules

1. **Every schema must extend `AbstractSchema`** — never write a standalone schema class.
2. **Every schema must use `@Schema({ versionKey: false, timestamps: true })`**.
3. **Enum values must come from `@shared/constants/enums`** — never inline string literals for status/role/type fields.
4. **Every schema must have its own Repository** extending `AbstractRepository<TDocument>`.
5. **Never inject `Model<T>` directly in a service** — use the repository.
6. **`select: false`** on all sensitive fields (passwords, tokens, secrets).
7. **Always add indexes** on fields used in queries (`email`, `status`, `createdAt`, foreign keys).
8. **Soft-delete fields** come free from `AbstractSchema` — never add them manually.

---

## Step-by-Step Checklist

### Step 1 — Add enum(s) if needed

File: `libs/shared/src/constants/enums.ts`

```typescript
export enum FeatureStatus {
  ACTIVE   = 'ACTIVE',
  INACTIVE = 'INACTIVE',
  DELETED  = 'DELETED',
}

export enum FeatureType {
  TYPE_A = 'TYPE_A',
  TYPE_B = 'TYPE_B',
}
```

Rules:
- Only add enums that will actually be used as `@Prop({ enum: EnumName })`.
- Export is automatic via `libs/shared/src/constants/index.ts`.

---

### Step 2 — Create the Schema

Directory: `libs/shared/src/schema/<domain>/`
File: `<entity>.schema.ts`

```typescript
import { Prop, Schema, SchemaFactory } from '@nestjs/mongoose';
import { HydratedDocument, SchemaTypes } from 'mongoose';
import { AbstractSchema } from '../abstract.schema';
import { FeatureStatus, FeatureType } from '../../constants/enums';

export type FeatureDocument = HydratedDocument<Feature>;

@Schema({ versionKey: false, timestamps: true })
export class Feature extends AbstractSchema {
  // ── Required string field ──────────────────────────────────────────────
  @Prop({ required: true, trim: true })
  name: string;

  // ── Optional string field ──────────────────────────────────────────────
  @Prop({ trim: true })
  description?: string;

  // ── Enum field ─────────────────────────────────────────────────────────
  @Prop({ enum: FeatureStatus, default: FeatureStatus.ACTIVE })
  status: string;

  // ── Enum field ─────────────────────────────────────────────────────────
  @Prop({ enum: FeatureType })
  type?: string;

  // ── Number field ───────────────────────────────────────────────────────
  @Prop({ default: 0 })
  count: number;

  // ── Boolean field ──────────────────────────────────────────────────────
  @Prop({ default: false })
  isActive: boolean;

  // ── ObjectId reference ─────────────────────────────────────────────────
  @Prop({ type: SchemaTypes.ObjectId, ref: 'User', required: true })
  createdBy: string;

  // ── Sensitive field (hidden by default) ────────────────────────────────
  @Prop({ select: false })
  secretToken?: string;

  // ── Nested object ──────────────────────────────────────────────────────
  @Prop({
    type: { key: String, value: String },
    _id: false,
  })
  metadata?: { key?: string; value?: string };

  // ── Array of ObjectIds ─────────────────────────────────────────────────
  @Prop({ type: [{ type: SchemaTypes.ObjectId, ref: 'OtherEntity' }], default: [] })
  relatedItems: string[];
}

export const FeatureSchema = SchemaFactory.createForClass(Feature);

// ── Indexes ──────────────────────────────────────────────────────────────
FeatureSchema.index({ status: 1 });
FeatureSchema.index({ createdBy: 1 });
FeatureSchema.index({ createdAt: -1 });
```

Only include the `@Prop` fields actually needed for the feature — do not copy every line above.

---

### Step 3 — Export from schema barrel

File: `libs/shared/src/schema/index.ts`

```typescript
export * from './abstract.schema';
export * from './user-account/user.schema';
export * from './<domain>/feature.schema';    // ← add this line
```

---

### Step 4 — Create Repository

File: `libs/shared/src/repositories/<feature>.repository.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import { AbstractRepository } from './abstract.repository';
import { Feature, FeatureDocument } from '../schema/<domain>/feature.schema';

@Injectable()
export class FeatureRepository extends AbstractRepository<FeatureDocument> {
  constructor(
    @InjectModel(Feature.name) private readonly featureModel: Model<FeatureDocument>,
  ) {
    super(featureModel);
  }

  // ── Add only queries that AbstractRepository does NOT already cover ─────

  // Example: find by a unique business key
  async findByName(name: string): Promise<FeatureDocument | null> {
    return this.model
      .findOne({ name, isDeleted: { $ne: true } })
      .lean<FeatureDocument>(true);
  }
}
```

`AbstractRepository` already provides:
`create`, `findOne`, `findById`, `find`, `findWithPagination`,
`updateOne`, `updateById`, `deleteOne`, `softDelete`, `count`, `exists`

Only add methods here if you need queries not covered above.

---

### Step 5 — Export from repository barrel

File: `libs/shared/src/repositories/index.ts`

```typescript
export * from './abstract.repository';
export * from './user.repository';
export * from './feature.repository';    // ← add this line
```

---

### Step 6 — Register in SharedModule

File: `libs/shared/src/shared.module.ts`

```typescript
// 1. Add to MongooseModule.forFeature([...])
MongooseModule.forFeature([
  { name: User.name,    schema: UserSchema },
  { name: Feature.name, schema: FeatureSchema },  // ← add
]),

// 2. Add to providers: [...]
providers: [
  UserRepository,
  FeatureRepository,   // ← add
  S3Service,
],

// 3. Add to exports: [...]
exports: [
  UserRepository,
  FeatureRepository,   // ← add
  S3Service,
],
```

Also add the import at the top:
```typescript
import { Feature, FeatureSchema } from './schema/<domain>/feature.schema';
import { FeatureRepository } from './repositories/feature.repository';
```

---

### Step 7 — Verify

- [ ] Schema class extends `AbstractSchema`
- [ ] `@Schema({ versionKey: false, timestamps: true })` present
- [ ] All enum `@Prop` use imported enum, not inline strings
- [ ] Sensitive fields have `select: false`
- [ ] Indexes declared for all queried fields
- [ ] Repository extends `AbstractRepository<XDocument>`
- [ ] `@InjectModel(Feature.name)` used — not a string literal
- [ ] Repository exported from `repositories/index.ts`
- [ ] Schema exported from `schema/index.ts`
- [ ] Both registered in `SharedModule` (forFeature + providers + exports)

---

## AbstractRepository Quick Reference

```typescript
// Already available — no need to implement:
create(data)                                        // insert one
findOne(filter, projection?, options?)              // find one (lean)
findById(id, projection?)                           // find by _id (lean)
find(filter, projection?, options?)                 // find many (lean)
findWithPagination(filter, page, limit, sort)       // paginated results
updateOne(filter, update, options?)                 // findOneAndUpdate
updateById(id, update)                              // findByIdAndUpdate
deleteOne(filter)                                   // hard delete (returns bool)
softDelete(filter, deletedBy?)                      // sets isDeleted=true
count(filter)                                       // countDocuments
exists(filter)                                      // boolean existence check
```

---

## Token-Saving Tips

- Read `abstract.schema.ts` once — don't re-read it for every schema.
- Copy the schema template above and replace `Feature`/`feature` — do not retype from scratch.
- Only add the `@Prop` fields actually needed for this entity.
- Only add repository methods that `AbstractRepository` doesn't already have.
- Do not re-read `SharedModule` unless you need to verify it — just append to the correct arrays.
