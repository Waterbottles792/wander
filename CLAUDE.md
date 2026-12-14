# Wander — AI App Explorer / Automated First-User QA Agent

## What This Is
Wander is a B2B SaaS that sends an AI agent to explore your deployed web app like a brand-new user. It clicks buttons, fills forms, navigates flows, and returns a structured report of what broke, what was confusing, or what failed — before your real users do.

## Stack
- **Backend**: Node.js (Express) + TypeScript
- **Browser automation**: Playwright (headless Chromium)
- **AI**: Claude claude-sonnet-4-6 via Anthropic SDK — drives the agent's decisions (what to click, what to fill, what to flag)
- **Queue**: BullMQ + Redis — each crawl run is a job
- **DB**: PostgreSQL (Prisma ORM) — stores runs, findings, users
- **Auth**: Clerk (JWT, webhooks for user lifecycle)
- **Frontend**: Next.js 14 (App Router) + Tailwind + shadcn/ui
- **Payments**: Stripe (subscription tiers)
- **Hosting**: Railway (backend + Redis + Postgres) + Vercel (frontend)

## Project Layout
```
wander/
  apps/
    web/          # Next.js frontend (dashboard, auth, billing)
    api/          # Express API + BullMQ worker
  packages/
    agent/        # Core Playwright + Claude agent loop
    shared/       # Shared types/schemas (Zod)
  prisma/         # Schema + migrations
  PLAN.md         # Detailed phased build plan
  CLAUDE.md       # This file
```

## Core Agent Loop (packages/agent)
1. Launch Playwright browser, navigate to target URL
2. Capture DOM snapshot + screenshot
3. Send snapshot to Claude with a system prompt: "You are a first-time user. Decide the next action (click/fill/navigate/stop) and explain why."
4. Execute the action
5. Detect errors (console errors, 4xx/5xx, broken images, layout overflow)
6. Loop until Claude says stop or max steps hit
7. Return structured findings array

## Key Rules
- Never hardcode API keys — use `.env` (see `.env.example`)
- Prisma migrations run explicitly (`prisma migrate deploy`) — never auto-migrate in prod
- Agent loop max steps default: 50 (configurable per run)
- One worker process per Railway instance; scale horizontally via Redis queue
- All agent findings stored as JSONB in Postgres — no separate vector DB needed for MVP
- Keep the agent prompt in `packages/agent/src/prompt.ts` — single source of truth

## Commands
```bash
pnpm install          # install all workspaces
pnpm dev              # starts api + web in parallel
pnpm agent:test       # run agent against a local test URL
pnpm db:migrate       # prisma migrate dev
pnpm db:studio        # prisma studio
```

## Do Not
- Add a separate Python service for the AI — Claude API works fine from Node
- Use Puppeteer — Playwright is already chosen
- Build a visual regression diffing feature in MVP — that's post-launch
- Add team/org multi-tenancy in MVP — single-user accounts only
