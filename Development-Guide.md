# Development Guide

Everything a contributor needs to go from a fresh machine to shipping a pull request: setup, test suite, linting stack, project layout, git workflow, and step-by-step recipes for extending the engine system and the HTTP API.

---

## Contents

1. [Architecture at a Glance](#1-architecture-at-a-glance)
2. [Prerequisites](#2-prerequisites)
3. [Complete Setup](#3-complete-setup)
4. [Project Layout](#4-project-layout)
5. [Request Lifecycle](#5-request-lifecycle)
6. [Running Tests](#6-running-tests)
7. [Code Quality Tools](#7-code-quality-tools)
8. [Git Workflow](#8-git-workflow)
9. [Adding a New Engine](#9-adding-a-new-engine)
10. [Adding a New Endpoint](#10-adding-a-new-endpoint)
11. [Debugging Tips](#11-debugging-tips)
12. [Common Dev Tasks](#12-common-dev-tasks)
13. [IDE Setup (VS Code)](#13-ide-setup-vs-code)
14. [Continuous Integration Reference](#14-continuous-integration-reference)
15. [Known Gaps & Good First Issues](#15-known-gaps--good-first-issues)

---

## 1. Architecture at a Glance

The backend is a FastAPI monolith with three internal layers: an **API layer** (routers), a **service layer** (GitHub I/O + pipeline orchestration), and a **models layer** (analysis intelligence). Orthogonal to these, **engines** are pluggable scorers held in a registry and executed by the orchestrator.

```mermaid
flowchart TB
    subgraph Clients
        UI["frontend/index.html<br>single-page UI"]
        API["External API consumers"]
    end

    subgraph "backend/main.py"
        APP[FastAPI app]
        CORS[CORSMiddleware]
        SEC[security headers middleware]
        LIM[slowapi limiter]
    end

    subgraph "api/"
        R[routes.py<br>/analyze /compare /report]
        AR[auth_routes.py<br>register login JWT]
        UR[user_routes.py<br>developer profiles]
    end

    subgraph "services/"
        GH[github.py<br>fetch_repo_info]
        AN[analyzer.py<br>analyze_repository]
        UG[user_github.py]
        UA[user_analyzer.py]
    end

    subgraph "models/"
        LAI[local_ai.py]
        QS[quality_scorer.py]
        RL[reinforcement.py]
        SH[self_healing.py]
        SUM[summarizer.py]
        DR[deep_readme.py]
        TECH[technologies.py]
        SMELL[smell_detector.py]
        SIG[advanced_signals.py]
    end

    subgraph "engines/ registry"
        E1[architecture]
        E2[security]
        E3[git_intelligence]
        E4[dependency]
    end

    DB[(SQLite data/)]
    FS[(data/results/*.json)]

    UI --> APP
    API --> APP
    APP --> CORS --> SEC --> LIM
    LIM --> R
    LIM --> AR
    LIM --> UR
    R --> GH --> AN
    R --> FS
    AN --> LAI
    AN --> SH
    AN --> SIG
    AN -->|"run_all(engine_enriched)"| E1
    AN --> E2
    AN --> E3
    AN --> E4
    LAI --> QS
    LAI --> SUM
    LAI --> DR
    LAI --> TECH
    LAI --> SMELL
    QS <-.->|"params / feedback"| RL
    AR --> DB
    R --> DB
    AN -->|"save report"| FS
```

Design rules that keep this codebase navigable:

* **One orchestrator.** All repository analysis flows through `services/analyzer.analyze_repository()`. Never call model-layer functions from routers directly.
* **Engines never do I/O.** An engine receives a plain dict (`repo`) and returns scores/findings. Network access happens only in `services/github.py` and `services/user_github.py`.
* **Reports are JSON files**, not database rows. SQLite stores users, sessions and RL feedback; reports live in `data/results/{owner}-{repo}.json` so they are easy to inspect, diff, and cache.
* **Graceful degradation everywhere.** Missing commit data means a neutral score of 50, not an exception. An engine crash is caught inside `run_all()` and recorded as an error finding instead of failing the whole analysis.

---

## 2. Prerequisites

| Tool | Minimum version | Check with | Notes |
|---|---|---|---|
| Python | **3.11** | `python --version` | 3.12/3.13 also supported (CI matrix); 3.11 is the reference target (`requires-python >= 3.11`) |
| Git | any recent | `git --version` | Needed for hooks, CI parity, and history archaeology |
| pip / venv | bundled with Python | `pip --version` | |
| GitHub token | â€” | see the Configuration wiki page | Optional but near-mandatory for real testing: 60 vs 5000 requests/hour |

Optional tools:

| Tool | Purpose |
|---|---|
| Docker Desktop | Containerized runs via `docker-compose.yml` |
| Node.js | **Not required** â€” the frontend is dependency-free vanilla JS served by FastAPI itself |
| OpenCode | AI pair-coding agent configured by `opencode.json` in this repo |
| make / just | Not used; commands below are plain shell so they work in PowerShell, bash, and zsh alike |

---

## 3. Complete Setup

### 3.1 Clone

```bash
git clone https://github.com/learnerforge/AI-GitHub-Repository-Analyzer.git
cd AI-GitHub-Repository-Analyzer
```

### 3.2 Create and activate a virtual environment

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

> On Windows, if script execution is blocked: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

### 3.3 Install dependencies

```bash
python -m pip install --upgrade pip
pip install -e ".[dev]"
```

The `[dev]` extra pulls pytest, pytest-cov, pytest-asyncio, mypy, ruff, black, and pre-commit on top of runtime dependencies. The `-e` editable install matters: tests import `backend.*`, and pre-commit's mypy hook runs against your active local interpreter.

### 3.4 Configure environment

```bash
cp .env.example .env          # Windows: Copy-Item .env.example .env
```

Edit `.env` minimally:

```ini
GITHUB_TOKEN=<your PAT>              # strongly recommended
JWT_SECRET=<32-byte hex string>      # python -c "import secrets; print(secrets.token_hex(32))"
LOG_LEVEL=INFO
CORS_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
AI_PROVIDER=localai                  # default; needs no external key or network
```

Never commit `.env`. Confirm git ignores it:

```bash
git ls-files --error-unmatch .env    # must FAIL (not tracked) - that is correct
```

### 3.5 Activate git hooks

```bash
pre-commit install
pre-commit run --all-files           # optional smoke test of every hook right now
```

### 3.6 Run the server

```bash
uvicorn backend.main:app --reload
```

Expected startup output includes `Application started` from the lifespan handler. Verify:

```bash
curl http://localhost:8000/health
# {"status":"ok","version":"2.0.0","database":"ok"}
```

Open <http://localhost:8000/> for the built-in UI, or `/docs` for the Swagger UI generated from your routers.

### 3.7 First analysis (smoke test)

```bash
curl -X POST http://localhost:8000/api/analyze \
     -H "Content-Type: application/json" \
     -d '{"url": "https://github.com/psf/requests"}'
```

A full report should come back and `data/results/psf-requests.json` should appear. If you get rate-limit errors instead, your token isn't being picked up - restart uvicorn after editing `.env` (env vars load once at import time).

### 3.8 Alternatives

* Windows one-shot: `scripts/setup.bat` creates the venv and installs dependencies.
* Docker: `docker-compose up` builds and serves the API; mount a writable volume for `data/`.

### 3.9 Setup verification checklist

```text
[ ] python --version shows 3.11+ and venv is active
[ ] pip install -e ".[dev]" completed without errors
[ ] .env exists with GITHUB_TOKEN and JWT_SECRET set
[ ] pre-commit install succeeded
[ ] uvicorn boots and /health returns {"status":"ok"}
[ ] pytest passes 61 tests
[ ] POST /api/analyze returns a report and writes data/results/*.json
```

---

## 4. Project Layout

```
AI-GitHub-Repository-Analyzer/
â”œâ”€â”€ backend/
â”‚   â”œâ”€â”€ main.py                  # Entrypoint: middleware stack, routers, /health, static mount
â”‚   â”œâ”€â”€ config.py                # Env loading (.env), data paths, logging bootstrap
â”‚   â”œâ”€â”€ utils.py                 # strip_markdown, count_files, detect_has_tests/ci, section counts
â”‚   â”œâ”€â”€ schemas.py               # Pydantic models describing report contracts
â”‚   â”‚
â”‚   â”œâ”€â”€ api/
â”‚   â”‚   â”œâ”€â”€ routes.py            # Core endpoints: analyze, compare, reports CRUD, search, train/*
â”‚   â”‚   â”œâ”€â”€ auth_routes.py       # Register/login endpoints issuing JWTs (HS256 via models/auth.py)
â”‚   â”‚   â””â”€â”€ user_routes.py       # Developer-profile analysis endpoints
â”‚   â”‚
â”‚   â”œâ”€â”€ services/
â”‚   â”‚   â”œâ”€â”€ github.py            # fetch_repo_info(): repo meta, languages, tree, readme,
â”‚   â”‚   â”‚                        #   contributors, dependency manifests. Honors GITHUB_TOKEN.
â”‚   â”‚   â”œâ”€â”€ analyzer.py          # analyze_repository(): THE pipeline. Plus _save_report,
â”‚   â”‚   â”‚                        #   load_report, list_reports, search_reports, refresh_report
â”‚   â”‚   â”œâ”€â”€ user_github.py       # GitHub client for developer-profile endpoints
â”‚   â”‚   â””â”€â”€ user_analyzer.py     # analyze_user_from_data(): activity/impact/community scoring
â”‚   â”‚
â”‚   â”œâ”€â”€ engines/
â”‚   â”‚   â”œâ”€â”€ __init__.py          # Engine base class, _registry, register(), get_engine(),
â”‚   â”‚   â”‚                        #   list_engines(), run_all(), flatten_tree()
â”‚   â”‚   â”œâ”€â”€ architecture.py      # ArchitectureEngine: structure pattern detection
â”‚   â”‚   â”œâ”€â”€ security.py          # SecurityEngine: secrets & unsafe patterns in file contents
â”‚   â”‚   â”œâ”€â”€ git_intelligence.py  # GitIntelligenceEngine: commit/branch health metrics
â”‚   â”‚   â””â”€â”€ dependency.py        # DependencyEngine: ecosystem detection, lockfile health
â”‚   â”‚
â”‚   â””â”€â”€ models/
â”‚       â”œâ”€â”€ local_ai.py          # LocalAIProvider.analyze(): offline heuristic pipeline;
â”‚       â”‚                        #   produces qualityScores, summary, techStack, smells...
â”‚       â”œâ”€â”€ quality_scorer.py    # PARAM_DEFS/DEFAULT_PARAMS, compute_quality_scores()
â”‚       â”œâ”€â”€ reinforcement.py     # ReinforcementLearner: Q-learning over w_* params,
â”‚       â”‚                        #   quantize_state, apply_action, experience buffer
â”‚       â”œâ”€â”€ self_healing.py      # SelfHealingLayer: validate/repair outputs, circuit breakers
â”‚       â”œâ”€â”€ summarizer.py        # generate_summary(), text_rank() extractive summaries
â”‚       â”œâ”€â”€ deep_readme.py       # analyze_readme_deep(): semantic README analysis
â”‚       â”œâ”€â”€ readme_processor.py  # process_readme()/clean_readme(): normalization
â”‚       â”œâ”€â”€ md_compiler.py       # compile_markdown(): safe markdown compilation
â”‚       â”œâ”€â”€ technologies.py      # detect_technologies(): tech-stack inference
â”‚       â”œâ”€â”€ smell_detector.py    # detect_code_smells(); SecretDetector patterns
â”‚       â”œâ”€â”€ architecture.py      # Architecture pattern classifiers (model-side helpers)
â”‚       â”œâ”€â”€ advanced_signals.py  # classify_repo_personality, completeness/risk signals
â”‚       â”œâ”€â”€ text_analyzer.py     # Generic text metrics shared across modules
â”‚       â”œâ”€â”€ onboarding.py        # generate_onboarding_guide()
â”‚       â”œâ”€â”€ knowledge.py         # Static knowledge lookups (framework metadata etc.)
â”‚       â”œâ”€â”€ persistence.py       # Training-data helpers: get_training_data_size,
â”‚       â”‚                        #   list_checkpoints, load_all_experiences
â”‚       â”œâ”€â”€ database.py          # SQLite connection handling, init_db(), get_db()
â”‚       â””â”€â”€ auth.py              # bcrypt hashing, create_token/decode_token
â”‚
â”œâ”€â”€ frontend/
â”‚   â”œâ”€â”€ index.html               # Entire SPA (inline HTML/CSS/JS) served at /
â”‚   â””â”€â”€ favicon.ico              # Served at /favicon.ico
â”‚
â”œâ”€â”€ tests/
â”‚   â”œâ”€â”€ test_api.py              # 10 tests: endpoint validation & error paths
â”‚   â”œâ”€â”€ test_engines.py          # 6 tests: registry, run_all, flatten_tree
â”‚   â”œâ”€â”€ test_user_analyzer.py    # 27 tests: profile scoring helpers
â”‚   â””â”€â”€ test_utils.py            # 18 tests: markdown/file/CI/test-detection utils
â”‚                                # ---- 61 tests total ----
â”œâ”€â”€ scripts/
â”‚   â”œâ”€â”€ batch_analyze.py         # Bulk-analyze repos listed in config/repolist.txt
â”‚   â”œâ”€â”€ sample_validate.py       # Sanity-validate saved reports
â”‚   â””â”€â”€ setup.bat                # Windows bootstrap script
â”œâ”€â”€ workers/
â”‚   â””â”€â”€ compact_train.py         # Offline compact RL training from stored experiences
â”œâ”€â”€ config/                      # Corpus URL lists for batch/training (NOT app configuration)
â”œâ”€â”€ docs/                        # API.md, ENGINES.md, SCORING.md
â”œâ”€â”€ data/                        # Auto-created, disposable: results/, checkpoints/, training/, logs/
â”œâ”€â”€ .github/workflows/ci.yml     # Lint -> Test matrix -> Security -> Build
â”œâ”€â”€ pyproject.toml               # Packaging + ruff/black/mypy/pytest/coverage configuration
â”œâ”€â”€ opencode.json                # OpenCode agent plugins
â”œâ”€â”€ .pre-commit-config.yaml      # whitespace/black/ruff/mypy hooks
â”œâ”€â”€ docker-compose.yml           # Service definition for containerized API
â”œâ”€â”€ Dockerfile                   # Image build
â””â”€â”€ AGENTS.md                    # Living bug-audit & solution guide - read before big refactors
```

Where new code goes:

| You're addingâ€¦ | Put it inâ€¦ |
|---|---|
| A scoring dimension | `backend/engines/<name>.py` (see Â§9) |
| An HTTP capability | `backend/api/routes.py` (see Â§10) |
| A pure-text algorithm | `backend/models/<topic>.py` |
| A shared helper used in 2+ places | `backend/utils.py` |
| A test | `tests/test_<module>.py`, mirroring the module name |

---

## 5. Request Lifecycle

Understanding what happens between `POST /api/analyze` and a saved report makes debugging far easier.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant M as main.py middleware
    participant RT as api/routes.py
    participant GH as services/github.py
    participant AN as services/analyzer.py
    participant LAI as models/local_ai.py
    participant ENG as engines run_all()
    participant FS as data/results/

    C->>M: POST /api/analyze {url}
    M->>M: CORS check, security headers, slowapi limit
    M->>RT: dispatch
    RT->>RT: AnalyzeRequest validation<br>(regex must match github.com/owner/repo)
    RT->>GH: fetch_repo_info(url)
    GH-->>AN: repo dict (meta, tree, readme,<br>languages, contributors, depFiles)
    RT->>AN: analyze_repository(repo)
    AN->>LAI: LocalAIProvider().analyze(input)
    LAI-->>AN: qualityScores, summary, techStack,<br>docsQuality, smells, advancedSignals
    AN->>ENG: run_all(engine_enriched)
    ENG-->>AN: architecture / security /<br>git_intelligence / dependency scores
    AN->>AN: composite formulas produce final overall
    AN->>FS: save {owner}-{repo}.json
    AN-->>RT: report dict
    RT-->>C: {"report": {...}}
```

Cache behaviour: `load_report(repo_id)` reads the saved JSON. `/report/{repo_id}` serves it together with computed `daysOld` and `isStale` flags (stale threshold: 7 days), and `/report/refresh` forces a re-fetch. `/compare` layers previous-vs-current comparison over this same cache.

Failure semantics worth memorizing:

| Stage | On failure |
|---|---|
| Request validation (Pydantic regex) | FastAPI returns **422** before any handler code runs |
| Handler catches `ValueError` | **400** with the message |
| Any other handler exception | **500** with the message (routes) or generic body (global handler) |
| Single engine crash | Contained by `run_all()`; engine reports score 0 + error finding |
| Missing commit/branch data | Neutral score 50 with an explanatory finding |


---

## 6. Running Tests

### 6.1 The suite today

**61 tests** across four files, all offline (no network calls):

| File | Tests | Covers |
|---|---:|---|
| `tests/test_api.py` | 10 | FastAPI routes: missing-field 400s, invalid-URL 422s, health endpoint shape |
| `tests/test_engines.py` | 6 | Engine registration, `run_all()` error containment, `flatten_tree()` on dicts and lists |
| `tests/test_user_analyzer.py` | 27 | Profile scoring helpers (activity/impact/quality/community/diversity weights) |
| `tests/test_utils.py` | 18 | `strip_markdown`, `count_files`, `detect_has_tests`, `detect_has_ci` |

### 6.2 Commands

```bash
pytest                                     # everything; addopts already include -v --tb=short
pytest tests/test_engines.py               # one file
pytest -k "flatten"                        # keyword filter across names
pytest -m "not slow"                       # skip slow-marked tests
pytest -m integration                      # only integration-marked tests
pytest --cov=backend --cov-report=term-missing --cov-report=xml
```

Markers are declared in `pyproject.toml` (`slow`, `integration`) and enforced by `--strict-markers`, so a typo'd marker fails immediately instead of passing silently.

### 6.3 Coverage

Coverage configuration in `pyproject.toml`:

* `source = ["backend"]`, branch coverage enabled.
* Reports use `show_missing` + `skip_covered` so output stays readable.
* CI gate is currently `fail_under = 19`. Treat this as scaffolding: raise it as you add tests. Good next targets for coverage (all currently untested): `services/analyzer.py`, `models/quality_scorer.py`, `models/local_ai.py`, `models/self_healing.py`, `models/reinforcement.py`.

### 6.4 Writing tests here

Conventions to follow:

1. **No network.** Build repo dicts inline instead of calling GitHub. A minimal fixture that exercises most code paths:

   ```python
   def make_repo(**overrides):
       repo = {
           'name': 'demo', 'owner': 'octocat', 'description': 'demo repo',
           'stars': 10, 'forks': 2, 'watchers': 5,
           'language': 'Python', 'languages': {'Python': 900, 'Makefile': 100},
           'topics': ['cli'], 'license': 'MIT',
           'defaultBranch': 'main',
           'fileTree': [{'name': 'src', 'type': 'tree', 'children': [
               {'name': 'main.py', 'type': 'blob', 'size': 120},
           ]}],
           'readmeContent': '# Demo\n\n## Install\n\npip install demo\n',
           'dependencyFiles': {'requirements.txt': 'flask==2.0.0\n'},
           'fileContents': {'requirements.txt': 'flask==2.0.0\n'},
           'commits': [], 'branches': {'count': 1, 'default': 'main', 'names': ['main']},
       }
       repo.update(overrides)
       return repo
   ```

2. **Mirror module names**: tests for `backend/utils.py` live in `tests/test_utils.py`.
3. **Async handlers** are tested through the FastAPI test client rather than raw asyncio plumbing:

   ```python
   from fastapi.testclient import TestClient
   from backend.main import app

   client = TestClient(app)

   def test_analyze_requires_url():
       resp = client.post('/api/analyze', json={})
       assert resp.status_code == 422
   ```

4. **Determinism**: avoid `datetime.now()`-dependent assertions without tolerance; freeze or compare ranges.
5. Run `pre-commit run --all-files` before pushing - hooks run black/ruff/mypy exactly like CI does.

---

## 7. Code Quality Tools

All four gates must pass before merge; they run both locally (pre-commit) and in CI.

| Tool | Command | Config source | Fails on |
|---|---|---|---|
| **ruff** | `ruff check backend/` | `[tool.ruff]` in pyproject.toml | Lint violations in E/W/F/I/UP/B/SIM rule sets |
| **black** | `black backend/` (CI uses `--check`) | `[tool.black]` | Formatting drift (line length 120, target py311) |
| **mypy** | `mypy backend/` | `[tool.mypy]` | Type errors (untyped bodies still checked; missing stubs ignored) |
| **pre-commit** | runs automatically on `git commit` | `.pre-commit-config.yaml` | Whitespace, JSON/YAML/TOML validity, debug statements, large files |

Notes per tool:

* **Ruff** ignores `E501` (Black owns line length), `E741` (ambiguous `l`/`I` names), and `B008` (needed for FastAPI's function-call defaults like `Query(...)`). Import sorting (`I`) treats `backend` as first-party.
* **Ruff auto-fixes** in pre-commit (`--fix --exit-non-zero-on-fix`): the first commit after a fixable violation fails once; re-stage the fixed files and commit again.
* **Mypy** in pre-commit checks the whole package (`entry: mypy backend/`, `pass_filenames: false`) using your venv's interpreter (`language: system`). In CI it is `continue-on-error: true` - advisory today, but treat new mypy errors as blockers anyway.
* **Debug-statements hook** blocks commits containing stray `breakpoint()`, `pdb.set_trace()`, etc.

Quick fix-all loop when CI complains:

```bash
ruff check --fix backend/
black backend/
mypy backend/          # manual fixes here
pytest                 # confirm nothing broke
```

---

## 8. Git Workflow

The project follows a light trunk-based flow with two long-lived branches:

```mermaid
gitGraph
    commit id: "initial"
    branch develop
    checkout develop
    commit id: "feat: engines registry"
    branch feature/bus-factor
    checkout feature/bus-factor
    commit id: "feat: bus factor metric"
    commit id: "test: bus factor cases"
    checkout develop
    merge feature/bus-factor tag: "PR #42"
    checkout main
    merge develop tag: "v2.2.0"
    checkout develop
    commit id: "chore: bump version"
```

### 8.1 Branch naming

```
feature/<short-name>     # new capability        feature/readme-cache
fix/<issue>-<slug>       # bug fix               fix/12-lockfile-detection
docs/<topic>             # documentation         docs/scoring-formulas
chore/<topic>            # tooling/deps          chore/bump-ruff
```

### 8.2 Day-to-day loop

```bash
# 1. Start from a fresh base
git switch develop
git pull origin develop

# 2. Branch
git switch -c feature/my-change

# 3. Commit early, commit often (hooks run on every commit)
git add <files>                      # stage deliberately; avoid git add -A
git commit -m "feat: add X"

# 4. Keep it green locally before pushing
pytest
ruff check backend/ && black --check backend/

# 5. Push and open a PR against develop
git push -u origin feature/my-change
gh pr create --base develop --fill
```

### 8.3 Commit messages

Use Conventional Commits style (it matches the project's own changelog):

```
feat: add lockfile detection for Cargo.lock
fix(engine): guard flatten_tree against list input (#9)
docs: document JWT_SECRET rotation
test: cover quality_scorer doc-repo branch
chore: bump ruff-pre-commit to v0.3.4
refactor(analyzer): extract composite scoring helper
```

Rules of thumb:

* Present tense, imperative mood ("add", not "added").
* Reference issues with `(#NN)` when applicable.
* One logical change per commit - pre-commit failures are much easier to bisect.

### 8.4 Pull request expectations

The repo provides `.github/pull_request_template.md` and CODEOWNERS. Before opening:

- [ ] All 61 tests pass locally (`pytest`)
- [ ] New behaviour has tests
- [ ] `ruff check backend/` clean; `black --check backend/` clean
- [ ] No new mypy errors introduced (`mypy backend/`)
- [ ] Docs updated if you changed endpoints, scoring, or configuration
- [ ] No secrets in the diff (`.env` never leaves your machine)

CI runs lint + a Python 3.11/3.12/3.13 test matrix (ubuntu, plus windows/macos for 3.11), a non-blocking safety dependency scan, and a package build. All required jobs must be green before merge.


---

## 9. Adding a New Engine

Engines are self-contained scorers registered in `backend/engines/`. The registry lives in `backend/engines/__init__.py`:

```python
class Engine:
    name: str = ''
    description: str = ''
    version: str = '1.0.0'

    def analyze(self, repo: dict[str, Any]) -> dict[str, Any]:
        raise NotImplementedError

    def score(self, repo) -> dict[str, Any]:
        result = self.analyze(repo)
        return {'engine': self.name, 'score': result.get('score', 0),
                'maxScore': result.get('maxScore', 100),
                'findings': result.get('findings', []),
                'details': result.get('details', {})}

_registry: dict[str, Engine] = {}
def register(engine): _registry[engine.name] = engine
def run_all(repo):
    # calls engine.score(repo) for every registered engine,
    # converting any exception into score 0 + an error finding
```

Follow the five steps below. As a worked example we'll add a **DocumentationStructureEngine** that scores how well a repo's file tree supports documentation (docs folder, examples dir, changelog...).

### Step 1 - Create the module

`backend/engines/docs_structure.py`:

```python
from __future__ import annotations
from typing import Any

from . import Engine, flatten_tree, register


class DocsStructureEngine(Engine):
    name = 'docs_structure'
    description = 'Scores repository documentation structure (docs/, examples/, changelog)'
    version = '1.0.0'

    DOC_HINTS = ('doc', 'docs', 'documentation')
    EXAMPLE_HINTS = ('example', 'examples', 'samples', 'demo')

    def analyze(self, repo: dict[str, Any]) -> dict[str, Any]:
        paths = [p.lower() for p in flatten_tree(repo.get('fileTree', {}))]
        findings: list[dict[str, Any]] = []
        score = 40  # neutral baseline

        has_docs_dir = any(p.split('/')[0] in self.DOC_HINTS for p in paths if '/' in p)
        has_examples = any(h in p for p in paths for h in self.EXAMPLE_HINTS)
        has_changelog = any(p.startswith('changelog') or '/changelog' in p for p in paths)

        if has_docs_dir:
            score += 25
            findings.append({'type': 'positive', 'message': 'Dedicated docs directory found'})
        else:
            findings.append({'type': 'info', 'message': 'No dedicated docs directory'})

        if has_examples:
            score += 20
            findings.append({'type': 'positive', 'message': 'Examples/samples present'})

        if has_changelog:
            score += 15
            findings.append({'type': 'positive', 'message': 'Changelog tracked'})
        else:
            findings.append({'type': 'warning', 'message': 'No CHANGELOG file detected'})

        return {
            'score': min(score, 100),
            'maxScore': 100,
            'findings': findings,
            'details': {
                'hasDocsDir': has_docs_dir,
                'hasExamples': has_examples,
                'hasChangelog': has_changelog,
            },
        }


register(DocsStructureEngine())
```

Implementation contract:

* Accept **only** the `repo` dict; never do network I/O.
* Be defensive: every lookup uses `.get(...)` with defaults, because callers control which keys exist.
* Return `score`, `findings`, and `details`; `score()` on the base class wraps them into the standard envelope.

### Step 2 - Register it

Append one import at the bottom of `backend/engines/__init__.py` (imports sit there deliberately so registration happens exactly once at package import):

```python
from . import architecture      # noqa: F401, E402  (existing)
from . import security          # noqa: F401, E402
from . import git_intelligence  # noqa: F401, E402
from . import dependency        # noqa: F401, E402
from . import docs_structure    # noqa: F401, E402  <-- add this line
```

That's the whole registration step - `register()` was called at module level, so `list_engines()` now includes your engine and `run_all()` executes it automatically during every analysis.

### Step 3 - Wire into scoring (optional but recommended)

New engines don't automatically affect the overall score; `services/analyzer.py` computes the composite explicitly:

```python
engine_composite = round(
    arch_score * 0.30 + sec_score * 0.25 + git_score * 0.20 + dep_score * 0.25
)
```

To include yours, fetch its score next to the others and adjust the weights so they still total 1.00:

```python
docs_engine_score = engine_results.get('docs_structure', {}).get('score', 50)

engine_composite = round(
    arch_score * 0.25 + sec_score * 0.20 + git_score * 0.15
    + dep_score * 0.20 + docs_engine_score * 0.20
)
```

Also surface it in `quality_scores` (next to `'architecture'`, `'gitIntelligence'`, ...) so the report UI can render it.

### Step 4 - Test it

Add to `tests/test_engines.py`:

```python
from backend.engines import get_engine, run_all


def test_docs_structure_registered():
    assert 'docs_structure' in __import__('backend.engines', fromlist=['list_engines']).list_engines()


def test_docs_structure_scores_full_tree():
    engine = get_engine('docs_structure')
    repo = {
        'fileTree': {'docs': {'guide.md': 100}, 'CHANGELOG.md': 200,
                     'examples': {'demo.py': 50}},
    }
    result = engine.score(repo)
    assert result['engine'] == 'docs_structure'
    assert result['score'] == 100          # all three signals present
    assert result['details']['hasChangelog'] is True


def test_docs_structure_neutral_on_empty():
    result = get_engine('docs_structure').score({'fileTree': {}})
    assert result['score'] == 40           # baseline, no crash


def test_run_all_contains_new_engine():
    results = run_all({'fileTree': {}, 'fileContents': {}, 'commits': []})
    assert 'docs_structure' in results
```

Run: `pytest tests/test_engines.py -v`

### Step 5 - Document it

* Add a section to `docs/ENGINES.md`: name, what it measures, signals, weight in the composite.
* If you changed the composite weights, update `docs/SCORING.md` and the Configuration wiki page (Â§6.3).
* Mention the engine in the PR description so reviewers know the overall-score semantics changed.

Checklist recap:

```text
[ ] backend/engines/<name>.py created (Engine subclass, defensive .get access)
[ ] Import appended to backend/engines/__init__.py
[ ] Composite weights updated in services/analyzer.py (still sum to 1.00)
[ ] Tests added and green
[ ] docs/ENGINES.md + SCORING.md updated
```

---

## 10. Adding a New Endpoint

All core endpoints live in `backend/api/routes.py` on a plain `APIRouter()` that `main.py` mounts under `/api`. Example walkthrough: expose per-repo engine details as `GET /api/report/{repo_id}/engines`.

### Step 1 - Define the request model (POST endpoints only)

Models are declared inline at the top of `routes.py`, next to their siblings (`AnalyzeRequest`, `FeedbackRequest`, `TrainRequest`). Validation belongs here, not in the handler body:

```python
class RefreshEnginesRequest(BaseModel):
    repoId: str
    force: bool = False
```

For path/query parameters, follow the existing `Query(...)` style with bounds:

```python
@router.get('/report/{repo_id:path}/engines')
async def get_report_engines(
    repo_id: str,
    min_score: int = Query(0, ge=0, le=100),
):
```

Note the `{repo_id:path}` converter used throughout this codebase - it lets repo ids contain slashes safely.

### Step 2 - Implement the handler

Reuse service-layer functions; keep handlers thin (fetch â†’ shape response):

```python
@router.get('/report/{repo_id:path}/engines')
async def get_report_engines(repo_id: str, min_score: int = Query(0, ge=0, le=100)):
    report = load_report(repo_id)
    if not report:
        raise HTTPException(status_code=404, detail='Report not found')

    engines = {
        name: data for name, data in report.get('engines', {}).items()
        if data.get('score', 0) >= min_score
    }
    return {'repoId': repo_id, 'engines': engines, 'total': len(engines)}
```

House rules distilled from the existing handlers:

* Raise `HTTPException(404)` for missing reports, `400` for bad input (`ValueError`), and let unexpected errors bubble to the global handler.
* Return plain JSON-serializable dicts wrapped in a top-level key (`{'report': ...}`, `{'results': ...}`).
* Never call GitHub from a GET that could be served from cache - check `load_report()` first.
* If you mutate a stored report, bump `generatedAt` and go through `_save_report(report)` like `PATCH /report/{id}` does.

### Step 3 - Test it

Add a class to `tests/test_api.py`:

```python
from fastapi.testclient import TestClient
from backend.main import app

client = TestClient(app)


class TestReportEnginesEndpoint:
    def test_missing_report_404(self):
        resp = client.get('/api/report/nope-does-not-exist/engines')
        assert resp.status_code == 404

    def test_min_score_bounds_enforced(self):
        resp = client.get('/api/report/x/engines?min_score=999')
        assert resp.status_code == 422     # Query(ge=0, le=100) rejects it
```

For happy-path coverage, seed a report first by writing a fixture JSON into `data/results/<owner>-<name>.json` (use pytest's `tmp_path` plus monkeypatching `RESULTS_DIR`, or simply call `_save_report()` with a crafted dict), then assert the filtered payload.

### Step 4 - Document it

Update `docs/API.md` with request/response examples, and (for anything affecting configuration or scores) cross-link the wiki pages. Then verify interactively via `/docs` (Swagger UI) at <http://localhost:8000/docs>.

Checklist recap:

```text
[ ] Request model inline in routes.py (or Query params with bounds)
[ ] Handler thin: load_report -> filter -> shaped dict
[ ] Proper HTTPException codes (404 / 400 / passthrough 500)
[ ] Tests in tests/test_api.py incl. error paths
[ ] docs/API.md updated; visible in Swagger UI
```

---

## 11. Debugging Tips

### 11.1 Turn up logging

Set `LOG_LEVEL=DEBUG` in `.env` (or `export LOG_LEVEL=DEBUG`) and restart uvicorn. The root format is `%(asctime)s %(levelname)s [%(name)s] %(message)s`, so `[backend.services.github]` lines tell you exactly which API call failed.

### 11.2 Inspect a saved report

Reports are plain JSON - your fastest debugging loop is reading what actually got stored:

```bash
python -c "import json; r=json.load(open('data/results/psf-requests.json')); print(json.dumps(r['qualityScores'], indent=2))"
```

Or open `data/results/*.json` in VS Code and format. Every field the UI renders came from this file; if the number is wrong here, work backwards through the pipeline.

### 11.3 Reproduce pipeline stages in a REPL

```python
from backend.services.analyzer import analyze_repository
from backend.engines import list_engines, run_all

repo = {...}   # paste a saved report's input section or build a fixture
engines = run_all({**repo, 'fileTree': {}, 'fileContents': {}})
print(list_engines(), {k: v['score'] for k, v in engines.items()})
# then bisect: call individual engines directly to find the offender
```

Because engines are pure functions over dicts, you can iterate without touching GitHub or the HTTP layer.

### 11.4 Watch rate-limit state live

```bash
curl -s -H "Authorization: Bearer $env:GITHUB_TOKEN" https://api.github.com/rate_limit
```

If `core.remaining` is near zero, "bugs" are usually just quota exhaustion - the analyzer surfaces upstream 403s as findings.

### 11.5 Common failure signatures

| Signature | Meaning | First thing to check |
|---|---|---|
| `AttributeError: 'list' object has no attribute 'items'` | A function expected dict-format tree but got list-format | `flatten_tree()` handles both since the fix in `engines/__init__.py`; make sure you're current |
| Score stuck at exactly 50 with "neutral" finding | Input key missing (e.g., no `commits`) | Log the enriched dict passed into the engine |
| `KeyError` inside `analyzer.py` composites | Upstream model returned fewer fields than expected | Run `SelfHealingLayer` validation manually; check recent changes to `local_ai.py` |
| 422 on POST but payload looks fine | Pydantic regex rejected the URL | URL must match `^https?://(?:www\.)?github\.com/[^/]+/[^/]+` |
| Everything works except auth endpoints | JWT secret mismatch across workers/restarts | Single `JWT_SECRET` env var, single process while debugging |

### 11.6 Database quick checks

SQLite lives under `data/`. For a peek without installing tooling:

```bash
python -c "import sqlite3,glob; db=sqlite3.connect(glob.glob('data/*.db')[0]); print(db.execute(\"select name from sqlite_master where type='table'\").fetchall())"
```

### 11.7 Reset-to-clean state

```bash
rm -rf data/          # disposable by design: reports, checkpoints, training buffers, logs
pytest && uvicorn backend.main:app --reload
```

If behaviour differs between two machines with identical code, diff the contents of `data/results/` - stale caches explain most "works on my machine" reports.


---

## 12. Common Dev Tasks

### Re-analyze one repository and see the fresh report

```bash
curl -X POST http://localhost:8000/api/analyze -H "Content-Type: application/json" \
     -d '{"url": "https://github.com/owner/repo"}'
python -c "import json;print(json.dumps(json.load(open('data/results/owner-repo.json'))['qualityScores'],indent=2))"
```

### Bulk-analyze the corpus offline

```bash
python scripts/batch_analyze.py          # walks config/repolist.txt, reuses cached reports
python scripts/sample_validate.py        # sanity-check saved reports afterwards
```

### Retrain the reinforcement learner

```bash
# Interactive feedback first (or POST /api/train/feedback per repo):
curl -X POST http://localhost:8000/api/train/feedback \
     -H "Content-Type: application/json" -d '{"rating": 5, "repoUrl": "..."}'

python workers/compact_train.py          # compact offline training pass
curl http://localhost:8000/api/train/stats   # inspect learner state
```

The learner auto-trains once its experience buffer reaches `AUTO_TRAIN_THRESHOLD` (50); checkpoints live in `data/checkpoints/`.

### Reset learned scoring parameters

```bash
rm -rf data/checkpoints data/training
```

Next analysis starts again from `quality_scorer.DEFAULT_PARAMS`.

### Add a dependency

1. `pip install <pkg>` inside the venv.
2. Add the pinned constraint to `pyproject.toml` â†’ `[project.dependencies]` (runtime) or the `dev`/`test` extras.
3. Mirror it in `requirements.txt` (kept in sync manually).
4. Run `pytest`; if CI's safety scan flags CVEs it will show up non-blocking - still evaluate.

### Bump a dev tool version

Update both places: `pyproject.toml` (`[tool.ruff]`, etc. constraints) **and** `.pre-commit-config.yaml` (`rev:` pins). Mismatched pins between local hooks and CI cause "works locally, fails in CI" churn.

### Regenerate docs after endpoint changes

Docs are hand-maintained: update `docs/API.md`, `docs/ENGINES.md`, `docs/SCORING.md`, plus this wiki when behaviour (not just code) changes. Swagger at `/docs` regenerates itself from route signatures.

### Update the frontend

Everything lives in `frontend/index.html`. There is no build step - edit, save, refresh the browser (uvicorn serves `/static` from that directory). Keep the file self-contained; introducing npm here is a project-level decision, not a drive-by.

### Version bump / release

1. Update `version` in `pyproject.toml` (currently `2.2.0`) and mirror it in `backend/main.py`'s app metadata + `/health` payload if they diverged.
2. Add a CHANGELOG.md entry.
3. Tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.
4. CI's build job produces the `dist/` artifact automatically on main.

---

## 13. IDE Setup (VS Code)

Recommended `.vscode/settings.json` (create it locally; keep personal tweaks out of git):

```jsonc
{
  // Interpreter: pick your .venv via Ctrl+Shift+P -> "Python: Select Interpreter"

  // Formatting: Black owns everything
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.organizeImports.ruff": "explicit"
    }
  },

  // Ruff as the single linter
  "ruff.lint.enable": true,
  "ruff.lint.run": "onType",

  // Testing
  "python.testing.pytestEnabled": true,
  "python.testing.pytestArgs": ["tests"],
  "python.testing.autoTestDiscoverOnSaveEnabled": true,

  // Quality of life
  "files.exclude": { "**/__pycache__": true },
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "editor.rulers": [120],
  "python.analysis.typeCheckingMode": "basic",
  "search.exclude": { "data/": true, "repos/": true }
}
```

Useful extensions:

| Extension | Why |
|---|---|
| Python (ms-python.python) | IntelliSense, debugging, test discovery |
| Black Formatter (ms-python.black-formatter) | Same formatter as pre-commit/CI |
| Ruff (charliermarsh.ruff) | In-editor ruff diagnostics with quick-fixes |
| MyPy Type Checker (ms-python.mypy-type-checker) | Live type errors matching CI |
| Even Better TOML | Schema-aware editing of pyproject.toml |
| GitLens | History/blame - handy in a repo with auto-commit scans |
| Mermaid Preview / Markdown All in One | The wiki and docs are mermaid-heavy |

Debug configuration (`.vscode/launch.json`) for the API:

```jsonc
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "FastAPI (uvicorn)",
      "type": "debugpy",
      "request": "launch",
      "module": "uvicorn",
      "args": ["backend.main:app", "--reload"],
      "env": {"LOG_LEVEL": "DEBUG"},
      "justMyCode": false
    },
    {
      "name": "Pytest: current file",
      "type": "debugpy",
      "request": "launch",
      "module": "pytest",
      "args": ["${file}", "-vv"]
    }
  ]
}
```

Breakpoint tips for this codebase:

* Break in `services/analyzer.analyze_repository()` to inspect the raw `repo` dict from GitHub.
* Break inside an engine's `analyze()` and check `flatten_tree(repo['fileTree'])` output format first when scores look wrong.
* Set a breakpoint on `models/self_healing.py` validation entry points to watch report repair happen.

---

## 14. Continuous Integration Reference

`.github/workflows/ci.yml` triggers on push to `main`/`develop`, pull requests to `main`, and a weekly Sunday cron. Four jobs:

```mermaid
flowchart TD
    T["Push / PR / weekly cron"] --> L["lint (ubuntu, py3.11)"]
    T --> S["security (ubuntu)"]
    L --> L1["ruff check backend/"]
    L --> L2["black --check backend/"]
    L --> L3["mypy backend/<br>continue-on-error"]
    T --> TE["test matrix<br>py3.11+3.12+3.13 ubuntu<br>+3.11 windows & macos"]
    TE --> TE1["pip install -e .[test]"]
    TE1 --> TE2["pytest --cov=backend<br>--cov-report=xml term-missing"]
    TE2 --> TE3["Codecov upload<br>(ubuntu/py3.11 only, non-blocking)"]
    L --> B["build<br>needs: lint + test"]
    TE --> B
    B --> B1["python -m build"]
    B1 --> B2["upload dist/ artifact"]

    style L fill:#e8f0fe
    style TE fill:#e6f4ea
    style S fill:#fef7e0
    style B fill:#fce8e6
```

| Job | Blocking? | Local equivalent |
|---|---|---|
| lint â†’ ruff | yes | `ruff check backend/` |
| lint â†’ black | yes | `black --check backend/` |
| lint â†’ mypy | no (`continue-on-error`) | `mypy backend/ --ignore-missing-imports` |
| test matrix | yes | `pytest --cov=backend` |
| security (safety) | no (`continue-on-error`) | `pip install safety; safety check` |
| build | yes (needs lint+test) | `pip install build; python -m build` |

If CI fails but local passes, the usual suspects are: tool version drift between `rev:` pins in `.pre-commit-config.yaml` and your globally-installed tools (install from the project venv), platform-specific path handling (the matrix includes Windows/macOS), and uncommitted files that `black --check` reformats differently than your editor's save hook.

---

## 15. Known Gaps & Good First Issues

The audit catalogued in `AGENTS.md` doubles as a curated backlog. Highlights suitable for a first contribution:

| Area | Gap | Entry point |
|---|---|---|
| Tests | No coverage of `services/analyzer.py`, `models/quality_scorer.py`, `models/local_ai.py`, self-healing, RL learner | Build fixtures like Â§6.4's `make_repo()` and add `test_analyzer.py`, `test_quality_scorer.py` |
| Engines | `git_intelligence` scores neutral 50 because commits/branches are never fetched by `fetch_repo_info()` | Extend `backend/services/github.py` to fetch `/commits` + `/branches` (see AGENTS.md Bug #1 for the exact patch shape) |
| Robustness | Lockfile detection only recognizes JS lockfiles | Broaden `_compute_dep_health()` in `engines/dependency.py` (Bug #9) |
| Security engine | README content not scanned | Merge README into `engine_enriched['fileContents']` in `analyzer.py` (Bug #10) |
| Caching | `/api/compare` re-analyzes even when fresh reports exist | Check `_freshness` before re-fetching in `routes.py` (Bug #11) |
| API surface | Documented-but-missing `/api/engines` endpoints | Implement using `list_engines()`/`get_engine()` (Bug #6, recipe mirrors Â§10 above) |
| Docs | References to non-existent `workers/train.py`, `workers/worker.py`, `workers/evaluate_edges.py` | Prune or implement (Bug #7) |

Process reminders for any of these:

1. Read the corresponding section in `AGENTS.md` first - each item documents root cause *and* proposed fix.
2. Add a failing test that reproduces the bug before fixing it.
3. One bug per PR keeps reviews fast and revertible.

---

*Related pages: [Home](Home) Â· [Configuration](Configuration) Â· [API](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/docs/API.md) Â· [Engines](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/docs/ENGINES.md) Â· [Scoring](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/docs/SCORING.md)*
