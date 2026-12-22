# AGENTS.md

Guidance for coding agents working in this repository.

## What this repo is

AI Trip Planner is a **teaching demo** of a multi-agent travel itinerary app. A user submits destination, duration, budget, and interests. Four LangGraph agents produce a written itinerary.

This is a learning/customization project, not a production travel marketplace. There are no accounts, bookings, maps, or saved trips.

## Source of truth

When docs disagree with code, **trust the code**.

| File | Role |
|---|---|
| `backend/main.py` | App, agents, tools, RAG, tracing, API |
| `frontend/index.html` | Only UI; served by the backend at `/` |
| `backend/data/local_guides.json` | Curated local experiences for RAG |
| `README.md` | Human setup guide; some commands are stale |
| `RAG.md` | RAG feature notes; city/experience counts are stale |
| `IMPLEMENTATION_SPEC.md` | Notes on parallel agents and tracing fixes |
| `API_INTEGRATION_SPEC.md` | **Proposal only.** Tools no longer return placeholder strings |
| `optional/airtable/` | Optional logging; not on the request path |
| `test scripts/synthetic_data_gen.py` | Synthetic `/plan-trip` traffic for evals |
| `tools/` | Developer helper scripts, unrelated to trip planning |

Known doc/code mismatches:

- README mentions `frontend` on port 3000, `test scripts/test_api.py`, and `docker-compose.yml`. None of those exist in this checkout. The UI is at `http://localhost:8000/`.
- `RAG.md` says 540+ experiences across 20 cities. The JSON file currently has **90 entries across 9 cities**: Prague, Bangkok, Dubai, Barcelona, Tokyo, Rome, Lisbon, Marrakech, New York.
- `API_INTEGRATION_SPEC.md` describes a future weather/places/booking API plan. Current tools use Tavily/SerpAPI when keys exist, otherwise an LLM fallback.

## Architecture

```
POST /plan-trip
    -> LangGraph
        START -> research_agent  \
        START -> budget_agent     } parallel
        START -> local_agent     /
              -> itinerary_agent -> END
```

Agents and tools in `backend/main.py`:

- **research_agent**: `essential_info`, `weather_brief`, `visa_brief`
- **budget_agent**: `budget_basics`, `attraction_prices`
- **local_agent**: `local_flavor`, `local_customs`, `hidden_gems`; optional RAG from `local_guides.json`
- **itinerary_agent**: synthesizes the three briefs into the final markdown itinerary

`day_plan`, `travel_time`, and `packing_list` are defined but **not bound to any agent**.

The itinerary agent currently truncates each specialist brief to 400 characters before synthesis.

Keep these implementation constraints unless the task is explicitly to change them:

- Research, budget, and local agents run in parallel; itinerary waits for all three.
- Compile the graph **without** a checkpointer. `MemorySaver` previously caused cross-request state bugs.
- Initialize Arize/OpenInference tracing **once at module import**, not inside `/plan-trip`. Per-request init duplicated traces.
- Tool helpers should keep the graceful-degradation pattern: search API if configured, otherwise LLM fallback, and never crash the request on a search failure.

## API contract

`POST /plan-trip`

Request fields:

- Required: `destination`, `duration`
- Optional: `budget`, `interests`, `travel_style`, `user_input`, `session_id`, `user_id`, `turn_index`

Response: `{ "result": "<itinerary markdown>", "tool_calls": [...] }`

The UI in `frontend/index.html` sends `destination`, `duration` (as `"N days"`), `budget` (`budget` | `moderate` | `luxury`), and `interests`. It renders `result` as markdown and ignores `tool_calls`.

Other routes:

- `GET /` serves `frontend/index.html`
- `GET /health` returns `{ "status": "healthy", "service": "ai-trip-planner" }`
- `GET /docs` is FastAPI’s OpenAPI UI

## Setup and run

Python 3.10+. One LLM key is required unless `TEST_MODE` is set.

```bash
cd backend
uv pip install -r requirements.txt   # or: pip install -r requirements.txt
# put keys in backend/.env  (never commit this file)
cd ..
./start.sh
```

Equivalent backend command:

```bash
cd backend && uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Then open:

- UI: http://localhost:8000/
- API docs: http://localhost:8000/docs

Deploy config lives in `render.yaml` (Render web service, root `backend`).

## Environment variables

Store secrets in `backend/.env`. Do not commit `.env` or print secret values.

| Variable | Required | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | one of the LLM keys | Chat model `gpt-3.5-turbo`; also needed for RAG embeddings |
| `OPENROUTER_API_KEY` | one of the LLM keys | Used when OpenAI key is absent |
| `OPENROUTER_MODEL` | no | Defaults to `openai/gpt-4o-mini` |
| `ENABLE_RAG` | no | Off by default. Set `1` to retrieve curated local guides |
| `OPENAI_EMBED_MODEL` | no | Defaults to `text-embedding-3-small` |
| `TAVILY_API_KEY` | no | Preferred live web search |
| `SERPAPI_API_KEY` | no | Fallback live web search |
| `ARIZE_SPACE_ID` / `ARIZE_API_KEY` | no | Optional tracing to Arize project `ai-trip-planner` |
| `TEST_MODE` | no | Fake LLM for tests; skips real model and embeddings |
| `AIRTABLE_API_KEY` / `AIRTABLE_BASE_ID` | no | Optional Airtable logger only |

RAG needs `ENABLE_RAG=1` and `OPENAI_API_KEY`. If embeddings fail, retrieval falls back to keyword matching.

## How to verify changes

There is no committed unit-test suite. After behavior changes:

1. Start the server.
2. `GET /health` should return healthy.
3. `POST /plan-trip` with a small payload, for example:

```json
{"destination":"Tokyo, Japan","duration":"5 days","budget":"moderate","interests":"food, culture"}
```

4. Confirm the UI at `/` still submits and renders an itinerary.
5. If RAG changed, test a covered city such as Prague or Tokyo with `ENABLE_RAG=1`.
6. Optional eval traffic:

```bash
python "test scripts/synthetic_data_gen.py" --base-url http://localhost:8000 --count 12
```

`synthetic_data_gen.py` still names some tools that the current agents do not expose. Treat its recommended/wrong tool lists as eval intent, not as the live tool inventory.

UI or layout changes need a browser check of the form, loading state, itinerary render, print button, and error state.

## Coding conventions

- Keep the demo easy to read. Most runtime logic belongs in `backend/main.py` unless a change clearly needs a new module.
- Preserve the `/plan-trip` request/response shape unless the task includes a coordinated UI change.
- New tools need a `@tool` function, an agent binding, and a fallback path that works without search keys.
- New cities go in `backend/data/local_guides.json` with `city`, `interests`, `description`, and `source`.
- Tracing wrappers (`using_prompt_template`, `using_attributes`, agent metadata) should stay intact when editing agents.
- Do not add secrets, `.env` contents, or live API keys to docs, tests, or commits.
- `optional/airtable/` is unused by the core app. Leave it alone unless the task is about that integration.

## Safe edit map

| If you are changing… | Also check… |
|---|---|
| Agent prompts or tool lists | `backend/main.py`, UI output, `/plan-trip` response |
| Request/response fields | `TripRequest` / `TripResponse` and `frontend/index.html` |
| RAG retrieval or guide data | `ENABLE_RAG`, `local_guides.json`, `RAG.md` if docs are in scope |
| Startup or ports | `start.sh`, `render.yaml`, README if docs are in scope |
| Tracing | Module-level Arize init; do not move it into the request handler |

## Out of scope unless asked

- Turning the demo into a booking product
- Implementing the unused `API_INTEGRATION_SPEC.md` vendors
- Wiring Airtable into `/plan-trip`
- Adding auth, persistence, or a separate frontend server
