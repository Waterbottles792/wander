# Wander — Build Plan

## Vision
An AI agent that visits your deployed web or mobile app as a first-time user, explores it autonomously, and returns a plain-English report of everything that broke, confused, or failed — before your real users find it.

Target: indie founders, solo devs, small teams who ship fast and can't afford QA.
Monetization: subscription (free trial → $29/mo starter → $99/mo pro).

---

## Phase 1 — Core Agent (Week 1–2)
**Goal**: Working CLI tool that can explore a URL and return findings. No UI, no auth, no billing.

### Tasks
- [ ] Monorepo setup: `pnpm workspaces`, `packages/agent`, `apps/api`, `apps/web`
- [ ] `packages/agent`: Playwright launch → DOM snapshot → Claude decision loop
  - System prompt: "You are a first-time user of this app. Your goal is to explore it thoroughly. At each step, decide: what should a new user do next? Click, fill a form, navigate, or stop if you've hit an error or explored enough."
  - Action schema (Zod): `{ action: 'click'|'fill'|'navigate'|'stop', selector?: string, value?: string, reason: string }`
  - Error detection: console errors, HTTP 4xx/5xx, broken images (`img` with no naturalWidth), layout overflow
  - Max 50 steps per run, configurable
- [ ] `packages/shared`: Zod schemas for Run, Finding, Action
- [ ] CLI script: `pnpm agent:test <url>` — prints JSON findings to stdout
- [ ] `.env.example` with `ANTHROPIC_API_KEY`, `DATABASE_URL`, `REDIS_URL`

**Done when**: `pnpm agent:test https://example.com` returns a findings array.

---

## Phase 2 — API + Queue (Week 2–3)
**Goal**: HTTP API that accepts a URL, queues a run, returns results async.

### Tasks
- [ ] `apps/api`: Express + TypeScript skeleton
- [ ] Prisma schema: `User`, `Run`, `Finding`
  ```
  Run: id, userId, url, status(queued|running|done|failed), createdAt, finishedAt
  Finding: id, runId, type(error|confusion|broken), description, screenshotUrl, step
  ```
- [ ] BullMQ: `run-queue` — worker calls agent loop, writes findings to DB
- [ ] REST endpoints:
  - `POST /runs` — create run, enqueue job, return `{ runId }`
  - `GET /runs/:id` — return run + findings
  - `GET /runs` — list runs for authed user
- [ ] Webhook endpoint for Clerk user creation → upsert User row
- [ ] Upload screenshots to S3 (or Cloudflare R2) during agent run

**Done when**: `curl -X POST /runs -d '{"url":"..."}' ` returns a runId and polling GET returns findings.

---

## Phase 3 — Frontend Dashboard (Week 3–4)
**Goal**: Users can submit a URL, watch run status, and read the report.

### Tasks
- [ ] `apps/web`: Next.js 14 App Router + Tailwind + shadcn/ui
- [ ] Clerk auth: sign-up/sign-in pages, middleware protection
- [ ] Dashboard pages:
  - `/` — submit URL form + run history list
  - `/runs/[id]` — run status (polling or SSE) + findings list + screenshots
- [ ] Finding card component: type badge, description, screenshot thumbnail, step number
- [ ] Empty state + loading skeletons
- [ ] Mobile-responsive (Tailwind)

**Done when**: A user can sign up, submit a URL, and read a findings report in the browser.

---

## Phase 4 — Billing + Launch (Week 4–5)
**Goal**: Stripe subscriptions, usage limits, ready to charge.

### Tasks
- [ ] Stripe: products (Free/Starter/Pro), Checkout session, webhook handler
  - Free: 3 runs/month, 20 steps/run
  - Starter ($29/mo): 50 runs/month, 50 steps/run
  - Pro ($99/mo): unlimited runs, 100 steps/run, email report delivery
- [ ] `User` table: `stripeCustomerId`, `plan`, `runsThisMonth`
- [ ] Gate `POST /runs` by plan limits — return 402 if over limit
- [ ] Billing page in dashboard: current plan, usage meter, upgrade button
- [ ] Email report: Resend API — send findings summary on run completion (Pro tier)
- [ ] Deploy: Railway (api + redis + postgres) + Vercel (web)
- [ ] Landing page on `/` (pre-auth): headline, demo GIF, pricing table, sign-up CTA

**Done when**: End-to-end paid flow works; deployed and accessible.

---

## Phase 5 — Post-Launch (Backlog)
- Slack/Discord webhook notifications on run completion
- GitHub Actions integration (run Wander on every deploy)
- Scheduled monitoring (run every 24h, alert on new findings)
- Mobile app support (Appium or Maestro)
- Visual regression diffing (compare screenshots run-to-run)
- Team/org multi-tenancy
- Custom agent personas ("act like a confused elderly user", "act like a power user")
- API key access (for CI pipelines without OAuth)

---

## Key Technical Decisions

| Decision | Choice | Why |
|---|---|---|
| AI model | Claude claude-sonnet-4-6 | Best reasoning for DOM navigation; tool-use support |
| Browser | Playwright | More reliable than Puppeteer; built-in screenshot + network interception |
| Queue | BullMQ + Redis | Simple, battle-tested, Railway has Redis |
| DB | Postgres + Prisma | Relational fits Run/Finding/User; Prisma keeps types in sync |
| Auth | Clerk | Fastest path to working auth; handles email/social/magic link |
| Payments | Stripe | Standard; good webhook DX |
| Hosting | Railway + Vercel | Railway for stateful services, Vercel for Next.js |

---

## Risk Log
| Risk | Mitigation |
|---|---|
| Claude picks wrong selectors | Use `data-testid` hints in prompt; fall back to `aria-label` then text content |
| Infinite loops on dynamic SPAs | Hard step limit (50); detect repeated actions in agent loop |
| Screenshot storage costs | Compress to JPEG 80%; delete after 30 days |
| Rate limits on Anthropic API | Per-run concurrency limit (max 3 parallel runs per account) |
| App login walls blocking exploration | Let user optionally provide credentials in run config |
