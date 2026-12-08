# Design principles and coding conventions

> Read before writing new domain code, types, naming, or file layout.

## Design Principles

Strictly follow these principles in order of priority:

1. **Outside-In development (London School)** — Start from acceptance tests that describe behavior from the consumer's perspective, then drill into unit tests for domain logic. Use doubles for ports (interfaces), never for implementations.
2. **DDD** — Domain model is the core. Business rules live in `domain/`. No framework or infrastructure leaks into the domain. Respect bounded contexts and ubiquitous language: Job, Batch, Record, Schema, ValidationResult.
3. **SOLID** — Single responsibility per file/class. Depend on abstractions (ports), not concretions. Open for extension via new adapters.
4. **Clean Code** — Small functions, meaningful names, no comments that restate the code. No magic numbers or strings. Early returns over deep nesting.
5. **Immutability** — All types use `readonly`. Records transform through pure functions, never mutation.

## Coding Conventions

### TypeScript

- Strict mode: `strict`, `noUncheckedIndexedAccess`, `noImplicitReturns`, `noFallthroughCasesInSwitch`.
- Shared compiler options in `tsconfig.base.json` at monorepo root. Each package extends it.
- Use `type` imports (`import type { ... }`) for types that are erased at runtime.
- Prefer `interface` for object shapes, `type` for unions and intersections.
- Use `as const` objects + derived type for enums (see `JobStatus.ts`, `BatchStatus.ts`).
- No `any`. Use `unknown` when the type is genuinely unknown.
- No classes in domain model — use plain interfaces + factory functions (e.g., `createBatch()`, `createPendingRecord()`). Classes are acceptable for services (`SchemaValidator`) and infrastructure adapters.
- Barrel exports in `index.ts` only. No intermediate barrel files.

### Naming

- Files: PascalCase for types/classes (`JobStatus.ts`), camelCase for pure function modules if needed.
- Types/Interfaces: PascalCase, no `I` prefix.
- Functions: camelCase, verb-first (`createBatch`, `markRecordValid`, `canTransition`).
- Events: namespace:action format (`job:started`, `batch:completed`, `record:failed`).
- Constants: PascalCase object with `as const` (not SCREAMING_SNAKE).

### File structure

- One concept per file. `Record.ts` contains the record type and all its transition functions.
- Ports are one interface per file.
- Domain events are all in a single file (`DomainEvents.ts`) since they form a discriminated union.
