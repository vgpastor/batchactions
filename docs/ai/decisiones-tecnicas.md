# Technical decisions and scope boundaries

> Read before implementing streaming, pause/resume, retries, events or validation, or when judging whether something is in scope.

## Technical Decisions

- **Streaming obligatory**: Never load the entire file in memory. Use `AsyncIterable` / `ReadableStream` to process record by record. Handles files with millions of records.
- **AbortController for pause/resume**: Native `AbortController` for cancellation signals. Pause is implemented by resolving a Promise that stays pending until `resume()`.
- **Typed Event Emitter**: No `any`. Each event has its own payload type via discriminated unions.
- **Zero dependencies in domain**: Domain layers have NO external dependencies. Adapters (infrastructure) may use PapaParse, fast-xml-parser, etc.
- **ID generation**: `crypto.randomUUID()` (native Node 20+ and modern browsers).
- **Error boundaries**: Each batch runs inside try/catch. A failing batch does not stop others when `continueOnError: true`. Consumer processor errors are captured in the record, never propagated to the engine.
- **Retry with exponential backoff**: `maxRetries` and `retryDelayMs` config options. Only processor failures are retried. Backoff formula: `retryDelayMs * 2^(attempt - 1)`. Each retry emits a `record:retried` event.
- **Transformed data flow**: `ValidationResult.parsed` carries transformed data from the validation pipeline back to the engine, so `SchemaValidator` transforms are applied before the processor receives records.
- **DuplicateChecker via hooks**: Since `ValidateFn` in core is synchronous, the async `DuplicateChecker` port is integrated through the `afterValidate` lifecycle hook in `BulkImport.buildHooks()`.
- **Vitest aliases for dev**: Each package's `vitest.config.ts` maps workspace dependencies to source TypeScript, bypassing the need to build before testing.

## Scope Boundaries

- Does NOT expose HTTP endpoints. It is a library, not a server.
- Does NOT have a UI. Logic and data only.
- Does NOT choose a database. The consumer decides via the processor callback.
- Does NOT parse binary formats (Excel, etc.). Text only: CSV, JSON, XML.
- Does NOT do automatic column mapping. The schema defines expectations.
- Does NOT retain data in memory. Records pass through the callback and are discarded once processed (except what the StateStore persists).
