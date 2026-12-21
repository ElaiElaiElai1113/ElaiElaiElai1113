# Elijah De Los Santos

I’m a full-stack developer in Davao City, Philippines, open to full-time remote work. I build learning platforms, dealership software and commerce tools with React, Next.js, TypeScript and PostgreSQL. I focus on keeping records consistent when connections drop or requests overlap.

[Portfolio](https://portfolio-inky-eight-48.vercel.app/) · [Résumé (PDF)](https://portfolio-inky-eight-48.vercel.app/elijah-de-los-santos-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/elijah-delos-santos-19bb9130a/)

## [Canopy](https://github.com/ElaiElaiElai1113/canopy-learning-lab) · AI search and access control

What happens when two learners ask the same question but only one can read the source? I built Canopy with fictional lessons and learners to test that question. It also checks model answers against the underlying records. In one test, a model reported 60% attendance for four out of ten people. The check caught it.

[Try the interactive demo](https://portfolio-inky-eight-48.vercel.app/projects/canopy) · [See how I tested it](https://github.com/ElaiElaiElai1113/canopy-learning-lab/blob/main/CASE-STUDY.md)

## Setterlun University · Learning platform team

I built course publishing and progress tracking with React, TypeScript and Supabase. Long lessons were expensive to search, so I moved repeated text processing into stored PostgreSQL search vectors. I compared the result order and checked that each learner could still see only the right lessons.

- **AI retrieval.** In an earlier version, I parsed documents and transcripts, split them into passages, generated embeddings and checked citations against the passages supplied to the model. The team later changed that implementation.
- **Agent workflows.** I built reusable briefs, saved sources and run histories. When a result was uncertain, users could check what had finished before trying again.
- **Voice and reliability.** I built server-side logic to reserve voice usage and reconcile it with provider reports. I tested overlapping requests and duplicate reports locally in PostgreSQL. I also worked on audio recovery, duplicate webhook handling and interrupted saves.

[My team contributions and the independent Canopy demo](https://github.com/ElaiElaiElai1113/canopy-learning-lab/blob/main/CASE-STUDY.md)

## [EasyDrive Canada](https://portfolio-inky-eight-48.vercel.app/projects/easydrive-ecosystem) · Client projects

I built batch inventory imports in Next.js and Supabase and fixed a matching rule that could merge different vehicles with the same stock number. I connected insurance inquiries to the dealer CRM, built appointment APIs and added a PostgreSQL rule against double bookings.

- **WarrantyHub.** I matched warranty add-ons to coverage terms, built printable contracts and worked on provider onboarding and team access.
- **Dealer operations.** I calculated monthly and biweekly payments, assembled purchase documents and restricted signature fields to the assigned buyer.
- **BridgeWork.** I migrated booking, quote and payment routes to Supabase Edge Functions while keeping older routes available during migration.

## Open-source tools for job seekers

I built two tools to help developers decide when to reach out to a company and which work sample to share.

### [Company Watch](https://github.com/ElaiElaiElai1113/company-watch)

A React and TypeScript inbox for tracking changes in company RSS and Atom feeds. The local app uses embedded PostgreSQL to keep revision history and review decisions.

[Try the demo](https://company-watch-blush.vercel.app/) with fictional data. Run a check, save the Northline update, then simulate a timeout and retry. The update stays saved exactly once. [Read the case study](https://portfolio-inky-eight-48.vercel.app/projects/company-watch) · [See the storage tests](https://github.com/ElaiElaiElai1113/company-watch/blob/main/tests/worker.test.ts)

### [Developer Outreach Skills](https://github.com/ElaiElaiElai1113/developer-outreach-skills)

A collection of Codex skills and a Python helper for researching employers, checking remote eligibility and drafting introductions for review. The [hiring signals skill](https://github.com/ElaiElaiElai1113/developer-outreach-skills/blob/main/skills/hiring-signals/SKILL.md) shows how a product announcement can guide research while hiring status stays unconfirmed. [Read the case study](https://portfolio-inky-eight-48.vercel.app/projects/developer-outreach-skills)

## More code you can explore

- **[Vyntra](https://github.com/ElaiElaiElai1113/Vyntra)** — A visual workflow builder with AI generation, usage controls and Supabase Edge Functions.
- **[IssuePilot](https://github.com/ElaiElaiElai1113/IssuePilot)** — A workspace for tracking issues, QA evidence and changes in status.

- **[DailyMacros](https://github.com/ElaiElaiElai1113/dailymacros)** — Customers build a shake and see the nutrition totals change. The [nutrition tests](https://github.com/ElaiElaiElai1113/dailymacros/blob/main/src/utils/__tests__/nutrition.test.ts) show how the app converts scoops and milliliters to grams. [Live demo](https://dailymacros-rho.vercel.app/)
- **[Pokebuddy](https://github.com/ElaiElaiElai1113/pokebuddy)** — A React and Django study assistant that retrieves Pokémon data with ChromaDB and cites the records behind its answers.
- **[GoDavao](https://github.com/ElaiElaiElai1113/GoDavao)** — Our team built a Flutter ridesharing prototype for Davao City. The [fare tests](https://github.com/ElaiElaiElai1113/GoDavao/blob/main/test/unit/services/fare_service_test.dart) cover minimum fares and night surcharges.

## Other client work

- **[Commerce](https://portfolio-inky-eight-48.vercel.app/projects/innerfire-co)** — I connected a Flutter rewards app to Shopify checkout, checked for changes to the cart and tested refunds and cancellations.
- **[Internal tools](https://portfolio-inky-eight-48.vercel.app/projects/internal-operations)** — I built timesheet approvals that flag conflicting edits and keep pending requests visible across pay periods.

- **[B2B credit marketplace](https://portfolio-inky-eight-48.vercel.app/projects/synergize-business-group)** — I built the credit workflow that verifies the available balance when a purchase posts. I also made membership approvals safe to retry.
- **[Stadiops](https://portfolio-inky-eight-48.vercel.app/projects/stadiops)** — I worked on participant selection and checkout for a Next.js booking platform. I fixed a bug triggered when an account owner and a dependent shared an ID, then added a regression test.
- **pvDOCS** — I automated FormBay submissions with TypeScript and Playwright, including validation, duplicate prevention and status checks.

