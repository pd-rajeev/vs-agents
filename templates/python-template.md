# Python Backend Syntax & Implementation Template

These are reusable syntax patterns, not files to copy blindly. Adapt names, database engine, sync/async strategy, and module layout to approved requirements. Mandatory framework: **FastAPI**.

## 1. FastAPI application

```python
from fastapi import FastAPI
from app.api.v1.router import api_router

app = FastAPI(title="Backend API", version="1.0.0")
app.include_router(api_router, prefix="/api/v1")

@app.get("/health", tags=["Health"])
async def health_check() -> dict[str, str]:
    return {"status": "ok"}
```

## 2. Pydantic schemas

```python
from pydantic import BaseModel, ConfigDict, EmailStr, Field

class UserCreate(BaseModel):
    name: str = Field(min_length=2, max_length=100)
    email: EmailStr
    password: str = Field(min_length=12, max_length=128)

class UserUpdate(BaseModel):
    name: str | None = Field(default=None, min_length=2, max_length=100)

class UserResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str
    email: EmailStr
```

Never expose password hashes or internal token fields in normal response schemas.

## 3. SQLAlchemy 2.x base and model

```python
from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass
```

```python
from sqlalchemy import String
from sqlalchemy.orm import Mapped, mapped_column
from app.db.base import Base

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100), nullable=False)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True, nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
```

## 4. Async database session example

Use this only when the selected database driver is async-compatible.

```python
from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from app.core.config import settings

engine = create_async_engine(settings.database_url, pool_pre_ping=True)
SessionLocal = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with SessionLocal() as session:
        yield session
```

For a synchronous driver, use `create_engine` and `sessionmaker` consistently instead.

## 5. Repository

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from app.models.user import User

class UserRepository:
    async def get_by_email(self, db: AsyncSession, email: str) -> User | None:
        return await db.scalar(select(User).where(User.email == email))

    async def create(self, db: AsyncSession, user: User) -> User:
        db.add(user)
        await db.commit()
        await db.refresh(user)
        return user
```

Use transaction boundaries deliberately. Never concatenate untrusted input into SQL.

## 6. Service

```python
class UserService:
    def __init__(self, repository: UserRepository) -> None:
        self.repository = repository

    async def find_user(self, db: AsyncSession, email: str) -> User:
        user = await self.repository.get_by_email(db, email)
        if user is None:
            raise UserNotFoundError()
        return user
```

Use real project imports and defined exception classes; do not leave illustrative undefined names in generated code.

## 7. API router

```python
from typing import Annotated
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from app.db.session import get_db

router = APIRouter(prefix="/users", tags=["Users"])

@router.get("/{user_id}")
async def get_user(
    user_id: int,
    db: Annotated[AsyncSession, Depends(get_db)],
):
    # Call the service layer and return a Pydantic response schema.
    ...
```

Keep business logic out of route handlers. Use explicit response models and status codes in final code.

## 8. Pydantic Settings

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    app_name: str = "Backend API"
    database_url: str
    jwt_secret_key: str
    jwt_algorithm: str = "HS256"
    access_token_minutes: int = 10
    refresh_token_days: int = 14

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )

settings = Settings()
```

Example `.env.example`:

```dotenv
APP_NAME=Backend API
DATABASE_URL=replace-with-database-url
JWT_SECRET_KEY=replace-with-long-random-secret
JWT_ALGORITHM=HS256
ACCESS_TOKEN_MINUTES=10
REFRESH_TOKEN_DAYS=14
```

Use a cryptographically random secret. Never commit real `.env` values.

## 9. Password hashing example

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()

def hash_password(password: str) -> str:
    return password_hash.hash(password)

def verify_password(password: str, hashed_password: str) -> bool:
    return password_hash.verify(password, hashed_password)
```

Use the project's installed, maintained password-hashing library.

## 10. JWT token creation primitive

```python
from datetime import datetime, timedelta, timezone
from uuid import uuid4
import jwt

def create_token(
    subject: str,
    token_type: str,
    expires_delta: timedelta,
    secret_key: str,
    algorithm: str,
    issuer: str,
    audience: str,
) -> str:
    now = datetime.now(timezone.utc)
    payload = {
        "sub": subject,
        "type": token_type,
        "jti": str(uuid4()),
        "iat": now,
        "exp": now + expires_delta,
        "iss": issuer,
        "aud": audience,
    }
    return jwt.encode(payload, secret_key, algorithm=algorithm)
```

Access and refresh tokens must have distinct types and lifetimes. Validate signature, fixed algorithm allowlist, expiry, issuer, audience, and token type. This primitive does not implement refresh rotation, revocation, reuse detection, or session persistence; implement those in the approved auth service.

## 11. Browser refresh-token cookie

```python
response.set_cookie(
    key="refresh_token",
    value=refresh_token,
    httponly=True,
    secure=True,       # True in HTTPS production.
    samesite="lax",    # Choose based on deployment and CSRF design.
    path="/auth",
    max_age=refresh_max_age_seconds,
)
```

Choose cookie attributes based on the real frontend/API deployment. Add CSRF protection for cookie-authenticated state-changing requests. A bearer token in an Authorization header can be visible in the browser Network panel; do not promise otherwise.

## 12. Exception model and handler

```python
class AppException(Exception):
    def __init__(self, message: str, code: str, status_code: int = 400):
        self.message = message
        self.code = code
        self.status_code = status_code
        super().__init__(message)
```

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(AppException)
    async def handle_app_exception(request: Request, exc: AppException):
        return JSONResponse(
            status_code=exc.status_code,
            content={"code": exc.code, "message": exc.message},
        )
```

Do not return stack traces, SQL, secrets, or internal exception details.

## 13. Logging

```python
import logging

logger = logging.getLogger(__name__)

def process_request() -> None:
    logger.info("Request processing started")
    try:
        # Perform application work.
        pass
    except Exception:
        logger.exception("Request processing failed")
        raise
```

Configure logging centrally. Never log passwords, access/refresh tokens, cookies, API keys, or sensitive payloads.

## 14. CORS

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://frontend.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE"],
    allow_headers=["Content-Type", "X-CSRF-Token"],
)
```

Replace the example origin with approved origins. Do not use wildcard origins with credentials. CORS is not authentication or authorization.

## 15. Pagination

```python
from fastapi import Query

@router.get("")
async def list_items(
    page: int = Query(default=1, ge=1),
    page_size: int = Query(default=20, ge=1, le=100),
):
    offset = (page - 1) * page_size
    # Use a bounded repository query with stable ordering and a count.
    ...
```

Do not load an unbounded table into memory for pagination.

## 16. Alembic commands

```bash
alembic init alembic
alembic revision --autogenerate -m "initial schema"
alembic upgrade head
alembic current
```

Configure Alembic metadata and database settings for the actual project. Review autogenerated migrations before applying them. Never run production migrations without explicit authorization.

## 17. Pytest health check

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health_endpoint() -> None:
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

Use isolated test databases and dependency overrides for database tests. Test authentication, permissions, token rotation/revocation, validation, and failure cases.

## 18. Run the application

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Development reload should not be exposed publicly. Default local URLs:
- Swagger: `http://127.0.0.1:8000/docs`
- OpenAPI: `http://127.0.0.1:8000/openapi.json`

## 19. Final implementation checklist
- Replace all illustrative ellipses and placeholders with working code.
- Ensure imports and dependencies are correct.
- Keep Pydantic schemas separate from ORM models.
- Scope and close database sessions correctly.
- Review migrations.
- Implement token rotation, revocation, and access/refresh token separation.
- Enforce authentication and object-level authorization.
- Configure cookies, CSRF, CORS, and security headers for the real deployment.
- Ensure exceptions and logs do not leak secrets.
- Run and report tests honestly.
- Ensure README commands and configuration match the generated application.
