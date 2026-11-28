# [SYSTEM ARCHITECTURE TREE] — Multiobjective Timetable Scheduler

> **Knowledge Graph AST Statistics**: 1,543 nodes · 3,994 edges · 88 communities · 0 circular imports detected.  
> **Source Commit**: `af703fa7` · **Graph Visualizer**: [`graph.html`](file:///v:/Projects/IPD/mutliobjective-timetable-scheduler-/graphify-out/graph.html)

---

## 1. Architectural Tiers & Component Hierarchy

```text
Multiobjective Timetable Scheduler
├── [Presentation Tier] (UI & Client-Side State)
│   ├── webapp/static/platform.js             (86 symbols, 416 connections — Single-Page App reactive core)
│   ├── webapp/templates/platform.html        (Main dashboard: matrix, solver telemetry, entity editors)
│   ├── webapp/templates/login.html           (Authentication portal & session bootstrap)
│   ├── webapp/static/style.css               (Enterprise institutional styling & responsive layout)
│   └── webapp/static/icons.js                (SVG icon library)
│
├── [API & Routing Tier] (FastAPI Controllers & Security)
│   ├── webapp/server.py                      (FastAPI application, lifespan startup/seed/sweep, global exception handling)
│   ├── webapp/auth.py                        (JWT bearer token signing, bcrypt hash verification, role guards)
│   └── webapp/routers/
│       ├── runs.py                           (77 conns — Solver run triggering, background polling, cancellation)
│       ├── allocations.py                    (43 conns — Interactive cell movement, lock/unlock, clash checks)
│       ├── branches.py                       (Department & curriculum stream management)
│       ├── calendar.py                       (Academic calendar terms, exam periods, holiday masks)
│       ├── constraints.py                    (Constraint weights, hard/soft toggles, YAML rule bindings)
│       ├── courses.py                        (Curriculum courses, lecture/lab weekly hour requirements)
│       ├── faculty.py                        (Faculty profiles, designations, load caps, visiting limits)
│       ├── rooms.py                          (Classrooms, computing labs, capacities, building tags)
│       ├── seed.py                           (Reference institutional datasets, curriculum factory resets)
│       ├── slots.py                          (Timetable grid periods, active days, recess/break intervals)
│       └── students.py                       (Student divisions, practical batch cohorts)
│
├── [Domain & Logic Tier] (Solvers, Optimization Pipeline & Analytics)
│   ├── Solvers (engine/solvers/)
│   │   ├── cpsat.py                          (35 conns — Production Google OR-Tools CP-SAT solver, adaptive loop, warm start)
│   │   ├── ga.py                             (NSGA-II Pareto multiobjective genetic algorithm)
│   │   ├── mip.py                            (Mixed Integer Linear Programming via CBC/SCIP)
│   │   ├── greedy.py                         (Fast greedy sequential room/slot allocator)
│   │   └── annealing.py                      (Simulated Annealing temperature cooling scheduler)
│   ├── Pipeline & Job Orchestration
│   │   ├── webapp/jobs.py                    (Background async solver execution, warm-start candidate hints)
│   │   ├── webapp/problem_builder.py         (Database to ProblemInstance compilation & validation)
│   │   └── engine/pipeline.py                (Multi-solver comparative benchmarking pipeline)
│   ├── Multiobjective Evaluation & Replanning
│   │   ├── engine/scoring.py                 (67 conns — 20+ hard/soft constraint penalty calculation)
│   │   ├── engine/judge.py                   (AQWI metrics, Pareto dominance, cohort balance analysis)
│   │   ├── engine/weights.py                 (Normalized objective weight matrices)
│   │   └── engine/disruption.py              (Minimal-disruption replanning for operational edits)
│   └── Data Modeling & Transformation
│       ├── engine/models.py                  (Core pure Python dataclasses: ProblemInstance, Solution, Assignment)
│       ├── engine/io_json.py                 (JSON serialization/deserialization for engine exchange)
│       ├── engine/view.py                    (Timetable matrix projections by Division, Faculty, or Room)
│       ├── engine/export.py                  (High-fidelity PDF and Excel export generation)
│       └── engine/grid_meta.py               (Cell metadata, clash indicators, lunch break centering)
│
└── [Persistence Tier] (Relational Models & Database Engine)
    ├── webapp/models_db.py                   (55 symbols, 454 conns — SQLModel/SQLAlchemy relational schemas)
    ├── webapp/db.py                          (SQLite database engine, connection pooling, additive migrations)
    └── data/reference/                       (Canonical JSON benchmarks: Computer Engineering S4/S6/S8)
```

---

## 2. Critical Execution Paths

### Path A: Authentication & Role Guard Lifecycle
```text
[Client Request: POST /api/auth/token]
       │
       ▼
[webapp/auth.py: authenticate_user()] ──► Validate credentials against User DB
       │
       ▼
[webapp/auth.py: create_access_token()] ──► Generate signed JWT Bearer Token
       │
       ▼
[Subsequent API Requests with Cookie / Header]
       │
       ▼
[webapp/auth.py: get_current_principal()] ──► Verify JWT signature & inject Principal into Router
```

### Path B: Solver Execution & Background Generation
```text
[Frontend: POST /api/runs/generate]
       │
       ▼
[webapp/routers/runs.py: trigger_generation()]
       │
       ▼
[webapp/problem_builder.py: build_problem_dict()] ──► Compile DB entities into engine dict
       │
       ▼
[webapp/jobs.py: run_generation() in Background]
       ├── Fetch prior valid solution ──► [jobs.py: _get_warm_start()]
       ├── Instantiate ProblemInstance ──► [engine/io_json.py: problem_from_dict()]
       ├── Invoke Solver Engine ──► [engine/solvers/cpsat.py: solve(hints=...)]
       ├── Evaluate Penalty Score ──► [engine/scoring.py: score()]
       └── Commit to Database ──► [webapp/models_db.py: TimetableRun + Allocations]
       │
       ▼
[Frontend Polling: GET /api/runs/{id}/status] ──► Render Completion & Matrix Update
```

### Path C: Interactive Drag-and-Drop Cell Swap & Replanning
```text
[Frontend: Drag-and-Drop Session in Timetable Matrix]
       │
       ▼
[webapp/routers/allocations.py: move_allocation()]
       ├── Check target slot availability (room + faculty clash detection)
       ├── Update DB Allocation record ──► [webapp/models_db.py: Allocation]
       └── Record edit history ──► [webapp/models_db.py: ManualEdit]
       │
       ▼
[engine/disruption.py: compute_disruption_delta()] ──► Highlight affected student divisions
```

---

## 3. Complexity Hotspots & God Nodes

### Top 10 God Nodes (Core Architectural Abstractions)
| Rank | Symbol | File | Total Connections | In-Degree (Dependents) | Out-Degree (Dependencies) | Role |
|:---:|:---|:---|:---:|:---:|:---:|:---|
| 1 | `ProblemInstance` | `engine/models.py` | **92** | 86 | 6 | Universal problem container dataclass |
| 2 | `Solution` | `engine/models.py` | **83** | 82 | 1 | Complete solved schedule assignment representation |
| 3 | `expand_requirements()` | `engine/models.py` | **76** | 70 | 6 | Expands course curricula into weekly assignable sessions |
| 4 | `score()` | `engine/scoring.py` | **67** | 54 | 13 | Comprehensive multi-objective penalty evaluation function |
| 5 | `get_or_404()` | `webapp/routers/common.py` | **44** | 42 | 2 | Shared database entity retrieval & HTTP 404 handler |
| 6 | `Faculty` | `engine/models.py` | **39** | 35 | 4 | Teacher workload & availability profile model |
| 7 | `problem_from_dict()` | `engine/io_json.py` | **37** | 35 | 2 | JSON dictionary deserializer to ProblemInstance |
| 8 | `CPSATSolver` | `engine/solvers/cpsat.py` | **35** | 12 | 23 | Google OR-Tools CP-SAT constraint programming solver |
| 9 | `get_engine()` | `webapp/db.py` | **34** | 32 | 2 | SQLAlchemy engine singleton & connection provider |
| 10 | `TimetableRun` | `webapp/models_db.py` | **33** | 25 | 8 | Persistent record of solver execution runs and metrics |

### Top 6 High-Density Code Modules
| Module | Symbols Mapped | Total In/Out Edges | Primary Responsibility |
|:---|:---:|:---:|:---|
| `engine/models.py` | 31 | 566 | Domain dataclasses, session expansion, slot definitions |
| `webapp/models_db.py` | 55 | 454 | Relational SQLModel tables, foreign keys, validation |
| `webapp/static/platform.js` | 86 | 416 | Single-page application logic, matrix rendering, state store |
| `config/academic_constraints.yaml` | 159 | 338 | Declarative institutional rules & constraint weights |
| `webapp/routers/runs.py` | 35 | 234 | Solver run dispatch, async telemetry, diagnostics |
| `engine/solvers/cpsat.py` | 24 | 200 | CP-SAT constraint formulation, boolean variables, hints |

### Circular Dependency Audit
- **Result**: `[PASSED]`
- **Detected Import Cycles**: **0**. Clean layered acyclic dependency graph across all modules.

---

## 4. Community Clustering Summary

The knowledge graph decomposed the codebase into **88 cohesive functional communities**:
1. **Frontend Experience Core** (Community 0): `platform.js` matrix UI, branch selector, drag-drop handlers.
2. **CP-SAT Mathematical Formulation** (Community 1 & 2): `CpModel`, boolean constraint variables, lunch breaks.
3. **Security & Authentication** (Community 3): JWT hashing, OAuth2 bearer tokens, role-based endpoint guards.
4. **Academic Domain Curricula** (Community 4): Branch semesters (SY/TY/BTech), course quotas, lecture types.
5. **Multi-Objective Judging & AQWI** (Community 5): Pareto front calculation, faculty/student happiness index.
6. **OR-Tools C++ Fork Integration** (Community 6 & 62): Custom branching heuristics, build workflows.
7. **Database Persistence & Migrations** (Community 64 & 78): SQLModel entities, SQLite storage, seed scripts.
