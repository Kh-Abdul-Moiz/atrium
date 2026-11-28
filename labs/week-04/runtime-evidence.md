# Week 4 runtime evidence

Your name: Khawaja Abdul Moiz
Date: 28 November 2026
Atrium address and port: http://127.0.0.1:9090
ZAP run: OWASP ZAP 2.17.0, daemon/API on 127.0.0.1:8090

Fill this in as you work. If a step failed, say what you tried. Do not paste
a full session cookie value.

## 1. Coverage before sign-in

- Account state: Signed out.
- Routes reached by the spider: `/`, `/login`, `/robots.txt`, `/sitemap.xml`,
  `/dashboard`, and `/css/app.css`. ZAP listed `/dashboard`, but a direct
  signed-out request is the decisive result: `/dashboard` redirects to `/login`.
- My direct `GET /directory` request: status 302 with `Location: /login`;
  following the redirect reached the login page. My direct unauthenticated
  `GET /` request also returned 302 to `/login`.
- What this run could not test: Directory and dashboard content without a
  session, protected-route coverage, and active-scan behavior as a logged-out
  user.

## 2. Coverage after sign-in

- Seeded account used: `alice.nolan` (Alice Nolan), password from the lab seed;
  I did not retain or paste the session cookie.
- Evidence that ZAP received the dashboard as this account: Through ZAP's
  proxy I sent Alice's current session cookie and received HTTP 200 from
  `/dashboard`; the rendered account text and greeting identified Alice Nolan.
- Evidence that ZAP received `/directory?q=Alice` as this account: A ZAP-proxy
  request with Alice's session cookie returned HTTP 200 and displayed Alice
  Nolan in the directory. ZAP also reported this exact URL in the signed-in
  spider run.
- Routes reached as this user: `/dashboard`, `/directory?q=Alice`, and
  `/profile`.
- Routes or states newly reached compared with section 1: `/dashboard`,
  `/directory?q=Alice`, `/profile`, and their rendered signed-in state.
- Active scan target and how I kept login and logout out of it: Targeted
  only `http://127.0.0.1:9090/directory?q=Alice` with `recurse=false` and
  `inScopeOnly=true`; `/login` and `POST /logout` were not active-scan targets.

## 3. Scanner alert

- Alert name: **Server Leaks Information via "X-Powered-By" HTTP Response
  Header Field(s)**.
- Risk and confidence as ZAP reported them: **Low** risk and **Medium**
  confidence.
- Method and affected URL: `GET http://127.0.0.1:9090/directory?q=Alice`.
- The input ZAP sent: Query parameter `q=Alice`.
- Response status and relevant evidence: HTTP 200. ZAP evidence was
  `X-Powered-By: Express`.
- Where I saw the request and response: ZAP Alerts view and ZAP history for
  the active-scan request.

## 4. Manual comparison

**Ordinary search**

- Account, method and full URL: Alice Nolan, `GET
  http://127.0.0.1:9090/directory?q=Keane`.
- Status and any redirect: HTTP 200, no redirect.
- Relevant response text or visible result: The page showed Bob Keane only.

**Alert request repeated by me**

- Account, method and full URL: Alice Nolan, `GET
  http://127.0.0.1:9090/directory?q=Alice`.
- Status and any redirect: HTTP 200, no redirect.
- Relevant response text or visible result: The response contained
  `X-Powered-By: Express` and the directory displayed Alice Nolan.
- Did the alert's observation repeat? If not, what happened? Yes. I repeated
  ZAP's `q=Alice` request and the HTTP response again included
  `X-Powered-By: Express`.

## 5. Conclusion

**What this evidence proves.** Limit the answer to this route, account and
response.

For the reset local Atrium application, this evidence proves that a signed-in
request by Alice Nolan to `/directory?q=Alice` receives HTTP 200 and leaks the
`X-Powered-By: Express` response header. It also proves that `/directory` is
protected: a signed-out direct request returned 302 to `/login`. The ordinary
and payload searches additionally showed that directory query text changed the
SQL result set in the running app: `q=Keane` showed Bob Keane, while
`' OR 1=1 -- ` showed Alice Nolan, Bob Keane, and Morgan Doyle.

**What this evidence does not prove.** Name an impact or wider claim that would
need another test.

It does not prove that framework-header disclosure enables a particular
attack, nor does it prove SQL injection beyond this local route and its reset
seeded data. It does not establish impact on other Atrium routes, accounts,
other deployed versions, or databases. Neither ZAP nor this direct response
test demonstrates extraction of passwords or unauthorized cross-account access.

## 6. Short finding

Write a short paragraph that gives the observation, location, possible impact,
evidence and a high-level repair. Keep untested impact conditional.

As Alice Nolan in the reset local Atrium application, `GET
/directory?q=Alice` returned HTTP 200 and a response header
`X-Powered-By: Express` (ZAP: Low risk, Medium confidence). This framework
disclosure is unlikely to be directly exploitable on its own and could help an
attacker identify the application stack, but that wider impact was not tested.
The high-level repair is to suppress or remove `X-Powered-By` in the server
configuration or application middleware and to verify the header is absent.
Separately, the directory search concatenates query text into SQL; a crafted
search may return all three seeded users, so the repair direction is to use
bound parameters in `src/handlers/directory.js` and retest ordinary and
malicious-looking input.

---

## Optional, if you had time

Which signed-in page did you open that was absent from your spider's route
list? What does that tell you about this scan's coverage?

I directly opened `/profile` while signed in as Alice Nolan and received HTTP
200. It was absent from the unauthenticated spider route list. This shows that
scanning only without authentication misses protected pages and underestimates
coverage; authentication or targeted seeding is needed before drawing route
coverage conclusions.
