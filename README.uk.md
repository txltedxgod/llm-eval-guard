# llm-eval-guard

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/llm-eval-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/llm-eval-guard/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Сервіс оцінки та захисту LLM-пайплайнів на **FastAPI**: виявляє обфусковані prompt injection (Base64, hex, ROT13, zero-width unicode, leetspeak), маскує PII/секрети (з перевіркою Luhn) та перевіряє фактичну обґрунтованість відповідей (`groundedness`).

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `4` маршрутів, зокрема `POST /api/v1/guard`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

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

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn eval_guard.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `POST /api/v1/guard`
- `GET /health`
- `POST /inspect`
- `POST /groundedness`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
