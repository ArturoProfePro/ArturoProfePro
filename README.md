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

I use AI as an accelerator, not as a replacement for engineering: I review the code, write tests, check edge cases and security, and own the result.

## How it works

1. **Free teardown (24h)** — send an app link, repo or error screenshot; get 3–5 concrete findings and what to fix first.
2. **Express audit (48h, 15 000 ₽ / $199)** — video walkthrough + report with P0/P1/P2 priorities, fix plan and timeline. Credited toward the work if we continue.
3. **Stabilization & launch (from 90 000 ₽ / $1,500, 5–10 days)** — critical fixes, auth/RLS, payments, performance, tests, CI, deploy, docs. Fixed milestones.
4. **Support & development (from 25 000 ₽/mo)** — monitoring, fixes, releases, new features.

Also available for **AI automation & RAG**, **Telegram bots / Mini Apps** and **web apps / MVPs**.

## Engineering proof

**[menio](https://github.com/ArturoProfePro/menio)** — multi-tenant restaurant SaaS: QR menu, orders, payment ledger, POS adapters. Tenant isolation is enforced by Postgres (`FORCE ROW LEVEL SECURITY`, `SET LOCAL app.tenant_id`), money is an append-only journal, POS integrations share one contract suite. FastAPI + SQLAlchemy 2 + Next.js 16. **218 backend tests** including RLS isolation and query-count regressions.

**[FollowUp Copilot](https://github.com/ArturoProfePro/followup-copilot)** — AI follow-up planner for B2B sales: deterministic rules (stop lists, linked groups, frequency, working days), LLM guardrails against fabricated numbers/dates/links, human review and XLSX/CSV export with no auto-send. Next.js 16, PostgreSQL 18 + Drizzle, Zod, ExcelJS, Playwright + axe. **285 tests**, 21 e2e checks, 30 golden guardrail cases and a 15/15 UI audit.

**[Vocalremover](https://github.com/ArturoProfePro/vocalremover)** — audio source separation into vocals and instrumental: CLI on audio-separator (BS-RoFormer / MelBand / MDX / Demucs), Telegram bot and Mini App, GPU queue on a VPS via MVSEP API with optional Colab fallback. Python 3.14, PyTorch, ffmpeg, Docker. **19 unit tests**.

More public work is being built around production-grade AI automation:
- **AI App Rescue audit** — automated security/production-readiness report for AI-built apps (in progress)
- **Spec2Sheet** — PDF specification → Excel template agent (in progress)

## Stack

| Area | Tools |
|---|---|
| Backend & data | Python, FastAPI, SQLAlchemy 2, Pydantic, Alembic, PostgreSQL (RLS, indexes), Redis |
| Frontend | TypeScript, React, Next.js, Tailwind, Prisma, zod |
| AI & automation | OpenAI API, Anthropic API, Gemini API, RAG, n8n, Telegram Bot API |
| Infra | Docker Compose, GitHub Actions, S3/MinIO, Cloudflare R2, Vercel, Neon |

## Free resources

- [10 red flags in a vibe-coded app — checklist (PDF)](https://artur-portfolio-ecru.vercel.app/ai-app-red-flags.pdf)
- [Portfolio & self-diagnostic checklist](https://artur-portfolio-ecru.vercel.app)

## Contact

Telegram: [@ArturoPro346](https://t.me/ArturoPro346) · Email: [arturopro340@gmail.com](mailto:arturopro340@gmail.com) · [Portfolio](https://artur-portfolio-ecru.vercel.app)

Send an app link, repo or error screenshot — I'll reply with 3–5 concrete findings within 24 hours.
