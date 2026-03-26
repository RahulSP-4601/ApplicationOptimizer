# API Cost Plan — Dev Stage, Launch, Scale

---

## Overview

This document covers every API and service needed to build the AI Job Application System, organised by the three stages of the business: development, launch, and scale. The goal is to build the full product as cheaply as possible in development, then grow costs in proportion with revenue.

**The core principle:** Your only real cost is OpenAI. Everything else is either free forever or free until you have hundreds of paying users. Spend your dev budget on test calls, not infrastructure.

---

## Stage 1: Dev Stage (Right Now)

**Target: Build the full product for under €50 total.**

Almost every service has a free tier generous enough to cover the entire development and beta phase. The only real spend is OpenAI API calls when testing the agents.

---

### OpenAI GPT-4o

**What it costs in dev:** ~€10–15 total (not per month — total across the whole dev phase)

You control this entirely. In dev you run maybe 20–30 test applications to check the agents work correctly. At ~€0.40 per full application chain, that is €8–12 for the entire dev phase. Only pay for what you actually test.

**Status: Pay per use — budget €15 total for dev**

---

### OpenAI GPT-4o-mini

**What it costs in dev:** ~€2 total

10x cheaper than GPT-4o. Runs the job parser, company research synthesis, soul doc interview questions, and talking points summary. Hundreds of test calls cost almost nothing. You will spend more time building these agents than paying for them.

**Status: Pay per use — nearly free in dev**

---

### Tavily AI (Company Research Search)

**What it costs in dev:** €0

Free tier: 1,000 searches per month. In dev you will run maybe 30–50 test applications, each using 3 Tavily searches. That is 90–150 searches total — comfortably within the free tier for the entire dev phase.

**Status: Free tier — upgrade at launch**

---

### Supabase (Database + File Storage + Auth)

**What it costs in dev:** €0

Free tier includes: 500MB database, 1GB file storage, 50,000 MAU authentication. More than enough for dev and a 50–100 person beta. Upgrade to the Pro plan only when you hit real user scale.

**Status: Free tier now → €25/month later**

---

### Clerk (Authentication)

**What it costs in dev:** €0

Free tier: 10,000 monthly active users. You will not get close to this in dev. Handles Google OAuth, LinkedIn OAuth, session tokens, and route protection out of the box. Do not pay for this until you are past 8,000 MAU.

**Status: Free tier now → €25/month later**

---

### Vercel (Frontend + API Hosting)

**What it costs in dev:** €0

Free Hobby plan covers everything in dev: unlimited deployments, custom domain, serverless functions, and CI/CD from GitHub. The only reason to upgrade is team seats or hitting serverless function execution limits under real production traffic.

**Status: Free tier now → €20/month at launch**

---

### pdf-parse (npm library)

**What it costs in dev:** €0 forever

Open source Node.js library. Extracts text from uploaded PDF CVs and cover letters. No API key, no account, no cost. Handles 95% of normal digital PDFs perfectly. Runs on your own server.

**Status: Free forever**

---

### AWS Textract (OCR Fallback)

**What it costs in dev:** €0 — skip for now

Only needed when pdf-parse fails on scanned or image-based PDFs. Free tier: 1,000 pages per month. In dev you will barely touch this. Do not set it up during development — add it only when users actually report upload failures.

**Status: Skip for now → add if pdf-parse proves insufficient**

---

### Stripe (Payments)

**What it costs in dev:** €0

Free to integrate completely. Use Stripe test mode during development — you can simulate subscriptions, payments, webhooks, and the customer portal without any real money moving. Only costs 2.9% + €0.30 per transaction when real payments happen at launch.

**Status: Test mode free — goes live at launch**

---

### Resend (Transactional Email)

**What it costs in dev:** €0

Free tier: 3,000 emails per month, 100 per day. In dev you will send maybe 50 test emails. Completely free. Use it to build and test all email flows (welcome, receipts, usage alerts) before launch.

**Status: Free tier now → €20/month later**

---

### PostHog (Product Analytics)

**What it costs in dev:** €0

Free tier: 1,000,000 events per month. You will not hit this until you have tens of thousands of active users. Tracks everything you need: soul doc completion rate, application funnel, agent step drop-offs, conversion from free to paid.

**Status: Free tier now → probably free for 2+ years**

---

### PDFKit + Docx.js (npm libraries)

**What it costs in dev:** €0 forever

Open source npm libraries. Generate downloadable PDF and DOCX files from the CV edit lists and cover letters. No API calls, runs entirely on your server. Zero cost ever.

**Status: Free forever**

---

### Cheerio (npm library)

**What it costs in dev:** €0 forever

Open source Node.js library. Fetches and scrapes job posting URLs to extract the job description text. No API key, no account needed. Works on any public web page.

**Status: Free forever**

---

### Dev Stage Total

| Service                             | Monthly Cost                      |
| ----------------------------------- | --------------------------------- |
| OpenAI GPT-4o + GPT-4o-mini         | ~€10–15 total (not per month)     |
| Tavily AI                           | €0                                |
| Supabase                            | €0                                |
| Clerk                               | €0                                |
| Vercel                              | €0                                |
| pdf-parse, PDFKit, Docx.js, Cheerio | €0                                |
| Stripe                              | €0 (test mode)                    |
| Resend                              | €0                                |
| PostHog                             | €0                                |
| AWS Textract                        | €0 (skip for now)                 |
| **Total**                           | **~€15 for the entire dev phase** |

---

---

## Stage 2: Launch (Month 3)

**Target: Product Hunt launch. 50–200 paid users. ~€370–420/month costs.**

Free tiers start running out when real users arrive. Upgrade the critical services before launch day, not after something breaks.

---

### OpenAI GPT-4o + GPT-4o-mini

**What it costs at launch:** ~€300/month (at 50 users)

This is your biggest variable cost and it scales linearly with users.

Calculation: 50 users × 15 applications per month average × €0.40 per application = €300/month.

The split matters: run GPT-4o only on Agents 2 and 3 (CV optimizer and cover letter). Run GPT-4o-mini on everything else (job parser, research synthesis, talking points, soul doc interview). This split is what keeps the per-application cost at €0.40 rather than €2.00.

**Status: Pay per use — scales with users**

---

### Tavily AI

**What it costs at launch:** €50/month

At 50 users running 15 applications each, you need 50 × 15 × 3 searches = 2,250 searches per month. This exceeds the free tier limit of 1,000. Upgrade to the Starter plan (€50/month for 5,000 searches) before launch day.

**Status: Upgrade required before launch**

---

### Vercel

**What it costs at launch:** €20/month

Upgrade from the free Hobby plan to Pro (€20/month) before launch. The free plan hits serverless function execution limits under real production traffic, especially with streaming AI responses. Upgrade before launch day to avoid surprises, not after users report issues.

**Status: Upgrade before launch day**

---

### Supabase

**What it costs at launch:** €0–25/month

The free tier may hold at 50 users — watch database size and file storage. If users upload 3–5 PDFs each at 500KB average, 50 users = ~75MB, well within the 1GB free tier. Upgrade to Pro (€25/month) only if you hit storage or connection pool limits.

**Status: Watch and upgrade if needed**

---

### Clerk

**What it costs at launch:** €0

At 200 paid users you might have 500–800 monthly active users total (including free tier). Still far below the 10,000 MAU free limit. Do not pay for this at launch.

**Status: Still free**

---

### Stripe

**What it costs at launch:** ~€72/month (deducted from revenue, not an additional cost)

50 users × €29/month = €1,450 in revenue. Stripe takes 2.9% + €0.30 per subscription = approximately €72 in fees. This is not an additional operating cost — it comes out of revenue automatically. Stripe Tax is included and handles EU VAT automatically.

**Status: Live with real payments — fees come from revenue**

---

### Resend

**What it costs at launch:** €0

200 users × 4 emails per month average = 800 emails. Still within the 3,000/month free tier. No upgrade needed.

**Status: Still free**

---

### PostHog

**What it costs at launch:** €0

200 users generating approximately 50,000 events per month. Well within the 1 million event free tier.

**Status: Still free**

---

### AWS Textract

**What it costs at launch:** €0–5/month

Only needed for scanned PDF fallback. A small percentage of users will upload scanned CVs. Free tier covers 1,000 pages/month. Add this before launch since you will have real users uploading real documents.

**Status: Add at launch — likely still within free tier**

---

### Launch Stage Total

| Service                         | Monthly Cost        |
| ------------------------------- | ------------------- |
| OpenAI GPT-4o + mini (50 users) | ~€300               |
| Tavily AI (Starter plan)        | €50                 |
| Vercel (Pro plan)               | €20                 |
| Supabase (free or Pro)          | €0–25               |
| Clerk                           | €0                  |
| Stripe fees                     | ~€72 (from revenue) |
| Resend                          | €0                  |
| PostHog                         | €0                  |
| AWS Textract                    | €0–5                |
| **Total operating costs**       | **~€370–400/month** |
| Revenue at 50 Pro users         | €1,450/month        |
| Gross margin                    | ~74%                |
| Break-even point                | ~18–20 paid users   |

---

---

## Stage 3: Scale (Month 6)

**Target: 500 paid users. ~€15,000 MRR. Optimise for margin.**

At this stage OpenAI is 90% of your cost base. Every optimisation you make to prompt length and model selection translates directly to margin improvement.

---

### OpenAI GPT-4o + GPT-4o-mini

**What it costs at scale:** ~€2,500–3,000/month

500 users × 15 applications × €0.40 = €3,000/month.

At this spend level (~$3,000+ per month), apply for OpenAI's usage-based discounts — available to high-volume customers. Also implement the two prompt optimisation strategies below.

**Prompt caching:** OpenAI discounts repeated context at ~50%. The soul document is sent to Agents 2 and 3 on every single application for every user. Caching it reduces those two agents' input token cost by roughly half. At scale this saves several hundred euros per month automatically.

**Context window management for free users:** Free tier users are capped at 3 applications per month. For their applications, only send the 2 most recent CVs and cover letters to Agents 2 and 3 instead of the full library. Pro users get everything. This keeps free tier API cost under €1.50 per user per month.

**Status: Pay per use — implement prompt caching at this stage**

---

### Tavily AI

**What it costs at scale:** ~€150–200/month

500 users × 15 applications × 3 searches = 22,500 searches per month. Move to a Scale or custom plan. At this search volume you have leverage to negotiate pricing directly with Tavily.

**Status: Negotiate custom pricing**

---

### Supabase

**What it costs at scale:** €25/month

Pro plan: 8GB database, 100GB file storage, unlimited MAU. Comfortably handles 500 users and their full document libraries. Only upgrade to the Team plan if you need multiple team members with admin access.

**Status: Pro plan — stable**

---

### Vercel

**What it costs at scale:** €20/month

Pro plan handles 500 users without issue. If you add a BullMQ job queue for async agent processing, consider moving the worker to Railway or Render (~€10–20/month additional) to keep it separate from the main Next.js deployment.

**Status: Pro plan — consider Railway for queue worker**

---

### Clerk

**What it costs at scale:** €0

500 paid users + free tier users = maybe 2,000–4,000 MAU. Still well below the 10,000 MAU free limit. Stay on free.

**Status: Still free — do not upgrade**

---

### Stripe

**What it costs at scale:** ~€435/month (from revenue)

500 users × €29/month = €14,500 revenue. Stripe takes 2.9% + €0.30 per subscription = ~€435. At this level consider moving to Stripe's negotiated rate for high-volume merchants, which can reduce fees to around 2.2%.

**Status: Fees from revenue — negotiate rate at this volume**

---

### Resend

**What it costs at scale:** €0–20/month

500 users × 5 emails per month = 2,500 emails. Still within free tier. Upgrade to paid plan (€20/month) at this stage for better deliverability monitoring and analytics — not because you need the higher volume limit.

**Status: Optional upgrade for monitoring**

---

### PostHog

**What it costs at scale:** €0

500 users generating maybe 250,000 events per month. Still within the 1 million event free tier. Stay free.

**Status: Still free**

---

### Redis via Upstash (BullMQ Job Queue)

**What it costs at scale:** €0–10/month

At 500 users running applications simultaneously, synchronous API calls start to create bottlenecks. Add BullMQ with Upstash Redis to queue agent jobs asynchronously. Upstash free tier: 10,000 commands per day. Pay-per-use after that — likely €5–10/month at this scale.

**Status: Add in month 5**

---

### AWS Textract

**What it costs at scale:** ~€0–5/month

At 500 users, maybe 50–100 upload scanned CVs per month. Free tier covers 1,000 pages. Probably still free or very cheap.

**Status: Likely still free**

---

### Scale Stage Total

| Service                          | Monthly Cost            |
| -------------------------------- | ----------------------- |
| OpenAI GPT-4o + mini (500 users) | ~€2,500–3,000           |
| Tavily AI (custom plan)          | ~€150–200               |
| Supabase (Pro plan)              | €25                     |
| Vercel (Pro plan)                | €20                     |
| Redis/Upstash (BullMQ)           | €0–10                   |
| Clerk                            | €0                      |
| Stripe fees                      | ~€435 (from revenue)    |
| Resend                           | €0–20                   |
| PostHog                          | €0                      |
| AWS Textract                     | €0–5                    |
| **Total operating costs**        | **~€2,750–3,300/month** |
| Revenue at 500 Pro users         | ~€14,500/month          |
| Gross margin                     | ~79%                    |

---

---

## Cost Tips — How to Keep Costs Low at Every Stage

---

### The Most Important Decision: GPT-4o vs GPT-4o-mini Split

This single decision determines whether your per-application cost is €0.40 or €2.00.

Run GPT-4o only on:

- Agent 2 (CV optimizer) — quality is the product here
- Agent 3 (Cover letter writer) — quality is the product here
- Soul doc final compilation — 3,000-word document needs the best model

Run GPT-4o-mini on everything else:

- Agent 0 (Job parser) — extraction task, mini handles it fine
- Agent 1 (Research synthesis) — summarisation task, mini handles it fine
- Agent 4 (Talking points) — short output, mini handles it fine
- Soul doc interview questions — conversational, mini handles it fine

Switching from GPT-4o to GPT-4o-mini on appropriate agents cuts your AI bill by approximately 60%.

---

### Implement Prompt Caching from Day One

OpenAI caches repeated context at approximately 50% discount. The soul document (2,000–4,000 words) is included in every Agent 2 and Agent 3 call for every user. That is a lot of repeated tokens.

Structure your prompts so the soul document always appears in the same position in the context. OpenAI's caching is automatic — you just need consistent prompt structure. At 500 users running 15 applications each, this saves approximately €300–500 per month with zero engineering effort beyond consistent prompt structuring.

---

### Cap Context for Free Tier Users

Free tier users get 3 applications per month. For their applications, limit the context sent to Agents 2 and 3:

- Only the 2 most recent tailored CVs (not the full library)
- Only the 1 most recent tailored cover letter
- Full soul document always included

Pro and Executive users get the full library sent. This keeps the free tier API cost at approximately €1.00–1.50 per user per month — well within the sustainable range for a lead generation tier.

---

### Services to Never Pay for Early

**PostHog:** Free up to 1 million events per month. You will not hit this until you have tens of thousands of active users. Do not pay for at least 2 years.

**Clerk:** Free up to 10,000 monthly active users. At 500 paid users you probably have 2,000–3,000 MAU. Only upgrade when you pass 8,000 MAU.

**AWS Textract:** Only needed for scanned PDF edge cases. pdf-parse handles the vast majority of CVs for free. Do not set up Textract in dev — add it only when users actually report upload failures.

**Resend beyond free tier:** 3,000 emails per month covers several hundred users. Only upgrade for better analytics, not for volume.

---

### Services to Upgrade Before Launch (not after)

**Vercel Pro (€20/month):** The free Hobby plan has serverless function execution limits that will cause issues under real production traffic with streaming AI responses. Upgrade the day before launch, not the day after something breaks.

**Tavily Starter (€50/month):** The free tier of 1,000 searches per month is exceeded by 50 users running 15 applications each (2,250 searches). Upgrade before launch.

---

### The Revenue vs Cost Relationship

At every stage, revenue comfortably covers costs:

| Stage            | Users    | Revenue    | Costs      | Margin |
| ---------------- | -------- | ---------- | ---------- | ------ |
| Dev              | 0        | €0         | ~€15 total | —      |
| Launch (month 3) | 50 paid  | €1,450/mo  | €370/mo    | 74%    |
| Growth (month 5) | 200 paid | €5,800/mo  | €1,200/mo  | 79%    |
| Scale (month 6)  | 500 paid | €14,500/mo | €3,000/mo  | 79%    |

Break-even happens at approximately 18–20 paid Pro subscribers. After that, every additional subscriber adds approximately €23 in gross profit (€29 revenue minus ~€6 in API costs).

---

### The One-Line Summary

Your only real cost is OpenAI. Keep GPT-4o for writing tasks and GPT-4o-mini for everything else, implement prompt caching, and you have a product with 75%+ gross margins from the first paying user.

---

_End of API cost plan._
