# market-analysis

Bloomberg-like intelligence terminal for Indian equities: supply-chain relationships extracted from filings, relationship value estimates, customer momentum, distress scores, event impact analysis, Moneycontrol broker research, Cerebras-generated company and market briefs with cited evidence, and corporate-aircraft and vessel alt-data — one Next.js app on Vercel serving the terminal UI, the cached `/api/v1` read API and the cron jobs.

## ICICI Bank demo

Follow ICICI Bank from its price chart to quarterly earnings and broker targets, then trace a financing relationship back to a filing. This 61-second captioned walkthrough was recorded on the live terminal on 2 December 2026.

https://github.com/user-attachments/assets/8436fb98-bfa7-46cf-92c5-f786774b762f

[Explore ICICI Bank in the terminal](https://market-analysis.ompathak.dev/c/ICICIBANK/des) · [Download the MP4](docs/demo/icici-bank.mp4?raw=1)

## Repository guide

- Start here: [`AGENTS.md`](AGENTS.md) (codebase map and conventions)
- New to the repository: [`docs/codebase-guide.md`](docs/codebase-guide.md) (architecture, execution paths, database, caches, deployment, and source-review findings)
- Models: [`docs/methodology.md`](docs/methodology.md)
- Status and next steps: [`docs/plan.md`](docs/plan.md)
- Sources and caching: [`docs/data-sources.md`](docs/data-sources.md)

## Quick start

```
cp .env.example .env      # fill DATABASE_URL, REDIS_URL, API_KEY, FIRECRAWL_API_KEY, CEREBRAS_API_KEY
pnpm install
pnpm db:migrate
pnpm dev:web              # terminal UI and /api/v1 on :3000
pnpm dev:worker           # queue consumer; `pnpm worker:cli run universe --wait` enqueues one job
```

Deploy `apps/web` to Vercel and `apps/worker` to ECS (`docs/ops.md`); the worker owns every schedule.

## Terminal commands

`CTRL+K` then `DES RELIANCE`, `GP INFY`, `FA TCS`, `ANR INDGN`, `SPLC SONACOMS`, `NEWS RELIANCE`, `HOME`, `MOV`, `SIG distress_score`. Keys `1`–`9` switch company tabs (DES, GP, FA, ANR, SPLC, NEWS, JET, SHIP, INTL).

`/bot` is a separate chat analyst over synthetic demo portfolios valued at NSE closes (not a terminal pane); see the Assistant section of [`docs/ops.md`](docs/ops.md).
