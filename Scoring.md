# Scoring

This page documents exactly how the AI GitHub Repository Analyzer computes every
number it reports. It covers the full scoring pipeline: the five AI quality
dimensions, the four engine dimensions, personality-aware reweighting, the final
overall score formula, the complete trainable parameter reference, reinforcement
learning weight adjustment, outlier detection, and fully worked examples.

**Source of truth:** every formula below matches `backend/services/analyzer.py`,
`backend/models/quality_scorer.py`, `backend/models/local_ai.py`,
`backend/models/reinforcement.py`, `backend/models/advanced_signals.py`, and the
four engines under `backend/engines/` as of v2.0.0.

---

## Table of Contents

1. [Scoring Pipeline Overview](#1-scoring-pipeline-overview)
2. [Stage 1 â€” AI Quality Scores](#2-stage-1--ai-quality-scores)
   - [2.1 Code Quality](#21-code-quality)
   - [2.2 Documentation](#22-documentation)
   - [2.3 Maintainability](#23-maintainability)
   - [2.4 Community Health](#24-community-health)
   - [2.5 Security](#25-security)
   - [2.6 Weighted Total, Bonuses, Doc-Repo Adjustment](#26-weighted-total-bonuses-and-doc-repo-adjustment)
   - [2.7 Critical Code-Smell Penalties](#27-critical-code-smell-penalties)
3. [Complete Parameter Reference (`PARAM_DEFS`)](#3-complete-parameter-reference-param_defs)
4. [Stage 2 â€” Supporting Metrics](#4-stage-2--supporting-metrics)
5. [Personality Profiles & Reweighting](#5-personality-profiles--reweighting)
6. [Stage 3 â€” Engine Dimensions](#6-stage-3--engine-dimensions)
7. [The Final Overall Score](#7-the-final-overall-score)
8. [Score Interpretation Bands](#8-score-interpretation-bands)
9. [Outlier Detection](#9-outlier-detection)
10. [Reinforcement Learning: How Weights Adjust](#10-reinforcement-learning-how-weights-adjust)
11. [Worked Examples](#11-worked-examples)
12. [Known Caveats](#12-known-caveats)

---

## 1. Scoring Pipeline Overview

The overall score is produced in three stages:

- **Stage 1** computes five dimension scores from raw repo facts using 45
  trainable parameters (`PARAM_DEFS`), adjusted at runtime by the reinforcement
  learner and penalized for critical code smells.
- **Stage 2** blends those scores with two independently computed metrics
  (complexity and health) into a *code composite*, then mixes it with the README
  score using weights chosen by the repository's **personality profile**.
- **Stage 3** runs four independent engines (architecture, security,
  git intelligence, dependency) and blends their composite with everything else
  at a fixed **70 / 30** ratio.

```mermaid
flowchart TD
    A["Raw repo data<br>(GitHub API)"] --> B["AI pipeline<br>LocalAIProvider.analyze()"]
    A --> C["Complexity metrics"]
    A --> D["Health metrics"]
    A --> E["Docs / README quality"]

    B --> F["Stage 1:<br>5 AI quality dimensions"]
    P["PARAM_DEFS<br>45 trainable params"] --> F
    RL["RL learner<br>optimal params + rule bonuses"] --> F
    CS["Critical code smells"] --> F

    subgraph S2 ["Stage 2 â€” personality-weighted blend"]
        G["code_composite<br>codeQÃ—0.35 Â· complexityÃ—0.25<br>healthÃ—0.20 Â· maintainabilityÃ—0.20"]
        W["Personality profile<br>rw / cw weights"] --> H
        G --> H["corrected_overall<br>readmeScoreÃ—rw + code_compositeÃ—cw"]
    end

    C --> G
    D --> G
    F --> G
    E --> H

    A --> I["Stage 3:<br>4 engines"]
    I --> J["engine_composite<br>archÃ—0.30 Â· secÃ—0.25<br>gitÃ—0.20 Â· depÃ—0.25"]

    H --> K["final_overall<br>corrected_overall Ã— 0.70<br>+ engine_composite Ã— 0.30"]
    J --> K

    K --> L["Report field<br>qualityScores.overall"]
```

### The formulas in one glance

```
ai_dimensions    = { codeQuality, documentation, maintainability, communityHealth, security }

code_composite    = round( qualityScores.codeQuality      Ã— 0.35
                         + complexity.overall             Ã— 0.25
                         + health.overall                 Ã— 0.20
                         + qualityScores.maintainability  Ã— 0.20 )

corrected_overall = round( docsQuality.readmeScore Ã— rw + code_composite Ã— cw )

engine_composite  = round( architecture.score     Ã— 0.30
                         + security.score         Ã— 0.25
                         + git_intelligence.score Ã— 0.20
                         + dependency.score       Ã— 0.25 )

final_overall     = round( corrected_overall Ã— 0.70 + engine_composite Ã— 0.30 )
```

Every intermediate value is clamped to 0â€“100 by its producer before blending.
The final number is stored as `report.qualityScores.overall`, alongside all
nine sub-scores and a human-readable `breakdown` explaining each one.

---

## 2. Stage 1 â€” AI Quality Scores

`compute_quality_scores()` in `backend/models/quality_scorer.py` derives five
dimension scores from raw repository facts. Every dimension follows the same
pattern:

> **score = base_value + Î£ adjustments**, clamped to `[0, 100]`.

Each base value and each adjustment is a named parameter from `PARAM_DEFS`
([Section 3](#3-complete-parameter-reference-param_defs)), so the reinforcement
learner can retune any of them without touching code.

### Inputs

| Input | Type | Source |
|---|---|---|
| `languages` | `dict[str, int]` | GitHub languages API (byte counts) |
| `file_tree` | `list[dict]` | Nested tree built from the Git Trees API |
| `readme_content` | `str` | Decoded README (truncated to 20 KB in the AI input) |
| `dependency_files` | `dict[str, str]` | Manifest filename â†’ content |
| `topics` | `list[str]` | Repository topics |
| `stars`, `forks`, `contributors` | `int` | Repo metadata / contributors API (top 30) |
| `has_tests`, `has_ci` | `bool` | Detected from the file tree |
| `pushed_at` | `str` | ISO timestamp of last push |
| `params` | `dict` | Trainable parameters (defaults merged with RL adjustments) |
| `complexity` | `dict` | `{fileCount, averageFileSize, totalLines}` snapshot |
| `docs_quality` | `dict` | README score, doc flags, section coverage |
| `health` | `dict` | Stars/forks/contributors/activity snapshot |

Derived quantities used throughout Stage 1:

- `lang_count = len(languages)`
- `file_count = complexity.fileCount`
- `avg_file_size = complexity.averageFileSize`
- `total_lines = complexity.totalLines`

### 2.1 Code Quality

Starts at `base_codeQuality` (**30**) and applies structural adjustments:

| Condition | Parameter | Default effect |
|---|---|---:|
| `lang_count >= 2` | `cq_lang2plus` | +10 |
| `lang_count >= 4` | `cq_lang4plus` | +10 (stacks) |
| `10 <= file_count <= 200` | `cq_files10to200` | +10 |
| `5 <= file_count <= 500` | `cq_files5to500` | +5 (stacks) |
| `50 <= avg_file_size <= 300` | `cq_avgFile50to300` | +10 |
| flat structure detected | `cq_flatStructurePenalty` | âˆ’5 |

A tree has a **flat structure** when the root level contains more than 50
directories **or** zero directories (`_has_flat_structure`). Both extremes are
treated as disorganization; note only root-level nodes are inspected.

Maximum default code quality is therefore `30+10+10+10+5+10 = 75` for a
penalty-free mid-size polyglot repo. Single-language repos top out at 55 by
default. Higher values require trained parameters.

### 2.2 Documentation

Starts at `base_documentation` (**20**):

| Condition | Parameter | Default effect |
|---|---|---:|
| README present and > 20 chars | `doc_readmeExists` | +20 |
| `docsQuality.readmeScore > 30` | `doc_scoreOver30` | +10 |
| `docsQuality.readmeScore > 60` | `doc_scoreOver60` | +10 |
| CONTRIBUTING file found | `doc_hasContributing` | +10 |
| License found (repo field or LICENSE file) | `doc_hasLicense` | +10 |
| API documentation mentioned/detected | `doc_hasApiDocs` | +5 |
| Sections present in coverage list | capped by `doc_sectionMax` | +1 each, max +5 |

Maximum default documentation score: `20+20+10+10+10+10+5+5 = 90`.

The `sectionCoverage` list tracks ten canonical sections: Description,
Installation, Usage, API Documentation, Configuration, Contributing, License,
Code of Conduct, Changelog, and Tests. See
[Section 4.3](#43-readme-score--docs-quality) for how "present" is decided.

### 2.3 Maintainability

Starts at `base_maintainability` (**30**). Watch the *else-if* chains â€” some
rows are mutually exclusive alternatives:

| Condition | Parameter | Default effect |
|---|---|---:|
| `2 <= lang_count <= 5` | `maint_lang2to5` | +15 |
| else if `lang_count > 10` | *(hardcoded)* | +5 |
| `10 <= file_count <= 300` | `maint_files10to300` | +10 |
| else if `file_count > 1000` | *(hardcoded)* | +10 |
| `avg_file_size <= 200` | `maint_avgFileUpTo200` | +10 |
| `total_lines < 50,000` | `maint_linesUnder50k` | +10 |
| else if `total_lines > 100,000` | *(hardcoded)* | +5 |
| `total_lines < 10,000` | `maint_linesUnder10k` | +5 (stacks with above) |

Maximum default maintainability: `30+15+10+10+10+5 = 80`. Very large repos can
still earn the consolation bonuses (+10 for more than 1000 files, +5 for more
than 100k lines) but lose the "small" bonuses.

### 2.4 Community Health

Starts at `base_community` (**10**). Star and fork bonuses grow logarithmically
so popular repos saturate instead of dominating:

```
star_bonus = min(comm_starsMax, comm_starsLogFactor Ã— log2(max(1, stars)))
fork_bonus = min(comm_forksMax, comm_forksLogFactor Ã— log2(max(1, forks)))
```

| Condition | Parameter | Default effect |
|---|---|---:|
| stars > 0 | log bonus above | up to +35 |
| forks > 0 | log bonus above | up to +20 |
| contributors > 1 | `comm_contributors2plus` | +10 |
| contributors > 5 | `comm_contributors5plus` | +5 (stacks) |
| pushed < 30 days ago | `comm_recentDays30` | +10 |
| pushed < 180 days ago | `comm_recentDays180` | +5 |
| CI configuration present | `comm_hasCI` | +10 |
| tests present | `comm_hasTests` | +5 |

Reference points on the default log curves:

| Stars | star_bonus | Forks | fork_bonus |
|---:|---:|---:|---:|
| 1 | 0 | 1 | 0 |
| 10 | â‰ˆ23 | 5 | â‰ˆ9 |
| 30 | â‰ˆ34 | 30 | â‰ˆ20 (capped) |
| 100+ | capped 35 | 50+ | capped 20 |

Any star count around 31+ already hits the +35 cap â€” the curve rewards the
*existence* of traction far more than its magnitude.

### 2.5 Security

Starts at `base_security` (**20**). This is a hygiene checklist and is distinct
from the deeper SecurityEngine scan in Stage 3:

| Condition | Parameter | Default effect |
|---|---|---:|
| Any dependency manifest present | `sec_lockFile` | +20 |
| CI configuration present | `sec_hasCI` | +20 |
| Tests present | `sec_hasTests` | +15 |
| File containing `license` among dependency files | `sec_licenseFile` | +15 |

Maximum default security score: `20+20+20+15+15 = 90`.

### 2.6 Weighted Total, Bonuses, and Doc-Repo Adjustment

The five dimensions combine via the five weight parameters:

```
total = w_codeQuality      Ã— codeQuality        # default 0.20
      + w_docs             Ã— documentation      # default 0.20
      + w_maintainability  Ã— maintainability    # default 0.15
      + w_community        Ã— communityHealth    # default 0.30
      + w_security         Ã— security           # default 0.15
```

Default weight vector: **code 20% Â· docs 20% Â· maintainability 15% Â· community
30% Â· security 15%**. Community is deliberately the heaviest AI dimension.

A small post-weight correction shifts the overall when training has moved the
bonus parameters off their defaults:

```
bonus_adj = ((b_complexity âˆ’ 10) + (b_readme âˆ’ 10) + (b_activity âˆ’ 5)) / 4
overall   = clamp( round(total + bonus_adj), 0, 100 )
```

With defaults `bonus_adj == 0`. If RL raised all three bonuses to their maximums
the adjustment approaches **+31**; at minimums it reaches **âˆ’6.25**.

**Documentation-repo adjustment.** If any topic matches
`DOC_REPO_TOPICS = {documentation, docs, book, wiki, knowledge, learning,
tutorial, guide}`:

```
total = total Ã— 0.4 + documentation Ã— 0.6
```

This rebalances documentation-focused repos toward their documentation score.
See [Section 12](#12-known-caveats) for how this interacts with the personality
weights in Stage 2 (they stack).

### 2.7 Critical Code-Smell Penalties

After `compute_quality_scores()` returns, the AI pipeline
(`local_ai._score_quality`) penalizes critical code smells:

```
if num_critical > 0:
    scores.codeQuality = max(10, codeQuality âˆ’ num_critical Ã— 10)
    scores.security    = max(10, security    âˆ’ num_critical Ã— 5)
```

The smell detector currently emits one critical rule â€” *Missing README* â€” so in
practice this fires mainly for repos without a meaningful README. Scores are
floored at 10 rather than 0.

These penalized values are what appear as `qualityScores.codeQuality` and
`qualityScores.security` in the final report and feed the Stage-2 blend.

---

## 3. Complete Parameter Reference (`PARAM_DEFS`)

All 45 trainable parameters with `(default, min, max)` and the four training
deltas each exposes. During Q-learning an action picks one delta, nudges the
parameter, and clamps it to `[min, max]`.

Categories by prefix: `w_*` = dimension weights Â· `b_*` = post-weight bonuses Â·
`base_*` = sub-score starting values Â· everything else = sub-score adjustments.

### Dimension weights (range 0â€“1)

| Name | Default | Min | Max | Deltas |
|---|---:|---:|---:|---|
| `w_codeQuality` | 0.20 | 0 | 1 | +0.05 / âˆ’0.05 / +0.10 / âˆ’0.10 |
| `w_docs` | 0.20 | 0 | 1 | +0.05 / âˆ’0.05 / +0.10 / âˆ’0.10 |
| `w_maintainability` | 0.15 | 0 | 1 | +0.05 / **âˆ’0.50** / +0.10 / âˆ’0.10 |
| `w_community` | 0.30 | 0 | 1 | +0.05 / âˆ’0.05 / +0.10 / âˆ’0.10 |
| `w_security` | 0.15 | 0 | 1 | +0.05 / âˆ’0.05 / +0.10 / âˆ’0.10 |

> Note: `w_maintainability`'s negative deltas are asymmetric in the source
> (`âˆ’0.5` alongside `âˆ’0.1`). Keep this quirk in mind when auditing trained
> checkpoints.

### Post-weight bonuses (range 0â€“50)

| Name | Default | Min | Max | Deltas |
|---|---:|---:|---:|---|
| `b_complexity` | 10 | 0 | 50 | Â±5 / Â±10 |
| `b_readme` | 10 | 0 | 50 | Â±5 / Â±10 |
| `b_activity` | 5 | 0 | 50 | Â±5 / Â±10 |

### Sub-score base values (range 0â€“100)

| Name | Default | Min | Max | Deltas |
|---|---:|---:|---:|---|
| `base_codeQuality` | 30 | 0 | 100 | Â±5 / Â±10 |
| `base_documentation` | 20 | 0 | 100 | Â±5 / Â±10 |
| `base_maintainability` | 30 | 0 | 100 | Â±5 / Â±10 |
| `base_community` | 10 | 0 | 100 | Â±5 / Â±10 |
| `base_security` | 20 | 0 | 100 | Â±5 / Â±10 |

### Code Quality adjustments (range 0â€“40)

| Name | Default | Min | Max | Deltas |
|---|---:|---:|---:|---|
| `cq_lang2plus` | 10 | 0 | 40 | Â±3 / Â±5 |
| `cq_lang4plus` | 10 | 0 | 40 | Â±3 / Â±5 |
| `cq_files10to200` | 10 | 0 | 40 | Â±3 / Â±5 |
| `cq_files5to500` | 5 | 0 | 40 | Â±3 / Â±5 |
| `cq_avgFile50to300` | 10 | 0 | 40 | Â±3 / Â±5 |
| `cq_flatStructurePenalty` | 5 | 0 | 40 | Â±1 / Â±3 |

### Documentation adjustments

| Name | Default | Min | Max | Deltas |
|---|---:|---:|---:|---|
| `doc_readmeExists` | 20 | 0 | 40 | Â±3 / Â±5 |
| `doc_scoreOver30` | 10 | 0 | 30 | Â±3 / Â±5 |
| `doc_scoreOver60` | 10 | 0 | 30 | Â±3 / Â±5 |
| `doc_hasContributing` | 10 | 0 | 30 | Â±3 / Â±5 |
| `doc_hasLicense` | 10 | 0 | 30 | Â±3 / Â±5 |
| `doc_hasApiDocs` | 5 | 0 | 20 | Â±2 / Â±3 |
| `doc_sectionMax` | 5 | 0 | 20 | Â±1 / Â±2 |

### Maintainability adjustments (range 0â€“40)

| Name | Default | Min | Max | Deltas |
|---|---:|---:|---:|---|
| `maint_lang2to5` | 15 | 0 | 40 | Â±3 / Â±5 |
| `maint_files10to300` | 10 | 0 | 40 | Â±3 / Â±5 |
| `maint_avgFileUpTo200` | 10 | 0 | 40 | Â±3 / Â±5 |
| `maint_linesUnder50k` | 10 | 0 | 40 | Â±3 / Â±5 |
| `maint_linesUnder10k` | 5 | 0 | 40 | Â±2 / Â±3 |

### Community adjustments

| Name | Default | Min | Max | Deltas |
|---|---:|---:|---:|---|
| `comm_starsMax` | 35 | 0 | 50 | Â±3 / Â±5 |
| `comm_starsLogFactor` | 7 | 0 | 20 | Â±0.5 / Â±1 |
| `comm_forksMax` | 20 | 0 | 40 | Â±3 / Â±5 |
| `comm_forksLogFactor` | 4 | 0 | 20 | Â±0.5 / Â±1 |
| `comm_contributors2plus` | 10 | 0 | 30 | Â±3 / Â±5 |
| `comm_contributors5plus` | 5 | 0 | 30 | Â±2 / Â±3 |
| `comm_recentDays30` | 10 | 0 | 30 | Â±3 / Â±5 |
| `comm_recentDays180` | 5 | 0 | 30 | Â±2 / Â±3 |
| `comm_hasCI` | 10 | 0 | 30 | Â±3 / Â±5 |
| `comm_hasTests` | 5 | 0 | 30 | Â±2 / Â±3 |

### Security adjustments (range 0â€“40)

| Name | Default | Min | Max | Deltas |
|---|---:|---:|---:|---|
| `sec_lockFile` | 20 | 0 | 40 | Â±3 / Â±5 |
| `sec_hasCI` | 20 | 0 | 40 | Â±3 / Â±5 |
| `sec_hasTests` | 15 | 0 | 40 | Â±3 / Â±5 |
| `sec_licenseFile` | 15 | 0 | 40 | Â±3 / Â±5 |

### Action space

Each parameter exposes exactly four deltas, so the RL action space is
**45 Ã— 4 = 180 discrete actions**, keyed `"param:+delta"` or `"param:-delta"`
(e.g., `w_community:+0.1`, `b_readme:-5`, `sec_lockFile:+3`).

---

## 4. Stage 2 â€” Supporting Metrics

Three metrics computed directly in `analyzer.py` feed the personality-weighted
blend. They are **not** tunable through `PARAM_DEFS`; they use fixed heuristics.

### 4.1 Complexity Score (`complexity.overall`)

`_compute_complexity()` estimates scale from language byte counts
(`total_lines â‰ˆ bytes Ã· 50`, minimum 1 line per language) and the nested tree:

- `file_count` â€” number of blobs in the tree
- `average_file_size = round(total_lines / file_count)` (0 with no files)
- `deepest_nesting` â€” maximum directory depth
- `test_file_count` â€” blobs matching `*.test.*`, `*.spec.*`, or `test_*.*`
- `api_endpoint_count` â€” blobs matching `.api/.route/.controller/.endpoint` patterns
- doc-repo flag â€” zero recognized languages, files exist, README > 200 chars

Piecewise scoring helper and the four components:

```
_score(val, threshold, base, doc_val):
    val == 0          â†’ doc_val if doc_repo else 0
    val < threshold   â†’ base
    otherwise         â†’ max(5, round(base + 5 âˆ’ log2(val / threshold) Ã— 3))

file_count_score = _score(file_count,    20, 20, 15)
file_size_score  = _score(avg_file_size, 50, 20, 15)

lines_score      = 25 (doc repos) or 0                          # zero lines
                   30                                           # < 3,000 lines
                   max(10, round(35 âˆ’ log2(lines/3000) Ã— 5))    # â‰¥ 3,000 lines

lang_diversity   = min(30, lang_count Ã— 6)                      # 10 for doc repos

overall          = min(100, file_count + file_size + lines + diversity)
```

Small-to-medium repos with a few languages can reach the high 90s; each
doubling past a threshold costs roughly 3 points. Reported extras:

| Field | Meaning |
|---|---|
| `techDebtScore` | `min(100, log2(max(1, FIXME+TODO in README prose)) Ã— 15)` |
| `fixmeCount`, `todoCount` | Counts with code blocks stripped first |
| `testCoverageEstimate` | `round(test_files / file_count Ã— 100)` |
| `languageBreakdown` | Estimated files/lines per language, sorted desc |

### 4.2 Health Score (`health.overall`)

`_compute_health()` quantifies traction and maintenance activity:

| Component | Rule | Max |
|---|---|---:|
| star score | `min(35, round(log2(stars) Ã— 3.5))` | 35 |
| fork score | `min(20, round(log2(forks) Ã— 2.5))` | 20 |
| activity score | last push `<30d`: 25 Â· `<90d`: 20 Â· `<365d`: 10 Â· `<730d`: 5 Â· else 0 | 25 |
| contributor score | `min(20, round(log2(contributors) Ã— 4))` | 20 |
| issue score | issues/star `<0.1`: 15 Â· `<0.5`: 12 Â· `<2`: 8 Â· `<10`: 4 Â· else 2 | 15 |

```
overall = min(100, stars + forks + activity + contributors + issues)   # normal
overall = min(30,  activity + issues)                                  # local repos*
```

\* A repo counts as **local** when stars, forks, and contributors are all zero.
The cap prevents brand-new projects from scoring near zero purely for lacking
social proof. `busFactor` is computed here too: the smallest number of top
contributors whose cumulative work exceeds 50% of all contributions.

Other health outputs: `hasCI` (any path containing `.github/workflows`),
`hasTests` (a directory named `tests`/`__tests__`/`test`/`spec`/`__test__` or
test-like filenames), `hasDockerfile`, `issuesPerStar`, `lastCommitDays`,
and `hasRecentActivity` (< 90 days).

### 4.3 README Score & Docs Quality (`docsQuality.readmeScore`)

Computed from the raw README plus a code-block-stripped copy used for keyword
matching:

```
no README                              â†’ readmeScore = 0
length > 500 chars                     â†’ +30     elif > 100 â†’ +15     else â†’ +5
'## ' heading present                  â†’ +20
mentions 'install'                     â†’ +15
mentions 'usage' or 'example'          â†’ +15
mentions 'api' or 'config'             â†’ +10
mentions 'license' or 'contributing'   â†’ +10
3+ headings but no install section     â†’ +10     (structure-without-setup bonus)
readmeScore                            = min(100, total)
```

The theoretical max is 110 before capping, so a well-structured README
saturates at 100.

The surrounding `docsQuality` object adds:

| Field | Meaning |
|---|---|
| `sectionCoverage` | Ten `{section, present}` entries â€” see below |
| `sectionCount` | Number of present sections (0â€“10) |
| `hasContributing`, `hasCodeOfConduct`, `hasChangelog` | Dedicated files found in the tree |
| `hasLicense` | Repo license field set **or** LICENSE file found |
| `hasApiDocs` | `api` mentioned anywhere in cleaned README |
| `hasWiki` | Always `false` (GitHub wiki content is not fetched) |
| `suggestions` | Generated fixes for missing sections |
| `readmeLevels` | Per-level quality sub-scores from `advanced_signals` |

Section detection rules:

| Section | Present whenâ€¦ |
|---|---|
| Description | README longer than 50 chars |
| Installation | mentions *install*, or has headings and â‰¥ 2 headings |
| Usage | mentions *usage*/*example*, or â‰¥ 3 headings |
| API Documentation | mentions *api*, or â‰¥ 4 headings |
| Configuration | mentions *config*, or â‰¥ 5 headings |
| Contributing | CONTRIBUTING.md file, or mentions *contributing* |
| License | license field/file, or mentions *license* |
| Code of Conduct | CODE_OF_CONDUCT.md file exists |
| Changelog | CHANGELOG file exists |
| Tests | mentions *test*, or `tests`/`__tests__` directory exists |

---

## 5. Personality Profiles & Reweighting

Before blending, `classify_repo_personality()` assigns the repo one of eleven
personalities. Each personality carries a pair of weights:

- **rw** â€” weight of `docsQuality.readmeScore` ("readme weight")
- **cw** â€” weight of `code_composite` ("code weight")

### Profile table

| Personality | rw (README) | cw (Code) | Typical repos |
|---|---:|---:|---|
| Documentation Repository | 0.70 | 0.30 | awesome-lists, books, wikis |
| Educational Resource | 0.70 | 0.30 | tutorials, learning paths |
| Dataset Repository | 0.60 | 0.40 | data dumps, CSV/JSON corpora |
| Research Project | 0.50 | 0.50 | paper artifacts, experiments |
| Library | 0.35 | 0.65 | packages, SDKs |
| Open Source Framework | 0.35 | 0.65 | large frameworks, apps |
| *(default â€” everything else)* | 0.25 | 0.75 | CLI tools, MVPs, portfolios |

The default profile applies to personalities without an explicit entry (CLI
Tool, Enterprise Application, Startup MVP, Portfolio, Learning Project) and to
anything unrecognized.

```
corrected_overall = round( readmeScore Ã— rw + code_composite Ã— cw )
```

A documentation repo's score is therefore driven ~70% by its README quality,
while a library's is driven ~65% by code composite. This is the analyzer's main
"judge the repo by what it is" mechanism.

### Classification decision order

`classify_repo_personality()` checks rules top-down; first match wins:

1. **Doc-repo flag** (no recognized languages + files exist + README > 200
   chars) **or** topics containing `education`, `learning`, `books`,
   `documentation`, `tutorial`, `awesome-list`, `curated`:
   - README first line contains *book*/*list*/*awesome* (or topic
     `awesome-list`) â†’ **Documentation Repository**
   - topics `education`/`learning`/`study`/`tutorial`, or README mentions
     *learn*/*study* â†’ **Educational Resource**
   - otherwise â†’ **Documentation Repository**
2. Topics `dataset`/`data`/`csv`/`json-dataset` â†’ **Dataset Repository**
3. Topics `framework`/`library`/`sdk`/`api`/`package`, or a top-level
   `package.json` / `setup.py` / `Cargo.toml` present â†’ **Library** (< 100
   files) else **Open Source Framework**
4. Topics `cli`/`command-line`/`terminal` â†’ **CLI Tool**
5. Topics `research`/`paper`/`academic`/`science`, or README mentions
   *research*/*paper* â†’ **Research Project**
6. Stars > 1000 and > 100 files and â‰¥ 3 languages â†’ **Enterprise Application**
7. Topics `hackathon`/`demo`/`mvp`/`prototype`, or stars < 100 with < 50 files
   and â‰¤ 3 languages â†’ **Startup MVP**
8. README mentions *portfolio*, or stars = 0 with < 30 files â†’ **Portfolio**
9. More than 200 files and â‰¥ 3 languages â†’ **Open Source Framework**
10. Otherwise â†’ **Learning Project**

The chosen personality is stored in `report.advancedSignals.personality`.

---

## 6. Stage 3 â€” Engine Dimensions

Four registered engines run during every full analysis via `run_all()`. Each
returns `{engine, score, maxScore, findings[], details{}}`; results are stored
in `report.engineResults`. If an engine throws, `run_all()` records score 0 and
an error finding rather than failing the analysis.

```mermaid
flowchart LR
    R["engine_enriched repo dict"] --> A["architecture<br>weight 0.30"]
    R --> S["security<br>weight 0.25"]
    R --> G["git_intelligence<br>weight 0.20"]
    R --> D["dependency<br>weight 0.25"]
    A --> C["engine_composite"]
    S --> C
    G --> C
    D --> C
```

### 6.1 Architecture Engine

Detects architecture patterns from directory names, scores organization against
six standard top-level directories (`src`, `test`, `docs`, `config`, `scripts`,
`docker`), checks monorepo signals, and recognizes framework layouts.

```
empty file tree  â†’ score 0

arch_score       = max over detected patterns of (confidence Ã— layer_score Ã· 10)
                   confidence = min(100, regex_matches Ã— 20)
org_score        = min(100, standard_dirs_found Ã— 15 + distinct_top_dirs Ã— 5)
mono_score       = 60 if â‰¥ 2 monorepo signals else 100
base_bonus       = 30 if > 5 files and standard dirs found
                   15 if > 10 files only
                   0 otherwise
structure_bonus  = 15 if > 10 files and standard dirs found

score            = min(100, archÃ—0.35 + orgÃ—0.30 + monoÃ—0.10
                              + base_bonus + structure_bonus)
```

Recognized patterns and their layer scores:

| Pattern | Layer score | Directory indicators |
|---|---:|---|
| Clean Architecture | 10 | `entities/`, `use_cases/`, `interfaces/`, `repositories/`, `domain/`, `application/`, `infrastructure/`, `presentation/` |
| DDD | 10 | `aggregates/`, `value_objects/`, `events/`, `commands/`, `queries/`, `bounded_contexts/` |
| Hexagonal | 9 | `adapters/`, `ports/`, `core/`, `driven/`, `driving/` |
| MVC | 8 | `controllers/`, `models/`, `views/`, `routes/` |
| Microservices | 8 | nested `services/x/`, `modules/x/`, `microservices/`, docker-compose |
| Feature-based | 7 | nested `features/x/`, module component/service/hook dirs |
| Layered | 7 | `presentation/`, `business/`, `data/`, `services/`, `dal/`, `bll/`, `api/`, `logic/` |
| Monorepo | 6 | nested `packages/x/`, `apps/x/`, `libs/x/`, lerna/nx/turborepo/pnpm-workspace |

Monorepo signals: lerna.json, pnpm-workspace.yaml, nx.json, turbo config, or
â‰¥ 2 nested package.json files â€” two or more signals flag the repo.

Framework structure detection adds info findings for Next.js (pages/app
router), CRA/Vite React/Vue, and router-based SPAs.

### 6.2 Security Engine

Scans file contents (dependency manifests plus `README.md` in full analyses)
for hardcoded secrets and unsafe constructs; checks dependency ecosystems and
security infrastructure.

```
score = 100
      âˆ’ Î£ secret findings weighted by severity {critical:10, high:7, medium:4, low:1}
      âˆ’ unsafe_pattern_count Ã— 3
      âˆ’ 5 if CodeQL is not configured
clamped to [0, 100]; binary extensions and files > 500 KB are skipped
```

17 secret rules run, including: AWS Access/Secret Keys, GitHub tokens
(`ghp_â€¦`, `github_pat_â€¦`), JWTs, Slack/Discord/Twitter tokens, Google API keys,
Firebase URLs, Stripe live/test/publishable keys, private SSH keys, Heroku API
keys, Docker config auth, and npm tokens.

11 unsafe-pattern rules run: `eval()`, `exec()`, `pickle.loads`, `yaml.load`,
raw SQL in `execute("SELECTâ€¦")`, `innerHTML =`, `dangerouslySetInnerHTML`,
command injection (`os.system`, `subprocess.call`, `child_process.exec`),
`Math.random()` (insecure randomness), MongoDB `$where:`, and hardcoded
passwords.

Infrastructure checks add findings for missing SECURITY.md, missing Dependabot
config, and a bonus finding when CodeQL is present. Dependency-manifest
presence produces advisory "run npm audit / pip-audit / bundle audit /
cargo audit" info findings.

`details.severityBreakdown` counts findings per severity level.

### 6.3 Git Intelligence Engine

Analyzes commit history quality and contributor distribution. Data comes from
the most recent 100 commits (page 1, `per_page=100`) and up to 100 branches.

Commit statistics parsed from the commit list:

| Stat | Definition |
|---|---|
| `totalCommits` | Sampled commits (max 100) |
| `uniqueAuthors` | Distinct author names |
| `topAuthor` / `topAuthorShare` | Most active author and % share |
| `busFactor` | Fewest authors covering â‰¥ 50% of commits |
| `avgCommitsPerAuthor` | total Ã· unique authors |
| `commitFrequency` | commits per day across the sampled time span |
| `spanDays` | Days between first and last sampled commit |
| `quality.conventional_commits` | Messages matching Conventional Commits prefixes (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`, `perf`, `style`, `build`, `revert`) |
| `quality.merge_commits` | Messages starting with "Merge " |
| `quality.short_messages` | Non-merge messages shorter than 15 chars |

Scoring starts at **70** and adjusts:

| Condition | Effect |
|---|---:|
| â‰¥ 100 commits | +10 |
| â‰¥ 20 commits | +5 |
| < 20 commits | âˆ’10 |
| â‰¥ 5 unique authors | +10 |
| â‰¥ 3 unique authors | +5 |
| â‰¤ 1 unique author | âˆ’15 |
| bus factor â‰¤ 1 | âˆ’10 (critical finding) |
| conventional ratio > 0.5 | +10 |
| conventional ratio > 0.2 | +5 |
| short messages > 30% of commits | âˆ’5 |
| commit frequency > 1/day | +5 |

**No commit data â†’ neutral score of 50** with an informational finding.
Clamped to [0, 100].

### 6.4 Dependency Engine

Detects dependency ecosystems, parses manifests for totals, checks lockfiles,
and warns on license conflicts.

**No dependency files at all â†’ neutral score of 50.**

Health score starts at **100**:

| Condition | Effect |
|---|---:|
| total dependencies > 100 | âˆ’15 |
| total dependencies > 50 | âˆ’5 |
| npm manifest present but zero declared deps | âˆ’20 |
| no npm lockfile **and** npm project present | âˆ’10 |

Dependency counts come from parsing `package.json`
(dependencies + devDependencies + peerDependencies) and `requirements.txt`.
Ten ecosystems are recognized by filename: npm, python, java, go, rust, ruby,
php, dotnet (`*.csproj`/`*.fsproj`), swift, docker.

Lockfile detection per ecosystem uses each file list (`yarn.lock`,
`package-lock.json`, `pnpm-lock.yaml`, `Pipfile.lock`, `poetry.lock`,
`go.sum`, `Cargo.lock`, `Gemfile.lock`, `composer.lock`,
`Package.resolved`). The scoring penalty, however, only fires for missing
*npm* lockfiles â€” non-npm repos see a warning finding but keep their points
(see [Caveats](#12-known-caveats)).

GPL-family repo licenses generate conflict warnings against MIT/Apache/BSD/MPL/
LGPL dependencies.

### 6.5 Engine Composite

```
engine_composite = round( architectureÃ—0.30 + securityÃ—0.25
                        + git_intelligenceÃ—0.20 + dependencyÃ—0.25 )
```

Architecture is the heaviest engine; git intelligence the lightest. The
composite appears in the report as `qualityScores.engineComposite`, and each
engine also gets a row in `qualityScores.breakdown`.

---

## 7. The Final Overall Score

```mermaid
flowchart LR
    A["5 AI dimensions<br>(Stage 1)"] --> CC["code_composite"]
    CX["complexity.overall"] --> CC
    H["health.overall"] --> CC
    CC -- "cw" --> CO["corrected_overall"]
    RS["readmeScore"] -- "rw" --> CO
    CO -- "Ã— 0.70" --> F["final_overall"]
    EC["engine_composite<br>(Stage 3)"] -- "Ã— 0.30" --> F
```

```python
# analyzer.py â€” the actual code path
code_composite = round(
    ai_result['qualityScores']['codeQuality']     * 0.35 +
    complexity['overall']                         * 0.25 +
    health['overall']                             * 0.20 +
    ai_result['qualityScores']['maintainability'] * 0.20
)
corrected_overall = round(docs_quality['readmeScore'] * w['rw'] + code_composite * w['cw'])
engine_composite  = round(arch_score * 0.30 + sec_score * 0.25
                          + git_score * 0.20 + dep_score * 0.25)
final_overall     = round(corrected_overall * 0.70 + engine_composite * 0.30)
```

The report exposes all nine sub-scores plus composites:

| Report field | Producer |
|---|---|
| `qualityScores.overall` | final blend (this section) |
| `qualityScores.codeQuality` â€¦ `security` | Stage 1 (after smell penalties) |
| `qualityScores.architecture` | ArchitectureEngine |
| `qualityScores.gitIntelligence` | GitIntelligenceEngine |
| `qualityScores.dependencyHealth` | DependencyEngine |
| `qualityScores.engineComposite` | Engine blend (the security engine's own score appears only in `engineResults`) |
| `qualityScores.breakdown` | Per-score `{score, reason}` explanations |

Each `breakdown` reason string cites the concrete inputs behind its score â€”
language/file counts, README sections, stars/forks/contributors, secrets found,
standard directories, commit stats, dependency totals, and FIXME/TODO counts.

---

## 8. Score Interpretation Bands

The backend stores raw integers; the bands below are the conventional reading
used by dashboards. They are interpretive, not code-enforced.

| Band | Label | What it typically means |
|---:|---|---|
| 90â€“100 | Excellent | Polished project â€” strong docs, tests, CI, healthy community signals |
| 75â€“89 | Good | Solid fundamentals with a few hygiene gaps |
| 60â€“74 | Fair | Usable but with notable documentation or maintenance gaps |
| 40â€“59 | Weak | Missing essentials (tests, CI, README depth) or dormant |
| 0â€“39 | Poor | Barely analyzable â€” empty, abandoned, or critically flawed |

Because community health is the heaviest AI dimension (30%) and engines
contribute 30% of the final blend, two repos with identical code quality can
differ by 15â€“25 points purely on stars/forks/activity and structural findings.

---

## 9. Outlier Detection

`analyze_repository()` collects `outlierAlerts` before scoring begins:

| Trigger | Alert message |
|---|---|
| More than 10,000 blobs in the tree | `Extremely large repo: N files` |
| Zero blobs in the tree | `No source files detected` |
| Raw README longer than 50,000 chars | `README exceeds 50KB` |

The alerts are stored as `report.outlierAlerts` (`null` when none). Related
protective measures during analysis:

- The README passed to the AI input is truncated to **20 KB** with an appended
  `<!-- README TRUNCATED -->` marker.
- `LocalAIProvider.analyze()` independently truncates any input at 100 KB.
- The security engine skips files over 500 KB and binary extensions.
- Contributors are sampled to the top 30 by GitHub's contributors endpoint.

Outliers do not change scores directly; they flag that other metrics may be
unreliable (e.g., a 10k-file monolith will score poorly on maintainability
regardless of its actual quality).

---

## 10. Reinforcement Learning: How Weights Adjust

A tabular Q-learning system (`ReinforcementLearner` in
`backend/models/reinforcement.py`) tunes all 45 parameters over time.

### Constants

| Constant | Value | Meaning |
|---|---:|---|
| `LEARNING_RATE` | 0.1 | TD step size |
| `DISCOUNT_FACTOR` | 0.9 | Future-reward discount Î³ |
| `EPSILON` | 0.2 | Default exploration rate |
| `AUTO_TRAIN_THRESHOLD` | 50 | Experiences before auto-training kicks in |
| `PERSIST_INTERVAL` | 10 | Store operations between disk persists |
| `MAX_BUFFER_SIZE` | 2000 | Experience replay cap |
| `MIN_TRAIN_BATCH` | 32 | Minimum buffer size to train |

### State â†’ action â†’ reward loop

```mermaid
sequenceDiagram
    participant AN as Analyzer
    participant RL as ReinforcementLearner
    participant Q as Q-table (disk)

    AN->>RL: build_rl_state(repo facts)
    Note over RL: quantize_state() bins ~29 numeric<br>and boolean features into a state key
    AN->>RL: get_optimal_params(state)
    RL-->>AN: best-Q parameter nudge (clamped)
    AN->>AN: apply_rule_bonuses() + score repo
    loop 3 exploratory trials (Îµ = 0.4)
        AN->>RL: select_action / apply_action / re-score
        AN->>RL: store_experience(state, action, reward, next_state)
    end
    AN->>RL: train_multiple(3 epochs, batch 16)
    RL->>Q: persist() every 10 stores
```

- **State** â€” `quantize_state()` bins features such as star/fork/file counts,
  language count, readme length and score, section count, CI/tests/license/
  Docker/contributing flags, last-commit age, and README richness metrics
  (headings, code blocks, images, badges, emojis, tables, checklists, links,
  TODO/FIXME/HACK/TEMP counts) into discrete buckets joined into one key.
- **Actions** â€” the 180 parameter deltas from `PARAM_DEFS`.
- **Rewards**
  - Analysis-time: `clamp(overall Ã· 100 âˆ’ error_rate Ã— 0.5, âˆ’1, 1)` where
    `error_rate` comes from the self-healing layer's qualityScores error rate.
  - User feedback: `clamp((rating âˆ’ 3) Ã· 2, âˆ’1, 1)` â€” a 5-star rating maps to
    +1 and a 1-star rating to âˆ’1 (see `POST /api/train/feedback`).
  - Batch seeding via `/api/train/trigger`: `compute_reward(overall, 0) =
    overall Ã· 100`.
- **Update** â€” classic temporal difference:
  `Q(s,a) += 0.1 Ã— (r + 0.9 Ã— max Q(sâ€²,aâ€²) âˆ’ Q(s,a))`.

### How parameters are chosen for each analysis

1. `weight_params = rl.get_current_params()` (defaults on first run).
2. With RL enabled, `build_rl_state()` builds the current state, the
   self-healing layer validates/heals it, then
   `get_optimal_params(state)` applies the single highest-Q action to the
   current parameters (one nudge per analysis).
3. `merge_with_defaults()` runs `apply_rule_bonuses()`, a deterministic layer
   on top of learned values:

| Condition | Bonus adjustment |
|---|---|
| CI present | `b_complexity` +3 |
| Tests present | `b_complexity` +2 |
| More than 500 files | `b_complexity` âˆ’3 |
| readmeScore > 70 | `b_readme` +5 |
| â‰¥ 6 doc sections | `b_readme` +5 |
| API docs mentioned | `b_readme` +3 |
| Last commit < 30 days | `b_activity` +5 |
| Last commit < 90 days | `b_activity` +3 |
| More than 10 contributors | `b_activity` +3 |

4. All touched bonuses are clamped to their `[min, max]` ranges.

### Training triggers

| Trigger | Mechanism |
|---|---|
| Every analysis | 3 exploratory actions stored + 3 training epochs (batch 16), persisted |
| Auto-train | Any store once the buffer holds â‰¥ 50 experiences (batch = clamp(bufferÃ·4, 32â€“128)) |
| `POST /api/train/trigger` | Seeds the buffer from up to 200 saved reports when empty (Îµ = 0.5), then trains `epochs Ã— batchSize`, persists |
| `POST /api/train/feedback` | Converts a 1â€“5 rating into a Â±1 reward experience |

### Persistence

- Q-tables â†’ `data/checkpoints/qtable-{label}.json` (label `latest` by
  default; listed by `GET /api/stats` â†’ `checkpoints`).
- Experience buffers (trimmed feature subset per record) â†’
  `data/training/experiences-{ms}.json`; counted by
  `GET /api/train/stats` via `savedFiles` / `experiences`.

---

## 11. Worked Examples

### Example A â€” Small Python library (fully worked)

**Facts:** 1 language (Python, ~200 KB â†’ est. 4,000 lines) Â· 40 files Â·
avg file size â‰ˆ 100 lines Â· README score 85 with 6/10 sections Â·
CONTRIBUTING + LICENSE present, no API docs mention Â· topics `['library', 'cli']`
Â· 250 stars Â· 30 forks Â· 4 contributors Â· pushed yesterday Â· CI âœ“ tests âœ“
`requirements.txt` (12 deps) Â· 150 commits sampled, 4 authors, bus factor 1,
40% conventional commits Â· tree has `src/` and `docs/`, no known arch pattern,
no CodeQL.

**Stage 1 â€” AI dimensions**

| Dimension | Arithmetic | Score |
|---|---|---:|
| codeQuality | 30 base; 1 lang â†’ no lang bonuses; files 40 â†’ +10 +5; avg 100 â†’ +10; no flat penalty | **55** |
| documentation | 20 base; readme +20; rscore>30 +10; rscore>60 +10; contributing +10; license +10; sections min(5,6)=+5 | **85** |
| maintainability | 30 base; 1 lang â†’ no bonus; files +10; avg â‰¤200 +10; <50k +10; <10k +5 | **65** |
| communityHealth | 10 base; stars min(35, 7Â·logâ‚‚250â‰ˆ56)=35; forks min(20, 4Â·logâ‚‚30â‰ˆ20)=20; >1 contrib +10; recent +10; CI +10; tests +5 | **100** |
| security | 20 base; manifest +20; CI +20; tests +15; no license-named dep file | **75** |

```
total = 0.20Ã—55 + 0.20Ã—85 + 0.15Ã—65 + 0.30Ã—100 + 0.15Ã—75 = 79
bonus_adj = 0 (defaults)   â†’   AI overall = 79   (not a doc repo by topic)
No critical smells â†’ no penalties.
```

**Stage 2 â€” supporting metrics & blend**

```
complexity: file _score(40â‰¥20) = 22; size _score(100â‰¥50) = 22;
            lines max(10, 35 âˆ’ log2(4000/3000)Ã—5) â‰ˆ 33; diversity min(30, 6) = 6
            â†’ complexity.overall = 83

health:     stars min(35, log2(250)Ã—3.5 â‰ˆ 28) = 28; activity 25;
            contributors min(20, log2(4)Ã—4) = 8; issues/star 0.02 â†’ 15;
            forks min(20, log2(30)Ã—2.5 â‰ˆ 12) = 12
            â†’ health.overall = 88

code_composite    = round(55Ã—0.35 + 83Ã—0.25 + 88Ã—0.20 + 65Ã—0.20)
                  = round(19.25 + 20.75 + 17.6 + 13.0) = 71

personality: topic 'library' â†’ Library â†’ rw 0.35 / cw 0.65
corrected_overall = round(85Ã—0.35 + 71Ã—0.65) = round(29.75 + 46.15) = 76
```

**Stage 3 â€” engines**

```
architecture: no pattern â†’ 0; org: src+docs matched=2, top dirs=2 â†’ 2Ã—15+2Ã—5 = 40;
              not monorepo â†’ 100; bonuses 30+15
              â†’ min(100, 0Ã—0.35 + 40Ã—0.30 + 100Ã—0.10 + 45) = 67
security:     clean scan, no CodeQL â†’ 100 âˆ’ 5 = 95
git:          70 + 10(â‰¥100 commits) + 5(â‰¥3 authors) âˆ’ 10(bus factor 1)
              + 5(conventional 0.4) = 80
dependency:   12 deps â‰¤ 50, no npm project â†’ 100

engine_composite = round(67Ã—0.30 + 95Ã—0.25 + 80Ã—0.20 + 100Ã—0.25)
                 = round(20.1 + 23.75 + 16.0 + 25.0) = 85
```

**Final**

```
final_overall = round(76 Ã— 0.70 + 85 Ã— 0.30) = round(53.2 + 25.5) = 79
```

### Example B â€” Awesome-list documentation repo (abbreviated)

Facts: topic `documentation`, zero recognized languages, ~300 markdown files,
excellent README (score 95), modest community (45 stars).

- Doc-repo branch in Stage 1 fires (`documentation âˆˆ DOC_REPO_TOPICS`):
  `total = totalÃ—0.4 + documentationÃ—0.6`. With dimension scores of roughly
  codeQuality 35 / documentation 92 / maintainability 60 / community 45 /
  security 55, the raw weighted total of â‰ˆ 56 becomes
  `56Ã—0.4 + 92Ã—0.6 â‰ˆ 78`.
- Personality resolves to **Documentation Repository** (rw 0.70 / cw 0.30), so
  the high README score dominates Stage 2 again:
  `corrected_overall â‰ˆ 95Ã—0.7 + 52Ã—0.3 â‰ˆ 82`.
- Engines pull it back down: architecture â‰ˆ 45 (no standard dirs), dependency
  neutral 50, git moderate 65, security clean 95 â†’ engine composite â‰ˆ 63.

```
final_overall â‰ˆ round(82 Ã— 0.70 + 63 Ã— 0.30) â‰ˆ 76
```

The doc-repo adjustments stack (see caveats), which is exactly why the repo is
not punished for having almost no "code".

### Example C â€” Brand-new empty repository (abbreviated)

Facts: 0 files, no languages, stub README only, 0 stars/forks/contributors.

- Outlier alert: `No source files detected`.
- ArchitectureEngine returns 0 on the empty tree; DependencyEngine returns its
  neutral 50; Git Intelligence depends on commit presence.
- Health takes the *local* branch capped at 30 (activity + issues only).
- Critical smell *Missing README*-style penalties and a low readmeScore drag
  Stage 1 toward the floor.

Result: final overall typically lands below 25 â€” correctly signaling an
unanalyzable project rather than pretending to score one.

---

## 12. Known Caveats

Documented so readers can interpret scores precisely. Each item reflects the
current implementation.

1. **Doc-repo weighting stacks.** The topic-based adjustment in
   `compute_quality_scores()` (`totalÃ—0.4 + documentationÃ—0.6`) is applied to
   the AI overall, and then Stage 2 applies *another* documentation-heavy mix
   through personality weights (`rw = 0.70` for Documentation Repository /
   Educational Resource). Documentation repos are therefore weighted toward
   their docs twice; code dimensions are discounted in both places.

2. **Lockfile penalty is npm-only.** The dependency engine's `missing_lockfile`
   warning finding appears whenever no npm lockfile exists, but the âˆ’10 score
   deduction only applies when an npm project is present. A Rust repo with
   `Cargo.lock` sees a spurious warning yet keeps its points; ecosystem-level
   lockfile detection (`go.sum`, `poetry.lock`, â€¦) currently affects findings,
   not scoring.

3. **Git Intelligence samples 100 commits.** Only page 1 (`per_page=100`) of
   the commits endpoint is fetched, so bus factor, frequency, and span describe
   the most recent window, not full history. Branch count caps at 100.

4. **Flat-structure check is root-only.** `_has_flat_structure` counts only
   root-level directories (>50 or ==0 triggers the penalty); deep nesting below
   the root is invisible to this particular check (but not to
   `deepestNesting`).

5. **Security hygiene â‰  security scan.** The Stage-1 `sec_*` checklist awards
   points for *any* dependency manifest even without a real lockfile, while the
   Stage-3 SecurityEngine performs actual content scanning. A repo can score
   well on one and poorly on the other.

6. **Engine failures score 0, not neutral.** If an engine raises, `run_all()`
   stores a score of 0 with an error finding â€” which drags the composite down
   hard rather than skipping the dimension.

7. **Single-engine endpoint scans fewer files.** `POST /api/engine/{name}`
   passes only dependency manifests as `fileContents`, whereas the full
   analysis also includes `README.md`. Secret detection against README content
   will therefore differ between the two paths.

8. **README truncation tiers.** 20 KB cap for AI input, 50 KB outlier alert,
   100 KB hard cap inside `LocalAIProvider` â€” very long READMEs are scored on
   their prefix.

9. **Asymmetric training delta.** `w_maintainability` can drop by 0.5 per
   action but rise by only 0.1 â€” an intentional-looking but unusual asymmetry
   in `PARAM_DEFS`.

---

## Quick Reference â€” All Weights at a Glance

| Blend stage | Component | Weight |
|---|---|---:|
| code_composite | qualityScores.codeQuality | 0.35 |
| | complexity.overall | 0.25 |
| | health.overall | 0.20 |
| | qualityScores.maintainability | 0.20 |
| corrected_overall | readmeScore Ã— rw / code_composite Ã— cw | personality |
| engine_composite | architecture | 0.30 |
| | security | 0.25 |
| | dependency | 0.25 |
| | git_intelligence | 0.20 |
| final_overall | corrected_overall | 0.70 |
| | engine_composite | 0.30 |

For the API surface that exposes these scores, see
[API Reference](API-Reference).
