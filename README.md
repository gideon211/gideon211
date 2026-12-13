# Gideon Kwarteng

**Full-Stack Software Engineer | Backend Engineering, Cloud & DevOps**

Accra, Ghana · [LinkedIn](https://www.linkedin.com/in/gideonkwarteng/) · [Portfolio](https://gideonkwarteng.vercel.app) · [GitHub](https://github.com/gideon211) · [Travio](https://www.travioghana.com)

I build and operate production software for marketplace and travel technology platforms, with a focus on backend architecture, transactional workflows, database engineering and deployment automation.

My engineering work at Expedition Go Tours includes contributing to Travio's backend infrastructure, booking systems, payment integrations, supplier operations and CI/CD pipelines.

My work spans API architecture, PostgreSQL and PostGIS data modelling, asynchronous processing, automated testing, containerized deployments and production reliability.

*At a glance: 120 Prisma models · 41 API route modules · 337 test files · 7 CI workflows · two containerized services on Hetzner.*

---

## About

Marketplace software fails in specific ways: a double booking, availability that is stale by seconds, a payment webhook delivered twice, a migration that drifts from the schema. Most of my engineering effort goes into those failure modes rather than into new screens.

I work across the stack, but I am strongest on the server — schema design, API contracts, background jobs, and the pipeline that ships them.

## Technical expertise

| Discipline               | Technologies and practices                                                                                 |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Backend                  | Node.js, Express, TypeScript, REST API design, Zod validation, background jobs                              |
| Data engineering         | PostgreSQL, PostGIS, Prisma, schema design and migrations, Redis, BullMQ                                   |
| Payments                 | Stripe (PaymentIntents, webhooks, refunds), PayPal checkout, webhook idempotency                            |
| Security                 | JWT access/refresh rotation, bcrypt, role- and permission-based access control, Helmet, rate limiting       |
| Frontend                 | React, TypeScript, Vite, Tailwind CSS, accessible and responsive UI                                        |
| Testing                  | Jest, Supertest, Vitest, E2E flows, k6 load testing                                                        |
| CI/CD and infrastructure | Docker, Docker Compose, GitHub Actions, GHCR, Hetzner, Nginx reverse proxy                                  |
| Observability            | Sentry                                                                                                      |

**Working knowledge, not production depth:** Python/FastAPI (one self-hosted service) and MCP/LLM tooling.

## Featured engineering work

### Travio — marketplace platform API

*[Public repo](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2) · production*

- **What it is.** The API behind a Ghana/Africa travel marketplace covering tours, stays, places and restaurants, plus supplier, admin and internal operations tools.
- **Problem.** Supplier inventory, bookings, payments and payouts were run by hand across spreadsheets and messaging. The platform now owns the booking lifecycle from availability through settlement.
- **My contribution.** Primary contributor — 1,472 of 1,547 commits (95%) on the default branch between May and December 2026, including the data model, booking and payment flows, and the deployment pipeline. Other developers committed to the same repository; the history shows where to look, not a substitute for reviewing the code.
- **Architecture.** Express + Prisma on PostgreSQL/PostGIS; Redis and BullMQ for queued work; Socket.IO for real-time updates; Stripe and PayPal (live mode) for payments; Cloudinary for media; Sentry for error tracking. Two services — the platform API and a separate stays API — share one database and one Prisma schema, behind a host Nginx reverse proxy.
- **Decisions that mattered.**
  - **Migrations run as a separate, coordinated job — never `db push` when a container starts.** Two services share one schema: a restart or replacement must not half-migrate the database underneath the service that is still serving. CI also fails when the Prisma schema and the committed migrations disagree, so drift is caught before it ships.
  - **Every Stripe event is recorded before it is acted on.** Duplicate webhook delivery is normal, not an edge case — a retried `payment_intent.succeeded` must not double-apply a payment or send a second confirmation. The event ledger makes each delivery idempotent.
- **Problems solved.** Booking and payment state staying consistent across retries; supplier-created bookings; refunds, disputes and payout methods.
- **Where to inspect it.** [Architecture notes](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2/tree/main/docs/architecture) · [Database schema](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2/blob/main/prisma/schema.prisma) · [API routes](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2/tree/main/routes) · [Test suites](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2/tree/main/__tests__) · [CI workflows](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2/tree/main/.github/workflows) · [Deployment docs](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2/tree/main/docs/deployment)
- **Status.** In production at [travioghana.com](https://www.travioghana.com), [travioafrica.com](https://travioafrica.com) and [supplier.travioghana.com](https://supplier.travioghana.com).

### TravioGhana — customer storefront

*[Public repo](https://github.com/Expedition-Go-Tours/TravioGhana-Store) · production at [travioghana.com](https://www.travioghana.com)*

- **What it is.** The React 19 + TypeScript storefront for tours, places, restaurants and stays.
- **My contribution.** Primary contributor on the default branch — 268 of 506 commits (53%), with collaborators and release automation making up the rest; recent work lands on feature branches. Built the places discovery system: 21 category sections over a 231-place catalogue, ranking for each content rail, and location-aware recommendations.
- **Location handling.** Position comes from approximate signals — a device location only when the traveller has already granted permission, an IP-based city lookup otherwise — with a manual city picker as the fallback, so the page is never empty and never asks for precise location it does not need.
- **Engineering notes.** Route-level code splitting across 70+ lazy routes, one shared position resolver serving two verticals, and card and rail components tuned for phones as well as desktop.
- **Status.** Production, with a full test suite, type-check and lint running in CI and an isolated Vercel preview for every branch.

### Supplier and operations systems

*[Supplier portal](https://github.com/Expedition-Go-Tours/TravioGhana-Supplier) · [Admin console](https://github.com/Expedition-Go-Tours/TravioGhana-Admin) · production at [supplier.travioghana.com](https://supplier.travioghana.com)*

- **Supplier portal** — product listing, availability, approval and payout workflows, so suppliers manage their own inventory instead of emailing changes. Primary contributor — 283 of 291 commits (97%).
- **Admin console** — bookings, suppliers, payouts, reviews and revenue reporting in one place, for the team running the marketplace; role-based permissions, an audit trail and real-time notifications.
- **Operations tooling** — a fleet maintenance system with an immutable audit trail, and a reception sales ledger that verifies every booking reference against the booking API before accepting a sale.

### TimeTree worklog server (personal)

*[Public repo](https://github.com/gideon211/timetree-worklog-mcp) · TypeScript*

A local-first MCP server for structured daily work logs: Markdown as the canonical archive, SQLite for indexing, revision history and synchronization state, with schema validation, reporting and optional publication to TimeTree through its community web endpoints.

## Engineering impact

- **What the tests prove.** The backend's 337 test files are split by what they establish: business rules in isolation (unit); HTTP contracts, authentication, API versioning and error handling through Supertest with mocked data dependencies (API); a dedicated PostgreSQL-backed API target (`test:api:db`) that runs against a separate test database, with CI migrating and seeding it first; the checkout journey end to end (E2E); concurrent booking attempts against the same availability (concurrency); and k6 profiles for booking, payment and mixed listing traffic (load).
- **Delivery pipeline.** Seven GitHub Actions workflows: lint, unit and API suites, a Prisma schema/migration drift guard, nightly performance runs, container images published to GHCR, an OWASP ZAP baseline scan, and deployment validation. Image releases deploy only after CI passes on `main`, and each deploy is verified through a readiness check and a public-ingress check before it is announced.
- **Environments.** Production runs on a Hetzner host as two containerized services behind a host Nginx reverse proxy, replaced behind a readiness gate; local development uses Docker Compose; the storefront runs on Vercel with production plus per-branch previews.
- **Operations.** Rollback drills were executed and recorded on 16 November 2026 — image rollback, reverse-proxy routing, and the platform-to-PM2 fallback — alongside weekly automated database backups and a documented restore procedure.
- **Contribution, as supporting evidence.** 1,472 of 1,547 commits on the API repository (95%) between May and December 2026, under three commit identities. Useful for finding the work; the code and its review history are what should be assessed.

## Interests

Backend architecture and API design · distributed systems and background processing · cloud infrastructure and DevOps · payment systems · marketplace and travel technology · property technology.

## Open to

Full-stack, backend and platform engineering roles on international teams.
