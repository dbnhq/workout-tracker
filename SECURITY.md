# Security

- Passwords: scrypt via Node crypto, per-user salt, timing-safe compare.
- Sessions: 32-byte random token, SHA-256 hash stored in DB, HttpOnly + SameSite=Lax cookie, 30-day expiry.
- Authorization: `auth` on every API route except register/login/health. Trainer client views and feedback require an existing trainer-client link. Workout mutations require ownership and an unfinished workout.
- Input: JSON size limit, email format check, 8+ character passwords, parameterized SQL throughout, no SQL in route handlers beyond the store.
- Headers: nosniff, frame deny, no-referrer.
- Login, register, and invite-link rate limit: 20 attempts per IP per 15 minutes, separate counters. `trust proxy` is set so the limit keys on the real client IP behind a proxy.
- Audit cadence: every build session re-runs `npm test` and reviews new routes for missing auth checks before pushing.
- Audit Dec 1, 2026: fixed quick workouts being un-loggable (no way to add an exercise without a routine), rest timer ignoring the routine's per-exercise rest and crashing after Finish, 0-rep sets logging as done, impossible body-weight dates passing validation, invite-link brute force (no rate limit), and rate limits keying on the proxy IP behind Render. Session cookies now carry Secure on HTTPS.
