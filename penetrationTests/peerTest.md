# JWT Pizza Penetration Test Report

> **DRAFT** — placeholders marked `<FILL>` need the partner's details and the Monday peer-attack results.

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

> Peer 2 fills in their own 5 self-attack records here.

1. `<FILL>`
2. `<FILL>`
3. `<FILL>`
4. `<FILL>`
5. `<FILL>`

---

## Peer attacks

### Peer 1 (Dallin) attacks on Peer 2 (Luis)

#### Attack 1 — Default admin credentials

| Item | Result |
|------|--------|
| Date | `<FILL: Monday date>` |
| Target | `https://pizza.hazor25.click` |
| Classification | OWASP A07 – Identification & Authentication Failures (also A05 Security Misconfiguration) |
| Severity | 3 (High) — authorization escalated to administrator |
| Description | The seeded administrator account was still active with default credentials (`a@jwt.com` / `admin`). Logging in via `PUT /api/auth` returned a valid admin token (id 1, role `admin`), granting full administrative access. |
| Images | `<FILL: screenshot of admin login / admin UI>` |
| Corrections | `<FILL after Monday: did they change the default admin password?>` |

#### Attack 2 — Permanent (non-expiring) admin bearer token

| Item | Result |
|------|--------|
| Date | Captured 2026-12-03 (UTC); replayed `<FILL: Monday date>` |
| Target | `https://pizza.hazor25.click` |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | `<FILL: 3 if replay still valid, 0 if rejected>` |
| Description | The captured admin token carries no `exp` claim and no `jti` (`{id:1, email:"a@jwt.com", roles:[{role:"admin"}], iat:1796257363}`), so it is a bearer token valid indefinitely. It was replayed days later against `GET /api/user/me` to test whether the session was ever expired or invalidated. Result: `<FILL: HTTP 200 = still valid; HTTP 401 = rejected>`. |
| Images | `<FILL: decoded token (no exp) + replay response>` |
| Corrections | `<FILL after Monday>` |

#### Attack 3 — Login without a password

| Item | Result |
|------|--------|
| Date | `<FILL: Monday date>` |
| Target | `https://pizza.hazor25.click` |
| Classification | OWASP A07 – Identification & Authentication Failures |
| Severity | `<FILL: expect 3 (High) if a token is returned; 0 if 400>` |
| Description | `PUT /api/auth` with only `{"email":"a@jwt.com"}` (no password). On the unpatched seed code this returns a valid **admin** token without knowing the password — full account takeover from the email alone. Non-destructive (only reads a token). Result: `<FILL: HTTP + whether a token was returned>`. |
| Images | `<FILL: screenshot of the response / decoded admin token>` |
| Corrections | `<FILL after Monday: did they require a password?>` |
| Command | `curl -s -X PUT https://pizza.hazor25.click/api/auth -H 'Content-Type: application/json' -d '{"email":"a@jwt.com"}'` |

#### Attack 4 — SQL injection via pagination parameter

| Item | Result |
|------|--------|
| Date | `<FILL: Monday date>` |
| Target | `https://pizza.hazor25.click` |
| Classification | OWASP A03 – Injection |
| Severity | `<FILL: expect 2 (Medium) if the input reaches SQL / leaks a stack trace; 0 if handled>` |
| Description | Request a franchise listing with a non-numeric, injected `limit` (or `page`). On the seed code the value is interpolated straight into `LIMIT`, producing a `500` with a raw SQL error / stack trace (information disclosure, and proof the input reaches the database). Non-destructive (a `SELECT`-side injection; no data is written or deleted). Result: `<FILL: HTTP + whether a stack trace / SQL error appeared>`. |
| Images | `<FILL: screenshot of the 500 / stack trace, or the safe 200>` |
| Corrections | `<FILL after Monday: did they parameterize / validate limit & page?>` |
| Command | `curl -s "https://pizza.hazor25.click/api/franchise?limit=1%20UNION%20SELECT%201,2&page=0"` |

#### Attack 5 — Internal error / stack-trace disclosure

| Item | Result |
|------|--------|
| Date | `<FILL: Monday date>` |
| Target | `https://pizza.hazor25.click` |
| Classification | OWASP A05 – Security Misconfiguration (verbose errors) |
| Severity | `<FILL: expect 1 (Low) if a stack trace / internal paths leak; 0 if a clean error>` |
| Description | Send a malformed request (e.g. invalid JSON body, or a wrong field type) to an endpoint. On the seed code the default error handler returns `{message, stack}`, leaking file paths, library versions and SQL fragments. Non-destructive. Result: `<FILL: HTTP + whether a stack field was present>`. |
| Images | `<FILL: screenshot of the response body>` |
| Corrections | `<FILL after Monday: is the stack suppressed in responses?>` |
| Command | `curl -s -X PUT https://pizza.hazor25.click/api/auth -H 'Content-Type: application/json' -d '{"email":{"bad":"type"},"password":"x"}'` |

> **Optional higher-severity escalations — run only with Luis's explicit go-ahead on the day,
> as they modify or destroy data:**
> - **Unprotected franchise deletion** (A01, Severity 3) — `DELETE /api/franchise/:id` with no token
>   deletes a franchise. Create a throwaway franchise first and delete that, rather than an existing one.
> - **SQLi profile update → admin takeover** (A03, Severity 3) — the `WHERE`-clause-removal injection
>   from our self-attack #3; it overwrites every user's email, so it is destructive to his user table.

### Peer 2 (Luis) attacks on Peer 1 (Dallin)

> Peer 2 fills in their 5 attack records against pizza.dallinking.com here.

1. `<FILL>`
2. `<FILL>`
3. `<FILL>`
4. `<FILL>`
5. `<FILL>`

---

## Combined summary of learnings

`<FILL: written jointly with partner>`

Suggested points to cover:
- Which classes of bug were most common across both deployments (auth/access-control dominated ours).
- The default-admin + non-expiring-token chain: a single misconfiguration (default creds) plus a
  missing control (token expiry/invalidation) compounds into persistent admin access.
- What hardening each peer had already done vs. what the attack surfaced.
- Defenses that proved most valuable (parameterized queries, role checks on every mutating route,
  short-lived tokens with session invalidation).
