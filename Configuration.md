# Configuration Guide

This page documents **every** configuration surface of the AI GitHub Repository Analyzer: environment variables, API tokens, rate limits, scoring parameters, plugin configuration, Python project metadata (`pyproject.toml`), linting/testing tooling, and the pre-commit pipeline. After reading it you should be able to configure the project for local development, CI, or production without touching the source code.

---

## Contents

1. [How Configuration Is Loaded](#1-how-configuration-is-loaded)
2. [Environment Variables Reference](#2-environment-variables-reference)
3. [Getting a GitHub Token](#3-getting-a-github-token)
4. [Rate Limit Management](#4-rate-limit-management)
5. [Directory Structure](#5-directory-structure)
6. [Scoring Parameters](#6-scoring-parameters)
7. [OpenCode Plugins](#7-opencode-plugins)
8. [Python Project Configuration (`pyproject.toml`)](#8-python-project-configuration-pyprojecttoml)
9. [Testing and Linting Configuration](#9-testing-and-linting-configuration)
10. [Pre-commit Hooks](#10-pre-commit-hooks)
11. [Security Best Practices](#11-security-best-practices)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. How Configuration Is Loaded

All runtime configuration lives in one module: `backend/config.py`. It is imported (directly or transitively) by virtually every other module, so its side effects run exactly once per process:

1. Resolve the project root (`BASE_DIR`) as the parent directory of the `backend/` package.
2. Load `.env` from the project root via `python-dotenv` (`load_dotenv(BASE_DIR / '.env')`). Values already present in the real environment are **not** overwritten.
3. Read each setting with `os.environ.get(...)` and apply defaults.
4. Create the four data directories under `data/` if they do not exist.
5. Configure root logging once, using the `LOG_LEVEL` environment variable.

```mermaid
flowchart TD
    A[Process start] --> B["import backend.config"]
    B --> C{"BASE_DIR/.env<br>exists?"}
    C -- "yes" --> D["load_dotenv() merges<br>.env into os.environ"]
    C -- "no" --> E[Skip dotenv]
    D --> F["Read env vars:<br>GITHUB_TOKEN, AI keys,<br>AI_PROVIDER, CORS_ORIGINS,<br>LOG_LEVEL, JWT_SECRET"]
    E --> F
    F --> G{"data/results,<br>data/checkpoints,<br>data/training,<br>data/logs exist?"}
    G -- "no" --> H[mkdir -p all four]
    G -- "yes" --> I[continue]
    H --> I
    I --> J["logging.basicConfig(LOG_LEVEL)<br>format: asctime LEVEL name message"]
    J --> K["FastAPI lifespan calls init_db()<br>(SQLite in data/)"]
    K --> L[App ready]

    style A fill:#e8f0fe
    style L fill:#e6f4ea
```

Key properties of this design:

| Property | Consequence |
|---|---|
| `.env` is read at import time | Changing an env var requires a process restart; there is no hot reload. |
| Real environment wins | If you export `GITHUB_TOKEN` in your shell *and* define it in `.env`, the shell value is used. |
| Directories are auto-created | You never need to create `data/` manually; deleting it is safe (reports/checkpoints are recreated empty). |
| Logging is global | The first module that imports anything from `backend` configures logging for the whole process. |

---

## 2. Environment Variables Reference

Copy `.env.example` to `.env` and fill in values:

```bash
cp .env.example .env
```

### 2.1 Core variables

| Variable | Required | Default | Used by | Description |
|---|---|---|---|---|
| `GITHUB_TOKEN` | No (strongly recommended) | `''` | `backend/services/github.py`, `backend/services/user_github.py` | GitHub personal access token. Raises the REST API quota from 60 to 5,000 requests/hour. Without it, analyses are heavily rate limited and user-profile features fail sooner. |
| `OPENAI_API_KEY` | No | `''` | AI provider layer | Enables the OpenAI provider when `AI_PROVIDER=openai`. Never required â€” the default `localai` provider works fully offline. |
| `GEMINI_API_KEY` | No | `''` | AI provider layer | Enables the Google Gemini provider when `AI_PROVIDER=gemini`. |
| `GROQ_API_KEY` | No | `''` | AI provider layer | Enables the Groq provider when `AI_PROVIDER=groq`. |
| `AI_PROVIDER` | No | `localai` | Provider selection in the models layer | One of `localai`, `openai`, `gemini`, `groq`. `localai` is a deterministic heuristic engine that needs no network access and no key. |
| `CORS_ORIGINS` | No | `http://localhost:3000,http://127.0.0.1:3000` | `backend/main.py` | Comma-separated allow-list passed verbatim to FastAPI's `CORSMiddleware`. Only these origins may call the API from a browser. |
| `JWT_SECRET` | Yes for production | random ephemeral key | `backend/models/auth.py` | HS256 signing secret for login/session JWTs. See Â§11 for why the default fallback must not be used in production. |
| `LOG_LEVEL` | No | `INFO` | `backend/config.py` | Root logger level. Accepts `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` (case-insensitive). |

### 2.2 Example `.env`

```ini
# --- GitHub ---
# Personal access token (classic or fine-grained). Raises rate limit 60 -> 5000 req/h.
GITHUB_TOKEN=github_pat_xxxxxxxxxxxxxxxxxxxxxxxx

# --- AI providers (optional; localai needs nothing) ---
AI_PROVIDER=localai
# OPENAI_API_KEY=
# GEMINI_API_KEY=
# GROQ_API_KEY=

# --- Web server ---
# Comma-separated list of allowed browser origins.
CORS_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,https://analyzer.example.com

# --- Auth ---
# Generate with: python -c "import secrets; print(secrets.token_hex(32))"
JWT_SECRET=9f2c1b7e64d84a0fbb3c9d17a55e00c4f8d2b91a6c7e483f90abdcfe51237f60

# --- Logging ---
LOG_LEVEL=INFO
```

### 2.3 Precedence rules

```
shell environment  >  .env file  >  hardcoded default in backend/config.py
```

Notes:

* `CORS_ORIGINS` is split on `,` and stripped; empty entries are dropped. An entirely empty/unset value falls back to the two localhost origins.
* `LOG_LEVEL` is upper-cased before being applied, so `log_level=debug` also works.
* `JWT_SECRET` behaves differently from everything else: if it is unset, `auth.py` generates a **random** key at startup and logs a warning. Tokens remain valid until restart but are invalidated afterwards (sessions do not survive restarts).

### 2.4 Verifying your configuration

```bash
# 1. Check that the app boots and picks up your .env
uvicorn backend.main:app --reload

# 2. Health endpoint shows database status and version
curl http://localhost:8000/health
# {"status":"ok","version":"2.0.0","database":"ok"}

# 3. Confirm your token works against the GitHub API
curl -H "Authorization: Bearer $GITHUB_TOKEN" https://api.github.com/rate_limit
```

If `/health` reports `"database":"error"`, check that the `data/` directory is writable by the server process (see [Troubleshooting](#12-troubleshooting)).

---

## 3. Getting a GitHub Token

The analyzer talks to the public GitHub REST API v3. Unauthenticated clients get **60 requests/hour**; authenticated clients get **5,000/hour**. A single repository analysis performs several API calls (repo metadata, languages, file tree, README, contributors, dependency manifests), so even light use benefits enormously from a token.

### Step by step (fine-grained token â€” recommended)

1. Sign in to GitHub and open **Settings â†’ Developer settings**:
   `https://github.com/settings/tokens`
2. Click **Generate new token â†’ Generate new token (fine-grained)**.
3. Set a **token name**, e.g. `repo-analyzer-local`.
4. Set an **expiration** â€” 30â€“90 days is a sensible balance; calendar reminders help.
5. Under **Repository access**, choose **Public repositories (read-only)**. This is sufficient because the analyzer only ever reads public data.
   * If you also want to analyze private repos you own, choose *All repositories* or select specific repos, and enable the **Contents** and **Metadata** permissions with read-only access.
6. Click **Generate token**.
7. Copy the token immediately (`github_pat_...`). It will never be shown again.
8. Paste it into your local `.env`:
   ```ini
   GITHUB_TOKEN=github_pat_xxxxxxxxxxxxxxxxxxxx
   ```
9. Restart the backend so `config.py` re-reads the environment.

### Step by step (classic token â€” alternative)

1. Go to `https://github.com/settings/tokens`.
2. Click **Generate new token (classic)**.
3. Select **only** the `public_repo` scope (or no scope at all for public-data read access at the higher rate limit).
4. Generate, copy, and store in `.env` as above.

### Token hygiene checklist

- [ ] Never commit the token. `.env` is already in `.gitignore`; verify with `git ls-files --error-unmatch .env` (must exit non-zero).
- [ ] If a token ever lands in git history, **revoke immediately** at `https://github.com/settings/tokens`, then rotate.
- [ ] Prefer short expirations and fine-grained tokens scoped to read-only.
- [ ] Use different tokens per environment (dev laptop vs. CI vs. production server) so a leak can be traced and rotated independently.

---

## 4. Rate Limit Management

There are **two distinct rate limits** in play â€” one on GitHub's side, one on the analyzer's own API.

### 4.1 GitHub REST limits

| Client state | Limit | Resets | Practical effect |
|---|---|---|---|
| No token | 60 req/hr per IP | Rolling hourly window | ~10â€“15 repo analyses per hour; user-profile analysis often fails outright |
| With token | 5,000 req/hr per token | Rolling hourly window | ~700â€“900 analyses per hour |
| Search API | 30 req/min (with auth) | Per minute | Only used by the `/api/search` endpoint |

Checking your current budget:

```bash
curl -H "Authorization: Bearer $GITHUB_TOKEN" https://api.github.com/rate_limit
```

The response contains `core.limit`, `core.remaining`, and `core.reset` (a Unix timestamp). The backend surfaces upstream 403/429 responses as errors in the analyze result rather than crashing.

Practical mitigations:

* **Set a token.** This single step multiplies throughput ~83Ã—.
* **Use cached reports.** `load_report(url)` serves previously analyzed repos from `data/results/{owner}-{repo}.json`; prefer the cache when freshness does not matter.
* **Batch offline.** For large corpus work use `scripts/batch_analyze.py`, which walks a repo list from `config/repolist.txt` and reuses cached results.
* **Back off on 403.** When `X-RateLimit-Remaining: 0`, wait until `X-RateLimit-Reset` instead of retrying.

### 4.2 Analyzer's own API limits (slowapi)

The backend mounts a `slowapi.Limiter` keyed on client IP (`get_remote_address`) in `backend/main.py` and registers a global handler that converts `RateLimitExceeded` into a clean JSON response:

```json
{"detail": "Rate limit exceeded. Please try again later."}
```

HTTP status: **429 Too Many Requests**. Individual endpoints opt into specific limits with decorators; when deploying behind a reverse proxy make sure `X-Forwarded-For` is handled correctly so that all users are not counted as one IP.

### 4.3 Rate-limit decision flow

```mermaid
flowchart LR
    A["POST /api/analyze"] --> B{slowapi limiter<br>IP under limit?}
    B -- "no" --> C["429 Rate limit exceeded"]
    B -- "yes" --> D{Fresh cached report<br>in data/results?}
    D -- "yes" --> E[Serve cached report]
    D -- "no" --> F{GITHUB_TOKEN set?}
    F -- "yes" --> G["GitHub API<br>5000 req/hr"]
    F -- "no" --> H["GitHub API<br>60 req/hr"]
    G --> I{Remaining > 0?}
    H --> I
    I -- "no" --> J["Upstream 403/429<br>surfaced as error finding"]
    I -- "yes" --> K[Fetch + analyze +<br>save report]
    K --> L[200 OK]
    E --> L
```

---

## 5. Directory Structure

```
AI-GitHub-Repository-Analyzer/
â”œâ”€â”€ backend/                     # FastAPI application (the whole server)
â”‚   â”œâ”€â”€ main.py                  # App factory: CORS, security headers, routers, /health
â”‚   â”œâ”€â”€ config.py                # Env vars, paths, logging bootstrap  â† all config lives here
â”‚   â”œâ”€â”€ utils.py                 # Shared helpers (markdown stripping, file counting, etc.)
â”‚   â”œâ”€â”€ schemas.py               # Pydantic model definitions (report/data contracts)
â”‚   â”œâ”€â”€ api/                     # HTTP layer
â”‚   â”‚   â”œâ”€â”€ routes.py            # /api/analyze, /api/compare, /api/report/*, /api/search, ...
â”‚   â”‚   â”œâ”€â”€ auth_routes.py       # /api/auth/* â€” register, login, JWT issuing
â”‚   â”‚   â””â”€â”€ user_routes.py       # /api/users/* â€” GitHub developer profile analysis
â”‚   â”œâ”€â”€ services/                # Orchestration + external I/O
â”‚   â”‚   â”œâ”€â”€ github.py            # GitHub REST client (fetch_repo_info) â€” consumes GITHUB_TOKEN
â”‚   â”‚   â”œâ”€â”€ analyzer.py          # Pipeline orchestrator: analyze_repository()
â”‚   â”‚   â”œâ”€â”€ user_github.py       # GitHub client for user profile endpoints
â”‚   â”‚   â””â”€â”€ user_analyzer.py     # Scoring for developer profiles
â”‚   â”œâ”€â”€ engines/                 # Pluggable scoring engines
â”‚   â”‚   â”œâ”€â”€ __init__.py          # Engine base class, registry, run_all(), flatten_tree()
â”‚   â”‚   â”œâ”€â”€ architecture.py      # ArchitectureEngine â€” structure patterns
â”‚   â”‚   â”œâ”€â”€ security.py          # SecurityEngine â€” secrets & unsafe patterns scan
â”‚   â”‚   â”œâ”€â”€ git_intelligence.py  # GitIntelligenceEngine â€” commit/branch health
â”‚   â”‚   â””â”€â”€ dependency.py        # DependencyEngine â€” manifest & lockfile health
â”‚   â””â”€â”€ models/                  # Analysis intelligence modules
â”‚       â”œâ”€â”€ local_ai.py          # LocalAIProvider â€” offline heuristic "AI" pipeline
â”‚       â”œâ”€â”€ quality_scorer.py    # Weighted quality scores + PARAM_DEFS (tunable weights)
â”‚       â”œâ”€â”€ reinforcement.py     # ReinforcementLearner â€” learns scoring params from feedback
â”‚       â”œâ”€â”€ self_healing.py      # SelfHealingLayer â€” validation, repair, circuit breakers
â”‚       â”œâ”€â”€ summarizer.py        # TextRank summarization, report summary generation
â”‚       â”œâ”€â”€ deep_readme.py       # Deep README semantic analysis
â”‚       â”œâ”€â”€ readme_processor.py  # README cleaning & section processing
â”‚       â”œâ”€â”€ md_compiler.py       # Markdown compilation helpers
â”‚       â”œâ”€â”€ technologies.py      # Tech-stack detection
â”‚       â”œâ”€â”€ smell_detector.py    # Code smell detection incl. SecretDetector
â”‚       â”œâ”€â”€ architecture.py      # Architecture pattern classifiers used by models layer
â”‚       â”œâ”€â”€ advanced_signals.py  # Personality classification, completeness, risk signals
â”‚       â”œâ”€â”€ text_analyzer.py     # Generic text metrics
â”‚       â”œâ”€â”€ onboarding.py        # Onboarding guide generation
â”‚       â”œâ”€â”€ knowledge.py         # Knowledge-base lookups
â”‚       â”œâ”€â”€ persistence.py       # Report save/load helpers over data/results
â”‚       â”œâ”€â”€ database.py          # SQLite access + init_db()
â”‚       â””â”€â”€ auth.py              # Password hashing (passlib) + JWT encode/decode
â”œâ”€â”€ frontend/
â”‚   â”œâ”€â”€ index.html               # Single-page vanilla JS UI served at /
â”‚   â””â”€â”€ favicon.ico
â”œâ”€â”€ tests/
â”‚   â”œâ”€â”€ test_api.py              # Endpoint behaviour (10 tests)
â”‚   â”œâ”€â”€ test_engines.py          # Engine registry & flatten_tree (6 tests)
â”‚   â”œâ”€â”€ test_user_analyzer.py    # Profile scoring helpers (27 tests)
â”‚   â””â”€â”€ test_utils.py            # Utility functions (18 tests)  â†’ 61 tests total
â”œâ”€â”€ scripts/
â”‚   â”œâ”€â”€ batch_analyze.py         # Bulk analysis over config/repolist.txt
â”‚   â”œâ”€â”€ sample_validate.py       # Validate saved reports against schema expectations
â”‚   â””â”€â”€ setup.bat                # Windows one-shot setup (venv + deps)
â”œâ”€â”€ workers/
â”‚   â””â”€â”€ compact_train.py         # Compact RL training loop over stored feedback
â”œâ”€â”€ config/                      # Corpus lists for batch/training runs (not app config!)
â”‚   â”œâ”€â”€ repolist.txt             # Primary list of repos to batch-analyze
â”‚   â”œâ”€â”€ repos-training.txt       # Training corpus
â”‚   â”œâ”€â”€ repos-training-corrected.txt
â”‚   â”œâ”€â”€ repos-training-missing.txt
â”‚   â”œâ”€â”€ repos-testing.txt
â”‚   â”œâ”€â”€ reposlist.txt
â”‚   â”œâ”€â”€ repo-url-mapping.json    # URL normalization/mapping table
â”‚   â”œâ”€â”€ repos-dead-mapping.csv   # Dead-repo bookkeeping
â”‚   â””â”€â”€ repos-dead-confirmed.txt
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ API.md                   # Endpoint reference
â”‚   â”œâ”€â”€ ENGINES.md               # Engine reference
â”‚   â””â”€â”€ SCORING.md               # Score formula documentation
â”œâ”€â”€ data/                        # Auto-created at startup (gitignored)
â”‚   â”œâ”€â”€ results/                 # Saved reports: {owner}-{repo}.json
â”‚   â”œâ”€â”€ checkpoints/             # RL learner checkpoints
â”‚   â”œâ”€â”€ training/                # Training corpora and experience buffers
â”‚   â””â”€â”€ logs/                    # Application logs
â”œâ”€â”€ .github/
â”‚   â”œâ”€â”€ workflows/ci.yml         # Lint + test matrix + security scan + build
â”‚   â”œâ”€â”€ ISSUE_TEMPLATE/          # bug_report.md, feature_request.md
â”‚   â”œâ”€â”€ pull_request_template.md
â”‚   â””â”€â”€ CODEOWNERS
â”œâ”€â”€ .opencode/                   # Local OpenCode agent settings
â”œâ”€â”€ wiki/                        # In-repo mirror of key wiki content
â”œâ”€â”€ notes/                       # Working notes (not shipped)
â”œâ”€â”€ pyproject.toml               # Package metadata + tool configuration (see Â§8)
â”œâ”€â”€ opencode.json                # OpenCode plugin registration (see Â§7)
â”œâ”€â”€ .pre-commit-config.yaml      # Hook definitions (see Â§10)
â”œâ”€â”€ .env.example                 # Template for .env
â”œâ”€â”€ docker-compose.yml           # Container orchestration for the API
â”œâ”€â”€ Dockerfile                   # Container image definition
â”œâ”€â”€ requirements.txt             # Pinned requirements mirror of pyproject deps
â””â”€â”€ CONTRIBUTING.md / CHANGELOG.md / LICENSE / README.md
```

Two things worth emphasizing:

* **`config/` is not application configuration.** Despite the name it holds *corpus files* (lists of repository URLs) used by the batch scripts and the RL training worker. Application configuration comes exclusively from environment variables (Â§2).
* **`data/` is disposable.** Everything under it is regenerated: reports can be refetched, checkpoints retrained. Deleting `data/` resets the system to a pristine state.

---

## 6. Scoring Parameters

Scores are produced by three cooperating layers. Understanding the tunable constants helps when interpreting surprising results or tuning the RL learner.

### 6.1 Quality dimension weights (`quality_scorer.PARAM_DEFS`)

Each entry is `(name, default, min, max, mutation_step_hints)` â€” the last element feeds the reinforcement learner's action space.

| Parameter | Default | Min | Max | Meaning |
|---|---|---|---|---|
| `w_codeQuality` | **0.20** | 0 | 1 | Weight of the code-quality dimension in the weighted total |
| `w_docs` | **0.20** | 0 | 1 | Weight of documentation quality |
| `w_maintainability` | **0.15** | 0 | 1 | Weight of maintainability |
| `w_community` | **0.30** | 0 | 1 | Weight of community health |
| `w_security` | **0.15** | 0 | 1 | Weight of security |

The five weights sum to 1.00. The weighted total is:

```
total = w_codeQualityÂ·codeQuality + w_docsÂ·documentation
      + w_maintainabilityÂ·maintainability + w_communityÂ·communityHealth
      + w_securityÂ·security
```

Documentation-topic repos (any topic in `{documentation, docs, book, wiki, knowledge, learning, tutorial, guide}`) receive a doc-heavy blend inside `compute_quality_scores()`: `total = totalÂ·0.4 + documentationÂ·0.6`.

> Note: the analyzer's final overall score applies its own personality-based weighting on top (Â§6.3); see the audit note in AGENTS.md about double-weighting for doc repos when tuning these numbers.

### 6.2 Personality profiles (`advanced_signals.classify_repo_personality`)

Repositories are classified into one of six personalities (defaulting to a generic profile). Each personality sets `rw` = README weight and `cw` = code weight for the corrected overall score:

| Personality | `rw` (README) | `cw` (code) |
|---|---|---|
| Documentation Repository | 0.70 | 0.30 |
| Educational Resource | 0.70 | 0.30 |
| Research Project | 0.50 | 0.50 |
| Dataset Repository | 0.60 | 0.40 |
| Library | 0.35 | 0.65 |
| Open Source Framework | 0.35 | 0.65 |
| *(anything else â€” default)* | 0.25 | 0.75 |

### 6.3 Final score formulas (`services/analyzer.py`)

```python
code_composite = round(
    codeQuality        * 0.35 +
    complexity.overall * 0.25 +
    health.overall     * 0.20 +
    maintainability    * 0.20
)
corrected_overall = round(readmeScore * rw + code_composite * cw)
engine_composite  = round(architecture * 0.30 + security * 0.25
                        + git_intelligence * 0.20 + dependencyHealth * 0.25)
final_overall     = round(corrected_overall * 0.70 + engine_composite * 0.30)
```

So the published **Overall** score is 70% content-derived (README + code composite) and 30% engine-derived (the four registered engines).

### 6.4 Fixed thresholds worth knowing

| Constant | Value | Location | Effect |
|---|---|---|---|
| `MIN_CONFIDENCE_THRESHOLD` | 30 | `models/self_healing.py` | Scores below 30 confidence trigger healing/validation logic |
| `CIRCUIT_FAILURE_THRESHOLD` | 5 | `models/self_healing.py` | A component failing 5 consecutive times trips its circuit breaker and is skipped |
| `AUTO_TRAIN_THRESHOLD` | 50 | `models/reinforcement.py` | RL learner auto-trains once â‰¥50 experiences accumulate in the buffer |
| Coverage `fail_under` | 19 | `pyproject.toml` | CI coverage gate (deliberately low while test coverage grows) |

### 6.5 Where tuning happens

```mermaid
flowchart TD
    subgraph Static defaults
        A["quality_scorer.DEFAULT_PARAMS<br>(w_* weights)"] --> B[compute_quality_scores]
        C["analyzer personality table<br>(rw / cw)"] --> D[corrected_overall]
        E["engine composite weights<br>0.30/0.25/0.20/0.25"] --> F[engine_composite]
    end
    subgraph Learned overrides
        G[(Feedback rows<br>train/feedback API)] --> H[ReinforcementLearner]
        H -->|"apply_action():<br>bounded mutations"| I[current_params]
        I -->|overrides DEFAULT_PARAMS| B
    end
    B --> J[Final report scores]
    D --> J
    F --> J
    K["workers/compact_train.py<br>(offline batch training)"] --> H
```

In other words: the static tables are the baseline, and the reinforcement learner may override the five `w_*` parameters at request time based on accumulated feedback (clamped to the min/max bounds in `PARAM_DEFS`). Resetting learning means deleting `data/checkpoints/` and `data/training/`.

---

## 7. OpenCode Plugins

`opencode.json` at the repository root configures the [OpenCode](https://opencode.ai) AI coding agent used during development:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": [
    "opencode-vibeguard",
    "opencode-notificator",
    "opencode-shell-strategy",
    "opencode-wakatime"
  ]
}
```

| Plugin | What it does for this repo |
|---|---|
| `opencode-vibeguard` | Guardrail layer for agent-driven edits â€” blocks dangerous shell patterns and enforces workspace-scoped operations while the agent refactors backend code. |
| `opencode-notificator` | Desktop notifications when long agent tasks finish (useful for full-suite pytest runs or big refactors). |
| `opencode-shell-strategy` | Smarter shell command strategy so generated commands match the Windows PowerShell environment used by most contributors. |
| `opencode-wakatime` | WakaTime time tracking for AI-assisted coding sessions (opt-in; harmless if you have no WakaTime account). |

Additional OpenCode assets live in `.opencode/` (project-local agent settings). These files affect only the development workflow â€” they have **zero** influence on the built application and are safe to delete if you don't use OpenCode.

To add a plugin:

1. Find its package name (usually `opencode-<name>` on npm/GitHub).
2. Append it to the `plugin` array in `opencode.json`.
3. Restart OpenCode; plugins load at session start.

---

## 8. Python Project Configuration (`pyproject.toml`)

The entire Python toolchain is configured in a single PEP 621 `pyproject.toml`.

### 8.1 Build system

```toml
[build-system]
build-backend = "setuptools.build_meta"
requires = ["setuptools>=64", "setuptools_scm>=7"]
```

Standard setuptools backend; `setuptools_scm` allows version derivation from git tags if the pinned version were removed.

### 8.2 Project metadata

| Field | Value | Notes |
|---|---|---|
| `name` | `github-repo-analyzer` | PyPI-style distribution name |
| `version` | `2.2.0` | Single source of truth for the version |
| `requires-python` | `>=3.11` | Uses modern typing (`X \| Y` unions) throughout |
| `license` | MIT | |
| `classifiers` | Beta status, typed | Declares support for Python 3.11/3.12/3.13 |

### 8.3 Runtime dependencies

| Dependency | Why it's needed |
|---|---|
| `fastapi>=0.104.0` | Web framework / routing / validation |
| `uvicorn[standard]>=0.24.0` | ASGI server (with uvloop/httptools extras) |
| `pydantic>=2.5.0` (+ `[email]`) | Request/response validation |
| `httpx>=0.25.0` | Async HTTP client for GitHub API calls |
| `aiofiles>=23.2.0` | Non-blocking report writes |
| `python-dotenv>=1.0.0` | `.env` loading in `config.py` |
| `passlib[bcrypt]>=1.7.4` | Password hashing for auth |
| `python-jose[cryptography]>=3.3.0` | JWT encode/decode (HS256) |
| `slowapi>=0.1.9` | API rate limiting middleware |

### 8.4 Optional dependency groups

Install extras with `pip install -e ".[dev]"` or `".[test]"`:

* **`dev`** â€” pytest, pytest-cov, pytest-asyncio, mypy, ruff, black, pre-commit (everything a contributor needs).
* **`test`** â€” minimal CI subset: pytest, pytest-cov, pytest-asyncio, httpx (used by `TestClient`-style async calls).

### 8.5 Packaging

```toml
[tool.setuptools.packages.find]
include = ["backend*"]

[tool.setuptools.package-data]
backend = ["py.typed"]
```

Only the `backend` package ships; scripts/workers/tests stay out of wheels. The `py.typed` marker publishes inline types to downstream consumers. (Note: the `[project.serves]` section naming `backend.main:app` is informational â€” run the server with `uvicorn backend.main:app`.)

---

## 9. Testing and Linting Configuration

### 9.1 pytest

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = ["--strict-markers", "--tb=short", "-v"]
markers = [
    "slow: marks tests as slow (deselect with '-m \"not slow\"')",
    "integration: marks tests as integration tests",
]
```

* Tests live only in `tests/`; discovery pattern `test_*.py` / `Test*` / `test_*`.
* `--strict-markers` fails the run if someone uses an unregistered marker.
* Current suite size: **61 tests** across `test_api.py`, `test_engines.py`, `test_user_analyzer.py`, `test_utils.py`. All are offline/unit-level; none hit the network.

Useful invocations:

```bash
pytest                          # full suite, verbose
pytest -m "not slow"            # skip slow-marked tests
pytest tests/test_engines.py    # single file
pytest -k flatten_tree          # keyword filter
pytest --cov=backend --cov-report=term-missing   # with coverage
```

### 9.2 Coverage

```toml
[tool.coverage.run]
source = ["backend"]
branch = true
omit = ["tests/*", "backend/__pycache__/*", "*/migrations/*"]

[tool.coverage.report]
show_missing = true
skip_covered = true
fail_under = 19
exclude_lines = ["pragma: no cover", "if __name__ == .__main__.", ...]
```

Branch coverage is enabled; the report lists missing line numbers for covered-partially files and skips fully-covered ones. `fail_under = 19` matches today's reality â€” raise it as coverage improves (CI runs `pytest --cov=backend`).

### 9.3 Ruff

```toml
[tool.ruff]
line-length = 120
target-version = "py311"

[tool.ruff.lint]
select = ["E", "W", "F", "I", "UP", "B", "SIM"]
ignore = ["E501", "E741", "B008"]

[tool.ruff.lint.isort]
known-first-party = ["backend"]
```

Rule families in force: pycodestyle errors/warnings (`E`,`W`), pyflakes (`F`), isort import ordering (`I`), pyupgrade (`UP`), flake8-bugbear (`B`), flake8-simplify (`SIM`). Line length is delegated to Black (`E501` ignored); `B008` is disabled because FastAPI's `Depends(...)`-style default arguments are idiomatic here.

### 9.4 Black

Line length 120, target `py311` â€” identical to Ruff so the two never fight.

### 9.5 mypy

```toml
[tool.mypy]
python_version = "3.11"
ignore_missing_imports = true
check_untyped_defs = true
warn_return_any = true
warn_unused_configs = true
```

Untyped function definitions are still permitted inside `backend.*` (via the override section), but bodies of untyped defs are checked. Run locally with `mypy backend/`.

### 9.6 CI wiring

`.github/workflows/ci.yml` runs on pushes to `main`/`develop`, PRs to `main`, and a weekly schedule:

```mermaid
flowchart LR
    P[Push / PR / weekly cron] --> L[lint job]
    L --> L1[ruff check backend/]
    L --> L2[black --check backend/]
    L --> L3["mypy backend/<br>(non-blocking)"]
    P --> T[test job]
    T --> T1["pytest --cov=backend<br>matrix: py3.11/3.12/3.13<br>ubuntu + win + mac for 3.11"]
    T1 --> T2[Codecov upload]
    L --> B[build job]
    T --> B
    B --> B1["python -m build<br>upload dist artifact"]
    P --> S[security job]
    S --> S1["safety dependency scan<br>(non-blocking)"]
```

---

## 10. Pre-commit Hooks

`.pre-commit-config.yaml` installs the same gates developers face in CI, but locally at commit time:

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks   # v4.5.0
    hooks:
      - trailing-whitespace
      - end-of-file-fixer
      - check-yaml
      - check-json
      - check-added-large-files        # rejects files > 1000 KB
      - check-merge-conflict
      - debug-statements               # blocks stray breakpoint()/pdb
      - check-toml
  - repo: https://github.com/psf/black                      # 24.3.0
    hooks:
      - id: black
  - repo: https://github.com/astral-sh/ruff-pre-commit      # v0.3.4
    hooks:
      - id: ruff
        args: [--fix, --exit-non-zero-on-fix]
  - repo: https://github.com/pre-commit/mirrors-mypy        # v1.9.0
    hooks:
      - id: mypy
        args: [--ignore-missing-imports]
        pass_filenames: false
        entry: mypy backend/          # type-checks the whole package, not staged files
        language: system
```

One-time setup:

```bash
pip install -e ".[dev]"
pre-commit install          # activates on every git commit
pre-commit run --all-files  # sanity-check the whole tree now
```

Behavior notes:

* Ruff runs with `--fix`, so safe violations are auto-fixed; the commit then fails once so you can review what changed.
* Mypy checks the **entire** `backend/` package on every commit (`pass_filenames: false`) using your local interpreter (`language: system`) â€” keep your venv active.
* To bypass hooks temporarily (discouraged): `git commit --no-verify`.

---

## 11. Security Best Practices

1. **Secrets live only in `.env`.** `.env` is gitignored. `.env.example` documents shape, never real values. Rotate any credential that has appeared in history â€” rotation beats scrubbing.
2. **Never ship a default `JWT_SECRET`.** If unset, `auth.py` generates a random per-process key: sessions break on every restart and multi-worker deployments (multiple uvicorn workers) cannot validate each other's tokens. Always set a 32-byte hex secret:
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```
3. **Least-privilege tokens.** Fine-grained GitHub PAT, public-read-only scope, 30â€“90 day expiry, one token per environment.
4. **Keep the CORS allow-list tight.** Add production origins explicitly to `CORS_ORIGINS`; never wildcard. Credentials (`allow_credentials=True`) plus a broad origin list would be dangerous.
5. **Security headers are already on.** `main.py` sets `X-Content-Type-Options`, `X-Frame-Options: DENY`, `X-XSS-Protection`, `Referrer-Policy`, and a restrictive CSP on every response â€” don't remove them when customizing middleware.
6. **Fail closed on errors.** The global exception handler logs details server-side and returns a generic `500 {"detail": "Internal server error"}` â€” avoid leaking exception text to clients.
7. **Dependency scanning.** CI runs `safety check` (non-blocking today); consider promoting it to blocking and adding `pip-audit`.
8. **Prefer `localai` in air-gapped deployments.** The default provider requires no external AI service, so no additional API keys leave your network. If you enable cloud providers, treat those keys with the same rigor as `GITHUB_TOKEN`.
9. **Database hygiene.** SQLite lives under `data/`; back it up with the same policy as reports, and remember user password hashes (bcrypt) and feedback history live there.

---

## 12. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `.env` values silently ignored; every var stays default | `.env` saved as `.env.txt`, or UTF-8 **BOM** prefix confuses parsing on some tools | Rename to exactly `.env`; re-save as UTF-8 *without* BOM (`Set-Content -Encoding utf8NoBOM` on PowerShell 7+, or VS Code bottom-bar encoding selector). Verify with: `python -c "print(open('.env','rb').read()[:4])"` â€” should not start with `b'\xef\xbb\xbf'` |
| Analyses fail with GitHub 403 after a burst | Rate limit exhausted (60/hr unauthenticated) | Set `GITHUB_TOKEN`; check remaining quota via `/rate_limit`; wait for reset timestamp |
| `429 {"detail": "Rate limit exceeded..."}` from the analyzer itself | slowapi limiter tripped for your IP | Wait for the window, or deploy behind a proxy with correct `X-Forwarded-For`; raise endpoint limits if you own the deployment |
| Browser calls fail with CORS errors in console | Frontend origin not in `CORS_ORIGINS` | Add the exact origin (scheme + host + port) comma-separated, e.g. `CORS_ORIGINS=http://localhost:3000,https://myapp.example.com`, then restart |
| Login sessions die on every restart | `JWT_SECRET` unset â†’ random ephemeral key per process | Set a stable `JWT_SECRET` in `.env` (see Â§11) |
| `/health` returns `"database":"error"` | `data/` not writable (permissions, read-only container FS) | Ensure the server user owns `data/`; in Docker mount a writable volume for `/app/data` |
| Logs flooded with DEBUG noise (or too quiet) | Wrong `LOG_LEVEL` | Set `LOG_LEVEL=INFO` (production) or `DEBUG` (development); value is case-insensitive |
| `ModuleNotFoundError: dotenv` / `fastapi` | Dependencies installed into wrong interpreter | Recreate venv, activate it, `pip install -e ".[dev]"` |
| `pre-commit` mypy fails though CI passes | Local interpreter lacks deps (`language: system` runs your venv's mypy) | Activate project venv before committing, or `pip install -e ".[dev]"` in the active env |
| Commit rejected by `black`/ruff repeatedly | Formatting drift | Run `pre-commit run --all-files` once, commit the formatting churn separately |
| `check-added-large-files` blocks a legit asset | File > 1000 KB | Don't commit binaries; if truly needed, bump `--maxkb` deliberately in `.pre-commit-config.yaml` |
| Saved reports disappeared | `data/` was cleared (it is disposable by design) | Re-run analyses; batch mode: `python scripts/batch_analyze.py` |
| RL scores behave erratically after heavy feedback | Learner params drifted to bounds | Delete `data/checkpoints/` + `data/training/` to reset to `DEFAULT_PARAMS` |

Still stuck? Open an issue at <https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/issues> and include: OS, Python version, relevant `LOG_LEVEL=DEBUG` log excerpt, and which endpoints you called.
