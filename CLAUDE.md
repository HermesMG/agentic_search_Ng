# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A FastAPI web app that runs a multi-step reflective research agent workflow. Given a research topic, it: (1) plans a sequence of steps via an LLM planner, (2) executes each step by dispatching to one of three agents (research, writer, editor), and (3) stores task state in Postgres. The final output is a structured Markdown report with inline citations.

## Build & run

Requires Docker and a `.env` file in the project root:

```
OPENAI_API_KEY=your-key
TAVILY_API_KEY=your-key
```

```bash
# Build
docker build -t fastapi-postgres-service .

# Run (Postgres + API in one container)
docker run --rm -it -p 8000:8000 -p 5432:5432 --name fpsvc --env-file .env fastapi-postgres-service
```

App: http://localhost:8000  
API docs: http://localhost:8000/docs

**Hot reload during development** (mount local code):

```bash
docker run --rm -it -p 8000:8000 -p 5432:5432 -v "$PWD":/app --name fpsvc fastapi-postgres-service \
  bash -lc "pg_ctlcluster \$(psql -V | awk '{print \$3}' | cut -d. -f1) main start && uvicorn main:app --host 0.0.0.0 --port 8000 --reload"
```

### Running locally without Docker (Windows/SQLite)

No Postgres or Docker required — point `DATABASE_URL` at a local SQLite file. Still needs `OPENAI_API_KEY` and `TAVILY_API_KEY` in `.env`.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:DATABASE_URL='sqlite:///./app_dev.db'; $env:PYTHONUTF8='1'
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

`PYTHONUTF8=1` is required on Windows: the agents `print()` emoji (e.g. `🔍`), and the default cp1252 console encoding raises `UnicodeEncodeError` that aborts the workflow. The SQLite engine sets `check_same_thread=False` (main.py) because the agent workflow runs in a background thread — this is a no-op for Postgres.

## API

```bash
# Start a research task
curl -X POST http://localhost:8000/generate_report \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Large Language Models for scientific discovery"}'
# -> {"task_id": "UUID..."}

# Poll live step progress (in-memory)
curl http://localhost:8000/task_progress/<TASK_ID>

# Final status + report (from DB)
curl http://localhost:8000/task_status/<TASK_ID>
```

## Architecture

```
main.py                   # FastAPI app, DB models, task orchestration
src/
  planning_agent.py       # planner_agent() + executor_agent_step()
  agents.py               # research_agent, writer_agent, editor_agent
  research_tools.py       # tavily_search_tool, arxiv_search_tool, wikipedia_search_tool
```

### Request lifecycle

1. `POST /generate_report` → `planner_agent()` calls `openai:o4-mini` to generate up to 7 step titles, returned as a Python list of strings.
2. A background thread runs `run_agent_workflow()`, which iterates the steps and calls `executor_agent_step()` for each.
3. `executor_agent_step()` routes by keyword in the step title (`"research"` → `research_agent`, `"draft"/"write"` → `writer_agent`, `"revise"/"edit"/"feedback"` → `editor_agent`). Unrecognised step titles raise `ValueError`.
4. In-progress state is stored in `task_progress` (in-memory dict). Final results are persisted to the `tasks` table in Postgres.
5. `GET /task_progress/{task_id}` reads the in-memory dict; `GET /task_status/{task_id}` reads from DB.

### Agent models (via `aisuite`)

All agents use `aisuite.Client` with the `openai:` provider prefix:
- **planner**: `openai:o4-mini`
- **research / writer / editor**: `openai:gpt-4.1-mini`

The planner enforces a contract: step 1 is always Tavily web search, step 2 is always arXiv lookup, and the last step always generates the final Markdown report.

### Research tools

- `tavily_search_tool` — web search via Tavily API (`TAVILY_API_KEY` required; supports optional `DLAI_TAVILY_BASE_URL` override)
- `arxiv_search_tool` — fetches arXiv XML, then downloads and extracts PDF text (first 6 pages, up to 5000 chars) using PyMuPDF → pdfminer.six fallback
- `wikipedia_search_tool` — wraps the `wikipedia` Python package

Tools are passed as `aisuite` tool definitions directly to `research_agent`; writer and editor agents do not use tools.

### DB schema

Single `tasks` table: `id` (UUID string PK), `prompt`, `status` (`running`/`done`/`error`), `created_at`, `updated_at`, `result` (JSON blob containing `html_report` and `history`).

`Base.metadata.drop_all()` runs unconditionally on every startup (main.py:50) — the DB is wiped each time the container starts. There is no guard env var; the README suggests adding a `RESET_DB_ON_STARTUP` check, but it is not implemented.

### History row shape

`run_agent_workflow` appends rows to `execution_history` as `[step_title, agent_name, output]` (main.py:156). Both consumers rely on this order: `format_history` (main.py:129) reads it as `(title, desc, output)`, and the context builder in `executor_agent_step` (planning_agent.py:147) reads it as `(desc, agent, output)` and keys off the `agent` name. Keep the middle element as the agent name when modifying this.
