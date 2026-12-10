# ReliefSwarm

**An autonomous emergency-response and supply-chain logistics swarm.** Seven cooperating agents watch the weather and the road network, rank relief requests, find stock, plan safe routes, optimise the fleet, place (dry-run) orders and coordinate delivery. When a decision is too consequential to automate, they stop and ask a person.

Built for Google Developers PromptWars · Problem Statement 02: *Autonomous Emergency Response & Supply Chain Logistics Swarm*.

**Live demo:** https://reliefswarm.vercel.app · **Hosted OR-Tools solver:** https://reliefswarm-solver.vercel.app (health check; solving needs the shared token)

![Node](https://img.shields.io/badge/node-%E2%89%A522.18-339933) ![React](https://img.shields.io/badge/react-19-61dafb) ![OR-Tools](https://img.shields.io/badge/Google-OR--Tools-4285F4) ![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2) ![License](https://img.shields.io/badge/license-MIT-blue)

---

## What it does

| Step | Agent | Responsibility | Core technique |
| --- | --- | --- | --- |
| 1 | **Weather & Hazard** | Live forecasts and river discharge per site, disaster feeds, road risk, and infrastructure incidents (closures, bridge collapse, power cuts, facility damage) | Open-Meteo / GloFAS / GDACS / USGS, explainable risk score with fallback providers |
| 2 | **Demand & Priority** | Validates requests (form or free-text field report), ranks them P1–P4 with a visible score breakdown | Weighted, explainable priority score; Gemini/Hugging Face report parsing with a rule-based fallback |
| 3 | **Supplier Discovery** | Finds *usable* stock (offline sites, power cuts and cold chain excluded) and decides who supplies what | P1 served first, the rest rationed by weighted fair share (water-filling); single-source preference |
| 4 | **Routing** | Live road graph with per-edge risk, closures and flooding | A* (admissible heuristic) on cost = time + distance + risk²; profiles fastest / balanced / safest |
| 5 | **Fleet Optimisation** | Groups shipments by supplier and vehicle class (refrigerated, high-clearance, standard), solves CVRP, assigns vehicles | **Google OR-Tools** (guided local search) vs Clarke–Wright savings + 2-opt; best of both is kept |
| 6 | **Procurement & Delivery** | Idempotent reservations, driver instructions, proof-of-delivery tokens, short-delivery handling | Exactly-once order keys, SHA-256 proof tokens, deficit re-queue |
| 7 | **Coordinator** | Runs the pipeline as one plan, applies human-approval rules, dispatches, re-routes, recovers from failures | Debounced re-planning, optimistic concurrency (state version + retry), simulated GPS clock |

### The four gaps called out in the brief, implemented

1. **Hazard and infrastructure incidents.** Weather raises road risk automatically. Operators can report road closures, bridge collapses, debris, power outages and facility damage. Routes, sourcing and moving vehicles react immediately (live re-routing, or abort and re-queue if no road is left).
2. **Partial delivery and deficit re-queue.** Units lost to a breakdown or counted short by the receiver become a follow-up request with a **+15 priority boost** that keeps the original deadline. No unit is counted twice: `outstanding = requested − delivered − allocated − requeued`.
3. **Cold chain.** Insulin, vaccines and blood travel only in refrigerated vans and are sourced only from cold stores that have power. A power outage at a cold store reroutes sourcing to another store.
4. **Concrete human-in-the-loop rules.** A trip waits for an operator when:
   - its route crosses a road rated **above 7/10** (configurable), or uses roads with no current hazard data;
   - it serves a **hospital whose life-saving request can only be partly met**. The rule is raised once, on the trip carrying the short item;
   - **two P1/P2 facilities competed for the last suitable vehicle**.

   Every other trip dispatches on its own. A rejection releases the stock and vehicle and keeps that facility out of planning for 10 minutes.

## Benchmark

ReliefAid *Kartal A1* (12 shelters, real shortest-path road distances, vehicle capacity 13,057; shelters larger than one truck are split into truckloads):

| Method | Distance | Routes | Solve time |
| --- | ---: | ---: | ---: |
| Greedy nearest-neighbour dispatch (baseline) | 54.39 km | 4 | < 1 ms |
| Clarke–Wright savings + 2-opt | **40.35 km (−25.8 %)** | 4 | < 1 ms |
| Google OR-Tools (guided local search, 3 s limit) | **40.35 km** (confirms the heuristic) | 4 | 2.2 s |

On 20 random 18-stop instances, savings + 2-opt beats the greedy baseline on at least 17 (asserted in `backend/tests/fleet.test.ts`). In the live app, every plan records its solver, objective and baseline, shown under *Fleet → Route optimisation*.

## Architecture

```
 Browser (React 19, Vite)  ──SSE snapshot stream──┐
   Hazards · Requests · Suppliers · Routes ·      │   REST (zod-validated, bearer operator token,
   Fleet · Deliveries · Coordinator · Activity    │   rate-limited, Helmet CSP)
                                                  ▼
 Express 5 API ──► OperationsService (Agent 1) ──► EventBus ──► SnapshotStream (debounced 150 ms)
                └─► LogisticsService
                      ├─ DemandAgent (2) ─ SupplierAgent (3) ─ RoutingAgent (4)
                      ├─ FleetAgent (5) ── BestOfSolver ─┬─ savings + 2-opt (TypeScript)
                      │                                  └─ OR-Tools (Python child process or HTTP)
                      ├─ ProcurementAgent (6)
                      └─ Coordinator (7): plan → HITL → reserve → dispatch → clock → re-route
```

- **Agents never call each other.** The coordinator sequences them, and every step is published on the event bus and recorded as an agent run with a trigger, a duration, an outcome and facts.
- **State** is a per-region in-memory store with a version counter. Planning retries when the world changes mid-solve, and reservations are all-or-nothing and idempotent.
- **Simulation clock**: vehicles move along their road polylines at `SIM_SPEEDUP`× real time. Stops execute on arrival.

## The interface

- **3D command view** (Hazards, Routes, Fleet): a tilted, dark vector city (MapLibre GL + OpenFreeMap, no key) with extruded buildings. Each site is a glowing hexagonal column whose **colour is its risk level and height its risk score**. Roads are coloured by state, planned routes glow with flowing dashes, and vehicles move live. A slow orbit runs until you touch the map. *Flat* switches to the 2D map, which is also the automatic fallback without WebGL.
  - Translucent **hazard domes** over severe and warning sites, glowing **supply arcs** from supplier to camp (cyan = cold chain), and fading **trails** behind moving vehicles.
  - **Chase cam** (Fleet): select a call sign or click a vehicle, and the camera swoops down and follows it, with a card showing cargo, cold chain, next stop and ETA.
- **Chaos injector** (sticky red strip, operators only): *Trigger flash flood*, *Collapse main bridge*, *Kill cold-store power*, *Break down active truck*. Each one hits something that matters to the live plan (the most urgent camp, the bridge an active trip crosses, a powered cold store, the moving truck) through the normal audited API. Then:
  1. a shockwave and dome appear on the 3D map, which flies to the impact;
  2. an alert banner flashes and the coordinator re-plans;
  3. any trip that now needs a human pops up for approval.
- **Field radio**: an opt-in spoken dispatcher (browser Web Speech API, no key) announces new P1 emergencies and approval requests. **Push-to-talk** turns speech into commands, for example "approve trip 1", "report bridge collapse at Relief Camp 03" or "re-plan". A typed command box does the same in any browser.
- **Swarm brain**: the rail graphic fires a packet through agents 1 → 7 on every new plan. *Expand swarm brain* shows each agent's latest decision. A collapsible **reasoning ticker** at the bottom streams one-line agent decisions as they happen.
- **War Room mode**: a full tactical dark theme for projectors, with the same WCAG AA contrast. **Live impact ticker** in the header, all from real records:
  - people supplied;
  - driving minutes saved against a greedy dispatcher;
  - cold-chain integrity;
  - average dispatch time.
- All motion stops under *prefers-reduced-motion*, and every map has a table with the same facts.

## Google services

| Service | Use | Needs a key? |
| --- | --- | --- |
| **Google OR-Tools** | CVRP fleet optimisation (local venv or hosted Python function) | No (open source) |
| **Gemini API** | Parsing free-text field reports into structured requests; plain-language plan explanations and briefings (default `gemini-3.5-flash-lite`, minimal thinking) | `GEMINI_API_KEY` (optional) |
| **Google Maps Platform** | Maps JavaScript API basemap, Weather API as a forecast provider | Optional keys |
| **Firebase** | Project scaffolding (Hosting/Functions/Data Connect config) | Optional |

Without any keys the app runs fully on keyless public data, the built-in heuristics and the rule-based parsers.

## Quality bars

- **Security.**
  - Every mutation needs an operator code (constant-time compare; 503 if none configured). With `OPERATOR_TOKENS` each person has their own code.
  - An **audit trail** records every authenticated action, including refused codes: who, what, which item, when and the outcome. Codes are never stored, and the trail itself is visible to operators only (*Activity → Operator audit trail*, `GET /api/audit`).
  - `firestore.rules` denies all direct client access to Firestore (the app keeps its state behind the API).
  - zod validation with strict schemas on every input. `Permissions-Policy` allows only the microphone (push-to-talk), on this origin. Per-route rate limits, with a tighter limit on model-backed endpoints. Helmet with a strict CSP. 10 KB body limit. No secrets in the browser. The hosted solver requires its own token. All orders are `dry_run`.
- **Accessibility.**
  - Semantic landmarks and a skip link; focus moves to the heading on view change.
  - Live regions for risk changes and action results.
  - Every map is decorative, with a table carrying the same facts.
  - Respects reduced motion; colour is never the only signal.
  - `jsx-a11y` strict lint, plus axe-core checks in tests.
- **Testing.** 165 backend tests (`node:test`: unit, agent and HTTP, including OR-Tools when installed) and 44 frontend tests (Vitest + Testing Library + axe). CI runs typecheck, lint, tests, build and `npm audit`.
- **Efficiency.**
  - A* settles far fewer junctions than Dijkstra (both shown in the UI).
  - Travel-time matrices are cached per graph version.
  - Supplier groups are solved in parallel, with OR-Tools search time scaled to instance size.
  - Concurrent planning requests share one round; the snapshot stream is debounced.

## Run locally

Requirements: Node ≥ 22.18 (tested on 24); Python 3.10+ only if you want OR-Tools.

```bash
npm run setup                 # install backend + frontend
cp .env.example .env          # set OPERATOR_TOKEN at minimum (see comments in the file)
npm run solver:install        # optional: Google OR-Tools into solver/.venv
npm run dev:api               # http://localhost:8080
npm run dev:web               # http://localhost:5173  (proxies /api to the backend)
npm run check                 # typecheck + lint + all tests
```

Unlock operator controls in the left rail with your `OPERATOR_TOKEN`, then try:

1. **Requests**: paste a field report and let the model draft a request.
2. **Hazards**: inject a cloudburst (simulation mode) or report a bridge collapse.
3. **Coordinator**: approve or reject held trips.
4. **Fleet**: break a vehicle down mid-route.
5. **Deliveries**: record a short delivery.

## Deploy (Vercel)

`npm run build:vercel` writes a [Build Output API](https://vercel.com/docs/build-output-api/v3) bundle. The Vite UI becomes static files, and the Express API plus all agents become one Node function at `/api/*` with the same CSP on static pages. Deploy it with `vercel deploy --prebuilt`.

The OR-Tools solver deploys separately from `solver/` as a Python function. Set `SOLVER_URL` and `SOLVER_TOKEN` on the API project. Without them the API uses savings + 2-opt.

> Serverless note: state is in memory per function instance, which suits a demo. A production deployment would move the store to Firestore and the clock to a scheduled job.

## Repository layout

```
backend/   Express API, agents (src/agents/*), domain model, tests
frontend/  React UI (views per agent), Vitest + axe tests
solver/    OR-Tools CVRP model (CLI + HTTP function)
data/      ReliefAid Kartal extract (Apache-2.0)
scripts/   Vercel build, OR-Tools installer
```

## Data and limitations

- **Hyderabad** sites, stock, fleet and requests are synthetic (seeded and reproducible). **Kartal** uses the ReliefAid dataset.
- Weather, river and disaster feeds are real and live unless simulation mode is selected.
- Orders are simulated (`dry_run: true`), and vehicles follow a simulated GPS track.

MIT licensed.


Test PR for AI reviewer
