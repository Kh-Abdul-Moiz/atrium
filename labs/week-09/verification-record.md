# Week 9 verification record

Your name: Khawaja Abdul Moiz
Date: 1 December 2026

Fill this in as you work. Keep passwords and session cookies out of the record. If a check cannot be run, name the missing evidence instead of writing that it passed.

## 1. The claim I am checking

Directory search text must remain data bound to a `LIKE` parameter and must
never be able to change the SQL instruction.

## 2. Original evidence and change

- Account and starting data: Alice Nolan, reset three-user seed.
- Page or request: `GET /directory?q=...`
- Exact original search text: `' OR 1=1 -- `
- Expected result for an ordinary search: No-match text or Bob for Keane.
- Original status and result-table rows: HTTP 200, all three seeded users.
- Source file and lines changed in Week 8: `src/handlers/directory.js:8-14`.
- How the change enforces the claim: Search text is passed separately as two
  bound values for `?` placeholders.

## 3. Original check repeated

- Same search text and account used? Yes: Alice, exact payload text.
- Address or request: `GET /directory?q=' OR 1=1 -- `
- Expected result after repair: No colleagues found.
- Actual status and result-table rows: HTTP 200, zero result rows.
- What changed: All three rows disappeared instead of all three being shown.

## 4. Targeted verification

Automated test file or repeatable manual procedure:

| Search text or empty search | Expected result-table rows or empty state | Actual result | Pass or fail |
|---|---|---|---|
| Original comparison input | No matching rows | Pass: 200, no colleague rows | Pass |
| Name search | Bob Keane only | Bob Keane only | Pass |
| Department search | Morgan Doyle for Services | Morgan Doyle only | Pass |
| No-match search | No colleagues state | No colleagues state | Pass |

Could this check fail on the original handler? Yes. The original comparison
test would return all three instead of zero rows.

## 5. Rescan

- Tool and command or scan settings: ZAP 2.17.0 active scan targeted
  `/directory?q=Alice`, `recurse=false`, `inScopeOnly=true`.
- Was the directory reached as a signed-in user, if using ZAP? Yes, through
  the signed-in proxy/cookie context.
- Rule or alert, file or page, and result: ZAP reported the X-Powered-By alert
  on `/directory?q=Alice`; no SQL-injection alert was the key negative/limited
  result. Static Semgrep still reports a SQL joining shape.
- Before and after difference: ZAP did not provide a reliable before/after SQL
  injection comparison; direct HTTP tests did.
- What the tool result can and cannot establish: ZAP proves reachable history,
  response headers and alert generation. It does not prove the parameterization
  fix or absence of SQL injection by itself.

## 6. Ordinary behaviour and related path

- Empty search result: Lists all three colleagues.
- Name search result: `Keane` returned Bob Keane.
- Department search result: `Services` returned Morgan Doyle.
- No-match result: No colleagues state.
- `npm test`: 27 passing, no failing test names.
- Related input or route chosen and why: Profile API was also repaired because
  access-control evidence showed a related account-ID issue.
- Expected and actual result: Other profile ID returns 403, own profile 200.
- Code path: `requireAuth` then `profileJson` authorization check.

## 7. Final judgement

Choose one: **Repaired for the checked property**

The original comparison all-user result changed to zero rows, the focused tests
passed, and ordinary name/department/no-match behavior remained correct. ZAP
did not itself prove SQL repair, and static scan shape remains, so the claim
reaches only this reset directory route and checked property.

## 8. Residual risk and limits

- One issue outside this repair: ZAP header and CSP findings remain.
- One check not run or uncertainty remaining: A deployed database or
  alternate SQL payload set was not tested.
- What another engineer should check next: Other request-bound SQL paths and
  production database behavior.

## Optional focused test

- Test file and assertion: `tests/functional/directory.test.js`, payload query
  and name/department assertions.
- Would it fail on the original route? Yes. The original comparison input
  would return all three instead of no matching rows.
- Result after the repair: All 27 tests pass.
