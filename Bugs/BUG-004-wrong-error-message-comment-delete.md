# BUG-004: Deleting a comment returns a false error message about the article

| Field | Value |
| --- | --- |
| Severity | Low |
| Area | Comments / Authorization |
| Endpoint | `DELETE /api/articles/{slug}/comments/{id}` |
| Environment | Local, Docker Compose (FastAPI RealWorld app + PostgreSQL 11.5) |
| Found by | Exploratory session 01 |

## Summary

When the author of an article tries to delete a comment that another user wrote on that article, the API rejects the request with `403` and the message "you are not an author of this article". The message is false: the user **is** the author of the article. The request is rejected because he is not the author of the **comment**. The message looks copied from the article delete logic.

## Test Data

| Item | Value |
| --- | --- |
| Article | `my-updated-qa-article` (id 1), author `abdalaziz` (user id 1) |
| Comment | id 1, "Nice article! - from string", author `string` (user id 2) |
| Logged-in user | `abdalaziz`, verified with `GET /api/user` |

## Steps to Reproduce

1. As `string`, add a comment to `abdalaziz`'s article:
   `POST /api/articles/my-updated-qa-article/comments`
   ```json
   {"comment": {"body": "Nice article! - from string"}}
   ```
   Result: `201`, comment id `1`.
2. Log in as `abdalaziz` (the article author) and set the token in Authorize.
3. Confirm the logged-in user with `GET /api/user` → `"username": "abdalaziz"`.
4. Send `DELETE /api/articles/my-updated-qa-article/comments/1`.

## Expected

`403`, with a message that matches the real reason, for example:

```json
{"errors": ["you are not an author of this comment"]}
```

## Actual

`403`, with a message that is false for this user:

```json
{"errors": ["you are not an author of this article"]}
```

## Evidence (Database)

The comment was not deleted, so the permission check itself works:

```sql
SELECT * FROM commentaries;
```

| id | body | author_id | article_id |
| --- | --- | --- | --- |
| 1 | Nice article! - from string | 2 | 1 |

## Why It Matters

- The article author is told he is not the author of his own article, which is confusing and looks like a bigger permission problem than it is.
- Wrong error messages slow down debugging for developers and support teams, who trust the message to explain the failure.

## Notes

- Blocking the delete is correct according to the RealWorld spec, where only the comment author can delete a comment. Only the message is wrong.
- Whether article authors should be able to remove comments on their own articles (as on YouTube) is a product decision, not part of this bug.
- The `403` response is also missing from the Swagger docs (see BUG-003).

## Suggested Fix

Use a separate, comment-specific error message in the comment delete handler instead of reusing the article message.
