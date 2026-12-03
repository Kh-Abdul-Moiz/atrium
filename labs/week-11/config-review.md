# Week 11 configuration review

Your name: Khawaja Abdul Moiz
Date: 3 December 2026

Fill this in as you work. Keep the new session value, passwords and the whole
cookie header out of this file. Record the cookie name and attributes only. If a
check could not be run, say what prevented it.

## 1. Baseline session response

- Signed-in account: Alice Nolan
- Request method and path: `POST /login`
- Response status and next page: 302, then 200 `/dashboard`
- Cookie name, value hidden: `connect.sid`
- HttpOnly present? Yes
- SameSite present? `Lax`
- Secure present? No for local HTTP
- Source file and line for session value: `src/config/session.js:3-6`;
  startup also checks `src/server.js:10`.
- Cookie settings: `src/config/session.js:13-17`.
- Settings reach Express: `src/app.js:25` passes `sessionOptions`.
- Agreement: Source and live response agree on HttpOnly and SameSite=Lax;
  Secure is false because the local deployment uses HTTP.

## 2. Failed request and risks

- Account: Alice Nolan
- Directory search text: `' OR 1=1 -- `
- Request path and status: `GET /directory?q=...`, 200 after repair.
- Response body: No colleagues state, no stack.
- Error-handler file and line: `src/middleware/errors.js:8-12`.

For each item, state a possible consequence. Say what you actually observed.

| Item | Possible consequence | What I observed locally |
|---|---|---|
| Session value | Predictable key could allow forged or invalidated sessions. | Startup now rejects missing/short secret. |
| Cookie settings | Missing flags could increase theft or cross-site risk. | Live cookie was HttpOnly and SameSite=Lax; Secure false locally. |
| Error response | Detailed 500 text/stack could expose internals. | Malformed search did not trigger 500 after repair. |

- Assistant used, if any: Copilot for source tracing.
- Claim: The signing value is externalized and the cookie settings reach Express.
- Claim right: Source and live login response support this, with local HTTP Secure=false.

## 3. Session value repair

- File and lines changed: `src/server.js:9-14`; `src/config/session.js:3-6`.
- Environment variable: `ATRIUM_SESSION_SECRET`.
- Absent/too short behavior: Real server startup throws an error.
- Evidence: Running `npm start` without the variable ended with
  “ATRIUM_SESSION_SECRET must be set...” and exit 1.
- npm test: 27/27 passed with no startup guard used by test app.
- Fresh sign-in: 302 to `/dashboard`, then HTTP 200 with supplied secret.
- Source reader: Secret itself is not in source; app rejects missing/short values.
- Real exposure: An operator could still expose a key through logs, process
  environment, deployment configuration or repository files.

## 4. Cookie setting repair

- File and lines changed: `src/config/session.js:13-17`.
- Attributes: HttpOnly true prevents JavaScript cookie reads; SameSite=Lax
  limits cross-site sending; Secure is environment-controlled for HTTPS.
- Remaining risk: Session secret management, XSS defenses and logout CSRF
  remain separate concerns.

| Fresh POST /login response | Status | HttpOnly | SameSite | Secure | Did /dashboard load? |
|---|---|---|---|---|---|
| Before edit | 302 | No | false | false | `/dashboard` loaded |
| After edit | 302 | Yes | Lax | false locally | `/dashboard` loaded |

- Local HTTP differs: `Secure=true` would prevent this local HTTP browser
  cookie from being sent; public HTTPS should set `ATRIUM_COOKIE_SECURE=true`.

## 5. Cryptographic choices

| Situation | Hashing, encryption or signing? | Purpose | Value to protect |
|---|---|---|---|
| Store data to check a login password later | Hashing | Slow one-way verification | Password |
| Send confidential report across network | Encryption | Preserve confidentiality | Report content |
| Check token issuer and whether it changed | Signing | Verify integrity/authenticity | Token value |
| Let users check software package origin | Signing/hash digest | Verify origin or checksum | Software package |

- Public design: Algorithms and schema can be public.
- Secret: Signing/encryption keys and password values must remain secret.
- Hidden algorithm does not help: Compromised keys or weak key handling remain
  effective regardless of whether the algorithm is documented.

## 6. Verification and limits

| Claim I want to make | Source or runtime evidence | What this evidence does not show |
|---|---|---|
| Signing value outside source | Source; startup guard and env variable | Does not prove deployment secret storage |
| Startup needs supplied value | Fresh `npm start` exited 1 without env | Does not test every process manager |
| Ordinary sign-in works | Sign-in and dashboard live; npm test | Not a deployed HTTPS test |
| Browser received cookie attributes | Set-Cookie response header | Does not test every browser or HTTPS configuration |

- Result of npm test: 27/27 passing.
- Public deployment: HTTPS redirect, Secure=true, secret injection, key rotation,
  CSP, logout and session-length policy.

## Optional: error response

- Change made, if any: No error response change was needed for the comparison
  test after repair.
- Result of malformed GET /directory?q=... after the change: The comparison
  payload reached the directory safely and returned HTTP 200 with no rows.
- Result of ordinary GET /directory after the change: HTTP 200 and the full
  three-user list.
- Where diagnostic detail is kept and who may read it: The current error
  handler emits thrown-message/stack text on HTTP 500; server operators can
  see it. That behavior should be reviewed before public deployment.
