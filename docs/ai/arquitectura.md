# Architecture details

> Read before creating or moving files across layers, or before changing imports or package dependencies.

## Architecture

Hexagonal Architecture (Ports & Adapters) with DDD tactical patterns, split across a monorepo.

### `@batchactions/core` — Generic batch engine

```
packages/core/src/
├── domain/
│   ├── model/        # Job, Batch, Record, ValidationResult, JobStatus, BatchStatus
│   ├── ports/        # DataSource, StateStore, DistributedStateStore, RecordProcessor, JobHooks
│   ├── events/       # DomainEvents (discriminated unions)
│   └── services/     # BatchSplitter
├── application/
│   ├── EventBus.ts
│   ├── JobContext.ts        # Mutable state holder shared across use cases
│   └── usecases/            # StartJob, ProcessChunk, PauseJob, ResumeJob, AbortJob, GetJobStatus
├── infrastructure/
│   ├── sources/     # BufferSource, FilePathSource, StreamSource, UrlSource
│   └── state/       # InMemoryStateStore, FileStateStore
└── BatchEngine.ts   # Generic batch engine — composition root
```

### `@batchactions/import` — Import-specific layer

```
packages/import/src/
├── domain/
│   ├── model/        # Schema, FieldDefinition, PreviewResult
│   ├── ports/        # SourceParser, DuplicateChecker
│   └── services/     # SchemaValidator
├── application/
│   └── usecases/     # PreviewImport
├── infrastructure/
│   └── parsers/      # CsvParser, JsonParser, XmlParser
└── BulkImport.ts     # Import facade — wraps BatchEngine with schema + parsers
```

### Layer rules

- `domain/` MUST NOT import from `application/`, `infrastructure/`, or external packages.
- `application/` may import from `domain/` only.
- `infrastructure/` implements `domain/ports/` interfaces and may use external packages.
- `BatchEngine.ts` / `BulkImport.ts` are composition roots — wire everything together.
- `index.ts` per package is the public API surface — every export is intentional.
- `@batchactions/import` depends on `@batchactions/core` (peer dependency).
- `@batchactions/distributed` depends on `@batchactions/core` and `@batchactions/import` (peer dependencies).
- `@batchactions/state-sequelize` depends on `@batchactions/core` and `sequelize` (peer dependencies).
- `@batchactions/state-prisma` depends on `@batchactions/core` (peer dependency). User provides their own PrismaClient with batchactions models.

### Key domain concepts

- **JobStatus**: Finite state machine with explicit valid transitions (`canTransition()`). Terminal states: COMPLETED, ABORTED, FAILED.
- **Batch**: Immutable grouping of records. Processed sequentially or concurrently.
- **ProcessedRecord**: Immutable record that progresses through statuses: pending → valid/invalid → processed/failed.
- **SchemaDefinition** (import): Declares fields with types, required flag, pattern, custom validator, transform, and default value.
- **Domain Events**: Typed with discriminated unions. `EventPayload<T>` extracts the correct event type.
- **ValidationResult**: Includes `isValid`, `errors`, and optional `parsed` field for carrying transformed data back to the engine.
