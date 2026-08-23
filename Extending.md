# Extending the AI GitHub Repository Analyzer

> This page is the developer's guide to **extending** the analyzer: adding new
> analysis engines, API endpoints, scoring dimensions, frontend tabs, AI providers,
> and even entirely new source-control data sources. Everything here builds on the
> same small set of stable interfaces —” read the [architecture overview](#architecture-overview)
> first, then jump to the section you need.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Extension Points Map](#extension-points-map)
3. [The Repo Data Contract](#the-repo-data-contract)
4. [Adding a New Engine](#adding-a-new-engine)
   - [Step 1 —” Design the dimension](#step-1--design-the-dimension)
   - [Step 2 —” Create the engine module](#step-2--create-the-engine-module)
   - [Step 3 —” Full example: PerformanceEngine](#step-3--full-example-performanceengine)
   - [Step 4 —” Register the engine](#step-4--register-the-engine)
   - [Step 5 —” Wire new data into the pipeline](#step-5--wire-new-data-into-the-pipeline)
   - [Step 6 —” Integrate with the composite score](#step-6--integrate-with-the-composite-score)
   - [Step 7 —” Surface results in reports and UI](#step-7--surface-results-in-reports-and-ui)
   - [Step 8 —” Test the engine](#step-8--test-the-engine)
5. [Engine Interface Reference](#engine-interface-reference)
6. [Pipeline Diagrams](#pipeline-diagrams)
   - [Engine lifecycle](#engine-lifecycle)
   - [API request pipeline](#api-request-pipeline)
   - [Scoring pipeline](#scoring-pipeline)
7. [Adding a New API Endpoint](#adding-a-new-api-endpoint)
8. [Adding a New Scoring Dimension](#adding-a-new-scoring-dimension)
9. [Adding a New Frontend Tab](#adding-a-new-frontend-tab)
10. [Custom AI Providers](#custom-ai-providers)
11. [Custom Data Sources](#custom-data-sources)
    - [GitLab adapter example](#gitlab-adapter-example)
12. [OpenCode Plugin System](#opencode-plugin-system)
13. [Best Practices](#best-practices)
14. [Checklists](#checklists)

---

## Architecture Overview

The analyzer is a layered pipeline. Raw repository metadata flows in from a data
source, gets normalized into a common **repo dictionary**, then fans out through two
independent scoring paths —” an AI/heuristics path and the pluggable **engine
registry** —” before being assembled into a single JSON report.

```mermaid
flowchart LR
    subgraph Sources["Data sources"]
        GH[GitHub REST API]
        GL[GitLab adapter<br>optional]
        OTHER[Any adapter producing<br>a repo dict]
    end

    subgraph Normalize["Normalization"]
        FETCH["fetch_repo_info()<br>backend/services/github.py<br>cache + retry"]
        ENRICH["analyze_repository()<br>engine_enriched dict"]
    end

    REPO[(repo dict)]

    subgraph ScoreA["AI / heuristics path"]
        AI["LocalAIProvider.analyze()"]
        QS["compute_quality_scores()<br>weighted dimensions"]
        ADV["advanced_signals<br>personality, risk, completeness"]
    end

    subgraph ScoreB["Engine path"]
        REG["run_all() registry<br>backend/engines/__init__.py"]
        E1[ArchitectureEngine]
        E2[SecurityEngine]
        E3[GitIntelligenceEngine]
        E4[DependencyEngine]
        EN(("Your engine<br>plugs in here"))
    end

    REPORT["Report assembly<br>final_overall =<br>0.70 * corrected_overall<br>+ 0.30 * engine_composite"]

    SAVE[("data/results/<br>{owner}-{repo}.json")]
    API["REST API<br>backend/api/routes.py"]
    UI["Frontend tabs<br>frontend/index.html"]

    GH --> FETCH --> REPO
    GL -.-> REPO
    OTHER -.-> REPO
    REPO --> ENRICH
    ENRICH --> AI --> QS --> REPORT
    ENRICH --> ADV --> REPORT
    ENRICH --> REG
    REG --> E1 & E2 & E3 & E4 & EN
    E1 & E2 & E3 & E4 & EN --> REPORT
    REPORT --> SAVE --> API --> UI
```

### The four shipped engines

| Engine | Name key | What it measures |
|---|---|---|
| `ArchitectureEngine` | `architecture` | Folder organization, architecture patterns (MVC, clean, hexagonal, DDD, monorepo), framework conventions |
| `SecurityEngine` | `security` | Hardcoded secrets, unsafe code patterns (`eval()`, `pickle.loads`, SQL string concat...) |
| `GitIntelligenceEngine` | `git_intelligence` | Commit hygiene, conventional-commit ratio, bus factor, branch activity |
| `DependencyEngine` | `dependency` | Ecosystem detection, lockfile presence, manifest health |

Each is self-contained in `backend/engines/<name>.py` and registers itself at import
time via the last lines of `backend/engines/__init__.py`.

---

## Extension Points Map

| Extension point | File(s) | Difficulty | Typical use case |
|---|---|---|---|
| **New engine** | `backend/engines/<name>.py` | Medium | Score a new dimension (performance, accessibility, licensing...) |
| **New API endpoint** | `backend/api/routes.py` | Low—“Medium | Expose new queries or operations over HTTP |
| **New scoring dimension** | `backend/models/quality_scorer.py` | Medium—“Hard | Add trainable weight to the RL-tuned composite |
| **New frontend tab** | `frontend/index.html` | Low | New visualization or user workflow |
| **New technology patterns** | `backend/models/knowledge.py` | Easy | Teach the tech-stack detector about new tools |
| **New code smell rule** | `backend/models/smell_detector.py` | Easy | Detect new anti-patterns |
| **New AI provider** | `backend/models/local_ai.py` (interface) | Medium | Swap in an LLM-backed scorer |
| **New data source** | new module under `backend/services/` | Hard | Support GitLab, Bitbucket, Gitea... |
| **RL parameter** | `PARAM_DEFS` in `quality_scorer.py` | Medium | Add tunable knobs for training |

All extension points are optional add-ons —” none require modifying the core loop in
`analyzer.py` except where explicitly noted below.

---

## The Repo Data Contract

Everything downstream consumes a plain Python dictionary. Knowing its exact shape is
the prerequisite for every extension. `fetch_repo_info()` produces:

```python
{
    # identity
    'id': int,
    'name': str,
    'fullName': 'owner/repo',
    'description': str,
    'url': str,

    # popularity / activity metadata
    'stars': int,
    'forks': int,
    'watchers': int,
    'openIssues': int,
    'topics': ['python', 'cli', ...],
    'license': 'MIT' or '',
    'pushedAt': '2026-01-15T10:00:00Z',
    'createdAt': '...',
    'defaultBranch': 'main',

    # content
    'languages': {'Python': 48231, 'TypeScript': 12204},
    'readmeContent': '<raw markdown>',
    'contributors': [{'login': ..., 'contributions': int}, ...],

    # structural
    'fileTree': [                       # nested LIST of nodes
        {'name': 'src', 'path': 'src', 'type': 'tree',
         'children': [{'name': 'main.py', 'path': 'src/main.py',
                       'type': 'blob', 'size': 1234}]},
    ],
    'dependencyFiles': {                # filename -> raw text
        'requirements.txt': 'fastapi>=0.100\n...',
        'package.json': '{ ... }',
    },

    # git intelligence
    'commits': [ ...GitHub-style commit objects... ],
    'branches': {'count': int, 'default': str, 'names': [...]},
}
```

Two important transformations happen inside `analyze_repository()` before engines
run —” this produces the **`engine_enriched`** dictionary that `run_all()` receives:

```python
engine_enriched = {
    **repo,
    'fileTree': _nodes_to_dict(ft),      # converted to nested DICT format
    'fileContents': {
        **repo.get('dependencyFiles', {}),
        'README.md': readme,             # security engine scans README too
    },
    'dependencyFiles': list(repo.get('dependencyFiles', {}).keys()),  # now names only
    'licenses': {'repo': repo.get('license', '')},
    'commits': repo.get('commits', []),
    'branches': repo.get('branches', {}),
}
```

Note the deliberate format changes your engine must tolerate:

- `fileTree` arrives at engines as a **dict-of-dicts** (`{'src': {'main.py': 1234}}`),
  but the raw repo dict carries the **list-of-nodes** format. Always access trees
  through `flatten_tree()`, which accepts *both* formats.
- `dependencyFiles` becomes a plain **list of filenames** —” file bodies moved to
  `fileContents`.

---

## Adding a New Engine

This is the flagship extension. We will walk through building a complete
**`PerformanceEngine`** that scores a repository's performance hygiene: build
tooling, caching configuration, image optimization, and performance-related CI.
Every step generalizes to any engine you want to build.

### Step 1 —” Design the dimension

Before writing code, answer four questions:

| Question | Our answer for PerformanceEngine |
|---|---|
| **What signals live in already-fetched data?** | File names (`vite.config.ts`, `webpack.config.js`, `next.config.js`), dependency manifests (`lighthouse`, `compression`), CI configs, `nginx.conf`, service-worker files |
| **What is the scoring model?** | Weighted sub-scores: build tooling 30%, tooling detection 25%, caching 20%, assets 25% |
| **What findings help users?** | "No bundler config found", "Lighthouse CI configured", "Image-heavy repo without modern formats" |
| **What does an empty repo score?** | 0 with no findings (mirroring `ArchitectureEngine`) |

Keep the design *deterministic and offline*: engines only see what
`fetch_repo_info()` already fetched. If your dimension needs new API data (e.g.,
workflow run timings), also plan a change in `backend/services/github.py` and the
wiring step below.

### Step 2 —” Create the engine module

Create `backend/engines/performance.py`. Follow the structural conventions of
`architecture.py`: module-level pattern constants, small pure helper functions,
then the engine class, then self-registration at the bottom.

### Step 3 —” Full example: PerformanceEngine

Here is the complete, working engine:

```python
from __future__ import annotations

import re
from typing import Any

from . import Engine, register, flatten_tree

# --- Pattern tables ---------------------------------------------------------

BUNDLER_PATTERNS: dict[str, list[str]] = {
    'vite': [r'(?:^|/)vite\.config\.(?:ts|js|mjs)$'],
    'webpack': [r'(?:^|/)webpack\.config\.(?:ts|js|mjs)$',
                r'(?:^|/)webpack\.[^.]+\.config\.js$'],
    'next': [r'(?:^|/)next\.config\.(?:ts|js|mjs)$'],
    'rollup': [r'(?:^|/)rollup\.config\.(?:ts|js|mjs)$'],
    'esbuild': [r'(?:^|/)esbuild\.config\.(?:ts|js|mjs)$'],
    'parcel': [r'(?:^|/)\.parcelrc$'],
}

PERF_TOOLING_PATTERNS: list[dict] = [
    {'name': 'Lighthouse CI', 'pattern': r'lighthouserc|lighthouse-ci', 'score': 15},
    {'name': 'Bundle analyzer', 'pattern': r'bundle-?analyzer|size-limit', 'score': 10},
    {'name': 'Compression middleware', 'pattern': r'compression|brotli|zopfli', 'score': 10},
    {'name': 'PWA / service worker', 'pattern': r'service[-_]?worker|sw\.js|workbox', 'score': 8},
    {'name': 'CDN config', 'pattern': r'cloudflare|fastly|cloudfront|cdn', 'score': 6},
]

CACHING_PATTERNS: list[dict] = [
    {'name': 'HTTP cache headers config', 'pattern': r'cache-control|max-age', 'score': 12},
    {'name': 'Redis / memcached', 'pattern': r'redis|ioredis|memcache', 'score': 10},
    {'name': 'Nginx proxy cache', 'pattern': r'proxy_cache|nginx\.conf', 'score': 8},
]

IMAGE_EXTENSIONS = ('.png', '.jpg', '.jpeg', '.gif', '.bmp', '.webp', '.avif')


def _detect_bundlers(file_paths: list[str]) -> list[dict]:
    found = []
    for name, patterns in BUNDLER_PATTERNS.items():
        matches = [p for p in patterns
                   for f in file_paths if re.search(p, f, re.IGNORECASE)]
        if matches:
            found.append({'tool': name, 'matches': matches[:3]})
    return found


def _match_tools(file_paths: list[str], dep_files: list[str],
                 patterns: list[dict]) -> list[dict]:
    corpus = file_paths + dep_files + [f.lower() for f in dep_files]
    hits = []
    for rule in patterns:
        if any(re.search(rule['pattern'], f, re.IGNORECASE) for f in corpus):
            hits.append({'name': rule['name'], 'score': rule['score']})
    return hits


def _image_stats(file_paths: list[str]) -> dict:
    images = [f for f in file_paths if f.lower().endswith(IMAGE_EXTENSIONS)]
    modern = [f for f in images if f.lower().endswith(('.webp', '.avif'))]
    return {
        'count': len(images),
        'modernFormats': len(modern),
        'modernRatio': round(len(modern) / len(images) * 100) if images else 100,
    }


class PerformanceEngine(Engine):
    name = 'performance'
    description = ('Scores repository performance hygiene: '
                   'build tooling, caching, assets')
    version = '1.0.0'

    def analyze(self, repo: dict[str, Any]) -> dict[str, Any]:
        file_tree = repo.get('fileTree', {})
        dep_files = repo.get('dependencyFiles', [])
        file_paths = flatten_tree(file_tree)

        if not file_paths:
            return {'score': 0, 'maxScore': 100, 'findings': [], 'details': {}}

        # --- Gather signals -------------------------------------------
        bundlers = _detect_bundlers(file_paths)
        tooling = _match_tools(file_paths, dep_files, PERF_TOOLING_PATTERNS)
        caching = _match_tools(file_paths, dep_files, CACHING_PATTERNS)
        images = _image_stats(file_paths)

        # --- Sub-scores -------------------------------------------------
        bundler_score = 100 if len(bundlers) == 1 else (
            60 if len(bundlers) > 1 else 0)
        tool_score = min(100, sum(t['score'] for t in tooling))
        cache_score = min(100, sum(c['score'] for c in caching))
        image_score = images['modernRatio'] if images['count'] else 70

        total = round(
            bundler_score * 0.30 +
            tool_score * 0.25 +
            cache_score * 0.20 +
            image_score * 0.25
        )
        total = max(0, min(100, total))

        # --- Findings ----------------------------------------------------
        findings = []
        if not bundlers:
            findings.append({
                'type': 'no_bundler',
                'message': 'No JavaScript bundler config detected '
                           '(vite, webpack, next, rollup...)',
                'severity': 'warning',
                'score': 20,
            })
        elif len(bundlers) > 1:
            names = ', '.join(b['tool'] for b in bundlers)
            findings.append({
                'type': 'multiple_bundlers',
                'message': f'Multiple bundler configs found ({names})',
                'severity': 'info',
                'score': 60,
            })
        for t in tooling:
            findings.append({
                'type': 'perf_tooling_detected',
                'message': f'{t["name"]} configured',
                'severity': 'info',
                'score': t['score'],
            })
        if not caching:
            findings.append({
                'type': 'no_caching_layer',
                'message': 'No caching configuration detected',
                'severity': 'warning',
                'score': 30,
            })
        if images['count'] >= 10 and images['modernRatio'] < 30:
            findings.append({
                'type': 'legacy_image_formats',
                'message': f'{images["count"]} images but only '
                           f'{images["modernRatio"]}% use WebP/AVIF',
                'severity': 'warning',
                'score': 40,
            })

        return {
            'score': total,
            'maxScore': 100,
            'findings': findings,
            'details': {
                'bundlers': bundlers,
                'tooling': tooling,
                'caching': caching,
                'images': images,
                'subScores': {
                    'bundlerScore': bundler_score,
                    'toolingScore': tool_score,
                    'cachingScore': cache_score,
                    'imageScore': image_score,
                },
            },
        }


register(PerformanceEngine())
```

Key design decisions worth imitating:

1. **Pattern tables as module constants** —” easy to extend, easy to unit-test, easy
   for other developers to add patterns via PR (like `ARCH_PATTERNS` and
   `SECRET_PATTERNS`).
2. **Guard clause first**: an empty tree returns the zero-score shape immediately.
3. **Pure helper functions** take plain lists/dicts —” trivially testable without
   instantiating the engine.
4. **Clamped final score** (`max(0, min(100, ...))`) so nothing escapes the
   contract range.
5. **Findings carry actionable messages** with severity values from the existing
   vocabulary (`critical`, `high`, `medium`, `low`, `warning`, `info`).

### Step 4 —” Register the engine

Append one import line at the bottom of `backend/engines/__init__.py`, alongside the
existing registrations:

```python
from . import architecture  # noqa: F401, E402
from . import security  # noqa: F401, E402
from . import git_intelligence  # noqa: F401, E402
from . import dependency  # noqa: F401, E402
from . import performance  # noqa: F401, E402     <-- new
```

The `register(PerformanceEngine())` call at module import time inserts it into the
registry; from this moment `run_all()` executes it on every analysis and
`list_engines()` reports `'performance'`.

Registration keys off the class-level `name` attribute, so keep it stable —” it
becomes the key in report JSON (`engineScores.performance`) and any composite
calculation.

### Step 5 —” Wire new data into the pipeline

Our example needed **no new data** —” everything derives from `fileTree` and
`dependencyFiles`, which are already delivered to every engine via
`engine_enriched`.

If your engine needs data that is *not* fetched today (say, GitHub Actions run
timings), you must:

1. Add the fetch to `fetch_repo_info()` in `backend/services/github.py`,
2. Include it in the returned result dict (e.g., `'workflowRuns': [...]`),
3. Confirm the key survives into `engine_enriched` —” the `{**repo, ...}` spread
   forwards every key automatically, so this usually just works.

Be frugal: every extra request costs rate-limit budget (60/hr unauthenticated,
5,000/hr with a token). Prefer deriving signals from data already collected.

### Step 6 —” Integrate with the composite score

By default a newly registered engine runs in `run_all()` but does **not** affect the
final overall score. The composite lives in `backend/services/analyzer.py`:

```python
arch_score = engine_results.get('architecture', {}).get('score', 50)
sec_score = engine_results.get('security', {}).get('score', 50)
git_score = engine_results.get('git_intelligence', {}).get('score', 50)
dep_score = engine_results.get('dependency', {}).get('score', 50)
engine_composite = round(arch_score * 0.30 + sec_score * 0.25
                         + git_score * 0.20 + dep_score * 0.25)
final_overall = round(corrected_overall * 0.70 + engine_composite * 0.30)
```

To include performance, renormalize the weights so they still sum to 1.0:

```python
perf_score = engine_results.get('performance', {}).get('score', 50)
engine_composite = round(
    arch_score * 0.25 + sec_score * 0.22 + git_score * 0.18
    + dep_score * 0.20 + perf_score * 0.15
)
```

Also expose it in the saved quality-scores block so reports carry it explicitly:

```python
quality_scores = {
    ...
    'performance': perf_score,   # alongside architecture / gitIntelligence / etc.
}
```

> **Weight-change policy:** altering composite weights shifts scores for every
> repository, which breaks historical comparisons. Discuss weight changes in an
> issue first, and call the change out prominently in the PR and release notes.

### Step 7 —” Surface results in reports and UI

Reports serialize whatever you put in the engine result. Results arrive in the
report under `engineScores.<name>`:

```json
{
  "engineScores": {
    "architecture": {"engine": "architecture", "score": 72, "findings": [], "details": {}},
    "performance": {"engine": "performance", "score": 64, "findings": [], "details": {}}
  }
}
```

Minimal rendering snippet following the frontend's vanilla-JS style:

```javascript
function renderPerformanceCard(report) {
  var perf = (report.engineScores || {}).performance;
  if (!perf) return;
  document.getElementById('perf-score').textContent = perf.score + '/100';
  document.getElementById('perf-findings').innerHTML =
    (perf.findings || []).map(function (f) {
      return '<li class="finding severity-' + f.severity + '">' + f.message + '</li>';
    }).join('');
}
```

### Step 8 —” Test the engine

Add cases to `tests/test_engines.py`. Cover the happy path, the empty path, and
each finding branch:

```python
from backend.engines import get_engine, run_all


def test_performance_engine_detects_vite_and_lighthouse():
    repo = {
        'fileTree': {'vite.config.ts': 800, 'src': {'main.ts': 500}},
        'dependencyFiles': ['package.json', '.lighthouserc.json'],
    }
    result = get_engine('performance').score(repo)
    assert 0 < result['score'] <= 100
    messages = [f['message'] for f in result['findings']]
    assert any('Lighthouse CI' in m for m in messages)


def test_performance_engine_empty_tree_scores_zero():
    result = get_engine('performance').score({'fileTree': {}, 'dependencyFiles': []})
    assert result['score'] == 0
    assert result['findings'] == []


def test_performance_engine_flags_missing_caching():
    repo = {'fileTree': {'src': {'index.js': 10}}, 'dependencyFiles': []}
    result = get_engine('performance').score(repo)
    types = [f['type'] for f in result['findings']]
    assert 'no_caching_layer' in types


def test_run_all_includes_performance():
    results = run_all({'fileTree': {}, 'dependencyFiles': []})
    assert 'performance' in results
    assert results['performance']['maxScore'] == 100
```

Then verify the whole suite still passes:

```bash
pytest tests/test_engines.py
ruff check backend/
```

---

## Engine Interface Reference

Everything an engine author needs, straight from `backend/engines/__init__.py`.

### The `Engine` base class

```python
class Engine:
    name: str = ''                 # unique registry key, e.g. 'performance'
    description: str = ''          # one-line human description
    version: str = '1.0.0'         # semver of the engine itself

    def analyze(self, repo: dict[str, Any]) -> dict[str, Any]:
        """Must be overridden. Returns the full analysis payload."""
        raise NotImplementedError

    def score(self, repo: dict[str, Any]) -> dict[str, Any]:
        """Wraps analyze() and projects it onto the wire format."""
        result = self.analyze(repo)
        return {
            'engine': self.name,
            'score': result.get('score', 0),
            'maxScore': result.get('maxScore', 100),
            'findings': result.get('findings', []),
            'details': result.get('details', {}),
        }
```

Override `analyze()`; almost never override `score()`.

### The `analyze()` return contract

| Key | Type | Meaning |
|---|---|---|
| `score` | int 0—“100 | The dimension score; clamped by convention, never negative |
| `maxScore` | int | Always `100` today; kept explicit for future flexibility |
| `findings` | list of dicts | Evidence items consumed by the UI |
| `details` | dict | Free-form structured evidence (sub-scores, matches, counts) |

Finding schema (extra fields are permitted and preserved):

| Field | Type | Values seen in shipped engines |
|---|---|---|
| `type` | str | snake_case identifier, e.g. `'secret'`, `'no_architecture'` |
| `message` | str | Human-readable sentence |
| `severity` | str | `'critical'`, `'high'`, `'medium'`, `'low'`, `'warning'`, `'info'` |
| `score` | int | Contribution of this finding toward the dimension score |

Security-specific findings additionally carry `file`, `line`, `match`, `context`,
and `secret_type`.

### Registry functions

```python
register(engine)     # insert into registry keyed by engine.name
get_engine(name)     # -> Engine or None
list_engines()       # -> list[str] of registered names, insertion order
run_all(repo)        # -> {name: scored-result} for every registered engine
```

`run_all()` provides **error isolation**: if any engine raises, that engine's slot
becomes `{'engine': name, 'score': 0, 'maxScore': 100,
'findings': [{'type': 'error', 'message': ...}], 'details': {}}` and the remaining
engines still run. A buggy third-party engine can therefore degrade one dimension
without taking down an entire analysis.

---

## Pipeline Diagrams

Three views of how a request becomes a scored report. Use them to locate the exact
seam your extension hooks into.

### Engine lifecycle

What happens inside `run_all()` for every analysis:

```mermaid
sequenceDiagram
    participant AN as analyze_repository()
    participant RA as run_all()
    participant RG as Registry (_registry)
    participant E as YourEngine
    participant R as Report

    AN->>AN: build engine_enriched dict<br>(fileTree to dict, fileContents, ...)
    AN->>RA: run_all(engine_enriched)
    loop over every registered engine
        RA->>RG: next engine by insertion order
        RG-->>E: engine instance
        E->>E: analyze(repo)
        alt success
            E-->>RA: {score, maxScore, findings, details}
        else exception
            E--xRA: caught -> score 0,<br>finding type 'error'
        end
        RA->>R: results[engine.name] = score(...)
    end
    RA-->>AN: engine_results dict
    AN->>R: composite weights applied<br>(arch .30 / sec .25 / git .20 / dep .25)
```

### API request pipeline

The full journey of `POST /api/analyze`:

```mermaid
flowchart TD
    A["Client (frontend / curl)"] --> B["FastAPI middleware<br>backend/main.py: CORS + error handlers"]
    B --> C{"Pydantic validation<br>(AnalyzeRequest)"}
    C -- "invalid URL shape" --> C1["422 Unprocessable Entity"]
    C -- ok --> D["route handler<br>backend/api/routes.py"]
    D --> E["fetch_repo_info(url)<br>backend/services/github.py"]
    E --> F{"in-memory cache hit<br>(_repo_cache, TTL)?"}
    F -- yes --> H["normalized repo dict"]
    F -- no --> G["GitHub REST calls:<br>repo meta, languages, git tree,<br>README, contributors,<br>commits x2 pages, branches,<br>dependency manifests"]
    G --> G1{"rate limited / transient error?"}
    G1 -- yes --> G2["retry with backoff"]
    G2 --> G
    G1 -- no --> H
    H --> I["analyze_repository(repo)<br>AI path + engines path"]
    I --> J["_save_report()<br>data/results/{owner}-{repo}.json"]
    J --> K["200 {'report': ...}"]
    D -- "ValueError" --> L["400 with detail"]
    D -- "unexpected" --> M["500 with detail"]
```

### Scoring pipeline

How the two scoring paths merge into one overall number:

```mermaid
flowchart TB
    subgraph Inputs["ai_input"]
        README["readme (truncated to 20k)"]
        LANGS["languages"]
        TREE["fileTree (raw list format)"]
        DEPS["dependencyFiles"]
        META["topics, stars, forks,<br>contributors, pushedAt"]
    end

    subgraph AIPath["AI / heuristics path"]
        LP["LocalAIProvider.analyze()"]
        SUBS["sub-scorers:<br>codeQuality, documentation,<br>maintainability, communityHealth, security"]
        WQ["compute_quality_scores()<br>weighted by trainable params<br>(w_codeQuality .20, w_docs .20,<br>w_maintainability .15,<br>w_community .30, w_security .15)"]
        ADV["advanced_signals:<br>personality classification"]
        PW["personality weights<br>e.g. Documentation Repo rw=.70 cw=.30"]
    end

    subgraph EnginePath["Engine path"]
        RA["run_all() scores"]
        COMP["engine_composite =<br>arch*.30 + sec*.25 + git*.20 + dep*.25"]
    end

    MERGE["code_composite =<br>.35 codeQuality + .25 complexity<br>+ .20 health + .20 maintainability"]
    CORR["corrected_overall =<br>readmeScore*rw + code_composite*cw"]
    FINAL["final_overall =<br>round(corrected_overall * 0.70<br>+ engine_composite * 0.30)"]

    README --> LP
    LANGS --> LP
    TREE --> LP
    DEPS --> LP
    META --> LP
    LP --> SUBS --> WQ
    LP --> ADV --> PW
    README --> DOCSCORE["docs_quality.readmeScore"]
    WQ --> MERGE
    DOCSCORE --> CORR
    PW --> CORR
    MERGE --> CORR
    RA --> COMP --> FINAL
    CORR --> FINAL
```

Takeaway for extenders:

- **Engines** influence only the 30% engine slice —” safe to add without disturbing
  the AI/heuristic scoring.
- **New scoring dimensions** (see below) live in the trainable-weight world and are
  tuned by the RL trainer.
- **Personality weights** re-balance readme vs code depending on repo type; do not
  duplicate that logic inside engines or sub-scorers.

---

## Adding a New API Endpoint

Step-by-step: we will add `GET /api/engines` —” a transparency endpoint listing every
registered engine with its description and version.

### Step 1 —” Choose the domain file

Analysis-domain endpoints belong in `backend/api/routes.py`; authentication-domain
endpoints in `backend/api/auth_routes.py`. Ours is analysis-domain.

### Step 2 —” Write the handler

Append to `backend/api/routes.py`:

```python
from ..engines import _registry, list_engines


@router.get('/engines')
async def get_engines():
    result = []
    for name in list_engines():
        engine = _registry[name]
        result.append({
            'name': engine.name,
            'description': engine.description,
            'version': engine.version,
        })
    return {'engines': result, 'total': len(result)}
```

Notes:

- No request body means no Pydantic model needed; the route returns plain dicts
  like every sibling endpoint.
- The import goes at module top alongside existing imports (ruff enforces order).

### Step 3 —” Validate inputs (for endpoints that take them)

If your endpoint accepts a body, define a Pydantic model next to its siblings at
the top of the file:

```python
class EngineRunRequest(BaseModel):
    url: str

    def model_post_init(self, __context: Any) -> None:
        if not re.match(r'^https?://(?:www\.)?github\.com/[^/]+/[^/]+', self.url):
            raise ValueError('URL must be a valid GitHub repository URL')
```

Invalid bodies then fail automatically with HTTP 422 before your code runs.
For query parameters, use bounds like the existing handlers:

```python
limit: int = Query(20, le=50)
```

### Step 4 —” Map errors to status codes

Follow the house pattern exactly:

| Situation | Response |
|---|---|
| Malformed input caught by Pydantic | automatic 422 |
| Domain error (bad URL, unknown id) | `raise HTTPException(400, str(e))` |
| Not found | `raise HTTPException(404, 'Report not found')` |
| Anything unexpected | `raise HTTPException(500, str(e))` |

```python
try:
    ...
except ValueError as e:
    raise HTTPException(status_code=400, detail=str(e))
except Exception as e:
    raise HTTPException(status_code=500, detail=str(e))
```

### Step 5 —” Test it

Add to `tests/test_api.py`, following the existing style (offline assertions on
route structure and validation):

```python
def test_engines_endpoint_registered():
    from backend.api.routes import router
    paths = [r.path for r in router.routes]
    assert '/engines' in paths


def test_engine_names_are_unique():
    from backend.engines import list_engines
    names = list_engines()
    assert len(names) == len(set(names))
```

Manual smoke test against the dev server:

```bash
curl -s http://localhost:3000/api/engines | python -m json.tool
```

Expected output shape:

```json
{
  "engines": [
    {"name": "architecture", "description": "Analyzes repository structure...", "version": "1.0.0"},
    {"name": "security", "description": "...", "version": "1.0.0"},
    {"name": "git_intelligence", "description": "...", "version": "1.0.0"},
    {"name": "dependency", "description": "...", "version": "1.0.0"}
  ],
  "total": 4
}
```

### Step 6 —” Document and finish

1. Add the endpoint section to `docs/API.md` with method, path, params, and a real
   response sample.
2. Update the endpoint list in the README if it enumerates routes.
3. Commit with `api: add GET /api/engines listing registered engines`.

### Endpoint conventions recap

- Path parameters containing slashes declare `{repo_id:path}` (see
  `/report/{repo_id:path}`).
- Mutating operations use explicit verb routes (`/report/refresh`,
  `/train/trigger`) rather than hiding mutations behind GETs.
- Responses are plain JSON dicts with camelCase keys; wrap collections as
  `{'items': [...], 'total': n}` where pagination matters (`/reports` and
  `/search` do this).

---

## Adding a New Scoring Dimension

The AI/heuristics path computes five weighted dimensions whose weights are
**trainable** by the reinforcement learner. This section shows how to add a sixth —”
say, **testability** —” end to end.

### How parameters work

All tunable knobs are declared once in `backend/models/quality_scorer.py`:

```python
PARAM_DEFS: list[tuple[str, float, float, float, list[float]]] = [
    # (param_name, default_value, min_value, max_value, training_deltas)
    ('w_codeQuality', 0.20, 0, 1, [0.05, -0.05, 0.1, -0.1]),
    ('w_docs', 0.20, 0, 1, [0.05, -0.05, 0.1, -0.1]),
    ('w_maintainability', 0.15, 0, 1, [0.05, -0.5, 0.1, -0.1]),
    ('w_community', 0.30, 0, 1, [0.05, -0.05, 0.1, -0.1]),
    ('w_security', 0.15, 0, 1, [0.05, -0.05, 0.1, -0.1]),
    # ...bonus (b_*), baseline (base_*) and sub-score params...
]
```

Every entry is picked up dynamically by the RL layer:

```python
ALL_PARAMS_KEYS = [name for name, *_ in PARAM_DEFS]
WEIGHT_KEYS = [k for k in ALL_PARAMS_KEYS if k.startswith('w_')]
BONUS_KEYS = [k for k in ALL_PARAMS_KEYS if k.startswith('b_')]
BASE_KEYS = [k for k in ALL_PARAMS_KEYS if k.startswith('base_')]
SUBSCORE_KEYS = [k for k in ALL_PARAMS_KEYS
                 if k.startswith(('cq_', 'doc_', 'maint_', 'comm_', 'sec_'))]
```

### Parameter naming prefixes (conventions enforced by consumers)

| Prefix | Meaning |
|---|---|
| `w_` | dimension weight used in the composite total |
| `b_` | additive bonus applied after weighting |
| `base_` | baseline offset for a sub-scorer |
| `cq_` / `doc_` / `maint_` / `comm_` / `sec_` | sub-scorer internal parameters |

### Step-by-step: adding `testability`

**1. Compute the raw sub-score.** Derive a 0—“100 signal from data already in the
input dict:

```python
def _score_testability(inp: dict) -> float:
    tree = inp.get('fileTree') or []
    has_tests_dir = any(
        (n.get('name') or '').lower() in ('tests', 'test', '__tests__', 'spec')
        for n in tree)
    has_ci = any((n.get('name') or '').lower() in ('.github', '.gitlab-ci.yml')
                 for n in tree)
    score = 40 + (30 if has_tests_dir else 0) + (30 if has_ci else 0)
    return min(100, score)
```

**2. Declare the weight parameter.** Append to `PARAM_DEFS`:

```python
('w_testability', 0.10, 0, 1, [0.05, -0.05, 0.1, -0.1]),
```

Then renormalize the other five defaults so the sum stays at 1.0 —” e.g., reduce
each of the five by ~0.02.

**3. Include it in the total.** In `compute_quality_scores()`:

```python
total = (
    p['w_codeQuality'] * code_quality
    + p['w_docs'] * documentation
    + p['w_maintainability'] * maintainability
    + p['w_community'] * community
    + p['w_security'] * security
    + p['w_testability'] * testability      # new
)
```

And mirror it in the second aggregation site (the report-level weighted view around
line 300 of `quality_scorer.py`) so both paths agree:

```python
+ scores.get('testability', 0) * p['w_testability']
```

**4. Expose it in results.** Wherever qualityScores dicts are assembled
(`local_ai.py` `_score_quality()`), add `'testability': testability`. The report's
`breakdown` section in `analyzer.py` gains a matching reason line:

```python
'Testability': {'score': testability,
                'reason': f'tests dir present={has_tests_dir}, '
                          f'CI present={has_ci} -> {testability}/100'},
```

**5. Let training find it.** Because `reinforcement.py` builds its state/action
space from `PARAM_DEFS`, the new `w_testability` knob is immediately trainable —”
no changes needed there. Run a compact training pass to sanity-check learning
stability:

```bash
python workers/compact_train.py
```

Watch that deltas move the weight within `[min, max]` and that scores behave
sensibly on reference repos (`scripts/batch_analyze.py` provides 100 candidates).

**6. Test.**

```python
def test_weights_still_sum_to_one():
    from backend.models.quality_scorer import DEFAULT_PARAMS
    w = [v for k, v in DEFAULT_PARAMS.items() if k.startswith('w_')]
    assert abs(sum(w) - 1.0) < 0.01


def test_new_dimension_in_default_params():
    from backend.models.quality_scorer import DEFAULT_PARAMS
    assert 'w_testability' in DEFAULT_PARAMS
    assert 0 <= DEFAULT_PARAMS['w_testability'] <= 1
```

> **Compatibility warning:** stored checkpoints and saved reports contain the old
> parameter set. Loading an old checkpoint after adding a parameter must not
> crash —” verify the loader fills missing keys from `DEFAULT_PARAMS`.

---

## Adding a New Frontend Tab

The UI is a dependency-free single page (`frontend/index.html`). Existing tabs:
**Analyze**, **User**, **Search**, **Compare**, **RL Stats**, **Login**, **Profile**
—” all managed by one `switchTab()` function.

A new tab takes three small edits plus optional styling.

### 1. Register the tab button

In the tab bar (around line 92 of `index.html`):

```html
<div class="tab-bar" style="margin:0">
  <button class="active" onclick="switchTab('analyze')">Analyze</button>
  <button onclick="switchTab('user')">User</button>
  <button onclick="switchTab('search')">Search</button>
  <button onclick="switchTab('compare')">Compare</button>
  <button onclick="switchTab('stats')">RL Stats</button>
  <!-- new -->
  <button onclick="switchTab('trends')">Trends</button>
  ...
</div>
```

### 2. Add the tab content panel

Each tab lives in a `<div>` whose id is `tab-<name>` with class `tab-content`
(exactly one carries `active` at a time):

```html
<div id="tab-trends" class="tab-content">
  <h2>Score Trends</h2>
  <input id="trendsRepoId" placeholder="owner/repo" />
  <button onclick="loadTrends()">Load history</button>
  <div id="trendsOutput"></div>
</div>
```

### 3. Implement the loader function

Match the page's ES5-flavored style (`var`, string concatenation):

```javascript
function loadTrends() {
  var repoId = document.getElementById('trendsRepoId').value.trim();
  if (!repoId) { alert('Enter owner/repo'); return; }
  fetch('/api/report/' + encodeURIComponent(repoId))
    .then(function (r) { if (!r.ok) throw new Error(r.status); return r.json(); })
    .then(function (data) {
      var rep = data.report || {};
      document.getElementById('trendsOutput').innerHTML =
        '<p><strong>' + rep.repoName + '</strong> overall: ' +
        (rep.qualityScores ? rep.qualityScores.overall : '?') +
        ' &middot; analyzed: ' + rep.generatedAt +
        (data.isStale ? ' <em>(stale)</em>' : '') + '</p>';
    })
    .catch(function (e) {
      document.getElementById('trendsOutput').textContent =
        'Failed to load: ' + e.message;
    });
}
```

### 4. Style (optional)

Reuse existing `.card` and `.finding` severity classes before inventing new CSS;
add tab-specific styles only when genuinely necessary, keeping the single-file
philosophy intact.

### Tab checklist

- [ ] Button added to `.tab-bar` with correct `onclick="switchTab('<id>')"`
- [ ] Panel `<div id="tab-<id>" class="tab-content">` exists
- [ ] Loader handles empty input, non-200 responses, and missing fields
- [ ] No external JS/CSS dependencies introduced
- [ ] Works at narrow widths (existing tabs are responsive)

---

## Custom AI Providers

The "AI" in the analyzer is provider-based: `LocalAIProvider`
(`backend/models/local_ai.py`) is the default implementation of a small implicit
interface —” an object exposing:

```python
class LocalAIProvider:
    def analyze(self, input_data: dict) -> dict:
        ...
```

### The output contract

Whatever object is bound as `ai_provider` in `analyzer.py` must return a dict
containing at least:

```python
{
    'qualityScores': {
        'codeQuality': int,
        'documentation': int,
        'maintainability': int,
        'communityHealth': int,
        'security': int,
    },
    'techStack': [...],          # consumed by readme-code-consistency checks
    'summary': str,              # human-readable executive summary
    'suggestions': [str, ...],   # actionable improvement bullets
}
```

The input (`ai_input`) contains: `readme` (truncated to 20k chars), `languages`,
`fileTree` (raw list format), `dependencyFiles`, `topics`, `description`, `stars`,
`forks`, `contributorCount`, `pushedAt`, and `id`.

### Example: LLM-backed provider

```python
# backend/models/llm_provider.py
from __future__ import annotations

import json
import os
from typing import Any

from .local_ai import LocalAIProvider     # reused as fallback + shape reference


class LLMProvider:
    """Scores repositories with an OpenAI-compatible chat model.

    Falls back to LocalAIProvider on any API failure so analyses never break.
    """

    name = 'llm'

    def __init__(self, model: str = 'gpt-4o-mini', timeout: float = 30.0):
        self.model = model
        self.timeout = timeout
        self.api_key = os.environ.get('LLM_API_KEY', '')
        self.base_url = os.environ.get('LLM_BASE_URL',
                                       'https://api.openai.com/v1')
        self._fallback = LocalAIProvider()

    def analyze(self, input_data: dict[str, Any]) -> dict[str, Any]:
        if not self.api_key:
            return self._fallback.analyze(input_data)
        try:
            return self._call_model(input_data)
        except Exception:
            return self._fallback.analyze(input_data)   # graceful degradation

    def _build_prompt(self, input_data: dict[str, Any]) -> list[dict]:
        system = (
            'You are a code-repository quality assessor. Reply ONLY with JSON '
            'matching: {"qualityScores": {"codeQuality": 0-100, '
            '"documentation": 0-100, "maintainability": 0-100, '
            '"communityHealth": 0-100, "security": 0-100}, "summary": str, '
            '"suggestions": [str]}'
        )
        user = json.dumps({
            'description': input_data.get('description'),
            'languages': input_data.get('languages'),
            'topics': input_data.get('topics'),
            'readmeExcerpt': input_data.get('readme', '')[:6000],
        })
        return [{'role': 'system', 'content': system},
                {'role': 'user', 'content': user}]

    def _call_model(self, input_data: dict[str, Any]) -> dict[str, Any]:
        import httpx
        resp = httpx.post(
            f'{self.base_url}/chat/completions',
            headers={'Authorization': f'Bearer {self.api_key}'},
            json={'model': self.model,
                  'messages': self._build_prompt(input_data),
                  'temperature': 0.2,
                  'response_format': {'type': 'json_object'}},
            timeout=self.timeout,
        )
        resp.raise_for_status()
        content = resp.json()['choices'][0]['message']['content']
        parsed = json.loads(content)

        base = self._fallback.analyze(input_data)
        base['qualityScores'].update(parsed['qualityScores'])
        base['summary'] = parsed.get('summary', base.get('summary', ''))
        base['suggestions'] = parsed.get('suggestions',
                                         base.get('suggestions', []))
        base['provider'] = self.name
        return base
```

### Switching providers

In `backend/services/analyzer.py`, where the module-level provider is created:

```python
from ..models.llm_provider import LLMProvider

ai_provider = LLMProvider()      # instead of LocalAIProvider()
```

A cleaner production approach reads it from configuration:

```python
provider_name = os.environ.get('ANALYZER_PROVIDER', 'local')
ai_provider = _make_provider(provider_name)
```

### Provider rules

1. **Never raise.** Wrap all external calls; fall back to heuristics.
2. **Respect the contract exactly** —” missing keys crash report assembly.
3. **Keep determinism where possible** (temperature 0—“0.3) so scores are stable.
4. **Document new env vars** in `.env.example` (`LLM_API_KEY`, `LLM_BASE_URL`,
   `ANALYZER_PROVIDER`).
5. Add unit tests with a stubbed HTTP layer; never hit real APIs in tests.

---

## Custom Data Sources

Engines and the scoring pipeline are source-agnostic —” they consume a repo dict.
That makes alternative forges a thin *adapter* problem: translate your platform's
API responses into the documented [repo data contract](#the-repo-data-contract).

### GitLab adapter example

Create `backend/services/gitlab.py`. It mirrors `github.py`'s shape: normalize URL,
in-memory TTL cache, async fetches, nested tree building.

```python
from __future__ import annotations

import os
import time
from typing import Any

import httpx

GITLAB_API = 'https://gitlab.com/api/v4'
_HEADERS: dict[str, str] = {}
if os.environ.get('GITLAB_TOKEN'):
    _HEADERS['PRIVATE-TOKEN'] = os.environ['GITLAB_TOKEN']

_CACHE_TTL = 900  # seconds, mirroring github.py's cache behavior
_repo_cache: dict[str, tuple[float, dict]] = {}


def _normalize_url(url: str) -> tuple[str, str]:
    slug = url.replace('https://gitlab.com/', '').rstrip('/')
    owner, _, repo = slug.partition('/')
    if not owner or not repo:
        raise ValueError(f'Invalid GitLab repository URL: {url}')
    return owner, repo


def _project_id(owner: str, repo: str) -> str:
    from urllib.parse import quote
    return quote(f'{owner}/{repo}', safe='')   # GitLab accepts encoded paths as :id


async def fetch_gitlab_repo_info(url: str) -> dict[str, Any]:
    owner, repo = _normalize_url(url)
    project = _project_id(owner, repo)
    cache_key = f'{owner}/{repo}'.lower()

    if cache_key in _repo_cache:
        cached_at, cached = _repo_cache[cache_key]
        if time.time() - cached_at < _CACHE_TTL:
            return cached

    async with httpx.AsyncClient(timeout=30) as client:
        meta = await client.get(f'{GITLAB_API}/projects/{project}',
                                headers=_HEADERS)
        meta.raise_for_status()
        m = meta.json()
        branch = m.get('default_branch', 'main')

        tree_resp = await client.get(
            f'{GITLAB_API}/projects/{project}/repository/tree',
            headers=_HEADERS,
            params={'ref': branch, 'per_page': 100, 'recursive': 'true'},
        )
        tree_entries = tree_resp.json() if tree_resp.status_code == 200 else []

        readme_resp = await client.get(
            f'{GITLAB_API}/projects/{project}/repository/files/README.md/raw',
            headers=_HEADERS, params={'ref': branch},
        )
        readme = readme_resp.text if readme_resp.status_code == 200 else ''

        commits_resp = await client.get(
            f'{GITLAB_API}/projects/{project}/repository/commits',
            headers=_HEADERS, params={'per_page': 100, 'ref_name': branch},
        )
        commits_raw = (commits_resp.json()
                       if commits_resp.status_code == 200 else [])

        contrib_resp = await client.get(
            f'{GITLAB_API}/projects/{project}/repository/contributors',
            headers=_HEADERS,
        )
        contributors_raw = (contrib_resp.json()
                            if contrib_resp.status_code == 200 else [])

        languages_resp = await client.get(
            f'{GITLAB_API}/projects/{project}/languages', headers=_HEADERS)
        languages = (languages_resp.json()
                     if languages_resp.status_code == 200 else {})

    result: dict[str, Any] = {
        'id': m.get('id'),
        'name': m.get('path'),
        'fullName': m.get('path_with_namespace', f'{owner}/{repo}'),
        'description': m.get('description', ''),
        'url': m.get('web_url', url),
        'stars': m.get('star_count', 0),
        'forks': m.get('forks_count', 0),
        'watchers': m.get('star_count', 0),          # GitLab has no watchers
        'openIssues': m.get('open_issues_count', 0),
        'topics': m.get('topics', []),
        'license': ((m.get('license') or {}).get('nickname')
                    or (m.get('license') or {}).get('name', '')),
        'pushedAt': m.get('last_activity_at', ''),
        'createdAt': m.get('created_at', ''),
        'defaultBranch': branch,
        'languages': {k: round(v * 100) for k, v in languages.items()},
        'readmeContent': readme,
        'contributors': [
            {'login': c.get('name', ''), 'contributions': c.get('commits', 0)}
            for c in contributors_raw
        ],
        'fileTree': _build_flat_tree(tree_entries),
        'dependencyFiles': await _fetch_manifests(client, project, branch),
        # Map GitLab commit shape -> GitHub-style shape used by engines:
        'commits': [
            {
                'sha': c.get('id', ''),
                'commit': {
                    'message': c.get('message', ''),
                    'author': {'name': c.get('author_name', ''),
                               'email': c.get('author_email', ''),
                               'date': c.get('created_at', '')},
                },
            }
            for c in commits_raw
        ],
        'branches': {'count': 1 + len(m.get('taglist', []) or []),
                     'default': branch, 'names': [branch]},
    }

    _repo_cache[cache_key] = (time.time(), result)
    return result
```

The recursive tree endpoint returns a flat entry list, so rebuild the nested node
format the rest of the pipeline expects:

```python
def _build_flat_tree(entries: list[dict]) -> list[dict]:
    """Convert GitLab's flat tree listing into nested nodes."""
    nodes_by_path: dict[str, dict] = {}
    roots: list[dict] = []
    for e in sorted(entries, key=lambda x: x['path'].count('/')):
        node = {
            'name': e['name'],
            'path': e['path'],
            'type': 'tree' if e['type'] == 'tree' else 'blob',
        }
        if e['type'] == 'blob':
            node['size'] = 0
        parent_path = e['path'].rsplit('/', 1)[0] if '/' in e['path'] else None
        parent = nodes_by_path.get(parent_path) if parent_path else None
        if parent is not None:
            parent.setdefault('children', []).append(node)
        else:
            roots.append(node)
        nodes_by_path[e['path']] = node
    return roots


async def _fetch_manifests(client: httpx.AsyncClient, project: str,
                           branch: str) -> dict[str, str]:
    wanted = ('package.json', 'requirements.txt', 'pyproject.toml',
              'Cargo.toml', 'go.mod', 'Gemfile', 'composer.json', 'pom.xml')
    manifests: dict[str, str] = {}
    for name in wanted:
        encoded = name.replace('/', '%2F')
        resp = await client.get(
            f'{GITLAB_API}/projects/{project}/repository/files/'
            f'{encoded}/raw',
            headers=_HEADERS, params={'ref': branch},
        )
        if resp.status_code == 200:
            manifests[name] = resp.text
    return manifests
```

Route by host wherever analysis begins:

```python
from urllib.parse import urlparse


async def fetch_repo_info_any(url: str) -> dict:
    host = urlparse(url).netloc.lower()
    if 'gitlab' in host:
        from .gitlab import fetch_gitlab_repo_info
        return await fetch_gitlab_repo_info(url)
    from .github import fetch_repo_info
    return await fetch_repo_info(url)
```

### Adapter lessons

- **Map field-by-field to the contract** —” especially the `commits` shape, since
  `GitIntelligenceEngine` expects GitHub-style `{commit: {message, author}}`
  objects.
- **Reuse the caching pattern** (module-level dict of `(timestamp, payload)`
  tuples checked against `_CACHE_TTL`) to stay rate-limit friendly.
- **Branch counts**: fetching every branch per analysis is expensive; a minimal
  branches dict keeps engines functional without extra calls.
- **Write parity tests**: run the same fixture through both adapters and assert
  identical key sets (values may legitimately differ across platforms).

---

## OpenCode Plugin System

If you use [opencode](https://opencode.ai) as your coding assistant while working
on this repository, its plugin system lets you wire project-specific automation
directly into the tool loop —” without touching the analyzer's own code.

### How opencode plugins work

- Plugins live in **`.opencode/plugin/`** at the project root (or globally under
  the user config directory). Each `*.ts` / `*.js` file is loaded automatically.
- A plugin file exports a factory function that receives a context object
  (`project`, `client`, `directory`, `worktree`, ...) and returns a set of
  **event handlers** keyed by hook name.
- Common hooks:
  - `tool.execute.before` —” inspect or block tool calls before they run
    (throw to cancel).
  - `tool.execute.after` —” react to completed tool calls.
  - `chat.message` —” observe or augment conversation messages.

### Plugin 1: guard against committing secrets

This repository's audit history makes secret hygiene critical. This plugin blocks
any bash command that would `git add` the `.env` file or echo token-like strings:

```typescript
// .opencode/plugin/guard-secrets.ts
import type { Plugin } from "@opencode-ai/plugin"

const SECRET_RE = /\b(ghp|gho|github_pat)_[A-Za-z0-9_]{20,}\b/

export const GuardSecrets: Plugin = async ({ project }) => {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool !== "bash") return
      const cmd: string = output.args?.command ?? ""
      if (/git\s+add\s+.*\.env/.test(cmd)) {
        throw new Error(
          "[guard-secrets] Refusing to stage .env —” it contains real tokens. " +
          "Use .env.example instead."
        )
      }
      if (SECRET_RE.test(cmd)) {
        throw new Error("[guard-secrets] Command contains what looks like a GitHub token.")
      }
    },
  }
}
```

### Plugin 2: post-analysis summary into the chat

After a successful analysis via curl, surface a compact digest so future turns have
context:

```typescript
// .opencode/plugin/analyzer-digest.ts
import type { Plugin } from "@opencode-ai/plugin"

export const AnalyzerDigest: Plugin = async () => {
  return {
    "tool.execute.after": async (input, output) => {
      if (input.tool !== "bash") return
      const cmd: string = output.args?.command ?? ""
      if (!cmd.includes("/api/analyze")) return
      try {
        const body = JSON.parse(output.output ?? "{}")
        const report = body.report ?? {}
        const q = report.qualityScores ?? {}
        console.log(
          `[analyzer] ${report.repoName}: overall=${q.overall} ` +
          `code=${q.codeQuality} docs=${q.documentation} ` +
          `security=${q.security} engines=${JSON.stringify(report.engineComposite)}`
        )
      } catch {
        /* non-JSON output; ignore */
      }
    },
  }
}
```

### Plugin development workflow

1. Create `.opencode/plugin/<name>.ts` in the repo root.
2. Restart your opencode session (plugins load at startup).
3. Iterate quickly: log with `console.log`, watch the TUI.
4. Keep plugins small and side-effect free outside their handlers.
5. Do not commit machine-specific plugins —” add `.opencode/` patterns to your
   personal ignore strategy if needed, but *shared* team plugins are welcome PRs.

> Plugins are an integration layer for your development environment. They never
> ship inside the analyzer backend and cannot affect end users of the deployed app.

---

## Best Practices

General principles distilled from the shipped code —” following them keeps your
extension feeling native:

### Engines

- **Determinism over cleverness.** Same input must produce the same score. No
  wall-clock time, no network, no randomness.
- **Fail soft.** Return score 0 with an explanatory finding rather than raising;
  `run_all()` will isolate you anyway, but a graceful zero reads better in reports.
- **Clamp everything.** Wrap final scores in `max(0, min(100, ...))`.
- **Name findings for machines and humans.** Stable snake_case `type` values let
  tooling filter them; readable `message` strings keep the UI friendly.
- **Keep pattern tables data-driven.** Regex constants at module top, logic below —”
  contributors can extend coverage without touching scoring logic.
- **Document confidence.** Like `ArchitectureEngine`'s confidence percentages,
  express how sure a detection is rather than asserting binary facts.

### API endpoints

- Validate with Pydantic, fail fast with correct status codes.
- Never leak stack traces; wrap unexpected errors in `HTTPException(500, str(e))`.
- Keep responses camelCase and shaped like siblings (`{'report': ...}`,
  `{'engines': [...], 'total': n}`).
- Bound every list endpoint (`Query(le=...)`) —” unbounded queries are DoS bait.

### Scoring

- Weights must always sum to ~1.0; add a regression test that asserts it.
- Every dimension needs a human-readable `reason` string in `breakdown` —”
  unexplained numbers destroy trust in the tool.
- Prefer additive bonuses/penalties over multiplicative reweighting; the latter
  compounds unpredictably through the personality-weight system.
- Coordinate any weight change with the RL trainer —” run
  `python workers/compact_train.py` before and after to compare convergence.

### Data sources

- Cache aggressively; respect platform rate limits; use tokens from env vars only
  (never hardcode).
- Map to the contract completely —” a missing key is a crash three layers later.
- Write parity tests across adapters.

### All extensions

- Update documentation in the same PR ([Contributing](Contributing) explains which
  files).
- Add tests mirroring the layout of existing suites.
- One extension per PR.

---

## Checklists

Copy these into your PR description to prove completeness.

### New engine checklist

- [ ] `backend/engines/<name>.py` created with class-level `name`, `description`,
      `version`
- [ ] `analyze()` handles empty/missing inputs by returning the zero-score shape
- [ ] Final score clamped to 0—“100
- [ ] Findings use stable snake_case types and severity vocabulary
- [ ] Self-registers via `register(<Engine>())` at module bottom
- [ ] Imported at bottom of `backend/engines/__init__.py`
- [ ] Composite-score impact decided (documented if weights changed)
- [ ] Report/UI surfacing added or explicitly deferred
- [ ] Unit tests: happy path, empty path, each finding branch, `run_all` inclusion
- [ ] `ruff check backend/` and `pytest` pass
- [ ] `docs/ENGINES.md` updated

### New API endpoint checklist

- [ ] Handler added in the right domain file (`routes.py` vs `auth_routes.py`)
- [ ] Request model validates all inputs (regex/bounds where applicable)
- [ ] Error mapping: 400 domain / 404 missing / 500 wrapped-unexpected
- [ ] Response shape matches sibling conventions
- [ ] Route-structure test added to `tests/test_api.py`
- [ ] Manual smoke test documented (curl + expected JSON)
- [ ] `docs/API.md` section added

### New scoring dimension checklist

- [ ] Sub-scorer function is pure and deterministic
- [ ] `PARAM_DEFS` entry added with sensible default/min/max/deltas
- [ ] Existing weight defaults renormalized to sum ‰ˆ 1.0
- [ ] Included in both aggregation sites in `quality_scorer.py`
- [ ] Surfaced in qualityScores dicts and the report `breakdown` with a reason
- [ ] Old checkpoints still load (missing keys filled from defaults)
- [ ] Training smoke-run completed (`workers/compact_train.py`)
- [ ] Weight-sum and presence tests added

### New frontend tab checklist

- [ ] Tab button registered in `.tab-bar`
- [ ] `<div id="tab-<id>" class="tab-content">` panel added
- [ ] Loader handles empty input, HTTP errors, missing fields
- [ ] No new external dependencies; ES5-style consistent code
- [ ] Responsive check at narrow widths

### Custom provider checklist

- [ ] Implements `analyze(input_data) -> dict` matching the output contract exactly
- [ ] Falls back gracefully on any failure (never raises)
- [ ] Env vars documented in `.env.example`; no hardcoded keys
- [ ] Deterministic settings used (low temperature)
- [ ] Stubbed-HTTP unit tests added

### Custom data source checklist

- [ ] Produces every key of the repo data contract (verified against fixture)
- [ ] Commit objects mapped to the GitHub-style shape engines expect
- [ ] TTL cache implemented; rate limits respected
- [ ] Token read from env var only
- [ ] Parity tests assert key-set equality with the GitHub adapter
- [ ] Host-based routing wired into the fetch entry point

---

> **Next steps:** [Home](Home) · [Development-Guide](Development-Guide) · [Architecture](Architecture) · [Contributing](Contributing) · [Scoring](Scoring)
>
> [Configuration](Configuration) · [API-Reference](API-Reference) · [FAQ](FAQ) · [Roadmap](Roadmap) · [Policies](Policies)
