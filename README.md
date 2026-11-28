# Human Performance OS — Multi-Agent API & Dashboard

A Python application combining a FastAPI service, a Streamlit dashboard, and lightweight agent-style analysis for performance and wellness metrics.

## Current architecture

- `main.py`: FastAPI API, authentication helpers, SQLite storage, optional Redis/FakeRedis support, scheduling hooks, and background processing.
- `agents.py`: AI-client wrapper and specialized analysis agents with a deterministic fallback when an AI provider is unavailable.
- `frontend.py`: Streamlit interface with account/session handling, charts, API calls, and image-based dashboard elements.
- `run_dev.sh`: local development helper.
- `requirements.txt`: Python dependencies.

The backend reads operational settings such as database path, Redis URL, token secret, token lifetime, and optional AI-provider key from environment variables.

## Local development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start the API:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Start the dashboard in another terminal:

```bash
streamlit run frontend.py
```

Provide required secrets through a private environment file or secret manager. Do not commit real values.

## Security and operational caveats

- The current code includes a development fallback signing secret and a non-production password-hashing approach. Replace these with a strong managed secret and a modern password-hashing library before deployment.
- Optional Redis/FakeRedis behavior is not a substitute for a production shared data store.
- AI fallback responses are not evidence of model availability or decision quality.
- Validate the API's authentication, authorization, CORS, rate limiting, and data isolation before handling personal information.
- This project produces heuristic/AI-generated guidance and is not a medical diagnostic system.

## Project status

The repository is a development implementation. Its multi-agent, data-retention, deployment, and security behavior should be tested and hardened before production use.

## License

No license file is currently present.
