# llm-eval-guard

[English](README.md) · [Українська](README.uk.md)

Сервіс оцінки та захисту LLM-пайплайнів на **FastAPI**: виявляє обфусковані prompt injection (Base64, hex, ROT13, zero-width unicode, leetspeak), маскує PII/секрети (з перевіркою Luhn) та перевіряє фактичну обґрунтованість відповідей (`groundedness`).

---

## Архітектура та ендпоїнти

- **`src/main.py`**: Основний FastAPI-сервер (`/health`, `POST /api/v1/guard/inspect`, `POST /api/v1/guard/groundedness`).
- **`eval_guard/guard.py`**, **`eval_guard/hallucination.py`**: Детектор ін’єкцій, редактор PII та перевірка тверджень за контекстом.

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn src.main:app --host 0.0.0.0 --port 8000
```

### Docker

```bash
docker build -t llm-eval-guard .
docker run --rm -p 8000:8000 llm-eval-guard
```

## Тестування та лінтинг

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
