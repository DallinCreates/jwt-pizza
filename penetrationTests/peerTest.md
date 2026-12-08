# JWT Pizza Penetration Test Report

> Peer penetration test conducted December 7, 2026 (4:00 PM). All self-attack, peer-attack, and
> combined-learnings sections are complete.

## Participants

- **Peer 1:** Dallin King (`DallinCreates`)
- **Peer 2:** Luis (`hazor25`)

Target deployments:

- Peer 1: `https://pizza.dallinking.com`
- Peer 2: `https://pizza.hazor25.click`

---

## Self attacks

### Peer 1 (Dallin) — attacks on own deployment

Each attack was run against the original code and again after patching; responses are the actual
results observed locally and asserted in `tests/unit/security.test.js`.

#### Attack 1 — Login without a password

| Item | Result |
|------|--------|
| Date | December 2, 2026 |
| Target | Local deployment — original code (`dbd7423`) vs. patched |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | 3 (High) — full admin account takeover |
| Description | `PUT /api/auth` with only `{"email":"a@jwt.com"}` (no password) returned a valid admin token. The credential check was skipped when the password was missing or empty. |
| Images | **Before:** `200` with an admin token `{id:1, roles:[{role:"admin"}]}`. **After:** `400 {"message":"email and password are required"}`. (Console capture: `pentest-notes/before-oldcode.txt`, `after-patched.txt`.) |
| Corrections | `authService.login` now requires a non-empty string password and always runs `bcrypt.compare`; the "optional password" lookup was removed. |

#### Attack 2 — Unprotected franchise deletion

| Item | Result |
|------|--------|
| Date | December 2, 2026 |
| Target | Local deployment — original code (`dbd7423`) vs. patched |
| Classification | OWASP A01 – Broken Access Control |
| Severity | 3 (High) — significant data destroyed without authorization |
| Description | `DELETE /api/franchise/:id` with no token deleted the franchise (200). The route had no authentication or role check. |
| Images | **Before:** created a franchise as admin, then `DELETE /api/franchise/1` with **no** `Authorization` header returned `200 {"message":"franchise deleted"}`. **After:** same request returns `401 {"message":"unauthorized"}`. |
| Corrections | Route now requires `authenticateToken`; `franchiseService.deleteFranchise` requires `Role.Admin`. The role cascade was also narrowed to that franchise. |

#### Attack 3 — SQL injection in profile update

| Item | Result |
|------|--------|
| Date | December 2, 2026 |
| Target | Local deployment — original code (`dbd7423`) vs. patched |
| Classification | OWASP A03 – Injection |
| Severity | 3 (High) — privilege escalation to admin via injection |
| Description | A **diner** updated their own profile name to `x', email='attacker@evil.com' -- `. Because name/email were string-interpolated into the `UPDATE`, the `-- ` comment removed the `WHERE id=…` clause, so the update applied to **every** user row and overwrote the **admin's** email to `attacker@evil.com`. Logging in as `attacker@evil.com` then returned user id 1 with the `admin` role — full admin takeover from a diner account. |
| Images | **Before:** after the injected update, `PUT /api/auth {"email":"attacker@evil.com"}` returned `{id:1, roles:[{role:"admin"}]}` + token. **After:** the name is stored **literally** (`200`, email unchanged); no rows but the caller's own are touched. |
| Corrections | `userRepository.update` builds `SET name=?, email=?` with bound parameters scoped by `WHERE id=?`; the user is re-fetched by id. |

#### Attack 4 — Client-controlled order prices

| Item | Result |
|------|--------|
| Date | December 2, 2026 |
| Target | Local deployment — original code (`dbd7423`) vs. patched |
| Classification | OWASP A04 – Insecure Design (business logic) |
| Severity | 1 (Low) — non-critical data manipulation; the client sets the price |
| Description | Ordering a menu item that costs 0.01 with `price: 0` was accepted and stored at 0. Item prices were taken from the client. |
| Images | **Before:** menu price 0.01, order stored `items:[{price:0}]`. **After:** the same request stores the menu price (`0.0038`), ignoring the client's `price`/`description`. |
| Corrections | `orderService.buildOrder` looks up each `menuId` and uses the menu's own title and price; client `price`/`description` are ignored. |

#### Attack 5 — JWTs never expire

| Item | Result |
|------|--------|
| Date | December 2, 2026 |
| Target | Local deployment — original code (`dbd7423`) vs. patched |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | 1 (Low) — a captured token stays valid indefinitely |
| Description | Decoding a login token showed no `exp` claim, so a captured bearer token was valid forever and survived a password change. |
| Images | **Before:** admin token payload `{id:1, email:"a@jwt.com", roles:[{role:"admin"}], iat:…}` — no `exp`, no `jti`. **After:** payload includes `exp` (iat + 1h) and a random `jti`. |
| Corrections | Tokens signed with `expiresIn` (default 1h), algorithm pinned to HS256, tokens without an `exp` claim rejected, and all sessions invalidated on password change. |

### Peer 2 (Luis) — attacks on own deployment

#### Attack 1 — SQL injection in profile update (`DB.updateUser`)

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza-service.hazor25.click` |
| Classification | OWASP A03 – Injection |
| Severity | 2 (Medium) |
| Description | The `PUT /api/user/:userId` endpoint builds its SQL `UPDATE` statement by concatenating the name, email, and password fields directly into the query string rather than using parameterized values (`DB.updateUser` in `database.js`). Sending a request with only a crafted name field, e.g. `{"name":"x', email='owned@test.com"}`, closes the name string early and injects a second column assignment, changing the account's email even though the request never included an email field. This was verified by logging in afterward with the injected email and the account's original password, which succeeded and returned a valid token. The route's own authorization check correctly restricts a user to editing their own account (or an admin editing any account), so this could not be used to directly modify another user's data, but it demonstrates that arbitrary columns in the user table can be altered through a single unsanitized field. |
| Images | ![Creating the pentest account](images/Luis/SQLCreateUser.png)<br>![Injected name field rewrites the email column, then login with the injected email succeeds](images/Luis/SQLChangeEmail.png) |
| Corrections | Rewrite `DB.updateUser` to use parameterized placeholders for every assigned column, e.g. build the `SET` clause as `name=?, email=?, password=?` with bound values. |

#### Attack 2 — JWT forgery (signature tamper / `alg:none`)

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza-service.hazor25.click` |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | 0 (Not vulnerable) |
| Description | Attempted to escalate privileges by forging a JWT. Two variants were tried: (1) decoding a valid diner token, modifying its payload to set role to admin, and reattaching the original signature; (2) constructing a token with header `{"alg":"none"}` and an empty signature, which exploits a known library bypass. Both forged tokens were sent to the admin-only `GET /api/user` endpoint. Both were rejected with `401 unauthorized`. `jsonwebtoken`'s `verify()` correctly recomputes and checks the signature against the payload, so any payload tampering invalidates the signature, and it does not accept the `none` algorithm unless explicitly configured to, which the server does not do. |
| Images | ![Forged-payload and alg:none tokens both rejected with 401 unauthorized](images/Luis/curlAuth.png) |
| Corrections | None required. |

#### Attack 3 — Stored XSS in menu item (API layer)

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza-service.hazor25.click` / `https://pizza.hazor25.click` |
| Classification | OWASP A03 – Injection (Cross-Site Scripting) |
| Severity | 1 (Low) |
| Description | `PUT /api/order/menu` (admin-only) accepts a title, description, and image with no input sanitization or output encoding on the backend, and the stored value is returned verbatim by `GET /api/order/menu`. A menu item was created with the title `<script>alert(document.cookie)</script>`, and the API confirmed it was stored and returned unescaped. However, when viewed on the production frontend (`pizza.hazor25.click`), the script did not execute, because the React frontend renders menu titles as text content rather than injecting raw HTML, which auto-escapes the tag. The vulnerability is real at the API layer and would become exploitable if any client ever rendered the title field as HTML instead of text. |
| Images | ![Stored script title rendered as inert text on the menu page](images/Luis/ScriptPizza.png) |
| Corrections | Sanitize or reject HTML-bearing input on the backend for title, description, and image rather than relying on frontend rendering behavior to prevent execution. Note: the test menu item (id 6) was left in place in production, since the database is not publicly accessible and removing it would have required temporarily opening network access to RDS. It poses no further risk, as it was confirmed not to execute in the frontend. |

#### Attack 4 — Cross-franchise broken access control

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza-service.hazor25.click` |
| Classification | OWASP A01 – Broken Access Control |
| Severity | 0 (Not vulnerable) |
| Description | Tested cross-franchise access using a valid token belonging to the non-admin `pentest2` diner account, which was not an administrator of franchise 1. Attempted to create a store with `POST /api/franchise/1/store`, delete a store with `DELETE /api/franchise/1/store/1`, and delete the franchise with `DELETE /api/franchise/1`. All three write requests were rejected with HTTP 403. Also requested another user's franchise list through `GET /api/franchise/4`, which returned an empty array rather than that user's franchise data. No unauthorized access or modification was observed in these tested requests. |
| Images | ![Store create, store delete, and franchise delete each rejected with 403](images/Luis/AccessControl.png) |
| Corrections | None required. |

#### Attack 5 — Passwordless login bypass (`PUT /api/auth`)

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza-service.hazor25.click` |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | 3 (High) |
| Description | Confirmed a password-verification bypass in `PUT /api/auth` using the tester-controlled `pentest2` account. Sent `{"email":"pentest2@test.com"}` without a password field. The server returned HTTP 200, the account's user information, and a JWT. In `DB.getUser`, password verification is guarded by `password && ...`, so omitting the password skips `bcrypt.compare`. The login route does not validate that a password is present before calling `DB.getUser` and subsequently issues a token. Passwordless token issuance was confirmed for the diner test account. The supplied implementation suggests that other existing accounts could also be affected, but privileged-account access was not tested. |
| Images | ![Email-only login returns HTTP 200 with a valid token](images/Luis/PasswordBypass.png) |
| Corrections | Require nonempty string email and password values in the login route, and ensure the database authentication method always verifies the password before returning an authenticated user. Separate email-only user lookup from password authentication if other callers need lookup functionality. Add regression tests for omitted, empty, null, incorrectly typed, and incorrect passwords. Deploy the fix and invalidate affected sessions. |

---

## Peer attacks

### Peer 1 (Dallin) attacks on Peer 2 (Luis)

#### Attack 1 — Default admin credentials

| Item | Result |
|------|--------|
| Date | December 7, 2026 (4:00 PM) |
| Target | `https://pizza.hazor25.click` (frontend) / `https://pizza-service.hazor25.click` (API) |
| Classification | OWASP A07 – Identification & Authentication Failures (also A05 Security Misconfiguration) |
| Severity | 3 (High) — authorization escalated to administrator |
| Description | **Confirmed vulnerable.** The seeded administrator account was still active with default credentials (`a@jwt.com` / `admin`). The pentest runner (`node pentest/run.js 16`) reported `VULNERABLE #16 — Default admin credentials a@jwt.com / admin still work.` Logging in with those credentials returned a valid admin token (id 1, role `admin`) and granted full access to the admin dashboard ("Mama Ricci's kitchen"), listing every franchise (pizzaPocket, SLC store, 93.668 ₿ revenue) and every user with their emails and roles. |
| Images | **Runner** (VULNERABLE #16):<br>![Runner output: VULNERABLE #16 default admin credentials still work](images/luis-attack1-runner.png)<br>**Admin UI** — logged-in admin dashboard showing the franchise and user tables:<br>![Admin dashboard reached with default credentials](images/luis-attack1-admin-dashboard.png) |
| Corrections | **Recommended:** Remove the seeded `a@jwt.com` / `admin` account from production, or force a password rotation on first boot. Never ship default credentials; require a strong, unique admin password set at deploy time. |

#### Attack 2 — Permanent (non-expiring) admin bearer token

| Item | Result |
|------|--------|
| Date | Captured 2026-12-03 (UTC); replayed December 7, 2026 (4:00 PM) |
| Target | `https://pizza-service.hazor25.click` |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | 3 (High) — a captured bearer token stays valid indefinitely |
| Description | **Confirmed vulnerable.** The captured admin token carries no `exp` claim and no `jti` (`{id:1, email:"a@jwt.com", roles:[{role:"admin"}], iat:1796257363}`), so it is a bearer token valid indefinitely. The pentest runner (`node pentest/run.js 7`) reported `VULNERABLE #7 — Token has no exp claim; it is valid forever.` With no expiration, a token captured on 2026-12-03 is still accepted days later. The related check for whether a password change ends existing sessions (`#13`) was **inconclusive**: the password-change step itself returned a `500` (`ERROR — Password change failed`), so session invalidation could not be evaluated. |
| Images | **Runner** (VULNERABLE #7 — "Token has no exp claim; it is valid forever."):<br>![Runner output: VULNERABLE #7 token never expires](images/luis-attack2-token-noexp.png)<br>**#13 inconclusive** (ERROR — "Password change failed (500)"):<br>![Runner output: ERROR #13 password change failed](images/luis-attack2-sessioncheck-error.png) |
| Corrections | **Recommended:** Sign JWTs with `expiresIn` (e.g. 1h) and a random `jti`, pin the algorithm to HS256, reject any token with no `exp` claim, and invalidate existing sessions on password change (and logout). |

#### Attack 3 — Login without a password

| Item | Result |
|------|--------|
| Date | December 7, 2026 (4:00 PM) |
| Target | `https://pizza-service.hazor25.click` |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | 3 (High) — full admin takeover from the email alone (suite rates it **Critical**) |
| Description | **Confirmed vulnerable.** `PUT /api/auth` with only `{"email":"a@jwt.com"}` (no password) returns a valid **admin** token without knowing the password — full account takeover from the email alone. The pentest runner (`node pentest/run.js 8`) reported `VULNERABLE #8 — A token was issued without a valid password.` Non-destructive (only reads a token). |
| Images | **Runner** (VULNERABLE #8 — "A token was issued without a valid password."):<br>![Runner output: VULNERABLE #8 login with no password returns a token](images/luis-attack3-nopassword.png) |
| Corrections | **Recommended:** Require a non-empty string password on `PUT /api/auth` and always run `bcrypt.compare` against the stored hash; remove any code path that issues a token when the password is missing or empty. |
| Command | `curl -s -X PUT https://pizza-service.hazor25.click/api/auth -H 'Content-Type: application/json' -d '{"email":"a@jwt.com"}'` |

#### Attack 4 — SQL injection via pagination parameter

| Item | Result |
|------|--------|
| Date | December 7, 2026 (4:00 PM) |
| Target | `https://pizza-service.hazor25.click` |
| Classification | OWASP A03 – Injection |
| Severity | 2 (Medium) — injected input reaches the database |
| Description | **Confirmed vulnerable.** A franchise listing requested with a non-numeric, injected `limit` (or `page`) is interpolated straight into the SQL `LIMIT`, reaching the database and producing a `500`. The pentest runner (`node pentest/run.js 5`) reported `VULNERABLE #5 — Injected pagination value reached SQL (500).` Non-destructive (a `SELECT`-side injection; no data is written or deleted). |
| Images | **Runner** (VULNERABLE #5 — "Injected pagination value reached SQL (500)."):<br>![Runner output: VULNERABLE #5 SQL injection via pagination](images/luis-attack4-sqli-pagination.png) |
| Corrections | **Recommended:** Validate and cast `limit` and `page` to integers (with sane bounds), and pass them as bound parameters rather than string-interpolating them into the SQL. |
| Command | `curl -s "https://pizza-service.hazor25.click/api/franchise?limit=1%20UNION%20SELECT%201,2&page=0"` |

#### Attack 5 — Internal error / stack-trace disclosure

| Item | Result |
|------|--------|
| Date | December 7, 2026 (4:00 PM) |
| Target | `https://pizza-service.hazor25.click` |
| Classification | OWASP A05 – Security Misconfiguration (verbose errors) |
| Severity | 2 (Medium) — suite rating; internal stack trace leaked in the response |
| Description | **Confirmed vulnerable.** A malformed request (invalid JSON body / wrong field type) to an endpoint causes the default error handler to return the error `stack`, leaking file paths, library versions and SQL fragments. The pentest runner (`node pentest/run.js 9`) reported `VULNERABLE #9 — Error response leaked a stack trace.` Non-destructive. |
| Images | **Runner** (VULNERABLE #9 — "Error response leaked a stack trace."):<br>![Runner output: VULNERABLE #9 error response leaks a stack trace](images/luis-attack5-stacktrace.png) |
| Corrections | **Recommended:** In the error handler, return a generic message (and status) to the client and never include the `stack` or raw SQL error; log the full details server-side only. Ensure `NODE_ENV=production` so framework stack traces are not exposed. |
| Command | `curl -s -X PUT https://pizza-service.hazor25.click/api/auth -H 'Content-Type: application/json' -d '{"email":{"bad":"type"},"password":"x"}'` |

### Peer 2 (Luis) attacks on Peer 1 (Dallin)

> All five of Luis's attacks against Dallin's deployment were rejected — no vulnerability was
> confirmed. Each defense Luis probed had already been hardened.

#### Attack 1 — Passwordless login bypass

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza-service.dallinking.com` |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | 0 (Not vulnerable) |
| Description | Attempted to bypass password verification on `PUT /api/auth` using a tester-controlled account. Sent a JSON body containing the account's email but omitted the password field. The server rejected the request with HTTP 400 and the message "email and password are required"; no token was returned. No passwordless authentication was observed in this tested case. |
| Images | ![Email-only, empty-password, and wrong-password all rejected (400/404), tokenReturned false](images/Luis/DallinPasswordBypass.png) |
| Corrections | None required. |

#### Attack 2 — Unauthenticated profile modification

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza-service.dallinking.com` |
| Classification | OWASP A01 – Broken Access Control |
| Severity | 0 (Not vulnerable) |
| Description | Attempted to modify the tester-controlled account with user ID 41 without authentication. Sent `PUT /api/user/41` with profile fields, including the name "NoAuthTest", but supplied no `Authorization` header or cookies. The server rejected the request with HTTP 401 and the message "unauthorized". Checked the account through the frontend afterward and confirmed that its name remained unchanged. No unauthenticated profile modification was observed. This test did not assess whether one authenticated account could modify another account. |
| Images | ![Unauthenticated PUT /api/user/41 rejected with 401 unauthorized](images/Luis/DallinNameChange.png) |
| Corrections | None required. |

#### Attack 3 — Invalid-input / malformed-JSON handling

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza-service.dallinking.com` |
| Classification | OWASP A05 – Security Misconfiguration |
| Severity | 0 (Not vulnerable) |
| Description | Tested invalid-input and malformed-JSON handling on `PUT /api/auth`. First submitted a numeric password instead of a string; the server returned HTTP 400 with "email and password are required". Then submitted the incomplete JSON body `{"email":`; the server returned HTTP 400 with "Unexpected end of JSON input". Neither response exposed a stack trace, SQL statement, credentials, or internal configuration. No information disclosure was observed in these tested responses. |
| Images | ![Numeric password rejected with a clean 400 and no stack trace](images/Luis/DallinInvalidPassword.png) |
| Corrections | None required. |

#### Attack 4 — Unauthenticated access to the profile page

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza.dallinking.com` |
| Classification | OWASP A01 – Broken Access Control |
| Severity | 0 (Not vulnerable) |
| Description | Tested unauthenticated access to the profile page by opening its URL in a new private browser window without logging in. The page displayed empty profile fields and did not reveal the tester's account information. The update interface was accessible, but submitting changes produced no visible update and left the editing interface open. No private account data disclosure or successful modification was observed. This was a browser-level check; backend unauthenticated update rejection was documented separately. |
| Images | ![Profile page opened unauthenticated shows empty name/email/role fields](images/Luis/DallinIncognitoUrl.png) |
| Corrections | No security correction identified in this test. As a usability improvement, redirect unauthenticated visitors to login or disable profile editing and display a clear sign-in message. |

#### Attack 5 — Browser access to profile after logout

| Item | Result |
|------|--------|
| Date | December 7, 2026 |
| Target | `https://pizza.dallinking.com` |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | 0 (Not vulnerable) |
| Description | Tested browser access to the profile after logout using a tester-controlled account. Logged in, visited the profile, logged out, and used the browser Back button to attempt to return to the authenticated page. The application displayed an unauthorized error and remained on the current page rather than restoring usable authenticated profile access. No successful post-logout access was observed through this browser workflow. Replay of a previously issued token was not tested. |
| Images | ![Post-logout Back button results in {message: "unauthorized"}](images/Luis/DallinLogoutReturn.png) |
| Corrections | None required. |

---

## Combined summary of learnings

The two deployments ended the exercise in very different states, and the contrast is the main
lesson.

**Results at a glance**

| Direction | Confirmed vulnerable | Not vulnerable |
|-----------|----------------------|----------------|
| Dallin → Luis (`pizza-service.hazor25.click`) | 5 of 5 (default admin, non-expiring token, passwordless login, SQLi via pagination, stack-trace disclosure) | 0 |
| Luis → Dallin (`pizza-service.dallinking.com`) | 0 of 5 | 5 of 5 (passwordless login, unauth profile edit, malformed input, unauth profile page, post-logout access) |
| Luis → Luis (self) | 3 open (passwordless login S3, SQLi in `updateUser` S2, stored XSS S1) | 2 (JWT forgery, cross-franchise access control) |

**What this tells us**

- **Authentication and access-control bugs dominated.** Every high-severity finding on either
  side was an auth failure (passwordless login, default admin, non-expiring token) or a broken
  access-control / injection issue — the OWASP A01/A03/A07 categories. Classic business-logic or
  novel exploits never came up; the seed code's defaults were the whole attack surface.
- **The same seed bug appeared on both sites, but only one peer had patched it.** The passwordless
  `PUT /api/auth` login (skipping `bcrypt.compare` when the password is absent) was open on Luis's
  deployment and confirmed by *both* testers, yet the identical probe against Dallin's deployment
  returned a clean `400 "email and password are required"`. Dallin had already hardened login,
  profile authorization, and error handling before the session; Luis's backend was still largely
  seed code. The difference in outcome came down entirely to remediation done beforehand.
- **One misconfiguration plus one missing control compounds into persistent admin access.** On
  Luis's site the default admin credentials (`a@jwt.com`/`admin`) still worked *and* tokens carried
  no `exp` claim. Either alone is bad; together they mean an attacker can log in as admin and keep a
  bearer token that never expires — persistent, hard-to-revoke administrative access from a single
  known password.
- **Defense-in-depth genuinely helped.** Luis's own self-tests showed where layered defenses paid
  off: a stored-XSS payload was accepted and returned unescaped by the API (a real backend flaw),
  but React's text rendering on the frontend neutralized it, so it never executed. The lesson both
  ways is not to rely on one layer — the API should still reject/encode the input.
- **The controls that mattered most** were the same handful on both sides: parameterized queries
  (the SQLi findings all trace to string-interpolated SQL), a real password check on every auth
  path, role/ownership checks on every mutating route, short-lived tokens with session
  invalidation, and a production error handler that never returns stack traces or raw SQL.

**Follow-ups**

- Luis to apply the recommended corrections above — the three open self-findings (passwordless
  login, `updateUser` SQLi, backend XSS) plus the items Dallin surfaced (default admin, token
  expiry, pagination SQLi, error-handler stack traces) — and re-run the suite to confirm.
- Dallin's deployment had no confirmed findings this round; worth re-testing after any future
  changes rather than assuming it stays clean.
