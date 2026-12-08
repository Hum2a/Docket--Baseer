# Security policy

Docket is a single-owner job tracker. It has no login by design: the Worker uses a fixed `OWNER_ID`, and Postgres row-level security limits rows to that owner. Treat a deployed instance as private infrastructure even though the site is reachable on the public internet.

## Reporting a vulnerability

Please do not open a public GitHub issue for a security report.

Use GitHub private vulnerability reporting:

<https://github.com/Hum2a/Docket--Baseer/security/advisories/new>

If that form is unavailable, contact **Humza Butt** ([@Hum2a](https://github.com/Hum2a)) directly and wait for a private channel. Include what you found, which environment (local, staging, production), and a proof that does not expose another person’s data.

## What to include

- Affected surface: web app, Worker route, R2 access, RLS, import script, or GitHub Actions.
- Impact: for example, reading another owner’s rows, fetching a document without a short-lived URL, or leaking a secret into logs or the client bundle.
- Steps to reproduce, with secrets and real application contents removed.

## Scope

In scope:

- `apps/api` authentication assumptions, RLS bypass, and injection in query handling
- Document upload, download, and proxy routes in `apps/api/src/lib/r2.ts` and `apps/api/src/routes/documents.ts`
- Secrets committed to git, printed by scripts, or shipped in the Vite bundle
- CORS or email paths that send application details to an unintended recipient

Out of scope:

- The absence of user accounts. That is the product model, not a defect.
- Findings that require an attacker to already hold `DATABASE_URL`, `RESEND_API_KEY`, or the Cloudflare API token.
- Denial of service against the free Cloudflare or Neon tiers.
- Issues in third-party services (Cloudflare, Neon, Resend) themselves — report those to the vendor.

## Supported versions

Only the code on the default branch (`master`) and what is currently deployed to production (`docket.baseer.co.uk` / `docket-api`) is maintained. There are no older supported releases.

## Secrets

Worker secrets (`DATABASE_URL`, `RESEND_API_KEY`) are set with `npm run cf:secrets` or `wrangler secret put`. They do not belong in `wrangler.toml`, workflow files, or the README. If a secret is exposed, rotate it in Neon, Resend, or Cloudflare, then update the Worker secret.
