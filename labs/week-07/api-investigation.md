# Week 7 API investigation

Your name: Khawaja Abdul Moiz
Date: 30 November 2026
Atrium address and port: http://127.0.0.1:9090

Fill this in as you work. Give statuses and short response excerpts. Record
whether a request carried a session cookie, but never paste its full value
or a password.

## 1. Original profile request

- Signed-in account: Alice Nolan (`alice.nolan`)
- Page that made the request: `/profile`
- Method and full API path: `GET /api/profile/17`
- Was a session cookie present? (yes/no, value hidden): Yes; value hidden.
- First response status and content type: HTTP 200, `application/json`
- Returned ID, username and field names: 17, `alice.nolan`, displayName,
  email, department, role and bio.
- What did the request asked for: The API should return Alice's own profile.

## 2. Replayed and changed profile requests

| Request | Account whose session I used | First status | Returned ID and name, or error | Evidence reference |
|---|---|---|---|---|
| Repeat of the original path | Alice | 200 | ID 17, Alice Nolan | `/api/profile/17` |
| Path with one ID changed | Alice | 403 after repair | Bob's record denied | `/api/profile/18` |

- What I changed: Changed the path ID from 17 to 18.
- What stayed the same: Alice's signed-in session cookie remained present.
- Whose record the changed ID names, and how I checked: Before repair, ID 18
  is Bob Keane and was visible. After repair it is denied with 403. Source
  IDs came from the reset seed and the route evidence.
- What the comparison shows: Signed-in identity is not enough to authorize a
  different profile; the server must compare requested ID to current user.

## 3. Without sign-in

- How I made sure the window had no Atrium session: Used a fresh request agent
  or `curl` without the session cookie.
- `GET /api/profile/17`: first status and response body: 401,
  `{"error":"You need to sign in to use this part of Atrium."}`
- `GET /profile`: first status, redirect if any, and final page: 302 to
  `/login`, then login page.
- What this establishes about authentication: Protected routes reject a request
  when no valid Atrium session is present.
- What it does not establish about authorisation: A successful session alone
  does not establish that a user may read or change another user's record.

## 4. Administration page and API

| Account | Request path | First status | Relevant response text or JSON fields | Evidence reference |
|---|---|---|---|---|
| Alice | `/admin/users` | 403 | “Administrators only.” | Live HTTP check |
| Alice | `/api/admin/users` | 403 | `{"error":"Administrators only."}` | Live HTTP check |
| Morgan | `/admin/users` | 200 | Staff accounts table/page | Live HTTP check |
| Morgan | `/api/admin/users` | 200 | JSON staff account array | Live HTTP check |

- Which request did Morgan's page make after loading? The page itself was HTML;
  no separate API request was required by the current route.
- What role decision should the server make for each route? Alice must receive
  403 and Morgan must receive the page or JSON for both routes.
- Where did the observed decisions agree or differ? After repair, staff/admin
  decisions agree across page and API routes.

## 5. Security conclusions

**Profile request.** Alice, `GET /api/profile/17`, received 200 for her own
record. `GET /api/profile/18` received 403 after repair instead of another
record. The server should require authentication and permit a profile only
when requested ID equals the signed-in account ID.

**Administration request.** Alice is denied 403 at both administrator routes;
Morgan receives 200 at both. The server should use the administrator role,
not navigation presence or account ID.

**Directory comparison.** `/directory` already exposes ID links, name,
department, email and role to a signed-in colleague. Profile API also exposes
username and bio. That reduces the uniqueness of some impact: the API adds
fields but this lab did not prove unauthorized access because cross-account
access is now denied.

**Evidence still missing or uncertain.** A signed-in Bob check for
`/api/profile/18` and Morgan's own profile check would confirm the rule across
all accounts; existing tests cover Alice and the source rule is uniform.

**Assistant or self-review.** I checked that profile authorization was missing
before repair by source tracing and a live changed-ID request. The evidence
supports it. I also added an automated cross-account 403 test.

---

## Optional, if you had time

- `GET /api/profile/4242` as Alice: 404,
  `{"error":"There is no colleague with that id."}`
- Which guard does each API route call in `src/routes/api.js`?
  Profile calls `requireAuth`; administration calls `requireAdmin`.
- Which guard does the administration page call in `src/routes/admin.js`?
  `requireAdmin`.
- How does that source comparison explain, but not replace, your recorded
  responses? Source explains the intended guard chain; live responses confirm
  the browser/API behavior.
