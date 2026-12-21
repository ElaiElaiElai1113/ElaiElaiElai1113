# Elijah De Los Santos

I’m a full-stack developer in Davao City, Philippines, open to full-time remote work. I build business applications with React, Next.js, TypeScript and PostgreSQL. My tests cover cases like two people booking the same slot or a retry saving the same record twice.

[Portfolio](https://portfolio-inky-eight-48.vercel.app/) · [Résumé (PDF)](https://portfolio-inky-eight-48.vercel.app/elijah-de-los-santos-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/elijah-delos-santos-19bb9130a/)

## [Canopy](https://github.com/ElaiElaiElai1113/canopy-learning-lab) · AI search and access control

What happens when two learners ask the same question but only one can read the source? I built Canopy with fictional lessons and learners to test that question. It also checks model answers against the underlying records. In one test, a model reported 60% attendance for four out of ten people. The check caught it.

[Try the interactive demo](https://portfolio-inky-eight-48.vercel.app/projects/canopy) · [See how I tested it](https://github.com/ElaiElaiElai1113/canopy-learning-lab/blob/main/CASE-STUDY.md)

## Selected client work

**Setterlun University · Contract**  
I built course publishing and progress tracking and moved repeated search work into stored PostgreSQL vectors. I checked that results kept their order and respected each learner’s permissions. In an earlier version I built retrieval over documents and transcripts. I also tested overlapping voice usage reports and helped release 18 database migrations.

**[EasyDrive Canada](https://portfolio-inky-eight-48.vercel.app/projects/easydrive-ecosystem) · Client projects**  
I fixed an import that could merge vehicles sharing a stock number, added a PostgreSQL constraint to prevent double bookings and tested scheduling with Playwright. I also built fleet quotes and buyer-specific signature fields.

- **WarrantyHub** — Warranty pricing, printable contracts, provider onboarding and team access.
- **BridgeWork** — Migrated booking, quote and payment routes to Supabase Edge Functions while keeping older routes available.

## [Company Watch](https://github.com/ElaiElaiElai1113/company-watch)

A React and TypeScript inbox for tracking changes in company RSS and Atom feeds. The local app uses embedded PostgreSQL to keep revision history and review decisions.

[Try the demo](https://company-watch-blush.vercel.app/) with fictional data. Run a check, save the Northline update, then simulate a timeout and retry. The update stays saved exactly once. [Read the case study](https://portfolio-inky-eight-48.vercel.app/projects/company-watch) · [See the storage tests](https://github.com/ElaiElaiElai1113/company-watch/blob/main/tests/worker.test.ts)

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

## [Developer Outreach Skills](https://github.com/ElaiElaiElai1113/developer-outreach-skills)

A collection of Codex skills and a Python helper for researching employers, checking remote eligibility and drafting introductions for review. The [hiring signals skill](https://github.com/ElaiElaiElai1113/developer-outreach-skills/blob/main/skills/hiring-signals/SKILL.md) shows how a product announcement can guide research while hiring status stays unconfirmed. [Read the case study](https://portfolio-inky-eight-48.vercel.app/projects/developer-outreach-skills)
