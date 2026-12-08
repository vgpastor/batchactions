# Current state and known gaps

> Read to see what is already implemented and what remains open.

## Current State & Known Gaps

Monorepo refactored from `@bulkimport/core` to `@batchactions` with 4 packages. All packages at version `0.0.2`.

### Implemented

**@batchactions/core:**
- Streaming batch processing — `start()` parses lazily and processes batch-by-batch.
- `maxConcurrentBatches` — real batch concurrency via `Promise.race` pool. Default: 1 (sequential).
- O(1) progress tracking, batch lookup, and record upsert in state stores.
- Memory release — `clearBatchRecords()` frees record data after each batch completes.
- Memory-safe failed records — `getFailedRecords()` delegates to StateStore.
- Full StateStore integration — persists records and batch transitions for crash recovery.
- `BatchEngine.restore(jobId, config)` — static method to resume interrupted jobs.
- Pause/resume/abort with AbortController.
- Domain events with typed EventBus — handler errors are isolated.
- `onAny()` / `offAny()` wildcard event subscription.
- Deferred `job:started` event — emitted in the next microtask.
- Lifecycle hooks (`JobHooks`) — 4 optional async hooks: `beforeValidate`, `afterValidate`, `beforeProcess`, `afterProcess`.
- Retry mechanism — `maxRetries`, `retryDelayMs`, exponential backoff, `record:retried` event.
- `fromRecords()` — direct in-memory record processing bypassing `DataSource` + parser pipeline. Accepts arrays, sync iterables, and async iterables. All engine features (batching, concurrency, retries, hooks, events) work identically.
- `processChunk()` — serverless-friendly chunked processing with `maxRecords` and `maxDurationMs` limits.
- Extended error model — `ValidationError` with `severity`, `category`, `suggestion`, `metadata`. Warning-severity errors are non-blocking.
- Distributed processing types — `DistributedStateStore` port, `BatchReservation`, `ClaimBatchResult`, domain events.
- Built-in sources: `BufferSource`, `FilePathSource`, `StreamSource`, `UrlSource`.
- Built-in state stores: `InMemoryStateStore`, `FileStateStore`.

**@batchactions/import:**
- Full validation pipeline (string, number, boolean, date, email, array, custom validators).
- Array field type with configurable separator and `itemTransform`.
- Column aliases — case-insensitive header mapping via `resolveAliases()`.
- Unique field duplicate detection — cross-batch tracking, case-insensitive for strings.
- `DuplicateChecker` port — external duplicate detection via `afterValidate` hook.
- `BulkImport.generateTemplate(schema, options?)` — generate CSV template with example rows.
- `BulkImport.count()` — stream-count total records without modifying state.
- Preview with sampling.
- `skipEmptyRows` — shared `isEmptyRow()` function.
- Built-in parsers: `CsvParser`, `JsonParser`, `XmlParser`.
- JSDoc on all public API types and methods.

**@batchactions/distributed:**
- Two-phase model: `prepare()` (orchestrator) + `processWorkerBatch()` (N workers claim batches atomically).
- Recovery via `reclaimStaleBatches()`. Exactly-once completion via `tryFinalizeJob()`.

**@batchactions/state-sequelize:**
- Sequelize v6 adapter for `StateStore` + `DistributedStateStore` ports.
- Persists job state, records, and distributed batch metadata to SQL databases.
- Atomic batch claiming, optimistic locking, stale batch recovery, exactly-once job finalization.
- Tables: `batchactions_jobs`, `batchactions_records`, `batchactions_batches`.

**@batchactions/state-prisma:**
- Prisma v6/v7 adapter for `StateStore` + `DistributedStateStore` ports.
- Compatible with any Prisma-supported database (PostgreSQL, MySQL, MariaDB, SQLite, SQL Server, CockroachDB).
- User provides their own PrismaClient with batchactions models (dependency injection).
- CLI helper: `npx batchactions-prisma init` to inject models into user's schema.
- Atomic batch claiming with optimistic locking, stale batch recovery, exactly-once job finalization.
- JSON fields serialized as strings for cross-database compatibility (Json columns and String/TEXT columns).
- Tables: `batchactions_jobs`, `batchactions_records`, `batchactions_batches`.

**Monorepo:**
- npm workspaces with `packages/*` pattern.
- Shared `tsconfig.base.json` extended by all packages.
- ESLint 9 flat config + Prettier configured per package.
- `vitest.workspace.ts` at root for unified test runs.
- 515+ tests passing across all packages.

### Known Gaps

No major gaps remaining. See `todo.md` for the full backlog.
