# Gideon Kwarteng

**Full-Stack Software Engineer** — backend, cloud and DevOps for marketplace platforms.

Accra, Ghana · [LinkedIn](https://www.linkedin.com/in/gideonkwarteng/) · [Portfolio](https://gideonkwarteng.vercel.app) · [Live product](https://www.travioghana.com)

I build and operate the backend of a live travel marketplace: a 120-model PostgreSQL
schema, 41 API modules and 337 test files, deployed to production through CI-gated
container releases.

---

## About

I work on production software for a travel marketplace — the APIs, the database, the
payments and the pipelines that ship them. Most of my work is server-side: Node.js and
Express on PostgreSQL, with the React interfaces that consume it.

Day to day that means designing schemas and APIs for bookings, availability, suppliers,
payments and payouts; handling payment webhooks and refunds; and keeping CI, migrations
and container deployments predictable.

Marketplace software fails in specific ways — a double booking, availability that is stale
by seconds, a webhook that arrives twice, a migration that drifts from the schema. Most of
my engineering effort goes into those failure modes rather than new screens.

I work across the stack, but I am strongest on the server.

## Technical expertise

| Discipline    | What I use in production                                                                                  |
| ------------- | --------------------------------------------------------------------------------------------------------- |
| Backend       | Node.js, Express, TypeScript, JavaScript, REST API design, Zod validation, rate limiting, background jobs |
| Data          | PostgreSQL, Prisma, PostGIS for geo queries, schema design and migrations, Redis, BullMQ                  |
| Payments      | Stripe (PaymentIntents, webhooks, refunds), PayPal checkout, idempotent webhook handling                  |
| Auth & access | JWT access/refresh rotation, bcrypt, role- and permission-based access control, Helmet                    |
| Frontend      | React, TypeScript, Vite, Tailwind CSS, accessible and responsive UI                                       |
| Delivery      | Docker, Docker Compose, GitHub Actions, GHCR, Nginx ingress, k6 load testing, Sentry                      |
| Testing       | Jest, Supertest, Vitest — unit, API/integration and E2E suites                                            |

**Working knowledge, not production depth:** Python/FastAPI (one self-hosted service) and
MCP/LLM tooling.

## Featured engineering work

### Travio — marketplace platform API

*[Public repo](https://github.com/Expedition-Go-Tours/Expedition-Go-Backend-v2) · live in
production*

- **What it is.** The API behind a Ghana/Africa travel marketplace covering tours, stays,
  places and restaurants, plus supplier, admin and internal operations tools.
- **Problem.** Supplier inventory, bookings, payments and payouts were run by hand across
  spreadsheets and messaging. The platform now owns the booking lifecycle from
  availability through settlement.
- **My contribution.** Primary author — 1,475 of 1,547 commits between May and December
  2026, including the data model, the booking and payment flows, and the deployment
  pipeline.
- **Architecture.** Express + Prisma on PostgreSQL/PostGIS; Redis and BullMQ for queued
  work; Socket.IO for real-time updates; Stripe and PayPal for payments; Cloudinary for
  media; Sentry for error tracking.
- **Engineering decisions.** Schema changes ship as reviewed migrations applied by a
  separate coordinated job — never `db push` on container start, so two API containers
  cannot race each other into a mutated schema. Deploys are gated on CI success, and
  brand-aware routing keeps the Ghana and Africa storefronts on one codebase.
- **Problems solved.** Keeping booking and payment state consistent across webhooks and
  retries; supplier-created bookings; refunds, disputes and payout methods.
- **Status.** Live at [travioghana.com](https://www.travioghana.com),
  [travioafrica.com](https://travioafrica.com) and
  [supplier.travioghana.com](https://supplier.travioghana.com).

### TravioGhana — customer storefront

*[Public repo](https://github.com/Expedition-Go-Tours/TravioGhana-Store) · live at
[travioghana.com](https://www.travioghana.com)*

- **What it is.** The React 19 + TypeScript storefront for tours, places, restaurants
  and stays.
- **My contribution.** 455 of 623 commits. Built the places discovery system: a
  21-section taxonomy over a 231-place catalogue, the ranking behind each rail, and
  location-aware "nearby" rows that resolve a traveller's position without asking them
  to share it.
- **Engineering notes.** Route-level code splitting across 70+ lazy routes, one shared
  position resolver serving two verticals, and card/rail components tuned for phones as
  well as desktop.
- **Status.** Production. 1,955 tests, type-check and lint green in CI.

### Supplier and operations systems

*[Supplier portal](https://github.com/Expedition-Go-Tours/TravioGhana-Supplier) ·
[Admin console](https://github.com/Expedition-Go-Tours/TravioGhana-Admin) · live at
[supplier.travioghana.com](https://supplier.travioghana.com)*

- **Supplier portal** — product listing, availability, approval and payout workflows, so
  suppliers manage their own inventory instead of emailing changes. I authored it
  end to end.
- **Admin console** — bookings, suppliers, payouts, reviews and revenue reporting in one
  place, with real-time updates, for the team running the marketplace.
- **Operations tooling** — a fleet maintenance system with an immutable audit trail, and
  a reception sales ledger that verifies every booking reference against the booking
  API before accepting a sale.

### TimeTree worklog server (personal)

*[Public repo](https://github.com/gideon211/timetree-worklog-mcp) · TypeScript*

An MCP server that turns a day's git history into calendar entries, with schema
validation, SQLite state, rate limiting and its own test suite. Built to keep my own
worklogs accurate rather than reconstructed from memory — and to work through MCP
tooling properly.

## Engineering impact

- **Primary author on the platform backend:** 1,475 of 1,547 commits over seven months,
  from schema design through production deploys.
- **Test surface:** 337 backend test files — 297 unit, 30 API/integration and 2 E2E, plus
  middleware, concurrency and k6 load profiles for checkout, listing and mixed traffic.
- **CI/CD:** seven GitHub Actions workflows — lint, unit and API suites against a real
  PostgreSQL instance, a migration-drift guard, nightly performance runs, container
  release to GHCR, an OWASP ZAP baseline scan, and deployment validation.
- **Operational discipline:** CI-gated deploys, documented rollback drills, and
  backup/restore runbooks for the production database.

## Interests

Backend architecture and API design · distributed systems and background processing ·
cloud infrastructure and DevOps · payment systems · marketplace and travel technology ·
property technology.

## Open to

Full-stack, backend and platform engineering roles on international teams.
