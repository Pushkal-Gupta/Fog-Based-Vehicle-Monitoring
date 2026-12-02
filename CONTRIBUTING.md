# Contributing

This is an edge–fog–cloud vehicle monitoring system: an ESP32 node captures sensor signals, a fog
node makes safety decisions locally, a cloud AI layer estimates remaining useful life and
recommends maintenance, and a backend and web dashboard store and display the results. It is
academic research code, so some parts are open to change and some are not.

## What is welcome

- Bug fixes in any layer: `Code/backend`, `Code/frontend`, `Code/ai_model`, `Code/fog module`,
  `Code/hardware_esp32`.
- Tests. The backend and AI layer have a few; the frontend has none yet.
- Setup and documentation fixes, especially in `Docs/STEPS_TO_EXECUTE_THE_PROJECT.md` and the
  per-layer READMEs.
- Reproductions: running the stack on another machine or OS and reporting what broke.

## Discuss in an issue first

Open an issue and wait for agreement before you change any of these:

- **Safety and decision logic** in the fog module (thresholds, actuation rules, operating modes).
  The fog node is the only layer allowed to make safety decisions; the backend, cloud AI and
  dashboard are advisory or read-only, and changes must keep it that way.
- **Trained models and data**: the `.pkl` models and `cloud_health_history.csv` in
  `Code/ai_model`, and `car_sensor_dataset_60000.zip` in `Code/hardware_esp32`. Retraining changes
  every RUL and failure estimate the system reports.
- **Reported results, planning and design documents** in `Docs/` (plans, diagrams, data
  dictionary, slides).
- **API contracts** between layers: the payload fields sent from edge to backend and from the AI
  layer to backend (examples in `Code/backend/tests/*.json`), and the backend routes the frontend
  calls.
- Large refactors.

## Setup

Full instructions, including how to obtain Firebase and MongoDB credentials, are in
[`Docs/STEPS_TO_EXECUTE_THE_PROJECT.md`](Docs/STEPS_TO_EXECUTE_THE_PROJECT.md). In short, each
layer in its own terminal, starting from the repository root:

```bash
# backend (needs a .env copied from .env.example and filled in)
cd Code/backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload

# frontend (needs a .env copied from .env.example and filled in)
cd Code/frontend
npm install
npm run dev

# cloud AI layer (needs a .env with GROQ_API_KEY and the API URLs)
cd Code/ai_model
pip install -r requirements.txt
python main.py
```

Never commit a `.env` file, Firebase service-account JSON, or any other credential.

## Running the checks

Again from the repository root, one layer at a time:

```bash
# frontend
cd Code/frontend
npm run lint
npm run build

# cloud AI layer: synthetic data, training and API inference in a temporary directory
cd Code/ai_model
python scripts/test_everything.py
python -m unittest discover -s tests
```

The AI-layer checks do not need network access; without `GROQ_API_KEY` set, recommendations use
the rule-based fallback. `Code/backend/tests/intelligence_api_test.py` is a pytest-asyncio test
that starts the real app, so it needs a working MongoDB in `.env` and the `asgi-lifespan` package,
which is not in `requirements.txt`. `Code/backend/tests/testing_curl_commands.md` has `curl`
commands for checking a running backend by hand. The fog module, Android app and ESP32 sketch have
no automated tests; describe how you checked a change to them in the PR.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the PR small and focused on one layer where possible.
3. Run the checks for the layer you changed.
4. In the PR description, say what changed, how you checked it, and link the issue.

Rules specific to this repository:

- Frontend code follows the Prettier config (no semicolons, single quotes, trailing commas) and
  the TanStack ESLint config. `npm run check` applies both.
- Do not hand-edit `Code/frontend/src/routeTree.gen.ts`; the TanStack Router plugin generates it.
- Use `npm`; `package-lock.json` is the committed lockfile.
- Do not commit build output, virtual environments or `__pycache__`.

## Reporting bugs

Open an issue with:

- which layer is affected, your OS, and your Python or Node version;
- the exact command you ran;
- the full output, traceback or browser console error;
- for API problems, the request payload (with any credentials removed) and the response.

## License

By contributing, you agree that your contributions will be licensed under the same license as
this project (see [LICENSE](LICENSE)).
