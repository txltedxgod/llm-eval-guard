# llm-eval-guard

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/llm-eval-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/llm-eval-guard/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

LLM evaluation, safety guardrail, and prompt security gateway. Provides deterministic hallucination & groundedness evaluation, prompt injection defense, multi-vector adversarial obfuscation decoding, and Luhn-validated PII/secret redaction.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `4` documented route(s) including `POST /api/v1/guard`.

---

## Architecture

```mermaid
flowchart LR
 CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
 API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
CONTRIBUTING.md
Dockerfile
Makefile
SECURITY.md
assets/ (demo.gif, demo.mp4)
docker-compose.yml
eval_guard/ (__init__.py, api.py, guard.py, hallucination.py...)
guardrails/ (obfuscation.py)
pyproject.toml
requirements.txt
src/ (api, core, main.py, schemas...)
tests/ (__init__.py, conftest.py, test_guard.py, test_hallucination.py...)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn eval_guard.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `POST /api/v1/guard`
- `GET /health`
- `POST /inspect`
- `POST /groundedness`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
