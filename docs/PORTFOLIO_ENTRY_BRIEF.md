# Portfolio Entry Brief — Docket

Facts gathered from this repository and live production headers (2026-07-25). Paths below are **hints for discovery only**; the portfolio maintainer does not need this repo open.

---

## 1. Project identity

- **Working title:** Docket
- **`id`:** `docket`
- **One-line description:** Personal job-application tracker with kanban, list tools, docs, stats, and Resend alerts—built for a single owner, no login.
- **Longer summary:** Docket replaces spreadsheet chaos for a job search: applications move through wishlist → applied → interview → offer → rejected on a drag-and-drop board, with list search/filters, notes, reminders, and resume/cover storage. A Hono API on Cloudflare Workers backs a React SPA, with Neon Postgres (RLS-ready), R2 for private files, and Resend emails when roles are logged or status changes. Built as a single-owner instance (fixed `OWNER_ID`) so Claude Code or a friend can update the pipeline without accounts.

---

## 2. Links and deployment

- **Production URL:** https://docket.baseer.co.uk
- **Staging / preview URLs:**
  - Staging app (documented): https://docket-staging.baseer.co.uk
  - Cloudflare Pages project name: `docket-web` (ephemeral `*.docket-web.pages.dev` previews after deploys)
  - Staging Pages project: `docket-web-staging`
- **Repository URL:** https://github.com/Hum2a/Baseer-Job-Tracker.git  
  Visibility via GitHub API was not confirmed from this environment (response empty)—treat as **UNKNOWN / possibly private** until verified in the browser.
- **Embed policy:** Production HTML response (sampled) had **no** `X-Frame-Options` and **no** CSP `frame-ancestors`, so an iframe is **technically likely**. However this is a **live personal job tracker with real application data**—embedding on a public portfolio is a **privacy risk**. Prefer a “Visit site” CTA, or embed only with a scrubbed demo / screenshot gallery.
- **API base URL (public):** https://docket-api.humzab1711.workers.dev  
  (Health: `GET /health` → `{ ok: true, service: "docket-api" }`)

---

## 3. Tech stack and tooling

| Layer | Details |
|--------|---------|
| **Monorepo** | npm workspaces + Turborepo (`apps/web`, `apps/api`, `packages/shared`); Node `>=20` (CI uses **22**); `packageManager` npm@11.18.0 |
| **Web** | React **19.1**, Vite **7**, TanStack Router **1.121**, Tailwind CSS **4.1**, Recharts **3**, `@dnd-kit` **6/10**, TypeScript **5.8** — entry `apps/web` |
| **API** | Hono **4.8** on Cloudflare Workers (Wrangler **4**), Zod **3.25**, Drizzle ORM **0.44**, `@neondatabase/serverless` **1.0** — entry `apps/api/src/index.ts` |
| **Shared** | `@docket/shared` — Zod schemas/types |
| **Data** | Neon Postgres; Drizzle migrations under `apps/api/drizzle/`; RLS policies on tables; Hyperdrive optional in wrangler (commented) |
| **Files** | Cloudflare R2 (`docket-documents` / staging bucket) — private objects, short-lived signed/proxy URLs |
| **Auth** | **None** — fixed env `OWNER_ID` (`seed-user-baseer`) |
| **Email** | Resend (Worker secret `RESEND_API_KEY`); managed recipient list in DB; cron digest `0 8 * * *` UTC |
| **Hosting** | Web → Cloudflare Pages; API → Cloudflare Workers; domains under `baseer.co.uk` |
| **Testing / CI** | Vitest (unit + RLS), Playwright e2e; GitHub Actions: `ci.yml`, `deploy-staging.yml`, `deploy-production.yml` |

---

## 4. Features (portfolio-ready)

- Five-column **kanban** with drag-and-drop status updates (`@dnd-kit`)
- **List view** with multi-field search, industry/position/status filters, date range, and column sorting
- Full application model: company, role, industry, salary, location, source, job URL, applied date
- Per-application **notes** and **reminders** (due-soon / overdue UX)
- **Document vault** for resumes & cover letters (R2, templates in Settings)
- **Stats** dashboard: funnel %, status pie, industry/source bars, reminder health, time series
- **Resend** emails on new application and on status change, plus daily reminder digest
- Settings: **notification email list** (add/remove) + send test email
- JSON **bulk import** script for applications/notes/reminders
- Shared Zod types across SPA and Worker; TypeScript-strict monorepo
- Motion system: page entrances, stagger, hover/active (respects `prefers-reduced-motion`)
- Custom brand mark / favicon (serif D + teal check / paper edges)
- Single-owner, no-login architecture suitable for agent-driven updates (e.g. Claude Code)

---

## 5. Tech stack badges (for filtering)

`TypeScript`, `React`, `Vite`, `TanStack Router`, `Tailwind CSS`, `Hono`, `Cloudflare Workers`, `Cloudflare Pages`, `Neon`, `PostgreSQL`, `Drizzle ORM`, `R2`, `Resend`, `Zod`, `Recharts`, `dnd-kit`, `Vitest`, `Playwright`, `Turborepo`, `npm workspaces`, `SPA`, `WebApp`, `SaaS`, `CareerTech`, `Productivity`, `Email`, `Kanban`, `Dashboard`, `RLS`, `Monorepo`

---

## 6. Visual branding

- **Primary colors:**
  - Ink `#1a2332`
  - Accent teal `#0f6e56`
  - Surface `#f3f6f9`
  - Soft accent `#d8f3e7`
  - Line `#d5dde8`
  - Muted text `#5a6578`
- **Suggested card gradient:**  
  `linear-gradient(135deg, #1a2332 0%, #0f6e56 55%, #d8f3e7 100%)`
- **Logo:** Prefer `apps/web/public/docket-mark.png` (square app mark) or `apps/web/public/favicon.svg` (vector). Horizontal lockup: `apps/web/public/docket-logo.png`. Aspect: mark is ~1:1 rounded square.

---

## 7. Media assets for the portfolio

| Asset | Path in this repo | Notes |
|--------|-------------------|--------|
| Mark / logo | `apps/web/public/docket-mark.png` | Best for `public/logos/Docket.png` |
| Favicon SVG | `apps/web/public/favicon.svg` | Clean export alternative |
| Wordmark lockup | `apps/web/public/docket-logo.png` | Optional wide logo |
| Apple touch | `apps/web/public/apple-touch-icon.png` | Optional |

- **Screenshots:** None checked into the repo. Capture from production: (1) kanban board, (2) list filters, (3) stats charts, (4) settings notification emails.
- **Licensing:** Brand assets appear authored for this project (Docket / Baseer). Confirm with Humza before reuse if portfolio is under a different brand umbrella. Fonts: Fraunces + DM Sans via Google Fonts.

---

## 8. Detail page content hooks

- **`title`:** Docket  
- **`terminalPrompt`:** `$`  
- **`terminalTitle`:** `docket.deploy.sh`  
- **`terminalSpeed`:** `32`  
- **`terminalLines`:**
  ```text
  boot docket — personal job pipeline
  mount apps/web (React 19 + Vite)
  mount apps/api (Hono → Workers)
  connect Neon + R2 + Resend
  kanban · list · stats · reminders
  notify on apply + status change
  owner mode: no login (OWNER_ID)
  ready → https://docket.baseer.co.uk
  ```
- **`codeSnippet`:**
  ```js
  const project = {
    name: "Docket",
    type: "Personal job application tracker",
    description:
      "Kanban + list + docs + stats for a single-owner search, with Resend alerts when roles are logged or statuses move.",
    stack: [
      "React 19",
      "Vite",
      "Hono",
      "Cloudflare Workers/Pages",
      "Neon Postgres",
      "Drizzle",
      "R2",
      "Resend",
    ],
    features: [
      "Drag-and-drop kanban pipeline",
      "Searchable/filterable application list",
      "Notes, reminders, resume storage",
      "Analytics funnel and charts",
      "Email digests and status notifications",
    ],
  };
  ```
- **`features`:** (same as section 4 bullets, shortened to 8–12 for the page)  
- **`techStack`:** TypeScript, React, Vite, Hono, Cloudflare Workers, Cloudflare Pages, Neon, Drizzle ORM, R2, Resend, Tailwind CSS, Zod, Recharts, Vitest  
- **`images` / `videos`:** UNKNOWN until screenshots are captured; suggest `public/images/Docket/kanban.png`, `list.png`, `stats.png` with alts “Kanban board”, “Filtered list”, “Stats dashboard”.  
- **Bespoke children:** Not required for a standard page. Optional: note “no-login single-owner” callout if desired.

---

## 9. Live demo section

- **Recommended primary CTA:** **“Visit site” link only** (privacy: live personal applications). Do **not** set `embedUrl` to production unless using a scrubbed demo environment.
- **If iframe were attempted:** Sampled headers suggest embed may work; use default sandbox with `allow-scripts allow-same-origin` only if intentionally embedding. Auth cookies are not used (no login). `embedNewTabLabel`: `Open Docket →`
- **Alternative:** Screenshot gallery + Visit site.

---

## 10. Visibility and ordering hints

- **`visible`:** `true` — polished, deployed product with a clear story.
- **`featured`:** `true` — strong Cloudflare full-stack + Resend + career-tech narrative; good carousel candidate among Workers/Pages projects.  
  *(If Humza prefers only multi-tenant SaaS as featured, set `false`.)*
- **`priority`:** `2` — high but not above flagship commercial products.

---

## 11. JSON snippet for `projects.json`

```json
{
  "id": "docket",
  "name": "Docket",
  "description": "Personal job-application tracker with kanban, list tools, docs, stats, and Resend alerts—built for a single owner, no login.",
  "logo": "Docket.png",
  "gradient": "linear-gradient(135deg, #1a2332 0%, #0f6e56 55%, #d8f3e7 100%)",
  "route": "/docket",
  "tags": [
    "TypeScript",
    "React",
    "Vite",
    "Hono",
    "Cloudflare Workers",
    "Cloudflare Pages",
    "Neon",
    "PostgreSQL",
    "Drizzle ORM",
    "R2",
    "Resend",
    "Tailwind CSS",
    "Kanban",
    "CareerTech",
    "WebApp"
  ],
  "visible": true,
  "featured": true,
  "priority": 2
}
```

Copy logo from this repo as `public/logos/Docket.png` (from `apps/web/public/docket-mark.png`).

---

## 12. Open questions

- Is GitHub repo **public** or private? (API visibility check returned empty.)
- Is **staging** (`docket-staging.baseer.co.uk`) live and OK to mention publicly?
- Confirm **iframe decision**: privacy vs tech demo; any scrubbed demo URL?
- Should portfolio credit **Baseer** as end user / client, or present as a general product?
- No marketing screenshots in-repo—need fresh captures for gallery.
- Exact Resend/from-domain branding (`reminders@baseer.co.uk`) OK to mention publicly?
- Preferred featured/priority relative to other Humza Cloudflare projects.
