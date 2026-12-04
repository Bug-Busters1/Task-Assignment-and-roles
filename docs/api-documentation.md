# API documentation

The backend is a FastAPI service. Every route sits under `/api`, takes and returns JSON, and the local base URL is `http://localhost:8000`. The OpenAPI document the app publishes at `/openapi.json` is generated from the same code as the routes below, so the two cannot drift.

## Authentication

This build has none. Every endpoint answers without a token or a cookie, there are no user accounts and no roles, and the OpenAPI document declares no security scheme. The requirement set covers authentication and role-based access (FR-AUTH-01 to FR-AUTH-03) and the build does not implement them, so the API should only be reachable on a local or trusted network.

## Endpoints

| Method | Path | What it does |
| :--- | :--- | :--- |
| GET | `/api/health` | Liveness check. |
| POST | `/api/triage/preview` | Runs the AI suggestion on a report without saving anything. |
| POST | `/api/bugs` | Creates a bug report, runs the suggestion and stores both. |
| GET | `/api/bugs` | Lists bugs, newest first, with optional search and filters. |
| GET | `/api/bugs/{bug_id}` | Returns one bug. |
| POST | `/api/bugs/{bug_id}/review` | Records the reviewer's decision on the AI suggestion. |
| PATCH | `/api/bugs/{bug_id}/status` | Changes the status of a bug. |
| GET | `/api/stats` | Totals for the dashboard. |
| GET | `/api/meta` | Demo mode and the field limits the form uses. |
| GET | `/api/analytics?days=N` | Every series the dashboard charts draw. |

### GET /api/health

```json
{"status": "ok"}
```

### GET /api/meta

What the UI needs at start-up: whether the API is in read-only demo mode, and the field limits it enforces. The form reads the limits from here instead of keeping its own copy.

```json
{
  "demo_mode": false,
  "limits": {"title": 200, "description": 5000, "steps": 5000, "expected": 5000, "actual": 5000, "environment": 200, "reporter": 100}
}
```

`demo_mode` is `true` when the API was started with `DEMO_MODE` set; every write then returns `403` and the UI shows a read-only banner.

### POST /api/triage/preview

Takes the same body as `POST /api/bugs` and returns the suggestion only. Nothing is written to the database, so it is safe to call while someone is typing.

```json
{
  "severity": "Critical",
  "priority": "P1",
  "category": "Functional",
  "summary": "App crashes on save. Saving a bug report crashes the page and loses data",
  "assignee": "Backend Team",
  "confidence": 0.6,
  "source": "local-ml",
  "duplicates": []
}
```

`duplicates` holds at most three matches, highest score first, each with `id`, `title` and `score`. The threshold is 0.45 and can be changed with the `DUP_THRESHOLD` environment variable.

### POST /api/bugs

Request body:

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `title` | string | yes | 3 to 200 characters. Trimmed before validation, so spaces alone are rejected. |
| `description` | string | yes | At least 3 characters, trimmed the same way. |
| `steps` | string | no | Defaults to empty. |
| `expected` | string | no | Defaults to empty. |
| `actual` | string | no | Defaults to empty. |
| `environment` | string | no | Defaults to empty. |
| `reporter` | string | no | Defaults to empty. |

Returns `201` with the stored bug, including the `ai` suggestion, any `duplicates`, `review_status` set to `pending`, empty `final` values and `created_at`.

```json
{
  "id": 1,
  "title": "App crashes on save",
  "description": "Saving a bug report crashes the page and loses data",
  "status": "Open",
  "ai": {"severity": "Critical", "priority": "P1", "category": "Functional", "summary": "App crashes on save. Saving a bug report crashes the page and loses data", "assignee": "Backend Team", "confidence": 0.6, "source": "local-ml"},
  "duplicates": [],
  "review_status": "pending",
  "final": {"severity": null, "priority": null, "category": null},
  "reviewed_at": null,
  "created_at": "2026-12-02T23:02:47"
}
```

### GET /api/bugs

Returns a JSON array, newest first. All parameters are optional and combine:

| Parameter | Values | Notes |
| :--- | :--- | :--- |
| `q` | text | Matches the title and the description, case-insensitively. `%` and `_` are treated as ordinary characters. |
| `status` | `Open`, `Resolved`, `Closed` | |
| `review` | `pending`, `accepted`, `edited` | |
| `severity` | `Critical`, `High`, `Medium`, `Low` | Matches the reviewer's value where one exists, otherwise the AI value. |

There is no pagination: the endpoint returns every matching row in one response.

### GET /api/bugs/{bug_id}

`200` with the bug, or `404` with `{"detail": "Bug not found"}`. A non-integer id returns `422`.

### POST /api/bugs/{bug_id}/review

Request body:

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `action` | `accept` or `edit` | yes | `accept` copies the AI values into `final`. `edit` takes the three fields below and keeps the AI value for any field left out. |
| `severity` | `Critical`, `High`, `Medium`, `Low` | with `edit` | |
| `priority` | `P1`, `P2`, `P3`, `P4` | with `edit` | |
| `category` | string | with `edit` | |

Either action sets `reviewed_at` to the current UTC time and returns the updated bug. `review_status` becomes `accepted` after an accept, and after an edit it becomes `edited` only when the result differs from the AI values, otherwise `accepted`. An edit that sends none of the three fields returns `422` with `{"detail": "Edit needs at least one of severity, priority, category"}`, and a missing or unknown action, an invalid severity or priority, or an empty body returns `422`.

### PATCH /api/bugs/{bug_id}/status

Body `{"status": "Resolved"}`, with `Open`, `Resolved` or `Closed`. Any of the three is accepted from any current state, and the change is stored. An unknown status returns `422` and leaves the row as it was; an unknown bug id returns `404`.

### GET /api/stats

```json
{
  "total": 1,
  "by_status": {"Resolved": 1},
  "pending_review": 0,
  "by_severity": {"Critical": 1},
  "by_category": {"Functional": 1},
  "acceptance_rate": 100.0
}
```

`acceptance_rate` is accepted divided by reviewed, as a percentage rounded to one decimal place, and is `null` when nothing has been reviewed. `by_severity` and `by_category` count the reviewer's value where one exists and the AI value otherwise. The dashboard charts read `GET /api/analytics`, not this endpoint.

### GET /api/analytics?days=N

Every series the dashboard draws, in one response. `days` sets the window for the created-over-time series: the default is 30 and the accepted range is 7 to 365 (the UI offers 7, 30 and 90); anything outside the range returns `422`. Response captured on 4 December 2026 with `days=7`:

```json
{
  "generated_at": "2026-12-04T00:21:49.647964+00:00",
  "total": 3,
  "status": [{"key": "Open", "count": 2}, {"key": "Resolved", "count": 1}, {"key": "Closed", "count": 0}],
  "severity": [{"key": "Critical", "count": 1}, {"key": "High", "count": 0}, {"key": "Medium", "count": 0}, {"key": "Low", "count": 2}],
  "priority": [{"key": "P1", "count": 1}, {"key": "P2", "count": 0}, {"key": "P3", "count": 0}, {"key": "P4", "count": 2}],
  "category": [
    {"key": "Functional", "count": 1},
    {"key": "API", "count": 0},
    {"key": "Security", "count": 0},
    {"key": "Performance", "count": 0},
    {"key": "UI/UX", "count": 0},
    {"key": "Compatibility", "count": 1},
    {"key": "Localization", "count": 0},
    {"key": "Deployment", "count": 1}
  ],
  "review_funnel": {"total": 3, "pending": 0, "accepted": 2, "edited": 1, "reviewed": 3, "acceptance_rate": 66.7},
  "created_over_time": {
    "days": 7,
    "start": "2026-11-28",
    "end": "2026-12-04",
    "in_window": 3,
    "outside_window": 0,
    "series": [
      {"date": "2026-11-28", "count": 0},
      {"date": "2026-11-29", "count": 0},
      {"date": "2026-11-30", "count": 0},
      {"date": "2026-12-01", "count": 0},
      {"date": "2026-12-02", "count": 0},
      {"date": "2026-12-03", "count": 0},
      {"date": "2026-12-04", "count": 3}
    ]
  },
  "severity_agreement": {
    "reviewed": 3,
    "agreed": 3,
    "rate": 100.0,
    "field_rates": {"severity": 100.0, "priority": 100.0, "category": 66.7},
    "labels": ["Critical", "High", "Medium", "Low"],
    "matrix": [{"ai": "Critical", "human": [1, 0, 0, 0]}, {"ai": "High", "human": [0, 0, 0, 0]}, {"ai": "Medium", "human": [0, 0, 0, 0]}, {"ai": "Low", "human": [0, 0, 0, 2]}]
  },
  "confidence": {
    "count": 3,
    "average": 0.44,
    "median": 0.43,
    "buckets": [
      {"label": "0–10%", "min": 0.0, "max": 0.1, "total": 0, "pending": 0, "accepted": 0, "edited": 0},
      {"label": "10–20%", "min": 0.1, "max": 0.2, "total": 0, "pending": 0, "accepted": 0, "edited": 0},
      {"label": "20–30%", "min": 0.2, "max": 0.3, "total": 0, "pending": 0, "accepted": 0, "edited": 0},
      {"label": "30–40%", "min": 0.3, "max": 0.4, "total": 0, "pending": 0, "accepted": 0, "edited": 0},
      {"label": "40–50%", "min": 0.4, "max": 0.5, "total": 3, "pending": 0, "accepted": 2, "edited": 1},
      {"label": "50–60%", "min": 0.5, "max": 0.6, "total": 0, "pending": 0, "accepted": 0, "edited": 0},
      {"label": "60–70%", "min": 0.6, "max": 0.7, "total": 0, "pending": 0, "accepted": 0, "edited": 0},
      {"label": "70–80%", "min": 0.7, "max": 0.8, "total": 0, "pending": 0, "accepted": 0, "edited": 0},
      {"label": "80–90%", "min": 0.8, "max": 0.9, "total": 0, "pending": 0, "accepted": 0, "edited": 0},
      {"label": "90–100%", "min": 0.9, "max": 1.0, "total": 0, "pending": 0, "accepted": 0, "edited": 0}
    ]
  },
  "duplicates": {
    "total": 3,
    "flagged": 1,
    "not_flagged": 2,
    "flag_rate": 33.3,
    "links": 1,
    "threshold": 0.45,
    "score_buckets": [
      {"label": "0–50%", "min": 0.0, "max": 0.5, "count": 0},
      {"label": "50–60%", "min": 0.5, "max": 0.6, "count": 0},
      {"label": "60–70%", "min": 0.6, "max": 0.7, "count": 1},
      {"label": "70–80%", "min": 0.7, "max": 0.8, "count": 0},
      {"label": "80–90%", "min": 0.8, "max": 0.9, "count": 0},
      {"label": "90–100%", "min": 0.9, "max": 1.0, "count": 0}
    ]
  }
}
```

`status`, `severity`, `priority` and `category` always list every key, including the ones with a count of 0, so the charts keep a stable order. `created_over_time` counts bugs by UTC date inside the window and says how many fall outside it. `review_funnel` uses the same rule as `GET /api/stats`: the reviewer's value where one exists, the AI value otherwise. `severity_agreement` compares the AI severity, priority and category with the human decision on each reviewed bug. `confidence` buckets the AI confidence scores by review outcome, and `duplicates` counts the bugs flagged as possible duplicates and how their best score is spread.

## Errors

Validation failures return `422` with FastAPI's `detail` array, naming the field and the reason:

```json
{"detail": [{"type": "string_too_short", "loc": ["body", "title"], "msg": "String should have at least 3 characters"}]}
```

A missing bug returns `404` with `{"detail": "Bug not found"}`. An unknown route returns `404`, and a method the route does not define, such as `DELETE` on a bug, returns `405`.

## What the API does not do

No authentication, no roles, no pagination, no edit or delete of a bug and no test-case module. The chart data comes from `GET /api/analytics`; the charts themselves are drawn in the browser. The AI suggestion runs locally in the same process; the optional LLM hook does nothing unless `LLM_API_KEY` is set.
