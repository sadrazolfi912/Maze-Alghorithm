# Maze-Alghorithm

**An academic maze game and interactive pathfinding laboratory.**

[فارسی](./README_FA.md) · [Task roadmap](./docs/tasks.md) · [Contribution guide](./docs/contributor.md) · [Issues](https://github.com/sadrazolfi912/Maze-Alghorithm/issues) · [Pull requests](https://github.com/sadrazolfi912/Maze-Alghorithm/pulls)

![Status: In development](https://img.shields.io/badge/status-in%20development-orange) ![Architecture: Monorepo](https://img.shields.io/badge/architecture-monorepo-64748b) ![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-Level%202-000000?logo=nextdotjs) ![Docker](https://img.shields.io/badge/Docker-development-2496ED?logo=docker&logoColor=white)

## Overview

Maze-Alghorithm is a university team project designed to turn graph search and data structures into an interactive, observable experience. It brings together two browser-based implementations of the same maze domain: a fundamentals-first Vanilla JavaScript application and an extended Next.js application, both backed by a shared algorithm and game engine.

> **Development status:** the repository is being developed collaboratively. The features below describe the intended scope, not a claim that every feature is already implemented, tested, or deployed. Consult the task roadmap, merged pull requests and actual test reports for verified progress.

## Project goals

- Apply stacks, queues, priority queues, graph traversal and shortest-path search to a real problem.
- Compare algorithms by path cost, path length, explored cells and computation time.
- Keep domain logic independent of interface frameworks and reuse it across both levels.
- Practice modular design, automated testing, Git collaboration and reproducible development.

## Planned feature set

| Capability | Level 1 | Level 2 |
| --- | --- | --- |
| Maze generation: 10×10, 20×20, 50×50 | Planned | Planned |
| Manual play and automatic solving | Planned | Planned |
| DFS, BFS, Dijkstra and A* | Shared core | Shared core |
| Step-by-step exploration and final path | Planned | Planned |
| Start, pause, resume, reset and speed control | Planned | Planned |
| Game and algorithm statistics | Planned | Planned |
| JSON save and load, validation and no-path feedback | Planned | Planned |
| Responsive interface and light/dark theme | Planned | Planned |
| Character selection, map/theme setup and results | — | Planned |
| Algorithm laboratory and save management | — | Planned |

### Algorithms

| Algorithm | Main data structure | Optimality conditions | Typical graph complexity* |
| --- | --- | --- | --- |
| DFS | Stack / recursion | No shortest-path guarantee | O(V + E) |
| BFS | Queue | Shortest path for unit/equal positive edge costs | O(V + E) |
| Dijkstra | Min-priority queue | Nonnegative edge weights | O((V + E) log V) |
| A* | Min-priority queue | Admissible heuristic with appropriate reopening, or consistent heuristic with graph search | Depends on heuristic and search implementation |

\* V and E are graph vertices and edges. Dijkstra's stated bound assumes a binary heap with appropriate queue operations. Actual performance depends on representation, input and implementation; visualization delays are measured separately from solver computation.

## Architecture

```mermaid
flowchart TD
    L1[Level 1: HTML / CSS / Vanilla JS] --> CORE[Shared Maze Core]
    L2[Level 2: Next.js / React] --> CORE
    CORE --> GEN[Maze generation and grid model]
    CORE --> ALG[DFS / BFS / Dijkstra / A*]
    CORE --> GAME[Game state and step control]
    CORE --> SAVE[Metrics and JSON save schema]
    QA[Tests and CI] -. verifies .-> CORE
    QA -. verifies .-> L1
    QA -. verifies .-> L2
```

The core owns the maze model, algorithms, game rules and portable save schema. Application layers own rendering, input, navigation and presentation. No dedicated backend, database or authentication service is required for the current scope.

### Repository layout

The following is the intended top-level layout; implementation folders and scripts may initially be scaffolds. Follow the actual checkout for exact filenames.

```text
.
├── .github/                  # GitHub workflows and collaboration configuration
├── apps/
│   ├── level-1-vanilla/      # HTML, CSS and Vanilla JavaScript application
│   └── level-2-nextjs/       # Extended Next.js application
├── packages/
│   └── maze-core/           # Shared domain logic and algorithms
├── docs/
│   ├── tasks.md             # Team task registry and acceptance criteria
│   └── contributor.md       # Contribution and review rules
├── scripts/                 # Development and operational helpers
├── tests/                   # Integration, E2E and performance tests
├── CONTRIBUTING.md          # Link to the contribution guide
├── README.md                # English documentation
└── README_FA.md             # Persian documentation
```

## Getting started

### Prerequisites

- Git and a GitHub account with appropriate repository access.
- Node.js and the package manager/version required by the repository's actual manifests, once initialized.
- Docker and Docker Compose if using the team's containerized workflow.
- A modern browser and a code editor.

```bash
git clone https://github.com/sadrazolfi912/Maze-Alghorithm.git
cd Maze-Alghorithm
git status
```

The initial scaffolding may contain empty configuration files. Before installing or launching, inspect the root and application manifests and the lockfile; use the package manager and scripts actually configured in the repository. For an initialized npm workspace with a valid lockfile, `npm ci` installs pinned dependencies and `npm run` lists available scripts. For an initialized Compose configuration, `docker compose config` validates it before launch. Do not assume a development server or CI workflow exists until the relevant tasks are merged.

## Team development

The [task registry](./docs/tasks.md) organizes 57 proposed tasks across five responsibility areas:

| Area | Tasks | Ownership |
| --- | ---: | --- |
| CORE | 14 | Maze model, algorithms and game engine |
| L1 | 10 | Vanilla JavaScript application |
| L2 | 18 | Next.js application |
| OPS | 9 | Development infrastructure, QA and delivery |
| DOC | 6 | Documentation and academic presentation |

Each task has a stable ID, exact branch name, dependencies and acceptance criteria. The maintainer assigns owners; a task is not complete merely because it has been coded locally.

### Contribution workflow

1. Read [tasks.md](./docs/tasks.md) and [contributor.md](./docs/contributor.md); obtain a task assignment.
2. Create its designated branch from the latest `main`.
3. Implement the task, run relevant tests and review the diff.
4. Commit and push only task-related changes.
5. Open a pull request targeting `main` and include the task ID, evidence and limitations.
6. Address review feedback on the same branch. Only the repository maintainer performs the final merge.

Example for CORE-004 (use your assigned task's exact branch):

```bash
git switch main
git pull --ff-only origin main
git switch -c feat/core-004-dfs
# Implement and test the assigned task, then stage its actual files.
git commit -m "feat(core): implement DFS solver [CORE-004]"
git push -u origin feat/core-004-dfs
```

Open a PR titled `[CORE-004] Implement DFS solver`. Do not push directly to `main` or merge your own PR. Technical enforcement depends on the configured GitHub permissions and rulesets; team policy applies regardless.

## Quality and acceptance

- Unit tests: algorithm correctness, unreachable goals, equal start/goal, weights, deterministic generation and input validation.
- Integration: both apps consume the same core contract; JSON save/load round trips and invalid-file rejection.
- Browser E2E: manual/automatic play, pause/resume/reset, controls, supported sizes and responsive behavior.
- Performance: computation versus animation time, memory/interaction behavior at 50×50.
- Delivery: reproducible setup, documented commands, review evidence, no committed secrets or generated dependency/build directories.

Report only tests actually executed. Missing scripts or environment blockers must be recorded, not reported as passing tests.

## Roadmap

The planned delivery sequence is shared core contracts and foundations → algorithm and game engine implementation → Level 1/Level 2 integration → regression testing and academic delivery. Detailed dependency ordering and acceptance conditions live in [tasks.md](./docs/tasks.md).

## Documentation and support

| Document | Purpose |
| --- | --- |
| [README_FA.md](./README_FA.md) | Persian project overview |
| [docs/tasks.md](./docs/tasks.md) | Task assignments, branch names and acceptance criteria |
| [docs/contributor.md](./docs/contributor.md) | Mandatory team engineering and Git rules |

Use [GitHub Issues](https://github.com/sadrazolfi912/Maze-Alghorithm/issues) for bugs, blockers and agreed enhancements. Include reproduction steps, task ID and relevant environment details; never post secrets.

## Maintainer, contributors and license

Repository: [sadrazolfi912/Maze-Alghorithm](https://github.com/sadrazolfi912/Maze-Alghorithm). Contributions are tracked through commits and pull requests; academic credits should reflect actual work. No license is granted by this README; refer to the repository's LICENSE file if present. If absent, the maintainer must choose a license before granting reuse rights.
