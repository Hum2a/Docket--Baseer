# Docket

**A personal job-application tracker for Baseer** — one board for the whole search, from wishlist to offer.

[![Live](https://img.shields.io/badge/live-docket.baseer.co.uk-0f6e56)](https://docket.baseer.co.uk)
[![Node](https://img.shields.io/badge/node-22-339933)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6)](https://www.typescriptlang.org/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20Pages-f38020)](https://developers.cloudflare.com/)

Docket replaces a spreadsheet with a single-owner web app: a drag-and-drop kanban, a searchable list, notes and reminders, private resumes and cover letters, and a stats view of the pipeline. There is no login. Every row belongs to one fixed owner, so the person running the search (or an assistant script) can update it without accounts.

**Live:** [https://docket.baseer.co.uk](https://docket.baseer.co.uk)  
**API:** [https://docket-api.humzab1711.workers.dev](https://docket-api.humzab1711.workers.dev) (`GET /health`)

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- **Kanban** with five columns — wishlist, applied, interview, offer, rejected — and optimistic drag-and-drop that rolls back if the API rejects the move.
- **List** with search, industry / position / status filters, a date range, and sortable columns.
- **Application records** for company, role, industry, salary, location, source, job URL, and applied date.
- **Notes and reminders** on each application, plus an all-reminders panel in Settings.
- **Document vault** for resumes and cover letters. Files stay in a private R2 bucket; the API hands out short-lived URLs.
- **Stats** for pipeline totals, conversion funnel, status mix, industry and source breakdowns, reminder health, and applications over time.
- **Email** via Resend when an application is created, when its status changes, and on a daily 08:00 UTC reminder digest. Recipients are managed in Settings.
- **JSON import** so a batch of roles, notes, and reminders can be loaded from a file. See [docs/DATA_IMPORT.md](docs/DATA_IMPORT.md).

## Tech stack

| Layer | Choice |
| --- | --- |
| Web | React 19, Vite 7, TanStack Router, Tailwind CSS 4, shadcn-style UI, dnd-kit, Recharts |
| API | Hono on Cloudflare Workers, Zod |
| Data | Neon Postgres, Drizzle ORM, row-level security, Hyperdrive when configured |
| Files | Cloudflare R2 (private buckets, signed / proxy URLs) |
| Email | Resend |
| Monorepo | npm workspaces and Turborepo (Node 22) |
| Tests | Vitest (unit and RLS), Playwright (end to end) |

Shared request and response types live in `packages/shared` and are used by both the SPA and the Worker.

## Getting started

### Prerequisites

- [Node.js 22](https://nodejs.org/) (`.nvmrc`; `engines` allows 20+)
- npm 11 (the repo pins `packageManager` to npm 11.18.0 — do not use pnpm or yarn)
- A Postgres database. Local development expects a Neon (or compatible) `DATABASE_URL`
- Optional, for deploy and email: a Cloudflare account on the `baseer.co.uk` zone, and a [Resend](https://resend.com) API key with a verified sending domain

### Install

```bash
git clone https://github.com/Hum2a/Docket--Baseer.git
cd Docket--Baseer
npm install
npm run setup
```

`npm run setup` copies `.env.example` to `.env`, `apps/api/.dev.vars.example` to `apps/api/.dev.vars`, and `apps/web/.env.example` to `apps/web/.env`, then syncs agent rule copies. If `DATABASE_URL` is still the placeholder, edit `.env` and run `npm run setup` again.

### Environment variables

Put real values only in gitignored files (`.env`, `apps/api/.dev.vars`). Never commit them.

| Variable | Where | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | `.env`, `apps/api/.dev.vars` | Postgres connection string |
| `OWNER_ID` | `.env`, Worker vars | Fixed owner id for every row (default `seed-user-baseer`) |
| `APP_URL` | `.env`, `wrangler.toml` | Public web origin |
| `API_URL` | `.env`, `wrangler.toml` | Public API origin |
| `VITE_API_URL` | `apps/web/.env` | API origin baked into the SPA |
| `RESEND_API_KEY` | `.env` / Worker secret | Reminder and status email. Leave empty to skip sends |
| `CLOUDFLARE_API_TOKEN` | shell or CI secret | Wrangler deploys |
| `CLOUDFLARE_ACCOUNT_ID` | shell or CI secret | Cloudflare account for the `baseer.co.uk` zone |
| `DOCKET_API_URL` | shell, import only | API base for `npm run data:import` |
| `DOCKET_IMPORT_CHECK` | shell, import only | Set to `1` to validate a payload without writing |

`REMINDER_EMAIL_FROM` is a non-secret Worker var (see `apps/api/wrangler.toml`). Notification recipients are stored in the database and edited in Settings.

R2 credentials are optional locally when Wrangler’s local bucket binding is enough. Deployed Workers use the `DOCUMENTS` R2 binding, not inline bucket URLs.

### Run

```bash
npm run db:migrate
npm run db:seed
npm run dev
```

- Web: http://localhost:5173
- API: http://localhost:8787 (`GET /health` returns `{ "ok": true, "service": "docket-api" }`)

`db:seed` inserts the owner row and a small demo application so the board is not empty.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Web (Vite) and API (`wrangler dev` on port 8787) |
| `npm run build` | Typecheck and production build via Turborepo |
| `npm run check` | Typecheck every workspace |
| `npm test` | Vitest |
| `npm run test:rls` | Row-level security isolation tests |
| `npm run test:e2e` | Playwright |
| `npm run doctor` | Check env files and scaffold |
| `npm run ship-it` | `check`, `test`, and `build` |
| `npm run db:migrate` | Apply Drizzle migrations |
| `npm run db:seed` | Seed the owner and a demo row |
| `npm run db:rls:check` | Confirm RLS policies on the connected database |
| `npm run data:import -- <file.json>` | Import applications (see [docs/DATA_IMPORT.md](docs/DATA_IMPORT.md)) |
| `npm run cf:secrets -- production` | Push `DATABASE_URL` (and optional keys) to the Worker |
| `npm run publish:staging` / `publish:production` | Secrets, deploy API and web, migrate, seed |
| `npm run deploy:staging` / `deploy:production` | Deploy only (no migrate/seed) |
| `npm run rules:sync` | Copy `.cursor/rules` to `.claude` and `.agents` |

Workspace scripts follow `<domain>:<action>` (`db:migrate`, `deploy:production`). Bare names are reserved for repo-wide tasks (`dev`, `build`, `check`, `test`).

## Project structure

```
apps/web          React SPA (board, list, stats, settings, application detail)
apps/api          Hono Worker, Drizzle schema, migrations, R2 helpers
packages/shared   Zod schemas and types shared by web and API
docs/             Architecture, development, deployment, RLS, import, runbook
examples/         Sample import payload
scripts/          setup, doctor, import, publish, Cloudflare secrets
.github/          CI, deploy workflows, issue and PR templates
```

Routes in the SPA: `/` (board), `/list`, `/stats`, `/settings`, `/applications/$id`.

API groups: `/api/applications`, `/api/notes`, `/api/reminders`, `/api/documents`, `/api/stats`, `/api/notification-emails`.

## Deployment

| | Staging | Production |
| --- | --- | --- |
| Trigger | Push to `develop` | Git tag `v*` |
| App | `docket-staging.baseer.co.uk` | [docket.baseer.co.uk](https://docket.baseer.co.uk) |
| API Worker | `docket-api-staging` | `docket-api` (`docket-api.humzab1711.workers.dev`) |
| Neon branch | `staging` | `main` |
| R2 bucket | `docket-documents-staging` | `docket-documents` |

The git default branch is `master`. Continuous integration runs on pull requests and on pushes to `main` and `develop`. Staging and production deploys are separate workflows and need `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

Day-to-day publish from a machine that already has `.env`:

```bash
npm run cf:secrets -- production
npm run publish:production
```

DNS, custom domains, and the difference between `deploy:*` and `publish:*` are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md). Incidents, email, and local recovery steps are in [docs/RUNBOOK.md](docs/RUNBOOK.md).

## Documentation

| Guide | Contents |
| --- | --- |
| [docs/README.md](docs/README.md) | Index |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Request flow and what is out of scope |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Local workflow, tests, conventions |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Environments, DNS, secrets |
| [docs/RLS.md](docs/RLS.md) | Owner isolation |
| [docs/DATA_IMPORT.md](docs/DATA_IMPORT.md) | Bulk import format |
| [docs/RUNBOOK.md](docs/RUNBOOK.md) | Operations |
| [AGENTS.md](AGENTS.md) | Notes for coding agents working in this repo |

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for branches, checks, and review, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for how to participate. Security reports go through [SECURITY.md](SECURITY.md), not public issues.

## Licence

This repository does not include a licence file. Humza Butt has not chosen one yet. Until a licence is added, do not copy or reuse the code or brand assets without permission from the owner.

## Contact

**Humza Butt** — [GitHub @Hum2a](https://github.com/Hum2a)

Questions about running Docket: [SUPPORT.md](SUPPORT.md).
