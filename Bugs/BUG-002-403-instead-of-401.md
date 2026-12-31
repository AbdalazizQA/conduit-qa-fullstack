# BUG-002: Invalid authorization header returns 403 Forbidden instead of 401 Unauthorized

| Field | Value |
| --- | --- |
| Severity | Low |
| Area | Authentication |
| Endpoints | `GET /api/user`, `PUT /api/user` (likely every protected endpoint) |
| Environment | Local, Docker Compose (FastAPI RealWorld app + PostgreSQL 11.5) |
| Found by | Exploratory session 01 |

## Summary

When a request to a protected endpoint carries a token in the wrong format, the API returns `403 Forbidden`. The correct status is `401 Unauthorized`, because the server has not identified the user yet. `403` should mean "I know who you are, but you are not allowed".

## Steps to Reproduce

1. Log in with `POST /api/users/login` and copy the token from the response.
2. Send `GET /api/user` with the token only, without the `Token` prefix:
   ```
   Authorization: eyJ0eXAiOiJKV1Qi...
   ```

## Expected

`401 Unauthorized`

## Actual

`403 Forbidden`

```json
{"errors": ["unsupported authorization type"]}
```

The same result appears on `PUT /api/user`.

## Why It Matters

- Client apps use `401` to know they must send the user to the login screen. With `403`, a client may show "access denied" instead and never ask the user to log in again.
- It mixes up two different cases: an unidentified user (`401`) and an identified user without permission (`403`). The app uses `403` correctly for the second case, for example when a user tries to delete another user's article.

## Notes

- Only the bare-token case was tested. A request with no `Authorization` header at all, and one with an expired token, should be checked too.
- The `403` response is also missing from the Swagger docs (see BUG-003).

## Suggested Fix

Return `401 Unauthorized` with a `WWW-Authenticate` header when the authorization header is missing, malformed or invalid. Keep `403` for authenticated users who lack permission.
