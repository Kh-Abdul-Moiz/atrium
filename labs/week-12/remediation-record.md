# Week 12 remediation record

Your name: Khawaja Abdul Moiz
Date: 3 December 2026

## 1. Fixes submitted

This submission contains exactly two fixes:

1. **Profile API authorization**
   - Route: `GET /api/profile/:id`
   - Rule: A signed-in staff account may receive profile JSON only for its own ID.
   - Alice's ID is 17, Bob's ID is 18, and Morgan's ID is 99.

2. **Profile form authorization**
   - Route: `POST /profile`
   - Rule: A profile update must use the ID of the currently signed-in account.
   - A submitted `userId` must not be allowed to choose a different profile.

No third fix is included in this Week 12 submission.

## 2. Before evidence

| Fix | Before case | Result |
|---|---|---|
| Profile API | Alice requested `GET /api/profile/18` | Alice received Bob's profile JSON with HTTP 200 |
| Profile form | Alice submitted `userId=18` while signed in | The form could use the submitted ID instead of Alice's signed-in ID |

- Where: Live HTTP requests and automated Supertest tests.
- The API result did not match the required rule.
- The form fix uses the server-side signed-in identity instead of trusting form input.

## 3. Cause

### Profile API

- Route: `src/routes/api.js`
- Authentication: `requireAuth` finds the signed-in account and stores it in
  `req.currentUser`.
- Problem: `src/handlers/api.js` looked up the requested ID and returned JSON
  without checking whether it matched `req.currentUser.id`.

### Profile form

- Route: `POST /profile`
- Problem: `src/handlers/profile.js` used `body.userId` from the submitted form
  as the ID of the profile to update.
- Security issue: A user could submit another user's ID instead of being limited
  to their own record.

## 4. Source changes

### Fix 1: Profile API authorization

- File: `src/handlers/api.js`
- Lines: `7-18`
- Change: Convert the requested URL ID to a number.
- Change: Return 404 when the requested profile does not exist.
- Change: Return 403 when the existing requested ID does not match the
  signed-in user's ID.
- Change: Return profile JSON only when the IDs match.

Relevant code:

```js
// A profile can only be opened when its ID matches the signed-in person.
const requestedId = Number(req.params.id);

if (!person) {
  return res.status(404).json({ error: "There is no colleague with that id." });
}
if (requestedId !== req.currentUser.id) {
  return res.status(403).json({ error: "You can view only your own profile." });
}
```

### Fix 2: Profile form authorization

- File: `src/handlers/profile.js`
- Lines: `8-16`
- Change: Replace the submitted `body.userId` with `req.currentUser.id`.
- Result: The server always updates the currently signed-in account.

Relevant code:

```js
// Update only the signed-in user's profile; ignore any submitted user ID.
db.prepare(UPDATE_PROFILE).run(
  body.email,
  body.department,
  body.bio,
  req.currentUser.id
);
```

## 5. After evidence

| Case | Account | Request or form action | Status | Meaningful result |
|---|---|---|---|---|
| Own profile API | Alice | `GET /api/profile/17` | 200 | Alice Nolan JSON |
| Other profile API | Alice | `GET /api/profile/18` | 403 | Own-profile error |
| Missing profile API | Alice | `GET /api/profile/4242` | 404 | Missing colleague error |
| Profile form | Alice | `POST /profile` with `userId=18` | 302 | Redirect to `/profile?saved=1`; Alice's record is used |

- Additional ordinary feature: Alice's normal `/profile` page returned 200.
- `npm test`: 27/27 tests passing.
- The database was reset after live and form checks.
- Only the two fixes listed above are claimed in this submission.

## 6. Judgement and limits

Choose one: **Repaired for the stated properties**

- The profile API moved Alice from Bob's profile response (200) to a forbidden
  response (403) when she requested Bob's ID.
- The profile form ignores a submitted user ID and uses the signed-in user's ID.
- Authentication for the API and profile form remains provided by
  `requireAuth`.
- The submitted checks cover Alice's own and other-profile behavior.
- Morgan-to-other-profile behavior was not exercised in this submission.
- No third vulnerability or fix is included or claimed.

## 7. Focused tests

- Test file: `tests/functional/profile-api.test.js`
- API assertion: Alice requesting `/api/profile/18` receives 403.
- Form assertion: Alice submitting `userId=18` updates Alice's record instead.
- Both tests passed in the 27-test suite.
