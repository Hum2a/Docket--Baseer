# Contributing to Docket

Thanks for helping improve Docket. It is a single-owner job-application tracker (no accounts, no multi-tenant product surface). Changes should keep that model intact unless a maintainer has agreed otherwise.

Maintainer: **Humza Butt** ([@Hum2a](https://github.com/Hum2a)).

## Ground rules

- Be respectful. [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) applies to issues, pull requests, and any other project space.
- Report security problems privately. See [SECURITY.md](SECURITY.md).
- Do not commit secrets, `.env`, `.dev.vars`, API tokens, or database URLs. Examples belong in `*.example` files with placeholder values.
- Do not add a licence file unless Humza has chosen one. The repository currently has none.

## What to change

Good pull requests:

- Fix a bug you can reproduce on the board, list, stats, settings, import script, or API.
- Improve docs so they match the code.
- Add a test next to the behaviour you change (Vitest, RLS, or Playwright).

Discuss larger ideas in an issue first — especially anything that adds login, extra owners, a new hosted service, or a paid Cloudflare product. The project stays on the free tier (no Containers, Queues, or Advanced Certificate Manager).

## Setup

Follow [README.md](README.md) and [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

```bash
npm install
npm run setup
# set DATABASE_URL in .env, then npm run setup again if it was a placeholder
npm run db:migrate
npm run db:seed
npm run dev
```

Use npm. The lockfile and `packageManager` field are npm 11.

## Branches

The default branch is `master`. Open pull requests against `master`.

Deployment is separate from that default:

- Pushes to `develop` deploy staging.
- Tags matching `v*` deploy production.
- CI runs on pull requests and on pushes to `main` and `develop`.

Do not push to `develop` or create a `v*` tag unless you intend to deploy.

## Pull requests

1. Create a branch from `master`.
2. Keep the diff focused. Docs-only changes should not touch application code.
3. Run `npm run doctor` and `npm run ship-it` when you can. If you cannot run the database tests, say so in the pull request.
4. Fill in the pull request template: what changed, how you checked it, and any deploy or env follow-up.
5. `@Hum2a` is the code owner for the whole tree (`.github/CODEOWNERS`).

Database changes need a Drizzle migration in `apps/api/drizzle` and an RLS policy on every new application table. See [docs/RLS.md](docs/RLS.md).

## Issues

Use the bug report or feature request template. Include the page (`/`, `/list`, `/stats`, `/settings`, or an application URL), what you expected, and what happened. Logs are welcome; secrets and real candidate data are not. Redact company names if the report would otherwise publish someone’s job search.
