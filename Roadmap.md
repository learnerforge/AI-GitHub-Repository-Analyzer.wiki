# Roadmap

The living plan for the **AI GitHub Repository Analyzer** —” where the project is today, what ships next, and how success is measured.

Last updated: August 2026 · Status reflects `main` heading into v2.3.0

---

## Contents

1. [Vision](#1-vision)
2. [Guiding Principles](#2-guiding-principles)
3. [Current Status](#3-current-status)
4. [Delivery Timeline](#4-delivery-timeline)
5. [Phase 1 —” Critical Bug Fixes](#phase-1--critical-bug-fixes-sepoct-2026)
6. [Phase 2 —” Score Quality Improvements](#phase-2--score-quality-improvements-novdec-2026)
7. [Phase 3 —” Enhanced Engines](#phase-3--enhanced-engines-janfeb-2027)
8. [Phase 4 —” API & Integration](#phase-4--api--integration-marmay-2027)
9. [Phase 5 —” AI Enhancement](#phase-5--ai-enhancement-junaug-2027)
10. [Phase 6 —” Community & Scale](#phase-6--community--scale-sepnov-2027)
11. [Known Issues Backlog](#known-issues-backlog)
12. [Deprecation Roadmap](#deprecation-roadmap)
13. [Success Metrics](#success-metrics)
14. [Risk Register](#risk-register)
15. [Parking Lot](#parking-lot)
16. [Influencing the Roadmap](#influencing-the-roadmap)

---

## 1. Vision

> **Anyone should be able to understand the quality of a GitHub repository in thirty seconds —” without black-box machine learning, without sending code to third parties, and without trusting a number they can't take apart.**

Three convictions drive every item on this roadmap:

1. **Determinism beats vibes.** A score must be reproducible, explainable, and traceable to specific signals. When two analyses differ, something real changed —” the repo, the sample window, or an explicit weight.
2. **Local-first by default.** The default configuration runs entirely on your machine with zero API keys beyond optional GitHub access. Cloud AI is an opt-in accelerator, never a dependency for core function.
3. **Transparency compounds.** Every engine exposes its findings; every composite shows its formula; every bug fix lands in public changelogs. Trust in a scoring tool comes only from being able to audit it.

Long term, we want this project to be the reference implementation for *explainable repository quality analysis*: fast enough for CI, honest enough for due diligence, simple enough to self-host on a laptop.

### Non-Goals

Equally important is what this project will **not** do:

- **Execute analyzed code** —” no sandboxed builds, no dynamic test running; metadata-only forever
- **Become a certified audit** —” scores are decision support, never compliance attestations
- **Phone home** —” no telemetry from self-hosted instances, ever
- **Require cloud AI** —” if a feature cannot ship with localai as its complete fallback, it ships disabled by default
- **Chase leaderboard gamification** —” no global public rankings that incentivize score gaming over genuine quality

---

## 2. Guiding Principles

| Principle | Practical consequence |
|-----------|----------------------|
| Deterministic & reproducible | No nondeterministic model calls inside scoring paths; LLM providers may summarize but not score |
| Metadata-only analysis | Never execute or compile analyzed code; no source-body fetching beyond manifests/README |
| Zero-config baseline | Fresh clone + `pip install` must produce a working analyzer |
| Graceful degradation | Any failing component yields neutral scores + findings, never a crashed report |
| Rate-limit respect | Cache aggressively, batch deliberately, document per-analysis quota cost |
| Docs ship with behavior | Wiki/docs update in the same release that changes documented behavior |
| Small, focused PRs | One feature or fix per PR; tests mandatory; ruff clean |

---

## 3. Current Status

### 3.1 Shipped Baseline (v2.2.0, August 20 2026)

- GitHub Developer Intelligence Engine: user-level profiling with 6-dimension scoring
- User analysis endpoints (`/api/user/analyze`, `/api/user/{username}`) and profile UI
- Modern packaging (`pyproject.toml`), GitHub Actions CI (lint/test/security/build), pytest suite with coverage
- Pre-commit hooks (black, ruff, mypy), issue/PR templates, CODEOWNERS
- Security hardening from the v2.2.x line: XSS fixes (escapeHtml/safeHref), CSP headers, slowapi rate limiting, Docker multi-stage non-root build, health-check SQLite probe

### 3.2 Landed on `main` Toward v2.3.0

A comprehensive bug audit produced a 12-item register (see [Known Issues Backlog](#known-issues-backlog)). Five items are already fixed in code:

| Audit item | Fix verified on main |
|------------|---------------------|
| #1 Git Intelligence non-functional | `fetch_repo_info()` now fetches up to 100 commits + branch list (`github.py`) |
| #2 `flatten_tree()` crashes on lists | Polymorphic dict/list handling in `engines/__init__.py` |
| #6 Missing `/api/engines`, `/api/engine/{name}` | Both endpoints implemented in `routes.py` |
| #10 SecurityEngine skips README | README injected into `fileContents` in `analyzer.py` engine enrichment |
| #11 Compare always re-analyzes | Freshness check reuses non-stale cached reports in `compare_repos()` |

### 3.3 Capability Inventory

What a fresh v2.3.0 deployment can do today:

| Capability | Detail |
|------------|--------|
| Repository analysis | 9 scored dimensions, deterministic, <30 s typical |
| Tech stack detection | 147+ patterns across languages, frameworks, DBs, tools, infra |
| Architecture detection | 8 patterns + standard-directory scoring |
| Security scanning | 17 secret patterns, 11 unsafe-pattern families, README included |
| Git intelligence | Commit stats, authors, conventional-commit ratio, bus factor, branches |
| Dependency health | 6 ecosystems, lockfile presence (npm-only branch pending #9 fix), license signals |
| Documentation audit | Base scorer + 20-level deep README analysis + 10-section coverage |
| Advanced signals | 13 indicators incl. personality, abandonment risk, onboarding difficulty |
| AI providers | localai default; optional Gemini/Groq/OpenAI for summaries |
| User profiling | 6-dimension developer-intelligence scores (`/api/user/*`) |
| RL tuning | Q-learning weight adjustment with checkpoints and `/api/train/*` endpoints |
| Self-healing | Freshness validation, retry logic, circuit breakers, error logging |
| Persistence | JSON reports in `data/results/`, search/list/compare APIs |
| Ops | Docker Compose, health endpoint, rate limiting, CSP headers, JWT auth |

### 3.4 Health Snapshot

| Area | State |
|------|-------|
| Test suite | Present since v2.2.0; core-pipeline coverage gaps remain (#4) |
| Lint/format | ruff + black enforced in CI |
| CI | lint →’ test+coverage →’ security scan →’ build |
| Docs | API.md partially stale vs routes (worker-script refs pending cleanup, #7) |
| Known open defects | 7 of 12 audit items (see backlog) |

---

## 4. Delivery Timeline

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    title Delivery plan (subject to contributor availability)

    section Phase 1
    Bug fixes #1..#12 close-out      :crit, p1, 2026-09-01, 45d
    section Phase 2
    Score quality improvements       :p2, after p1, 55d
    section Phase 3
    Engine enhancements              :p3, after p2, 60d
    section Phase 4
    API and integrations             :p4, after p3, 90d
    section Phase 5
    AI enhancement                   :p5, after p4, 90d
    section Phase 6
    Community and scale              :p6, after p5, 90d
```

Phases overlap at the edges —” documentation and test work continues throughout —” but each phase has a definition of done before the next dominates development attention.

### Phase Summary

| Phase | Window | Theme | Headline outcome |
|-------|--------|-------|------------------|
| 1 | Sep—“Oct 2026 | Correctness | All 12 audit defects resolved with regression tests |
| 2 | Nov—“Dec 2026 | Trust | Benchmark-gated scoring + confidence tiers + deltas |
| 3 | Jan—“Feb 2027 | Depth | Engine capability wave + community engine SDK |
| 4 | Mar—“May 2027 | Reach | Batch jobs, webhooks, exports, multi-tenant keys |
| 5 | Jun—“Aug 2027 | Intelligence | Hybrid narratives without sacrificing determinism |
| 6 | Sep—“Nov 2027 | Scale | Public instance, marketplace, governance |

### Workstream Dependencies

```mermaid
flowchart TD
    P1[Phase 1: Bug close-out] --> P2[Phase 2: Score quality]
    P2 --> P3[Phase 3: Enhanced engines]
    P3 --> P4[Phase 4: API & integration]
    P4 --> P5[Phase 5: AI enhancement]
    P5 --> P6[Phase 6: Community & scale]

    P1 -.->|benchmark suite needs correct scores| P2B[Benchmark suite]
    P2 --> P2B
    P2B --> P5
    P3 -->|engine SDK| P6B[Plugin marketplace]
    P6 --> P6B
    P1 -.->|#9 lockfiles| P3C[Dependency freshness]
    P4 -->|batch + keys| P6A[Public instance]

    style P1 fill:#d1242f,color:#fff
    style P6 fill:#1a7f37,color:#fff
```

Key ordering constraints: the benchmark suite (Phase 2) depends on trustworthy baseline scores, which is why bug close-out comes first; the plugin marketplace (Phase 6) requires the engine SDK contract stabilized in Phase 3; the public instance requires multi-tenant quota machinery from Phase 4.

### Milestone Mapping

| Release | Phase alignment | Headline contents |
|---------|-----------------|-------------------|
| v2.3.0 (Sep—“Oct 2026) | Phase 1 close-out | Audit fixes #3—“#12 resolved; commits/branches + engine endpoints + README scanning released; pipeline test kickoff |
| v2.4.0 (Nov 2026) | Phase 2 start | Benchmark suite CI job; lockfile fix (#9 replacement ships here); docs reality pass (#7) |
| v2.5.0 (Dec 2026) | Phase 2 exit | Confidence tiers, delta views, doc-repo weighting simplification (#12 removal completes) |
| v2.6.x (Jan—“Feb 2027) | Phase 3 | Engine capability wave, contract-test harness, schemas.py fully wired (#3 resolution completes) |
| v2.7.0 (Mar—“May 2027) | Phase 4 | Batch jobs, webhooks, exports, API keys |
| v2.8.0 (Jun—“Aug 2027) | Phase 5 | Hybrid summaries, embeddings, RL backtesting |
| v3.0.0 or 2.9+ (Sep—“Nov 2027) | Phase 6 | Public instance, marketplace, governance —” major bump only if Stable-tier surfaces change |

Milestone contents are commitments-of-intent, not contracts; slippage moves whole items to the next release rather than shipping half-finished.

---

## Phase 1 —” Critical Bug Fixes (Sep—“Oct 2026)

**Goal:** close out all twelve audit items so every dimension produces meaningful, trustworthy signal.

### Remaining work

**#9 —” Multi-ecosystem lockfile detection** *(Medium severity)*
`_compute_dep_health()` recognizes only npm-family lockfiles, falsely flagging Python/Rust/Ruby/Go repos as "missing lockfile."

```python
has_lockfile = any(
    'lock' in f.lower() or f.lower().endswith('.sum')
    for f in file_paths
)
```

*Acceptance:* Cargo.lock, poetry.lock, Pipfile.lock, go.sum, Gemfile.lock, composer.lock each flip the finding correctly; unit tests per ecosystem.

**#8 —” `sectionCount` parity in the AI pipeline** *(Low)*
`_score_quality()`'s docs dict omits `sectionCount` even though `_compute_docs_quality()` includes it. Add it (or reuse `compute_docs_section_count()`) so both paths agree.

**#12 —” Doc-repo double weighting** *(Low)*
`compute_quality_scores()` applies `total = total*0.4 + documentation*0.6`, then `analyzer.py` applies personality weights again —” doc repos get discounted twice. Decision: remove the inner adjustment, keep personality blending as the single source of doc-repo calibration. Ship with before/after scores on reference doc repos.

**#7 —” Documentation reality pass**
README/wiki still list `workers/train.py`, `workers/worker.py`, `evaluate_edges.py`. Remove references; point users to `compact_train.py` and `scripts/batch_analyze.py`.

**#3 —” Decide schemas.py fate**
Either wire Pydantic models as response models (`response_model=` on key routes) or delete the module. Target: wire `AnalysisReport`-shaped validation on `/api/analyze` by end of phase, else remove.

**#5 —” Credential hygiene completion**
Confirm the historical token exposure is fully remediated: verify rotation, scan history (`git log --all -p -- .env`), strengthen `.env.example` with `JWT_SECRET` generation instructions, add detect-secrets pre-commit hook.

**#4 —” Core pipeline test coverage (start)**
Begin the coverage campaign with the two highest-value files: `test_analyzer.py` (end-to-end `analyze_repository()` against fixture repo dicts) and `test_quality_scorer.py` (sub-scorer ranges). Full matrix continues through later phases.

### Definition of done

- All 12 backlog rows closed or explicitly deferred with rationale
- No dimension can silently return its neutral fallback without a finding explaining why
- Regression tests exist for every fixed defect
- CHANGELOG entries under `[2.3.0]`

### Phase 1 deliverables table

| Deliverable | Audit item | Owner signal | Verification |
|-------------|-----------|--------------|--------------|
| Multi-ecosystem lockfile check + tests | #9 | dependency engine | Per-ecosystem unit fixtures |
| `sectionCount` in AI-path docs dict | #8 | local_ai | Field parity test vs `_compute_docs_quality` |
| Single doc-repo weighting path | #12 | quality_scorer + analyzer | Reference-repo before/after diff posted in PR |
| Docs reality pass (workers, API.md) | #7 | docs | Link-check + endpoint crosswalk vs `routes.py` |
| schemas.py wired or removed | #3 | api + schemas | Either response_model on `/analyze`, or zero imports remain |
| Credential hygiene completion | #5 | ops | History scan output clean; detect-secrets hook active |
| Pipeline coverage kickoff | #4 | tests | `test_analyzer.py` + `test_quality_scorer.py` merged |

### Exit criteria checklist

- [ ] Backlog tally reads 12/12 resolved-or-deferred
- [ ] Every fix carries a regression test failing without the patch
- [ ] Neutral-fallback contract documented in ENGINES.md
- [ ] v2.3.0 released with complete changelog

---

## Phase 2 —” Score Quality Improvements (Nov—“Dec 2026)

**Goal:** make scores more accurate, more explainable, and harder to game.

- **Commit-sample depth control:** configurable commit page count (currently 100) with documented rate-limit trade-offs; expose effective sample size in report details
- **Confidence indicators:** attach a confidence tier to each dimension derived from input richness (e.g., 12 contributors > 1 contributor for bus factor); UI renders low-confidence dimensions with a subtle marker
- **Score deltas over time:** first-class diff view between consecutive reports (extend the `_previousReport` payload compare already attaches): per-dimension movement, new/removed findings
- **Reference benchmark suite:** pin ~50 representative repos; every scoring PR posts before/after table automatically in CI —” makes regressions visible before merge
- **Weight-bound review:** re-audit `PARAM_DEFS` min/max so RL training can't overfit oddities; publish default weights in SCORING.md
- **Outlier hardening:** exercise the extreme-repo paths (>10k files, 50KB+ READMEs, empty trees) with fixtures so outlier alerts stay accurate
- **Test coverage phase 2:** `test_self_healing.py`, `test_reinforcement.py` (quantization, Q-updates, persistence), expanded engines-with-real-trees suite

**Definition of done:** benchmark suite green in CI with published baselines; confidence tiers rendered; delta view merged; scorer/engine/self-healing/RL modules ‰¥80% covered.

### Phase 2 deliverables table

| Deliverable | Depends on | UI impact | Test impact |
|-------------|-----------|-----------|-------------|
| Commit-sample depth config + report field | #1 fix | Details panel note | Fixture with synthetic commits |
| Confidence tiers per dimension | Input-richness metrics | Subtle marker on low-confidence bars | Range/monotonicity tests |
| Report delta view (`_previousReport` extension) | compare endpoint | Diff card in compare screen | Golden-file diffs |
| Benchmark CI job (50 repos) | Stable scores post-#12 | None | CI artifact table |
| `PARAM_DEFS` audit + published weights | —” | SCORING.md update | Bound-violation property tests |
| Outlier fixtures (>10k files, huge README) | —” | None | Synthetic tree generators |
| self_healing + reinforcement suites | —” | None | ‰¥80% module coverage |

### Exit criteria checklist

- [ ] Scoring PRs cannot merge without before/after benchmark table
- [ ] Every dimension exposes a confidence value in `engineResults`
- [ ] Delta view shipped behind the existing compare flow
- [ ] Coverage gates enforced in CI for the four target modules

---

## Phase 3 —” Enhanced Engines (Jan—“Feb 2027)

**Goal:** deepen the four existing engines and make adding a fifth trivial.

### Architecture Engine
- Monorepo/workspace detection (npm workspaces, Nx, Bazel, Turborepo)
- Pattern confidence scores instead of binary matches
- Layer-violation heuristics using directory contracts (e.g., `domain/` importing from `ui/`)

### Security Engine
- Extend secret patterns with entropy-based detection alongside regex families (17 →’ 25+ patterns)
- Dependency CVE cross-reference via OSV-style advisory lookups, clearly marked as network-dependent and off by default
- Severity deduplication: same secret class across files collapses to one finding with occurrence count

### Dependency Engine
- Freshness signals comparing pinned versions against registry latest (opt-in, cached)
- License compatibility matrix checks (GPL-in-MIT conflicts etc.)
- Transitive-dependency risk hints from lockfiles where present (ties to #9 fix)

### Git Intelligence Engine
- Conventional-commit adherence trends (already computed) surfaced as suggestions
- Bus-factor narrative improvements when distribution is healthy vs fragile
- Branch hygiene signals (stale branch names, default-branch protection metadata where accessible)

### Platform
- **Engine SDK formalized:** stable data contract docs, a cookiecutter-style template engine, and contract tests any community engine must pass
- Engine versioning policy aligned with Â§8 SemVer rules

**Definition of done:** four engines each ship ‰¥2 new capabilities above; a fifth engine (community-provided) passes the contract test harness end-to-end.

### Phase 3 deliverables table

| Engine | New capability | Detection basis | Default state |
|--------|----------------|-----------------|---------------|
| Architecture | Monorepo workspace detection | Manifest/workspace config files | On |
| Architecture | Pattern confidence scores | Match-strength heuristics | On |
| Architecture | Layer-violation hints | Directory contract imports | Advisory only |
| Security | Entropy-based secret detection | Shannon entropy windows | On, low-severity |
| Security | CVE cross-reference | OSV-style advisory lookup | **Off** (network) |
| Security | Finding deduplication | Class + occurrence counts | On |
| Dependency | Freshness signals | Registry latest-version compare | **Off** (network, cached) |
| Dependency | License compatibility matrix | SPDX expression parsing | On |
| Dependency | Transitive risk hints | Lockfile parsing (needs #9 fix) | On where lockfiles exist |
| Git Intelligence | Convention trend suggestions | Conventional-commit ratio history | On |
| Git Intelligence | Bus-factor narratives | Contributor distribution bands | On |
| Git Intelligence | Branch hygiene signals | Branch names/ages from API data | On |

### Exit criteria checklist

- [ ] Contract-test harness published; template engine scaffold available
- [ ] All network-dependent features ship disabled by default with docs
- [ ] One community engine merged passing the harness
- [ ] ENGINES.md updated for every new capability

---

## Phase 4 —” API & Integration (Mar—“May 2027)

**Goal:** make the analyzer embeddable in developer workflows.

- **OpenAPI polish:** response models wired (resolves #3 properly), example payloads per endpoint, schema version header
- **Bulk/batch API:** async job endpoint accepting up to N=200 URLs with progress polling; supersedes ad-hoc scripting against `/analyze`
- **Report export:** PDF and Markdown exports generated server-side from stored reports
- **Webhooks:** subscribe to refresh-completion events; enables CI gating without polling
- **GitHub App integration (design spike →’ beta):** auto-analyze on push/PR with check-run annotations for security/doc regressions
- **Multi-tenant keys:** issued API keys with individual quotas and usage dashboards; slowapi limiter keyed per token rather than IP when authenticated
- **Ops ergonomics:** structured JSON logging option, Prometheus `/metrics` endpoint, backup/restore guide for `data/`
- **Test coverage phase 3:** auth flows, user routes, pagination/search edge cases

**Definition of done:** batch API + webhooks + export live behind feature flags in production config docs; one external integration (CI action or webhook consumer) demonstrated publicly.

### Phase 4 deliverables table

| Deliverable | API surface | Auth model | Flag state at ship |
|-------------|-------------|------------|--------------------|
| OpenAPI polish | Schema on all Stable-tier routes | n/a | Default on |
| Batch analysis jobs | `POST /api/jobs`, `GET /api/jobs/{id}` | API key required | Beta flag |
| PDF/Markdown export | `GET /api/report/{id}/export?format=` | Key for bulk, open for single | Default on |
| Webhooks | Registration + HMAC-signed events | Key-scoped secret | Beta flag |
| GitHub App | Check runs, install flows | GitHub app credentials | Spike →’ beta only |
| Multi-tenant keys | `Authorization: Bearer ak_*` | Per-key quotas | Admin-gated |
| `/metrics` endpoint | Prometheus text format | Network-restricted | Off by default |

### Exit criteria checklist

- [ ] Batch job processes 200 URLs without exceeding documented quota budgets
- [ ] Webhook payloads verifiable via published HMAC recipe
- [ ] One public integration demo (GitHub Action or CI gate) live
- [ ] Auth/user-route coverage ‰¥75%

---

## Phase 5 —” AI Enhancement (Jun—“Aug 2027)

**Goal:** improve narrative quality without sacrificing determinism.

- **Hybrid summaries:** localai remains the deterministic backbone; optional LLM pass *rewrites* (never re-scores) the summary for readability, with provider-attribution stamps in the report
- **Semantic README section embedding:** lightweight sentence embeddings (still CPU/local) upgrade TextRank relevance for Key Features extraction
- **Suggestion ranking:** suggestions ordered by expected score impact estimated from the benchmark suite, not heuristic order alone
- **Anomaly detection:** statistical flags when a repo deviates sharply from same-personality peers (score components, not content scanning)
- **Personality classifier v2:** trained (offline) on labeled corpus from the reference suite; still shipped as static rules + tables, no runtime model downloads
- **Multilingual README support:** section coverage recognizes common headings beyond English (InstallaciÃ³n, Installation franÃ§aise sets, etc.) with graceful fallbacks
- **RL evaluation harness:** replay-based backtesting comparing trained weights vs defaults across the benchmark suite; guardrails auto-revert harmful checkpoints

**Definition of done:** LLM path provably cannot alter numeric scores (property tests); embedding pipeline runs offline; suggestion impact estimates validated on benchmarks.

### Phase 5 deliverables table

| Deliverable | Determinism guard | Fallback behavior | Validation method |
|-------------|-------------------|-------------------|-------------------|
| Hybrid summary rewrite | Scores computed before/without LLM | localai summary if provider fails/unset | Property test: scores identical with LLM on/off |
| Local embeddings for TextRank | Pure NumPy, no downloads | Bag-of-words vectors | Benchmark relevance spot-checks |
| Impact-ranked suggestions | Estimates from benchmark deltas | Existing heuristic order | Ranked-correlation check |
| Peer anomaly flags | Statistical only, no content scan | Silent when sample too small | Synthetic outlier fixtures |
| Personality classifier v2 | Offline-trained static tables | v1 rules remain as fallback | Labeled-suite accuracy report |
| Multilingual section coverage | Extended heading dictionaries | English-only matching preserved | Per-language fixture READMEs |
| RL backtesting harness | Read-only replay of checkpoints | Auto-revert harmful weights | Before/after benchmark comparison |

### Exit criteria checklist

- [ ] Property test proving score invariance under provider changes is in CI
- [ ] No runtime model/network downloads exist anywhere in the default path
- [ ] Suggestion ordering validated against measured impact on the suite
- [ ] Backtesting report published with defaults-vs-trained results

---

## Phase 6 —” Community & Scale (Sep—“Nov 2027)

**Goal:** turn a strong tool into a sustainable ecosystem.

- **Public instance:** hosted analyzer with per-key quotas, transparent fair-use enforcement per Policies Â§7, and clear data-retention disclosures per Policies Â§3
- **Plugin marketplace:** community engines/detectors discoverable via registry manifest; sandboxing guidance and trust-level labeling
- **Integrations:** official GitHub Action, Slack/Discord notification recipes, VSCode extension spike
- **Localization:** i18n scaffolding for the frontend and report labels
- **Governance:** CONTRIBUTING promotion path (reviewer role), RFC process for major features, quarterly roadmap reviews published here
- **Sustainability:** sponsorship/donation infrastructure discussion; hosting-cost transparency for the public instance

**Definition of done:** public instance serving real traffic within fair-use limits; ‰¥5 community-contributed plugins; governance docs ratified.

### Phase 6 deliverables table

| Deliverable | Prerequisite | Trust/safety control | Success signal |
|-------------|--------------|---------------------|----------------|
| Public instance | Multi-tenant keys (P4) | Per-key quotas; published retention notice | Sustained traffic within limits for 60 days |
| Plugin marketplace | Engine SDK + contract tests (P3) | Registry manifest review; trust labels | ‰¥5 listed plugins |
| Official GitHub Action | Webhooks/App beta (P4) | Marketplace listing review | Installable one-liner in README |
| Slack/Discord recipes | Webhook HMAC docs | Template snippets only | Documented, copy-paste ready |
| VSCode extension | Stable REST tier | Read-only API usage | Spike demo, go/no-go decision |
| i18n scaffolding | Frontend label audit | Fallback-to-English guarantee | ‰¥2 languages translated |
| Governance ratification | Community input period | RFC archive on the wiki | Reviewer role + RFC process live |

### Exit criteria checklist

- [ ] Public-instance runbook (scaling, abuse handling, cost report) published
- [ ] Marketplace acceptance criteria enforced by CI check on submissions
- [ ] Quarterly roadmap review cadence executed at least once
- [ ] Governance documents ratified and linked from CONTRIBUTING

---

## Known Issues Backlog

Full register from the comprehensive audit (AGENTS.md). Status column reflects verification against current `main` code.

| # | Issue | Severity | File(s) | Effort | Status |
|---|-------|----------|---------|--------|--------|
| 1 | Git Intelligence non-functional (commits/branches never fetched) | Critical | `services/github.py`, `engines/git_intelligence.py` | Medium | œ… Fixed —” commits + branches now fetched |
| 2 | `flatten_tree()` crashes on list input | High | `engines/__init__.py` | Low | œ… Fixed —” polymorphic dict/list handling |
| 3 | `schemas.py` dead code (unwired Pydantic models) | Medium | `schemas.py`, `api/routes.py` | Medium/Low | ðŸ”´ Open —” wire as response models or delete |
| 4 | Insufficient tests for core analysis pipeline | High | `tests/*` | High | ðŸŸ¡ Partial —” suite exists since v2.2.0; pipeline/scorer gaps remain |
| 5 | Hardcoded GitHub token in `.env` (+ JWT_SECRET weakness) | High | `.env`, git history | Low | ðŸŸ¡ Partial —” .env gitignored; rotation/history-scrub/hook tasks remain |
| 6 | Missing `/api/engines` and `/api/engine/{name}` endpoints | Medium | `api/routes.py` | Low | œ… Fixed —” both endpoints implemented |
| 7 | Docs reference non-existent worker scripts | Low | README, wiki, `docs/API.md` | Low | ðŸ”´ Open —” docs cleanup needed |
| 8 | `docsQuality.sectionCount` missing in AI-pipeline path | Low | `models/local_ai.py` | Low | ðŸ”´ Open —” add field / unify helper use |
| 9 | Lockfile detection npm-only | Medium | `engines/dependency.py` | Low | ðŸ”´ Open —” broaden to all ecosystems |
| 10 | SecurityEngine never scans README | Medium | `analyzer.py` | Low | œ… Fixed —” README injected into `fileContents` |
| 11 | `compare_repos` always re-analyzes despite fresh cache | Medium | `api/routes.py` | Low | œ… Fixed —” freshness-gated reuse |
| 12 | Doc-repo scoring double-weighting | Low | `quality_scorer.py`, `analyzer.py` | Low | ðŸ”´ Open —” remove inner adjustment |

**Tally:** 5 fixed · 2 partial · 5 open.

### Remediation notes for open items

- **#3 (schemas.py):** the wiring path is preferred —” `AnalyzeRequest`/`FeedbackRequest`/`TrainRequest` move into schemas, and `AnalysisReport` becomes a response model on `/api/analyze`. If field mismatches prove costlier than expected by end of Phase 1, deletion is the accepted fallback; either outcome resolves the item.
- **#5 (credentials):** remaining tasks are operational: confirm rotation of the historical token, run the history scan (`git log --all -p -- .env`), extend `.env.example` with `JWT_SECRET` generation guidance, and activate a detect-secrets pre-commit hook with a checked-in baseline.
- **#7 (worker docs):** README project-structure block, Development-Guide commands, and the API.md batch example all need edits pointing to `workers/compact_train.py` and `scripts/batch_analyze.py`.
- **#8 (sectionCount):** smallest fix in the register —” compute the count from `sections` inside `_score_quality()` or import the shared helper; add a parity assertion against `_compute_docs_quality()`.
- **#9 (lockfiles):** replace line-level npm check with the broad list (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `pipfile.lock`, `poetry.lock`, `cargo.lock`, `go.sum`, `gemfile.lock`, `composer.lock`) or the simpler `'lock' in name or name.endswith('.sum')` heuristic; cover each ecosystem in tests.

### Backlog rules

- Every fix requires a regression test that fails without the patch
- Severity reassessment happens at each minor release; criticals can jump the queue into patches
- Items may be deferred only with written rationale in the tracking issue
- New discoveries enter this table via PR editing this page plus a linking issue

---

## Deprecation Roadmap

Per [Policies Â§9](Policies), removals follow announce →’ grace →’ remove across releases.

| Item | Announced | Grace ends | Removal target | Notes |
|------|-----------|------------|----------------|-------|
| Inner doc-repo adjustment in `compute_quality_scores()` (#12) | v2.4.0 notes | v2.5.0 | v2.5.0 | Personality weights become sole doc-repo calibration |
| npm-only lockfile branch (#9) | Replaced directly | —” | v2.4.0 (replacement ships) | Behavior fix, not surface removal; old finding text deprecated |
| Inline request models duplicating `schemas.py` (#3) | v2.4.0 notes | v2.6.0 | v2.6.0 | Shared models become response models |
| Worker-script references in docs (#7) | Next docs sweep | —” | Immediate (docs-only) | No runtime surface exists |
| Anonymous-heavy automation patterns | Documented | Ongoing | Public-instance launch | Fair-use enforcement tightens with multi-tenant keys |

Nothing currently deprecated breaks the REST contract within the v2.x line; breaking changes require the major-version process in [Policies Â§8](Policies).

---

## Success Metrics

### Product health

| Metric | Baseline (now) | Phase 2 exit | Phase 4 exit | Phase 6 exit |
|--------|----------------|--------------|--------------|--------------|
| Open audit defects | 5 (+2 partial) | ‰¤ 2 | ‰¤ 1 | 0 recurring classes |
| Core-pipeline test coverage | Partial suite | Scorer+analyzer ‰¥80% | Auth/user/routes ‰¥75% | Overall ‰¥85% |
| Benchmark regression alerts caught pre-merge | n/a (no suite) | 100% of scoring PRs | 100% sustained | 100% sustained |
| Neutral-fallback dimensions without explanatory finding | Tracked in #1-class bugs | 0 allowed by contract | 0 | 0 |

### Reliability & performance

| Metric | Target |
|--------|--------|
| Median analysis latency (typical repo) | ‰¤ 15 s |
| Large-repo (‰¥10k files) latency | ‰¤ 30 s |
| Analysis success rate (valid public URLs) | ‰¥ 99% excluding upstream GitHub failures |
| Report load latency (cached) | ‰¤ 200 ms |
| CI duration (full pipeline) | ‰¤ 10 min |

### Adoption & community

| Metric | Baseline | Phase 6 goal |
|--------|----------|--------------|
| External contributors (non-maintainer merged PRs / quarter) | ~1 | ‰¥ 8 |
| Community engines/plugins passing contract tests | 0 | ‰¥ 5 |
| Self-host deployments observed (issue/telemetry-free proxies: forks, Docker pulls) | unmeasured | instrumented & published |
| Median time-to-first-response on issues | ‰¤ 3 business days (target) | ‰¤ 2 business days measured ‰¥95% |
| Public instance uptime (post-launch) | —” | ‰¥ 99.5% monthly |

### Measurement discipline

Numbers are collected from CI artifacts, benchmark-suite reports, and repository analytics —” never from telemetry embedded in self-hosted instances (privacy policy forbids phone-home). Quarterly roadmap reviews publish actuals vs targets on this page.

---

## Risk Register

Risks tracked alongside the plan, reviewed at each quarterly roadmap check-in:

| # | Risk | Likelihood | Impact | Mitigation | Early-warning signal |
|---|------|------------|--------|------------|---------------------|
| R1 | GitHub API contract/limit changes break fetching or inflate quota cost | Medium | High | Isolated client module; configurable sample depth (P2); cache-first patterns | New 4xx families in client error logs |
| R2 | Scoring changes trigger community distrust ("my score dropped") | Medium | Medium | Benchmark before/after tables on every scoring PR; delta explanations in compare view | Spike in issues after a scoring release |
| R3 | Maintainer bandwidth shortfall stalls phases | Medium | High | Phase slicing keeps items shippable independently; reviewer promotion path (P6); scope-cut over quality-cut | PR review latency trending past SLA |
| R4 | RL tuning overfits and degrades score quality | Low—“Medium | High | Weight min/max bounds; backtesting harness with auto-revert (P5) | Backtest divergence between trained/default weights |
| R5 | Cloud AI provider drift (model deprecations, pricing) | Medium | Low | Providers are optional; localai is the complete fallback; provider-attribution stamps | Provider API deprecation notices |
| R6 | Public instance abuse exhausts quotas/costs | High (if launched) | Medium | Per-key quotas, fair-use enforcement (Policies Â§7), reverse-proxy blocks, cost dashboard | 429 rates climbing week-over-week |
| R7 | Community plugins introduce unsafe code | Medium | Medium | Contract tests + trust labels + sandboxing guidance; no privileged defaults | Harness failures on submissions |
| R8 | Scope creep dilutes determinism promise (LLM creep into scoring) | Low | Critical | Property test asserting score invariance under provider changes, enforced in CI | Any PR touching scorers with provider calls |

Escalation rule: any risk showing its early-warning signal for two consecutive weeks gets a dedicated mitigation issue, regardless of phase.

---

## Parking Lot

Ideas deliberately deferred —” recorded so they aren't re-proposed from scratch, none currently scheduled:

- **README template generator** —” suggest README improvements from detected section gaps (needs P2 impact estimates to rank suggestions meaningfully)
- **Repo-vs-peer benchmarking** —” "how does this compare to similar libraries" views (depends on personality clusters maturing in P5)
- **Migration guide generator** —” outdated-dependency →’ upgrade-path suggestions (blocked on CVE/freshness lookups from P3)
- **License compatibility checker UI** —” surfaced as a first-class card rather than an engine detail (follows P3 dependency work)
- **PDF report branding** —” custom logos/footers for organizational exports (follows P4 export plumbing)
- **Historical trend dashboards** —” long-run score charts per repo (requires retention policy decisions with Policies Â§3)
- **Contributor network visualization** —” graph view of collaboration patterns (Git Intelligence extension, post-P3)
- **Automated improvement PRs** —” bot opening docs/CI skeleton PRs against analyzed repos (ethics/ToS review required before any scheduling)

---

## Influencing the Roadmap

1. **Check this page and open issues first** —” your idea may be scheduled already
2. **Open an `enhancement` issue** describing problem, proposed behavior, and alternatives
3. **Champion it** —” proposals with working prototypes or benchmark evidence move fastest
4. **Maintainer triage** assigns phase/quarter labels; anything not fitting the vision gets honest, reasoned closure
5. **Breaking-change proposals** additionally follow the RFC-lite process adopted in Phase 6
6. **Contribute directly** —” a focused PR referencing an unscheduled idea is the strongest form of advocacy; triage will slot it into a phase after merge

### What speeds acceptance

- Evidence: benchmark numbers, reproduction repos, or user impact data
- Alignment: items matching an existing phase's goal need no re-planning debate
- Fit: changes that respect the non-goals (Â§1) and stability tiers ([Policies Â§9](Policies))
- Tests: proposals arriving with failing-test-first implementations review fastest

The roadmap is itself versioned —” major reshuffles are announced in release notes, and this page carries a changelog footer from v2.4.0 onward.

---

> **Next steps:** [Home](Home) · [FAQ](FAQ) · [Policies](Policies) · [Scoring](Scoring) · [Contributing](Contributing)
>
> [Architecture](Architecture) · [Configuration](Configuration) · [Development-Guide](Development-Guide) · [Extending](Extending) · [API-Reference](API-Reference)
