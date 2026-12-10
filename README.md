<h1 align="center">Abdulakeem Seun Agbaje</h1>
<h3 align="center">Software Engineer · Founding Engineer at <a href="https://joinmdx.com">MDX</a><br>Python · TypeScript · Java · Payments · Learning platforms · Multi-tenant SaaS · Production AI</h3>

<p align="center">
  <a href="https://awosome-dev.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-awosome--dev.vercel.app-8C2F39?style=flat-square"></a>
  <a href="mailto:agbajeabdulakeemseun@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-agbajeabdulakeemseun%40gmail.com-0b6e4f?style=flat-square"></a>
  <a href="https://linkedin.com/in/agbaje-abdulakeem-seun"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-agbaje--abdulakeem--seun-0A66C2?style=flat-square"></a>
  <a href="https://x.com/awosome_dev"><img alt="X" src="https://img.shields.io/badge/X-@awosome__dev-111111?style=flat-square"></a>
</p>

<p align="center">
  I build and run production systems end to end, from the data model and the payments to the servers they run on.<br>
  I'm the founding engineer at <a href="https://joinmdx.com">MDX</a>, which I built alone: a live awards, learning and community platform with 233 members across Africa and 9,600+ automated tests.
</p>

---

## For recruiters and hiring managers

| | |
|---|---|
| **Roles** | Software Engineer, Backend Engineer (Python or Java), Full-Stack Engineer, founding or first engineer at a startup |
| **Experience** | 5+ years building and running production systems end to end |
| **Location** | Nigeria, UTC+1 (WAT): full overlap with UK and Europe, mornings with US Eastern |
| **Work setup** | Remote, or relocation |
| **Languages** | Python, TypeScript/JavaScript, Java, SQL |
| **CV and case studies** | [awosome-dev.vercel.app](https://awosome-dev.vercel.app) (CV as PDF on the home page) |
| **Contact** | agbajeabdulakeemseun@gmail.com |

### Why teams hire me
- **I ship whole products, alone if I have to.** As MDX's founding engineer I took it from an empty repository to production in about four weeks and keep extending it: awards, a learning platform, events, a store and four payment providers, with 9,600+ automated tests and 129 written architecture decisions. I also designed and built Acallence, a live multi-tenant school platform with 45 domain modules.
- **I make money and concurrency boring.** Nothing is credited until the provider confirms it on the server, every race is closed by a lock and a database constraint, and failures are loud, not silent.
- **I test the paths that fail.** Concurrency tests against real PostgreSQL, the suite run with Redis switched off, golden files for scoring, and end-to-end journeys in Playwright.
- **I already run AI in production,** carefully: RAG assistants, text-to-SQL limited to safe queries, model fallbacks, and personal data removed before any model call.

---

## Featured work

### MDX: awards, learning and community for Africa's technical creatives · [joinmdx.com](https://joinmdx.com)
**Founding Engineer · Oct 2026 – present · live since November 2026**<br>
[Case study](https://awosome-dev.vercel.app/works/mdx)

`Python 3.13` `Django 5.2` `DRF` `PostgreSQL 17` `Redis/Valkey` `Celery` `Next.js 16` `React 19` `TypeScript (strict)` `SSE` `Docker Compose` `Caddy` `Cloudflare` `GitHub Actions` `Playwright`

**What it is.** Motion designers, animators, 3D and VFX artists and creative technologists across Africa enter weekly, monthly and yearly awards judged by a jury and the community, learn in the MDX Lab, book events and build a profile of their work. By 10 December 2026 it had **233 members and 173 projects from 24 cities across Africa**.

**Scale of the build**, all mine:
- 20 Django apps in a modular monolith, 157 migrations, 830 commits on `main`;
- **9,600+ automated tests**: 7,642 backend, about 1,990 frontend and 29 end-to-end journeys;
- 129 architecture decision records, each with its alternatives and trade-offs.

**What I built and the problems it solved:**
- **Awards people trust.** A pure-Python scoring engine with Bayesian shrinkage in exact arithmetic (`Fraction`/`Decimal`), deterministic tie-breaks, and the configuration frozen and hashed when voting opens, then re-checked at finalize. Votes are final once cast; a category runs only with its jury seated, and an entry the jury couldn't judge is refunded in the same transaction that publishes the results.
- **The last-slot race.** Two people taking the final entry slot can never both get it: a row lock, a CHECK-bounded counter and the database clock inside the transaction, proven by barrier tests against PostgreSQL. Locks are taken in one documented order, so token transfers between two members can't deadlock.
- **Money moved exactly once.** Paystack, Flutterwave, MTN MoMo and Bachs sit behind one provider interface for token packs, paid event seats, courses and store orders. A payment moves only after a server-side verify whose reference, amount and currency match; webhooks land in one inbox that ignores replays (the codebase's only CSRF-exempt view, enforced by a custom Semgrep rule); the token ledger is append-only and reconciled daily.
- **The MDX Lab, a learning platform.** Courses grouped into Specializations and Professional Certificates; published versions frozen as copy-on-write lesson revisions guarded by PostgreSQL triggers; DRM video on Bunny Stream with playback signed per request and uploads straight from the browser; quizzes graded by a pure module; a mentor queue claimed with `SKIP LOCKED` and a lease; verifiable certificates rendered as PDFs on the server.
- **A store and paid events.** Variants, limited stock under row locks, delivery zones with a fee per currency, digital downloads on expiring links; event seats capped by a CHECK constraint.
- **A live leaderboard that respects privacy.** Server-Sent Events from a separate ASGI service, Redis pub/sub with a PostgreSQL snapshot fallback; tests guarantee only rank and score are public while voting is open.
- **Correct even when Redis is down.** Sessions, lockouts and side effects live in PostgreSQL through a transactional outbox; cache errors count as misses, and a CI job runs the suite with Redis off.
- **Calm releases.** Each image is built once and the same digest promoted to production; deploys pause around vote closes; encrypted daily backups to Cloudflare R2 with a written restore drill; Sentry with cron check-ins.

**Principles enforced in code:** 39 import-linter contracts (apps talk only through services and selectors; pure domain modules hold no Django), an OpenAPI schema and generated TypeScript client that CI keeps in step, a JavaScript budget per route, mypy and TypeScript `strict`, a nonce-based CSP, staff MFA on a separate admin host, uploads re-encoded with location data stripped, and a tested inventory of personal data with export and deactivation.

### Acallence: multi-tenant school management and learning platform · [acallence.com](https://acallence.com)
**Software Engineer, Keematics Technologies Ltd · Sep 2025 – present**<br>
`Java 21` `Spring Boot 3.4` `PostgreSQL` `Redis` `React 19` `TypeScript` `FastAPI` `Docker` `GitHub Actions`

- **Scope:** 45 domain modules covering admissions, fees, results, attendance, computer-based exams and parent communication; the frontend is an installable PWA.
- **Payments:** Paystack and Flutterwave settlement that credits each payment exactly once across a webhook, a checkout return and a reconciliation sweep, under a row lock on the gateway reference.
- **Tenant isolation:** each school's data is isolated from the request to the cache key, and a build-time architecture test fails any new unscoped query.
- **AI service (FastAPI):** report-card comments, exam questions and finance insights, with signed calls, per-school rate limits, Gemini with an OpenAI fallback, and student names replaced by codes before any model call.
- **Reliability:** about 2,000 backend tests; silent failures found and fixed, such as Redis stream consumers that stopped after one error while reporting healthy.

### Nexam: offline exam app for school computer labs
`Tauri` `React` `Fastify` `SQLite`
- Measured: 150 students sat one paper in one room with zero failures, and all 150 papers were marked.
- Encrypted question bank (AES-256-GCM), signed licences (Ed25519) and encrypted off-site backups; 306 server and 27 frontend tests.

### RAYIYS Services & Lifestyle · [rayiys.ng](https://rayiys.ng)
`Django 5.2` `Celery` `PostgreSQL` `Redis` `Paystack` `Gemini` `ChromaDB` `scikit-learn`
- A subscription laundry platform where credits can't be granted twice, even when a webhook and a customer's return arrive together.
- AI in production: a RAG customer assistant, a text-to-SQL admin assistant restricted to SELECT queries on approved tables, and demand and churn models retrained weekly.

### More
- **White-label school website platform** (`Next.js 16` `Payload CMS 3`): fixed deploys broken by parallel build workers racing to migrate, with one migration step and a Postgres advisory lock.
- **Al-Hijrah College portal** (`Django 5.1` `PostgreSQL`): the college's production portal, with report cards, transcripts and fee management; 626 of its commits are mine, and I still maintain it.
- **AWO Muslim Community platform** · [audawo.org](https://audawo.org) (`Django 5.2` `Celery` `Paystack`): membership, contributions, fundraising and reminders.

All ten projects, with what each had to get right: [awosome-dev.vercel.app/works](https://awosome-dev.vercel.app/works).

---

## What I bring to your team

| What you get | How I do it |
|---|---|
| **Correctness under concurrency** | Row locks plus database constraints, idempotency keys, exactly-once payment settlement, and barrier tests that prove it against a real database. |
| **Architecture that stays clean as it grows** | Modular monoliths with boundaries enforced by tooling, pure domain logic free of frameworks, and decisions recorded as ADRs so new teammates know *why*. |
| **Tests that catch real failures** | Unit, integration, property-based, concurrency, fault-injection, contract and end-to-end tests, judged by the failures they catch. |
| **Security and privacy from day one** | Threat models per flow, secret and dependency scanning in CI, strict CSP, MFA, and personal data minimised, exportable and kept away from AI models. |
| **Calm, repeatable releases** | Build once and promote the same artifact, forward-only migrations, encrypted backups with restore runbooks, structured logs and alerting. |
| **Pragmatic choices** | PostgreSQL as the source of truth and Redis only where correctness doesn't need it; no Kubernetes or Kafka until there's a written reason. |
| **Clear communication** | Written decisions, runbooks and pull-request descriptions; async-friendly from UTC+1. |

---

## Tech stack

| Area | Tools |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, Java, SQL |
| **Python** | Django, Django REST Framework, FastAPI, Pydantic, Celery, django-allauth, pytest, Hypothesis |
| **Java** | Spring Boot, Spring Security, Spring Data JPA, Hibernate, Flyway, JUnit 5, Mockito |
| **Frontend** | React, Next.js, TanStack Query, Zustand, Tailwind CSS, Vite, PWA, HTMX, Vitest, Playwright |
| **Data and real-time** | PostgreSQL, Redis (cache, pub/sub, streams), SQLite, MySQL, ChromaDB, Server-Sent Events, transactional outbox |
| **AI/ML** | Gemini, OpenAI, RAG, vector search, text-to-SQL, scikit-learn, Gemini Vision |
| **Infrastructure and media** | Docker and Docker Compose, Linux servers (DigitalOcean, Hostinger) in production, systemd, GitHub Actions, Caddy, Nginx, Cloudflare (R2, Turnstile), Vercel, Sentry, Bunny Stream, ffmpeg. AWS and IBM Cloud through coursework. |
| **Quality and security tooling** | mypy (strict), ruff, import-linter, Semgrep, gitleaks, Bandit, pip-audit, axe-core, structlog |
| **Payments** | Paystack, Flutterwave, MTN MoMo, Bachs, Stripe, webhooks, Termii |

---

## Experience

| Role | Organisation | Dates |
|---|---|---|
| Founding Engineer | MDX (Motion Design Xperience) · remote · [joinmdx.com](https://joinmdx.com) | Oct 2026 – present |
| Software Engineer | Keematics Technologies Ltd · remote | Sep 2025 – present |
| System Developer | Al-Hijrah College · Ogun State, hybrid (NYSC year Nov 2023 – Oct 2024); I still maintain its portal | Nov 2023 – Sep 2025 |
| Software Developer | Awo Tech Hub · Ekiti State | Jan 2023 – Nov 2023 |
| Frontend Developer (Internship) | Taoglobal Technologies Ltd · remote | Apr 2021 – Dec 2022 |

**Education:** B.Sc. Water Resources Management and Agrometeorology, Federal University Oye-Ekiti (2016 – 2023).

**Certifications** (Coursera professional certificates): IBM AI Developer, AWS Cloud Solutions Architect, IBM Full Stack Software Developer, IBM DevOps, Cloud and Agile Foundations, Meta Front-End Developer, Meta Database Engineer. Also the Google Africa Developer Scholarship (GADS) and the Andela React Learning Program.

---

<p align="center">
  <b>Hiring, building something, or want to collaborate?</b><br>
  Email <a href="mailto:agbajeabdulakeemseun@gmail.com">agbajeabdulakeemseun@gmail.com</a>, message me on <a href="https://linkedin.com/in/agbaje-abdulakeem-seun">LinkedIn</a>, or read the case studies at <a href="https://awosome-dev.vercel.app">awosome-dev.vercel.app</a>.
</p>
