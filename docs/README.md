# Docket documentation

Guides for people running, changing, or operating Docket. The product overview and quick start live in the [README](../README.md).

| Document | Use it when you need to |
| --- | --- |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | See how the SPA, Worker, Neon, and R2 fit together |
| [DEVELOPMENT.md](./DEVELOPMENT.md) | Set up a laptop, run tests, and follow repo conventions |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Ship staging or production on Cloudflare |
| [RLS.md](./RLS.md) | Understand owner isolation and the fixed `OWNER_ID` |
| [DATA_IMPORT.md](./DATA_IMPORT.md) | Load applications, notes, and reminders from JSON |
| [RUNBOOK.md](./RUNBOOK.md) | Handle local recovery, email, R2, and incidents |
| [PORTFOLIO_ENTRY_BRIEF.md](./PORTFOLIO_ENTRY_BRIEF.md) | Facts gathered for a portfolio write-up (brand, links, feature list) |

Agent instructions stay at the repo root in [AGENTS.md](../AGENTS.md). `npm run rules:sync` copies that file and `.cursor/rules` into `.agents` and `.claude`. Those copies are generated; edit the sources, then sync.
