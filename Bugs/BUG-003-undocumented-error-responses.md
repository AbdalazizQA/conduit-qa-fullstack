# BUG-003: Error responses 400 and 403 are not documented in Swagger

| Field | Value |
| --- | --- |
| Severity | Low |
| Type | Documentation |
| Area | API documentation (`/docs`) |
| Environment | Local, Docker Compose (FastAPI RealWorld app + PostgreSQL 11.5) |
| Found by | Exploratory session 01 |

## Summary

The Swagger docs list only the success response and `422 Validation Error` for each endpoint. In practice the API also returns `400 Bad Request` and `403 Forbidden`. Swagger marks these as "Undocumented" whenever they occur.

## Evidence

Every response below was observed during testing and shown as "Undocumented" in Swagger:

| Endpoint | Status | Error message | Trigger |
| --- | --- | --- | --- |
| `POST /api/users` | 400 | "user with this username already exists" | Username already taken |
| `PUT /api/user` | 400 | "user with this email already exists" | Email of another user |
| `POST /api/users/login` | 400 | "incorrect email or password" | Wrong credentials |
| `GET /api/user` | 403 | "unsupported authorization type" | Token without `Token` prefix |
| `PUT /api/user` | 403 | "unsupported authorization type" | Token without `Token` prefix |
| `POST /api/articles` | 400 | "article already exists" | Title already used |
| `PUT /api/articles/{slug}` | 403 | "you are not an author of this article" | Non-author edits an article |
| `DELETE /api/articles/{slug}` | 403 | "you are not an author of this article" | Non-author deletes an article |
| `DELETE /api/articles/{slug}/comments/{id}` | 403 | "you are not an author of this article" | Non-author deletes a comment |

## Expected

Each endpoint lists every status code it can return, with an example error body.

## Actual

Only success codes and `422` are documented.

## Why It Matters

- Frontend and mobile developers build error handling from the docs. Missing codes lead to unhandled errors in the client.
- Testers cannot design negative test cases from the docs alone. Every case above had to be found by trial.
- Contract tests based on the OpenAPI spec will fail, or miss these cases.

## Suggested Fix

Declare the extra responses on each route through FastAPI's `responses` parameter, for example `responses={400: {...}, 403: {...}}`. The OpenAPI schema and Swagger UI will then show them.
