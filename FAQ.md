# FAQ

Frequently Asked Questions about the **AI GitHub Repository Analyzer** —” paste any GitHub URL and get an instant, deterministic, multi-perspective quality analysis. No external AI required.

Last updated: August 2026 · Applies to v2.3.x

---

## Contents

- [Navigation](#navigation)
- [Category 1 —” General](#category-1--general) (12 questions)
- [Category 2 —” Scoring & Analysis](#category-2--scoring--analysis) (16 questions)
- [Category 3 —” Setup & Configuration](#category-3--setup--configuration) (12 questions)
- [Category 4 —” API & Development](#category-4--api--development) (11 questions)
- [Category 5 —” Troubleshooting](#category-5--troubleshooting) (11 questions)
- [Category 6 —” Contributing](#category-6--contributing) (6 questions)

---

## Navigation

```mermaid
flowchart TD
    A[FAQ Home] --> B[General]
    A --> C[Scoring & Analysis]
    A --> D[Setup & Configuration]
    A --> E[API & Development]
    A --> F[Troubleshooting]
    A --> G[Contributing]

    B --> B1[What is it?]
    B --> B2[Is it really AI?]
    B --> B3[Self-hosting]

    C --> C1[Overall score formula]
    C --> C2[Score ranges]
    C --> C3[Why score = 50?]

    D --> D1[Quick start]
    D --> D2[GitHub token]
    D --> D3[.env BOM issue]
    D --> D4[Docker & production]

    E --> E1[REST endpoints]
    E --> E2[Adding engines]
    E --> E3[Running tests]

    F --> F1[403 / rate limits]
    F --> F2[Stale reports]
    F --> F3[CORS errors]

    G --> G1[First PR]
    G --> G2[Commit format]

    style A fill:#0969da,color:#fff
    style C fill:#bf3989,color:#fff
```

Still stuck after reading this page? Open a [GitHub Issue](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/issues) —” see [Category 6](#category-6--contributing) for what to include.

---

## Category 1 —” General

### 1. What is the AI GitHub Repository Analyzer?

It is an open-source web application and REST API that analyzes any public GitHub repository and produces a structured quality report in under 30 seconds. You paste a repository URL and receive scores across 9 dimensions, a detected tech stack, architecture pattern classification, security findings, documentation coverage, and actionable improvement suggestions. Everything runs locally in a single FastAPI process —” no external AI service is required for the default configuration.

### 2. What can I actually use it for?

Typical uses include evaluating open-source dependencies before adopting them, auditing your own repositories for documentation or security gaps, comparing candidate libraries side by side (`POST /api/compare`), generating contributor onboarding material, and learning how heuristic repository analysis works. Teachers use it to grade student project quality; maintainers use it to find blind spots before a release.

### 3. How is this different from GitHub's own Insights tab?

GitHub Insights shows raw metrics such as stars, forks, and commit frequency, but it does not interpret them into quality judgments. This analyzer adds weighted quality scoring across 9 dimensions with transparent breakdowns, tech stack detection from 147+ patterns, architecture pattern classification, a 10-section documentation audit, code smell rule checks, and an auto-generated onboarding guide. Every score is deterministic and reproducible —” the same repo snapshot always yields the same score.

### 4. Does it execute or compile the repository's code?

No. The analyzer is strictly metadata-based: it reads file names, directory structure, language byte counts, dependency manifests, commit metadata, and the README. Source file bodies are never downloaded or parsed, nothing is ever executed, and no sandbox is involved. This makes analysis safe, fast, and free of supply-chain risk from analyzed repos.

### 5. Is it really "AI"? Which models are involved?

The default provider, `localai`, is a fully in-process pipeline of deterministic heuristics, TextRank extractive summarization (cosine similarity + PageRank over sentence vectors via NumPy), rule-based detectors, and a small Q-learning component that tunes scoring weights. It requires no GPU and no network access. Optionally, you can switch `AI_PROVIDER` to `gemini` (gemini-2.0-flash), `groq` (llama-3.3-70b-versatile), or `openai` (gpt-4o-mini) for LLM-assisted summaries —” but scoring remains rules-based either way.

```bash
# .env —” optional external providers
AI_PROVIDER=gemini
GEMINI_API_KEY=your_key_here
```

### 6. What is the tech stack of the project itself?

Backend: Python 3.11+, FastAPI 0.115, httpx (async GitHub API client), slowapi (rate limiting), python-dotenv, NumPy, and Pydantic. Storage: plain JSON files under `data/results/` plus SQLite for authentication data. Frontend: a dependency-free single-page HTML/CSS/JS application served directly by FastAPI. Tooling: ruff (lint), black (format), pytest (tests), Docker Compose, and GitHub Actions CI.

### 7. Can I analyze private repositories?

Yes, provided your `GITHUB_TOKEN` grants access to those repos. Set the token in your `.env` file and restart the server; requests will then be authenticated and can read private repos your account can see. Keep in mind that reports (including private repo metadata) are written unencrypted to `data/results/`, so protect that directory accordingly on shared hosts.

### 8. How long does an analysis take?

Most repositories complete in 5—“15 seconds end-to-end. Very large repositories (10,000+ files) may take 20—“30 seconds because the recursive git-tree API call dominates runtime. Results are cached in memory for 300 seconds per URL, so repeated analyses of the same repo within five minutes return instantly.

### 9. Does using it cost anything?

The software is MIT-licensed and free. With no token you get 60 GitHub API requests/hour (roughly 7 analyses); with a free personal access token you get 5,000/hour (roughly 600 analyses). The default `localai` provider costs nothing; external AI providers bill against their own pricing plans only if you enable them.

### 10. Where do results go?

Every completed analysis is persisted as a JSON file at `data/results/{owner}-{repo}.json` and also returned in the HTTP response. Reports are served back through `GET /api/report/{owner}/{repo}`, listed via `GET /api/reports`, and searchable via `GET /api/search`. Deleting the JSON file deletes the stored report —” there is no other hidden copy.

### 11. Can I self-host it?

Yes —” that is the primary deployment mode. Run it with uvicorn, Docker Compose, or any ASGI server behind a reverse proxy such as nginx or Caddy. All state lives inside the project directory (`data/`), so backups are just file copies. See [Configuration](Configuration) for environment variables and the production checklist in [Category 3](#category-3--setup--configuration).

```bash
docker compose up --build   # http://localhost:3000
```

### 12. Is there an official hosted instance I can use?

Not currently. The roadmap (see [Roadmap](Roadmap)) includes a public instance under Phase 6, but today you must run your own copy. Self-hosting keeps you in control of tokens, data retention, and privacy —” and avoids the fair-use constraints that a shared instance would need.

---

## Category 2 —” Scoring & Analysis

### 13. How is the overall score calculated?

The final overall score is a two-stage weighted composite. First, an "AI-side" composite blends code quality, complexity, community health, and maintainability, which is then blended with the README score according to the repo's detected personality (e.g., documentation-heavy repos weight README at 70%). Second, that result is combined with the four-engine composite:

```text
codeComposite   = 0.35*codeQuality + 0.25*complexity + 0.20*health + 0.20*maintainability
correctedOverall= readmeScore * rw + codeComposite * cw      # personality weights rw+cw = 1
engineComposite = 0.30*architecture + 0.25*security + 0.20*gitIntel + 0.25*dependency
overall         = round(0.70 * correctedOverall + 0.30 * engineComposite)
```

The full formulas live in `backend/services/analyzer.py` and are documented in [Scoring](Scoring).

### 14. What are the 9 scored dimensions and where does each come from?

| # | Dimension | Primary source |
|---|-----------|----------------|
| 1 | Overall | Composite of everything below |
| 2 | Code Quality | localai provider (language diversity, file sizes) |
| 3 | Documentation | README scorer + deep 20-level section analysis |
| 4 | Maintainability | localai provider (nesting depth, file counts) |
| 5 | Community Health | Stars, forks, contributors, issue ratio, activity |
| 6 | Security | SecurityEngine (17 secret + 11 unsafe patterns) |
| 7 | Architecture | ArchitectureEngine (8 patterns, 6 standard dirs) |
| 8 | Git Intelligence | GitIntelligenceEngine (commits, authors, bus factor) |
| 9 | Dependency Health | DependencyEngine (ecosystems, lockfiles, licenses) |

Each dimension is reported 0—“100 alongside a human-readable reason string explaining exactly which signals produced it, visible in `report.qualityScores.breakdown`.

### 15. What do the score ranges mean?

There is no formal rubric band, but the UI and docs treat scores as follows: **80—“100** excellent (well-documented, tested, secured, active); **60—“79** good (minor gaps such as missing CONTRIBUTING or lockfile); **40—“59** mediocre (several structural weaknesses); **20—“39** poor (little documentation, no tests/CI, risky patterns); **0—“19** critically deficient (empty or abandoned-looking repo). Because scoring is deterministic, a score change always reflects a real change in the repo.

### 16. Why did Git Intelligence come out as exactly 50?

A neutral 50 means "no usable signal," not "average." Historically this happened because commits were never fetched (the engine received an empty list); as of v2.3.0 the fetcher retrieves up to 100 commits plus branch data so the dimension is populated. If you still see exactly 50 on every repo, verify your deployment actually contains the fix —” check that `fetch_repo_info()` in `backend/services/github.py` issues `/commits` and `/branches` calls —” and confirm the report breakdown shows nonzero `totalCommits`.

```json
"Git Intelligence": {
  "score": 72,
  "reason": "184 commits, 12 authors"
}
```

### 17. Are scores deterministic and reproducible?

Yes for identical inputs. All scorers are pure functions of the fetched snapshot: same tree, same README, same commit sample →’ same score. Two sources of legitimate variation exist across time: the underlying repository changes between snapshots, and the commit sample covers only the most recent ~100 commits, which shifts as new commits land. RL-tuned weight changes (after retraining) can also move scores slightly without any repo change.

### 18. What is the "personality" classification and how is it used?

`classify_repo_personality()` assigns one of six labels —” Library, Open Source Framework, Documentation Repository, Educational Resource, Research Project, Dataset Repository —” based on topics, language mix, file counts, and README characteristics. The label drives the `rw`/`cw` blend between README score and code composite: documentation-flavored repos get `rw: 0.70`, while libraries and frameworks get `rw: 0.35` (code matters more). The default for unrecognized personalities is `{rw: 0.25, cw: 0.75}`.

### 19. How does the README score work?

The base scorer awards points for length (>500 chars = 30 pts), presence of `##` headings (20), installation instructions (15), usage/examples (15), API/config mentions (10), license/contributing mentions (10), and structure bonus (10), capped at 100. On top of that, `compute_readme_level_scores()` grades up to 20 individual quality levels (clarity, completeness, code examples, badges, etc.), and a 10-section coverage audit checks Description, Installation, Usage, API Docs, Configuration, Contributing, License, Code of Conduct, Changelog, and Tests.

### 20. What are the "advanced signals" in the report?

These are thirteen auxiliary indicators computed in `advanced_signals.py`: personality, completeness, onboarding difficulty, abandonment risk, config complexity, doc coverage, contributor friendliness, security maturity, deployment readiness, learning value, README/code consistency, tech debt indicators, and a maintainability index. They don't feed the headline score directly (with the exception of personality-driven weighting) but power the suggestion cards in the UI.

### 21. How does the reinforcement-learning weight tuning work?

Every analysis stores an experience tuple `(state, action, reward)` where the state is a quantized description of the repo (size bucket, doc richness, test presence) and the action is an adjustment vector applied to scoring weights in `PARAM_DEFS`. Reward derives from how well adjusted weights predict community outcomes. `python workers/compact_train.py` replays stored experiences to update Q-values; training statistics appear at `GET /api/train/stats`. Weights stay within configured min/max bounds, so tuning nudges rather than rewrites the formula.

### 22. Why do documentation-focused repos score differently?

By design. A docs/wiki/tutorial repo has little meaningful "code quality," so the system reweights toward documentation twice: the personality blend gives README 70% weight, and `compute_quality_scores()` applies a doc-repo adjustment (`total = total*0.4 + documentation*0.6`). Note the audit log (AGENTS.md Bug #12) flags this double adjustment as excessive —” a future release may remove the inner adjustment so only the personality blend applies. Until then, doc repos will skew generous on overall while their code dimensions still show true values.

### 23. Which architecture patterns can be detected?

Eight patterns are currently recognized: MVC, layered/n-tier, microservices, monolith, plugin architecture, event-driven, serverless, and hexagonal/clean architecture. Detection is structural —” e.g., MVC requires coordinated `models/`, `views/`, `controllers/` directories —” and the report lists matched patterns with confidence notes plus counts of the six conventional directories (`src`, `tests`, `docs`, `scripts`, `config`, `.github`). Flat root-only layouts are flagged as an organization finding.

### 24. What does the Security Engine scan for?

Seventeen secret patterns (AWS keys, GitHub tokens, private key blocks, hardcoded passwords, connection strings, JWT secrets, and more) plus eleven unsafe-pattern families (e.g., `eval`, shell-true execution, disabled TLS verification, wildcard CORS). It scans the fetched dependency manifests **and** the README content (as of v2.3.0, since READMEs often contain example credentials). Findings carry severity, filename, and a redacted match context —” the raw secret value is never included in reports.

### 25. Why did my brand-new repository score poorly?

New repos typically lack the history and ecosystem signals the scorer rewards: few contributors (bus factor 1), no releases, sparse README sections, no CI badge yet, and low star/fork activity scores. Community Health deliberately caps new-repo scores via the `is_local` branch so empty stats don't masquerade as popularity. Improve the controllables first —” README sections, tests, CI workflow, license, CONTRIBUTING —” and the score responds immediately; social proof accrues over time.

### 26. Are scores bounded? Can weighting push them out of range?

All dimension and composite scores are clamped to integers 0—“100; sub-scores use `min(...)`/`max(...)` guards throughout. Weight parameters managed by the RL learner have explicit `min`/`max` fields in `PARAM_DEFS`, so even aggressive training cannot invert a dimension or exceed bounds. The one nuance is rounding: composites round half-up, so boundary values like 99.5 become 100.

### 27. What is the engine composite and why does it matter?

It is the weighted average of the four pluggable engines —” Architecture 30%, Security 25%, Dependency 25%, Git Intelligence 20% —” and contributes 30% of the final overall score. Its purpose is to let structural evidence correct narrative impressions: a repo whose README claims production-readiness but scans as insecure with no lockfile gets pulled down. If an engine crashes mid-run, `run_all()` substitutes a score of 0 with an error finding rather than failing the whole analysis.

### 28. Can I tune the scoring myself?

Three ways. (1) Edit defaults in `PARAM_DEFS` in `quality_scorer.py`; each parameter documents name, default, min, and max. (2) Retrain via `python workers/compact_train.py`, which adjusts trainable weights from accumulated experience data. (3) For structural changes —” new dimensions, different blending —” modify `_score_quality()` in `local_ai.py` and the composites in `analyzer.py`, then add tests. Personality weights (`rw`/`cw`) live in the `weights` dict in `analyzer.py:357`.

---

## Category 3 —” Setup & Configuration

### 29. What do I need installed?

Python 3.11 or newer (match statements, modern typing), Git for cloning, and pip. Nothing else is mandatory —” a GitHub token is strongly recommended but optional, and no database server, Redis, or message queue is required. Windows users can run `scripts\setup.bat` for a guided setup that creates a virtualenv and installs dependencies.

### 30. What is the fastest way to get running?

```bash
git clone https://github.com/learnerforge/AI-GitHub-Repository-Analyzer.git
cd AI-GitHub-Repository-Analyzer
cp .env.example .env          # optionally paste a GITHUB_TOKEN
pip install -r requirements.txt
uvicorn backend.main:app --port 3000 --reload
```

Then open http://localhost:3000, paste a GitHub URL, and click Analyze. The `--reload` flag hot-reloads backend code during development; omit it in production.

### 31. Do I really need a GITHUB_TOKEN?

The app works with zero configuration using anonymous GitHub API access, but anonymous clients share a 60-requests/hour budget per IP —” roughly seven full analyses —” after which you'll see 403s until the window resets. A classic PAT (no scopes needed for public repos) raises this to 5,000/hour. Create one at https://github.com/settings/tokens and put it in `.env` as `GITHUB_TOKEN=ghp_...`. Treat the token as a secret: never commit it.

### 32. Which environment variables are available?

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `GITHUB_TOKEN` | Recommended | —” | GitHub PAT →’ 5,000 req/hr |
| `GITHUB_TOKEN_BACKUP` | Optional | —” | Fallback when primary hits its limit |
| `GEMINI_API_KEY` | Optional | —” | Enables the Gemini provider |
| `GROQ_API_KEY` | Optional | —” | Enables the Groq provider |
| `OPENAI_API_KEY` | Optional | —” | Enables the OpenAI provider |
| `AI_PROVIDER` | Optional | `localai` | One of `localai`, `gemini`, `groq`, `openai` |
| `JWT_SECRET` | Production | auto-generated | Signing key for auth tokens |
| `CORS_ORIGINS` | Optional | `localhost:3000` | Comma-separated allowed origins |
| `LOG_LEVEL` | Optional | `INFO` | Python logging level |

Variables are read once at import time by `backend/config.py`, so restart the server after changing `.env`.

### 33. My .env values aren't loading on Windows —” why?

You almost certainly created `.env` with PowerShell redirection (`echo "X=Y" > .env`), which writes UTF-16 LE with a byte-order mark (BOM). `python-dotenv` reads UTF-8, so keys become garbled and every variable silently falls back to its default —” the classic symptom is a valid-looking token that is ignored and 403 rate-limit errors. Fix by rewriting the file as UTF-8 without BOM:

```powershell
# Bad  —” UTF-16 with BOM:
echo "GITHUB_TOKEN=ghp_xxx" > .env

# Good —” explicit encoding (PowerShell 7+):
Set-Content -Path .env -Value "GITHUB_TOKEN=ghp_xxx" -Encoding utf8NoBOM

# Good on Windows PowerShell 5.1 —” ASCII never has a BOM:
Set-Content -Path .env -Value "GITHUB_TOKEN=ghp_xxx" -Encoding Ascii
```

Verify with `Format-Hex .env | Select-Object -First 1`: the first bytes must spell the variable name, not `FF FE`.

### 34. How do I run it with Docker?

```bash
docker compose up --build
```

This builds the multi-stage image (non-root user), starts the app on port 3000, mounts a `data/` volume so reports survive container recreation, and wires up the healthcheck. Supply secrets via an env file or `-e` flags rather than baking them into the image. To run detached and follow logs:

```bash
docker compose up -d
docker compose logs -f app
```

### 35. What is the production deployment checklist?

Minimum hardening for an internet-facing deployment: set a strong `JWT_SECRET` (generate with `python -c "import secrets; print(secrets.token_hex(32))"`), set `CORS_ORIGINS` to your real frontend origin, run behind HTTPS with a reverse proxy, restrict filesystem access to the `data/` directory, mount `data/` on persistent storage, and add process supervision (systemd unit or container restart policy). Also configure `GITHUB_TOKEN` and consider `GITHUB_TOKEN_BACKUP` so a rate-limited primary doesn't take analysis down. Finally, keep `LOG_LEVEL` at INFO —” DEBUG logs may echo request URLs.

### 36. Is JWT_SECRET really auto-generated, and is that safe?

If unset, the auth module generates an ephemeral secret at startup, which is fine for local development but means every restart invalidates issued sessions and, worse, multiple workers would disagree on signatures. Production must pin an explicit random value. Rotating the secret logs everyone out —” schedule rotation deliberately rather than incidentally.

### 37. How does CORS work here?

`main.py` installs FastAPI's CORSMiddleware with origins from `CORS_ORIGINS`, allowing methods GET/POST/PATCH/DELETE/OPTIONS and headers Authorization/Content-Type, with credentials enabled. Defaults cover the bundled frontend at localhost:3000. If you serve the SPA from another origin (say a static host or different port), add it explicitly:

```env
CORS_ORIGINS=https://analyzer.example.com,http://localhost:5173
```

Browser console errors mentioning "blocked by CORS policy" almost always mean your origin is missing from this list —” see [Troubleshooting](#category-5--troubleshooting).

### 38. What happens when my primary GitHub token is rate-limited?

With `GITHUB_TOKEN_BACKUP` set, the client falls back to the secondary token so analysis continues while the primary cools down. Without a backup, requests fail with GitHub's 403 until the hourly window resets; the app surfaces that upstream error as a 500-class response with detail text. Monitor usage via the response headers (`x-ratelimit-remaining`) if you build automation on top of the API.

### 39. Which Python versions are supported?

Python 3.11+ is required and CI tests against 3.11 and newer stable minors. The codebase uses `X | Y` type unions, `from __future__ import annotations`, and match-compatible syntax, so 3.10 and older will fail at import time. No upper bound is enforced, but very new releases may lag wheel availability for pinned dependencies —” check `requirements.txt`/`pyproject.toml` if pip complains.

### 40. Where does configuration live and when is it read?

All environment parsing happens once in `backend/config.py` at import time, which also pre-creates the four data directories (`data/results`, `data/checkpoints`, `data/training`, `data/logs`). Consequences: (1) editing `.env` requires a process restart, (2) importing any backend module creates the directory tree even in scripts/tests, and (3) `LOG_LEVEL` is applied globally via `logging.basicConfig`, so per-module overrides need custom handlers.

---

## Category 4 —” API & Development

### 41. What endpoints does the API expose?

All routes are prefixed `/api` (auth under `/api/auth`, user analysis under `/api/user`):

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/analyze` | Fetch + analyze a repo, returns full report |
| POST | `/api/report/refresh` | Force re-analysis of a stored repo |
| GET | `/api/report/{owner}/{repo}` | Load stored report (+ staleness info) |
| PATCH | `/api/report/{owner}/{repo}` | Edit selected report fields |
| GET | `/api/reports?limit=&offset=` | List stored reports (limit ‰¤ 100) |
| GET | `/api/search?q=` | Search reports by name/topic/summary (limit ‰¤ 50) |
| POST | `/api/compare` | Compare 2—“5 repos, freshness-aware |
| GET | `/api/stats` | RL learner stats, training data size, checkpoints |
| GET | `/api/engines` | List registered engines + versions |
| POST | `/api/engine/{name}` | Run a single engine against a URL |
| POST | `/api/train/trigger` | Kick off RL training |
| POST | `/api/train/feedback` | Submit user rating feedback |
| GET | `/api/train/stats` | Training statistics |

Plus `GET /health` outside the prefix for load balancers.

### 42. Show me example requests.

```bash
# Analyze
curl -s -X POST http://localhost:3000/api/analyze \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://github.com/fastapi/fastapi"}' | jq '.report.qualityScores.overall'

# Compare two repos
curl -s -X POST http://localhost:3000/api/compare \
  -H 'Content-Type: application/json' \
  -d '{"urls": ["https://github.com/pallets/flask", "https://github.com/fastapi/fastapi"]}'
```

```python
import httpx

resp = httpx.post("http://localhost:3000/api/analyze",
                  json={"url": "https://github.com/owner/repo"}, timeout=60)
report = resp.json()["report"]
print(report["qualityScores"]["overall"], report["techStack"]["languages"])
```

Invalid URLs return 400; upstream GitHub failures surface as 500 with the provider message in `detail`.

### 43. What does the report JSON look like?

Top-level keys: `id`, `repoUrl`, `repoName`, `owner`, `topics`, `summary`, `processedReadme`, `techStack`, `architecture`, `complexity`, `docsQuality`, `health`, `codeSmells`, `suggestions`, `onboardingGuide`, `qualityScores`, `fileTree`, `generatedAt`, `status`, `analysisSource`, `outlierAlerts`, `advancedSignals`, `deepReadme`, `compiledReadme`, `engineResults`, and (on cached loads) `_freshness`. `qualityScores.breakdown` maps each dimension name to `{score, reason}` —” start there when debugging surprising numbers. A complete annotated example is in [API-Reference](API-Reference).

### 44. How do I add a brand-new analysis engine?

Create `backend/engines/my_engine.py` subclassing the base class from `backend/engines/__init__.py`, then register it by adding an import at the bottom of `engines/__init__.py`:

```python
# backend/engines/my_engine.py
from . import Engine

class TestingEngine(Engine):
    name = 'testing'
    description = 'Evaluates test suite structure and coverage signals'
    version = '1.0.0'

    def analyze(self, repo):
        # repo['fileTree'] is a nested dict, repo['fileContents'] has manifests + README
        ...
        return {'score': score, 'maxScore': 100, 'findings': findings, 'details': {}}

# backend/engines/__init__.py (bottom)
from . import my_engine  # noqa: F401, E402
```

Registration is import-time; `run_all()`, `list_engines()`, and `GET /api/engines` pick it up automatically. To fold it into the engine composite, also update the weights in `analyzer.py`. Full data contracts are documented in [ENGINES.md](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/docs/ENGINES.md).

### 45. How do I add a technology pattern?

Append an entry to the pattern database in `backend/models/knowledge.py`:

```python
{'name': 'Svelte', 'category': 'framework',
 'patterns': ['svelte', 'sveltekit'], 'extensions': ['.svelte']}
```

`patterns` are matched case-insensitively against README text and manifest contents; `extensions` match file-tree filenames. Categories include language, framework, database, tool, and infrastructure. After adding patterns, run the tech-stack tests and consider whether the pattern needs an entry in the README-code consistency checker.

### 46. How do I run the test suite?

```bash
pytest                 # whole suite
pytest tests/test_engines.py -k flatten_tree -v   # targeted
pytest --cov=backend --cov-report=term-missing    # with coverage
```

CI (GitHub Actions) runs lint, tests with coverage, a security scan, and a build on every push and PR. Tests construct repo dicts inline —” they never call the GitHub API —” so the suite is fast and offline-safe.

### 47. What linting/formatting is enforced?

`ruff check backend/` must pass before submission, black formatting is the house style, and pre-commit hooks (black, ruff, mypy) are configured in the repo. Run them locally:

```bash
ruff check backend/
black backend/
pre-commit run --all-files
```

Lint failures are the most common reason a PR needs a follow-up commit —” run these before pushing.

### 48. Give me a tour of the project layout.

```text
backend/
  main.py               FastAPI app: middleware, security headers, exception handlers
  config.py             Env vars, paths, logging bootstrap
  schemas.py            Pydantic models (currently unwired —” see known issues)
  api/routes.py         Core REST endpoints
  api/auth_routes.py    JWT auth (register/login/saved repos)
  api/user_routes.py    Developer-intelligence user profiling
  services/github.py    Async GitHub client: caching (TTL 300s), retry, tree building
  services/analyzer.py  Orchestrator: composites, advanced signals, persistence
  engines/              4 pluggable engines + registry (run_all/list_engines)
  models/               local_ai, quality_scorer, reinforcement, self_healing,
                        summarizer, technologies, smell_detector, knowledge, ...
frontend/index.html     Framework-free SPA
workers/compact_train.py  Compact RL training loop
data/                   results/, checkpoints/, training/, logs/
```

Deeper architecture discussion lives in [Architecture](Architecture) and the Development-Guide.

### 49. How does caching behave?

Two independent layers. In-memory: `github.py` caches normalized-URL →’ repo payload for 300 seconds (`_CACHE_TTL`), so hammering analyze on the same repo doesn't burn quota. On disk: finished reports persist forever in `data/results/*.json` and are stamped `generatedAt`; anything older than 7 days (`STALE_THRESHOLD_DAYS`) is flagged stale via `validate_freshness()` but still served unless the caller passes `allow_stale=False`. `POST /api/report/refresh` bypasses both layers.

### 50. Does our own API have rate limiting?

Yes —” slowapi is wired in `main.py` keyed by client IP, and violations receive a structured 429 JSON (`{'detail': 'Rate limit exceeded...'}`) from a dedicated handler. This protects your token budget and CPU from runaway clients. When deploying behind a proxy, make sure the client IP seen by the limiter is the real one (forwarded-header handling) or all users share one bucket.

### 51. How should I integrate the analyzer into CI or automation?

Call `POST /api/analyze` from your pipeline against your own self-hosted instance, then gate on fields you care about —” e.g., fail the build if `qualityScores.security < 70`. Respect the compare endpoint's 5-repo cap, reuse the 5-minute cache window for repeated runs in one job, and prefer `POST /api/report/refresh` on scheduled jobs so nightly runs get fresh data. A webhook/GitHub App integration (auto-analyze on push) is on the roadmap under Phase 4.

---

## Category 5 —” Troubleshooting

### 52. I'm getting 403 errors from the GitHub API.

A 403 from `api.github.com` nearly always means rate-limit exhaustion: anonymous clients get 60 requests/hour per IP, and each analysis consumes roughly 8—“14 calls (repo, languages, tree, readme, contributors, commits, branches, manifests). Confirm with `curl -s https://api.github.com/rate_limit` —” if `remaining` is 0, wait for `reset` or add a `GITHUB_TOKEN` (5,000/hour) to `.env` and restart. Secondary causes: an expired/revoked token, a token pasted with trailing whitespace or quotes, or corporate proxy interception —” the response body usually distinguishes these ("rate limit exceeded" vs "Bad credentials").

### 53. I got a 429 from the analyzer itself —” is that the same thing?

No. 429 comes from the app's own slowapi limiter protecting your instance, while 403 comes from GitHub's quota. Back off and retry after a minute for 429; for 403 fix the token situation described above. If legitimate users trip 429 constantly behind a shared NAT or proxy, fix forwarded-header handling so IPs are distinguished properly instead of raising limits blindly.

### 54. Scores are stuck at exactly 50 on some dimension.

Exactly-50 means the corresponding engine found no usable input and returned its neutral fallback. Per-dimension clues: Git Intelligence 50 →’ commit data missing (older build, or the `/commits` call failed silently); Architecture 50 →’ file tree arrived empty; Security 50 →’ `fileContents` was empty so nothing was scanned. Check the report's `engineResults.<engine>.findings` and the breakdown `reason` strings, then verify your deployment matches current `main` —” several neutral-score bugs were fixed in v2.3.0.

### 55. Why am I getting old/stale reports?

Reports older than 7 days are flagged `isStale: true` but are still returned by default so the UI can render instantly. If you need freshness guarantees, pass `allow_stale=false` semantics via `GET /api/report/...`'s staleness fields in your own logic, or force `POST /api/report/refresh {"repoId": "owner/repo"}`. The compare endpoint already skips re-fetching only when the cached report is fresh; otherwise it re-analyzes and attaches `_previousReport` for delta views.

### 56. The app crashes on startup.

Work through the checklist: Python version (`python --version` ‰¥ 3.11), dependencies installed (`pip install -r requirements.txt`), port 3000 actually free, and `.env` parseable (watch for the BOM issue above —” a garbled token line can break naive parsers). Startup also creates `data/` subdirectories; a read-only working directory or permission-denied path will raise at import. Run `uvicorn backend.main:app --port 3000` without `--reload` to see the full traceback cleanly.

### 57. Port 3000 is already in use.

Another process owns the socket. On Windows find and kill it, or bind elsewhere:

```powershell
Get-NetTCPConnection -LocalPort 3000 | Select-Object OwningProcess
Stop-Process -Id <pid>
# or just:
uvicorn backend.main:app --port 8000
```

On Linux/macOS the equivalent is `lsof -i :3000` / `kill <pid>`. In Docker, remap instead: `docker compose up` with `"3001:3000"` in `docker-compose.yml`.

### 58. Analysis times out on huge repositories.

Repos with tens of thousands of files stress the recursive tree endpoint and downstream walkers. Retry once (transient GitHub slowness is common), and if it persists, check the outlier alerts logic —” >10,000 blobs is flagged as extreme. Mitigations: ensure you're not anonymously rate-limited (throttled responses inflate latency dramatically), keep the httpx timeout at its 30-second default, and consider excluding monster repos from automated batch runs.

### 59. The analysis returns empty or near-empty results.

Verify the URL is a real, public, non-empty GitHub repo (the regex accepts owner/name only). Empty trees happen with freshly created repos containing zero blobs —” expect `No source files detected` in `outlierAlerts` and floor-level complexity scores. Also check `analysisSource` in the report: `local-clone` indicates stars/forks/contributors were all zero, meaning community scoring ran in its capped local mode.

### 60. Browser calls fail with CORS errors.

The console will say something like "—has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header." That means your frontend origin isn't in `CORS_ORIGINS`. Add the exact scheme+host+port (e.g., `http://localhost:5173`) to `.env`, restart, and hard-refresh. Remember `allow_credentials=True` forbids wildcard origins, so listing `*` is not an option —” enumerate your origins explicitly.

### 61. My token in .env is being ignored.

Four usual culprits, in order of likelihood: (1) UTF-16/BOM encoding from PowerShell redirection —” rewrite with `utf8NoBOM`; (2) placeholder left in place —” the loader explicitly discards the literal string `your_github_token_here`; (3) quotes or whitespace baked into the value; (4) forgot to restart the server after editing `.env`, since config is read at import time. Quick probe: `curl -s -H "Authorization: token $TOKEN" https://api.github.com/rate_limit` should show `limit: 5000`.

### 62. Docker healthcheck reports `degraded`.

`GET /health` returns `degraded` when the SQLite connectivity probe fails while the app itself is up. Inside the container this usually means the mounted `data/` volume has wrong ownership for the non-root runtime user, or the DB file sits on a filesystem SQLite can't lock (some NFS mounts). Fix volume permissions (`chown -R 1000:1000 data/` on the host or matching UID in the image), and avoid NFS for the DB path. `docker compose logs app` shows the underlying exception.

---

## Category 6 —” Contributing

### 63. How do I make my first contribution?

Read [CONTRIBUTING.md](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/CONTRIBUTING.md), fork, branch (`feature/my-feature` or `fix/issue-123`), implement with tests, run `ruff check backend/` and `pytest`, then open a PR describing what and why. Issues tagged `good first issue` are scoped for newcomers; adding technology patterns or code-smell rules (both documented recipes in the guide) are the gentlest entry points. Maintainers aim to review within 3—“5 business days.

### 64. What's the commit message convention?

Conventional-ish `component: brief description`, lowercase, imperative, with an optional body explaining what and why:

```text
scorer: add trainable parameter for test coverage weight

fixes #42 where repos with high test coverage were under-scored
```

Reference issues with `#NNN` in the body, keep the subject line under ~72 characters, and one logical change per commit. Squash-friendly histories are appreciated but not mandated.

### 65. Do PRs need tests and docs?

Tests yes —” new features need new tests and bug fixes need a regression test that fails without the patch; the audit backlog (AGENTS.md Bug #4) tracks the long-term goal of full pipeline coverage. Docs yes whenever behavior, configuration, API shape, or setup steps change: touch README, `docs/`, or the relevant wiki page in the same PR. A PR that changes scoring must note expected score movements on the reference repos.

### 66. What does the review process look like?

Maintainers respond within 3—“5 business days with inline feedback; iterate until approval; a maintainer merges (usually squash). CI must be green —” lint, tests, security scan, build. Large or risky changes go through an issue-first design discussion; surprise refactors in mixed-purpose PRs are the most common rejection reason. Keep PRs focused: one feature or one fix.

### 67. Where do I ask questions or propose features?

Questions: open a GitHub Issue with the `question` label, or start a Discussion if one exists on the repo. Feature proposals: an issue with `enhancement` describing the problem, proposed behavior, and alternatives —” the [Roadmap](Roadmap) page shows where proposals fit into phases. For security matters, do **not** open a public issue; follow the disclosure process in [Policies](Policies).

### 68. Is there a code of conduct?

Yes —” be respectful; the project aims to stay welcoming to everyone (see CODE_OF_CONDUCT.md and the conduct section in [Policies](Policies)). Violations can be reported to the maintainers privately and are handled per the enforcement ladder described there.

---

> **Next steps:** [Home](Home) · [Scoring](Scoring) · [API-Reference](API-Reference) · [Configuration](Configuration) · [Roadmap](Roadmap)
>
> [Architecture](Architecture) · [Development-Guide](Development-Guide) · [Extending](Extending) · [Policies](Policies) · [Contributing](Contributing)
