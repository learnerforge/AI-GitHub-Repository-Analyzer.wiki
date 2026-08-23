# AI GitHub Repository Analyzer

> **Paste any GitHub URL and get an instant multi-perspective analysis. No external AI required.**

[![CI](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/actions/workflows/ci.yml/badge.svg)](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/LICENSE)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)

---

## Overview

The **AI GitHub Repository Analyzer** turns a raw GitHub repository URL into a complete,
structured quality report in under **30 seconds**. It combines deterministic rules-based
scoring across **9 dimensions**, four pluggable analysis **engines**, a built-in
**reinforcement learning** layer that tunes itself over time, a **self-healing** execution
layer that survives bad data, and a rich **user profiling** system that personalizes how
scores are weighted.

Everything runs locally by default. There is no black-box ML model behind the scores —”
every point is traceable to a rule, a threshold, or an explicit weight, which makes the
analysis **reproducible**, **auditable**, and **free**.

### What you get from a single analysis

| Output | Description |
|--------|-------------|
| Quality scores | 9 dimensions scored 0—“100 with human-readable reasons |
| Executive summary | TextRank extractive summary of the repository |
| Tech stack | Languages, frameworks, databases, tools, infrastructure (147+ patterns) |
| Architecture | Detected patterns (MVC, layered, monorepo, —) and organization metrics |
| Security findings | Hardcoded secrets, unsafe patterns, missing safeguards |
| Documentation audit | README score, 10-section coverage checklist, deep section analysis |
| Community health | Stars, forks, contributors, bus factor, activity recency |
| Code smells | Rule-based smell detections across files and manifests |
| Suggestions | Prioritized improvement recommendations |
| Onboarding guide | Auto-generated "getting started" walkthrough |
| Compiled README | Sanitized HTML rendering of the README |
| Advanced signals | Personality classification, completeness, risk, maintainability index |

---

## Key Features

| Feature | Details |
|---------|---------|
| **9 Scoring Dimensions** | Overall, Code Quality, Documentation, Maintainability, Community Health, Security, Architecture, Git Intelligence, Dependency Health —” see [Scoring](Scoring) |
| **4 Analysis Engines** | Architecture, Security, Git Intelligence, Dependency Health —” isolated, registered, fault-tolerant —” see [Architecture](Architecture) |
| **Reinforcement Learning** | Q-learning agent that adapts scoring strategy from feedback; persisted checkpoints in `data/checkpoints/` |
| **Self-Healing Layer** | Per-component validation, output healing, retries, and circuit breakers with safe defaults |
| **User Profiling** | JWT-backed accounts, saved repos, personalized report weighting (documentation repos vs. code repos) |
| **Pluggable AI Providers** | `localai` (default, free), Gemini, Groq, OpenAI —” switch with one environment variable |
| **Report Cache & Search** | Every analysis is persisted as JSON; full-text search over reports, owners, topics, summaries |
| **Comparison Mode** | Analyze multiple URLs side-by-side with previous-vs-current deltas |
| **Rate-Limit Resilience** | Primary + backup GitHub tokens, response caching, graceful degradation |
| **Zero-Config Operation** | Works without any API key at 60 unauthenticated requests/hour |
| **Secure by Default** | CSP and security headers, slowapi rate limiting, JWT auth, CORS allow-list |

### The 9 Scoring Dimensions

| # | Dimension | Primary Source | Range |
|---|-----------|----------------|-------|
| 1 | Overall | Composite of all dimensions | 0—“100 |
| 2 | Code Quality | Heuristic scorer (languages, smells, structure) | 0—“100 |
| 3 | Documentation | Deep README analysis + section coverage | 0—“100 |
| 4 | Maintainability | Complexity, nesting, file sizes, test signals | 0—“100 |
| 5 | Community Health | Stars, forks, contributors, issue ratios, activity | 0—“100 |
| 6 | Security | Security Engine secret & pattern scanning | 0—“100 |
| 7 | Architecture | Architecture Engine pattern & layout detection | 0—“100 |
| 8 | Git Intelligence | Commit statistics, bus factor, conventions | 0—“100 |
| 9 | Dependency Health | Ecosystem detection, lockfiles, dependency counts | 0—“100 |

Full formulas and weights are documented on the [Scoring](Scoring) page and in
[`docs/SCORING.md`](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/docs/SCORING.md).

### The 4 Engines

| Engine | Module | What It Measures |
|--------|--------|------------------|
| Architecture | `backend/engines/architecture.py` | Standard directory layout, MVC/layered patterns, organizational hygiene |
| Security | `backend/engines/security.py` | Hardcoded secrets, unsafe API usage, exposed credentials in scanned files |
| Git Intelligence | `backend/engines/git_intelligence.py` | Commit volume/authors, conventional-commit ratio, bus factor, branch activity |
| Dependency Health | `backend/engines/dependency.py` | Ecosystems detected, lockfile presence, manifest completeness, dependency counts |

Engines implement a common base class, self-register into a registry, and run in
isolation —” an exception in one engine never breaks the report. See
[Architecture](Architecture) for the engine contract.

### Reinforcement Learning System

The analyzer ships a compact Q-learning loop (`backend/models/reinforcement.py`):

1. **State** —” repository characteristics are quantized into a discrete state
   (`quantize_state`) such as size bucket, documentation richness, and activity level.
2. **Action** —” the learner selects a scoring strategy variant.
3. **Reward** —” computed from resulting quality-score coherence (`compute_reward`).
4. **Update** —” Q-values are updated and periodically checkpointed.
5. **Training** —” offline training is available via `workers/compact_train.py`.

RL can be disabled entirely (`use_rl=False`) and the system falls back to fixed weights.

### User Profiling

Registered users (JWT auth) get personalized behavior:

- Saved repositories with refresh tracking
- Personality-aware weighting: *Documentation Repository* reports lean on README quality;
  *Library* / *Framework* reports lean on code composite
- Feedback ingestion feeds both the RL layer and per-user preference tuning
- Training endpoints expose feedback stats and trigger retraining

---

## Quick Start

### Prerequisites

- Python **3.11+**
- Git
- *(optional)* A GitHub Personal Access Token for 5,000 req/hr instead of 60 req/hr

### 1. Install

```bash
git clone https://github.com/learnerforge/AI-GitHub-Repository-Analyzer.git
cd AI-GitHub-Repository-Analyzer
pip install -e .
```

Or with plain pip:

```bash
pip install -r requirements.txt
```

Windows one-click setup:

```cmd
scripts\setup.bat
```

### 2. Run the server

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 3000 --reload
```

### 3. Analyze your first repo

Open **http://localhost:3000**, paste a GitHub URL, click **Analyze**.

Or straight from the API:

```bash
curl -X POST http://localhost:3000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"url": "https://github.com/owner/repo"}'
```

Python example:

```python
import httpx

response = httpx.post("http://localhost:3000/api/analyze", json={
    "url": "https://github.com/owner/repo"
})
report = response.json()["report"]

print(f"Overall Score: {report['qualityScores']['overall']}/100")
print(f"Tech Stack: {report['techStack']['languages']}")
print(f"Architecture: {report['architecture']}")
```

### 4. Docker (alternative)

```bash
docker compose up --build
```

The app works with **zero configuration**. Without `GITHUB_TOKEN` you get 60
unauthenticated GitHub API requests per hour —” enough to evaluate the project; add a
token before doing bulk analysis.

---

## System Architecture at a Glance

```mermaid
flowchart TB
    subgraph Client["Browser / CLI"]
        UI["Single-page frontend<br>vanilla HTML/CSS/JS"]
    end

    subgraph FastAPIApp["FastAPI Backend :3000"]
        MW["Middleware stack<br>CORS • Rate limiting • Security headers"]
        APIR["API Routers<br>analyze • compare • search • reports"]
        AUTH["Auth Router<br>register • login • saved repos"]
        ORCH["Analyzer Orchestrator<br>services/analyzer.py"]
        GH["GitHub Client<br>services/github.py<br>cache + retry + backup token"]

        subgraph ModelsLayer["Intelligence Layer models"]
            LAI["LocalAIProvider"]
            QS["Quality Scorer"]
            RL["Reinforcement Learner"]
            SH["Self-Healing Layer"]
            SUM["Summarizer / Tech Detection / Smells"]
        end

        subgraph EnginesLayer["Analysis Engines"]
            E1["Architecture"]
            E2["Security"]
            E3["Git Intelligence"]
            E4["Dependency"]
        end
    end

    subgraph GitHubAPI["GitHub REST API"]
        REPOS["Repo metadata • languages • tree • readme<br>contributors • commits • branches"]
    end

    subgraph Storage["Local Storage"]
        RESULTS[("data/results/*.json")]
        DB[("SQLite users + saved repos")]
        CKPT[("data/checkpoints Q-tables")]
    end

    UI -->|"HTTP"| MW --> APIR
    MW --> AUTH
    APIR --> ORCH
    ORCH --> GH --> REPOS
    ORCH --> LAI
    LAI --> QS
    LAI --> RL
    LAI --> SH
    LAI --> SUM
    ORCH --> EnginesLayer
    ORCH --> RESULTS
    AUTH --> DB
    RL --> CKPT
```

---

## Score Interpretation Guide

All scores are on a **0—“100 integer scale**. The bands below apply to every dimension and
to the overall composite.

| Band | Label | Interpretation |
|------|-------|----------------|
| **90—“100** | Exemplary | Production-grade practices across the board. Suitable as a reference implementation. |
| **75—“89** | Strong | Solid, trustworthy foundation. Minor gaps only —” polish rather than repair. |
| **60—“74** | Good | Healthy core with clear improvement opportunities. Usable with moderate onboarding effort. |
| **40—“59** | Needs Work | Structural weaknesses that will bite during growth or team hand-off. Plan remediation. |
| **0—“39** | At Risk | Critical gaps (missing README/tests/license, secrets committed, abandoned). Treat adoption as high-risk. |

### Per-dimension reading tips

| Dimension | A low score usually means— | Fastest fix |
|-----------|----------------------------|-------------|
| Code Quality | Few languages/files detected, many smells flagged | Address top code-smell findings first |
| Documentation | Thin README, few `##` sections, missing install/usage | Add Install + Usage sections; aim for 3+ headings |
| Maintainability | Deep nesting, oversized average files, no tests | Flatten directories; split large modules; add tests |
| Community Health | Low stars/forks/contributors or stale push date | Add CONTRIBUTING.md and templates; keep pushing regularly |
| Security | Secrets or unsafe patterns found in scanned content | Rotate any leaked credential immediately; scrub examples |
| Architecture | Non-standard layout, no recognizable pattern | Adopt `src/`, `tests/`, `docs/`, `scripts/` convention |
| Git Intelligence | Tiny/no commit sample, single author, no convention | Adopt Conventional Commits; diversify reviewers |
| Dependency Health | Manifests missing or lockfiles absent | Commit lockfiles (`package-lock.json`, `poetry.lock`, `Cargo.lock`, —) |
| Overall | Weighted blend —” see [Scoring](Scoring) | Fix the weakest dimension; composites amplify laggards |

> Scores are **deterministic**: the same repo snapshot always produces the same numbers.
> Reports older than 7 days are flagged stale (`_freshness.stale`) so you never mistake
> old data for current reality.

---

## AI Providers

| Provider | Default Model | Cost | Config |
|----------|---------------|------|--------|
| `localai` *(default)* | TextRank + heuristics | Free | No config needed |
| `gemini` | gemini-2.0-flash | Pay-per-use | `GEMINI_API_KEY` |
| `groq` | llama-3.3-70b-versatile | Free tier | `GROQ_API_KEY` |
| `openai` | gpt-4o-mini | Pay-per-use | `OPENAI_API_KEY` |

Switch providers with `AI_PROVIDER=<name>` in `.env`. The default `localai` provider
runs entirely in-process with zero external dependencies —” every feature works offline.

---

## Technology Stack Summary

| Layer | Technology | Notes |
|-------|------------|-------|
| Language | Python 3.11+ | Type-hinted, `from __future__ import annotations` throughout |
| Web framework | FastAPI 0.115 | Async endpoints, Pydantic request validation |
| ASGI server | Uvicorn | Dev reload + production serving |
| Rate limiting | slowapi | Per-IP limiter keyed on remote address |
| Auth | JWT (HS256) | Register / login / saved repos; auto-generated dev secret |
| Database | SQLite (stdlib `sqlite3`) | Users, saved repos, feedback —” zero external services |
| HTTP client | httpx | Async GitHub calls with caching, retry, backup token |
| NLP | Pure-Python TextRank | Extractive summarization, keyword extraction |
| ML | Custom Q-learning | Dependency-free, checkpointed JSON Q-tables |
| Frontend | Vanilla HTML/CSS/JS | Single page, tab system, zero framework, zero build step |
| Testing | pytest | Unit + API suites under `tests/` |
| Formatting | black | Enforced in CI |
| CI | GitHub Actions | Lint + tests on every push |
| Packaging | pyproject / `pip install -e .` | Editable installs supported |

---

## Environment Variables Quick Reference

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `GITHUB_TOKEN` | Recommended | —” | GitHub PAT →’ 5,000 req/hr |
| `GITHUB_TOKEN_BACKUP` | Optional | —” | Fallback when primary hits rate limit |
| `AI_PROVIDER` | Optional | `localai` | `localai`, `gemini`, `groq`, or `openai` |
| `OPENAI_API_KEY` / `GEMINI_API_KEY` / `GROQ_API_KEY` | Optional | —” | Provider credentials |
| `JWT_SECRET` | Production | auto-generated | Auth token signing key |
| `CORS_ORIGINS` | Optional | `localhost:3000` | Comma-separated allow-list |
| `LOG_LEVEL` | Optional | `INFO` | Logging verbosity |

Full details: [Configuration](Configuration).

---

## Repository Layout

```
backend/
  main.py                FastAPI app, middleware, exception handlers
  config.py              Environment and path configuration
  api/
    routes.py            REST endpoints (analyze, compare, search, reports)
    auth_routes.py       JWT auth endpoints (register, login, saved repos)
    user_routes.py       Profile and preference endpoints
  services/
    analyzer.py          Analysis orchestrator, report assembly, persistence
    github.py            GitHub API client with caching and retry
  engines/
    __init__.py          Engine base class, registry, run_all
    architecture.py      Architecture pattern detection
    security.py          Secret scanning, unsafe patterns
    dependency.py        Ecosystem and lockfile analysis
    git_intelligence.py  Commit analysis, bus factor
  models/
    local_ai.py          AI provider orchestrator, RL state builder
    quality_scorer.py    Weighted quality scoring with training
    reinforcement.py     Q-learning engine
    self_healing.py      Validation and retry logic
    summarizer.py        TextRank extractive summarization
    text_analyzer.py     NLP utilities
    technologies.py      Tech stack detection (147+ patterns)
    deep_readme.py       20-level section quality analysis
    md_compiler.py       Markdown-to-HTML compilation
    readme_processor.py  README extraction and cleaning
    advanced_signals.py  Personality, completeness, risk scoring
    smell_detector.py    Code smell rule checks
    onboarding.py        Onboarding guide generation
    knowledge.py         Technology pattern database
    database.py          SQLite schema and access helpers
    auth.py              JWT token management
frontend/
  index.html             Single-page UI (HTML/CSS/JS, no framework)
workers/
  compact_train.py       Compact RL training
data/                    Reports, checkpoints, training data, logs
repos/                   Reference repo analysis notes
notes/                   Deep-dive analysis of comparable projects
tests/                   pytest suites
scripts/                 setup.bat, batch_analyze.py, utilities
```

---

## Wiki Navigation

| Page | Contents |
|------|----------|
| **[Home](Home)** | This page —” overview, quick start, feature tour |
| **[Architecture](Architecture)** | Full system architecture: layers, data flow, engines, AI pipeline, security |
| **[Scoring](Scoring)** | All 9 scoring dimensions, formulas, weights, and worked examples |
| **[API-Reference](API-Reference)** | Every REST endpoint with request/response schemas and examples |
| **[Configuration](Configuration)** | Environment variables, `.env` setup, provider configuration |
| **[Development-Guide](Development-Guide)** | Local dev workflow, coding conventions, project structure |
| **[Extending](Extending)** | How to add engines, scoring dimensions, tech patterns, AI providers |
| **[FAQ](FAQ)** | Common questions about scores, rate limits, and behavior |
| **[Roadmap](Roadmap)** | Planned features and long-term direction |
| **[Policies](Policies)** | Security policy, privacy, responsible disclosure |
| **[Contributing](Contributing)** | Contribution workflow, PR guidelines, issue templates |

### Related in-repo documentation

- [`docs/API.md`](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/docs/API.md) —” API reference
- [`docs/SCORING.md`](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/docs/SCORING.md) —” Scoring methodology
- [`docs/ENGINES.md`](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/docs/ENGINES.md) —” Engine data contracts

---

## Use Cases

| Scenario | How the analyzer helps |
|----------|------------------------|
| **Due diligence before adopting a dependency** | Check bus factor, abandonment risk, lockfile hygiene, and security findings in one glance |
| **Open-source maintainer self-audit** | Run your own repo; work the prioritized `suggestions` list to raise each dimension |
| **Engineering onboarding** | The auto-generated onboarding guide plus section coverage tells newcomers where the gaps are |
| **Portfolio / code review** | Deterministic 0—“100 scores give an objective baseline for comparing candidate projects |
| **Batch portfolio analysis** | `scripts/batch_analyze.py` sweeps 100 reference repos and stores JSON reports for trend tracking |
| **Research on repo quality signals** | Persisted reports + RL feedback loop provide a dataset for quality-metric experiments |

---

## Design Principles

1. **Deterministic over probabilistic** —” every score is reproducible from inputs alone.
2. **Local-first** —” the default provider needs no network, no keys, no accounts.
3. **Graceful degradation** —” missing data yields neutral scores, never crashes.
4. **Fault isolation** —” engines and pipeline components fail independently.
5. **Transparency** —” every score ships with a human-readable reason string.
6. **Zero-friction adoption** —” clone, install, run; no config required.

---

## Health & Status Endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /health` | App status + SQLite connectivity check (`ok` or `degraded`) |
| `GET /api/stats` | Aggregate statistics over all stored reports |
| `GET /favicon.ico` | Static favicon (204 if absent) |

---

## Contributing & Support

- Bug reports and feature requests: open a GitHub Issue
- Pull requests: see [Contributing](Contributing)
- Development questions: [Development-Guide](Development-Guide)
- Security issues: [Policies](Policies) (responsible disclosure)

## License

MIT —” see [`LICENSE`](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/LICENSE).

---

> **Next steps:** [Architecture](Architecture) · [Scoring](Scoring) · [API-Reference](API-Reference) · [Configuration](Configuration) · [Development-Guide](Development-Guide)
>
> [Extending](Extending) · [FAQ](FAQ) · [Roadmap](Roadmap) · [Policies](Policies) · [Contributing](Contributing)
