# Testing details

> Read before writing or running tests.

## Testing

### Strategy

- **Acceptance tests** (`tests/acceptance/`): Test full workflows through the public facades. Primary tests — validate behavior from the consumer's perspective. Write these FIRST.
- **Unit tests** (`tests/unit/`): Test domain logic in isolation (SchemaValidator, JobStatus state machine, EventBus).
- Use doubles (mocks/stubs) for ports (interfaces), never for implementations.
- No mocks for domain logic. Mocks only for infrastructure boundaries when needed.
- Coverage targets: 90% domain, 80% global.

### Running tests

```bash
# All packages (from monorepo root)
npm test                        # vitest run across all workspaces
npm run typecheck               # tsc --noEmit across all workspaces
npm run lint                    # eslint across all workspaces

# Single package
npm test -w @batchactions/core
npm test -w @batchactions/import
npm test -w @batchactions/distributed
npm test -w @batchactions/state-sequelize
npm test -w @batchactions/state-prisma
```

### Test configuration

- `vitest.workspace.ts` at monorepo root references all package configs.
- Each package has its own `vitest.config.ts` with `resolve.alias` mappings for workspace dependencies (e.g., `@batchactions/core` → `../core/src/index.ts`). This allows tests to run against source TypeScript without requiring a prior build.

### Test conventions

- Use `describe` blocks named after the unit or scenario.
- Test names describe expected behavior: `"should skip invalid records and track failures when continueOnError is true"`.
- Helpers at the top of test files (e.g., `generateCsv()`, `createImporter()`).
- No test should depend on another test's state.
