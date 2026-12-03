# Week 8 remediation record

Your name: Khawaja Abdul Moiz
Date: 1 December 2026

Fill this in as you work. Keep exact inputs and observed results. If you have not checked something, say so.

## 1. Original finding and before evidence

- Page and route: Staff directory, `GET /directory`
- Account used: Alice Nolan
- Earlier finding or source I started from: Semgrep SQL joining rule and
  Week 3 runtime payload comparison.
- Ordinary search text, URL, status and results-table rows: `Keane`,
  `/directory?q=Keane`, 200, Bob Keane only.
- No-match search text, URL, status and results-table rows: `Zawadzki`,
  200, zero rows and no-colleagues state.
- Comparison search text, URL, status and results-table rows: `' OR 1=1 -- `,
  200. Before: all three; after: zero rows.
- What the comparison shows, and what it does not show: Before, user text
  changed SQL behavior. It does not show data extraction or impact beyond this
  directory route.

## 2. Root cause

- Source of the search text, with file and line: `req.query.q`,
  `src/handlers/directory.js:18-19`.
- Path through the handler: `showDirectory` passed `q` to `searchDirectory`.
- Database operation, with file and line: Before, `db.prepare(sql).all()` used
  a concatenated SQL string; repaired, `LIKE ?` parameters are bound at
  `src/handlers/directory.js:8-14`.
- Control missing on that path: Search text was not separated from SQL syntax.
- Difference between the visible result and the root cause: Visible all-user
  output was evidence; the cause was SQL text assembly.

## 3. Security property and useful behaviour

- One sentence stating the property: Directory search text must never become
  executable SQL syntax.
- Ordinary behaviour: Name and department searches must continue to narrow
  matching rows; no-match searches must show the empty state.

## 4. Candidate fixes

| Candidate | Where the control acts | Effect on the property and ordinary search | Decision |
|---|---|---|---|
| Reject/allowlist input | Request/handler validation | Could block characters but might break legitimate text and does not guarantee SQL safety. | Rejected |
| Parameterized `LIKE ?` query | Database statement preparation | Separates text from SQL syntax and preserves name/department matching. | Selected |

- Assistant used, if any: Copilot for source tracing and test design.
- One suggestion I changed or rejected, and why: Rejected a character
  blacklist because it is incomplete and unnecessary once parameters are used.
- Reason for my choice: Bound parameters directly address the SQL construction
  root cause and preserve ordinary behavior.

## 5. Change made

- File and function changed: `src/handlers/directory.js`, `searchDirectory`.
- Changed lines or a short before and after code extract:
  Before: `"WHERE display_name LIKE '%" + q + "%' OR department LIKE '%" + q + "%'"`
  After: `"WHERE display_name LIKE ? OR department LIKE ?"` plus
  `db.prepare(sql).all(term, term)`.
- How the change keeps search text separate: SQLite receives SQL text with two
  placeholders and the search term as data.
- What I left outside this repair: Response-header hardening and other routes.

## 6. First checks after the change

- Same ordinary search: `Keane`, 200, Bob Keane.
- Same no-match search: `Zawadzki`, 200, no colleagues.
- Same comparison search: `' OR 1=1 -- `, 200, no colleagues.
- Empty search result: No `q` lists all three colleagues.
- `npm test`: 27/27 passed.
- `npm run scan`: still reports the directory SQL line as a joining shape
  because it joins fixed SQL strings; the rule cannot see the placeholder
  binding. It continues to report 3 matches overall, no confirmed exploit data.

## 7. Handoff to Week 9

- What this evidence supports: Directory search text is now parameterized.
- Cases or related paths still to check: Profile/API authorization and resource
  description rendering.
- A focused automated test: Comparison input plus name, department and no-match
  assertions, now included in the suite.
- Any known regression or remaining risk: No test failure remains; static
  scanner false/shape interpretation and header hardening remain separate.

## 8. Document description output

- Resource changed for the temporary check: None; seed data restored.
- List and detail page before the repair: Before, resource descriptions used
  unescaped EJS output.
- Rule for printing a description as page content: Display stored description
  as text, not executable HTML.
- Two view files and lines changed: `views/resources/index.ejs` and
  `views/resources/show.ejs`, changed to `<%= ... %>`.
- List and detail page after the repair: Ordinary resource descriptions render
  as text.
- Ordinary description checked after restoring the seed data: Reset resources
  render without a page error.
- What this check does not establish: It does not prove a malicious record was
  present or test other unescaped output paths.
