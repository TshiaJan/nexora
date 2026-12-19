# Nexora

**Research anything. Create everything.**

One workspace with three engines - research, create and chat - and a single
token balance that does not lie to you. Free to start, no card, and your quiet
month costs you nothing.

---

## What is actually in here

| Mode | What it does | Cost |
| --- | --- | --- |
| **Chat** | Fast thinking partner for decisions, explanations, pressure-testing | 1x |
| **Create** | Finished drafts: blog posts, landing pages, emails, social, product copy, code, pitch outlines | 2x |
| **Research** | Searches the live web, cites what it used, argues the counter-case, ends with a recommendation | 4x |

Plus:

- **Token wallet** - every action shows its price *before* you send it, and the
  real cost is settled after. 1 token is about 4 characters of text.
- **Plans** - Free 25,000 tokens/month, Pro R249 for 2,000,000, Business R899 for
  8,000,000. Monthly reset, cancel any time.
- **Library** - every report and draft is saved automatically and readable later.
- **Usage** - a 14-day burn chart, per-mode totals, and a real list of requests.
- **Accounts** - email + password, scrypt hashing, httpOnly session cookies.
- **Billing** - Stripe Checkout and a signed webhook, wired end to end.

---

## Run it in two commands

```bash
npm install
npm run dev
```

Open http://localhost:3000 and create an account. That is the whole setup -
there is no database server to install and no keys needed to start.

> Requires **Node 18 or newer** (Next.js 14 requirement, not mine).

### Two modes: demo and live

Out of the box the app runs on a **demo engine**. Every screen, flow, token
charge and webhook works, and the output is clearly labelled as demo so nobody
mistakes it for a real model answer. Research deliberately returns a *research
plan* rather than fake citations - inventing sources would be worse than being
honest about the missing key.

To go live, copy `.env.example` to `.env.local` and add:

| Variable | What it unlocks |
| --- | --- |
| `OPENAI_API_KEY` | Real generation. Any OpenAI-compatible endpoint works - OpenAI, OpenRouter, Groq, Together, DeepSeek. |
| `OPENAI_BASE_URL` | Point at OpenRouter/Groq/your own vLLM instead of OpenAI |
| `MODEL_FAST` / `MODEL_SMART` | Which model sits behind each tier |
| `SERPER_API_KEY` | Live web search for Research mode (free tier available) |
| `STRIPE_SECRET_KEY` + price IDs | Real payments instead of demo upgrades |
| `STRIPE_WEBHOOK_SECRET` | Verifies that subscription events really came from Stripe |

With no Stripe key, choosing a plan upgrades you instantly and says plainly that
no card was charged - so you can test the entire product loop before you have a
merchant account.

---

## How the money-adjacent parts work

**Quota is checked twice.** Before generation, `minimumCost()` makes sure the
balance can cover the request at all. After generation, the exact cost is
calculated from real input + output length, deducted, logged, and shown to the
user. Nobody is charged for a request that never ran.

**Cost is predictable.** `tokens = (input chars + output chars) / 4 x mode x model`.
Chat 1x, Create 2x, Research 4x, Smart model 2.5x. That is the entire pricing
model - no credits, no conversion table, no expiry games.

**Free tier is real.** 25,000 tokens per month, no card, monthly refill. It is
enough for roughly 100 chat answers or 10 research reports, which is enough to
form an opinion.

**Plan changes are idempotent.** The webhook grants the plan and a fresh
allowance through one function (`applyPlan`), so checkout, renewal and
cancellation cannot drift apart.

---

## Project layout

```
app/
  page.tsx                 landing page
  pricing/                 plans + FAQ
  login/ signup/           auth screens
  app/                     the signed-in product
    layout.tsx             sidebar + token meter
    page.tsx               workspace (chat / research / create)
    library/ usage/ billing/
  api/
    auth/                  signup, login, logout
    generate/route.ts      the streaming core  <-- start here
    threads/ artifacts/ usage/
    billing/checkout       Stripe session (or demo upgrade)
    billing/webhook        signed subscription events
lib/
  db.ts                    JSON store - swap for Postgres in production
  auth.ts                  scrypt hashing, sessions, allowance refresh
  tokens.ts                the pricing model
  providers.ts             model adapter (OpenAI-compatible)
  search.ts                live web search
  demo.ts                  the offline engine
components/
  Workspace.tsx            composer + stream reader
  Markdown.tsx             safe renderer (React nodes, never raw HTML)
```

---

## Before you take real money

1. **Move off the JSON file.** `lib/db.ts` writes to `./data/db.json`, which is
   perfect for a VPS, Railway or Fly machine with a persistent disk. On Vercel
   or any serverless host the filesystem is per-instance and ephemeral, so swap
   that one file for Postgres (Prisma or `pg`) before launch. Nothing above it
   needs to change - the whole app talks to `db()` and `mutate()`.
2. **Rate limit `/api/generate`.** Right now the token wallet is the only brake.
   Add per-IP limits (Upstash, or a simple in-memory bucket) so a bot cannot burn
   a free account in a loop.
3. **Add email verification and password reset.** Neither is included; both are
   required in practice and expected by users.
4. **Set `NEXT_PUBLIC_SITE_URL`** to your real domain so Stripe redirects land
   in the right place, and point the Stripe webhook at
   `https://yourdomain/api/billing/webhook`.
5. **Terms and privacy.** You are holding email addresses and passing prompts to
   a third-party model provider - say so in both documents.
6. **Handle the "model is down" case loudly.** Currently a provider failure
   surfaces as a readable error and the user keeps their tokens. Keep it that
   way; do not silently retry and double-charge.

## What is deliberately not built yet

- Multi-seat team workspaces on Business (the plan exists, the seat logic does not).
- Streaming markdown tables and images inside responses.
- File upload / PDF reading. The Research engine currently works from text
  queries only.
- A public API and API keys (the obvious next revenue line once the UI is stable).

---

## Design notes

Dark, high-contrast, one accent gradient - the interface is meant to feel like a
workbench, not a chat toy. No UI framework and no CSS library: one design-system
stylesheet, so the whole thing stays light and easy to re-skin.

Model output is rendered through a hand-written markdown renderer that builds
React nodes. It never uses `dangerouslySetInnerHTML`, so a model (or a user)
cannot inject markup into the page.
