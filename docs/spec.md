# MiniManager — Specification

Version: 1.0
Status: baseline for practice

## 1. Purpose

MiniManager is a small single-user task manager used to practise the Software
Quality and Project Development workflow: specification, planning, TDD,
review, CI, E2E tests, and delivery.

## 2. Scope

In scope:
- create, list, view, update, and delete tasks;
- priority, due date, completion status, and overdue detection;
- summary counts;
- responsive web UI.

Out of scope:
- authentication and multi-user support;
- projects, tags, search, or pagination;
- recurring tasks, reminders, or notifications;
- external integrations and internationalization.

## 3. Domain model

A Task has:
- `id`: integer, server-assigned, unique;
- `title`: string, required;
- `priority`: `low`, `medium`, or `high`; default `medium`;
- `status`: `todo` or `done`; default `todo`;
- `due_date`: optional calendar date in ISO format (`YYYY-MM-DD`);
- `created_at`: ISO 8601 UTC datetime, server-assigned;
- `completed_at`: ISO 8601 UTC datetime or null.

## 4. Business rules

- BR-1: `title` is trimmed; it must contain 1 to 120 characters. Empty or
  whitespace-only titles are rejected with 422.
- BR-2: `priority` defaults to `medium`.
- BR-3: a new task starts with status `todo` and `completed_at = null`.
- BR-4: `due_date` must be a valid ISO calendar date when present. Past dates
  are allowed and make a todo task overdue. Invalid dates return 422.
- BR-5: PATCH updates only the fields provided. `due_date: null` clears the due
  date. Changing status from `todo` to `done` sets `completed_at` to the current
  UTC datetime; changing from `done` to `todo` clears `completed_at`. In all
  other cases `completed_at` stays unchanged. Unknown fields return 422.
- BR-6: a task is overdue if and only if `status = todo`, `due_date` is not
  null, and `due_date < current UTC date`. Done tasks are never overdue.
- BR-7: task lists are ordered by `id` ascending.
- BR-8: deleting a missing task returns 404; deleting an existing task returns
  204.
- BR-9: the summary counts all tasks and returns `total`, `todo`, `done`, and
  `overdue`.
- BR-10: all datetimes are timezone-aware UTC. The application accepts an
  injectable clock for deterministic tests.

## 5. API

Base path: `/api`. JSON request bodies reject unknown fields.

Task JSON:
`id`, `title`, `priority`, `status`, `due_date`, `created_at`, `completed_at`.

Endpoints:
- `GET /api/health` -> 200 `{"status": "ok"}`.
- `GET /api/tasks` -> 200 list of tasks. Optional query parameters: `status`
  (`todo` or `done`) and `priority` (`low`, `medium`, or `high`); invalid values
  return 422.
- `POST /api/tasks` -> 201 Task. Body: `title`, optional `priority`, optional
  `due_date`. New tasks always start as `todo`.
- `GET /api/tasks/summary` -> 200 `{"total": int, "todo": int, "done": int,
  "overdue": int}`.
- `GET /api/tasks/{id}` -> 200 Task or 404 `{"detail": "Task not found"}`.
- `PATCH /api/tasks/{id}` -> 200 Task. Body: any subset of `title`, `priority`,
  `due_date`, `status`. Missing task returns 404; invalid input returns 422.
- `DELETE /api/tasks/{id}` -> 204 or 404.

## 6. Frontend

Single responsive page, usable at 360 px width without horizontal scrolling.
All UI text is in English.

- Page heading: `MiniManager`.
- Summary region labelled `Summary` showing `Total: N`, `To do: N`, `Done: N`,
  `Overdue: N`.
- Add form with labelled fields `Title`, `Priority`, `Due date` and button
  `Add task`. Priority options are `Low`, `Medium`, `High`.
- Filter control labelled `Filter by status` with options `All`, `To do`,
  `Done`.
- Each task shows its title, priority, due date if present, and an `Overdue`
  badge when overdue.
- Completion control accessible name: `Mark "<title>" as done` when todo, and
  `Mark "<title>" as to do` when done.
- Delete button accessible name: `Delete "<title>"`.
- Empty states: `No tasks yet.` when there are no tasks; `No tasks match this
  filter.` when a filter hides all tasks.

## 7. Technical constraints

- Backend: Python 3.13 managed with `uv`; FastAPI, Pydantic v2, standard-library
  `sqlite3` with parameterized SQL and no ORM; tests with pytest,
  `TestClient`, temporary SQLite databases, and `pytest-cov`.
- Application factory: `create_app(db_path=None, now_fn=None)` in
  `backend/app/main.py`. `now_fn` returns a timezone-aware UTC datetime. The
  default DB path comes from `MINIMANAGER_DB_PATH` or `data/minimanager.db`.
  The schema is created on startup.
- Frontend: React + TypeScript strict + Vite, ESLint and Prettier. `npm` scripts
  `dev`, `build`, `lint`, `format:check`, and `typecheck` must work. Vite dev
  server proxies `/api` to `http://127.0.0.1:8000`. The production image serves
  the built frontend from FastAPI.
- Tests never use the network, never use `sleep`, and never depend on the real
  current date. E2E tests use Playwright + `pytest-bdd`, Page Objects, and a
  temporary DB with an injected fixed clock.
- Quality gates: Ruff check and format check, mypy strict, pytest coverage
  >= 90%, ESLint/Prettier/TypeScript, and E2E; all run in CI.
- Delivery: multi-stage Dockerfile, `.dockerignore`, `compose.yaml`, GitHub
  Actions pipeline, and GHCR image publication.

## 8. Testing expectations

- Domain and API unit tests use Arrange-Act-Assert, meaningful assertions, and
  parameterization for boundary cases. Mocks/spies are used where an
  interaction genuinely needs verification, such as the summary service using
  the injected clock.
- API tests cover happy paths and 404/422 cases with a fresh test database.
- E2E covers: create a task, complete it, filter tasks, and a mobile viewport
  flow. Locators are role, label, text, or stable test IDs; no CSS/XPath
  shortcuts.

## 9. Out of scope for v1

No authentication, roles, notifications, file uploads, external APIs, or
localization. Any change to this specification requires explicit approval.
