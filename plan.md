# PRISM — Project Plan

> **Plan, Rank, Itinerary, Share, Manage.**
> A group travel decision room: curated city data, explainable Trip Fit scores, one shared trip room, and an MCP server so agents can operate the trip.

**Version:** 1.0 · **Duration:** 20 weeks / 5 months · **Team:** 2 leads + 7 members · **Status:** Planning

---

## Contents

1. [How to use this plan](#1-how-to-use-this-plan)
2. [Product](#2-product)
3. [Team and equal split](#3-team-and-equal-split)
4. [Architecture](#4-architecture)
5. [Tech stack](#5-tech-stack)
6. [Phase plan](#6-phase-plan)
7. [Member playbooks](#7-member-playbooks)
8. [Branching and ownership](#8-branching-and-ownership)
9. [Backend and MCP](#9-backend-and-mcp)
10. [AI and ML](#10-ai-and-ml)
11. [Data](#11-data)
12. [Quality](#12-quality)
13. [Risks](#13-risks)
14. [Metrics](#14-metrics)
15. [Demo script](#15-demo-script)
16. [Repo structure](#16-repo-structure)
17. [Weekly cadence](#17-weekly-cadence)

---

## 1. How to use this plan

- New to the project? Read [plan-simple.md](plan-simple.md) first. It explains the same plan in plain language with tasks and learning links.
- Every member reads their playbook in [section 7](#7-member-playbooks) and the branch rules in [section 8](#8-branching-and-ownership).
- Phase 1 freezes the shared contracts. After that, features move in parallel behind contracts and feature flags.
- Open `architecture.html` in a browser to view and edit the system map. It saves changes in the browser and can export/import JSON.
- One step = one small PR = one test = one demo note. No step should take more than 3 days.
- `main` is always demoable. Incomplete work sits behind a feature flag.

**Definition of done for every step**

- Code merged through a PR with CI green.
- Unit or integration test added.
- OpenAPI/contract updated if the API changed.
- Short note in the PR: what changed, how to test, what is still fake.
- No secrets committed.

---

## 2. Product

### 2.1 Problem

Travel planning is spread across WhatsApp, email PDFs, booking sites, maps, notes and split-payment apps. General LLMs can list hotels and sights, but they do not:

- hold a persistent, shared trip state,
- weigh trade-offs consistently for a group,
- prove that a plan is feasible (travel time, opening hours, budget),
- keep bookings, documents and money in one place,
- give an agent a safe, auditable way to change the trip.

### 2.2 Solution

PRISM is a **group travel decision room**.

- A curated city graph stores POIs, stays, travel times, local apps and provenance.
- A deterministic **Trip Fit Score** ranks stays and areas against the group's weights and real travel times.
- An **itinerary optimizer** builds feasible day plans and repairs them when constraints change.
- A **trip room** holds chat, polls, booking documents, expenses and the live itinerary.
- A **RAG agent** answers with citations; the LLM proposes, the engine verifies.
- An **MCP server** exposes the same trip operations to external agents such as Claude Desktop.

### 2.3 Unique selling point

> Google Maps shows what is nearby. ChatGPT writes a plan. PRISM decides with your group, shows the trade-offs, and keeps the whole trip in one place.

### 2.4 MVP scope

- 3 Indian city packs: **Goa**, **Jaipur**, **Udaipur**.
- Trip rooms with invites, roles, chat, polls, documents and expenses.
- Map planner, stay ranking, explainable Trip Fit score.
- Feasible itinerary generation and one-click day replan.
- RAG city guide with citations and in-app agent.
- MCP server with read, draft and commit tools.
- Admin curation dashboard with provenance and freshness.

### 2.5 Stretch scope

- Weather-aware auto-replan across the whole trip.
- Itinerary version history and diff view.
- Image vibe search with CLIP embeddings.
- Fourth city pack (Manali) and one international pack (Tokyo).
- PWA offline mode.

### 2.6 Non-goals

- Live flight or hotel booking.
- Payments.
- Scraping MakeMyTrip, Booking.com or similar.
- Native mobile apps.
- Microservices.
- Full offline maps.

---

## 3. Team and equal split

### 3.1 Pods

Two equal vertical pods. Each pod has exactly the same composition: **1 backend member, 1 AI/ML member, 1 frontend member, and 50% of the data/platform member**.

| Pod | Lead | Backend | AI/ML | Frontend | Data/Platform | Total |
|---|---|---|---|---|---|---|
| **Plan Pod** | Ishan | M1 + Ishan | M2 + Ishan | M3 + Ishan | M7 (50%) | 3.5 FTE |
| **Together Pod** | Daksh | M4 + Daksh | M5 + Daksh | M6 + Daksh | M7 (50%) | 3.5 FTE |

- Each lead spends equal time across backend, AI/ML and frontend in their pod: roughly one third each, plus architecture and review.
- No lead owns a discipline alone. Backend, AI/ML and frontend are equal between the two pods.
- M7 is shared 50/50 and has one weekly priority meeting with both leads.
- Every member has one primary workstream and one secondary support area.

### 3.2 Roles

| ID | Role | Pod | Primary ownership | Secondary |
|---|---|---|---|---|
| **Ishan** | Plan Pod Lead | Plan | Architecture, contracts, backend/AI/frontend integration, security review | Cross-pod integration |
| **Daksh** | Together Pod Lead | Together | Architecture, product, backend/AI/frontend integration, demo | Cross-pod integration |
| **M1** | Backend — Plan Core | Plan | Trip/identity/catalog/planning APIs, event log, OpenAPI | Plan/catalog MCP tools |
| **M2** | AI/ML — Ranking & Optimization | Plan | Trip Fit ranker, group aggregation, OR-Tools optimizer, evals | Feature pipeline |
| **M3** | Frontend — Planner & Map | Plan | Map, itinerary timeline, weight sliders, score breakdown, diff | Design system |
| **M4** | Backend — Collaboration & MCP | Together | Chat, documents, expenses, MCP gateway, audit | Authz and idempotency |
| **M5** | AI/ML — Agent & RAG | Together | RAG, citations, agent tool loop, PDF extraction, evals | Prompt versioning |
| **M6** | Frontend — Trip Room & Admin | Together | Chat/docs/expenses UI, admin curation, PWA and extras | Notifications |
| **M7** | Data & Platform | Shared | City packs, ingestion, Docker/CI, observability, release support | E2E support |

### 3.3 Domain split to avoid overlap

| Area | Plan Pod owns | Together Pod owns |
|---|---|---|
| Backend | Trip core, identity, catalog, planning API, itinerary versions | Chat, polls, documents, expenses, MCP gateway, audit |
| AI/ML | Trip Fit ranker, group aggregation, optimizer | RAG, agent, PDF extraction, agent evals |
| Frontend | Planner, map, score breakdown, itinerary diff | Trip room, chat, documents, expenses, admin, PWA |
| Shared | Contracts, auth primitives, design system, data packs, infra, docs | Same, jointly reviewed |

**Shared files are changed only through a PR reviewed by both leads or the designated owner.** This is the main rule that keeps branches independent.

### 3.4 Load model

| Role | Build | Test/review | Coordination |
|---|---|---|---|
| Leads | 50% | 25% | 25% |
| Members | 75% | 20% | 5% |
| Shared M7 | 70% | 20% | 10% |

---

## 4. Architecture

### 4.1 System diagram

```mermaid
flowchart TB
  subgraph Client["Client"]
    WEB["Next.js Web App<br/>Map · Planner · Trip Room · Agent Panel"]
    PWA["PWA / Share Links"]
  end

  subgraph Edge["Edge"]
    API["FastAPI<br/>REST + WebSocket"]
    MCP["MCP Server<br/>Streamable HTTP + stdio"]
  end

  subgraph Domain["Domain Services"]
    ID["Identity & Trips"]
    CAT["Catalog & Curation"]
    PLN["Planning"]
    COL["Chat · Docs · Expenses"]
    AG["Agent Orchestrator"]
  end

  subgraph Storage["Storage"]
    PG[("Postgres")]
    RD[("Redis<br/>cache · queues · pub/sub")]
    OBJ[("Object Storage<br/>R2 / Supabase")]
  end

  subgraph Intelligence["AI / ML"]
    RNK["Ranker<br/>Trip Fit"]
    OPT["Optimizer<br/>OR-Tools"]
    RAG["RAG<br/>citations"]
  end

  subgraph External["External APIs"]
    OSM["OSM / Overpass"]
    OSRM["OSRM Routing"]
    WX["Open-Meteo"]
    LLM["LLM API"]
  end

  WEB --> API
  PWA --> API
  WEB <-->|WebSocket| API
  API --> ID
  API --> CAT
  API --> PLN
  API --> COL
  MCP --> ID
  MCP --> CAT
  MCP --> PLN
  MCP --> COL
  AG --> MCP
  AG --> LLM
  PLN --> RNK
  PLN --> OPT
  PLN --> RAG
  ID --> PG
  CAT --> PG
  PLN --> PG
  COL --> PG
  API --> RD
  COL --> OBJ
  CAT --> OSM
  CAT --> OSRM
  CAT --> WX
  RAG --> PG
  RNK --> PG
```

**Editable version:** open `architecture.html`. It supports draggable nodes, add/delete nodes and links, arrow styles, automatic save in the browser, and JSON export/import.

### 4.2 Core flow

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant W as Next.js
  participant A as FastAPI
  participant S as Services
  participant P as Planner
  participant D as Postgres
  participant M as MCP/Agent

  U->>W: Create trip + invite group
  W->>A: POST /trips
  A->>S: validate + create
  S->>D: trip + owner + event
  D-->>A: trip version
  A-->>W: trip created

  U->>W: Set group weights + upload booking PDF
  W->>A: PUT preferences + signed upload
  A->>S: store document + enqueue extraction
  S->>D: document + job
  A-->>W: upload accepted

  U->>W: View ranked stays
  W->>A: POST /plan/draft
  A->>P: rank + optimize
  P->>D: POIs + travel matrix
  P-->>A: plan + score breakdown
  A-->>W: ranked plan

  U->>M: "Move us to a cheaper area"
  M->>A: prepare/commit tools
  A->>S: authz + validate
  S->>D: new version + event
  A-->>W: WebSocket itinerary.updated
```

### 4.3 Component responsibilities

| Component | Responsibility | Owner |
|---|---|---|
| Next.js app | Map, planner, trip room, agent panel, admin | M3, M6, leads |
| FastAPI API | REST, WebSocket, auth, validation, orchestration | M1, M4 |
| MCP server | Tool/resource/prompt surface for external agents | M4 + M1 |
| Identity & Trips | Users, sessions, trips, members, invites, events | M1 |
| Catalog & Curation | Cities, POIs, stays, sources, provenance, review queue | M1 + M7 |
| Planning | Travel matrix, scoring, itinerary, validation, replan | M1 + M2 |
| Collaboration | Chat, polls, notifications, documents, expenses | M4 |
| Agent Orchestrator | Tool loop, RAG, citations, guardrails | M5 |
| Ranker | Trip Fit score, explanations | M2 |
| Optimizer | Feasible itinerary, constraint repair | M2 |
| Workers | Ingestion, PDF extraction, plan runs, reminders | M4 + M7 |

### 4.4 Data stores

- **Postgres 16**: all relational state, JSONB metadata, lat/lng columns, simple search. Distance is computed with Haversine in Python. No PostGIS.
- **Redis 7**: cache, rate limits, Arq job queue, WebSocket pub/sub, idempotency.
- **Object storage**: local disk in development, Cloudflare R2 or Supabase Storage in production. No MinIO service.
- **Event log**: `events` table is the source of truth for trip changes, audit, replay and version diff.

### 4.5 Security boundaries

- Public: auth, share links, read-only trip preview.
- Member: trip read/write, chat, expenses.
- Admin: curation, sources, review queue.
- MCP: scoped tokens, per-trip consent, two-phase writes.
- Untrusted: uploaded PDFs, retrieved guide text, external API responses.

---

## 5. Tech stack

| Layer | Technology | Introduced |
|---|---|---|
| Frontend | Next.js 15, TypeScript, Tailwind CSS, shadcn/ui, TanStack Query, Zustand | Phase 1 |
| Maps | MapLibre GL JS, OSM tiles | Phase 1 spike, Phase 2 full |
| Frontend extras | Framer Motion, Recharts/visx, dnd-kit, next-pwa, react-pdf | Phase 2–4 |
| Backend | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2, Alembic | Phase 1 |
| Database | **Postgres 16 only** | Phase 1 |
| Cache/queue | **Redis 7 + Arq** | Phase 1–2 |
| Storage | Local disk in dev, Cloudflare R2 or Supabase Storage in prod | Phase 2 |
| Realtime | FastAPI WebSocket, Redis pub/sub | Phase 2 |
| MCP | FastMCP, Streamable HTTP, stdio, scoped PATs, OAuth stretch, MCP Inspector | Phase 1 skeleton, Phase 4 full |
| AI/ML | pandas, NumPy, scikit-learn, LightGBM/XGBoost, OR-Tools, sentence-transformers | Phase 1–3 |
| Agent | LLM API, structured outputs, Pydantic validation, prompt versioning | Phase 2–4 |
| Documents | pypdf/pdfplumber, OCR fallback | Phase 2 |
| Data | Python, pandas/GeoPandas, OSM/Overpass, Wikivoyage, OSRM, Open-Meteo | Phase 1–3 |
| Testing | pytest, Testcontainers, Playwright, Vitest, MCP Inspector | Phase 1–5 |
| DevOps | Docker Compose, GitHub Actions, Ruff, mypy, structured logs | Phase 1–4 |
| Docs | Markdown, Mermaid, OpenAPI, ADRs | All |

---

## 6. Phase plan

### Phase 1 — Foundation (Weeks 1–4)

**Goal:** one-command dev environment, auth, trip CRUD, contracts, seeded Goa map, MCP skeleton, CI green.

| Workstream | Tech | Deliverable | Owner |
|---|---|---|---|
| Contracts & architecture | Pydantic, OpenAPI, TypeScript types | Shared contracts package, ADR-001, API conventions | Ishan + Daksh |
| Backend core | FastAPI, SQLAlchemy, Alembic, Postgres, Redis, JWT | Auth, users, trips, members, event log, OpenAPI docs | M1 |
| Frontend shell | Next.js, TS, Tailwind, shadcn, TanStack Query | Auth screens, app shell, trip creation, MapLibre spike | M3 |
| Collaboration schema | FastAPI, Redis, local file storage | Chat/doc/expense tables, WebSocket skeleton, split math tests | M4 |
| Ranking baseline | pandas, NumPy, scikit-learn, pytest | Eval harness, synthetic persona spec, hand-weighted baseline | M2 |
| Agent/RAG spec | Python, pypdf, NumPy | RAG schema, eval set v0, product PRD | M5 |
| City pack v0 | pandas/GeoPandas, OSM/Overpass | City pack schema, Goa seed, provenance fields | M7 |
| MCP skeleton | FastMCP, MCP Inspector | Read-only `list_trips`, `get_trip` | M4 + M1 |
| DevOps | Docker Compose, GitHub Actions, Ruff, mypy | One-command dev env, CI, env templates | M7 |
| QA | Playwright, pytest | Test plan, 3 E2E smoke tests | M6 |

**Exit criteria:** login works; create trip; invite stub; seeded Goa POIs on map; MCP Inspector lists read tools; CI green; contracts frozen.

---

### Phase 2 — Core Flow (Weeks 5–8)

**Goal:** a group can plan a seeded Goa trip end-to-end: rank stays, build an itinerary, chat, upload a booking PDF, split an expense.

| Workstream | Tech | Deliverable | Owner |
|---|---|---|---|
| Planner UI | MapLibre, TanStack Query, dnd-kit, Recharts | Map POIs/stays, itinerary timeline, weight sliders | M3 |
| Trip room UI | Next.js, WebSocket, shadcn | Chat, polls, document upload, expense UI | M6 |
| Catalog/search | FastAPI, Postgres, OSRM, Open-Meteo | City/POI/stay search, filters, travel matrix cache, city toolkit | M1 + M7 |
| Collaboration/money | FastAPI WS, Redis, Arq, pypdf, local/R2 storage | Chat/polls, signed uploads, PDF extraction, expenses/settle | M4 |
| Baseline planning | Python, heuristic optimizer, scikit-learn | Baseline Trip Fit, group weights, itinerary v1 | M2 |
| MCP draft | FastMCP | `search_places`, `score_stays`, `draft_itinerary` | M4 + M1 |
| Data | Overpass, pandas/GeoPandas, OSRM | Goa + Jaipur packs, travel matrix | M7 |
| QA | Playwright | 5 E2E trip flows | M6 |

**Exit criteria:** create trip, invite members, rank stays, generate itinerary, chat, upload PDF, add and split expense, all from the UI.

---

### Phase 3 — Intelligence (Weeks 9–12)

**Goal:** scores are explainable and learned; the optimizer produces feasible plans; the agent edits the trip with citations.

| Workstream | Tech | Deliverable | Owner |
|---|---|---|---|
| Explainability UI | React, Recharts/visx, Framer Motion | Score breakdown, compare areas, itinerary diff, agent panel | M3 |
| Trip room v2 | Next.js, WebSocket | Extraction review, settle-up flow, notifications | M6 |
| Planning service | FastAPI, Redis, events | Plan runs, validation, replan, versioning | M1 |
| Ranker | LightGBM/XGBoost, pandas, JSON metrics | Pairwise ranker, synthetic personas, NDCG eval | M2 |
| Optimizer | OR-Tools CP-SAT | Constraint model, feasible plans, violation report | M2 |
| RAG/agent | sentence-transformers, NumPy cosine, LLM API, Pydantic | City guide RAG with citations, agent tool loop | M5 |
| MCP writes | FastMCP, confirm tokens | `validate_itinerary`, prepare/commit tools | M4 |
| Data | Wikivoyage, embeddings | Guide corpus, embeddings, eval set | M7 |

**Exit criteria:** changing weights changes scores; every score has a factor breakdown; optimizer plans respect hours/travel/budget; agent edits a day with citations.

---

### Phase 4 — Agent, MCP and Scale (Weeks 13–16)

**Goal:** Claude Desktop can operate a trip safely; 3 city packs; security and performance targets met.

| Workstream | Tech | Deliverable | Owner |
|---|---|---|---|
| Extras | next-pwa, react-pdf, Web Notifications | PWA, share links, PDF export, notifications | M3 + M6 |
| Admin curation | Next.js, FastAPI | Review queue, source health, freshness UI | M6 + M7 |
| Remote MCP | FastMCP HTTP, scoped PATs, optional OAuth, JWT | Remote MCP, scopes, confirm tokens, audit | M4 + M1 |
| Security/performance | pytest, OWASP checks, simple load script | IDOR/injection/replay tests, timing checks, p95 targets | M1 + M4 + M7 |
| Agent hardening | LLM API, prompt versioning | Weather replan, guardrails, injection tests | M5 |
| Data | Overpass, OSRM | Third city pack, freshness loop | M7 |
| QA | Playwright | Full E2E suite, accessibility audit | M6 |

**Exit criteria:** Claude Desktop creates/changes a trip; security suite passes; 3 city packs published; p95 targets met.

---

### Phase 5 — Hardening and Demo (Weeks 17–20)

**Goal:** release candidate, demo dataset, docs, video, rehearsal.

| Workstream | Tech | Deliverable | Owner |
|---|---|---|---|
| Frontend polish | Next.js, Lighthouse | Accessibility, performance, error states | M3 + M6 |
| Backend hardening | pytest, structured logs | Bugfix, migrations, backup/restore | M1 + M4 |
| ML final | JSON eval reports | Final metrics, model cards | M2 + M5 |
| Data final | Curation tools | Demo dataset, provenance audit | M7 |
| Docs/demo | Markdown, Mermaid, OBS | README, plan, API docs, video, rehearsal | Ishan + Daksh |
| Release | Docker Compose | One-command deploy, release tag | M7 + leads |

**Exit criteria:** demo runs offline with seeded data; CI green; no P0 bugs; 5-minute demo rehearsed twice.

---

## 7. Member playbooks

Each step is one small PR. If a step grows, split it.

### M1 — Backend Plan Core

**Owns:** `backend/app/api/routers/{trips,catalog,planning}.py`, `backend/app/services/{trips,catalog,planning}.py`, `backend/app/repositories/`, `backend/tests/{trips,catalog,planning}/`.

- **Phase 1**
  1. Create FastAPI skeleton, settings, DB session, Alembic, health endpoint.
  2. Add users/trips/members tables; implement auth, trip CRUD, membership, event log.
  3. Publish OpenAPI + Pydantic contracts; add seed script and integration tests.
- **Phase 2**
  1. Add cities/POIs/stays endpoints with Postgres search (lat/lng + Haversine), filters, pagination.
  2. Add planning skeleton: travel matrix read, score endpoint with baseline ranker.
  3. Add contract tests and OpenAPI snapshots.
- **Phase 3**
  1. Add plan runs, itinerary CRUD, versioning, validation and replan endpoints.
  2. Cache trip summary and travel matrix; publish trip events.
  3. Add concurrency tests for optimistic locking.
- **Phase 4**
  1. Add plan/catalog MCP tools through the shared registry.
  2. Add idempotency and audit hooks for plan tools.
  3. Load test planning endpoints; fix p95 regressions.
- **Phase 5**
  1. Harden migrations, backup/restore, and error handling.
  2. Write API docs and demo seed notes.

### M2 — AI/ML Ranking and Optimization

**Owns:** `ai/ranking/`, `ai/optimizer/`, `ai/evals/ranking/`, `data/synthetic/`.

- **Phase 1**
  1. Build the eval harness and synthetic persona generator spec.
  2. Implement a hand-weighted Trip Fit baseline.
  3. Agree on the feature schema with M1 and M3.
- **Phase 2**
  1. Build the feature pipeline from Postgres and the travel matrix.
  2. Implement group aggregation: weighted average and least misery.
  3. Run offline eval on synthetic trips.
- **Phase 3**
  1. Train a pairwise ranker with LightGBM/XGBoost.
  2. Add factor explanations and NDCG@5/pairwise accuracy metrics.
  3. Build the OR-Tools optimizer with time windows, opening hours and budget.
- **Phase 4**
  1. Tune the ranker and add model versioning/serving.
  2. Run group strategy experiments and report fairness.
  3. Add weather-aware alternative scoring.
- **Phase 5**
  1. Write the final eval report and model card.
  2. Tune demo data and document how to reproduce results.

### M3 — Frontend Planner and Map

**Owns:** `frontend/src/app/(planner)/`, `frontend/src/components/{planner,map,score}/`, `frontend/src/lib/planner/`.

- **Phase 1**
  1. Scaffold Next.js, design tokens, auth screens and app shell.
  2. Build trip creation and invite stub UI.
  3. Spike MapLibre with seeded Goa POIs.
- **Phase 2**
  1. Build map planner: POI/stay layers, filters, selected area.
  2. Build itinerary timeline with drag/drop and weight sliders.
  3. Connect to catalog and planning APIs.
- **Phase 3**
  1. Build score breakdown cards and compare-areas view.
  2. Build itinerary diff view and agent panel.
  3. Add loading, empty and error states.
- **Phase 4**
  1. Add weather replan UI, share links and PWA install.
  2. Run accessibility and performance passes.
  3. Fix E2E issues with M6.
- **Phase 5**
  1. Polish responsive layouts and the demo path.
  2. Run Lighthouse and document remaining gaps.

### M4 — Backend Collaboration and MCP

**Owns:** `backend/app/api/routers/{chat,documents,expenses,mcp}.py`, `backend/app/services/{collaboration,documents,expenses}.py`, `backend/app/mcp/`, `backend/app/tools/{collab,expense}_tools.py`, `backend/tests/{collab,expenses,mcp}/`.

- **Phase 1**
  1. Add chat/doc/expense schema and WebSocket skeleton.
  2. Add local file storage and signed upload flow (R2/Supabase in prod).
  3. Implement expense split math with unit tests.
- **Phase 2**
  1. Add chat, polls, presence and notifications.
  2. Add document upload and extraction job dispatch.
  3. Add expense ledger and settle-up endpoint.
- **Phase 3**
  1. Build MCP gateway: shared registry, authz, audit.
  2. Add collaboration/expense MCP tools with confirm tokens.
  3. Add idempotency and concurrency tests.
- **Phase 4**
  1. Add scoped PATs, optional OAuth and rate limits.
  2. Run security tests: IDOR, replay, injection.
  3. Load test chat and expenses.
- **Phase 5**
  1. Harden, document and run the MCP Inspector suite.
  2. Support the final demo.

### M5 — AI/ML Agent and RAG

**Owns:** `ai/agent/`, `ai/rag/`, `ai/extraction/`, `ai/evals/agent/`.

- **Phase 1**
  1. Define RAG schema and city-guide ingestion spec.
  2. Build eval set v0 and prompt templates.
  3. Spike booking PDF extraction.
- **Phase 2**
  1. Build RAG v1 with citations using NumPy cosine over a small embedding table.
  2. Extract booking PDFs into structured JSON.
  3. Draft the agent tool schema with M4.
- **Phase 3**
  1. Build the agent tool loop: plan, score, validate, edit.
  2. Add structured outputs and guardrails.
  3. Build the agent eval harness.
- **Phase 4**
  1. Add prompt versioning and injection tests.
  2. Integrate the agent panel with M6.
  3. Optimize cost and latency.
- **Phase 5**
  1. Run final agent evals and write the model card.
  2. Write docs and the demo script.

### M6 — Frontend Trip Room and Admin

**Owns:** `frontend/src/app/(trip-room)/`, `frontend/src/app/(admin)/`, `frontend/src/components/{chat,documents,expenses,admin}/`, `frontend/src/lib/trip-room/`.

- **Phase 1**
  1. Build the trip room shell and chat UI components.
  2. Build shared design-system components with M3.
  3. Wireframe expense UI and set up Playwright.
- **Phase 2**
  1. Build chat, polls and documents UI.
  2. Build expense split and balances UI.
  3. Add E2E smoke tests.
- **Phase 3**
  1. Build extraction review and settle-up flow.
  2. Add notifications and activity feed.
  3. Build the admin curation UI skeleton.
- **Phase 4**
  1. Add PWA, share links and PDF export.
  2. Build admin review and source-health UI.
  3. Run accessibility and E2E suite.
- **Phase 5**
  1. Polish the demo path and docs.
  2. Fix final E2E issues and support release.

### M7 — Data and Platform

**Owns:** `data/city_packs/`, `data/ingestion/`, `infra/`, `.github/workflows/`, `backend/app/workers/ingestion/`.

- **Phase 1**
  1. Define city pack schema and seed Goa.
  2. Set up Docker Compose, CI and env templates.
  3. Spike OSM/Overpass ingestion.
- **Phase 2**
  1. Add Jaipur pack and travel-matrix cache.
  2. Add curation queue and provenance fields.
  3. Integrate OSRM and Open-Meteo.
- **Phase 3**
  1. Build the embeddings pipeline and third city pack.
  2. Add freshness checks and source health.
  3. Add logs, metrics and traces.
- **Phase 4**
  1. Add load tests, backups and deploy.
  2. Run security scan and dependency updates.
  3. Add admin refresh jobs.
- **Phase 5**
  1. Freeze the demo dataset and audit provenance.
  2. Support release and uptime.

### Ishan — Plan Pod Lead

- **Phase 1:** architecture, contracts, repo, auth/security review, CI, MCP design.
- **Phase 2:** planning core integration, contract freeze, code review.
- **Phase 3:** ranker/optimizer integration, event model, review.
- **Phase 4:** MCP security/PATs, performance, cross-pod integration.
- **Phase 5:** release, docs, demo, final review.

### Daksh — Together Pod Lead

- **Phase 1:** product PRD, UX flows, frontend architecture, design system, review.
- **Phase 2:** trip room/planner integration, component review, demo flow.
- **Phase 3:** agent panel and score UX, collaboration polish, review.
- **Phase 4:** extras (PWA/share/export), admin UX, demo prep.
- **Phase 5:** demo, video, presentation, release polish.

---

## 8. Branching and ownership

### 8.1 Branch rules

- `main` is protected. No direct pushes.
- Branch naming: `feat/<member>-<scope>` or `fix/<member>-<scope>`.
  - `feat/m1-trip-core`
  - `feat/m2-ranker`
  - `feat/m3-planner-map`
  - `feat/m4-chat-expenses`
  - `feat/m5-agent-rag`
  - `feat/m6-trip-room`
  - `feat/m7-city-pack-goa`
  - `feat/ishan-contracts`
  - `feat/daksh-design-system`
- Branches live at most 3 days. Rebase on `main` daily.
- One PR = one step from the playbook. Keep PRs under ~400 changed lines where possible.
- Every PR needs one reviewer from the same pod and one from the other pod if it touches shared files.
- CI must be green: lint, typecheck, tests, migration check, build.

### 8.2 Owned paths

| Member | Owns | Shared / review required |
|---|---|---|
| M1 | `backend/app/api/routers/{trips,catalog,planning}.py`, `backend/app/services/{trips,catalog,planning}.py`, `backend/app/repositories/`, `backend/tests/{trips,catalog,planning}/` | `contracts/`, `core/`, `tools/registry.py` |
| M2 | `ai/ranking/`, `ai/optimizer/`, `ai/evals/ranking/`, `data/synthetic/` | `contracts/`, `data/city_packs/` schema |
| M3 | `frontend/src/app/(planner)/`, `frontend/src/components/{planner,map,score}/`, `frontend/src/lib/planner/` | `frontend/src/components/ui/`, `frontend/src/lib/api/` |
| M4 | `backend/app/api/routers/{chat,documents,expenses,mcp}.py`, `backend/app/services/{collaboration,documents,expenses}.py`, `backend/app/mcp/`, `backend/app/tools/{collab,expense}_tools.py`, `backend/tests/{collab,expenses,mcp}/` | `contracts/`, `tools/registry.py`, `core/security.py` |
| M5 | `ai/agent/`, `ai/rag/`, `ai/extraction/`, `ai/evals/agent/` | `contracts/`, `backend/app/tools/` |
| M6 | `frontend/src/app/(trip-room)/`, `frontend/src/app/(admin)/`, `frontend/src/components/{chat,documents,expenses,admin}/`, `frontend/src/lib/trip-room/` | `frontend/src/components/ui/`, `frontend/src/lib/api/` |
| M7 | `data/city_packs/`, `data/ingestion/`, `infra/`, `.github/workflows/`, `backend/app/workers/ingestion/` | `docker-compose.yml`, `backend/app/workers/` |
| Ishan | `backend/app/core/`, `backend/app/contracts/`, `backend/app/tools/registry.py`, `ai/` architecture, `docs/adr/` | `plan.md`, `README.md`, `architecture.html` |
| Daksh | `frontend/src/components/ui/`, `frontend/src/app/layout.tsx`, `frontend/src/lib/api/`, `docs/product/`, `docs/demo/` | `plan.md`, `README.md`, `architecture.html` |

### 8.3 Contract-first workflow

1. Phase 1: define request/response models in `contracts/`.
2. Backend generates OpenAPI.
3. Frontend generates TypeScript types from OpenAPI.
4. AI/ML uses the same Pydantic models.
5. MCP tool schemas are generated from the same models.
6. Any contract change requires a PR reviewed by both leads.

This is what allows three disciplines to work in parallel without stepping on each other.

### 8.4 Feature flags

- `FEATURE_AGENT_PANEL`
- `FEATURE_MCP_COMMIT`
- `FEATURE_WEATHER_REPLAN`
- `FEATURE_PWA`
- `FEATURE_CITY_MANALI`

Unfinished work merges behind a flag. `main` stays demoable.

---

## 9. Backend and MCP

### 9.1 Modules

| Module | Responsibility |
|---|---|
| Identity | Users, sessions, tokens, invites, memberships, roles |
| Trips | Trips, preferences, weights, polls, events, versions |
| Catalog | Cities, POIs, stays, sources, facts, review queue, search |
| Planning | Travel matrix, scoring, itinerary, validation, replan, diff |
| Collaboration | Chat, presence, notifications |
| Documents | Upload, extraction, linking to itinerary |
| Expenses | Ledger, splits, balances, settle-up |
| Curation | Admin review, source health, freshness |
| MCP | Tool registry, authz, confirm tokens, audit |
| Jobs | Ingestion, extraction, plan runs, reminders |

### 9.2 Core tables

`users`, `trips`, `trip_members`, `invites`, `member_preferences`, `trip_weights`, `polls`, `poll_options`, `poll_votes`, `events`, `api_tokens`, `cities`, `pois`, `stays`, `sources`, `facts`, `review_queue`, `travel_matrix_cache`, `city_toolkit`, `itineraries`, `itinerary_items`, `plan_runs`, `chat_messages`, `documents`, `document_extractions`, `expenses`, `expense_shares`, `settlements`, `tool_invocations`, `confirm_tokens`.

Indexes: B-tree on foreign keys, trigram on names, GIN on JSONB where useful, `(trip_id, created_at)` on events/chat, `(trip_id)` on expenses. No PostGIS or HNSW in the core plan.

### 9.3 API groups

- `/auth`, `/me`
- `/trips`, `/trips/{id}/members`, `/invites`
- `/trips/{id}/preferences`, `/weights`, `/events`
- `/cities`, `/cities/{id}/pois`, `/cities/{id}/stays`, `/cities/{id}/toolkit`
- `/travel-matrix`, `/cities/{id}/guide/search`
- `/trips/{id}/plan/draft`, `/plan/validate`, `/itineraries`, `/itinerary-items/{id}`, `/plan/replan-day`
- `/trips/{id}/messages`, `/polls`, `/documents`, `/expenses`, `/balances`, `/settlements`
- `/admin/review`, `/admin/sources`, `/admin/cities/{id}/refresh`
- `/mcp` (Streamable HTTP), stdio entrypoint

### 9.4 MCP tools

| Tool | Type | Scope |
|---|---|---|
| `list_trips`, `get_trip`, `get_trip_summary` | read | `trip:read` |
| `search_places`, `get_travel_matrix`, `get_weather`, `get_city_guide`, `suggest_local_apps` | read | `catalog:read` |
| `compare_areas`, `score_stays` | compute, read-only | `trip:read` |
| `get_balances` | read | `expense:read` |
| `draft_itinerary`, `validate_itinerary` | compute, no persist | `trip:plan` |
| `prepare_expense`, `prepare_invite`, `prepare_itinerary_commit` | draft | write scope |
| `commit_itinerary`, `add_expense`, `invite_member`, `update_preferences`, `delete_itinerary_item` | write | write scope + confirm token |
| `attach_document` | write | `docs:write` + signed upload |

### 9.5 Two-phase writes

```text
prepare_expense(...) -> { draft_id, confirm_token, preview }
commit_expense(draft_id, confirm_token) -> { expense_id, event_id, diff }
```

- Token TTL 5 minutes, single-use, bound to `args_hash` and `user_id`.
- Destructive actions never auto-commit.
- Every write returns a diff and an event ID.

### 9.6 Permissions

| Action | Owner | Editor | Viewer |
|---|---|---|---|
| Edit trip/settings | yes | yes | no |
| Plan/edit itinerary | yes | yes | no |
| Vote/chat | yes | yes | yes |
| Add expense | yes | yes | no |
| Invite/remove member | yes | no | no |
| Delete trip | yes | no | no |
| Curate city packs | admin only | — | — |

### 9.7 Jobs and targets

Jobs: `ingest_city_pack`, `refresh_freshness`, `extract_document`, `run_plan`, `send_reminders`, `recompute_balances`.

Targets: chat p95 <100ms; trip read <200ms; `score_stays` <500ms cached; plan generation <5s; MCP read p95 <1s; MCP write p95 <3s.

---

## 10. AI and ML

### 10.1 Trip Fit score

```text
Trip Fit = Σ (weight_i × normalized_factor_i)
```

Factors: budget fit, daily travel time, POI proximity by category, quality/rating, food density, safety, quiet/nightlife match, weather suitability, group consensus.

Every score returns a factor breakdown, `as_of`, and source references.

### 10.2 Ranker

- Synthetic persona generator covering budget, pace, interests, group size.
- Pairwise training: A vs B choices from simulated users.
- Models: LightGBM/XGBoost. No PyTorch in the core plan.
- Metrics: NDCG@5, pairwise accuracy, calibration.
- Always compare against the hand-weighted baseline.

### 10.3 Group aggregation

Implement and compare:

- Weighted average.
- Least misery.
- Fairness-aware aggregation.

Report per-member satisfaction and consensus. Let the group choose the strategy.

### 10.4 Optimizer

OR-Tools CP-SAT with:

- time windows and opening hours,
- travel-time matrix,
- budget,
- must-see and locked items,
- daily pace limits.

Returns a feasible plan plus a violation report. Greedy fallback for quick drafts.

### 10.5 RAG and agent

- City guides from Wikivoyage + curated notes.
- Chunk, embed, store in Postgres JSONB; compute cosine similarity with NumPy. Upgrade to pgvector only if the corpus grows.
- Every answer cites a source.
- Agent uses tool calls only; no direct DB access.
- Structured outputs validated by Pydantic.
- Golden eval set: constraint satisfaction, citation accuracy, tool-call success, hallucinated-price rate.

---

## 11. Data

### 11.1 City pack

Each city is a data pack:

- POIs with category, coordinates, tags, opening hours, visit duration.
- Stays with price band, area, amenities, tags.
- Transport nodes and travel matrix.
- Local toolkit: which app to use for taxis, transit, food.
- Costs, tips, safety notes.
- Provenance: source, license, confidence, last verified.

### 11.2 Sources

- OpenStreetMap / Overpass.
- Wikivoyage.
- OSRM for routing.
- Open-Meteo for weather.
- Curated sheets for stays and prices.
- User corrections.

Do not scrape sites whose terms forbid it. Demo stay prices are clearly marked as curated/demo data.

### 11.3 Curation loop

```text
fetch -> normalize -> LLM-assisted tagging -> human review -> publish
      -> scheduled re-check -> stale flag -> review again
```

Every published fact has a source, confidence and `last_verified_at`. The admin dashboard shows the queue and source health.

---

## 12. Quality

### 12.1 Testing pyramid

| Layer | Tools | What |
|---|---|---|
| Unit | pytest, Vitest | Services, split math, score math, utilities |
| Integration | pytest, Testcontainers | Postgres, Redis, local storage, WebSocket |
| Contract | OpenAPI snapshots, MCP schema snapshots | REST, MCP, generated TS types |
| E2E | Playwright | Trip creation, planning, chat, expenses, MCP flow |
| Security | pytest, custom scripts | IDOR, role escalation, replay, injection, SSRF |
| Load | pytest timing + simple load script | Chat, planning, MCP read/write |
| ML | pytest, eval harness | Ranker metrics, optimizer feasibility, RAG citations |

### 12.2 CI/CD

- Ruff + mypy + pytest.
- ESLint + TypeScript + Vitest + Playwright smoke.
- Alembic migration check.
- Docker build.
- MCP schema snapshot.
- Deploy to demo environment on `main`.

### 12.3 Definition of done

- Feature works behind a flag.
- Tests added and CI green.
- Contract updated if needed.
- No secrets.
- Docs/demo note updated.
- Reviewed by one pod peer and one cross-pod reviewer for shared files.

---

## 13. Risks

| Risk | Mitigation |
|---|---|
| Scope creep | 3 cities, web only, no bookings/payments. Cut stretch features first. |
| Data source terms | Use OSM/Wikivoyage/public APIs; curated demo data; no forbidden scraping. |
| LLM cost/latency | Cache, small model for extraction, big model only for planning; structured outputs. |
| MCP security | Scoped tokens, per-trip consent, two-phase writes, audit, injection tests. |
| Integration drift | Contract-first, generated types, feature flags, weekly integration day. |
| Member unavailability | Pair ownership on shared modules; playbooks and docs in repo. |
| Optimizer complexity | Greedy fallback first; CP-SAT behind a flag. |
| Demo failure | Offline seeded dataset, recorded backup video, one-command deploy. |

---

## 14. Metrics

| Area | Metric | Target |
|---|---|---|
| Ranker | NDCG@5 vs baseline | +15% |
| Ranker | Pairwise accuracy | >70% |
| Optimizer | Feasible itineraries | >95% |
| Agent | Tool-call success | >90% |
| Agent | Citation accuracy | >95% |
| Agent | Hallucinated price rate | <2% |
| Backend | Chat p95 | <100ms |
| Backend | Plan generation p95 | <5s |
| MCP | Read p95 | <1s |
| MCP | Write p95 | <3s |
| Product | Time to first plan | <3 min |
| Product | Group completion | all members join + vote |
| Quality | E2E pass rate | 100% on demo path |

---

## 15. Demo script

1. Ishan creates "Goa, Dec 12–16" and invites 4 friends.
2. Each member sets weights: budget, beach vs nightlife, food, quiet, max daily travel.
3. App compares three base areas and shows trade-offs.
4. Pick an area; stays are ranked with a factor breakdown.
5. Agent builds a 4-day plan; user says "Day 2 is too packed, keep water sports".
6. Optimizer reruns and shows a diff.
7. Friends vote on two activities in chat.
8. One friend uploads a flight PDF; it is extracted into the timeline.
9. Expense added and split; settle-up summary appears.
10. Rain forecast on Day 3; one-click indoor replan.
11. Open Claude Desktop, connect MCP: "Move us to a cheaper area and show the new per-person cost."
12. Claude calls prepare/commit tools; the UI updates live.

---

## 16. Repo structure

```text
prism/
  frontend/                 Next.js app
    src/app/(planner)/      M3
    src/app/(trip-room)/    M6
    src/app/(admin)/        M6
    src/components/ui/      Daksh + M3
    src/components/planner/ M3
    src/components/chat/    M6
    src/lib/api/            Daksh
  backend/                  FastAPI app
    app/api/routers/        M1 + M4
    app/services/           M1 + M4
    app/repositories/       M1
    app/mcp/                M4
    app/tools/              M1 + M4
    app/core/               Ishan
    app/contracts/          Ishan
    app/workers/            M4 + M7
    tests/                  all backend
  ai/                       M2 + M5
    ranking/                M2
    optimizer/              M2
    agent/                  M5
    rag/                    M5
    evals/                  M2 + M5
  data/                     M7
    city_packs/             M7
    ingestion/              M7
    synthetic/              M2
  docs/                     both leads
    adr/                    Ishan
    product/                Daksh
    demo/                   Daksh
  infra/                    M7
  .github/workflows/        M7
  architecture.html         editable system map
  plan.md
  README.md
```

---

## 17. Weekly cadence

- **Monday:** 30-minute pod planning; pick playbook steps for the week.
- **Wednesday:** integration check; merge contracts; fix cross-pod blockers.
- **Friday:** demo of merged work; update metrics; update `plan.md` if scope changes.
- **Daily:** async standup in the trip room; blockers tagged with the owner.
- **Every PR:** one step from the playbook; one test; one reviewer.
- **Every phase:** exit criteria review; cut scope if needed rather than slipping the demo.

---

**One-line reminder:** the LLM proposes, the engine verifies, and the trip room is the system of record.
