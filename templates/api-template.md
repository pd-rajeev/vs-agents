# REST API Design & Contract Template

## Purpose

Defines consistent REST API conventions shared between Python backends and React / Next.js / mobile frontends.

## 1. URL & Versioning Conventions

- Use plural, kebab-case nouns: `/api/v1/users`, `/api/v1/project-items`
- Use standard HTTP methods:
  - `GET` — read resource or list (safe, idempotent)
  - `POST` — create resource or trigger action
  - `PATCH` — partial update
  - `PUT` — full replacement (idempotent)
  - `DELETE` — remove resource
- Expose `GET /health` for liveness/readiness monitoring.

## 2. Standard Status Codes

| Code | Usage |
| :--- | :--- |
| `200 OK` | Successful `GET`, `PATCH`, `PUT`, or action |
| `201 Created` | Resource created via `POST` |
| `204 No Content` | Successful `DELETE` with no body |
| `400 Bad Request` | Malformed request or domain validation error |
| `401 Unauthorized` | Missing or invalid authentication credentials |
| `403 Forbidden` | Authenticated, but lacking permission |
| `404 Not Found` | Resource does not exist |
| `409 Conflict` | Duplicate unique key or state conflict |
| `422 Unprocessable Entity` | Schema validation failure |
| `429 Too Many Requests` | Rate limit exceeded |
| `500 Internal Server Error` | Unexpected server failure (no stack trace in body) |

## 3. Consistent Error Envelope

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "The requested item was not found.",
    "details": []
  }
}
```

## 4. Pagination Envelope

```json
{
  "items": [],
  "page": 1,
  "pageSize": 20,
  "total": 0
}
```

## 5. Authentication & CORS Rules

- Accept bearer tokens via `Authorization: Bearer <token>` or `HttpOnly; Secure; SameSite=Lax` cookies.
- Enforce authorization server-side on every protected endpoint.
- Configure `CORS_ORIGINS` explicitly via environment variables — never pair `allow_origins=["*"]` with `allow_credentials=True`.
- Never return password hashes, tokens (except on explicit auth endpoints), or internal secret values in API responses.
