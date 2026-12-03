# Week 6 evidence record

Your name: Khawaja Abdul Moiz
Date: 30 November 2026

Keep this file in `my-work/week-06-write-up.md`. Record what you observed,
including an unexpected result. Do not paste a password or full session cookie.

## 1. Evidence audit

| Item | Scanner claim, observed evidence, background or missing evidence? | Where I can find it |
|---|---|---|
| Static alert and rule | Semgrep rule `sql-built-by-joining-text`, MEDIUM confidence; shape only. | `scan-rules/sql.yaml` |
| Static code excerpt | Before repair: SQL text used `"%" + q + "%"` and concatenated text. | `src/handlers/directory.js:8-12` |
| Dynamic alert and risk label | ZAP: Server Leaks Information via X-Powered-By; Low, Medium. | ZAP Alerts for `/directory?q=Alice` |
| Dynamic request and response | Signed-in Alice GET returned 200 and `X-Powered-By: Express`. | Week 4 runtime record and live header check |
| Signed-in coverage check | Alice received 200 from dashboard/directory/profile; signed-out directory redirected 302. | Live `/directory` and `/profile` checks |
| Ordinary comparison | `q=Keane` 200 and Bob Keane only. | Week 4 runtime record |

What is the most important missing artefact for each alert?

- Static: The exact value and data flow were missing until source tracing and a live comparison input.
- Dynamic: The browser-visible response and the specific header value were missing until the alert was repeated manually.

## 2. Static finding

**Title:** User-controlled directory search text was concatenated into SQL

**Affected route, file and lines:** Signed-in `GET /directory?q=...`;
`src/handlers/directory.js:8-12` and `src/routes/directory.js:8`.

**Account and conditions tested:** Alice Nolan, reset seed, signed-in session.

**Tool output used:** Semgrep `sql-built-by-joining-text` and live HTTP/HTML
comparison.

**Code trace:** `req.query.q` enters in `src/handlers/directory.js:18-19`,
passes to `searchDirectory`, and was previously inserted into SQL text. The
repaired version passes separate `LIKE` parameters at lines 8-12. Authentication
is required by `src/routes/directory.js:8`.

**Ordinary request and result:** `GET /directory?q=Keane`, HTTP 200; Bob Keane
appeared and Alice Nolan did not.

**Test request and result:** Before repair,
`q=' OR 1=1 -- ` returned HTTP 200 and all three seeded colleagues. After
repair it returned HTTP 200 and “No colleagues found”.

**My conclusion:** I established that the original comparison input changed
the directory result set on this route. The repaired parameterization passed
targeted tests. Extraction and cross-route impact remain untested.

**Impact within this scope:** Signed-in Alice could alter directory search
results; broader database disclosure was not observed or claimed.

**Repair and how I would check it:** Replaced concatenated SQL with `?`
parameters and separate wildcard terms. Keep automated tests for ordinary,
department, no-match and comparison input.

**One other static match:** `src/db/reset.js:12-13` matched SQL joining but
uses fixed reset statements and bound seed values, so that match does not show
the same externally controlled path.

## 3. Dynamic finding

**Title:** X-Powered-By response-header disclosure

**Affected URL and output location:** `/directory?q=Alice`, HTTP response
headers and ZAP Alerts.

**Account and conditions tested:** Alice Nolan, reset copy, signed-in session,
single-directory active-scan target.

**ZAP alert, risk and confidence:** My ZAP run; Low risk, Medium confidence.

**Ordinary request and result:** `GET /directory?q=Alice`, HTTP 200;
Alice Nolan appeared and the header `X-Powered-By: Express` was present.

**Alert request repeated and result:** The same request returned HTTP 200 and
the header repeated. No header hiding fix was made.

**Code that explains the result:** Express supplies `X-Powered-By` by default;
`src/server.js` creates the app and `src/app.js` installs middleware. No explicit
header removal exists in this code.

**My conclusion:** I established that this signed-in local response identifies
Express. I did not establish an exploitability or impact of this header alone.

**Impact within this scope:** Framework identification may aid reconnaissance;
no direct security impact was demonstrated.

**Repair and how I would check it:** Remove or override `X-Powered-By` in the
Express app or reverse proxy and repeat `curl -I`.

## 4. Cross-check and review

What did runtime evidence add to the static finding? It showed that the
comparison input changed the visible result set, so source shape became a
tested behavior.

What did code evidence add to the dynamic finding? It explained the
`X-Powered-By` response header as Express framework behavior and bounded
the remaining claim.

Who or what reviewed my drafts? Self-review against source and live HTTP
responses.

One specific criticism: The first report could confuse static matchability
with demonstrated exploitation.

What I changed, or why I did not change it: I added exact account, route,
status and repeat-check details and removed unsupported impact claims.

## 5. My report draft

Finding that I reviewed:

| Check | Present and where, or missing and next action |
|---|---|
| Plain title and exact location | Present: directory route and source lines |
| Account, route and conditions | Present: Alice, reset copy, authenticated request |
| Normal and tested result | Present: ordinary and payload searches |
| Code or HTTP artefact supporting each claim | Present: source, status and HTML table |
| Impact limited to the evidence | Present: no extraction claims |
| Repair that addresses the cause | Present: bound parameters |

The next action I will take: Keep the focused directory tests and add response-header
hardening as a separate deployed configuration review.
