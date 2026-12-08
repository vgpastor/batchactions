# Public API surface and breaking-change policy

> Read before changing any export, public type or facade signature.

## Public API Surface

### `@batchactions/core`

- `BatchEngine` class + `BatchEngineConfig`, `ValidateFn` types — includes `fromRecords()` for direct in-memory processing
- Domain model types: `JobState`, `JobConfig`, `JobProgress`, `JobSummary`, `ProcessedRecord`, `RawRecord`, `ParsedRecord`, `RecordStatus`, `Batch`, `ValidationResult`, `ValidationError`, `ErrorSeverity`, `ErrorCategory`
- `JobStatus` and `BatchStatus` value enums (runtime exports)
- `JobStatusResult` type (return type of `getStatus()`)
- `ChunkOptions`, `ChunkResult` types (for `processChunk()`)
- `JobHooks`, `HookContext` types (lifecycle hooks port)
- Port interfaces: `DataSource`, `StateStore`, `RecordProcessorFn`, `ProcessingContext`
- Distributed types: `DistributedStateStore`, `BatchReservation`, `ClaimBatchResult`, `DistributedJobStatus`
- Domain events: `JobStartedEvent`, `JobCompletedEvent`, `JobPausedEvent`, `JobAbortedEvent`, `JobFailedEvent`, `JobProgressEvent`, `BatchStartedEvent`, `BatchCompletedEvent`, `BatchFailedEvent`, `RecordProcessedEvent`, `RecordFailedEvent`, `RecordRetriedEvent`, `ChunkCompletedEvent`, `BatchClaimedEvent`, `DistributedPreparedEvent`
- Domain services: `BatchSplitter`, `EventBus`, `JobContext`
- Helper functions: `hasErrors()`, `getWarnings()`, `getErrors()`, `validResult()`, `invalidResult()`, `isEmptyRow()`
- Record functions: `createPendingRecord()`, `markRecordValid()`, `markRecordInvalid()`, `markRecordFailed()`
- Built-in sources: `BufferSource`, `FilePathSource`, `StreamSource`, `UrlSource`
- Built-in state stores: `InMemoryStateStore`, `FileStateStore`

### `@batchactions/import`

- `BulkImport` class + `BulkImportConfig`, `GenerateTemplateOptions` types
- Schema types: `SchemaDefinition`, `FieldDefinition`, `FieldType`, `ValidationFieldResult`, `PreviewResult`
- `SchemaValidator` domain service
- Ports: `SourceParser`, `ParserOptions`, `DuplicateChecker`, `DuplicateCheckResult`
- Built-in parsers: `CsvParser`, `JsonParser`, `XmlParser`
- Re-exports commonly used types from `@batchactions/core` for convenience

### `@batchactions/distributed`

- `DistributedImport` class + `DistributedImportConfig`
- `PrepareResult`, `DistributedBatchResult`, `DistributedBatchConfig` types
- Re-exports core distributed types

### `@batchactions/state-sequelize`

- `SequelizeStateStore` class + `SequelizeStateStoreOptions`

### `@batchactions/state-prisma`

- `PrismaStateStore` class + `PrismaStateStoreOptions`
- `PrismaBatchactionsClient` interface (minimal PrismaClient contract)
- Row types: `BatchactionsJobRow`, `BatchactionsRecordRow`, `BatchactionsBatchRow`
- CLI helper: `npx batchactions-prisma init` to inject models into user's schema

## Breaking Changes Policy

**NEVER remove or change public API directly.** Always deprecate first (`@deprecated` + runtime `console.warn`), then remove in the next major version.
