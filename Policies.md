# Policies

This page consolidates every governing policy for the **AI GitHub Repository Analyzer** project: security disclosure, data privacy, licensing, community conduct, contribution rules, API fair use, release management, deprecation handling, and support commitments.

**Applies to:** all repositories under the [learnerforge/AI-GitHub-Repository-Analyzer](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer) organization, all releases from v2.x onward, and all participants in issues, pull requests, discussions, and wiki edits.

Last updated: August 2026

---

## Contents

1. [Policy Enforcement Overview](#1-policy-enforcement-overview)
2. [Security Policy](#2-security-policy)
3. [Data Privacy Policy](#3-data-privacy-policy)
4. [License](#4-license)
5. [Code of Conduct](#5-code-of-conduct)
6. [Contribution Policy](#6-contribution-policy)
7. [API Usage & Fair Use Policy](#7-api-usage--fair-use-policy)
8. [Release Policy](#8-release-policy)
9. [Deprecation Policy](#9-deprecation-policy)
10. [Support & Maintenance Policy](#10-support--maintenance-policy)
11. [Contact Information](#11-contact-information)

Sub-section numbering within each policy is stable and citable (e.g., "Policies Â§2.3" refers to the response-timeline SLAs above).

---

## 1. Policy Enforcement Overview

Policies are enforced through a layered model: automated checks catch mechanical violations (lint, secrets, rate limits), maintainers handle judgment calls (conduct, scope disputes), and the community escalates unresolved conflicts to the project lead.

```mermaid
flowchart TD
    A[Policy-relevant event] --> B{Event type?}

    B -->|Code change| C[Automated CI gates]
    B -->|Security report| D[Private disclosure track]
    B -->|API traffic| E[Runtime enforcement]
    B -->|Behavior issue| F[Conduct track]

    C --> C1[ruff + black pass?]
    C1 -->|No| C2[PR blocked - fix required]
    C1 -->|Yes| C3[pytest green?]
    C3 -->|No| C2
    C3 -->|Yes| C4[Secret scan clean?]
    C4 -->|No| C5[PR blocked + token rotation review]
    C4 -->|Yes| C6[Maintainer review]

    D --> D1[Ack within 48h]
    D1 --> D2[Assess severity]
    D2 --> D3{Severity?}
    D3 -->|Critical| D4[Patch within 7 days]
    D3 -->|High| D5[Patch within 14 days]
    D3 -->|Medium/Low| D6[Patch next scheduled release]
    D4 --> D7[Coordinated disclosure]
    D5 --> D7
    D6 --> D7

    E --> E1[slowapi limiter]
    E1 -->|Limit hit| E2[429 response logged]
    E1 -->|Within limits| E3[Request served]

    F --> F1[Warning issued]
    F1 --> F2{Repeated?}
    F2 -->|No| F3[Resolved]
    F2 -->|Yes| F4[Temporary restriction]
    F4 --> F5{Continued?}
    F5 -->|Yes| F6[Permanent ban]

    C6 --> G[Merge + release per SemVer]
    D7 --> G

    style A fill:#0969da,color:#fff
    style D fill:#d1242f,color:#fff
    style G fill:#1a7f37,color:#fff
```

Every enforcement action is recorded —” CI logs, security advisories, rate-limit counters, or conduct notes —” so decisions are auditable and consistent.

---

## 2. Security Policy

### 2.1 Supported Versions

Only the latest minor release line receives security fixes. Older lines may receive critical patches at maintainer discretion during a grace window.

| Version | Status | Security fixes | Notes |
|---------|--------|----------------|-------|
| 2.3.x | œ… Supported | Yes | Current line; receives fixes and patches |
| 2.2.x | š ï¸ Grace | Critical only | Until v2.4.0 ships, then end-of-life |
| 2.1.x | Œ End-of-life | No | Upgrade required |
| 2.0.x | Œ End-of-life | No | Upgrade required |
| 1.0.x | Œ End-of-life | No | Historical only |

Self-hosters should pin to `2.3.x` and subscribe to release notifications. Because this project moves quickly (see [Release Policy](#8-release-policy)), skipping at most one minor version is considered safe; larger jumps should read the changelog carefully.

### 2.2 Reporting a Vulnerability

Report vulnerabilities **privately** via GitHub's *Security →’ Report a vulnerability* (private advisory) feature on the main repository, or by contacting the maintainers directly using the addresses in [Contact Information](#11-contact-information).

**Do not open a public issue, discussion, PR, or social post describing an unpatched vulnerability.**

Please include:

- A clear description of the vulnerability and its class (e.g., SSRF, path traversal, secret exposure)
- Step-by-step reproduction instructions or a proof of concept
- Affected version(s) and commit SHA if known
- Your assessment of impact and exploitability
- Any suggested mitigation (optional but appreciated)

Acknowledgment happens within **48 hours**. If you don't hear back in that window, follow up privately —” delivery failures happen.

### 2.3 Response Timeline SLAs

| Stage | Target | Applies to |
|-------|--------|------------|
| Acknowledgment | ‰¤ 48 hours | All reports |
| Initial assessment (severity + validity) | ‰¤ 5 business days | All reports |
| Critical fix released | ‰¤ 7 days | RCE, secret leakage, auth bypass |
| High fix released | ‰¤ 14 days | XSS, injection, SSRF with impact |
| Medium/Low fix | Next scheduled release | Informational, hardening |
| Public disclosure | Coordinated with reporter | After patch availability |

Severity follows CVSS v3.1 qualitative bands combined with practical exploitability in the default (self-hosted) configuration. The maintainers may adjust timelines with notice if a fix requires upstream dependency changes; reporters will never be left without status updates for more than 7 days.

### 2.4 Scope

**In scope:**

- The FastAPI application (`backend/`), including routes, auth, and middleware
- The analysis pipeline and its outputs (data leakage across analyzed repos, report tampering via PATCH endpoints)
- JWT authentication and saved-repo authorization logic
- Docker image configuration and default compose settings
- Frontend single-page app (XSS, unsafe hrefs, CSP bypasses) —” note v2.2.0 already fixed escapeHtml/safeHref classes
- Default configuration that weakens security posture

**Out of scope:**

- GitHub-side rate limiting, availability, or API design decisions outside our control
- Vulnerabilities requiring physical access or full host compromise as precondition
- Social engineering of hosting providers
- Reports about non-default configurations where the operator explicitly weakened controls (e.g., disabling auth entirely on a public host)
- Spam or volume-based denial of service against self-hosted instances

### 2.5 Severity Classification Guide

Reporters don't need to assign severity —” assessors do —” but the following rubric keeps expectations aligned:

| Severity | Definition | Illustrative examples |
|----------|------------|----------------------|
| Critical | Remotely exploitable with major confidentiality/integrity impact, or secret-material exposure | Auth bypass yielding admin actions; report tampering across users; token leakage through logs |
| High | Exploitable with meaningful impact but constrained preconditions | Stored XSS in report fields reaching other users; SSRF via analyze URL against internal network |
| Medium | Limited impact, requires unusual configuration, or defense-in-depth failure | Path traversal in report IDs on misconfigured hosts; weak default JWT handling |
| Low | Hardening gaps, informational disclosure without privilege gain | Verbose error messages revealing stack internals; missing security header |

Severity drives only the SLA clock (Â§2.3); every valid report is fixed regardless of band.

### 2.6 Incident Response Runbook

When a confirmed vulnerability affects a released version:

1. **Freeze scope** —” reproduce on `main` and on the newest tagged release; determine affected range precisely
2. **Private patch** —” develop on a private fork/branch; CI must pass including a regression test that fails without the fix
3. **Coordinated release** —” cut a patch release with an upgraded changelog entry marked **Security**; embargo lifts simultaneously with publication
4. **Advisory** —” publish the GitHub Security Advisory (credit reporter per their preference), link from CHANGELOG and README badge if critical
5. **Post-incident review** —” within 10 business days for criticals: how it entered, why tests missed it, which guardrail prevents recurrence; findings summarized publicly when they don't expose exploit detail

If exploitation is observed in the wild before patching, step order compresses: emergency patch first, advisory follows as soon as accurate.

### 2.7 Safe Harbor

We consider good-faith research conducted within this policy authorized activity. As long as you avoid privacy violations, data destruction, degradation of service for others, and public disclosure before coordinated release, we will not pursue legal action and will publicly credit you (unless you prefer anonymity) in the advisory.

### 2.8 Secret Handling (Project Operations)

- `.env` files are gitignored and must never be committed; CI runs a secret scan as a gate
- Any credential observed in git history is treated as compromised and must be rotated immediately, followed by history scrubbing per GitHub's guidance
- `JWT_SECRET` values committed anywhere trigger immediate rotation and user-notification in the release notes
- Analysis reports redact matched secret fragments; raw secret values must never appear in reports, logs, or test fixtures

### 2.9 Dependency Security

Dependencies are pinned in `requirements.txt`/`pyproject.toml`. CI includes an automated vulnerability scan; findings block merges when a reachable, fixed-version upgrade exists. Upgrades for security purposes may ship as patch releases outside the normal feature cadence.

---

## 3. Data Privacy Policy

### 3.1 What Data Is Collected (Fetched)

When analyzing a repository, the analyzer retrieves **publicly available** GitHub metadata:

- Repository name, owner, description, topics, license identifier
- File tree structure —” file names, paths, sizes, directory nesting (not file contents, except manifests below)
- Language byte breakdown
- README content (public, fetched via the GitHub contents endpoint)
- Dependency manifest contents (`package.json`, `requirements.txt`, `Cargo.toml`, etc.)
- Commit metadata for the most recent ~100 commits (author name/login, message, dates)
- Branch names and default branch
- Contributor usernames, avatars URLs, and contribution counts
- Star, fork, watcher, and open-issue counts

For user-level profiling (`/api/user/*`), the same categories apply at account level: public profile fields, public repos, activity patterns.

### 3.2 Data Flow

```mermaid
flowchart LR
    U[Operator / End user] -->|repo URL| APP[Analyzer instance]
    APP -->|public metadata requests| GH[(GitHub API)]
    GH -->|repo payload| APP
    APP -->|report JSON| FS[(data/results/)]
    APP -->|experience tuples| TR[(data/training/)]
    APP -.->|only if AI_PROVIDER set| LLM[Cloud AI provider]
    APP -->|HTTP response| U

    style APP fill:#0969da,color:#fff
    style LLM fill:#bf8700,color:#fff
    linkStyle 5 stroke-dasharray: 5 5
```

The dashed path is opt-in only. With defaults, the analyzer's outbound traffic is exclusively to `api.github.com`.

### 3.3 What Is Never Collected

- Source file bodies beyond dependency manifests and README
- Private repository content (unless the operator supplies a token with access and chooses to analyze it —” see Â§3.7)
- Credentials, cookies, browser fingerprints
- End-user IP addresses in stored reports (the runtime limiter sees IPs transiently but does not persist them)
- Third-party analytics or telemetry —” none exist in the codebase

### 3.4 Where Data Is Stored

| Artifact | Location | Format |
|----------|----------|--------|
| Analysis reports | `data/results/{owner}-{repo}.json` | JSON, unencrypted |
| RL training experiences | `data/training/` | JSON/JSONL |
| Model checkpoints | `data/checkpoints/` | JSON |
| Runtime logs | `data/logs/` | Text |
| Auth accounts | SQLite database in `data/` | SQLite |

All state is local to the deployment directory. There is no cloud sync and no phone-home.

### 3.5 Retention & Deletion

Reports persist indefinitely until deleted. To exercise deletion:

- **Single report:** delete `data/results/{owner}-{repo}.json`
- **Everything:** stop the server and remove `data/` (checkpoints/training regenerate on demand)
- **Via API:** `PATCH /api/report/{owner}/{repo}` can clear selected fields today; bulk-deletion endpoints are planned under the roadmap's Phase 4

Operators running multi-user instances are responsible for honoring deletion requests they receive; this document defines the mechanism, not the operator's SLA to their own users.

### 3.6 Third-Party Processors

| Processor | When contacted | Data shared |
|-----------|----------------|-------------|
| GitHub API | Every analysis | Repository URL / identifiers only |
| Gemini / Groq / OpenAI | Only if `AI_PROVIDER` set accordingly | README excerpt (‰¤20KB), topics, description, file-tree summary |

With the default `localai` provider, **no data leaves your machine**. Enabling a cloud AI provider sends repository-derived text to that vendor under their data-processing terms —” operators must make that choice deliberately and disclose it to their users.

### 3.7 GDPR Considerations (for Self-Hosters)

The software is a tool; the operator deploying it is the data controller for their instance. Relevant mappings:

- **Lawful basis:** typically legitimate interest (public-data quality evaluation) or consent (your own repos)
- **Data minimization:** only public metadata listed in Â§3.1 is processed
- **Storage limitation:** retention is indefinite by default —” controllers should define and enforce their own purge policy using Â§3.4
- **Access/portability:** reports are plain JSON, trivially exportable
- **Erasure:** direct file deletion as described above
- **Personal data present:** GitHub usernames, avatar URLs, commit author names, and contributor statistics constitute personal data; treat report JSON accordingly

### 3.8 Private Repository Analysis

Analyzing private repos requires an access-bearing token supplied by the operator. Resulting reports inherit the sensitivity of the source material: they land unencrypted in `data/results/` and include structure, manifests, and README text. Recommendations for private-repo workflows: dedicate a separate instance, encrypt backups, restrict filesystem permissions, and purge promptly after evaluation.

### 3.9 User-Level (Developer Intelligence) Analysis

The v2.2.0 user-profiling feature (`/api/user/*`) processes **public** GitHub profile data only: public bio fields, public repository lists, contribution activity patterns, and organizational memberships visible on the public profile.

Additional obligations for operators exposing this feature:

- The analyzed person is themselves a data subject; operators should provide them a deletion path identical to Â§3.5
- Profiling outputs are heuristic assessments of *repositories and activity patterns*, not character judgments; UI copy must not present them otherwise
- Automated re-scanning of individuals at volume falls under prohibited uses in Â§7.4

---

## 4. License

The project is licensed under the **MIT License**. The authoritative text lives in [LICENSE](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/blob/main/LICENSE).

### 4.1 What You CAN Do

- Use, copy, and modify the software for any purpose, including commercial products and internal tools
- Distribute originals and modifications, privately or publicly
- Sublicense and relicense your modified distributions
- Embed it in larger works without releasing those works' source

### 4.2 What You CANNOT Expect

- **No warranty:** the software is provided "as is"; nothing breaks liability-wise because a score was wrong or an instance went down
- **No trademark grant:** the project name and logos are not licensed to you for derivative promotion; say "based on AI GitHub Repository Analyzer" rather than presenting forks as official
- **No attribution removal obligation evasion:** the license notice must accompany substantial copies of the code

### 4.3 Attribution Guidance

Keep the copyright + permission notice in anything that bundles the code. If your product prominently uses the analyzer (e.g., a hosted scanning service), a mention in your documentation is appreciated though not legally required beyond the notice itself.

### 4.4 Contributor License Terms

Contributions are accepted under the project's MIT license —” by opening a PR you certify the contribution is yours (or you have rights to it) and license it under MIT. No CLA is required; the DCO-style certification in Â§6.5 applies.

---

## 5. Code of Conduct

### 5.1 Our Standard

Be respectful. We want contributors, question-askers, and critics alike to participate without facing harassment, condescension, or discrimination. Technical disagreement is welcome and necessary; personal attacks are not.

### 5.2 Expected Behavior

- Assume good faith, especially from newcomers whose questions are answered in this wiki
- Critique code, not people ("this approach leaks the token" vs "you're careless")
- Accept correction gracefully and correct others gently
- Keep threads on-topic; move tangents to new issues/discussions
- Respect differing time zones and volunteer availability —” no demanding instant replies

### 5.3 Unacceptable Behavior

- Harassment, insults, or discriminatory language of any kind
- Trolling, deliberate provocation, or bad-faith engagement
- Publishing others' private information (doxxing), including leaked tokens/keys
- Sexualized language or imagery in project spaces
- Sustained disruption of discussions after moderation requests
- Advocating or requesting help with violating the [Acceptable Use](#74-prohibited-uses) rules below

### 5.4 Scope of Applicability

This conduct policy governs all project spaces: the repository and its issues/PRs, the wiki, discussions, official chat channels if any, and community contexts where someone is representing the project. It applies to maintainers, contributors, and users alike —” maintainer status grants no exemption.

| Context | Governed? | Governing rule set |
|---------|-----------|--------------------|
| Issues, PRs, discussions | Yes | This policy |
| Wiki edits | Yes | This policy |
| Forks' own communities | No —” their rules | MIT notice still applies |
| Private repos analyzed by self-hosted instances | No | Operator's own policies; Â§7.4 still binds tool use |
| Social media discussions about the project | Partially | Harassment clauses apply where a project member is targeted for project participation |

### 5.5 Enforcement Ladder

1. **Warning** —” a maintainer identifies the behavior privately and requests correction
2. **Temporary restriction** —” repeated behavior leads to a timed mute/block from project spaces
3. **Permanent ban** —” severe or persistent violations after restrictions

Severe violations (threats, doxxing, harassment campaigns) skip straight to permanent ban. Decisions are made by the maintainer team; appeals can be sent privately via [Contact Information](#11-contact-information) and are reviewed by a different maintainer than the one who issued the action.

### 5.6 Reporting Conduct Issues

Report privately to the contacts in Â§11 with links/screenshots and context. Reports are confidential, reviewed within 5 business days, and the reporter is informed of the outcome. Retaliation against reporters is itself a violation.

---

## 6. Contribution Policy

### 6.1 PR Requirements Checklist

A mergeable PR has:

- [ ] Focused scope —” one feature or one fix
- [ ] `ruff check backend/` passes; black formatting applied
- [ ] `pytest` passes locally, including new tests for the change
- [ ] New features carry tests; bug fixes carry a regression test
- [ ] Docs updated when usage/config/API/report shape changes
- [ ] Conventional commit messages (Â§6.3)
- [ ] No secrets, tokens, or credentials committed
- [ ] CI green (lint, tests, coverage, security scan, build)
- [ ] Scoring-affecting changes note expected movement on reference repos

### 6.2 Review Process

1. Maintainers triage and respond within **3—“5 business days**
2. Feedback arrives inline on the PR; requested changes are expected as push commits
3. Once approved, a maintainer merges (squash preferred for noisy histories)
4. Stale PRs (>30 days inactive after review comments) may be closed; reopening is always welcome

Review priority: security fixes > critical bugs > regressions > features > docs > style. First-time contributors get explicit onboarding feedback rather than bare rejections.

#### 6.2.1 PR Lifecycle

```mermaid
flowchart LR
    A[PR opened] --> B{CI green?}
    B -->|No| C[Author pushes fixes]
    C --> B
    B -->|Yes| D[Triage + reviewer assigned]
    D --> E{Changes needed?}
    E -->|Yes| F[Inline feedback]
    F --> C
    E -->|No| G[Approved]
    G --> H[Maintainer merges - squash]
    H --> I[Release notes entry]

    style A fill:#0969da,color:#fff
    style H fill:#1a7f37,color:#fff
```

#### 6.2.2 Review Statuses

| Status | Meaning | Author action |
|--------|---------|---------------|
| `needs-review` | Queued for triage | Wait; ping after 7 days is fine |
| `changes-requested` | Blocking feedback present | Push commits, re-request review |
| `approved` | Accepted, awaiting merge | Nothing |
| `on-hold` | Blocked on design discussion or upstream | Join the linked issue |
| `stale` | 30+ days inactive post-feedback | Comment to revive, or reopen later |

### 6.3 Commit Message Standards

Format: `component: brief description` with an optional body explaining what and why.

```
scorer: add trainable parameter for test coverage weight

fixes #42 where repos with high test coverage were under-scored
```

Rules:

- Subject ‰¤ 72 chars, lowercase start, imperative mood, no trailing period
- Component prefix matches the touched area (`scorer`, `engine/security`, `api`, `readme`, `docs`, —)
- Reference issues as `#NNN`; use `fixes #NNN` when the PR closes it
- Body wraps at ~100 chars and explains *why*, not just *what*

### 6.4 What Gets Rejected

Mixed-purpose refactors bundled with features; changes without tests; breaking API/schema changes proposed without an issue-first discussion; generated-code dumps without explanation; contributions that violate GitHub ToS or the acceptable-use rules in Â§7.4.

### 6.5 Contribution Certification

By submitting you affirm that: (a) the contribution is your original work or you have the right to submit it; (b) it is licensed under the project's MIT license; (c) maintainers may modify or, in exceptional cases, revert/remove it. Sign-off trailers (`Signed-off-by:`) are welcome but not enforced.

### 6.6 Issue Quality Standards

Bug reports: version, environment, minimal reproduction, expected vs actual. Feature requests: problem statement, proposed behavior, alternatives considered. Security issues: **never** here —” use Â§2.2. Maintainers may close duplicates, redirect misfiled security reports, and label freely; labels are organizational, not judgments of worth.

---

## 7. API Usage & Fair Use Policy

### 7.1 Instance-Level Rate Limits

The application enforces IP-keyed request limiting via slowapi. Exceeding a limit returns HTTP 429 with `{'detail': 'Rate limit exceeded. Please try again later.'}`. Limits are configurable at deploy time; defaults suit interactive UI usage plus light automation, not continuous scraping.

### 7.2 Upstream Budget Awareness

Every analysis consumes roughly 8—“14 GitHub API calls. Anonymous operation shares 60/hour per IP; a token raises the ceiling to 5,000/hour. Clients integrating against an analyzer instance should:

- Reuse results —” the in-memory cache makes identical analyses free for 300 seconds
- Batch comparisons within the documented cap of 5 repos per `/api/compare` call
- Schedule bulk work off-hours and space requests out
- Honor 429s with exponential backoff instead of tight retries

### 7.3 Permitted Uses

- Interactive analysis through the bundled frontend or your own client
- CI/CD gating on your own repositories (e.g., fail builds below a security threshold)
- Research, benchmarking, and educational use with reasonable volume
- Building tools on top of the REST API, including commercial ones, subject to the MIT license

#### 7.3.1 Client Backoff Reference

Integrators should implement exponential backoff with jitter on 429/5xx responses:

```python
import random, time, httpx

def analyze_with_retry(url: str, attempts: int = 4) -> dict:
    for i in range(attempts):
        resp = httpx.post('http://localhost:3000/api/analyze',
                          json={'url': url}, timeout=60)
        if resp.status_code == 200:
            return resp.json()['report']
        if resp.status_code in (429, 502, 503, 504):
            delay = min(60, (2 ** i) + random.uniform(0, 1))
            time.sleep(delay)
            continue
        resp.raise_for_status()   # non-retryable client error
    raise RuntimeError('analysis unavailable after retries')
```

#### 7.3.2 Quota Planning Table

| Workload | Analyses/hour | GitHub calls/hr (‰ˆ12 per analysis) | Recommended setup |
|----------|---------------|------------------------------------|-------------------|
| Occasional manual use | ‰¤ 7 | ‰¤ 84 | Anonymous OK |
| Active development loop | 30—“100 | 360—“1,200 | Single PAT |
| Team instance | 100—“400 | 1,200—“4,800 | Primary + backup PATs |
| Batch/CI workloads | Scheduled windows | Budget explicitly | Backup token + off-peak scheduling |

Plan headroom at roughly 70% of quota so interactive users are never starved by automation.

### 7.4 Prohibited Uses

- Mass scraping or harvesting of GitHub data through the analyzer
- Reselling raw GitHub metadata extracted via the tool in ways violating GitHub's Terms of Service
- Competitive intelligence against private repositories without owner consent
- Deliberate load generation intended to exhaust quotas or degrade the service
- Presenting deterministic heuristic scores as certified audits (scores are decision support, not assurance)

### 7.5 Enforcement

Abusive clients receive 429s automatically; sustained abuse may lead to IP blocks at the reverse-proxy level on operated instances, and —” for public instances when they launch —” account-level keys with explicit quotas. Fair-use questions are welcome via [Contact Information](#11-contact-information) before volume integrations are built.

---

## 8. Release Policy

### 8.1 Versioning Scheme

The project adheres to [Semantic Versioning](https://semver.org/) with `MAJOR.MINOR.PATCH` tags and a [Keep a Changelog](https://keepachangelog.com/) format `CHANGELOG.md`.

| Bump | Triggers | Examples |
|------|----------|----------|
| MAJOR | Breaking API contract, report schema, config keys, or Python baseline | Removing an endpoint; changing `qualityScores` shape |
| MINOR | New features, new engines/dimensions, notable behavior changes, deprecations | User-analysis engine (v2.2.0); new engine type |
| PATCH | Bug fixes, doc updates, dependency security bumps, internal refactors | Neutral-score fix; lockfile detection widening |

### 8.2 Cadence

- **Patch releases:** as needed, typically within 2 weeks for critical bugs, next-window otherwise
- **Minor releases:** roughly every 2—“4 weeks while the roadmap is active
- **Major releases:** rare, announced at least one minor cycle ahead with migration notes

Dates appear in the changelog as `YYYY-MM-DD` (e.g., `[2.2.0] - 2026-08-20`).

### 8.3 Breaking Changes

Breaking changes require: an issue documenting the change and rationale, a deprecation period per Â§9, migration guidance in the changelog entry, and (where feasible) a compatibility shim for one minor release. Silent breakage is a bug —” if you observe one, file it as such.

### 8.4 Changelog Discipline

Every user-visible change lands under Added / Changed / Fixed / Removed / Deprecated in the unreleased section at merge time. Release notes summarize that section; internal-only refactors may be summarized in one line. Wiki pages update in the same release that changes documented behavior.

### 8.5 Branching & Hotfix Model

Development happens on `main`, which is kept releasable. Feature work lands via short-lived branches; release tags point at `main` commits that pass the full checklist.

**Hotfix path (security or critical regressions):**

1. Branch `hotfix/<topic>` from the affected tag
2. Apply fix + regression test; CI must pass
3. Tag a patch version immediately after merge to `main`
4. Backport note in CHANGELOG identifying affected versions

There are no long-running maintenance branches today; if a second supported line becomes necessary (per Â§2.1), it will be cut as `release/2.3.x` and documented here.

### 8.6 Release Checklist

- [ ] CHANGELOG section finalized and dated
- [ ] Version strings bumped (pyproject/main.py health payload)
- [ ] Full test suite + lint + security scan green on the release commit
- [ ] Docker image build verified
- [ ] Tag pushed; GitHub Release published with notes
- [ ] Wiki/docs reflect any behavioral changes

---

## 9. Deprecation Policy

### 9.1 Lifecycle

1. **Announce (minor N):** deprecation noted in changelog, docs, and where applicable via `Deprecation` headers or log warnings
2. **Grace (minor N and N+1):** old behavior still works; warnings emitted
3. **Removal (major or minor N+2):** deprecated surface removed; changelog lists it under Removed

Minimum warning window: **one minor release** for additive-safe removals, **two minor releases** for anything with known external consumers (endpoints, env vars, report fields).

### 9.2 Currently Deprecated / Under Review

| Item | Status | Replacement | Planned removal |
|------|--------|-------------|-----------------|
| Doc-repo double weighting inside `compute_quality_scores()` | Under review (audit Bug #12) | Personality-weight blending only | v2.4.x decision pending |
| npm-only lockfile detection branch | Being replaced (audit Bug #9) | Multi-ecosystem lockfile list | v2.4.0 |
| Inline request models duplicated from `schemas.py` | Under review (audit Bug #3) | Shared Pydantic models wired into routes | v2.5.0 target |
| `workers/train.py`, `workers/worker.py`, `workers/evaluate_edges.py` doc references | Docs-only removal (audit Bug #7) | `workers/compact_train.py`, `scripts/batch_analyze.py` | Next docs sweep |

### 9.3 Surface Stability Tiers

Not all code carries the same stability promise. When evaluating whether a change is "breaking," consult these tiers:

| Tier | Surfaces | Promise |
|------|----------|---------|
| **Stable** | REST endpoints, report JSON top-level fields, env var names/semantics, CLI entry points | Deprecation lifecycle enforced; never removed without notice window |
| **Evolving** | Nested report details (`engineResults`, `advancedSignals` internals), suggestion text, scoring weights defaults | Best-effort compatibility; changes noted in changelog; may shift between minors |
| **Internal** | Anything prefixed `_`, module layout under `backend/models/*`, engine data contracts pre-SDK | No stability promise; may change in any release |

Consumers should integrate against Stable surfaces and pin versions when depending on Evolving ones.

### 9.4 Deprecating Your Own Fork Surfaces

Downstreams embedding the code should mirror this lifecycle in their products; the project makes no promises about stability of modules explicitly marked private (leading underscore) —” those may change in any release.

---

## 10. Support & Maintenance Policy

### 10.1 Channels

| Channel | Purpose | Response expectation |
|---------|---------|---------------------|
| GitHub Issues | Bugs, features, reproducible problems | Triage ‰¤ 3 business days |
| GitHub Discussions | Questions, ideas, show-and-tell | Best-effort community |
| Private security contact | Vulnerabilities only | ‰¤ 48 hours (see Â§2.3) |
| Wiki & docs | Self-service answers | Continuously updated |

### 10.2 Maintenance Commitments

The project is maintained by volunteers. We aim to acknowledge issues within 3 business days, provide initial substantive feedback within 5, ship critical-bug patches within 2 weeks, and keep `main` releasable at all times. These are targets, not contractual obligations.

### 10.3 Support SLA Matrix

| Request class | First response | Resolution target | Owner |
|---------------|----------------|-------------------|-------|
| Security vulnerability | ‰¤ 48 h | Per Â§2.3 severity clock | Maintainers (private track) |
| Regression on supported line | ‰¤ 3 business days | Patch ‰¤ 2 weeks | Maintainers |
| Bug report (general) | ‰¤ 5 business days | Next minor or documented workaround | Maintainers + community |
| Feature request | ‰¤ 5 business days | Roadmap decision, no date promise | Maintainers |
| Usage question | Best effort | Community-driven; FAQ/wiki links | Community |
| Conduct report | ‰¤ 5 business days | Outcome communicated privately | Maintainer team |

### 10.4 End-of-Life Communication

When a release line exits support (per Â§2.1) or the project enters maintenance mode, notice appears in the README, CHANGELOG, and a pinned issue at least 30 days ahead. Archive scenarios preserve the repository and wiki read-only rather than deleting them.

---

## 11. Contact Information

| Purpose | Channel | Notes |
|---------|---------|-------|
| General questions | [GitHub Issues](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/issues) with `question` label | Public, searchable |
| Feature proposals | [GitHub Issues](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/issues) with `enhancement` label | See Roadmap first |
| **Security vulnerabilities** | GitHub *Report a vulnerability* (Security tab) or maintainers@learnerforge.dev (private) | Never public issues |
| Code of conduct matters | conduct@learnerforge.dev (private) | Confidential |
| Licensing questions | [GitHub Issues](https://github.com/learnerforge/AI-GitHub-Repository-Analyzer/issues) with `license` label | MIT summary in Â§4 |
| Data/privacy requests (self-hosted) | Contact the operator of your instance | This project ships no central service |

Replace placeholder email domains with the maintainers' current published addresses if they differ —” the GitHub Security Advisory flow is always the preferred vulnerability channel regardless.

---

> **Next steps:** [Home](Home) · [FAQ](FAQ) · [Contributing](Contributing) · [Roadmap](Roadmap) · [Scoring](Scoring)
>
> [Architecture](Architecture) · [Configuration](Configuration) · [Development-Guide](Development-Guide) · [Extending](Extending) · [API-Reference](API-Reference)
