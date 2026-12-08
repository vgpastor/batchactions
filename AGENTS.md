# AGENTS.md — @batchactions monorepo

## Project Overview

Public npm monorepo for backend-agnostic batch data processing with schema validation, batch processing, and state management. Designed to be consumed by any TypeScript/JavaScript project regardless of framework or runtime. The core engine works in both Node.js and browsers.

### Packages

| Package | Description | Path |
|---------|-------------|------|
| `@batchactions/core` | Generic batch processing engine — state machine, events, ports, infrastructure adapters | `packages/core/` |
| `@batchactions/import` | Import-specific layer — schema validation, parsers (CSV/JSON/XML), template generation, `BulkImport` facade | `packages/import/` |
| `@batchactions/distributed` | Distributed multi-worker batch processing — prepare/claim/process model | `packages/distributed/` |
| `@batchactions/state-sequelize` | Sequelize v6 adapter for `StateStore` + `DistributedStateStore` ports | `packages/state-sequelize/` |
| `@batchactions/state-prisma` | Prisma v6/v7 adapter for `StateStore` + `DistributedStateStore` ports | `packages/state-prisma/` |

## Stack and structure

- TypeScript in strict mode, dual ESM + CJS build with tsup, Vitest, ESLint 9 flat config, Prettier, npm workspaces (`packages/*`), Node.js 20+.
- Repository root: `.github`, `examples`, `packages`.
- Each package is split into `domain/`, `application/`, `infrastructure/`; `BatchEngine.ts` and `BulkImport.ts` are the composition roots.

## Essential commands

```bash
npm run typecheck                 # tsc --noEmit across all workspaces
npm run lint                      # eslint across all workspaces
npm run format:check              # prettier check
npm test                          # vitest across all workspaces
npm run build                     # tsup -> dist/
npm test -w @batchactions/core    # single package (also import, distributed, state-sequelize, state-prisma)
```

## Hard rules

- Layers: `domain/` imports nothing from `application/`, `infrastructure/` or external packages; `application/` imports only `domain/`. Details: `docs/ai/arquitectura.md`
- Outside-in (London School): write acceptance tests first; doubles only for ports, never for implementations or domain logic. Details: `docs/ai/testing.md`
- Never remove or change public API directly: deprecate first (`@deprecated` + runtime `console.warn`), remove in the next major. Details: `docs/ai/api-publica.md`
- Every implementation task runs the full pipeline and updates docs; documentation drift is a bug. Details: `docs/ai/checklist-post-cambio.md`
- Do not merge API or behavior changes without updating docs, changelog and release notes together. Details: `docs/ai/checklist-post-cambio.md`
- Types are `readonly`; records change through pure functions, never mutation. Details: `docs/ai/principios-y-convenciones.md`
- No `any` (use `unknown`); barrel exports only in each package's `index.ts`. Details: `docs/ai/principios-y-convenciones.md`
- Streaming is obligatory: never load a whole file in memory, process record by record. Details: `docs/ai/decisiones-tecnicas.md`

## Gotchas

- Build order is `core` → `import` → `distributed` / `state-sequelize` / `state-prisma`, because tsc resolves `core` through package `exports`. Details: `docs/ai/build-y-publicacion.md`
- Path aliases (`@domain/*`, `@application/*`, `@infrastructure/*`) exist only for dev/test in core; source imports are relative. Details: `docs/ai/build-y-publicacion.md`
- `globalThis.crypto.randomUUID()` requires Node.js >= 20. Details: `docs/ai/build-y-publicacion.md`
- Vitest aliases map workspace packages to source `.ts`, so tests run without a prior build. Details: `docs/ai/testing.md`
- `@batchactions/state-prisma` takes a PrismaClient from the user (dependency injection). Details: `docs/ai/api-publica.md`
- `ValidateFn` is synchronous, so `DuplicateChecker` runs through the `afterValidate` hook. Details: `docs/ai/decisiones-tecnicas.md`
- Pause is a Promise that stays pending until `resume()`, built on AbortController. Details: `docs/ai/decisiones-tecnicas.md`
- Remaining backlog lives in `todo.md`; no major gaps are listed. Details: `docs/ai/estado-actual.md`

## Documentación detallada

- `docs/ai/arquitectura.md` — Read before creating or moving files across layers, or changing imports or package dependencies.
- `docs/ai/principios-y-convenciones.md` — Read before writing new domain code, types, naming, or file layout.
- `docs/ai/checklist-post-cambio.md` — Read before declaring any implementation task complete.
- `docs/ai/testing.md` — Read before writing or running tests.
- `docs/ai/build-y-publicacion.md` — Read before changing the build, module formats, tsconfig or publishing setup.
- `docs/ai/api-publica.md` — Read before changing any export, public type or facade signature.
- `docs/ai/decisiones-tecnicas.md` — Read before implementing streaming, pause/resume, retries, events or validation, or when judging scope.
- `docs/ai/estado-actual.md` — Read to see what is already implemented and what remains open.
