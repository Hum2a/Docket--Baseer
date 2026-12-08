# Development

Local workflow for Docket. Install and first-run commands are also in the [README](../README.md). Operations after something is already deployed are in [RUNBOOK.md](./RUNBOOK.md).

## Layout

- `apps/web` — React 19 SPA. Routes are registered in `apps/web/src/router.tsx`. UI talks to the API through `apps/web/src/lib/api-client.ts`.
- `apps/api` — Hono Worker. HTTP routes live under `apps/api/src/routes`. The Drizzle schema is `apps/api/src/db/schema.ts`. SQL migrations are `apps/api/drizzle`.
- `packages/shared` — Zod schemas. Build this package before typechecking dependents (`turbo` already orders `build` that way).
- `scripts/` — Node scripts for setup, import, publish, and sanity checks. They are plain `.mjs` files, not a workspace package.

TypeScript is strict. Database access in route handlers goes through Drizzle. File access goes through `apps/api/src/lib/r2.ts`.

## Daily loop

```bash
npm install
npm run setup          # first time, or after env templates change
npm run db:migrate
npm run dev
```

Web is http://localhost:5173. API is http://localhost:8787.

`npm run dev` starts every workspace `dev` script through Turborepo: Vite, Wrangler, and a TypeScript watch on `@docket/shared`.

## Database

`DATABASE_URL` must be a real Postgres URL before migrate or seed. The example value `postgres://user:pass@localhost:5432/docket` is a placeholder; `npm run doctor` treats it as unset.

```bash
npm run db:migrate      # apps/api: tsx src/db/migrate.ts
npm run db:seed         # owner row + demo application
npm run db:rls:check    # policies present on the connected database
```

Generate a new migration from schema changes with:

```bash
npm run db:generate --workspace=@docket/api
```

Commit the SQL under `apps/api/drizzle` with the schema change. Every application table has `owner_id` and an RLS policy. Details: [RLS.md](./RLS.md).

There is no login. The Worker maps `OWNER_ID` onto the Postgres claim `auth.user_id()` before queries. Use the same id locally, in staging, and in production unless you intend to isolate data on purpose (`seed-user-baseer` is the checked-in default).

## Tests

```bash
npm test            # Vitest in each workspace
npm run test:rls    # owner isolation
npm run test:e2e    # Playwright (apps/web)
npm run check       # tsc --noEmit
npm run ship-it     # check + test + build
```

CI (`.github/workflows/ci.yml`) runs `npm ci`, `rules:sync`, `doctor`, `check`, `test`, and `build` on pull requests and on pushes to `main` and `develop`. It uses Node 22.

## Importing data

```bash
npm run dev
npm run data:import -- examples/applications.import.json
```

Point `DOCKET_API_URL` at a deployed API to import remotely. Set `DOCKET_IMPORT_CHECK=1` to print the plan without writing. Field list: [DATA_IMPORT.md](./DATA_IMPORT.md).

## Conventions

- npm workspaces and Turborepo only.
- Script names are `<domain>:<action>` except top-level aggregates (`dev`, `build`, `check`, `test`).
- Kanban drops update the UI immediately, then reconcile with `PATCH /api/applications/:id`. On failure, restore the previous status.
- Do not construct R2 URLs in routes. Presign or proxy through `lib/r2.ts`.
- Free Cloudflare tier: no Containers, Queues, or nested subdomains that need Advanced Certificate Manager.
- After editing `.cursor/rules` or `AGENTS.md`, run `npm run rules:sync`.

## Useful checks before a pull request

```bash
npm run doctor
npm run ship-it
```

`doctor` only inspects the scaffold and env shape. It does not deploy and it does not print secret values.
