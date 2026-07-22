# PathReview Journal

## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/154

**Issue title:** Health check DB probe passes a raw SQL string, which fails under SQLAlchemy 2.x

**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**
The `/health` endpoint's Postgres probe in `api/routes/health.py` calls
`await db.execute("SELECT 1")` with a plain Python string. SQLAlchemy 2.x
requires textual SQL to be wrapped explicitly with `sqlalchemy.text()`, so
the call raises an `ArgumentError` every time, and the health check reports
Postgres as down (and the whole endpoint as `unhealthy`, HTTP 503) even
when the database is reachable and fully functional. I reproduced this
locally: after `make setup` and `make run`, `curl localhost:8000/health`
returns 503 with the exact error from the issue,
`Textual SQL expression 'SELECT 1' should be explicitly declared as text('SELECT 1')`.
A correct fix wraps the query in `text()` (and imports it), so the probe
actually executes and the endpoint reports Postgres's real status instead
of failing before it can check anything.

**Scope reasoning ("Is this right for me?"):**
- Single, well-isolated bug in one function (`health_check`) in one file.
- Repro steps in the issue matched what I observed locally without any
  extra investigation — no hidden scope.
- Fix is a one-line change (wrap the string in `text()`) plus an import,
  so it's realistic to complete alongside the setup work for a first
  large-codebase contribution.
- No ambiguity about "done": the endpoint should return 200 with
  `postgres: "healthy"` when Postgres is actually reachable, and there's
  an existing pattern (SQLAlchemy 2.x's `text()`) to follow rather than a
  design decision to make.
- Related bug #155 (`redis_host` missing from `Settings`) lives in the
  same function but is a separate issue/separate root cause, so I left it
  for a future pick rather than scope-creeping this one.

**Branch name:** fix/154-health-check-raw-sql

**Setup confirmation:** [x] App runs locally at localhost:5173

**Cohort ledger:** [ ] Issue added to cohort ledger
