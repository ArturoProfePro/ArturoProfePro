# Artur

Backend engineer, mostly Python. I build services where the hard part is the
data: multi-tenant Postgres, async pipelines, module boundaries that survive
the next feature. Fullstack when the product needs a UI.

## Stack

| Area | Tools |
|---|---|
| Backend | Python 3.13, FastAPI, SQLAlchemy 2 (async), Pydantic v2, Dishka, Alembic |
| Data | PostgreSQL (RLS, GIN, `FOR UPDATE`), Redis, SQLite |
| Frontend | TypeScript, React 19, Next.js 16 (App Router, RSC), Tailwind 4, Prisma 7, zod |
| Infra | Docker Compose, GitHub Actions, S3/MinIO, Cloudflare R2, Vercel |
| Media | ffmpeg, streamlink, faster-whisper, Remotion, Gemini / local vLLM |
| Also | C++ (Arduino/ESP32), Lua (Neovim) |

## Selected work

**[menio](https://github.com/ArturoProfePro/menio)** — multi-tenant restaurant
SaaS: QR menu, orders, payment ledger, POS adapters. Tenant isolation is
enforced by Postgres (`FORCE ROW LEVEL SECURITY`, `SET LOCAL app.tenant_id`),
money is an append-only journal rather than a balance column, POS integrations
share one contract suite. FastAPI + SQLAlchemy 2 + asyncpg, Next.js 16.
218 backend tests including RLS isolation and query-count regressions.

**[youtube-backend](https://github.com/ArturoProfePro/youtube-backend)** —
video platform API: accounts and channels, subscriptions, uploads, feed,
likes, threaded comments, playlists, watch progress. A modular monolith with
vertical slices, Dishka DI and one dependency direction
(`routes → service → repository → models`). The "no cross-module model
imports" rule is an executable test, not a diagram. 123 tests, ruff, mypy,
`alembic check`, CI.

**[xconnect-rework](https://github.com/ArturoProfePro/xconnect-rework)** —
demo rework of a B2B fiber-optics catalogue: Next.js 16 App Router with RSC,
Prisma 7, Tailwind 4, zod at every boundary. 48 unit and 28 Playwright tests,
including axe WCAG checks and mobile overflow.

**Private, available on request**

- **ClipRadar** — async Twitch highlight detector and 9:16 renderer:
  streamlink ring buffer, chat/audio burst detection, local vision model via
  vLLM with Gemini fallback, ffmpeg/ASS rendering. 332 tests, including e2e.
- **ytb-conveyor** — media automation pipeline: 26k lines, 980 tests,
  mypy strict, import-linter contracts (`cli > adapters > application >
  modules > ports > domain`), SQLite migrator with checksums and down
  migrations.
- **engnovate** — offline IELTS reading/listening app: Next.js 16, Neon
  Postgres, Cloudflare R2, server-side grading, SRS, 32 Vitest tests.

## How I work

- Schema changes ship with a migration and a test that reads the field back.
- Tests use real Postgres and Redis. Mocks are for third parties, not for the
  database I am trying to prove something about.
- Architecture rules are tests (AST import checks, import-linter), so they fail
  in CI instead of rotting in a document.
- Counters and ownership are decided in the service layer, never trusted from a
  request body.

## Now

Open to backend and fullstack roles, and to contract work on Python/Postgres
services. The fastest way to reach me is GitHub.
