# 001__signin (example)

Example of a finished spec. Not part of any project.

## Goal
A registered user signs in with email and password to reach their account.

## Acceptance Criteria
1. Given a registered user, when they submit the correct email and password, then they reach their account page.
2. Given any visitor, when the email or password is wrong, then one generic message is shown that does not reveal which was wrong.
3. Given 5 failed attempts for one email in 15 minutes, when another attempt is made, then it is refused until the window ends.
4. Given a signed-in user, when their session is older than 24 hours, then they must sign in again.

## Out of Scope
Registration, password reset, social login.

## Reuse Notes
Use the stack's trusted auth library. Do not write password hashing.

## Security Notes
Passwords and session tokens never appear in logs. Cookies are `HttpOnly`, `Secure` and `SameSite=Lax`.

## Plan
- Files: `src/features/signin/`, one users table, one sign-in route.
- Data and API: `POST /signin` with email and password.
- Migration and rollback: add the users table; roll back by dropping it while it is still empty.
- Errors: generic message to the visitor, cause in the server log.
- Log: user ID, result and time. No email or password.
- Tests: one per acceptance criterion.

## Tasks
- [x] Users table migration
- [x] Sign-in route with rate limit
- [x] Sign-in form
- [x] Session expiry

## Handoff
- Done: all criteria, merged.
- Next: password reset would be a new spec with `Extends: 001`.
- Watch out for: the rate limit counter must be shared if there is more than one server.

## How It Works
1. The form in `src/features/signin/` posts to `POST /signin`.
2. The route checks the rate limit, then asks the auth library to verify the password.
3. On success it sets the session cookie and redirects to the account page.
4. Usually breaks: cookie settings on a new domain, or clock differences affecting expiry.
