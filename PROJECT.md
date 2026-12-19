# Project: TokenTrim (LLM Cost Optimizer)

## What this is
A free web app for a take-home internship assignment from "Meterline" (a fictional company that sells discounted committed-use LLM API capacity and runs a routing gateway). The tool is also a lead-generation asset for Meterline.

## The problem
Teams building on LLM APIs usually pick one expensive model at launch and send every request to it, even easy jobs like classification. They don't use prompt caching or batch pricing, so their bill keeps growing. TokenTrim tells them how much they could save and how.

## User flow
1. A visitor arrives cold (tweet, newsletter, Hacker News). No login.
2. They describe their LLM workload, either in plain English or in a manual form.
3. They see an instant cost breakdown: current spend, cheaper models that meet their quality need, missed pricing levers, and total monthly and annual savings.
4. Email is asked ONLY after results are shown. They can save the report by email. High-savings users are offered a call with Meterline.
5. Every report has its own public URL with a rich link preview (dynamic Open Graph image showing the savings figure) so it can be shared. Email and company name are stripped from the public version.

## Workload input (per line; a workload can have several lines)
- Provider and model
- Requests per month
- Average input tokens and output tokens per request
- Task type: chat, classification/extraction, summarisation, code generation, RAG/Q&A, agentic/multi-step
- Quality requirement: "must stay frontier", "good enough is fine", "cheapest that works"
- Share of input that is a repeated prefix (for caching math)
- Share of requests that can wait up to 24 hours (for batch math)
Form state must persist across page reloads.

Models: at least 6 providers (OpenAI, Anthropic, Google Gemini, Mistral, DeepSeek, and one open-weight model on a hosted provider such as Llama on Groq or Together). Each provider needs its flagship, mid-tier and smallest model. Prices must be current as of the submission week.

## Plain-English intake (the ONLY place an LLM is used)
- A text box where the user describes the workload in their own words. Example: "We run a support bot on GPT-4-class models, about 40k chats a month, long system prompt, and a nightly job that tags 200k tickets." This should produce two lines.
- An LLM converts it to structured lines using JSON output, validated with a Zod schema in code.
- Show the extracted fields for the user to review and edit BEFORE any cost is calculated. Mark which values were inferred. If the text doesn't say a value, return null rather than guessing.
- If the LLM call fails, times out or returns invalid data, fall back to the manual form with a clear message. The tool must work with AI turned off.
- Full prompts go in PROMPTS.md.

## Cost engine (deterministic code, NO AI)
Pure TypeScript functions. For each line, calculate:
- Current monthly cost from published per-token prices
- Model downgrade: cheapest models whose quality tier meets the user's requirement for that task type
- Prompt caching: savings on the repeated prefix using each provider's real cache pricing
- Batch pricing: savings on the share of traffic that can wait
- Routing: a share of easy requests goes to a small model, the rest stays on the current one (state the assumed split and why)
- Committed capacity: Meterline's flat 20% off list price (state this assumption)

Levers interact, so DO NOT double-count. Order of application:
1. Current cost (baseline)
2. Downgrade or routing (pick the better per line, since they overlap)
3. Caching, applied to the model the line ends up on, never the replaced one
4. Batch, applied to the share that can wait, on the final model
5. Meterline 20% off, applied last on remaining spend

Quality tiers per task type go in MODEL_TIERS.md, each with a public benchmark, leaderboard or provider docs link. Every price must trace to an official pricing page listed in PRICING_SOURCES.md (URL + date checked).

## Results page
- Big headline numbers: current monthly spend, optimised monthly spend, annual savings
- Per-line breakdown: current model and cost, recommended change, savings, one-sentence reason
- Top three model options per line (price, quality tier, trade-off)
- Chart showing each lever's contribution (a waterfall from current to optimised spend is preferred)
- Savings over $1,000/month: show Meterline prominently as the way to capture more
- Savings under $50/month or already efficient: say so honestly, do not invent savings, offer a "tell me when prices drop for my stack" signup instead
- Visual quality matters; this is the page people screenshot and share

## Lead capture and abuse protection
- Email required; company name, role and monthly LLM spend band optional
- Stored in a real backend (Supabase Postgres)
- Transactional email via Resend with a link to the report
- Rate limit per IP on the lead form and LLM endpoint (Upstash Redis), maximum input length (about 1,000 characters), and a hard daily spend cap on the LLM key (about $2/day so a visitor can never cost more than $5/day). Document what happens when the cap is hit.

## Tech stack (already chosen)
Next.js (App Router, TypeScript) with React Compiler enabled (turn off if the form misbehaves), Tailwind + shadcn/ui, Recharts, react-hook-form + Zod with localStorage persistence, Supabase, Upstash Redis, Resend, next/og for OG images, Vitest + ESLint + tsc, GitHub Actions CI, deploy on Vercel. Do NOT enable Next.js Cache Components.

## Hard constraints
- No secrets in the repo or client bundle; all LLM calls go through server routes
- No website builders or prebuilt dashboard templates
- Lighthouse mobile: Performance ≥ 85, Accessibility ≥ 90, Best Practices ≥ 90
- Accessible, mobile-friendly UI
- Conventional Commits with meaningful messages (e.g. "fix: fall back to manual form when intake JSON fails schema"); commits on at least 5 distinct days
- At least 8 automated tests: 5+ on the cost engine (one must prove levers aren't double-counted) and 2+ on validating LLM output
- CI (lint, type-check, tests) must be green on the latest commit

## Required Markdown files at repo root
README.md, ARCHITECTURE.md, BUILD_LOG.md (one entry per day, exact format below), RETRO.md, TESTS.md, PRICING_SOURCES.md, MODEL_TIERS.md, PROMPTS.md, GTM.md, UNIT_ECONOMICS.md, CUSTOMER_CONVERSATIONS.md, LANDING_COPY.md, METRICS.md, plus .github/workflows/ci.yml.

BUILD_LOG entry format:
## Day N — YYYY-MM-DD
**Hours worked:** X
**Shipped today:** ...
**Learned:** ...
**Stuck on:** ...
**Tomorrow:** ...

## Current state
The Next.js scaffold exists (package.json created). Still to do: typecheck and test scripts, Vitest, CI workflow, shadcn init, the doc files, price data, and everything else above.

## How I want you to work
- Ask before building anything big. Do only what I explicitly ask for in each message.
- Plain-language explanations, practical over abstract.
- Never invent prices, benchmarks or customer conversations. If you can't verify a number from an official page, flag it.
- Keep AI out of the cost math.
- I will be writing the docs (RETRO, GTM, customer conversations) in my own words, so don't generate those unless I ask.