# AGENTS.md

## Project

Edge–fog–cloud vehicle health monitoring. ESP32 captures signals; the fog node builds health
vectors and makes all safety and actuation decisions locally, with or without the cloud; the cloud
AI layer (RUL, failure probability, recommendations) is advisory only; backend and dashboard store
and display. Do not move decision authority out of the fog layer.

## Setup

```bash
(cd Code/backend  && pip install -r requirements.txt)   # plus .env from .env.example
(cd Code/frontend && npm install)                        # plus .env from .env.example
(cd Code/ai_model && pip install -r requirements.txt)   # plus .env with GROQ_API_KEY, API URLs
```

Full steps and how to get Firebase/MongoDB values: `Docs/STEPS_TO_EXECUTE_THE_PROJECT.md`.

## Commands

```bash
# backend (Code/backend)
uvicorn app.main:app --reload

# frontend (Code/frontend)
npm run dev        # vite dev --port 3000
npm run lint       # eslint (TanStack config)
npm run build      # vite build
npm run check      # prettier --write . && eslint --fix

# cloud AI (Code/ai_model)
python main.py                       # polling service
python scripts/test_everything.py    # synthetic data -> train -> /health and /analyze
python -m unittest discover -s tests
```

`npm run test` runs vitest, but there are no frontend test files yet.

## Layout

- `Code/hardware_esp32/` – ESP32 sketch (`esp_32_car_node/`), sensor dataset zip.
- `Code/fog module/` – fog node (`fog_node.py`, `FogNode.kt`) and the Android app (Gradle).
- `Code/ai_model/` – `main.py` poller, `cloud_ai/` (RUL, failure model, recommendation, explanation), trained `.pkl` models, `tests/`, `scripts/`.
- `Code/backend/app/` – FastAPI app: `api/` routes, `models/`, `repositories/` (MongoDB via motor), `services/`, `core/` (config, Firebase auth).
- `Code/backend/tests/` – pytest-asyncio API test, sample edge and AI payloads, curl commands.
- `Code/frontend/src/` – TanStack Start + React 19, `routes/`, `components/` (shadcn in `ui/`), `lib/api`, `context/`.
- `Docs/` – architecture, DFDs, planning-stage deliverables, tech stack.

## Conventions

- Backend: FastAPI, pydantic models, async MongoDB repositories, settings from `.env` via pydantic-settings.
- AI layer: pinned versions in `Code/ai_model/requirements.txt`; tests are `unittest.TestCase` classes; Groq is optional with a rule-based fallback, so tests run offline.
- Frontend: TypeScript, Prettier (`semi: false`, `singleQuote: true`, `trailingComma: "all"`), TanStack ESLint config, npm with `package-lock.json`.
- Do not add dependencies without an issue.

## Rules / don't

- Never commit `.env`, Firebase service-account JSON (`firebase_credentials.json`) or any secret.
- Do not change fog safety thresholds or actuation logic without an agreed issue.
- Do not retrain or replace the `.pkl` models, `cloud_health_history.csv` or the sensor dataset
  without an agreed issue.
- Do not edit `Docs/` deliverables (PDFs, diagrams, data dictionary, slides) without an agreed issue.
- Keep inter-layer payload fields compatible (see `Code/backend/tests/*.json`).
- Do not hand-edit `Code/frontend/src/routeTree.gen.ts` (generated) or build output.

## Before you finish

```bash
(cd Code/frontend && npm run lint && npm run build)            # if frontend changed
(cd Code/ai_model && python scripts/test_everything.py && python -m unittest discover -s tests)   # if AI layer changed
```

Backend tests need a live MongoDB; if you cannot run them, say so in the PR and describe the
manual check you did (for example the curl commands in `Code/backend/tests/testing_curl_commands.md`).
