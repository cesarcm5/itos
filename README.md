# ITOS

ITOS helps first-time investors in Mexico answer three questions with real market data:

1. **How much can I invest each month** without putting my finances at risk?
2. **Where should I put it**, given when I'll need the money?
3. **What would that habit have produced** if I had started years ago?

| | |
|---|---|
| **Frontend** | https://itos-nu.vercel.app |
| **Backend** | https://itos-production.up.railway.app (`/health`) |
| **Test account** | Open sign-up: create an account from the login page |
| **AI prompts and specs** | [`prompts/`](./prompts) |

## What I built and why

**Who it's for.** Ana, 27, a salaried professional in Mexico. She has a steady income and knows her expenses, but she has never invested. She wants a clear place to start, not a trading terminal. Most stock apps answer "what is AAPL doing today?" A beginner's real question is "where do I start, and how much?" ITOS is built around that question.

**Features**
- **4-step onboarding** (income, expenses, emergency fund, horizon, risk). It takes under a minute, and progress is saved if the user leaves halfway.
- **"How much to invest."** `surplus = income − expenses`, then 30 / 50 / 70 % of it for low / medium / high risk. **With no emergency fund (6 × expenses), the suggestion is 0**, and the app tells the user to build the fund first in fixed income (CETES, high-yield savings). Every number shows how it was calculated.
- **"Where to invest."** A curated set of ETFs by horizon and risk (SHY, BND, VOO, VTI, VXUS, QQQ…), plus a short ETF explainer. It's a hardcoded table, so it **costs zero API credits**.
- **Stock page.** Symbol search (debounced), quote, and a price chart (1M / 6M / 1Y / 5Y).
- **Simulator.** "If I had invested X per month in Y for Z years." One buy at each monthly close, fractional shares, price return only, always shown with a "past performance… not financial advice" disclaimer.
- **Price alerts by email** ("tell me when VOO goes below $X") and a **watchlist**.
- Every data view has loading (skeletons), empty, error + retry, and **stale** states.

**What I left out, and why**
- **Real-time streaming / WebSockets.** Twelve Data's free plan only streams trial symbols. Polling with a short quote cache is honest about the data.
- **Brokerage integration, portfolio tracking, buying assets.** Out of scope for "where do I start". It would also require regulatory work.
- **Mexican stocks (BMV).** Twelve Data's free plan only covers US markets, so the app suggests US-listed ETFs, which Mexicans can buy through SIC brokers.
- **Dividends in the simulator.** Price return only keeps the math simple and conservative. The disclaimer says so.
- **AI-generated advice.** Recommendations are rule-based and explainable on purpose. For money decisions, a beginner should be able to see the math.

## Architecture

```
Browser ──► Next.js (Vercel)                    ──► Express API (Railway) ──► marketCache ──► twelveData.ts ──► Twelve Data
            /api/auth/[action]  sets cookies         requireAuth (JWT)         (Postgres)      the ONLY upstream
            /api/proxy/[...path] adds Bearer         Zod → service → JSON                      caller
                                                          │
                                                          └──► Supabase Postgres (Drizzle) · Resend (emails) · node-cron (alerts)
```

- **The browser never calls the API, Twelve Data or Supabase directly.** Login and register go through `/api/auth/[action]`, which stores the tokens in **httpOnly, Secure, SameSite=Lax cookies**, so browser JS can never read them (XSS-safe). Every other call goes through `/api/proxy/[...path]`, which reads the cookie and adds `Authorization: Bearer`. `API_URL` is server-only.
- **The API uses Bearer tokens only, with no cookies**, because Vercel and Railway are on different domains.
- **Backend layering:** routes are thin (Zod validation → service → response). All logic lives in `services/`. `recommendation.ts` and `simulator.ts` are pure functions with unit tests. Errors are `AppError`s mapped to `{ error: { code, message, retryAfter? } }`.

| Layer | Stack |
|---|---|
| Frontend | Next.js 16 (App Router), TypeScript, Tailwind, shadcn/ui, Recharts, TanStack Query, React Hook Form + Zod, Motion, GSAP (landing only) |
| Backend | Express 5, TypeScript (strict), Zod, Drizzle ORM, node-cron, Resend |
| Data | Supabase Postgres (Postgres only, no Supabase Auth), Twelve Data |
| Hosting | Vercel (frontend), Railway (backend, always-on so the cron runs) |

## Key decisions and trade-offs

### 1. The upstream budget is the hardest constraint
Twelve Data's free plan allows **8 credits/min and 800/day**, and each symbol costs one credit per request. I designed around it:

- **Persistent cache in Postgres** (`market_cache`, jsonb), so it survives restarts. TTLs: quote 60 s, daily history 12 h, monthly history 24 h, symbol search 7 d, USD/MXN 24 h.
- **One series per interval, sliced per range.** 1M and 6M share one daily call. 1Y, 5Y and the simulator share one monthly call.
- **Identical in-flight requests share one upstream call.** Ten users opening VOO at the same time spend one credit.
- **Self-imposed caps of 7/min and 750/day**, below the provider limits. Daily counters live in the DB (`api_usage`) and are incremented atomically with `INSERT … ON CONFLICT DO UPDATE … WHERE credits + n <= limit RETURNING`, so concurrent requests can't overshoot.
- **A 100 credits/day quota per user** (`user_api_usage`), so one user can't drain the budget for everyone. It is charged in the same transaction as the global counter. The user is read from `AsyncLocalStorage`, so market-data functions don't need a `userId` parameter. Cache hits are free, and alerts aren't charged to anyone.
- **Graceful degradation.** When the budget is exhausted or upstream fails, the API serves the expired cache with `stale: true` and the UI shows a badge. With nothing cached, it returns `503 RATE_LIMITED` with `retryAfter`.
- Twelve Data can return **HTTP 200 with an error in the body**, so every response is checked and validated with Zod.

*Trade-off:* Postgres is slower than Redis as a cache, but it costs $0 and adds no new infrastructure.

### 2. Auth: short JWT + rotating refresh tokens
- Access JWT (HS256) valid for **15 min**. Opaque refresh token valid for **30 days**, stored only as a SHA-256 hash.
- **Rotation with token families.** Each refresh issues a new token. Reusing an already rotated token revokes the whole family (theft detection). A **30 s grace window** covers parallel requests or tabs that send the same token.
- **Silent refresh in the Next.js proxy.** A missing or rejected access token is refreshed once and the request is retried, so users don't get logged out every 15 min.
- Login doesn't leak whether an email exists (constant-time bcrypt compare against a dummy hash). Auth routes are rate-limited per IP, and the post-login redirect only accepts same-origin paths (no open redirects).
- RLS is enabled on every table with no policies, which blocks Supabase's public API. Only the Express API (table owner) can read data.

*Trade-off:* a stolen access token can't be revoked before it expires (15 min max). Register returns `EMAIL_TAKEN`, a deliberate UX choice that is mitigated by the rate limit.

### 3. Price alerts inside the API
- node-cron runs every 15 min, Mon–Fri, during US market hours (`ALERTS_CRON_ENABLED`). `POST /internal/check-alerts` (with an `x-cron-secret` header, compared in constant time) runs the same check on demand.
- Alerts are grouped by unique symbol (5 users watching AAPL = 1 credit), at most 7 symbols/min, reusing the quote cache.
- **Each alert fires once:** `UPDATE … WHERE status = 'active' RETURNING`, and an email goes out only for rows that changed. Each user can have up to 5 active alerts.

*Trade-off:* the check samples the price every 15 min, so a brief cross between checks can be missed. Exchange holidays aren't modeled.

### 4. Other choices
- **Express 5** over Hono/Fastify: the test's preferred stack, and the upstream rate limit, not the framework, is the bottleneck.
- **Motion for the app, GSAP only for the landing**, instead of mixing several animation libraries. Animations respect `prefers-reduced-motion`.
- **Rule-based recommendations** with the math visible, instead of an LLM: deterministic, testable and explainable.

## How I worked with AI

Spec first: I wrote the product, backend and frontend specs ([`prompts/spec/`](./prompts/spec)) before any code. Then I built one feature per Claude Code session, each on its own branch from `develop`, reviewing every diff. Tools, models, the rules file, every prompt in order, and where the AI got things wrong are in [`prompts/README.md`](./prompts/README.md).

## Testing

```bash
cd backend && npm test
```

82 tests (Vitest + Supertest) cover the recommendation and simulator math, the cache (TTL, in-flight dedupe, stale fallback), the rate limiter and per-user quota, Twelve Data error handling, auth (including refresh rotation and reuse detection), the auth rate limits, the alert scheduler and the routes.

## Time spent

About **6 hours**, compared with the 3-hour estimate.

## What I would do with more time

- **Scale beyond one instance.** The per-minute window, in-flight dedupe and alert-run lock are in memory, which is fine for one Railway instance. With replicas, move them to Redis or Postgres (`pg_advisory_lock` for the cron).
- **Cache cleanup.** A job to delete long-expired `market_cache` rows (every new search adds one).
- **More reliable alerts.** Use the interval's high/low instead of a point-in-time price, add a market-holiday calendar, and add an outbox with retries for failed emails.
- **A better simulator.** Dividends (total return), MXN conversion using the cached USD/MXN rate, and comparing two assets side by side.
- **Product.** Track real contributions against the plan, a monthly reminder email, and Mexican fixed-income data (CETES) for the emergency-fund step.
- **Quality.** Frontend component and E2E tests (Playwright), plus CI running tests and lint on every PR.

---

# Run it locally

## 1. Requirements
- **Node.js 22** or newer, and npm
- Free accounts and API keys for:

| Service | What for | Where to get it |
|---|---|---|
| **Supabase** | Postgres database | supabase.com → New project → Connect → connection string |
| **Twelve Data** | Market data | twelvedata.com → sign up → API key in the dashboard |
| **Resend** | Alert emails | resend.com → API Keys |

## 2. Clone the repository
```bash
git clone https://github.com/cesarcm5/itos.git
cd itos
```

## 3. Set up the backend
```bash
cd backend
npm install
cp .env.example .env
```

Fill in `backend/.env`:

| Variable | Example | Notes |
|---|---|---|
| `DATABASE_URL` | `postgresql://postgres.xxx:<password>@aws-0-xx.pooler.supabase.com:5432/postgres` | Supabase **pooler** connection string, Session mode |
| `JWT_SECRET` | `<random string, 32+ chars>` | Generate with `openssl rand -hex 32` |
| `TWELVE_DATA_API_KEY` | `<your key>` | |
| `RESEND_API_KEY` | `<your key>` | Required. Any valid Resend key works locally |
| `EMAIL_FROM` | `ITOS <onboarding@resend.dev>` | |
| `CRON_SECRET` | `<random string, 16+ chars>` | Protects `/internal/check-alerts` |
| `ALERTS_CRON_ENABLED` | `false` | Keep `false` locally to save API credits |
| `CORS_ORIGIN` | `http://localhost:3000` | Frontend origin |
| `APP_URL` | `http://localhost:3000` | Used in email links |
| `TRUST_PROXY` | `1` | Proxy hops in front of the API: `1` locally, `2` in production (Vercel → Railway edge) |
| `PORT` | `4000` | |

Create the database tables and start the API:
```bash
npm run db:migrate
npm run dev
```

Open `http://localhost:4000/health`. It should return `{ "status": "ok", "db": "ok" }`.

## 4. Set up the frontend
In a new terminal:
```bash
cd frontend
npm install
cp .env.example .env.local
```

Set `API_URL=http://localhost:4000` in `frontend/.env.local` (server-side only, never exposed to the browser), then:
```bash
npm run dev
```

Open `http://localhost:3000`, create an account, and complete the financial profile.

## 5. Available scripts
**Backend** (`cd backend`)
| Command | What it does |
|---|---|
| `npm run dev` | Starts the API with hot reload |
| `npm run build` | Compiles TypeScript to `dist/` |
| `npm start` | Runs the compiled API |
| `npm test` | Runs unit and integration tests |
| `npm run db:generate` | Creates a migration from schema changes |
| `npm run db:migrate` | Applies pending migrations |

**Frontend** (`cd frontend`)
| Command | What it does |
|---|---|
| `npm run dev` | Starts Next.js in development mode |
| `npm run build` | Production build |
| `npm start` | Runs the production build |
| `npm run lint` | Lints the code |

## 6. Testing price alerts locally
1. Create an alert from any stock page, with a target close to the current price.
2. Run:
   ```bash
   curl -X POST http://localhost:4000/internal/check-alerts \
     -H "x-cron-secret: <your CRON_SECRET>"
   ```
3. If the condition is met, the alert changes to "triggered" and an email is sent.

## 7. Deployment
**Database (Supabase)**
1. Create the project and copy the pooler connection string (Session mode).
2. Run `npm run db:migrate` from `backend/` with `DATABASE_URL` pointing to it.

**Backend (Railway)**
1. New project → Deploy from GitHub repo → root directory `backend`.
2. Build command `npm run build`, start command `npm start`.
3. Add the environment variables from step 3, with `ALERTS_CRON_ENABLED=true`, `TRUST_PROXY=2`, and the Vercel URL in `CORS_ORIGIN` and `APP_URL`.
4. Settings → health check path `/health`. Keep **Serverless disabled** so the alert cron keeps running.
5. Generate a public domain.

**Frontend (Vercel)**
1. New project → import the repo → root directory `frontend`.
2. Add `API_URL` with the Railway public URL.
3. Deploy, then add the Vercel URL to `CORS_ORIGIN` and `APP_URL` in Railway.

## 8. Troubleshooting
| Problem | Fix |
|---|---|
| API exits on startup | A required env var is missing or too short; the error names it (validated in `src/config.ts`) |
| Backend can't connect to the database | Use the **pooler** connection string (Session mode), not the direct one; check the password |
| Browser shows CORS errors | `CORS_ORIGIN` must match the frontend URL exactly, without a trailing slash |
| "Market data limit reached" | The API caps itself at 7 calls/min and 750/day, plus 100/day per user. Wait a minute (or until midnight UTC); cached data keeps being served as stale |
| Alert emails don't arrive | Check `RESEND_API_KEY`; Resend's test sender only delivers to your own address until you verify a domain; check spam |
| Supabase project paused | Free projects pause after 7 days without activity; resume it from the dashboard |
