# MiniManager

Task-management web app used to practise the course methodology.
Backend: Python 3.13, FastAPI, Pydantic v2, SQLite in `backend/`.
Frontend: React + TypeScript + Vite in `frontend/`.
Source of truth: `docs/spec.md`. If code and spec disagree, stop and ask.

## Commands

Backend:
- Install: `uv sync`
- Dev server: `uv run uvicorn app.main:app --app-dir backend --reload`
- Tests (coverage gate included): `uv run pytest`
- Lint: `uv run ruff check .`
- Format check: `uv run ruff format --check .`
- Types: `uv run mypy backend`

Frontend:
- Install: `npm --prefix frontend ci`
- Dev server: `npm --prefix frontend run dev`
- Lint: `npm --prefix frontend run lint`
- Format check: `npm --prefix frontend run format:check`
- Types: `npm --prefix frontend run typecheck`
- Build: `npm --prefix frontend run build`

End-to-end:
- `uv run pytest backend/tests/e2e`

Docker:
- `docker compose up --build`

## Rules

- All committed text is in English: code, identifiers, UI, docs, commits, PRs.
- Never work directly on `main`: one branch and one PR per task.
- Use Conventional Commits.
- Every behaviour change includes tests; total coverage must stay >= 90%.
- Never lower coverage thresholds or weaken lint, type, or test rules.
  Do not hide issues with `# noqa`, `eslint-disable`, `@ts-ignore`, or `# type: ignore`.
- Do not add features outside `docs/spec.md`; ask before changing the spec or API.
- Do not commit, push, merge, reset, or delete without explicit instruction.
- Read-only git commands are allowed. No secrets, no `.env` reads or edits.
- Do not add dependencies without asking.
- AI-assisted changes must be understood, tested, and reviewed by a human before merge.

## Workflow

- Non-trivial tasks: clarify with `@grill-me`, write a plan in `docs/plans/`,
  implement one slice at a time with `@tdd`, then review with `@code-review`.
- Stop after the requested slice and report tests, commands, and open questions.
- Plans use the template `docs/plans/000-template.md`.

## Read only when needed

- Product behaviour, API and domain rules -> `docs/spec.md`
- Current task plan -> file in `docs/plans/` named in the prompt
