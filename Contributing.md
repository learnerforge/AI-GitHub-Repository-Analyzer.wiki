# Contributing to AI GitHub Repository Analyzer

> **Welcome!** Thank you for your interest in contributing to the AI GitHub Repository
> Analyzer. Whether you are fixing a typo, reporting a bug, adding a new analysis
> engine, or redesigning part of the scoring pipeline — every contribution matters.
> This guide walks you through everything you need to know to become a productive
> contributor.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Ways to Contribute](#ways-to-contribute)
3. [Finding Work](#finding-work)
4. [Development Environment Setup](#development-environment-setup)
5. [Project Layout Orientation](#project-layout-orientation)
6. [Reporting Bugs](#reporting-bugs)
7. [Requesting Features](#requesting-features)
8. [Development Workflow](#development-workflow)
9. [Commit Message Convention](#commit-message-convention)
10. [Code Style Requirements](#code-style-requirements)
11. [Testing Requirements](#testing-requirements)
12. [Engine Development Guide](#engine-development-guide)
13. [API Endpoint Development Guide](#api-endpoint-development-guide)
14. [Documentation Requirements](#documentation-requirements)
15. [Pull Request Process](#pull-request-process)
16. [Review Process](#review-process)
17. [Community Guidelines](#community-guidelines)
18. [Recognition System](#recognition-system)
19. [Getting Help](#getting-help)
20. [FAQ](#faq)

---

## Code of Conduct

By participating in this project you agree to abide by our
[Code of Conduct](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/CODE_OF_CONDUCT.md).

The short version:

- **Be respectful.** Treat every community member with courtesy and empathy.
- **Be constructive.** Critique ideas and code, never people.
- **Be patient.** Everyone was a beginner once — including you.
- **Be welcoming.** We strive to keep this project a friendly space for everyone,
  regardless of background, experience level, or identity.

Violations can be reported privately to the maintainers. Reports are handled
confidentially and reviewed promptly.

---

## Ways to Contribute

There are many ways to improve the project beyond writing code:

| Contribution type | Difficulty | Where to start |
|---|---|---|
| Report bugs | Easy | [Issue tracker](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/issues) |
| Triage issues (reproduce, label, close duplicates) | Easy | Issue tracker |
| Improve documentation | Easy–Medium | `docs/`, `README.md`, this wiki |
| Add technology detection patterns | Easy | `backend/models/knowledge.py` |
| Add code smell rules | Easy–Medium | `backend/models/smell_detector.py` |
| Write or expand tests | Medium | `tests/` |
| Fix bugs | Medium | Issues labeled `bug` |
| Build new analysis engines | Medium–Hard | `backend/engines/` — see [Extending wiki page](Extending) |
| Add API endpoints | Medium | `backend/api/routes.py` — see [Extending wiki page](Extending) |
| Tune scoring weights & RL parameters | Hard | `backend/models/quality_scorer.py`, `workers/compact_train.py` |
| Improve the frontend UI | Medium | `frontend/index.html` |

**Non-code contributions are just as valuable.** A well-written bug report with exact
reproduction steps can save a maintainer hours. A documentation fix that clarifies a
confusing setup step helps hundreds of future users.

---

## Finding Work

Not sure what to work on? Try these approaches:

### Good First Issues

Issues labeled **`good first issue`** are scoped to be approachable for newcomers.
They usually touch one file, have a clear acceptance criterion, and include pointers
to the relevant code.

### Help Wanted

Issues labeled **`help wanted`** are confirmed bugs or features that maintainers have
prioritized but not yet started. These are ideal if you want your contribution merged
quickly.

### Your Own Ideas

You do not need an existing issue to contribute! If you found a bug yourself or have
a feature idea:

1. Search the issue tracker first — someone may have reported it already.
2. If no issue exists, open one (see [Reporting Bugs](#reporting-bugs) or
   [Requesting Features](#requesting-features)).
3. Wait for maintainer confirmation before investing significant time, especially
   for large features. This avoids wasted effort on something that may conflict
   with the project roadmap.

### Scratch Your Own Itch

Using the analyzer and hit something annoying? Fixing your own pain points produces
the highest-quality contributions because you deeply understand the problem.

---

## Development Environment Setup

### Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | **3.11+** | Required — the backend uses modern typing syntax (`dict[str, Any]`) |
| Git | Any recent version | For cloning, branching, and committing |
| GitHub token | Optional but strongly recommended | Raises the API limit from 60 to 5,000 requests/hour |

### Step 1 — Fork and Clone

Fork the repository on GitHub, then clone your fork locally:

```bash
git clone https://github.com/YOUR_USERNAME/AI-GitHub-Repository-Analyzer.git
cd AI-GitHub-Repository-Analyzer
```

Add the upstream remote so you can pull future changes from the main project:

```bash
git remote add upstream https://github.com/learnerforge/AI-GitHub-Repository-Analyzer.git
git fetch upstream
```

### Step 2 — Create a Virtual Environment

Creating an isolated environment prevents dependency conflicts with other Python
projects on your machine.

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (cmd):**

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

If you plan to run linters during development, also install `ruff`:

```bash
pip install ruff
```

### Step 4 — Configure Environment Variables

Copy the example environment file and fill in your token:

```bash
cp .env.example .env
```

Then edit `.env`:

```dotenv
GITHUB_TOKEN=ghp_your_personal_access_token_here
JWT_SECRET=change-me-in-production
LOG_LEVEL=INFO
```

**About the GitHub token:**

- Create one at <https://github.com/settings/tokens> — the default "public repo"
  read scope is sufficient.
- Without a token you get 60 API requests/hour (roughly 10 analyses). With a token
  you get 5,000/hour.
- **Never commit `.env`** — it is already listed in `.gitignore`, but double-check
  before committing anything with `git status`.

**About `JWT_SECRET`:** fine as-is for local development. If you ever deploy the
backend publicly, generate a strong secret:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### Step 5 — Start the Development Server

```bash
uvicorn backend.main:app --port 3000 --reload
```

The `--reload` flag enables hot-reload: any change to backend source files restarts
the server automatically. The API is now available at
<http://localhost:3000>, and interactive API docs (Swagger UI) at
<http://localhost:3000/docs>.

To serve the frontend, open `frontend/index.html` directly in a browser, or serve
it with any static file server pointed at `http://localhost:3000/api`.

### Step 6 — Verify Your Setup

Run the test suite and linter to confirm everything works:

```bash
pytest
ruff check backend/
```

Both should pass on a fresh clone. If either fails, see the troubleshooting table
below before filing an issue.

### Alternative: Run with Docker

If you prefer containers:

```bash
docker compose up --build
```

This builds the image and starts the stack on port **3000** with a persistent
`data/` volume (saved reports, checkpoints, training data).

### Setup Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'fastapi'` | Virtual environment not activated, or dependencies not installed | Activate `.venv`, re-run `pip install -r requirements.txt` |
| `403 rate limit exceeded` from GitHub | No `GITHUB_TOKEN` set, or token expired | Add/renew token in `.env`, restart server |
| Port 3000 already in use | Another process holds the port | Use `--port 3001`, or stop the conflicting process |
| `SyntaxError` mentioning `dict[str, ...]` | Python < 3.11 | Upgrade Python; verify with `python --version` |
| Tests fail with network errors | Tests should not require network — check proxy env vars | Unset `HTTP_PROXY`/`HTTPS_PROXY` and retry |

---

## Project Layout Orientation

Before making changes, spend five minutes orienting yourself. The most important
directories:

```
backend/
  main.py                FastAPI app, middleware, exception handlers
  config.py              Environment and path configuration
  schemas.py             Pydantic request/response models
  api/
    routes.py            REST endpoints (analyze, compare, search, reports)
    auth_routes.py       JWT auth endpoints (register, login, saved repos)
  services/
    analyzer.py          Analysis orchestrator, report assembly
    github.py            GitHub API client with caching and retry
  engines/
    __init__.py          Engine base class, registry, run_all()
    architecture.py      Architecture pattern detection
    security.py          Secret scanning, unsafe patterns
    dependency.py        Ecosystem and lockfile analysis
    git_intelligence.py  Commit analysis, bus factor
  models/
    local_ai.py          AI provider orchestrator, quality scoring entry point
    readme_processor.py  README extraction and cleaning
    deep_readme.py       20-level section quality analysis
    md_compiler.py       Markdown-to-HTML compilation
    summarizer.py        TextRank extractive summarization
    text_analyzer.py     NLP utilities
    technologies.py      Tech stack detection (147+ patterns)
    advanced_signals.py  Personality, completeness, risk scoring
    smell_detector.py    Code smell rule checks
    quality_scorer.py    Weighted quality scoring with trainable params
    reinforcement.py     Q-learning engine
    self_healing.py      Validation and retry logic
    knowledge.py         Technology pattern database
    auth.py              JWT token management
frontend/
  index.html             Single-page UI (HTML/CSS/JS)
workers/
  compact_train.py       Compact RL training script
docs/                    API reference, scoring docs, engine docs
wiki/                    Setup guides, FAQ, roadmap (in-repo copies)
data/                    Saved reports, checkpoints, training data
tests/                   pytest test suite
```

**Rule of thumb:** *engines* score one dimension of a repository;
*models/* modules transform raw data into signals; *services/analyzer.py*
orchestrates everything into a single report.

---

## Reporting Bugs

A great bug report contains everything a maintainer needs to reproduce the problem
on their own machine — nothing more, nothing less.

### When to File a Bug

File a bug when:

- The application crashes or returns an HTTP 500.
- A score is clearly wrong (e.g., a repo with zero stars gets community score 100).
- Something documented does not match actual behavior.
- Performance degrades unexpectedly.

Do **not** file a bug when:

- You want a new capability → use the feature request template instead.
- You are unsure whether behavior is intended → ask in an issue discussion first.

### Step-by-Step Walkthrough

1. **Search existing issues.** Your bug may already be reported. If it is, add a
   👍 reaction and any additional reproduction details rather than opening a duplicate.

2. **Open a new issue** using the **Bug Report** template. The title is
   pre-filled with the `[BUG] ` prefix — replace the empty suffix with a short,
   specific summary:
   - ✅ `[BUG] DependencyEngine reports missing lockfile for Cargo projects`
   - ❌ `[BUG] Scoring is broken`

3. **Fill in every template section.** The template asks for:

   | Field | What to write |
   |---|---|
   | **Describe the bug** | One or two clear sentences. State what happened and what should have happened. |
   | **To Reproduce** | Numbered steps starting from a clean state: which URL you analyzed, which button you clicked, what request you sent. Include exact API payloads when relevant. |
   | **Expected behavior** | What you expected, and why that expectation is reasonable (cite docs if applicable). |
   | **Screenshots** | Screenshots of UI problems; copy-pasted JSON for API problems (trim to the relevant portion). |
   | **Environment** | OS (e.g., Windows 11, macOS 14, Ubuntu 22.04), Python version (`python --version`), browser and version for frontend issues. |
   | **Additional context** | Anything else: when it started happening, workarounds you tried, suspected root cause. |

4. **Include reproduction artifacts where possible:**

   - The repository URL you analyzed.
   - The exact `curl` command or frontend action.
   - Backend log output (set `LOG_LEVEL=DEBUG` in `.env` for verbose logs).
   - The failing test, if you wrote one.

5. **Submit.** Maintainers apply the `bug` label automatically via the template.
   Someone will triage it, typically within a few days.

### Example of an Excellent Bug Report

> **[BUG] SecurityEngine misses AWS keys inside README code examples**
>
> **Describe the bug:** The security engine scans dependency manifests and README
> content, but AWS access keys formatted inside fenced code blocks in the README
> are not flagged.
>
> **To Reproduce:**
> 1. `POST /api/analyze` with `{"url": "https://github.com/example/demo-repo"}`
> 2. Inspect `engineScores.security.details.secretsFound`
> 3. Result: `0`, although README contains `AKIAIOSFODNN7EXAMPLE`
>
> **Expected behavior:** The key matches the `AKIA[0-9A-Z]{16}` pattern and should
> appear in findings.
>
> **Environment:** Ubuntu 22.04, Python 3.11.5, Firefox 121.
>
> **Additional context:** Suspect the README content is stripped of code blocks
> before reaching the engine.

---

## Requesting Features

Feature requests start conversations that shape the project's direction. Well-argued
requests with concrete use cases get implemented faster.

### Step-by-Step Walkthrough

1. **Check the roadmap and existing requests.** Browse open issues labeled
   `enhancement` and the wiki roadmap page. Duplicate or overlapping requests dilute
   support.

2. **Open a new issue** with the **Feature Request** template (`[FEATURE] ` prefix).
   Fill in each section:

   | Field | What to write |
   |---|---|
   | **Is your feature request related to a problem?** | Describe the pain point concretely: "I cannot compare two forks of the same project because..." Problems are more persuasive than solutions. |
   | **Describe the solution you'd like** | What should happen, from the user's perspective. Mockups and JSON sketches of API responses are gold. |
   | **Describe alternatives you've considered** | Other approaches, including workarounds you use today, and why they fall short. |
   | **Additional context** | Links to related projects, screenshots, prior discussions. |

3. **Scope realistically.** A request like "add a PerformanceEngine" is actionable.
   "Make the analyzer better" is not. If your idea is large, consider proposing it
   as a phased RFC-style issue with milestones.

4. **Engage with feedback.** Maintainers may suggest adjustments or ask questions.
   Responsive authors dramatically increase the chance their feature lands.

### From Request to Implementation

Once a maintainer labels your request `accepted`, you are welcome to implement it
yourself — just comment "I'd like to work on this" so it can be assigned to you.
See the [Extending wiki page](Extending) for implementation guides covering engines,
API endpoints, scoring dimensions, and frontend tabs.

---

## Development Workflow

### Branching Model

Work happens on feature branches derived from `main`:

```bash
git checkout main
git pull upstream main
git checkout -b feature/my-feature
```

Branch naming convention:

| Prefix | Use for | Example |
|---|---|---|
| `feature/` | New functionality | `feature/performance-engine` |
| `fix/` | Bug fixes | `fix/cargo-lockfile-detection` |
| `docs/` | Documentation-only changes | `docs/api-auth-examples` |
| `refactor/` | Restructuring without behavior change | `refactor/engine-registry` |
| `test/` | Test-only additions | `test/analyzer-pipeline` |

Keep branches **short-lived and focused**. One branch = one logical change.
A PR touching three unrelated features will be asked to split.

### Keeping Your Fork Up To Date

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

Rebase your active feature branch onto updated `main` if needed:

```bash
git checkout feature/my-feature
git rebase main
```

Resolve conflicts carefully — prefer rebasing over merging for a clean history.

### Making Changes

1. Make your edits, keeping each commit small and coherent.
2. Run the linter frequently: `ruff check backend/`
3. Run the tests frequently: `pytest`
4. Manually exercise the affected flow via the dev server before pushing.

---

## Commit Message Convention

The project uses a lightweight flavor of **Conventional Commits**:

```
component: brief description in imperative mood

Optional longer body explaining what and why.

Fixes #123
```

### Rules

1. **Start with a component prefix** — the area of the codebase touched:
   `scorer`, `engine`, `api`, `readme`, `auth`, `github`, `frontend`, `docs`,
   `deps`, `tests`.
2. **Use imperative mood**: "add", not "added" or "adds"
   ("add lockfile detection" reads naturally as *if applied, this commit will...*).
3. **Keep the subject ≤ 72 characters**, lowercase after the prefix, **no trailing
   period**.
4. **Separate subject from body with a blank line.**
5. **Explain the *why* in the body**, not the what — the diff already shows what
   changed. Context and rationale belong in the body.
6. **Reference issues**: `Fixes #42` auto-closes the issue on merge;
   `Refs #17` links without closing.
7. **Mark breaking changes** with `!` after the component
   (`api!: rename /analyze response field`) plus a `BREAKING CHANGE:` footer.

### Commit Types

While the project's convention centers on a `component:` prefix, align the verb
with the nature of the change:

| Change kind | Example |
|---|---|
| Bug fix | `engine: detect Cargo.lock in dependency health check` |
| New feature | `api: add GET /api/engines listing registered engines` |
| Refactor | `scorer: extract doc-repo weighting into personality weights` |
| Tests | `tests: cover flatten_tree list-format input` |
| Docs | `docs: document JWT_SECRET generation in setup guide` |
| Performance | `github: cache commit pages alongside tree fetches` |

### Real Examples From This Project

```
scorer: add trainable parameter for test coverage weight

fixes #42 where repos with high test coverage were under-scored
```

```
readme: strip mermaid code blocks before feature extraction

mermaid diagram lines like "A1[Assessment Tab]" were leaking
into the Key Features card because the fallback extraction path
scanned raw README text without filtering code blocks
```

### Anti-Patterns to Avoid

```
update stuff                  <- no component, no specificity
fixed the bug                 <- past tense, vague
WIP                           <- never push WIP commits to a PR; squash instead
Merged branch 'foo'           <- merge noise; maintainers handle merges
one thousand line dump        <- giant commits mixing unrelated changes
```

Tip: `git log --oneline` in this repository shows the house style in practice —
when in doubt, imitate it.

---

## Code Style Requirements

The project uses **[`ruff`](https://docs.astral.sh/ruff/)** as its sole linter.

### Running the Linter

```bash
ruff check backend/
```

Auto-fix safe violations:

```bash
ruff check backend/ --fix
```

**All PRs must pass `ruff check backend/` with zero errors.** CI runs the same
command; a red lint job blocks merge regardless of review status.

### Formatting Conventions

- **Line length:** keep lines under ~100 characters where practical.
- **Indentation:** 4 spaces, never tabs.
- **Quotes:** single quotes for strings, matching existing code
  (`f'{GITHUB_API}/repos/{owner}/{repo}'`).
- **Imports:** standard library first, then third-party, then local — grouped with
  blank lines between groups. Use `from __future__ import annotations` at the top
  of modules using modern type syntax.
- **Trailing commas** in multi-line collections make diffs cleaner.

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Functions, variables | `snake_case` | `_compute_docs_quality()` |
| Constants | `UPPER_SNAKE_CASE` | `SECRET_PATTERNS`, `ARCH_PATTERNS` |
| Classes | `PascalCase` | `ArchitectureEngine`, `SelfHealingLayer` |
| Modules | `snake_case`, short | `quality_scorer.py` |
| Private helpers | leading underscore | `_detect_monorepo()` |
| JSON/report keys | `camelCase` | `'sectionCount'`, `'overallScore'` |

Note the deliberate split: Python identifiers are snake_case, but serialized
report/API fields are camelCase to match the JavaScript frontend. Preserve this
boundary — never camelCase a Python function name or snake_case a report key.

### Type Hints

Public functions should carry type hints. Internal helpers benefit too, especially
where dicts flow between layers:

```python
def _compute_organization_score(file_paths: list[str]) -> dict: ...
async def analyze_repository(repo: dict) -> dict: ...
```

Use builtin generics (`list[str]`, `dict[str, Any]`) rather than `typing.List`.

### Docstrings and Comments

- Every module, public class, and non-obvious function gets a concise docstring.
- Comment **why**, not what. The scanner loop below needs no comment; a magic
  constant `20` does:

  ```python
  confidence = min(100, len(matches) * 20)   # each match adds 20% confidence
  ```

- Delete commented-out code entirely — git history remembers it.

### Error Handling

Follow existing patterns:

- Engines must **never raise** through `run_all()` — the registry catches
  exceptions per engine, but internal handling with graceful degradation is better.
- API routes translate domain failures into proper HTTP codes:
  `ValueError -> 400`, unexpected errors -> `500` with detail.
- Validate inputs early (Pydantic models with validators, e.g. the GitHub URL
  regex in `AnalyzeRequest`).

---

## Testing Requirements

Tests live in `tests/` and run with **pytest**.

### Running Tests

```bash
pytest                          # entire suite
pytest tests/test_engines.py    # single file
pytest -k "flatten"             # tests matching a keyword
pytest -v                       # verbose output
```

The suite must pass before any PR merges. It runs offline — tests build fixture
repo dictionaries directly instead of calling the GitHub API.

### Current Coverage Areas

| File | Covers |
|---|---|
| `tests/test_api.py` | Endpoint validation (missing/invalid URLs -> 400/422), route structure |
| `tests/test_engines.py` | `flatten_tree` (both dict and list formats), `run_all` behavior |
| `tests/test_user_analyzer.py` | User-profile scoring helper functions |
| `tests/test_utils.py` | `strip_markdown`, `count_files`, `detect_has_tests`, `detect_has_ci` |

Known gaps include end-to-end `analyze_repository()` coverage, the quality scorer,
and the self-healing layer — contributions here are extremely welcome.

### What Must Be Tested in a PR

| Change | Required tests |
|---|---|
| Bug fix | Regression test reproducing the original bug, then passing |
| New engine | Unit tests with realistic file trees, plus empty-input edge case |
| New endpoint | Validation failures (400/422) and success-path shape checks |
| Scoring change | Before/after score assertions on fixed fixtures |
| Refactor | Existing suite passes unchanged — add tests only for newly exposed seams |

### Writing Good Tests

Name tests descriptively; one behavior per test; assert on observable outputs:

```python
import pytest
from backend.engines.dependency import DependencyEngine


def test_dependency_health_accepts_python_lockfiles():
    repo = {
        'fileTree': {},
        'dependencyFiles': ['requirements.txt', 'poetry.lock'],
        'languages': {'Python': 9000},
    }
    result = DependencyEngine().score(repo)
    assert result['score'] > 0


def test_dependency_engine_handles_empty_repo():
    result = DependencyEngine().score({'fileTree': {}, 'dependencyFiles': []})
    assert result['maxScore'] == 100


@pytest.mark.parametrize('lockfile', [
    'package-lock.json', 'yarn.lock', 'pnpm-lock.yaml',
    'Cargo.lock', 'poetry.lock', 'go.sum',
])
def test_lockfile_recognition(lockfile):
    ...
```

Guidelines:

- **Arrange–Act–Assert.** Build the fixture, call one thing, assert one outcome.
- **No network, no sleeps.** If code under test performs I/O, inject fakes.
- **Deterministic scores.** Freeze randomness and time where scoring depends on them.
- **Edge cases first:** empty trees, missing keys, unicode paths, huge repos.

---

## Engine Development Guide

Engines are pluggable scorers that examine one dimension of a repository. The four
shipped engines — `architecture`, `security`, `git_intelligence`, and `dependency` —
are registered automatically at import time in `backend/engines/__init__.py`.

The minimum viable engine fits in a few dozen lines:

```python
from __future__ import annotations
from typing import Any
from . import Engine, register, flatten_tree


class MyEngine(Engine):
    name = 'my_engine'
    description = 'Analyzes my custom dimension'
    version = '1.0.0'

    def analyze(self, repo: dict[str, Any]) -> dict[str, Any]:
        paths = flatten_tree(repo.get('fileTree', {}))
        if not paths:
            return {'score': 0, 'maxScore': 100, 'findings': [], 'details': {}}
        # ... compute ...
        return {
            'score': total,          # 0..100
            'maxScore': 100,
            'findings': findings,    # list of {type, message, severity, score}
            'details': details,      # free-form evidence for the UI
        }


register(MyEngine())
```

Drop that file in `backend/engines/my_engine.py` and import it at the bottom of
`backend/engines/__init__.py` — the registry, error isolation in `run_all()`,
and report integration pick it up automatically.

**For the complete tutorial** — including a worked `PerformanceEngine` example,
wiring new data through `analyzer.py`, integrating with the composite score,
mermaid diagrams of the engine lifecycle, and best-practice checklists — see the
**[Extending wiki page](Extending)**.

---

## API Endpoint Development Guide

REST endpoints live in `backend/api/routes.py` (analysis domain) and
`backend/api/auth_routes.py` (authentication domain). Endpoints follow a consistent
shape:

```python
class MyRequest(BaseModel):
    url: str

    def model_post_init(self, __context: Any) -> None:
        if not re.match(r'^https?://(?:www\.)?github\.com/[^/]+/[^/]+', self.url):
            raise ValueError('URL must be a valid GitHub repository URL')


@router.post('/my-endpoint')
async def my_endpoint(req: MyRequest):
    try:
        ...
        return {'result': ...}
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

Conventions:

- Pydantic models validate request bodies; invalid input returns 422 automatically.
- Domain errors map to **400**, unexpected errors to **500** — never leak tracebacks
  without wrapping them in a detail string.
- Query parameters use `Query(...)` with bounds (`le=`, `ge=`) like
  `list_reports(limit: int = Query(50, le=100))`.
- Path parameters that may contain slashes (repo ids like `owner/name`) declare
  `{repo_id:path}`.

The step-by-step walkthrough — adding a request model, handler, tests, frontend
wiring, and documentation — lives in the **[Extending wiki page](Extending)**.

---

## Documentation Requirements

Documentation is part of "done." If your change affects any of the following, update
docs in the same PR:

| You changed... | You must update... |
|---|---|
| An API endpoint's request/response | `docs/API.md` |
| Scoring weights, formulas, or dimensions | `docs/SCORING.md` (or equivalent methodology doc) |
| Engine behavior or added an engine | `docs/ENGINES.md` |
| Setup, configuration, or environment variables | `README.md`, `.env.example`, relevant wiki page |
| Project structure (new top-level dirs/files) | `README.md` structure diagram, `CONTRIBUTING.md` layout section |
| Frontend tabs or visible UI | Screenshots in docs if stale |

### Doc Style

- Write for a competent developer unfamiliar with this codebase.
- Show, don't tell: runnable commands, real JSON samples, actual file paths.
- Keep code examples synchronized with reality — stale examples are worse than none.
- Markdown headings follow hierarchy (`#` page title, `##` major section, `###`
  subsection); fence code blocks with language tags.

### Wiki Pages

User-facing guides live both in-repo (`wiki/`) and on the GitHub wiki. Cross-link
liberally: the [Home](Home) page indexes all pages, and
[Contributing](Contributing)/[Extending](Extending) are the two anchors for
developer documentation.

---

## Pull Request Process

### Before Opening a PR — Self Checklist

- [ ] Branch is up to date with `upstream/main`
- [ ] `ruff check backend/` passes cleanly
- [ ] `pytest` passes fully
- [ ] New functionality has tests; bug fixes have regression tests
- [ ] Docs updated for any behavioral/config/API change
- [ ] Commits follow the convention and are logically organized
- [ ] No secrets, tokens, `.env` files, or large binaries staged
- [ ] You have re-read your own diff critically (self-review)

### The Lifecycle at a Glance

```mermaid
flowchart TD
    A[Fork repository] --> B[Create feature branch]
    B --> C[Implement changes]
    C --> D{ruff + pytest pass?}
    D -- No --> C
    D -- Yes --> E[Push to origin]
    E --> F[Open Pull Request]
    F --> G[CI runs lint + tests]
    G -- Failure --> H[Push fixes]
    H --> G
    G -- Success --> I[Maintainer review]
    I --> J{Changes requested?}
    J -- Yes --> K[Address feedback]
    K --> L[Re-request review]
    L --> I
    J -- No --> M[Approved]
    M --> N[Squash / merge to main]
    N --> O[Delete feature branch]
    O --> P[Contribution credited]
```

### Filling Out the PR Template

Every PR opens with the standard template. Here is how to complete each section well:

#### Description

Two to five sentences: **what** changed and **why**. Link related issues with
keywords (`Fixes #42`, `Closes #17`). For visual changes, embed before/after
screenshots. For API changes, paste a sample request/response pair.

#### Type of Change

Tick exactly what applies:

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to
      not work as expected)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)

Breaking changes additionally require a `BREAKING CHANGE:` note in the description
describing the migration path for users.

#### How Has This Been Tested?

Be specific. "Manual testing" alone is weak; describe the flows:

```markdown
- [x] Unit tests pass — `pytest` (62 passed)
- [x] Integration tests pass
- [x] Manual testing — analyzed fastapi/fastapi and an empty repo via
      POST /api/analyze; verified engine scores populate in the UI
```

#### Checklist

Tick honestly; reviewers verify each item:

- [ ] My code follows the project's style guidelines
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes

### PR Size Guidance

Aim for **under ~400 changed lines**. Larger PRs take exponentially longer to
review and hide bugs. If your work is bigger, slice it: land the foundation
(types, registry plumbing) first, then build on it in follow-up PRs.

### Draft PRs

Open a **draft PR** early when you want visibility or architectural feedback before
the work is review-ready. Mark it "Ready for review" when complete.

---

## Review Process

### Who Reviews

Per `.github/CODEOWNERS`, **@learnerforge** owns the entire tree and is the
automatic default reviewer on every PR:

```
*                   @learnerforge
/backend/           @learnerforge
/frontend/          @learnerforge
/.github/           @learnerforge
/Dockerfile         @learnerforge
/docker-compose.yml @learnerforge
/docs/              @learnerforge
*.md                @learnerforge
```

As the contributor roster grows, area-specific ownership entries will be added —
consistent, high-quality contributors to a directory may be invited to co-own it.

### Timeline

Maintainers aim to triage new PRs and begin review within **3–5 business days**.
Complex changes (new engines, scoring changes) may take longer due to careful
verification. If your PR has waited longer than a week without any response, a
polite comment nudging it is entirely appropriate.

### What Reviewers Look For

1. **Correctness** — does it do what it claims, including edge cases?
2. **Test coverage** — regression tests for fixes, unit tests for features.
3. **Style consistency** — linter-clean, follows house conventions.
4. **Scope discipline** — focused diff, no drive-by refactors mixed in.
5. **Documentation** — behavior changes reflected in docs.
6. **Security** — no committed secrets, no injection-prone patterns, safe defaults.

### Review Stages

| Stage | Meaning | Your move |
|---|---|---|
| Awaiting review | In maintainer queue | Wait; nudge after ~1 week |
| Changes requested | Feedback posted | Address every comment, push, re-request review |
| Re-review queued | Fixes pushed | Wait for re-check |
| Approved | Ready to merge | Nothing — maintainer merges |
| Closed | Withdrawn/superseded | Discuss before reopening |

### Responding to Feedback

- **Reply to every comment** — even just a thumbs-up or "done" — so reviewers can
  track resolution thread by thread.
- **Push fixes as new commits** during review; squash-merge tidies history later.
- **Disagree respectfully and explain.** Reviewers regularly change course when a
  contributor presents a compelling technical argument. "I kept X because Y — happy
  to switch if you feel strongly" resolves most debates.
- **Don't force-push mid-review** unless asked; it invalidates inline comments.

### Approval and Merge

One approval from a code owner is required. Maintainers merge using **squash
merge** for feature branches (keeping `main` linear) or regular merge for
multi-commit contributions where granular history carries meaning. After merge,
delete your feature branch — the PR reference preserves everything.

---

## Community Guidelines

### Communication Channels

| Channel | Best for |
|---|---|
| [GitHub Issues](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/issues) | Bugs, features, design discussions |
| Pull Requests | Code review and implementation dialogue |
| [Wiki](Home) | Long-form documentation and guides |

### Etiquette

- **Search before posting** — duplicated threads fragment discussion.
- **Stay on topic** — take tangents to separate issues.
- **Quote context** when replying deep in a thread.
- **Assume good faith.** Terse comments are efficiency, not hostility.
- **English is the project language**, but machine-assisted translation is fine —
  clarity of intent matters more than grammar.
- **No spam,** solicitation, or unrelated self-promotion.

### For First-Time Contributors

Nobody expects perfection on a first PR. Reviewers annotate generously and explain
conventions. Making mistakes in public takes courage; we reward the effort with
patient, constructive guidance.

---

## Recognition System

Contributions deserve visibility. The project recognizes contributors at several
levels:

### All Contributors

Every merged PR author is credited in the repository's contributor graph
automatically. Significant contributors (several accepted PRs, or one substantial
subsystem) are added to the README's **Contributors** section with a link to their
GitHub profile.

### Recognition Tiers

| Tier | Criteria | Perks |
|---|---|---|
| Core Contributor | Sustained contributions across multiple releases; deep ownership of a subsystem | Invited as PR reviewer for owned areas; listed in CODEOWNERS |
| Frequent Contributor | 5+ merged PRs or one major feature (e.g., a shipped engine) | Named in release notes; input on roadmap discussions |
| First-Time Contributor | First merged PR | Welcome mention in release notes; `good-first-issue` mentoring priority |

### Release Notes

Each release's notes thank external contributors by name and link their PRs.
Bug reporters who provide high-quality reproduction steps get shout-outs too —
great reports are contributions.

### Becoming a Maintainer

Long-term contributors who demonstrate sound judgment in reviews and consistent
availability may be invited to maintainer status: triage rights, direct push access
to protected branches, and a voice in project direction. There is no application —
keep contributing well and the invitation finds you.

---

## Getting Help

- **Questions:** open a [GitHub Issue](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/issues)
  describing what you tried, expected, and observed.
- **Documentation:** browse the [wiki Home](Home) page for the full index —
  setup, scoring methodology, engine architecture, extending guides.
- **In-repo docs:** [docs/](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/tree/main/docs)
  holds the API reference and scoring/engine deep-dives.
- **Interactive API exploration:** run the server and open
  <http://localhost:3000/docs> for live Swagger UI.

When asking for help, always include: what you tried, what you expected, what
happened, and your environment. Questions that show effort get faster, better answers.

---

## FAQ

**Q: Do I need a GitHub token to develop?**

Technically no — but unauthenticated API limits (60 req/hour) exhaust quickly while
testing. Set `GITHUB_TOKEN` in `.env` for a sane development experience. Tests do
not need a token; they run offline against fixtures.

**Q: Which Python version should I use?**

3.11 or newer. The codebase relies on modern typing syntax and stdlib improvements.

**Q: Can I work on an issue already assigned to someone?**

Assigned issues are spoken for. Look for unlabeled or unassigned items, or propose
a different angle on the same problem.

**Q: My PR has been sitting for over a week. What do I do?**

Comment politely asking for review. Maintainers juggle many responsibilities; a
nudge is helpful, not rude.

**Q: How do I add a whole new analysis engine?**

See the [Extending page](Extending) — it contains a complete worked example with
registration, composite-score integration, tests, and diagrams of the pipeline.

**Q: Are there rules about adding dependencies?**

Yes. Prefer the standard library. New third-party packages require justification in
the PR description (what they provide, maintenance status, license compatibility)
and belong in `requirements.txt` with pinned versions.

**Q: Can I contribute frontend changes? I noticed it's a single HTML file.**

Yes — `frontend/index.html` intentionally stays dependency-free (vanilla
HTML/CSS/JS). Tabs are plain `<div>` sections toggled by the `switchTab()`
function. See the [Extending page](Extending) for the tab-adding walkthrough.

**Q: Where do saved reports go?**

`data/results/{owner}-{repo}.json`. The directory is gitignored — never commit
analysis output.

---

> **Next steps:** [Home](Home) · [Development-Guide](Development-Guide) · [Extending](Extending) · [Policies](Policies) · [Architecture](Architecture)
>
> [Scoring](Scoring) · [API-Reference](API-Reference) · [Configuration](Configuration) · [FAQ](FAQ) · [Roadmap](Roadmap)
