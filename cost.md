# API Cost Table — Dev, Launch, Scale

| API / Service                                                  | Dev Stage                    | Launch (Month 3)                       | Scale (Month 6)               |
| -------------------------------------------------------------- | ---------------------------- | -------------------------------------- | ----------------------------- |
| **AI Models**                                                  |                              |                                        |                               |
| OpenAI GPT-4o _(CV optimizer + cover letter)_                  | ~€10 total (test calls only) | ~€240/mo (50 users)                    | ~€2,400/mo (500 users)        |
| OpenAI GPT-4o-mini _(job parser, research, summary, soul doc)_ | ~€2 total (nearly free)      | ~€60/mo                                | ~€600/mo                      |
| **Search**                                                     |                              |                                        |                               |
| Tavily AI _(3 searches per application)_                       | €0 — free tier (1,000/mo)    | €50/mo — Starter plan                  | ~€150/mo — Scale plan         |
| Cheerio npm _(scrapes job URLs)_                               | €0 — free forever            | €0 — free forever                      | €0 — free forever             |
| **Database + Storage**                                         |                              |                                        |                               |
| Supabase _(PostgreSQL + file storage)_                         | €0 — free tier               | €0 — free tier holds at 50 users       | €25/mo — Pro plan             |
| **Authentication**                                             |                              |                                        |                               |
| Clerk _(login, OAuth, sessions)_                               | €0 — free up to 10k MAU      | €0 — still far below 10k MAU           | €0 — ~3k MAU at 500 users     |
| **Hosting**                                                    |                              |                                        |                               |
| Vercel _(frontend + API routes)_                               | €0 — Hobby plan              | €20/mo — Pro plan                      | €20/mo — Pro plan             |
| **Payments**                                                   |                              |                                        |                               |
| Stripe _(subscriptions + billing)_                             | €0 — test mode               | ~€72/mo from revenue (2.9% + €0.30/tx) | ~€435/mo from revenue         |
| **Email**                                                      |                              |                                        |                               |
| Resend _(transactional emails)_                                | €0 — free tier (3k/mo)       | €0 — 800 emails/mo within free tier    | €0–20/mo — optional upgrade   |
| **Analytics**                                                  |                              |                                        |                               |
| PostHog _(product analytics)_                                  | €0 — free (1M events/mo)     | €0 — ~50k events/mo                    | €0 — ~250k events/mo          |
| **Document Processing**                                        |                              |                                        |                               |
| pdf-parse npm _(extract text from CVs)_                        | €0 — free forever            | €0 — free forever                      | €0 — free forever             |
| AWS Textract _(OCR fallback for scanned CVs)_                  | Skip for now                 | €0 — free tier (1k pages/mo)           | ~€0–5/mo                      |
| PDFKit + Docx.js npm _(generate downloadable outputs)_         | €0 — free forever            | €0 — free forever                      | €0 — free forever             |
| **Queue**                                                      |                              |                                        |                               |
| Redis via Upstash _(BullMQ async queue)_                       | Skip for now                 | Skip for now                           | €0–10/mo — add in month 5     |
|                                                                |                              |                                        |                               |
| **Total (excl. Stripe fees)**                                  | **~€12 total**               | **~€370/mo**                           | **~€3,200/mo**                |
| **Revenue**                                                    | €0                           | ~€1,450/mo (50 users × €29)            | ~€14,500/mo (500 users × €29) |
| **Gross margin**                                               | —                            | ~74%                                   | ~78%                          |
