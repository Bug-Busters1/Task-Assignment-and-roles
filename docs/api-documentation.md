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

### GET /api/health

```json
{"status": "ok"}
```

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

`acceptance_rate` is accepted divided by reviewed, as a percentage rounded to one decimal place, and is `null` when nothing has been reviewed. `by_severity` and `by_category` count the reviewer's value where one exists and the AI value otherwise. The endpoint returns the numbers; the build draws no charts from them.

## Errors

Validation failures return `422` with FastAPI's `detail` array, naming the field and the reason:

```json
{"detail": [{"type": "string_too_short", "loc": ["body", "title"], "msg": "String should have at least 3 characters"}]}
```

A missing bug returns `404` with `{"detail": "Bug not found"}`. An unknown route returns `404`, and a method the route does not define, such as `DELETE` on a bug, returns `405`.

## What the API does not do

No authentication, no roles, no pagination, no edit or delete of a bug, no test-case module and no chart endpoints. The AI suggestion runs locally in the same process; the optional LLM hook does nothing unless `LLM_API_KEY` is set.
