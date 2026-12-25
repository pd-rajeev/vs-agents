# Python Code Template

## Purpose

Defines reusable architecture and coding conventions for Python services and backend applications. Always match syntax to the repository's configured Python version.

## 1. Recommended Project Layout

```text
app/
├── main.py              # FastAPI / Flask app entry point
├── core/
│   ├── config.py        # Environment-backed settings
│   └── logging.py       # Structured logging setup
├── api/
│   └── v1/
│       └── routes/      # HTTP route handlers / blueprints
├── models/              # ORM / database models
├── schemas/             # Pydantic / request-response schemas
├── services/            # Business logic layer
├── repositories/        # Database queries / persistence layer
└── db/
    └── session.py       # Engine / session lifecycle
tests/
├── conftest.py
└── test_health.py
.env.example
pyproject.toml
```

## 2. Type Hints & Version Compatibility

- **Python 3.10+**: `dict[str, str]`, `int | None`, `list[User]`
- **Python 3.9 and earlier**: `from typing import Dict, List, Optional`

## 3. Configuration Pattern

```python
import os
from dataclasses import dataclass


@dataclass(frozen=True)
class Settings:
    app_name: str = os.getenv("APP_NAME", "service")
    environment: str = os.getenv("APP_ENV", "development")
    database_url: str = os.getenv("DATABASE_URL", "sqlite:///./app.db")
    debug: bool = os.getenv("DEBUG", "false").lower() == "true"


settings = Settings()
```

For FastAPI projects using Pydantic v2, prefer `pydantic_settings.BaseSettings` when installed.

## 4. FastAPI Entry Point Pattern

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware


def create_app() -> FastAPI:
    app = FastAPI(title="Service API", version="1.0.0")

    allowed_origins = [
        origin.strip()
        for origin in os.getenv("CORS_ORIGINS", "http://localhost:3000").split(",")
        if origin.strip()
    ]
    app.add_middleware(
        CORSMiddleware,
        allow_origins=allowed_origins,
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )

    @app.get("/health", tags=["system"])
    def health_check() -> dict[str, str]:
        return {"status": "ok"}

    return app


app = create_app()
```

## 5. Exception Handling & Logging

- Log contextual errors using the standard `logging` module (never silently swallow exceptions).
- Never log passwords, API keys, JWTs, or PII.
- Map domain errors to explicit HTTP status codes (`400`, `401`, `403`, `404`, `409`, `422`, `500`) without exposing internal tracebacks.

## 6. Testing Pattern (`pytest`)

```python
from fastapi.testclient import TestClient
from app.main import app


def test_health_check() -> None:
    client = TestClient(app)
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

## 7. Verification Commands

```bash
python -m compileall app tests
pytest
```
