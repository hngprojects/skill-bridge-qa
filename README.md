# SkillBridge QA — API Regression Suite

Automated API regression suite for the SkillBridge MVP, run against the **staging**
environment. Built as a Postman collection and run from the command line with **Newman**.

## What it covers

78 requests across 11 modules — positive, negative, chaining, and security:

1. Health & Public — probe, health, waitlist, contact-us
2. Auth: Register & Verify — register + duplicate/invalid/missing negatives, verify-email
3. Auth: Login, Session, Logout — login, auth/me, refresh, logout + negatives
4. Password Reset — forgot/verify-reset/reset + negatives
5. Security & Auth Guards — no-session 401 across protected routes (TC-030)
6. Talent Settings — profile update → fetch → verify (CRUD chain), comms prefs, availability
7. Account Management — change-password, change-email, data-export, delete guards
8. Onboarding — goal, track, personalise
9. Dashboard, Notifications, Profile
10. Assessments — personal / skill / advanced start + submit
11. Role Guards — talent blocked (403) on employer routes

Result on last run: 78 requests, 88 assertions, 0 failures (see `run-output.txt`).

## Auth model

Login issues JWT `access_token` and `refresh_token` as httpOnly cookies. There is no token
in the login body. Postman/Newman handle the cookies automatically, so chained requests stay
authenticated — no Bearer header needed.

## Expected negative / gated responses

Some assertions accept 403 / 422 / 409 on purpose, because that is the correct response for
the test account's state:
- 403 on employer routes — the account is a talent (role guard working)
- 422 on assessment start — onboarding / prerequisites not met
- 409 on duplicate register or active session — duplicate handling working

## How to run

Prerequisites: Node.js v16+ and Newman.

```bash
npm install
npm test
```

The console prints pass/fail per request and a summary table. A saved run is in `run-output.txt`.

## Note on the OTP step

OTP and reset codes are delivered by email. Newman runs headless and cannot read email, so the
verify-email positive path is exercised manually in Postman; the suite covers the negative OTP
cases (wrong / empty code) which run cleanly headless.

## Environment

Runs against staging only: `https://api.staging.skillbridge.hng14.com`
Test account: a talent-role staging account. Do not point at production.
