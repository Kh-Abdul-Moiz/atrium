# Week 10 access control review

Your name: Khawaja Abdul Moiz
Date: 2 December 2026

Keep the account, method, path, status and identifying response details together.
Do not copy passwords or a whole profile response into this record. If a result
surprises you, record what you actually saw before trying to explain it.

## 1. The rule for one profile

- Principal: A signed-in Atrium account.
- Action: Read a profile record.
- Resource: `/api/profile/:id`.
- Context: The requested ID and `req.currentUser.id`.
- Rule: A signed-in account may receive profile JSON only when the requested
  record ID equals the account's own ID.

## 2. Profile requests before the change

| Signed-in account | Method and path | Status | Identifying response details |
|---|---|---|---|
| Alice, own record | GET `/api/profile/17` | 200 | Alice Nolan, ID 17 |
| Alice, other record | GET `/api/profile/18` | 200 before repair; 403 after | Bob name visible before repair |
| Bob, own record | GET `/api/profile/18` | 200 in repaired rule | Bob's own record |

Before repair, Alice could read an ID that was not hers. The repaired rule
correctly distinguishes own, other and unauthenticated requests.

## 3. Route and decision point

- Route declaration, file and line: `src/routes/api.js:10-11`.
- Signed-in identity: `requireAuth` reads the session then DB and sets
  `req.currentUser`, `src/middleware/auth.js:24-38`.
- Requested ID: `req.params.id`, `src/handlers/api.js`.
- Record lookup: `PROFILE_QUERY` with `WHERE id = ?`.
- Rule enforcement: New ID-equality check in `profileJson`.
- Code and evidence agree: Before repair no ID-equality check allowed Alice
  to receive Bob's JSON; after repair the same request receives 403.

## 4. The administrator operation

My rule for listing staff accounts:

| Signed-in account | Method and path | Status | Was account data returned? |
|---|---|---|---|
-| Alice | GET /admin/users | 403 | No |
-| Alice | GET /api/admin/users | 403 | No |
-| Morgan | GET /admin/users | 200 | Yes |
-| Morgan | GET /api/admin/users | 200 | Yes |

- Route lines that explain the difference: Admin page uses `requireAdmin`,
  `src/routes/admin.js:6`; admin API now uses `requireAdmin`,
  `src/routes/api.js:11`.
- Why the navigation link does not settle this: The link may hide an action,
  but the server route guard is the authorization decision.

## 5. Profile repair

- File and lines changed: `src/handlers/api.js:7-16`, `src/handlers/profile.js`,
  `src/routes/api.js:10-11`.
- Decision: Compare `Number(req.params.id)` with `req.currentUser.id`;
  missing ID remains 404, mismatched existing ID 403.
- Why the check is on the route: The API route is where the requested record
  ID is available and before JSON is sent.

| Signed-in account | Method and path | Status after change | Relevant response |
|---|---|---|---|
| Alice, own record | GET `/api/profile/17` | 200 | Alice JSON |
| Alice, other record | GET `/api/profile/18` | 403 | Own-profile error |
| Bob, own record | GET `/api/profile/18` | 200 | Bob JSON |
| No account | GET `/api/profile/17` | 401 | Sign-in JSON error |

- Does Alice's /profile page still show her details? Yes, HTTP 200.
- Result of npm test: 27/27 passing.
- Does the suite cover the denied case? Yes,
  `tests/functional/profile-api.test.js` has a 403 assertion for Alice/ID 18.
- Claim reaches: Own-profile API authorization for the reset three-user lab
  route. It does not prove every future route or object.

## Optional: the profile form

- Which value chooses the row: The posted `userId` was removed from the
  decision; `req.currentUser.id` now chooses the row.
- Test: Alice submitted `userId=18` with changed Alice email.
- Observation: 302, Alice profile page showed the controlled Alice email.
- Reset afterwards: Yes, lab database reset in follow-up checks.
