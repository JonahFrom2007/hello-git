# PRISM — Simple Plan (start here)

This is the beginner-friendly version. Read this first, then use [plan.md](plan.md) when you need exact details.

---

## 1. What we are building

PRISM is one place for a group to plan a trip together.

- Everyone joins a trip room.
- Everyone says what matters: budget, travel time, food, nightlife, quiet, safety.
- PRISM ranks areas and stays with a **Trip Fit Score** and shows why.
- It builds a day-by-day plan that actually fits travel time, opening hours and budget.
- Chat, booking PDFs, expenses and the plan all live in the same room.
- An agent can change the trip for you, and an MCP server lets Claude operate the app.

**The one rule:** the LLM suggests, the engine checks. We do not let the model invent prices or impossible plans.

---

## 2. The stack in plain English

We picked the balanced option: two databases, not ten services.

| Piece | What it is | Why |
|---|---|---|
| Next.js + TypeScript | The website | One language for all UI |
| FastAPI (Python) | The backend API | Easy to learn, great for AI |
| Postgres | Main database | One place for trips, users, plans |
| Redis | Cache + background jobs | Chat and slow jobs need it |
| Cloudflare R2 / Supabase Storage | File storage | Booking PDFs and images |
| FastMCP | MCP server | Lets agents use our app |
| Python ML | Ranking + optimizer + RAG | The actual intelligence |

**Not using:** MinIO, PostGIS, pgvector, MLflow, k6, Prometheus, Grafana, Caddy, PyTorch, Kubernetes. We can add them later if we truly need them.

---

## 3. Team map

Two equal pods. Each pod has one backend person, one AI/ML person, one frontend person, and half of M7.

| Pod | Lead | Backend | AI/ML | Frontend | Shared |
|---|---|---|---|---|---|
| **Plan Pod** | Ishan | M1 | M2 | M3 | M7 (50%) |
| **Together Pod** | Daksh | M4 | M5 | M6 | M7 (50%) |

**What each pod owns:**

- **Plan Pod:** trips, catalog, Trip Fit ranking, optimizer, planner/map UI.
- **Together Pod:** chat, documents, expenses, MCP, agent/RAG, trip room/admin UI.

**Shared by both:** contracts, auth basics, design system, city data, Docker, docs.

---

## 4. What each person does

### Ishan — Plan Pod Lead

- **In one line:** keeps the Plan Pod moving and owns the hard backend/system decisions.
- **You build:** contracts, trip/planning architecture, security review, integration. Equal time in backend, AI/ML and frontend.
- **You learn:** system design, FastAPI, Postgres, MCP, code review.
- **First task:** freeze the shared contracts and repo structure in week 1.
- **Ask:** Daksh for cross-pod decisions.
- **Branch:** `feat/ishan-contracts`.

### Daksh — Together Pod Lead

- **In one line:** keeps the Together Pod moving and owns product, UX and the demo.
- **You build:** product flows, frontend architecture, trip room integration, agent UX, demo. Equal time in backend, AI/ML and frontend.
- **You learn:** Next.js, product thinking, WebSocket, MCP, demo storytelling.
- **First task:** write the PRD, design system plan and demo script v0.
- **Ask:** Ishan for cross-pod decisions.
- **Branch:** `feat/daksh-design-system`.

### M1 — Backend Plan Core

- **In one line:** builds the API for trips, places and plans.
- **You build:** users, trips, members, catalog, planning API, event log.
- **You learn:** FastAPI, Pydantic, SQLAlchemy, Alembic, Postgres, JWT, pytest.
- **First task:** FastAPI skeleton + health endpoint + users/trips tables.
- **Branch:** `feat/m1-trip-core`.
- **Ask:** Ishan.
- **Do not touch:** chat/expenses/MCP code (M4 owns that).

### M2 — AI/ML Ranking and Optimization

- **In one line:** makes the Trip Fit score and the day planner.
- **You build:** synthetic personas, ranking model, group aggregation, OR-Tools optimizer, eval reports.
- **You learn:** pandas, scikit-learn, LightGBM, NDCG, OR-Tools, pytest.
- **First task:** hand-weighted baseline + 50 synthetic trips + eval harness.
- **Branch:** `feat/m2-ranker`.
- **Ask:** Ishan.
- **Do not touch:** frontend or backend API files.

### M3 — Frontend Planner and Map

- **In one line:** builds the map, itinerary and score screens.
- **You build:** trip setup, MapLibre map, itinerary timeline, weight sliders, score breakdown, diff view.
- **You learn:** Next.js, TypeScript, Tailwind, MapLibre, TanStack Query, dnd-kit.
- **First task:** Next.js scaffold + design tokens + map spike with Goa POIs.
- **Branch:** `feat/m3-planner-map`.
- **Ask:** Daksh.
- **Do not touch:** trip room/chat UI (M6 owns that).

### M4 — Backend Collaboration and MCP

- **In one line:** builds chat, documents, expenses and the MCP gateway.
- **You build:** WebSocket chat, polls, file uploads, expense split/settle, MCP tools, audit.
- **You learn:** FastAPI WebSocket, Redis pub/sub, Arq, file uploads, split math, FastMCP.
- **First task:** chat/doc/expense tables + WebSocket skeleton + split math tests.
- **Branch:** `feat/m4-chat-expenses`.
- **Ask:** Daksh.
- **Do not touch:** trip/planning API (M1 owns that).

### M5 — AI/ML Agent and RAG

- **In one line:** makes the agent useful and honest.
- **You build:** RAG with citations, agent tool loop, PDF extraction, agent evals.
- **You learn:** embeddings, cosine similarity, LLM tool calling, Pydantic outputs, pypdf, prompt evals.
- **First task:** RAG schema + 20-question eval set + PDF extraction spike.
- **Branch:** `feat/m5-agent-rag`.
- **Ask:** Daksh or Ishan.
- **Do not touch:** ranking/optimizer code (M2 owns that).

### M6 — Frontend Trip Room and Admin

- **In one line:** builds the shared trip room and admin screens.
- **You build:** chat, polls, documents, expenses UI, admin curation, PWA and extras.
- **You learn:** Next.js, WebSocket client, forms, file upload UI, Playwright, accessibility.
- **First task:** trip room shell + chat UI + Playwright setup.
- **Branch:** `feat/m6-trip-room`.
- **Ask:** Daksh.
- **Do not touch:** planner/map UI (M3 owns that).

### M7 — Data and Platform

- **In one line:** builds the city data and keeps the project running.
- **You build:** Goa/Jaipur/Udaipur city packs, ingestion scripts, Docker Compose, CI, logs, deploy.
- **You learn:** Python data cleaning, OSM/Overpass, pandas/GeoPandas basics, Docker, GitHub Actions, Postgres import.
- **First task:** city pack schema + Goa seed + one-command Docker Compose.
- **Branch:** `feat/m7-city-pack-goa`.
- **Ask:** Ishan or Daksh.
- **Do not touch:** app features; you own data, infra and scripts.

---

## 5. How to pick your work

Use this order:

1. **Read your section above.** Pick one task from your phase playbook in [plan.md](plan.md#7-member-playbooks).
2. **Check the ownership table** in [plan.md](plan.md#82-owned-paths). If the file is not yours, ask before editing.
3. **Prefer work that unblocks others.** Contracts, schemas, mocks and seed data first.
4. **Keep it small.** If a task takes more than 3 days, split it into two PRs.
5. **One task = one branch = one PR.** Do not mix unrelated changes.
6. **Pick a test with every task.** No test means it is not done.
7. **Pair on hard things.** MCP, agent integration, optimizer and auth are better with two people.

**Good first tasks for anyone:**

- Add a test for an existing function.
- Add a seed record or fixture.
- Write a small doc for your module.
- Fix a type error or lint warning.
- Add a loading or empty state.

**Bad first tasks:**

- Rewriting auth.
- Changing shared contracts alone.
- Adding a new database or service.
- Building a whole feature in one PR.

---

## 6. How to work without stepping on others

- Stay inside your owned paths.
- Shared files: `contracts/`, `core/`, `tools/registry.py`, `docker-compose.yml`, `README.md`, `plan.md`, `architecture.html`.
- Need a shared change? Open a PR and tag both leads.
- Rebase on `main` every morning.
- Keep branches alive for 3 days max.
- If two people need the same API, agree on the contract first, then work in parallel.
- Use feature flags for unfinished UI.
- Do not commit secrets. Use `.env.example`.

**Branch names:**

```text
feat/m1-trip-core
feat/m2-ranker
feat/m3-planner-map
feat/m4-chat-expenses
feat/m5-agent-rag
feat/m6-trip-room
feat/m7-city-pack-goa
feat/ishan-contracts
feat/daksh-design-system
```

---

## 7. First two weeks for everyone

- [ ] Clone the repo and run `docker compose up`.
- [ ] Read this file and skim [plan.md](plan.md).
- [ ] Open [architecture.html](architecture.html) and click around.
- [ ] Create your branch.
- [ ] Pick your first task from your section.
- [ ] Make one tiny PR in the first 3 days, even a test or typo fix.
- [ ] Post your stack comfort level in the group.
- [ ] Leads: create GitHub issues for Phase 1 tasks.

**Leads only:**

- [ ] Freeze contracts and folder structure.
- [ ] Create the issue board and labels.
- [ ] Set up CI and the demo environment.
- [ ] Schedule the weekly rhythm.

---

## 8. What to learn

Learn only what your current task needs. Do not do a full course first.

| Topic | Start here |
|---|---|
| Next.js | https://nextjs.org/learn |
| TypeScript | https://www.typescriptlang.org/docs/handbook/intro.html |
| FastAPI | https://fastapi.tiangolo.com/tutorial/ |
| Pydantic | https://docs.pydantic.dev/latest/ |
| SQLAlchemy | https://docs.sqlalchemy.org/en/20/tutorial/ |
| Postgres | https://www.postgresql.org/docs/current/tutorial.html |
| Redis | https://redis.io/docs/latest/develop/ |
| Docker | https://docs.docker.com/get-started/ |
| MCP | https://modelcontextprotocol.io/ |
| FastMCP | https://github.com/jlowin/fastmcp |
| pandas | https://pandas.pydata.org/docs/user_guide/ |
| scikit-learn | https://scikit-learn.org/stable/tutorial/ |
| LightGBM | https://lightgbm.readthedocs.io/ |
| OR-Tools | https://developers.google.com/optimization |
| sentence-transformers | https://sbert.net/ |
| pypdf | https://pypdf.readthedocs.io/ |
| MapLibre | https://maplibre.org/maplibre-gl-js/docs/ |
| TanStack Query | https://tanstack.com/query/latest/docs |
| Playwright | https://playwright.dev/docs/intro |
| OSM Overpass | https://wiki.openstreetmap.org/wiki/Overpass_API |
| OSRM | https://project-osrm.org/docs/ |
| Open-Meteo | https://open-meteo.com/en/docs |

**How to learn a topic fast:**

1. Read the "getting started" page only.
2. Build the smallest example.
3. Put it in a test or a scratch file.
4. Delete the scratch file and use it in your task.
5. Ask for a 15-minute walkthrough if still stuck.

---

## 9. What NOT to learn yet

Ignore these until the core works:

- Kubernetes
- Microservices
- Kafka
- PostGIS
- pgvector
- MLflow
- Prometheus / Grafana
- PyTorch
- Deep OAuth
- Custom auth from scratch
- Native mobile
- Complex CI/CD

We can add them later. They are not the project.

---

## 10. Weekly rhythm

- **Monday:** 30-minute pod planning. Pick 1–2 tasks.
- **Wednesday:** integration check. Merge contracts, fix blockers.
- **Friday:** demo what merged. Update the board.
- **Daily:** one short async update: what you did, what is next, what is blocking.
- **Every PR:** one reviewer, green CI, one test, one demo note.

---

## 11. Done means

- It works locally.
- A test passes.
- One person reviewed the PR.
- The API contract is updated if the API changed.
- There is a one-line demo note.
- No secrets are committed.

---

## 12. If you get stuck

1. **15 minutes:** read the official docs for the exact error.
2. **30 minutes:** search the error text and try one fix.
3. **45 minutes:** ask in the group. Include the error, what you tried, and the file.
4. **60 minutes:** pair with someone for 30 minutes.
5. Still stuck? Reduce the task to a smaller piece or switch to a test/docs task in your area.

Do not sit stuck for a whole day. That is not a skill.

---

## 13. How the pieces fit

```text
Next.js website
   -> FastAPI API (rules, auth, REST, WebSocket)
      -> Postgres (trips, users, plans, chat)
      -> Redis (cache, jobs, chat pub/sub)
      -> R2 / Supabase Storage (PDFs, images)
      -> Python AI (Trip Fit, optimizer, RAG)
   -> MCP server (lets Claude use the same FastAPI services)
```

The MCP server is not a second app. It calls the same backend. That is why we do not duplicate logic.

---

## 14. Where to look

- **Full plan:** [plan.md](plan.md)
- **Editable architecture map:** [architecture.html](architecture.html)
- **Build cycle template:** [docs/MIC_AIML_Build_Cycle_Project_Template.pdf](docs/MIC_AIML_Build_Cycle_Project_Template.pdf)
- **Your phase tasks:** [plan.md section 7](plan.md#7-member-playbooks)
- **Your files:** [plan.md section 8.2](plan.md#82-owned-paths)
- **Weekly plan:** [plan.md section 17](plan.md#17-weekly-cadence)

**Advice from the leads:** pick boring, small, testable tasks. The demo is built from many small working pieces, not one big clever one.
