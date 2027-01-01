# Artur

**AI-native full-stack engineer** — Python/PostgreSQL + Next.js. I build working products fast, then ship them with tests, docs and deploy.

[Portfolio](https://artur-portfolio-ecru.vercel.app) · [Telegram](https://t.me/ArturoPro346) · [Email](mailto:arturopro340@gmail.com) · Open to contract work and backend/fullstack roles.

## What I do

- **Web apps & MVPs** — FastAPI + PostgreSQL + Next.js: customer portals, dashboards, SaaS, internal tools.
- **AI automation & RAG** — LLM assistants over company knowledge, n8n/Make workflows, parsers, CRM integrations.
- **Telegram bots & Mini Apps** — lead capture, booking, payments, admin panels, notifications.
- **Audit & repair** — I fix AI-generated code: bugs, leaked secrets, missing tests, broken deploys.

I use AI as an accelerator, not as a replacement for engineering: I review the code, write tests, check edge cases and security, and own the result.

## Selected work

**[menio](https://github.com/ArturoProfePro/menio)** — multi-tenant restaurant SaaS: QR menu, orders, payment ledger, POS adapters. Tenant isolation is enforced by Postgres (`FORCE ROW LEVEL SECURITY`, `SET LOCAL app.tenant_id`), money is an append-only journal, POS integrations share one contract suite. FastAPI + SQLAlchemy 2 + Next.js 16. **218 backend tests** including RLS isolation and query-count regressions; local demo stack starts from the README.

**[youtube-backend](https://github.com/ArturoProfePro/youtube-backend)** — video platform API: accounts and channels, subscriptions, uploads, feed, likes, threaded comments, playlists, watch progress. A modular monolith with vertical slices and Dishka DI; the "no cross-module model imports" rule is an executable test. **123 tests** on real Postgres and Redis, ruff, mypy, `alembic check`, CI.

**[xconnect-rework](https://github.com/ArturoProfePro/xconnect-rework)** — demo rework of a B2B fiber-optics catalogue: Next.js 16 App Router with RSC, Prisma 7, Tailwind 4, zod at every boundary. **48 unit + 28 Playwright tests**, including axe WCAG checks and mobile overflow.

**[hackathon](https://github.com/ArturoProfePro/hackathon)** — ED-Tech RAG assistant: FastAPI + Gemini File Search over uploaded PDF/DOCX corpora, answers with sources, fallback chat, static web UI.

**[SpellLearn](https://github.com/ArturoProfePro/SpellLearn)** — Java/Forge learning engine inside Minecraft 1.20.1: IELTS English and German B1→B2, 399 Reading + 113 Listening tests, Anki intervals, Iron's Spells integration, AI settings.

**[SelfBalancig-Robot](https://github.com/ArturoProfePro/SelfBalancig-Robot)** — Arduino Uno self-balancing robot in C++: MPU6050 DMP at 100 Hz, quadrature encoders, cascaded PID (angle + speed), PWM motors, Bluetooth telemetry.

**Private, available on request**

- **ClipRadar** — async Twitch highlight detector and 9:16 renderer: streamlink ring buffer, chat/audio burst detection, local vision model via vLLM with Gemini fallback, ffmpeg/ASS rendering. 332 tests, including e2e.
- **ytb-conveyor** — media automation pipeline: 26k lines, 980 tests, mypy strict, import-linter contracts, SQLite migrator with checksums and down migrations.

**Also live:** [Минусовка](https://vocalremover-web.vercel.app) — vocal/instrumental split web app; [Engnovate Offline Library](https://engnovate-obliteration.vercel.app) — offline IELTS Reading/Listening app.

## Stack

| Area | Tools |
|---|---|
| Backend | Python 3.13, FastAPI, SQLAlchemy 2 (async), Pydantic v2, Dishka, Alembic |
| Data | PostgreSQL (RLS, GIN, `FOR UPDATE`), Redis, SQLite |
| Frontend | TypeScript, React 19, Next.js 16 (App Router, RSC), Tailwind 4, Prisma 7, zod |
| Infra | Docker Compose, GitHub Actions, S3/MinIO, Cloudflare R2, Vercel, Neon |
| AI / automation | Gemini API, OpenAI API, Claude / Codex, RAG / File Search, n8n, Telegram Bot API, ffmpeg, whisper |
| Also | C++ (Arduino/ESP32), Java (Forge), Lua (Neovim) |

## How I work

- Outcome first: clarify the result, constraints, deadline and budget before quoting.
- Short iterations with a demo every 2–3 days; fixed scope and milestones.
- Schema changes ship with a migration and a test that reads the field back.
- Tests use real Postgres and Redis. Mocks are for third parties, not for the database I am trying to prove something about.
- Architecture rules are tests (AST import checks, import-linter), so they fail in CI instead of rotting in a document.
- Hand over the repository, README, migrations and deploy notes; the client keeps the code.

## Для заказчиков из России и СНГ

Собираю сайты и веб-приложения, Telegram-ботов, RAG-ассистентов и AI-автоматизацию для бизнеса. Беру задачу от идеи до деплоя и поддержки. Цены и форматы — на [портфолио-сайте](https://artur-portfolio-ecru.vercel.app), там же [one-pager PDF](https://artur-portfolio-ecru.vercel.app/artur-one-pager.pdf).

- AI-автоматизация и интеграции — от 25 000 ₽
- Telegram-боты и Mini Apps — от 20 000 ₽
- Веб-приложения и MVP — от 90 000 ₽
- Аудит и починка ИИ-кода — от 10 000 ₽

Telegram: [@ArturoPro346](https://t.me/ArturoPro346) · Почта: [arturopro340@gmail.com](mailto:arturopro340@gmail.com)
