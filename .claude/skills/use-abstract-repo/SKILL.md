---
name: use-abstract-repo
description: >
  ALWAYS use this skill before writing or editing any service method that calls a repository in the AAC backend project.
  Triggers include: writing a service, calling repository methods, using find/update/delete on any repository,
  writing findAll, softDelete, deleteOne, updateById, or any repository call.
  This skill is the single source of truth for the AbstractRepository API — wrong method names or wrong
  argument types will cause TypeScript build errors that break the dev server.
---

# use-abstract-repo Skill

Every repository in this project extends `AbstractRepository<TDocument>`.
Before writing **any** service method that touches a repository, read the exact signatures below.
Do not guess — wrong method names or wrong argument types cause TypeScript build errors.

---

## Complete API Reference

```typescript
// ─── CREATE ────────────────────────────────────────────────────────────────
repo.create(data: Partial<TDocument>): Promise<TDocument>
// Returns a plain JS object (toObject() called internally) — no Mongoose metadata

// ─── FIND ONE ──────────────────────────────────────────────────────────────
repo.findOne(filterQuery: FilterQuery<TDocument>, projection?, options?): Promise<TDocument | null>
// Use for querying by any field (e.g. email, slug)

// ─── FIND BY ID ────────────────────────────────────────────────────────────
repo.findById(id: string | Types.ObjectId, projection?): Promise<TDocument | null>
// Use this when you have a MongoDB _id string — faster than findOne({ _id: id })

// ─── FIND MANY ─────────────────────────────────────────────────────────────
repo.find(filterQuery: FilterQuery<TDocument>, projection?, options?): Promise<TDocument[]>
// ❌ There is NO findAll() method — the method is called find()

// ─── FIND WITH PAGINATION ──────────────────────────────────────────────────
repo.findWithPagination(
  filterQuery: FilterQuery<TDocument>,
  page = 1,
  limit = 10,
  sort: Record<string, 1 | -1> = { createdAt: -1 },
  projection?,
): Promise<{ data: TDocument[]; total: number; page: number; limit: number }>

// ─── UPDATE ONE (by filter) ────────────────────────────────────────────────
repo.updateOne(filterQuery: FilterQuery<TDocument>, update: UpdateQuery<TDocument>, options?): Promise<TDocument | null>

// ─── UPDATE BY ID ──────────────────────────────────────────────────────────
repo.updateById(id: string | Types.ObjectId, update: UpdateQuery<TDocument>): Promise<TDocument | null>
// Use when you already have the _id — no need for a filter object

// ─── SOFT DELETE ───────────────────────────────────────────────────────────
repo.softDelete(filterQuery: FilterQuery<TDocument>, deletedBy?: string): Promise<TDocument | null>
// ❌ Does NOT accept a plain string id — must be a FilterQuery object
// Sets isDeleted=true, deletedAt=Date, deletedBy=? on the document

// ─── HARD DELETE (use sparingly) ───────────────────────────────────────────
repo.deleteOne(filterQuery: FilterQuery<TDocument>): Promise<boolean>

// ─── COUNT ─────────────────────────────────────────────────────────────────
repo.count(filterQuery: FilterQuery<TDocument>): Promise<number>

// ─── EXISTS ────────────────────────────────────────────────────────────────
repo.exists(filterQuery: FilterQuery<TDocument>): Promise<boolean>
```

---

## The Two Most Common Mistakes (what broke the build before)

### ❌ Mistake 1: calling `findAll()` — it does not exist
```typescript
// WRONG — TS2339: Property 'findAll' does not exist
await this.repo.findAll({ isDeleted: { $ne: true } });

// CORRECT — the method is called find()
await this.repo.find({ isDeleted: { $ne: true } });
```

### ❌ Mistake 2: passing a bare string to `softDelete()`
```typescript
// WRONG — TS2345: Argument of type 'string' is not assignable to FilterQuery
await this.repo.softDelete(id);

// CORRECT — wrap in a FilterQuery object
await this.repo.softDelete({ _id: id });
```

---

## Correct Service Method Templates

Copy these patterns exactly. Replace `Feature`/`feature` with your domain.

### create
```typescript
async create(dto: CreateFeatureDto) {
  try {
    const doc = await this.featureRepo.create(dto as any);
    return { success: true, message: SUCCESS_MESSAGES.FEATURE_CREATED, data: doc };
  } catch (err) {
    this.logger.error('create error', err);
    throw new RpcException(err);
  }
}
```

### findAll (list with optional filter)
```typescript
async findAll(filter?: Partial<{ field: string }>) {
  try {
    // ✅ use find(), NOT findAll()
    const docs = await this.featureRepo.find({ isDeleted: { $ne: true }, ...filter });
    return { success: true, message: SUCCESS_MESSAGES.FEATURES_FETCHED, data: docs };
  } catch (err) {
    this.logger.error('findAll error', err);
    throw new RpcException(err);
  }
}
```

### findAll with pagination
```typescript
async findAll(pagination: PaginationDto) {
  try {
    const { page = 1, limit = 10, sortBy = 'createdAt', sortOrder = 'DESC', search } = pagination;
    const filter: any = { isDeleted: { $ne: true } };
    if (search) filter.$or = [{ name: { $regex: search, $options: 'i' } }];
    const sort: Record<string, 1 | -1> = { [sortBy]: sortOrder === 'ASC' ? 1 : -1 };
    const result = await this.featureRepo.findWithPagination(filter, page, limit, sort);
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
```

### findOne
```typescript
async findOne(id: string) {
  try {
    // ✅ use findById() when you have an _id string
    const doc = await this.featureRepo.findById(id);
    if (!doc || (doc as any).isDeleted) throw new NotFoundException(ERROR_MESSAGES.FEATURE_NOT_FOUND);
    return { success: true, message: SUCCESS_MESSAGES.FEATURE_FETCHED, data: doc };
  } catch (err) {
    this.logger.error('findOne error', err);
    throw new RpcException(err);
  }
}
```

### update
```typescript
async update(id: string, dto: UpdateFeatureDto) {
  try {
    // ✅ updateById() takes a plain id string — no filter object needed
    const doc = await this.featureRepo.updateById(id, dto as any);
    if (!doc) throw new NotFoundException(ERROR_MESSAGES.FEATURE_NOT_FOUND);
    return { success: true, message: SUCCESS_MESSAGES.FEATURE_UPDATED, data: doc };
  } catch (err) {
    this.logger.error('update error', err);
    throw new RpcException(err);
  }
}
```

### remove (soft delete)
```typescript
async remove(id: string) {
  try {
    // ✅ softDelete() takes a FilterQuery — wrap _id in an object
    const doc = await this.featureRepo.softDelete({ _id: id });
    if (!doc) throw new NotFoundException(ERROR_MESSAGES.FEATURE_NOT_FOUND);
    return { success: true, message: SUCCESS_MESSAGES.FEATURE_DELETED, data: null };
  } catch (err) {
    this.logger.error('remove error', err);
    throw new RpcException(err);
  }
}
```

---

## Quick Reference Card

| Task                           | Correct call                                      | ❌ Wrong call              |
|--------------------------------|---------------------------------------------------|---------------------------|
| Get list of docs               | `repo.find({ ... })`                             | `repo.findAll({ ... })`   |
| Get doc by `_id` string        | `repo.findById(id)`                              | `repo.findOne(id)`        |
| Get doc by other field         | `repo.findOne({ email: '...' })`                 | —                         |
| Paginated list                 | `repo.findWithPagination(filter, page, limit)`   | —                         |
| Update by `_id` string         | `repo.updateById(id, update)`                    | —                         |
| Update by other field          | `repo.updateOne({ slug: '...' }, update)`        | —                         |
| Soft delete by `_id`           | `repo.softDelete({ _id: id })`                   | `repo.softDelete(id)`     |
| Hard delete (infra use only)   | `repo.deleteOne({ _id: id })`                    | —                         |
| Check existence                | `repo.exists({ email: '...' })`                  | —                         |
| Count matching docs            | `repo.count({ status: 'ACTIVE' })`               | —                         |

---

## Rules

- **Never call a method that is not in the table above** — it does not exist on `AbstractRepository`.
- **Never inject `Model<T>` directly in a service** — always go through the repository class.
- **Soft-delete is mandatory** for all user-facing entities — never call `deleteOne()` in product code.
- All repositories return **plain JS objects** (via `.lean()` or `.toObject()`) — never raw Mongoose Documents.
