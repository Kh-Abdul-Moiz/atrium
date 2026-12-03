# Week 5 cross-tool triage

Your name: Khawaja Abdul Moiz
Date: 29 November 2026
Atrium address and port: http://127.0.0.1:9090

Fill this in as you work. If a check could not be completed, record what stopped you and what evidence you used instead. Do not paste a full session cookie value.

## 1. Scan coverage and sources

- Static evidence: `npm run scan` reported three S1-style SQL shape matches:
  `src/db/reset.js`, `src/handlers/directory.js`, and
  `src/handlers/resources.js`.
- Runtime evidence: the Week 4 ZAP run plus direct and after-change browser/API
  checks in this copy.
- Signed-in account used for protected routes: `alice.nolan` for staff routes;
  `morgan.doyle` for administrator routes.
- Evidence that a protected route returned its page rather than `/login`:
  Alice received 200 from `/dashboard`, `/directory?q=Alice`, `/profile`;
  Morgan received 200 from `/admin/users` and `/api/admin/users`.
- Active scan target and how login and logout stayed outside it, if I used ZAP:
  ZAP targeted only `/directory?q=Alice` with `recurse=false`,
  `inScopeOnly=true`; login and logout were excluded.
- An entry my scan did not reproduce, and how I checked it instead: ZAP's
  `X-Powered-By: Express` alert was runtime-only; it was reproduced manually
  because direct response headers showed the same header.

## 2. The queue

For each entry, use **supported**, **ruled out**, or **needs review**. Keep overlap separate from status. Name a file and line, or a request and response, in the evidence column. If evidence is missing, say what check would settle it.

| ID | Status | Evidence or missing check | Overlap with another ID? | Investigate now, later, or close? |
|---|---|---|---|---|
| S1 | supported | `src/handlers/directory.js:8-12` concatenated SQL became parameterized; before result with `' OR 1=1 -- ` returned all users, after it returned no rows. | Z4 if overlap means user-controlled input | now, verify remains |
| S2 | ruled out as user input | `src/db/reset.js:12-13` joins fixed SQL text and binds user-like seed values separately with `?`. | No direct ZAP overlap | close |
| S3 | needs review | `src/handlers/resources.js:1-5` has fixed SQL text plus `?`; runtime route behavior not a single SQL review. | No | later |
| Z1 | supported | ZAP Low/Medium alert: `GET /directory?q=Alice` returned `X-Powered-By: Express`. | Z2-Z5 are separate headers/forms | investigate now |
| Z2 | needs review | ZAP missing anti-clickjacking/CSP evidence on `/directory?q=Alice`; direct headers lacked X-Frame-Options/CSP. | Z3 | later |
| Z3 | needs review | ZAP CSP Header Not Set at `/directory?q=Alice`; direct 200 response headers can confirm. | Z2 | later |
| Z4 | supported | ZAP or manual input reflected in search; confirmed comparison behavior and the source's parameter fix. | S1 | now |
| Z5 | needs review | ZAP identified absence of an anti-CSRF token on the logout form; no direct logout-CSRF exploit was tested. | None | later |

## 3. First three matters to investigate

Rank the matters. Combine entries only when they concern one underlying path. For each, record the relevant account, route or file, possible consequence, uncertainty and next check.

1. **First:**
   - Queue ID or IDs: S1 and Z4
   - Account and place: Alice, `/directory?q=...` and `src/handlers/directory.js`
   - Why first: Runtime evidence established that a comparison input changed the result set before the repair.
   - Next check: Retain automated name, department, no-match and payload tests.
2. **Second:**
   - Queue ID or IDs: Z2 and Z3
   - Account and place: signed-in `/directory?q=Alice`
   - Why second: Headers and browser-facing framing/CSP behavior were observed directly and may affect browser risk.
   - Next check: Decide and test a single CSP/frame policy in a public HTTPS configuration.
3. **Third:**
   - Queue ID or IDs: Z5
   - Account and place: Alice, `POST /logout`
   - Why third: ZAP reported a missing anti-CSRF token, but only a payload hot spot was demonstrated, not a forgery.
   - Next check: Attempt a same-site cross-origin logout reproduction in an authorized test browser.

## 4. One exclusion or combination

- Entry ID: S2
- Close, exclude from active work, or combine with another entry?
  Close for the directory-search investigation and keep as a distinct reset
  implementation.
- Evidence for this decision: `src/db/reset.js:12-13` uses fixed SQL text and
  `?` placeholders for values.
- What change would make me reopen it: A later edit that introduces
  request-controlled reset text or removes the placeholders.

## 5. One static and runtime comparison

- Semgrep entry and ZAP entry: S1/static SQL joining versus Z4/potential
  directory input alert.
- What the code observation shows: Before repair,
  `src/handlers/directory.js:8-12` built SQL by concatenating `q`.
- What the request and response show: Before repair, `' OR 1=1 -- ` made the
  directory display all three seeded users.
- Do they concern the same underlying matter? Why? Yes; both concern the
  directory search value reaching database logic, while ZAP's generic entry
  alone did not prove SQL behavior.
- One claim they do not yet prove: They do not prove data extraction or impact
  outside this reset lab route.

## 6. One finding for a colleague

Write a short paragraph. Include what and where, the account and condition, possible impact, evidence references and a repair direction. Keep untested impact conditional.

**Finding:** As a signed-in Alice in the reset Atrium lab, the directory
search formerly changed its SQL behavior for `q=' OR 1=1 -- ` and returned
all seeded colleagues. The search now uses bound parameters in
`src/handlers/directory.js:8-12`, and the payload comparison returns no rows.
This limits impact to observable directory behavior until broader data access
is tested.

**Evidence references:** `src/handlers/directory.js:8-12`; the Week 4 original
payload run; post-change HTTP 200 ordinary and payload checks; `npm test`
(27 passing).

---

## Optional, if you had time

What does `src/config/session.js` show about the session that the Z5 response cannot? What does the response confirm that source inspection alone cannot?

`src/config/session.js` shows the signing source/fallback, HttpOnly,
SameSite and Secure settings; Z5's logout response alone cannot prove those
settings. The fresh login response confirms that the browser actually receives
a `connect.sid` cookie with the configured attributes; source alone cannot
prove that a live Express response used that configuration.
