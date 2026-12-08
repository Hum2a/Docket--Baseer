# Changelog

Notable changes to Docket, taken from the git history on `master`. The package version is still `0.1.0`; there are no `v*` release tags yet.

Dates are the commit dates. This file follows the spirit of [Keep a Changelog](https://keepachangelog.com/).

## [0.1.0] — 2026-07-25

### Added

- Initial monorepo: React 19 + Vite SPA, Hono Worker, Neon Postgres via Drizzle, shared Zod package, Vitest, Playwright, and GitHub Actions for CI, staging, and production.
- Kanban board, filterable list, application detail, stats, and settings.
- Notes, reminders, and a private R2 document vault (resumes and cover letters) with short-lived URLs.
- Row-level security on application tables, with a fixed `OWNER_ID` and no login. An earlier Better Auth integration was removed on 2026-07-18 in favour of this single-owner model.
- Local setup (`npm run setup`), `doctor`, migrate, and seed.
- JSON import for applications, notes, and reminders (`npm run data:import`), plus a sync script from an older tracker database.
- Cloudflare publish flow: `cf:secrets`, `publish:staging`, and `publish:production`.
- Resend email on new applications and status changes, a daily 08:00 UTC reminder digest, a notification-recipient list in Settings, and a send-test action.
- All-reminders panel on Settings.
- Portfolio entry brief in `docs/PORTFOLIO_ENTRY_BRIEF.md`.

### Changed

- Public hostnames moved from `jobtracker.baseer.co.uk` to `docket.baseer.co.uk`, with the production API on `docket-api.humzab1711.workers.dev`.
- Board application form state handling, and motion across the UI (including `prefers-reduced-motion`).
- Brand mark, favicon, and page metadata.

[0.1.0]: https://github.com/Hum2a/Docket--Baseer/commits/master
