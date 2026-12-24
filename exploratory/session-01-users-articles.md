# Exploratory Session 01: Users, Articles and Permissions

| Field | Value |
| --- | --- |
| Charter | Explore user management, article lifecycle and ownership rules to find validation and permission issues |
| Area | `/api/users`, `/api/user`, `/api/articles`, `/api/articles/{slug}/comments` |
| Test users | `abdalaziz` (id 1), `string` (id 2) |
| Method | Swagger UI requests, each result verified in PostgreSQL |
| Dates | 2026-12-20 to 2026-12-25 |

## Bugs

| ID | Title | Severity | Status |
| --- | --- | --- | --- |
| BUG-001 | Email uniqueness and login are case-sensitive, allowing multiple accounts for one mailbox | Medium–High | Reported (`bugs/BUG-001-email-case-duplicate.md`) |
| BUG-002 | Invalid or missing token returns `403 Forbidden` instead of `401 Unauthorized` | Low | To write |
| BUG-003 | Error responses (`400`, `403`) are not documented in Swagger on any endpoint | Low | To write |
| BUG-004 | When the article author tries to delete another user's comment, the error says "you are not an author of this article", which is false: he is the article author. The message should refer to the comment | Low | Confirmed (logged-in user verified as `abdalaziz` via `GET /api/user`), to write |

## Observations and Usability Issues

- **Editing a title changes the slug.** The old URL then returns `404`, so links shared before the edit stop working.
- **Article titles must be unique across the whole system.** A second user cannot publish an article with a title someone else already used. The error ("article already exists") does not explain why. Platforms like Medium add a unique suffix to the slug instead.
- **Rejected duplicate requests leave no partial data.** After two rejected duplicate-title requests, the `articles` table still holds one row.

## Verified Correct Behavior

| Check | Result |
| --- | --- |
| Invalid email formats (`abc`, `abc@`, `@test.com`, `""`) | `422` ✅ |
| Exact duplicate email | `400` ✅ |
| Leading/trailing spaces in email | Trimmed before saving ✅ |
| `image` field must be a valid URL | `422` for plain text ✅ |
| Partial update (`PUT /api/user` with only `email`) | `200`, only email changed ✅ |
| Non-author deletes an article | `403`, article still in DB ✅ |
| Non-author edits an article | `403`, title unchanged in DB ✅ |
| Any user can comment on any article | `201` ✅ |
| Article tags stored through junction table `articles_to_tags` | Correct rows created ✅ |
| `author` object in API response matches `author_id` in DB | ✅ |

## Open Questions (Next Sessions)

1. **Can the article author delete comments on his own article?** The app says no. The RealWorld spec allows only the comment author. Note as a product decision.
2. **Unicode in usernames:** user id 3 contains Arabic diacritics that are nearly invisible. Test whether two usernames that look identical can coexist (impersonation risk).
3. **Tag case:** does `QA` create a separate tag from `qa`?
4. **Follow / unfollow and favorites:** not explored yet.

## Notes for Testers

- **Auth header format:** `Authorization: Token <jwt>`. `Bearer` or a bare token returns `403 "unsupported authorization type"`.
- **JWT payload is readable** (Base64, not encrypted). It contains the username and expiry. Never put sensitive data in it.
- **Swagger's default request body is risky.** For `PUT /api/user` it includes `"password": "string"`, which would change the password if sent unedited.
- **Timestamps are stored in UTC** (`+00`). Amman is UTC+3.
- **Test data state matters.** Earlier steps changed a user's email and invalidated a later login test. Check the `users` table before each test and change one variable at a time.
- **Table names differ from API names:** comments are stored in `commentaries`.