# Build and publish details

> Read before changing the build, module formats, tsconfig or publishing setup.

## Build & Publish

```bash
npm run build    # tsup across all workspaces → dist/ (ESM + CJS + .d.ts)
```

- Dual format: ESM (`.mjs`) + CJS (`.cjs`) with TypeScript declarations (`.d.ts`).
- Only `dist/` is published (`"files": ["dist"]`).
- Path aliases (`@domain/*`, `@application/*`, `@infrastructure/*`) are for dev/test only in `@batchactions/core` — not used in source code (all imports are relative).
- Target: ES2020 for maximum compatibility (Node 20+, modern browsers).
- `globalThis.crypto.randomUUID()` requires Node.js >= 20.
- Build order: `core` → `import` → `distributed` / `state-sequelize` / `state-prisma` (core must build first for tsc resolution via package `exports`).
