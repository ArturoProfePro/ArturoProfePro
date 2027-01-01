# Artur — AI App Rescue & Production Readiness

I fix and ship **AI-built applications** (Lovable, Bolt, Replit, Cursor, Claude Code) to production: security and data access, payments, performance, tests, CI, deploy and support. No rewrite from scratch if the current code can be stabilized.

[Portfolio](https://artur-portfolio-ecru.vercel.app) · [Free teardown in 24h](https://t.me/ArturoPro346) · [Email](mailto:arturopro340@gmail.com) · [One-pager PDF](https://artur-portfolio-ecru.vercel.app/artur-one-pager.pdf)

## What I fix

- **Data access & auth** — Supabase/PostgreSQL RLS, server-side authorization, role checks, leaks between users.
- **Secrets & security** — keys in client bundles or public repos, open endpoints, rate limiting, basic hardening.
- **Payments & subscriptions** — webhooks, idempotency, status sync, access after cancellation.
- **Performance** — slow endpoints, N+1 queries, missing indexes, caching, heavy dashboards.
- **Reliability & release** — tests, CI, migrations, backups, logging, deploy and README.
- **AI part** — grounded answers with sources, cost limits, prompt-injection protection.

I use AI as an accelerator, not as a replacement for engineering: I read the code, write tests, check edge cases and security, and own the result.

## How it works

1. **Free teardown (24h)** — send an app link, repo or error screenshot; get 3–5 concrete findings and what to fix first.
2. **Express audit (48h, 15 000 ₽ / $199)** — video walkthrough + report with P0/P1/P2 priorities, fix plan and timeline. Credited toward the work if we continue.
3. **Stabilization & launch (from 90 000 ₽ / $1,500, 5–10 days)** — critical fixes, auth/RLS, payments, performance, tests, CI, deploy, docs. Fixed milestones.
4. **Support & development (from 25 000 ₽/mo)** — monitoring, fixes, releases, new features.

Also available for **AI automation & RAG**, **Telegram bots / Mini Apps** and **web apps / MVPs** — but the focus is production readiness for AI-built products.

## Engineering proof (public repos)

**[menio](https://github.com/ArturoProfePro/menio)** — multi-tenant restaurant SaaS: QR menu, orders, payment ledger, POS adapters. Tenant isolation is enforced by Postgres (`FORCE ROW LEVEL SECURITY`, `SET LOCAL app.tenant_id`), money is an append-only journal, POS integrations share one contract suite. FastAPI + SQLAlchemy 2 + Next.js 16. **218 backend tests** including RLS isolation and query-count regressions.

**[youtube-backend](https://github.com/ArturoProfePro/youtube-backend)** — video platform API: accounts and channels, uploads, feed, likes, threaded comments, playlists, watch progress. A modular monolith with vertical slices and Dishka DI; the "no cross-module model imports" rule is an executable test. **123 tests** on real Postgres and Redis, ruff, mypy, `alembic check`, CI.

**[xconnect-rework](https://github.com/ArturoProfePro/xconnect-rework)** — demo rework of a B2B fiber-optics catalogue: Next.js 16 App Router with RSC, Prisma 7, Tailwind 4, zod at every boundary. **48 unit + 28 Playwright tests**, including axe WCAG checks and mobile overflow.

**[hackathon](https://github.com/ArturoProfePro/hackathon)** — ED-Tech RAG assistant: FastAPI + Gemini File Search over uploaded PDF/DOCX corpora, answers with sources, fallback chat, static web UI.

**[SpellLearn](https://github.com/ArturoProfePro/SpellLearn)** — Java/Forge learning engine inside Minecraft 1.20.1: IELTS English and German B1→B2, 399 Reading + 113 Listening tests, Anki intervals, Iron's Spells integration, AI settings.

**[SelfBalancig-Robot](https://github.com/ArturoProfePro/SelfBalancig-Robot)** — Arduino Uno self-balancing robot in C++: MPU6050 DMP at 100 Hz, quadrature encoders, cascaded PID (angle + speed), PWM motors, Bluetooth telemetry.

**Private, available on request:** ClipRadar (async Twitch highlight detector and 9:16 renderer, 332 tests) · ytb-conveyor (media automation pipeline, 980 tests).

**Also live:** [Минусовка](https://vocalremover-web.vercel.app) — vocal/instrumental split web app · [Engnovate Offline Library](https://engnovate-obliteration.vercel.app) — offline IELTS Reading/Listening app.

## Stack

| Area | Tools |
|---|---|
| Backend & data | Python 3.13, FastAPI, SQLAlchemy 2 (async), Pydantic v2, Dishka, Alembic, PostgreSQL (RLS, GIN, `FOR UPDATE`), Redis, SQLite |
| Frontend | TypeScript, React 19, Next.js 16 (App Router, RSC), Tailwind 4, Prisma 7, zod |
| AI & automation | Gemini API, OpenAI API, Claude / Codex, RAG / File Search, n8n, Telegram Bot API |
| Infra | Docker Compose, GitHub Actions, S3/MinIO, Cloudflare R2, Vercel, Neon |
| Also | C++ (Arduino/ESP32), Java (Forge), Lua (Neovim) |

## Free resources

- [10 red flags in a vibe-coded app — checklist (PDF)](https://artur-portfolio-ecru.vercel.app/ai-app-red-flags.pdf)
- [Portfolio & self-diagnostic checklist](https://artur-portfolio-ecru.vercel.app)

## Contact

Telegram: [@ArturoPro346](https://t.me/ArturoPro346) · Email: [arturopro340@gmail.com](mailto:arturopro340@gmail.com) · [Portfolio](https://artur-portfolio-ecru.vercel.app)

Send an app link, repo or error screenshot — I'll reply with 3–5 concrete findings within 24 hours.
