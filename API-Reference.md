# API Reference

Complete reference for the AI GitHub Repository Analyzer HTTP API (backend
v2.0.0). Every request/response example below reflects the actual handlers in
`backend/api/routes.py`, `backend/api/user_routes.py`, `backend/api/auth_routes.py`,
and `backend/main.py`.

## Contents

- [Base URL](#base-url)
- [Quick Start](#quick-start)
- [Authentication](#authentication)
- [Rate Limiting](#rate-limiting)
- [Conventions & Security](#conventions--security)
- [Error Handling](#error-handling)
- [Endpoint Index](#endpoint-index)
- [Repository Analysis Endpoints](#repository-analysis-endpoints)
- [Training / RL Endpoints](#training--rl-endpoints)
- [User Analysis Endpoints](#user-analysis-endpoints)
- [System Endpoints](#system-endpoints)
- [Authentication Endpoints (JWT)](#authentication-endpoints-jwt)
- [Data Schemas](#data-schemas)
- [Sequence Diagrams](#sequence-diagrams)
- [Client Examples](#client-examples)

---

## Base URL

All endpoints are served by a single uvicorn process:

```bash
uvicorn backend.main:app --port 3000
```

| Environment | Base URL |
|---|---|
| Local development | `http://localhost:3000` |
| LAN / container | `http://<host>:3000` |

Interactive OpenAPI docs are generated automatically:

| Doc | URL |
|---|---|
| Swagger UI | `http://localhost:3000/docs` |
| ReDoc | `http://localhost:3000/redoc` |
| OpenAPI JSON | `http://localhost:3000/openapi.json` |

Route prefixes:

| Prefix | Router | Purpose |
|---|---|---|
| `/api` | `routes.py` + `user_routes.py` | Repository, training, and user endpoints |
| `/api/auth` | `auth_routes.py` | JWT registration/login/saved repos |
| *(none)* | `main.py` | Frontend, health, favicon, static files |

---

## Quick Start

```bash
# 1. Start the server
uvicorn backend.main:app --port 3000

# 2. Analyze your first repository
curl -X POST http://localhost:3000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"url": "https://github.com/psf/requests"}'

# 3. Fetch the stored report any time later
curl http://localhost:3000/api/report/psf/requests
```

---

## Authentication

**The analysis API is open** â€” none of the `/api/*` endpoints documented here
require an API key or token. Two credentials exist at the environment level:

| Credential | Env var | Used for | Required |
|---|---|---|---|
| GitHub PAT | `GITHUB_TOKEN` | Upstream GitHub API calls (raises rate limit from 60 to 5,000 req/hr) | Recommended |
| JWT tokens | issued via `/api/auth/login` | The optional user-account features under `/api/auth` | Only for those endpoints |

Without `GITHUB_TOKEN`, anonymous GitHub API limits apply and heavy usage will
return upstream errors that surface as HTTP 500 from `/api/analyze`.

For JWT-protected endpoints (`/api/auth/me`, saved-repos routes), send:

```
Authorization: Bearer <token>
```

---

## Rate Limiting

Two layers apply:

**1. Backend (slowapi).** A `Limiter` keyed by client IP is wired into the app;
when triggered it returns:

```
HTTP/1.1 429 Too Many Requests
{"detail": "Rate limit exceeded. Please try again later."}
```

**2. Upstream GitHub.** Every analyze/refresh call consumes GitHub API quota.
A successful full analysis performs roughly **12â€“14 GitHub requests**
(repo metadata, languages, tree, readme, contributors, commits page,
branches, plus one request per dependency-manifest probe).

| Scenario | Limit | Practical impact |
|---|---:|---|
| No `GITHUB_TOKEN` | 60 req/hr per IP | ~4â€“5 fresh analyses per hour |
| With `GITHUB_TOKEN` | 5,000 req/hr | ~350+ fresh analyses per hour |
| Repo cache hit | free | Identical repo URL served from memory cache for **300 s** (TTL), zero GitHub calls |
| Cached report on disk | free | `GET /api/report/{id}`, search, list never touch GitHub |
| Fresh cached report in compare | free | `POST /api/compare` short-circuits to disk when the stored report is < 7 days old |

Report staleness threshold everywhere is **7 days**
(`STALE_THRESHOLD_DAYS = 7` in `analyzer.py`).

---

## Conventions & Security

- All request and response bodies are `application/json` (UTF-8).
- CORS: origins configurable via `CORS_ORIGINS` env var (comma-separated).
  Default: `http://localhost:3000`, `http://127.0.0.1:3000`.
  Allowed methods: `GET, POST, PATCH, DELETE, OPTIONS`.
  Allowed headers: `Authorization, Content-Type`.
- Security headers added to every response by middleware:
  `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`,
  `X-XSS-Protection: 1; mode=block`,
  `Referrer-Policy: strict-origin-when-cross-origin`, and a restrictive
  `Content-Security-Policy`.
- Unhandled exceptions are logged server-side; clients always receive JSON,
  never stack traces: `{"detail": "Internal server error"}`.
- Timestamps are ISO-8601 UTC strings (e.g., `2026-08-23T10:14:02.512Z`-style
  via `datetime.now(timezone.utc).isoformat()`).
- Scores are integers 0â€“100 unless noted.
- `repo_id` values use the form `owner/name` and are accepted as URL path
  segments (a `{repo_id:path}` route, so slashes need no encoding).

---

## Error Handling

| Status | When it happens | Body shape |
|---:|---|---|
| `400 Bad Request` | Invalid GitHub URL; fewer than 2 / more than 5 URLs in compare; missing `repoId`; feedback rating outside 1â€“5; invalid username; upstream ValueError | `{"detail": "<message>"}` |
| `404 Not Found` | Report not found on disk; unknown engine name; unknown username report; frontend missing on `GET /` | `{"detail": "<message>"}` |
| `422 Unprocessable Entity` | Pydantic validation failure (bad body shape, malformed URL pattern, invalid username format) | FastAPI detail array: `{"detail": [{"loc": [...], "msg": "...", "type": "..."}]}` |
| `429 Too Many Requests` | slowapi rate limit tripped | `{"detail": "Rate limit exceeded. Please try again later."}` |
| `500 Internal Server Error` | Any unexpected exception (GitHub outage, network errors, decode failures) | `{"detail": "<message>"}` from route handlers, or `{"detail": "Internal server error"}` from the global handler |

Notes:

- `POST /api/analyze` maps `ValueError â†’ 400` and everything else â†’ 500.
  A nonexistent GitHub repository raises `httpx.HTTPStatusError` internally and
  therefore surfaces as **500**, not 404.
- `GET /api/report/{repo_id}` accepts stale reports by default and annotates
  them with `_freshness` instead of failing.

---

## Endpoint Index

### Repository analysis

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/analyze` | Fetch + fully analyze a repository, persist report |
| POST | `/api/report/refresh` | Re-fetch and re-analyze a previously analyzed repo |
| GET | `/api/report/{repo_id}` | Load stored report (+ staleness info) |
| PATCH | `/api/report/{repo_id}` | Edit whitelisted fields of a stored report |
| GET | `/api/reports` | List stored reports (paginated, newest first) |
| GET | `/api/search` | Full-text-ish search across stored reports |
| POST | `/api/compare` | Analyze/collect 2â€“5 repos with cache-aware logic |
| GET | `/api/stats` | RL learner stats, training data size, checkpoints |

### Engines

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/engines` | List registered engines |
| POST | `/api/engine/{engine_name}` | Run one engine against a repo URL |

### Training / RL

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/train/trigger` | Run a training session (seeds buffer if empty) |
| GET | `/api/train/stats` | Compact RL counters |
| POST | `/api/train/feedback` | Submit 1â€“5 rating as a reward experience |

### Users

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/user/analyze` | Analyze a GitHub profile |
| GET | `/api/user/{username}` | Fetch a stored user report |
| POST | `/api/user/refresh` | Refresh a user report |
| GET | `/api/users` | List analyzed users (paginated) |
| POST | `/api/user/compare` | Compare 2â€“5 users |

### System

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Serve the SPA frontend |
| GET | `/health` | Liveness + database check |
| GET | `/favicon.ico` | Favicon (204 when absent) |
| GET | `/static/...` | Static assets |

---

## Repository Analysis Endpoints

### POST `/api/analyze`

Fetches repository metadata from GitHub, runs the full three-stage scoring
pipeline, persists the report to disk, and returns it. See
[Scoring](Scoring) for how every number is produced.

**Request body**

```json
{ "url": "https://github.com/psf/requests" }
```

The URL must match `^https?://(?:www\.)?github\.com/[^/]+/[^/]+` â€” enforced
inside the request model; violations return **422**.

**Response** `200`

```json
{
  "report": {
    "id": "psf-requests",
    "repoUrl": "https://github.com/psf/requests",
    "repoName": "requests",
    "owner": "psf",
    "qualityScores": { "...": "...": },
    "generatedAt": "2026-08-23T10:14:02.512000+00:00"
  }
}
```

The full report object is documented under [Data Schemas](#data-schemas).

| Errors | Cause |
|---:|---|
| 400 | `ValueError` from upstream services |
| 500 | GitHub API failures (including nonexistent repos), network issues |

### POST `/api/report/refresh`

Force a fresh analysis of a previously analyzed repository, overwriting its
stored report.

**Request body**

```json
{ "repoId": "psf/requests" }
```

**Response** `200`

```json
{ "report": { "â€¦full reportâ€¦" }, "refreshed": true }
```

| Errors | Cause |
|---:|---|
| 400 | Missing `repoId`, or `ValueError` |
| 500 | Refresh failed (GitHub/network) |

### GET `/api/report/{repo_id}`

Load a stored report. `repo_id` is a path parameter (`owner/name`), so no URL
encoding of the slash is needed.

```
GET /api/report/psf/requests
```

**Response** `200`

```json
{
  "report": { "â€¦full reportâ€¦" },
  "daysOld": 3,
  "isStale": false
}
```

`daysOld` is computed from `generatedAt`; anything older than 7 days sets
`isStale: true` but the report is still returned.

| Errors | Cause |
|---:|---|
| 404 | `Report not found` â€” no stored file for this id |

### PATCH `/api/report/{repo_id}`

Edit selected fields of a stored report (e.g., human curation from the UI).
Unlisted fields are ignored silently.

**Allowed fields**

`summary`, `architecture`, `onboardingGuide`, `suggestions`, `techStack`,
`codeSmells`, `qualityScores`, `docsQuality`

**Request**

```bash
curl -X PATCH http://localhost:3000/api/report/psf/requests \
  -H "Content-Type: application/json" \
  -d '{"summary": "Hand-corrected summary."}'
```

**Response** `200`

```json
{
  "report": { "â€¦updated reportâ€¦", "generatedAt": "<now>" },
  "message": "Report updated successfully"
}
```

Note: `generatedAt` is reset to *now* on every successful patch, which also
resets staleness.

| Errors | Cause |
|---:|---|
| 404 | Report not found |

### GET `/api/reports`

List stored reports, newest first (by file modification time).

**Query parameters**

| Param | Type | Default | Constraints |
|---|---|---|---|
| `limit` | int | 50 | â‰¤ 100 |
| `offset` | int | 0 | â‰¥ 0 |

**Response** `200`

```json
{
  "reports": [
    {
      "id": "psf/requests",
      "repoName": "requests",
      "owner": "psf",
      "summary": "A simple, yet elegant HTTP libraryâ€¦",
      "overall": 82,
      "status": "completed",
      "generatedAt": "2026-08-23T10:14:02.512000+00:00",
      "daysOld": 0,
      "isStale": false
    }
  ],
  "total": 1
}
```

`total` is the number of reports **on this page**, not the global count.
Summaries are truncated to 200 chars; corrupt files are skipped silently.

### GET `/api/search`

Search across all stored reports.

**Query parameters**

| Param | Type | Default | Constraints |
|---|---|---|---|
| `q` | string | *(required)* | min length 1 |
| `limit` | int | 20 | â‰¤ 50 |

Matching is case-insensitive across repository name, owner, topics,
description, the first 500 chars of summary, and tech-stack entries
(frameworks, databases, tools, infrastructure). Results are ranked by
overall score, descending.

**Response** `200`

```json
{
  "results": [
    {
      "id": "psf/requests",
      "repoName": "requests",
      "owner": "psf",
      "description": "A simple, yet elegant HTTP library.",
      "score": 82,
      "summary": "A simple, yet elegant HTTP libraryâ€¦",
      "generatedAt": "2026-08-23T10:14:02.512000+00:00",
      "daysOld": 0,
      "isStale": false
    }
  ],
  "total": 1
}
```

(`description` â‰¤ 150 chars, `summary` â‰¤ 200 chars.)

### POST `/api/compare`

Analyze or collect 2â€“5 repositories in one call with cache-aware logic.

**Request body**

```json
{ "urls": [
  "https://github.com/psf/requests",
  "https://github.com/encode/httpx"
] }
```

**Per-URL resolution order**

```mermaid
flowchart TD
    A[url] --> B{Stored report<br>exists?}
    B -- no --> F[Fetch + analyze]
    B -- yes --> C{Report fresh?<br>not stale}
    C -- yes --> D[Use cached report as-is]
    C -- no --> F
    F --> E{Success?}
    E -- yes --> G[Attach _previousReport<br>if a cached copy existed]
    E -- no --> H{Cached copy?}
    H -- yes --> I[Attach _staleWarning]
    H -- no --> J["error entry: {repoUrl, error}"]
```

- Fresh cached reports (< 7 days) are returned directly â€” **no GitHub calls**.
- Stale/missing reports are fetched and analyzed; if an older copy existed, the
  new report gains:

```json
"_previousReport": {
  "generatedAt": "â€¦", "daysOld": 12,
  "overall": 78, "codeQuality": 71, "documentation": 85
}
```

- On failure with an old copy available, the cached report is returned with
  `"_staleWarning": "Could not refresh; showing cached data"`.
- On failure with nothing cached:
  `{ "repoUrl": "<url>", "error": "<message>" }`.

**Response** `200`

```json
{ "reports": [ { "â€¦report or error entryâ€¦" } ], "count": 2 }
```

Note: the endpoint itself does not fail on individual URL errors â€” partial
results are normal. Only structural problems fail:

| Errors | Cause |
|---:|---|
| 400 | Fewer than 2 URLs / more than 5 URLs |

### GET `/api/stats`

Aggregated reinforcement-learning and training statistics.

**Response** `200`

```json
{
  "reinforcementLearning": {
    "states": 42,
    "totalQValues": 760,
    "avgQ": 0.61,
    "minQ": -0.5,
    "maxQ": 1.4,
    "experiences": 137,
    "trainingSteps": 96
  },
  "trainingData": { "files": 3, "experiences": 812 },
  "checkpoints": ["qtable-latest.json"]
}
```

---

## Engine Endpoints

### GET `/api/engines`

List all registered analysis engines.

**Response** `200`

```json
{
  "engines": [
    { "name": "architecture", "description": "â€¦", "version": "1.0.0" },
    { "name": "security", "description": "â€¦", "version": "1.0.0" },
    { "name": "git_intelligence", "description": "â€¦", "version": "1.0.0" },
    { "name": "dependency", "description": "â€¦", "version": "1.0.0" }
  ]
}
```

### POST `/api/engine/{engine_name}`

Run a single engine against a repository without the full pipeline.

**Request body** â€” same shape as `/api/analyze`:

```json
{ "url": "https://github.com/psf/requests" }
```

**Response** `200`

```json
{ "engine": { "score": 95, "findings": ["â€¦"], "stats": { } } }
```

Engine result shape varies per engine; every engine returns at least
`score` (int) and `findings` (list of human-readable strings).

| Errors | Cause |
|---:|---|
| 404 | `Engine "<name>" not found` â€” unknown engine name |
| 422 | Invalid URL |
| 500 | GitHub fetch failure |

Caveat: this path passes only dependency manifests as `fileContents` â€” unlike
the full pipeline it does **not** include `README.md`, so security-engine
results can differ from a full analysis.

---

## Training / RL Endpoints

### POST `/api/train/trigger`

Run an explicit training session over the experience replay buffer.

**Request body** (both fields optional)

```json
{ "epochs": 10, "batchSize": 64 }
```

Behavior:

- If the in-memory experience buffer is empty, up to 200 stored reports are
  loaded and converted into seed experiences (exploration Îµ = 0.5, reward =
  overall Ã· 100) before training.
- Trains for `epochs` epochs with batches of `batchSize`, then persists the
  Q-table.

**Response** `200`

```json
{
  "training": { "steps": 640, "avgLoss": 0.043 },
  "stats": { "â€¦same shape as /api/stats.reinforcementLearningâ€¦" },
  "experiences": 812
}
```

(`experiences` = current in-memory buffer size.)

### GET `/api/train/stats`

Compact counters for dashboards.

**Response** `200`

```json
{
  "states": 42,
  "totalQValues": 760,
  "avgQ": 0.61,
  "experiences": 949,
  "trainingSteps": 96,
  "savedFiles": 3
}
```

`experiences` combines the live buffer with experiences persisted to disk;
`savedFiles` counts files under `data/training/`.

### POST `/api/train/feedback`

Submit a user quality rating (1â€“5 stars) as a reinforcement signal.

> **Heads-up:** this endpoint re-fetches and fully re-analyzes the repository
> (consuming GitHub API quota) in order to rebuild the RL state.

**Request body**

```json
{ "rating": 5, "repoUrl": "https://github.com/psf/requests" }
```

The rating is converted into a reward: `(rating âˆ’ 3) / 2`, so 5 â†’ +1 and
1 â†’ âˆ’1. An action is selected with exploration Îµ = 0.3, the experience is
stored, and the Q-table persists immediately.

**Response** `200`

```json
{ "message": "Feedback recorded", "rating": 5 }
```

| Errors | Cause |
|---:|---|
| 400 | `rating` outside 1â€“5 |
| 500 | Repo fetch/analysis failed |

---

## User Analysis Endpoints

These endpoints analyze GitHub **profiles** (users/orgs) rather than
repositories. Reports persist under `data/user_profiles/`.

Usernames are normalized (`strip()` + leading `@` removed) and validated
against `^[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?$`; violations produce 422.

### POST `/api/user/analyze`

**Request body**

```json
{ "username": "torvalds" }
```

**Response** `200`

```json
{
  "report": {
    "username": "torvalds",
    "overall": 91,
    "level": "S",
    "scores": { "â€¦six dimension scoresâ€¦" },
    "summary": "â€¦",
    "suggestions": ["â€¦"],
    "topRepos": ["â€¦"]
  }
}
```

Full schema under [User Report Schema](#user-report-schema).

| Errors | Cause |
|---:|---|
| 400 | `ValueError` from the user service (e.g., unknown user upstream) |
| 422 | Username failed the format check |
| 500 | Network / GitHub failure |

### GET `/api/user/{username}`

Fetch a previously stored user report.

```
GET /api/user/torvalds
```

**Response** `200` â€” `{ "report": { â€¦ } }`

| Errors | Cause |
|---:|---|
| 404 | `User report not found` |

### POST `/api/user/refresh`

Re-fetch and re-analyze a profile, overwriting the stored report.

**Request body**

```json
{ "username": "@torvalds" }
```

**Response** `200`

```json
{ "report": { â€¦ }, "refreshed": true }
```

| Errors | Cause |
|---:|---|
| 400 | Missing/empty `username`, or service `ValueError` |
| 500 | Fetch failure |

### GET `/api/users`

List analyzed profiles, newest first.

**Query parameters**: `limit` (default 50, â‰¤ 100), `offset` (default 0, â‰¥ 0).

**Response** `200`

```json
{
  "users": [
    {
      "username": "torvalds",
      "name": "Linus Torvalds",
      "avatarUrl": "https://avatars.githubusercontent.com/u/1024025",
      "overall": 91,
      "level": "S",
      "publicRepos": 8,
      "followers": 190000,
      "generatedAt": "2026-08-23T09:00:00+00:00"
    }
  ],
  "total": 1
}
```

`total` = number of items on this page. Corrupt files are skipped silently.

### POST `/api/user/compare`

Compare 2â€“5 profiles. Unlike repository compare there is **no fresh-cache
short-circuit** â€” every username is fetched and re-analyzed; stored reports are
used only as a fallback when fetching fails.

**Request body**

```json
{ "usernames": ["torvalds", "gvanrossum"] }
```

Per-user failure fallback mirrors repo compare:

- cached report + `"_staleWarning": "Could not refresh; showing cached data"`, or
- `{ "username": "<name>", "error": "<message>" }`.

**Response** `200`

```json
{ "reports": [ { â€¦report or error entryâ€¦ } ], "count": 2 }
```

| Errors | Cause |
|---:|---|
| 400 | Fewer than 2 / more than 5 usernames |

---

## System Endpoints

### GET `/`

Serves the SPA entry point `frontend/index.html`.

| Status | Body |
|---:|---|
| 200 | HTML file |
| 404 | `{"detail": "Frontend not found"}` when the frontend directory is absent |

### GET `/health`

Liveness probe with a database check.

**Response** `200`

```json
{ "status": "ok", "version": "2.0.0", "database": "ok" }
```

If `SELECT 1` fails against the SQLite database:

```json
{ "status": "degraded", "version": "2.0.0", "database": "error" }
```

(Still HTTP 200 â€” check the body, not the status code.)

### GET `/favicon.ico`

Returns `frontend/favicon.ico`, or an empty **204** response when missing.

### `/static/...`

Static assets mounted from the `frontend/` directory via `StaticFiles`.

---

## Authentication Endpoints (JWT)

Optional user-account features backed by SQLite (`users` and `saved_repos`
tables, initialized at app startup). Passwords are hashed; JWTs are issued by
`backend/models/auth.py`. Send tokens as
`Authorization: Bearer <token>` on protected routes.

### POST `/api/auth/register`

**Request**

```json
{ "username": "alice", "email": "alice@example.com", "password": "long-enough" }
```

**Response** `200`

```json
{
  "token": "<jwt>",
  "user": { "id": 1, "username": "alice", "email": "alice@example.com" }
}
```

| Errors | Cause |
|---:|---|
| 400 | Password shorter than 8 characters |
| 409 | Username or email already exists |
| 422 | Malformed email / body |

### POST `/api/auth/login`

**Request**: `{ "username": "...", "password": "..." }`
**Response** `200`: same shape as register.

| Errors | Cause |
|---:|---|
| 401 | `Invalid username or password` |

### GET `/api/auth/me`

Returns the authenticated user.

```json
{ "user": { "id": 1, "username": "alice", "email": "â€¦", "created_at": "â€¦" } }
```

| Errors | Cause |
|---:|---|
| 401 | Missing/invalid/expired token |
| 404 | Token valid but user row gone |

### Saved repositories

All require a Bearer token; rows are scoped to the token's user id.

| Method | Path | Request body | Success response |
|---|---|---|---|
| GET | `/api/auth/saved-repos` | â€” | `{ "repos": [ {id, repo_url, repo_name, notes, created_at} ] }` (newest first) |
| POST | `/api/auth/saved-repos` | `{repoUrl, repoName?, notes?}` | `{ "id": 3, "message": "Repo saved" }` |
| PATCH | `/api/auth/saved-repos/{repo_id}` | `{repoName?, notes?}` | `{ "message": "Repo updated" }` |
| DELETE | `/api/auth/saved-repos/{repo_id}` | â€” | `{ "message": "Repo removed" }` |

PATCH/DELETE return **404** (`Repo not found`) when the id doesn't belong to
the caller or doesn't exist.

---

## Data Schemas

### Report object

Produced by `analyze_repository()` and returned by `/api/analyze`,
`/api/report/{id}`, `/api/report/refresh`, `PATCH /api/report/{id}`, and
`/api/compare` entries.

| Field | Type | Notes |
|---|---|---|
| `id` | string | `owner/name` |
| `repoUrl` | string | Original URL analyzed |
| `repoName`, `owner` | string | |
| `topics` | string[] | GitHub topics (drive personality classification) |
| `summary` | string | AI-generated summary |
| `processedReadme` | object | See below |
| `techStack` | object | `{languages: [{name, percentage, bytes}], frameworks, databases, tools, infrastructure}` |
| `architecture` | string | Human-readable architecture description |
| `complexity` | object | See [Complexity](#complexity-object) |
| `docsQuality` | object | See [docsQuality](#docsquality-object) |
| `health` | object | See [health](#health-object) |
| `codeSmells` | array | Detected smells with severity/category/title/description |
| `suggestions` | string[] | Actionable improvement list |
| `onboardingGuide` | string/object | Generated onboarding content |
| `qualityScores` | object | See [qualityScores](#qualityscores-object) |
| `fileTree` | array | Nested nodes: `{name, path, type, size, children?}` (`type` = `tree` \| `blob`) |
| `generatedAt` | string | ISO-8601 UTC |
| `status` | string | `"completed"` |
| `analysisSource` | string | `"github-api"`, or `"local-clone"` when stars/forks/contributors are all zero |
| `outlierAlerts` | array \| null | Messages from outlier detection; `null` when none |
| `advancedSignals` | object | 12 derived signals â€” see below |
| `deepReadme` | object | Deep README analysis output |
| `compiledReadme` | string | Compiled markdown variant |
| `engineResults` | object | Per-engine results keyed by engine name |

Runtime-only annotations that may appear but are **not persisted**:
`_freshness {generatedAt, daysOld, isStale}` (added when loading stale-tolerant
reports in compare), `_previousReport`, `_staleWarning`.

#### qualityScores object

```json
{
  "overall": 79,
  "codeQuality": 55,
  "documentation": 85,
  "maintainability": 65,
  "communityHealth": 100,
  "security": 75,
  "architecture": 67,
  "gitIntelligence": 80,
  "dependencyHealth": 100,
  "engineComposite": 85,
  "breakdown": {
    "codeQuality":     { "score": 55, "reason": "â€¦" },
    "documentation":   { "score": 85, "reason": "â€¦" },
    "maintainability": { "score": 65, "reason": "â€¦" },
    "communityHealth": { "score": 100, "reason": "â€¦" },
    "security":        { "score": 75, "reason": "â€¦" },
    "complexity":      { "score": 83, "reason": "â€¦" },
    "health":          { "score": 88, "reason": "â€¦" },
    "architecture":    { "score": 67, "reason": "â€¦" },
    "gitIntelligence": { "score": 80, "reason": "â€¦" },
    "dependencyHealth":{ "score": 100, "reason": "â€¦" }
  }
}
```

Each `reason` cites concrete inputs (counts, sections, findings) behind the
score â€” see [Scoring Â§7](Scoring#7-the-final-overall-score).

#### complexity object

| Field | Type |
|---|---|
| `fileCount`, `dirCount`, `maxDepth` | int |
| `totalLinesEstimate` | int (bytes Ã· ~50 heuristic) |
| `avgFileSizeLines` | int |
| `languageCount` | int |
| `hasFlatStructure` | bool (>50 or 0 root dirs) |
| `deepestNesting` | int |
| `overall` | int 0â€“100 |

#### docsQuality object

| Field | Type | Notes |
|---|---|---|
| `readmeScore` | int | 0â€“100, weighted README rubric (see [Scoring Â§4.3](Scoring#43-readme-score)) |
| `hasReadme` | bool | |
| `wordCount`, `headingCount` | int | |
| `sectionCount`, `sectionCoverage` | int / object | Coverage per standard section |
| `codeBlockCount`, `imageCount`, `linkCount` | int | |
| `hasInstallSection`, `hasUsageSection`, `hasContributing`, `hasLicense`, `hasChangelog` | bool | |
| `hasApiDocs` | bool | Derived from content keywords |
| `suggestions` | string[] | Documentation improvement hints |

#### health object

| Field | Type | Notes |
|---|---|---|
| `stars`, `forks`, `watchers` | int | |
| `openIssues`, `contributorCount` | int | |
| `lastCommitDays` | int \| null | Days since newest fetched commit |
| `commitFrequencyPerWeek` | float | From sampled commit dates |
| `hasCI`, `hasTests`, `hasDockerfile` | bool | File-tree detection |
| `hasReleases` | bool | |
| `overall` | int | 0â€“100 |

(Exact key availability can vary slightly with upstream data; handlers use
`.get()` defaults everywhere.)

#### advancedSignals object

All twelve values are produced by `classify_repo_personality()` and the
advanced-signals module:

`personality`, `completeness`, `onboardingDifficulty`, `abandonmentRisk`,
`configComplexity`, `docCoverage`, `contributorFriendliness`,
`securityMaturity`, `deploymentReadiness`, `learningValue`,
`readmeCodeConsistency`, `techDebtIndicators`, plus
`maintainabilityIndex`.

### Engine result objects

Each entry in `engineResults` has at minimum:

```json
{ "score": 95, "findings": ["â€¦"], "engine": "security", "version": "1.0.0" }
```

Engine-specific extras: `stats` blocks (e.g., git intelligence reports total
commits, unique authors, bus factor; dependency reports ecosystem list and
dependency totals).

### User report schema

Returned by `/api/user/analyze`, `/api/user/{username}`, `/api/user/refresh`,
and `/api/user/compare` entries.

| Field | Type |
|---|---|
| `username` | string |
| `avatarUrl`, `htmlUrl` | string |
| `name`, `bio`, `location`, `company`, `blog` | string |
| `createdAt` | string (account age input) |
| `publicRepos`, `followers`, `following` | int |
| `overall` | int 0â€“100 |
| `level` | string â€” see band table below |
| `scores` | object: `profile`, `activity`, `impact`, `codeQuality`, `community`, `diversity` |
| `scoreDetails` | object â€” per-dimension explanations |
| `suggestions` | string[] |
| `summary` | string |
| `generatedAt` | string ISO-8601 |
| `topRepos` | array â€” highest-scoring owned repos |

**Level bands**

| Level | overall â‰¥ |
|---|---:|
| S | 90 |
| A+ | 80 |
| A | 70 |
| Aâˆ’ | 60 |
| B+ | 50 |
| B | 40 |
| Bâˆ’ | 30 |
| C+ | 20 |
| C | 10 |
| D | *(else)* |

---

## Sequence Diagrams

### Repository analysis flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as FastAPI
    participant GH as GitHub API
    participant AN as Analyzer (3 stages)
    participant D as data/results/

    C->>API: POST /api/analyze {url}
    API->>GH: repo, languages, tree, readme,<br>contributors, commits, branches, manifests
    GH-->>API: raw repository data
    API->>AN: analyze_repository(repo)
    AN->>AN: Stage 1 AI dimensions + RL nudge<br>Stage 2 complexity/health/readme blend<br>Stage 3 four engines
    AN-->>API: report (+ persisted to disk)
    API-->>C: 200 {report}
```

### Compare with fresh cache

```mermaid
sequenceDiagram
    participant C as Client
    participant API as FastAPI
    participant D as Stored reports

    C->>API: POST /api/compare {urls: [a, b]}
    API->>D: load a â†’ fresh (<7d)?
    D-->>API: cached â†’ return as-is
    API->>D: load b â†’ stale
    API->>API: fetch + analyze b
    Note over API: attaches _previousReport<br>from stale copy
    API-->>C: 200 {reports, count}
```

### Feedback loop into RL weights

```mermaid
sequenceDiagram
    participant C as Client
    participant API as POST /api/train/feedback
    participant GH as GitHub API
    participant RL as ReinforcementLearner

    C->>API: {rating: 5, repoUrl}
    API->>GH: re-fetch repository
    API->>API: re-analyze â†’ build state
    API->>RL: select_action(state, Îµ=0.3)
    API->>RL: ingest_user_feedback((5âˆ’3)/2 = +1)
    RL->>RL: Q(s,a) += Î±(r + Î³ maxQ(sâ€²) âˆ’ Q(s,a))
    RL->>RL: persist qtable-latest.json
    API-->>C: {message, rating}
```

---

## Client Examples

### cURL

```bash
BASE=http://localhost:3000

# Analyze
curl -sS -X POST $BASE/api/analyze \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://github.com/fastapi/fastapi"}'

# Get stored report
curl -sS $BASE/api/report/fastapi/fastapi

# Search
curl -sS "$BASE/api/search?q=async&limit=10"

# List reports
curl -sS "$BASE/api/reports?limit=20&offset=0"

# Compare
curl -sS -X POST $BASE/api/compare \
  -H 'Content-Type: application/json' \
  -d '{"urls":["https://github.com/fastapi/fastapi","https://github.com/flask-restful/flask-restful"]}'

# Engines
curl -sS $BASE/api/engines
curl -sS -X POST $BASE/api/engine/security \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://github.com/fastapi/fastapi"}'

# Training
curl -sS -X POST $BASE/api/train/trigger \
  -H 'Content-Type: application/json' -d '{"epochs":5,"batchSize":32}'
curl -sS $BASE/api/train/stats
curl -sS -X POST $BASE/api/train/feedback \
  -H 'Content-Type: application/json' \
  -d '{"rating":5,"repoUrl":"https://github.com/fastapi/fastapi"}'

# Users
curl -sS -X POST $BASE/api/user/analyze \
  -H 'Content-Type: application/json' -d '{"username":"tiangolo"}'
curl -sS "$BASE/api/users?limit=10"
curl -sS -X POST $BASE/api/user/compare \
  -H 'Content-Type: application/json' \
  -d '{"usernames":["torvalds","gvanrossum"]}'

# Health
curl -sS $BASE/health
```

### JavaScript (fetch)

```js
const BASE = 'http://localhost:3000';

export async function analyzeRepo(url) {
  const res = await fetch(`${BASE}/api/analyze`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ url }),
  });
  if (!res.ok) {
    const err = await res.json().catch(() => ({}));
    throw new Error(err.detail ?? `HTTP ${res.status}`);
  }
  const { report } = await res.json();
  return report;
}

export async function getReport(owner, name) {
  const res = await fetch(`${BASE}/api/report/${owner}/${name}`);
  if (res.status === 404) return null;          // not analyzed yet
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  const { report, daysOld, isStale } = await res.json();
  return { report, daysOld, isStale };
}
```

### Python (httpx)

```python
import httpx

BASE = "http://localhost:3000"

def analyze(url: str) -> dict:
    r = httpx.post(f"{BASE}/api/analyze", json={"url": url}, timeout=120)
    r.raise_for_status()
    return r.json()["report"]

def compare(urls: list[str]) -> list[dict]:
    assert 2 <= len(urls) <= 5
    r = httpx.post(f"{BASE}/api/compare", json={"urls": urls}, timeout=300)
    r.raise_for_status()
    return r.json()["reports"]

if __name__ == "__main__":
    report = analyze("https://github.com/pallets/flask")
    print(report["repoName"], "â†’", report["qualityScores"]["overall"])
```

### Rate-limit-aware polling pattern

```python
import time, httpx

def wait_for_fresh_report(base, owner, name, max_age_days=1):
    """Return a fresh-enough report, refreshing at most once."""
    r = httpx.get(f"{base}/api/report/{owner}/{name}")
    if r.status_code == 200:
        body = r.json()
        if not body["isStale"]:
            return body["report"]
        time.sleep(1.0)  # be gentle before the refresh call
    rr = httpx.post(f"{base}/api/report/refresh", json={"repoId": f"{owner}/{name}"})
    rr.raise_for_status()
    return rr.json()["report"]
```

---

*Generated from source inspection of `backend/main.py`, `backend/api/routes.py`,
`backend/api/user_routes.py`, and `backend/api/auth_routes.py` â€” backend v2.0.0.*







