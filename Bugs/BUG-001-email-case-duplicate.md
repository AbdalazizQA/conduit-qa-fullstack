# BUG-001: Email uniqueness and login are case-sensitive, allowing multiple accounts for the same mailbox

| Field | Value |
| --- | --- |
| Severity | Medium–High |
| Area | Users / Authentication |
| Endpoints | `POST /api/users`, `PUT /api/user`, `POST /api/users/login` |
| Environment | Local, Docker Compose (FastAPI RealWorld app + PostgreSQL 11.5) |
| Found by | Exploratory testing of email validation |

## Summary

The app checks email uniqueness with a case-sensitive comparison. As a result, `abdalaziz@test.com`, `ABDALAZIZ@test.com` and `Abdalaziz@test.com` are treated as three different emails. In practice they are the same mailbox. Both registration and profile update accept these duplicates, and login only works with the exact letter case that was stored.

## Steps to Reproduce

**Precondition:** User `abdalaziz` exists with email `abdalaziz@test.com` and password `Test12345`.

### A. Registration allows a duplicate

1. Send `POST /api/users`:
   ```json
   {"user": {"username": "newuser1", "email": "Abdalaziz@test.com", "password": "Test12345"}}
   ```

**Expected:** `400`, email already taken.
**Actual:** `201`, account created.

### B. Profile update allows a duplicate

1. Log in as a second user (`string`).
2. Send `PUT /api/user`:
   ```json
   {"user": {"email": "ABDALAZIZ@TEST.COM"}}
   ```

**Expected:** `400`, email already taken.
**Actual:** `200`, email saved as `ABDALAZIZ@test.com`.

### C. Login is case-sensitive

1. Send `POST /api/users/login` with the original user's correct password but a capital first letter:
   ```json
   {"user": {"email": "Abdalaziz@test.com", "password": "Test12345"}}
   ```

**Expected:** `200`, logged in as `abdalaziz`.
**Actual:** `400`, `"incorrect email or password"`.

2. Send `POST /api/users/login` with `ABDALAZIZ@TEST.COM` / `string`.

**Actual:** `200`, logged in as `string`, a different account from the one owned by `abdalaziz@test.com`.

## Evidence (Database)

```sql
SELECT id, username, email FROM users;
```

| id | username | email |
| --- | --- | --- |
| 1 | abdalaziz | abdalaziz@test.com |
| 2 | string | ABDALAZIZ@test.com |
| 4 | newuser1 | Abdalaziz@test.com |

Three accounts now point to the same mailbox.

## Additional Observations

- An exact duplicate (`abdalaziz@test.com`) is correctly rejected with `400`. Only case variants get through.
- Normalization is inconsistent: the domain is lowercased (`TEST.COM` → `test.com`), but the local part is not.
- Leading and trailing spaces are trimmed correctly.
- The `400` responses are not documented in Swagger (shown as "Undocumented").

## Impact

- **Account confusion:** one person can end up with several accounts, and features based on email (password reset, notifications) become unclear about which account to use.
- **Impersonation risk:** another user can take a case variant of someone's email.
- **Login failures:** a real user with the correct password is rejected if their keyboard capitalizes the first letter, which is common on mobile.

## Suggested Fix

- Normalize emails to lowercase before saving and before every lookup (registration, update, login).
- Add a unique index on `LOWER(email)` in the database, so duplicates are blocked even if the API check is bypassed.
- Clean up existing case-variant duplicates.