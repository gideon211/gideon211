# Gideon Kwarteng

**Full-Stack Software Engineer | Backend Engineering, Cloud & DevOps**

Accra, Ghana · [LinkedIn](https://www.linkedin.com/in/gideonkwarteng/) · [Portfolio](https://gideonkwarteng.vercel.app) · [GitHub](https://github.com/gideon211) · [Travio](https://www.travioghana.com)

I build and operate production software for marketplace and travel technology platforms, with a focus on backend architecture, transactional workflows, database engineering and deployment automation.

My engineering work at Expedition Go Tours includes contributing to Travio's backend infrastructure, booking systems, payment integrations, supplier operations and CI/CD pipelines.

My work spans API architecture, PostgreSQL and PostGIS data modelling, asynchronous processing, automated testing, containerized deployments and production reliability.

*At a glance: 120 Prisma models · 41 API route modules · 337 test files · 7 CI workflows · container releases on Hetzner via GHCR.*

---

## About

Marketplace software fails in specific ways: a double booking, availability that is stale by seconds, a payment webhook delivered twice, a migration that drifts from the schema. Most of my engineering effort goes into those failure modes rather than into new screens.

I work across the stack, but I am strongest on the server — schema design, API contracts, background jobs, and the pipeline that ships them.

## Technical expertise

| Discipline    | What I use in production                                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------------- |
| Backend       | Node.js, Express, TypeScript, JavaScript, REST API design, Zod validation, rate limiting, background jobs |
| Data          | PostgreSQL, Prisma, PostGIS for geo queries, schema design and migrations, Redis, BullMQ                  |
| Payments      | Stripe (PaymentIntents, webhooks, refunds), PayPal checkout, webhook idempotency                          |
| Auth & access | JWT access/refresh rotation, bcrypt, role- and permission-based access control, Helmet                    |
| Frontend      | React, TypeScript, Vite, Tailwind CSS, accessible and responsive UI                                       |
| Delivery      | Docker, Docker Compose, GitHub Actions, GHCR, Nginx ingress, k6 load testing, Sentry                      |
| Testing       | Jest, Supertest, Vitest — unit, API/integration and E2E suites                                            |

**Working knowledge, not production depth:** Python/FastAPI (one self-hosted service) and MCP/LLM tooling.

## Featured engineering work

### Travio — marketplace platform API

*[Public repo](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2) · production*

- **What it is.** The API behind a Ghana/Africa travel marketplace covering tours, stays, places and restaurants, plus supplier, admin and internal operations tools.
- **Problem.** Supplier inventory, bookings, payments and payouts were run by hand across spreadsheets and messaging. The platform now owns the booking lifecycle from availability through settlement.
- **My contribution.** Primary contributor to the API — 1,472 of 1,547 commits (95%) between May and December 2026, including the data model, booking and payment flows, and the deployment pipeline. Other developers committed to the same repository; the commit history shows where to look, not a substitute for reviewing the code.
- **Architecture.** Express + Prisma on PostgreSQL/PostGIS; Redis and BullMQ for queued work; Socket.IO for real-time updates; Stripe and PayPal for payments; Cloudinary for media; Sentry for error tracking.
- **Decisions that mattered.**
  - **Migrations run as a separate, coordinated job — never `db push` when a container starts.** A rolling deploy brings up a second API container while the first is still serving; if both applied schema changes at boot they could race into a half-migrated database. CI also fails when the Prisma schema and the committed migrations disagree, so drift is caught before it ships.
  - **Every Stripe event is recorded before it is acted on.** Duplicate webhook delivery is normal, not an edge case — a retried `payment_intent.succeeded` must not double-apply a payment or send a second confirmation. The event ledger makes each delivery idempotent.
- **Problems solved.** Booking and payment state staying consistent across retries; supplier-created bookings; refunds, disputes and payout methods.
- **Status.** In production at [travioghana.com](https://www.travioghana.com), [travioafrica.com](https://travioafrica.com) and [supplier.travioghana.com](https://supplier.travioghana.com), deployed as container images to a Hetzner host behind Nginx.

### TravioGhana — customer storefront

*[Public repo](https://github.com/Expedition-Go-Tours/TravioGhana-Store) · production at [travioghana.com](https://www.travioghana.com)*

- **What it is.** The React 19 + TypeScript storefront for tours, places, restaurants and stays.
- **My contribution.** Primary contributor — 396 of 623 commits (64%), with the rest from collaborators and release automation. Built the places discovery system: a 21-section taxonomy over a 231-place catalogue, the ranking behind each rail, and location-aware "nearby" rows that resolve a traveller's position without asking them to share it.
- **Engineering notes.** Route-level code splitting across 70+ lazy routes, one shared position resolver serving two verticals, and card and rail components tuned for phones as well as desktop.
- **Status.** Production. Full test suite, type-check and lint green in CI; each branch also deploys to an isolated Vercel preview.

### Supplier and operations systems

*[Supplier portal](https://github.com/Expedition-Go-Tours/TravioGhana-Supplier) · [Admin console](https://github.com/Expedition-Go-Tours/TravioGhana-Admin) · production at [supplier.travioghana.com](https://supplier.travioghana.com)*

- **Supplier portal** — product listing, availability, approval and payout workflows, so suppliers manage their own inventory instead of emailing changes. Primary contributor — 283 of 291 commits (97%).
- **Admin console** — bookings, suppliers, payouts, reviews and revenue reporting in one place, with real-time updates, for the team running the marketplace.
- **Operations tooling** — a fleet maintenance system with an immutable audit trail, and a reception sales ledger that verifies every booking reference against the booking API before accepting a sale.

### TimeTree worklog server (personal)

*[Public repo](https://github.com/gideon211/timetree-worklog-mcp) · TypeScript*

An MCP server that turns a day's git history into calendar entries, with schema validation, SQLite state, rate limiting and its own test suite. Built to keep my own worklogs accurate rather than reconstructed from memory — and to work through MCP tooling properly.

## Engineering impact

- **What the tests actually cover.** The backend's 337 test files are split by what they prove: business rules in isolation (unit); route contracts, authentication, API versioning and error handling exercised through Supertest against a seeded PostgreSQL instance (API/integration); the checkout journey end to end (E2E); concurrent booking attempts against the same availability (concurrency); and k6 profiles for booking, payment and mixed listing traffic (load).
- **Delivery pipeline.** Seven GitHub Actions workflows: lint, unit and API suites against a real PostgreSQL, a Prisma schema/migration drift guard, nightly performance runs, container images published to GHCR, an OWASP ZAP baseline scan, and deployment validation. Image releases deploy only after CI passes on `main`.
- **Environments.** The API runs in production on a Hetzner host (Docker Compose, Nginx ingress, readiness-gated replacement) with local development on Docker Compose; there is no separate API staging environment, so the CI database-backed suite and the deploy readiness gate are the pre-production signals. The storefront runs on Vercel, with production plus per-branch previews.
- **Operations.** Documented rollback drills and backup/restore runbooks for the production database.
- **Contribution, as supporting evidence.** 1,472 of 1,547 commits on the API repository (95%) between May and December 2026, under three commit identities. Useful for finding the work; the code and its review history are what should be assessed.

## Interests

Backend architecture and API design · distributed systems and background processing · cloud infrastructure and DevOps · payment systems · marketplace and travel technology · property technology.

## Open to

Full-stack, backend and platform engineering roles on international teams.
