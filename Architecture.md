# Architecture

This page is the complete technical map of the **AI GitHub Repository Analyzer**: every
layer, module, data flow, and design decision —” from the HTTP request that hits the API
to the JSON report persisted on disk.

---

## Table of Contents

1. [System Overview](#system-overview)
2. [Design Principles](#design-principles)
3. [Backend Architecture](#backend-architecture)
4. [Data Flow](#data-flow)
5. [Engine Architecture](#engine-architecture)
6. [AI/ML Pipeline](#aiml-pipeline)
7. [Score Assembly](#score-assembly)
8. [Frontend Architecture](#frontend-architecture)
9. [Storage Architecture](#storage-architecture)
10. [Security Architecture](#security-architecture)
11. [Module Deep-Dives](#module-deep-dives)
12. [Extension Points](#extension-points)

---

## System Overview

The system is a **single-process FastAPI application** with a framework-free frontend.
One command starts everything:

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 3000
```

There are three cooperating subsystems:

1. **Web tier** —” FastAPI app (`backend/main.py`) exposing REST endpoints, static files,
   and cross-cutting middleware (CORS, rate limiting, security headers).
2. **Analysis core** —” the orchestrator (`services/analyzer.py`) which fetches repository
   data from GitHub, runs the intelligence layer (`models/*`), and executes four
   registered engines (`engines/*`).
3. **Persistence** —” plain JSON report files under `data/results/`, a small SQLite
   database for users/auth, and Q-table checkpoints under `data/checkpoints/`.

### Context diagram

```mermaid
flowchart LR
    User["User<br>browser or CLI"]
    App["Analyzer app<br>FastAPI :3000"]
    GH["GitHub REST API"]
    FS["Local filesystem<br>JSON reports, SQLite, checkpoints"]

    User -->|"POST /api/analyze"| App
    User -->|"GET reports, search, auth"| App
    App -->|"metadata, tree,<br>readme, commits"| GH
    GH -->|"JSON responses"| App
    App -->|"reports, users,<br>Q-tables"| FS
```

**Boundary rule:** nothing outside the process is required. GitHub is the only external
dependency, and even that degrades gracefully —” cached reports and neutral scores keep
the system usable when rate limits or network failures strike.

---

## Design Principles

| Principle | How it shows up in code |
|-----------|--------------------------|
| Determinism | All scoring is threshold/rule-based (`quality_scorer.py`, engines). Same input snapshot →’ same output. |
| Local-first | Default provider `localai` runs in-process; no API keys needed to start. |
| Fault isolation | Engines run inside per-engine try/except in `run_all()`; pipeline components are wrapped by the self-healing layer. |
| Graceful degradation | Missing data yields neutral scores (e.g., Git Intelligence returns 50 with no commit data), never exceptions. |
| Transparency | Every dimension ships a human-readable `reason` string in `qualityScores.breakdown`. |
| Zero-config startup | `config.py` creates all data directories at import time; `.env` entirely optional. |
| No heavy dependencies | Pure-Python NLP (TextRank), stdlib SQLite, dependency-free Q-learning. |

---

## Backend Architecture

### Layered view

```mermaid
flowchart TB
    subgraph L1["Presentation layer"]
        FE["frontend/index.html<br>vanilla JS single page"]
        STATIC["StaticFiles mount /static"]
    end

    subgraph L2["Application layer - main.py"]
        MW["Middleware chain:<br>slowapi limiter, CORS, security headers"]
        RT["Routers:<br>routes, auth_routes, user_routes"]
        EH["Exception handlers:<br>HTTPException passthrough, global 500"]
    end

    subgraph L3["Service layer"]
        ANA["services/analyzer.py<br>orchestration + persistence"]
        GHC["services/github.py<br>cache, retry, backup token"]
    end

    subgraph L4["Intelligence layer - models"]
        LAI["local_ai.py provider"]
        MODS["summarizer, technologies,<br>smell_detector, advanced_signals,<br>deep_readme, md_compiler"]
        QS["quality_scorer.py"]
        RL["reinforcement.py"]
        SHL["self_healing.py"]
    end

    subgraph L5["Engine layer"]
        REG["engines/__init__.py<br>base class + registry"]
        ENG["architecture, security,<br>git_intelligence, dependency"]
    end

    subgraph L6["Data layer"]
        RES[("data/results/*.json")]
        DBX[("SQLite database")]
        CKPT2[("data/checkpoints/*.json")]
        LOGS[("data/logs")]
    end

    FE --> L2
    STATIC --> L2
    MW --> RT
    RT --> ANA
    ANA --> GHC
    ANA --> LAI
    ANA --> REG
    REG --> ENG
    LAI --> MODS
    LAI --> QS
    LAI --> RL
    LAI --> SHL
    ANA --> RES
    RL --> CKPT2
    SHL --> LOGS
```

### `main.py` —” application entry point

`backend/main.py` (~120 lines) wires everything together:

| Concern | Implementation |
|---------|----------------|
| Lifespan | `@asynccontextmanager` lifespan calls `init_db()` on startup (creates SQLite tables); logs shutdown on exit |
| Rate limiting | `slowapi.Limiter` keyed on remote IP; a custom `RateLimitExceeded` handler returns clean JSON `429` instead of an HTML error page |
| CORS | `CORSMiddleware` restricted to `CORS_ORIGINS` from config (default `localhost:3000`); explicit allow-list of methods (`GET`, `POST`, `PATCH`, `DELETE`, `OPTIONS`) and headers (`Authorization`, `Content-Type`) |
| Security headers | HTTP middleware adds `X-Content-Type-Options`, `X-Frame-Options: DENY`, `X-XSS-Protection`, `Referrer-Policy`, and a strict `Content-Security-Policy` to **every** response |
| Error handling | Global exception handler passes `HTTPException` details through verbatim but masks all other failures as generic `500 {"detail": "Internal server error"}` —” full stacks go to logs only |
| Routers | `/api` →’ `routes.py`, `/api/auth` →’ `auth_routes.py`, `/api` →’ `user_routes.py` |
| Health | `GET /health` pings SQLite (`SELECT 1`) and reports `ok` or `degraded` with version info |
| Static | `/` serves `frontend/index.html`, `/static` mounts the whole `frontend/` directory, `/favicon.ico` returns the icon or `204` |

**Middleware order matters:** requests pass through slowapi →’ CORS →’ security headers →’
router. Responses pick up security headers on the way out regardless of route outcome,
including errors.

### `config.py` —” configuration surface

A tiny import-time module that resolves all environment-dependent behavior once:

```python
BASE_DIR       = repo root
DATA_DIR       = BASE_DIR / 'data'
RESULTS_DIR    = data/results      # analysis reports (JSON)
CHECKPOINT_DIR = data/checkpoints  # RL Q-tables
TRAINING_DIR   = data/training     # training datasets
LOGS_DIR       = data/logs         # self-healing error log
```

Environment variables read here: `GITHUB_TOKEN`, `OPENAI_API_KEY`, `GEMINI_API_KEY`,
`GROQ_API_KEY`, `AI_PROVIDER` (default `localai`), `CORS_ORIGINS` (comma-separated),
and `LOG_LEVEL`. All four data directories are **created at import time**, so first run
never fails on missing folders. Logging is configured globally here too.

### API layer

| Router | Prefix | Endpoints |
|--------|--------|-----------|
| `routes.py` | `/api` | `POST /analyze`, `POST /compare`, `POST /report/refresh`, `GET /report/{repo_id}`, `GET /reports`, `GET /search`, `GET /stats`, `POST /train/feedback`, `GET /train/stats`, `POST /train/trigger` |
| `auth_routes.py` | `/api/auth` | register, login, token refresh, saved-repo CRUD |
| `user_routes.py` | `/api` | profile and preference endpoints |

Request bodies are validated with inline Pydantic models (`AnalyzeRequest`,
`FeedbackRequest`, `TrainRequest`). Responses are plain dicts —” deliberately untyped so
the report structure can evolve without breaking clients mid-flight.

---

## Data Flow

### Request lifecycle for `POST /api/analyze`

```mermaid
sequenceDiagram
    participant C as Client
    participant R as routes.py
    participant G as github.py
    participant A as analyzer.py
    participant AI as LocalAIProvider
    participant E as Engines
    participant S as Storage

    C->>R: POST /api/analyze {url}
    R->>G: fetch_repo_info url
    G->>G: check cache / rate limit
    G->>G: GET repo, languages, tree, readme, contributors
    G-->>A: repo dict
    A->>A: outlier checks, README truncation 20KB
    A->>AI: analyze ai_input
    AI->>AI: summary, techStack, smells,<br>qualityScores via self-healing wrapper
    AI-->>A: ai_result
    A->>A: complexity, docsQuality, health,<br>advanced signals
    A->>E: run_all engine_enriched
    E-->>A: per-engine score + findings
    A->>A: composite overall formula
    A->>S: save data/results/owner-repo.json
    A-->>R: report dict
    R-->>C: 200 JSON report
```

### The five pipeline stages

```mermaid
flowchart LR
    subgraph FETCH["1. Fetch"]
        F1["Parse owner/repo from URL"]
        F2["Parallel GitHub calls<br>metadata, languages, tree,<br>readme, contributors"]
        F3["Cache write + retry<br>with backup token"]
    end

    subgraph PREPARE["2. Prepare"]
        P1["Outlier detection:<br>10k+ files, empty repo, huge README"]
        P2["Truncate README to 20KB<br>for AI input"]
        P3["Count FIXME/TODO in README"]
    end

    subgraph ANALYZE["3. Analyze"]
        A1["LocalAIProvider.analyze<br>9 components with healing"]
        A2["_compute_complexity"]
        A3["_compute_docs_quality"]
        A4["_compute_health"]
        A5["advanced_signals x13"]
    end

    subgraph SCORE["4. Score"]
        S1["code_composite<br>0.35 code + 0.25 complexity<br>+ 0.20 health + 0.20 maintainability"]
        S2["corrected_overall<br>readme x rw + composite x cw"]
        S3["engine_composite<br>arch .30 + sec .25 + git .20 + dep .25"]
        S4["final = corrected x 0.70<br>+ engine x 0.30"]
    end

    subgraph SAVE["5. Persist"]
        V1["data/results/owner-repo.json"]
        V2["_freshness metadata attached on load"]
    end

    FETCH --> PREPARE --> ANALYZE --> SCORE --> SAVE
```

Stage details:

- **Fetch** —” `fetch_repo_info()` makes 5+ GitHub API calls (repo metadata, languages,
  git tree with `recursive=1`, readme, contributors). Responses are cached; a backup
  token takes over when the primary is rate-limited.
- **Prepare** —” the orchestrator guards against pathological inputs before any scoring:
  repos over 10,000 files and READMEs over 50KB raise `outlierAlerts`; the README sent
  to the AI layer is capped at 20KB with a visible truncation marker.
- **Analyze** —” the intelligence layer runs nine components; four metric computers run
  directly in the orchestrator (`_compute_complexity`, `_compute_docs_quality`,
  `_compute_health`, advanced signals).
- **Score** —” three weighted composites merge into `final_overall` (formulas in
  [Score Assembly](#score-assembly)).
- **Persist** —” the full report is written to `data/results/{owner}-{repo}.json`;
  subsequent loads attach `_freshness` metadata computed by the self-healing layer.

---

## Engine Architecture

### The engine contract

All engines derive from a minimal base class in `backend/engines/__init__.py`:

```python
class Engine:
    name: str = ''
    description: str = ''
    version: str = '1.0.0'

    def analyze(self, repo: dict) -> dict:
        raise NotImplementedError

    def score(self, repo: dict) -> dict:
        result = self.analyze(repo)
        return {
            'engine': self.name,
            'score': result.get('score', 0),
            'maxScore': result.get('maxScore', 100),
            'findings': result.get('findings', []),
            'details': result.get('details', {}),
        }
```

`analyze()` does the work; `score()` normalizes the output into the wire format every
consumer can rely on.

### Registry and execution

```python
_registry: dict[str, Engine] = {}

def register(engine): ...      # _registry[engine.name] = engine
def get_engine(name): ...      # lookup or None
def list_engines(): ...        # registered names
def run_all(repo): ...         # score every engine with error isolation
```

The four engines are imported at the bottom of `engines/__init__.py`, which triggers
their module-level `register(...)` calls. `run_all()` wraps **each** engine in its own
try/except —” a failing engine contributes `{score: 0, findings: [error]}` instead of
breaking the report. This is the fault-isolation backbone of the scoring pipeline.

```mermaid
classDiagram
    class Engine {
        <<abstract>>
        +str name
        +str description
        +str version
        +analyze(repo) dict
        +score(repo) dict
    }
    class ArchitectureEngine {
        +detects standard dirs
        +detects MVC and layered patterns
    }
    class SecurityEngine {
        +scans fileContents for secrets
        +flags unsafe patterns
    }
    class GitIntelligenceEngine {
        +commit stats and bus factor
        +conventional commit ratio
    }
    class DependencyEngine {
        +ecosystem detection
        +lockfile health
    }
    Engine <|-- ArchitectureEngine
    Engine <|-- SecurityEngine
    Engine <|-- GitIntelligenceEngine
    Engine <|-- DependencyEngine
    class Registry {
        +register engine
        +get_engine name
        +list_engines
        +run_all repo
    }
    Registry o-- Engine : holds instances
```

### Input adaptation (`engine_enriched`)

Engines consume a normalized view built by `analyzer.py` before `run_all()`:

| Key | Transformation |
|-----|----------------|
| `fileTree` | list-of-nodes converted to nested dict via `_nodes_to_dict()` |
| `fileContents` | dependency manifest contents **plus** README text (so SecurityEngine scans README examples too) |
| `dependencyFiles` | dict reduced to a list of filenames |
| `licenses` | repo license wrapped as `{'repo': ...}` |
| `commits`, `branches` | passed through untouched |

`flatten_tree()` in the same package accepts **both** dict and list tree formats, so
utilities never crash on representation mismatches.

### Engine deep-dives

#### ArchitectureEngine

- Counts standard directories found (`src`, `tests`, `docs`, `scripts`, `examples`, `ci`)
  out of 6 expected.
- Detects named patterns (e.g., MVC-style separation) from directory signatures.
- Scores organization hygiene; details include `organization.standardDirsFound` and the
  detected `architectures` list surfaced in the report breakdown reason strings.

#### SecurityEngine

- Iterates over `repo['fileContents']` (dependency manifests + README).
- Runs secret detection per file (hardcoded credentials, API-key shapes).
- Flags unsafe usage patterns; totals surface as `details.secretsFound` and
  `details.unsafePatternsFound`.
- Findings carry file + line context so fixes are actionable.

#### GitIntelligenceEngine

- Parses commit objects into `_parse_commit_data()`: total commits, unique authors,
  top-author share, distribution-based bus factor, commit frequency, conventional-commit
  ratio, short-message ratio.
- Reports branch count and default branch from the `branches` input.
- Returns a neutral score of 50 ("No commit data available") when the commits list is
  empty —” degradation, not failure. The GitHub client is expected to supply up to ~200
  recent commits plus branch metadata to make this dimension meaningful.

#### DependencyEngine

- `_detect_ecosystems()` matches filenames against `ECOSYSTEM_PATTERNS` (npm, pip,
  poetry, cargo, go, gem, composer, nuget, —) using suffix matching.
- `_compute_dep_health()` checks lockfile presence, dependency counts, and manifest
  completeness across ecosystems.
- Details expose `totalDependencies` and `ecosystemCount` used in report reasons.

---

## AI/ML Pipeline

### LocalAIProvider —” the in-process "model"

`backend/models/local_ai.py` defines `LocalAIProvider`, the default AI provider. It is a
**deterministic orchestrator** of nine specialized components, each wrapped by the
self-healing layer:

```mermaid
flowchart TB
    IN["ai_input<br>readme, languages, fileTree,<br>dependencyFiles, topics, stats"]

    subgraph HEAL["self-healing wrapper _run_with_healing"]
        H1["circuit check"]
        H2["execute component"]
        H3["validate output"]
        H4["heal or retry"]
    end

    subgraph COMPONENTS["Nine components"]
        C1["generate_summary<br>TextRank extractive"]
        C2["detect_technologies<br>147+ patterns"]
        C3["analyze_architecture<br>tree signature analysis"]
        C4["detect_code_smells<br>rule checks"]
        C5["_generate_suggestions<br>prioritized fixes"]
        C6["onboarding guide generation"]
        C7["_score_quality<br>weighted scoring + RL"]
        C8["analyze_readme_deep<br>20-level section quality"]
        C9["compile_markdown<br>sanitized HTML"]
    end

    RLX["ReinforcementLearner<br>post-score update"]

    OUT["ai_result dict:<br>summary, techStack, architecture,<br>codeSmells, suggestions,<br>onboardingGuide, qualityScores,<br>deepReadme, compiledReadme"]

    IN --> HEAL
    HEAL --> C1 & C2 & C3 & C4 & C5 & C6 & C7 & C8 & C9
    C7 --> RLX
    C1 & C2 & C3 & C4 & C5 & C6 & C7 & C8 & C9 --> OUT
```

Key behaviors:

- READMEs above 100KB are truncated with an explicit `<!-- TRUNCATED -->` marker before
  any component sees them.
- Every component call goes through `_run_with_healing(component, fn)`:
  1. If the circuit for that component is tripped, return the registered **default**.
  2. Execute; validate against the adapted strategy.
  3. On invalid output: record failure →’ heal →’ optionally retry once; keep whichever
     result validates (or has higher confidence).
  4. Successful validation resets the circuit.
- After scoring, the reinforcement learner observes the outcome and updates its Q-table
  (when `use_rl=True`, the default).

### Quality scorer

`quality_scorer.py` computes five dimension scores from heuristic evidence and blends
them with configurable weights:

| Dimension | Evidence used |
|-----------|---------------|
| Code Quality | language diversity, file counts, smells detected |
| Documentation | README score, section coverage, docs signals |
| Maintainability | complexity metrics, nesting depth, test presence |
| Community | stars, forks, contributors, activity |
| Security | engine scan results, secret findings |

The weighted total is exposed through `compute_quality_scores()`; a companion
`compute_reward()` converts score coherence into an RL reward signal.

### Reinforcement learning loop

```mermaid
flowchart LR
    S["State<br>quantize_state repo features"] --> A["Action<br>select strategy variant<br>epsilon-greedy"]
    A --> E["Environment<br>scoring pipeline runs"]
    E --> R["Reward<br>compute_reward from<br>score coherence"]
    R --> U["Update Q-table<br>Q s,a += alpha r + gamma max - Q"]
    U --> P[("Checkpoint<br>data/checkpoints")]
    P --> S
```

- States are discrete buckets over size / documentation richness / activity so the
  Q-table stays small.
- The learner is a process-wide singleton (`reinforcement_learner`) shared by the
  provider and training scripts.
- `workers/compact_train.py` replays stored reports offline to pre-train the table.
- Disabling RL (`use_rl=False`) leaves fixed weights untouched —” full determinism mode.

### Self-healing layer

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Validate: run component
    Validate --> Closed: output valid
    Validate --> Healing: invalid
    Healing --> Retry: heal applied
    Retry --> Closed: retry valid or better confidence
    Retry --> FailureCount: still invalid
    FailureCount --> Closed: below threshold
    FailureCount --> Open: threshold exceeded
    Open --> SafeDefault: serve safe default
    Open --> HalfOpen: cooldown elapsed
    HalfOpen --> Closed: probe succeeds
    HalfOpen --> Open: probe fails
```

Responsibilities beyond the per-component wrapper:

- `validate_freshness(report)` marks reports older than 7 days as stale and attaches
  `_freshness` metadata on load.
- `log_error()` appends structured entries to `data/logs/`.
- `record_adaptation()` keeps a history of healing decisions for inspection.

### Supporting intelligence modules

| Module | Role |
|--------|------|
| `summarizer.py` | Pure-Python TextRank: sentence graph, PageRank-style ranking, top-k extractive summary |
| `text_analyzer.py` | Keyword extraction, stopword handling shared by summarizer and suggestions |
| `technologies.py` + `knowledge.py` | Pattern database (147+ signatures) mapped over languages, manifests, file names to produce categorized tech stack |
| `smell_detector.py` | Rule-based smells (including `SecretDetector` patterns like hardcoded passwords and AWS keys) |
| `readme_processor.py` | Cleans raw README (code fences stripped for analysis), extracts description and structure |
| `deep_readme.py` | 20-level per-section quality analysis of the README |
| `md_compiler.py` | Compiles Markdown to sanitized HTML for display (`compiledReadme`) |
| `advanced_signals.py` | 13 higher-order signals computed by the orchestrator (see below) |

The orchestrator computes these advanced signals per analysis: personality,
completeness, onboarding difficulty, abandonment risk, config complexity, doc coverage,
contributor friendliness, security maturity, deployment readiness, learning value,
README/code consistency, tech debt indicators, and maintainability index.

---

## Score Assembly

The final `overall` score merges three composites inside `analyze_repository()`:

```python
# 1. Code-side composite (AI scores + orchestrator metrics)
code_composite = round(
    qualityScores.codeQuality   * 0.35 +
    complexity.overall          * 0.25 +
    health.overall              * 0.20 +
    qualityScores.maintainability * 0.20
)

# 2. Personality-corrected overall (README vs code weighting)
corrected_overall = round(docsQuality.readmeScore * w.rw + code_composite * w.cw)

# 3. Engine composite
engine_composite = round(
    architecture_score      * 0.30 +
    security_score          * 0.25 +
    git_intelligence_score  * 0.20 +
    dependency_score        * 0.25
)

# 4. Final blend
final_overall = round(corrected_overall * 0.70 + engine_composite * 0.30)
```

### Personality weights (`w`)

| Personality | README weight (`rw`) | Code weight (`cw`) |
|-------------|----------------------|--------------------|
| Documentation Repository | 0.70 | 0.30 |
| Educational Resource | 0.70 | 0.30 |
| Research Project | 0.50 | 0.50 |
| Dataset Repository | 0.60 | 0.40 |
| Library | 0.35 | 0.65 |
| Open Source Framework | 0.35 | 0.65 |
| *(default)* | 0.25 | 0.75 |

This is the single place repo-type weighting is applied to the final number —” a docs
site is judged mostly on its writing; a library mostly on its code.

### Report schema (top level)

| Field | Contents |
|-------|----------|
| `id`, `repoUrl`, `repoName`, `owner`, `topics` | Identity and metadata |
| `summary`, `processedReadme`, `deepReadme`, `compiledReadme` | Narrative outputs |
| `techStack`, `architecture` | Detected stack and pattern description |
| `complexity` | File/line counts, nesting depth, language breakdown, test coverage estimate, tech debt counters |
| `docsQuality` | README score, 10-section coverage, suggestions, readme levels |
| `health` | Stars/forks/issues, bus factor, CI/test/Dockerfile presence, activity |
| `codeSmells`, `suggestions`, `onboardingGuide` | Actionable findings |
| `qualityScores` | All 9 dimensions + `breakdown` with reason strings per dimension |
| `advancedSignals` | The 13 higher-order signals |
| `fileTree`, `engineResults` | Raw tree and per-engine outputs |
| `generatedAt`, `status`, `analysisSource`, `outlierAlerts` | Provenance |

---

## Frontend Architecture

A single `frontend/index.html` with inline CSS/JS —” **no framework, no build step**:

- One page, tab-based navigation (Analyze, Compare, Reports, Search, Auth).
- Fetches against `/api/*`; renders report JSON into cards, tables, and a file-tree view.
- Served by FastAPI itself: `/` returns `index.html`, `/static` serves assets.
- CSP allows only self-hosted scripts/styles plus inline (the app's own), images from
  self/data/https, fonts from self/data —” no third-party JS ever loads.

```mermaid
flowchart LR
    TABS["Tab system<br>Analyze - Compare - Reports - Search - Auth"] --> APIJS["fetch layer<br>/api endpoints"]
    APIJS --> RENDER["Renderers<br>scores, tree, smells, suggestions"]
    RENDER --> STATE["Local state<br>current report, history"]
```

---

## Storage Architecture

```mermaid
flowchart TB
    DATA["data/"]

    DATA --> RES["results/<br>owner-repo.json reports"]
    DATA --> CK["checkpoints/<br>RL Q-tables"]
    DATA --> TR["training/<br>training datasets"]
    DATA --> LG["logs/<br>self-healing error log"]

    DB[("SQLite<br>backend.db")]

    RES --> R1["Written by _save_report on every analysis"]
    RES --> R2["Read by load_report / list_reports / search_reports"]
    CK --> K1["Written periodically by ReinforcementLearner"]
    DB --> D1["users, saved repos, feedback"]
    LG --> L1["stale-report and healing events"]
```

- **JSON reports** are the source of truth for analysis output. Filenames are
  `{owner}-{repo}.json` (lowercased, slash replaced). Loads attach `_freshness`;
  `load_report()` also does prefix matching as a fallback for near-miss IDs.
- **SQLite** (stdlib driver) holds auth/profile data. `init_db()` runs at startup via
  the lifespan hook; `/health` verifies connectivity.
- **Checkpoints** make RL state survive restarts; training scripts read/write the same
  format.
- Staleness threshold: **7 days** (`STALE_THRESHOLD_DAYS`), surfaced as `isStale` in
  list/search results and `_freshness.stale` on direct loads.

---

## Security Architecture

Defense-in-depth across five layers:

| Layer | Mechanism |
|-------|-----------|
| Transport headers | Every response carries CSP, `X-Frame-Options: DENY`, `nosniff`, XSS protection, strict referrer policy |
| Rate limiting | slowapi per-IP limiter; JSON 429 responses |
| CORS | Explicit origin allow-list from env; credentials enabled but origins locked down |
| Auth | JWT bearer tokens (`auth.py`); register/login flows; secrets auto-generated in dev, `JWT_SECRET` required in production |
| Input hygiene | Pydantic request validation; GitHub URLs parsed server-side; README compiled through the sanitizer in `md_compiler.py` before display |

**Token handling:** `GITHUB_TOKEN` and `GITHUB_TOKEN_BACKUP` live only in `.env`
(gitignored). The client sends them solely to `api.github.com`. No token material is
ever echoed into reports or logs. Rotate any token that has ever been committed to
history.

**CSP in detail:** `default-src 'self'; script-src 'self' 'unsafe-inline';
style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:`.
The inline allowances exist because the frontend ships as one HTML file with embedded
CSS/JS; everything still originates from the same host.

```mermaid
flowchart LR
    REQ["Incoming request"] --> RL["slowapi limiter<br>per IP"]
    RL -->|over limit| R429["429 JSON"]
    RL --> CORS["CORS check"]
    CORS -->|disallowed| BLOCK["blocked by browser"]
    CORS --> AUTHN["JWT verify<br>auth + user routes"]
    AUTHN -->|invalid| R401["401"]
    AUTHN --> HANDLER["Route handler"]
    HANDLER --> VAL["Pydantic validation"]
    VAL -->|invalid| R422["422"]
    VAL --> OK["200 response + security headers"]
```

---

## Module Deep-Dives

Quick index of every backend module and its responsibility:

| Module | Responsibility |
|--------|----------------|
| `main.py` | App factory behavior: middleware, routers, health, static serving |
| `config.py` | Env parsing, path constants, directory creation, logging setup |
| `api/routes.py` | Core REST surface; calls analyzer services; training endpoints bridge to RL |
| `api/auth_routes.py` | Registration, login, JWT issuance, saved-repo persistence |
| `api/user_routes.py` | Profile/preferences endpoints |
| `services/github.py` | Async GitHub client: caching, retries, backup-token failover |
| `services/analyzer.py` | Orchestration: prepare →’ AI →’ metrics →’ engines →’ composite →’ save/load/search |
| `engines/__init__.py` | Engine base class, registry, `run_all`, polymorphic `flatten_tree` |
| `models/local_ai.py` | Provider facade over nine components; healing wrapper; RL trigger |
| `models/quality_scorer.py` | Weighted dimension scoring; reward computation |
| `models/reinforcement.py` | Q-learning agent, state quantization, checkpoints |
| `models/self_healing.py` | Validation strategies, healing, retries, circuit breakers, freshness |
| `models/summarizer.py` | TextRank summarization |
| `models/text_analyzer.py` | Keywords, stopwords, text utilities |
| `models/technologies.py` / `knowledge.py` | Tech detection over 147+ patterns |
| `models/smell_detector.py` | Rule-based code smells incl. secret patterns |
| `models/readme_processor.py` | README cleaning/extraction |
| `models/deep_readme.py` | 20-level section quality analysis |
| `models/md_compiler.py` | Markdown →’ sanitized HTML |
| `models/onboarding.py` | Generated getting-started guide |
| `models/advanced_signals.py` | 13 higher-order signals |
| `models/database.py` | SQLite schema/init/access helpers |
| `models/auth.py` | JWT encode/verify helpers |

---

## Extension Points

1. **New engine** —” subclass `Engine`, set `name/description/version`, implement
   `analyze()`, call `register(...)`, import the module at the bottom of
   `engines/__init__.py`. It immediately joins `run_all()`. Wire its score into the
   engine composite in `analyzer.py` if it should affect `overall`.
2. **New scoring dimension** —” add evidence collection in `quality_scorer.py` or an
   engine, then extend `qualityScores` assembly in the orchestrator.
3. **New tech patterns** —” append signatures to `models/knowledge.py`.
4. **New AI provider** —” implement the provider interface used by `routes.py`
   (see Gemini/Groq/OpenAI wiring) and register behind `AI_PROVIDER`.
5. **Training data** —” drop datasets under `data/training/` and extend
   `workers/compact_train.py`.

See [Extending](Extending) for step-by-step guides.

---

## Performance Characteristics

| Phase | Dominant cost | Mitigation |
|-------|---------------|------------|
| GitHub fetch | 5+ network calls per analysis | Response cache; backup token; stale-cache fallback |
| AI pipeline | CPU-bound regex/graph work (<100ms typical for localai) | In-process; no network; circuit breakers skip broken components |
| Engines | Tree walks over up to 10k files | Single normalized pass per engine; dict-format trees |
| Persistence | One JSON write (~100KB—“1MB) | Flat files; no indexing needed at this scale |
| Search/listing | Full scan of result files | Acceptable for hundreds of reports; mtime-sorted paging |

Typical end-to-end analysis lands well under the 30-second promise; cached or local-only
paths finish in milliseconds.

---

> **Next steps:** [Home](Home) · [Scoring](Scoring) · [API-Reference](API-Reference) · [Development-Guide](Development-Guide) · [Extending](Extending)
>
> [Configuration](Configuration) · [FAQ](FAQ) · [Roadmap](Roadmap) · [Policies](Policies) · [Contributing](Contributing)
