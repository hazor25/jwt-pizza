## Names:
#### Self: Luis Rosas
#### Partner: Dallin King

## Self Tests

### First - Luis Rosas
#### Attack 1
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza-service.hazor25.click |
| Classification | Injection |
| Severity | 2 |
| Description | The PUT /api/user/:userId endpoint builds its SQL UPDATE statement by concatenating the name, email, and password fields directly into the query string rather than using parameterized values (DB.updateUser in database.js). Sending a request with only a crafted name field, e.g. {"name":"x', email='owned@test.com"}, closes the name string early and injects a second column assignment, changing the account's email even though the request never included an email field. This was verified by logging in afterward with the injected email and the account's original password, which succeeded and returned a valid token. The route's own authorization check correctly restricts a user to editing their own account (or an admin editing any account), so this could not be used to directly modify another user's data, but it demonstrates that arbitrary columns in the user table can be altered through a single unsanitized field. |
| Images | ![img](images/Luis/SQLCreateUser.png) ![img](images/Luis/SQLChangeEmail.png)  |
| Corrections | Rewrite DB.updateUser to use parameterized placeholders for every assigned column, e.g. build the SET clause as name=?, email=?, password=? with bound values |

#### Attack 2
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza-service.hazor25.click |
| Classification | Authentication Failure |
| Severity | 0 |
| Description | Attempted to escalate privileges by forging a JWT. Two variants were tried: (1) decoding a valid diner token, modifying its payload to set role to admin, and reattaching the original signature; (2) constructing a token with header {"alg":"none"} and an empty signature, which exploits a known library bypass. Both forged tokens were sent to the admin-only GET /api/user endpoint. Both were rejected with 401 unauthorized. jsonwebtoken's verify() correctly recomputes and checks the signature against the payload, so any payload tampering invalidates the signature, and it does not accept the none algorithm unless explicitly configured to, which the server does not do. |
| Images | ![img](images/Luis/curlAuth.png) |
| Corrections | None required |

#### Attack 3
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza-service.hazor25.click / pizza.hazor25.click |
| Classification | Injection |
| Severity | 1 |
| Description | PUT /api/order/menu (admin-only) accepts a title, description, and image with no input sanitization or output encoding on the backend, and the stored value is returned verbatim by GET /api/order/menu. A menu item was created with the title <script>alert(document.cookie)</script>, and the API confirmed it was stored and returned unescaped. However, when viewed on the production frontend (pizza.hazor25.click), the script did not execute, because the React frontend renders menu titles as text content rather than injecting raw HTML, which auto-escapes the tag. The vulnerability is real at the API layer and would become exploitable if any client ever rendered the title field as HTML instead of text. |
| Images | ![img](images/Luis/ScriptPizza.png) |
| Corrections | Sanitize or reject HTML-bearing input on the backend for title, description, and image rather than relying on frontend rendering behavior to prevent execution. Note: the test menu item (id 6) was left in place in production, since the database is not publicly accessible and removing it would have required temporarily opening network access to RDS. It poses no further risk, as it was confirmed not to execute in the frontend. |

#### Attack 4
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza-service.hazor25.click |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Tested cross-franchise access using a valid token belonging to the non-admin pentest2 diner account, which was not an administrator of franchise 1. Attempted to create a store with POST /api/franchise/1/store, delete a store with DELETE /api/franchise/1/store/1, and delete the franchise with DELETE /api/franchise/1. All three write requests were rejected with HTTP 403. Also requested another user's franchise list through GET /api/franchise/4, which returned an empty array rather than that user's franchise data. No unauthorized access or modification was observed in these tested requests. |
| Images | ![img](images/Luis/AccessControl.png) |
| Corrections | None required |

#### Attack 5
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza-service.hazor25.click |
| Classification | Authentication Failure |
| Severity | 3 |
| Description | Confirmed a password-verification bypass in PUT /api/auth using the tester-controlled pentest2 account. Sent {"email":"pentest2@test.com"} without a password field. The server returned HTTP 200, the account's user information, and a JWT. In DB.getUser, password verification is guarded by password && ..., so omitting the password skips bcrypt.compare. The login route does not validate that a password is present before calling DB.getUser and subsequently issues a token. Passwordless token issuance was confirmed for the diner test account. The supplied implementation suggests that other existing accounts could also be affected, but privileged-account access was not tested. |
| Images | ![img](images/Luis/PasswordBypass.png) |
| Corrections | Require nonempty string email and password values in the login route, and ensure the database authentication method always verifies the password before returning an authenticated user. Separate email-only user lookup from password authentication if other callers need lookup functionality. Add regression tests for omitted, empty, null, incorrectly typed, and incorrect passwords. Deploy the fix and invalidate affected sessions. |

### Second - Dallin King
#### Attack 1

| Item | Result |
|------|--------|
| Date | 12-02-26 |
| Target | Local deployment |
| Classification | Identification & Authentication Failures |
| Severity | 3 |
| Description | `PUT /api/auth` with only `{"email":"a@jwt.com"}` (no password) returned a valid admin token. The credential check was skipped when the password was missing or empty. |
| Images | **Before:** `200` with an admin token `{id:1, roles:[{role:"admin"}]}`. **After:** `400 {"message":"email and password are required"}`. (Console capture: `pentest-notes/before-oldcode.txt`, `after-patched.txt`.) |
| Corrections | `authService.login` now requires a non-empty string password and always runs `bcrypt.compare`; the "optional password" lookup was removed. |

#### Attack 2

| Item | Result |
|------|--------|
| Date | 12-02-26 |
| Target | Local deployment |
| Classification | Broken Access Control |
| Severity | 3 |
| Description | `DELETE /api/franchise/:id` with no token deleted the franchise (200). The route had no authentication or role check. |
| Images | **Before:** created a franchise as admin, then `DELETE /api/franchise/1` with **no** `Authorization` header returned `200 {"message":"franchise deleted"}`. **After:** same request returns `401 {"message":"unauthorized"}`. |
| Corrections | Route now requires `authenticateToken`; `franchiseService.deleteFranchise` requires `Role.Admin`. The role cascade was also narrowed to that franchise. |

#### Attack 3

| Item | Result |
|------|--------|
| Date | 12-02-26 |
| Target | Local deployment |
| Classification | Injection |
| Severity | 3 |
| Description | A **diner** updated their own profile name to `x', email='attacker@evil.com' -- `. Because name/email were string-interpolated into the `UPDATE`, the `-- ` comment removed the `WHERE id=…` clause, so the update applied to **every** user row and overwrote the **admin's** email to `attacker@evil.com`. Logging in as `attacker@evil.com` then returned user id 1 with the `admin` role — full admin takeover from a diner account. |
| Images | **Before:** after the injected update, `PUT /api/auth {"email":"attacker@evil.com"}` returned `{id:1, roles:[{role:"admin"}]}` + token. **After:** the name is stored **literally** (`200`, email unchanged); no rows but the caller's own are touched. |
| Corrections | `userRepository.update` builds `SET name=?, email=?` with bound parameters scoped by `WHERE id=?`; the user is re-fetched by id. |

#### Attack 4

| Item | Result |
|------|--------|
| Date | 12-02-26 |
| Target | Local deployment |
| Classification | Insecure Design |
| Severity | 1 |
| Description | Ordering a menu item that costs 0.01 with `price: 0` was accepted and stored at 0. Item prices were taken from the client. |
| Images | **Before:** menu price 0.01, order stored `items:[{price:0}]`. **After:** the same request stores the menu price (`0.0038`), ignoring the client's `price`/`description`. |
| Corrections | `orderService.buildOrder` looks up each `menuId` and uses the menu's own title and price; client `price`/`description` are ignored. |

#### Attack 5

| Item | Result |
|------|--------|
| Date | 12-02-26 |
| Target | Local deployment |
| Classification | Identification & Authentication Failures |
| Severity | 1 |
| Description | Decoding a login token showed no `exp` claim, so a captured bearer token was valid forever and survived a password change. |
| Images | **Before:** admin token payload `{id:1, email:"a@jwt.com", roles:[{role:"admin"}], iat:…}` — no `exp`, no `jti`. **After:** payload includes `exp` (iat + 1h) and a random `jti`. |
| Corrections | Tokens signed with `expiresIn` (default 1h), algorithm pinned to HS256, tokens without an `exp` claim rejected, and all sessions invalidated on password change. |



## Tests against partner

### First - Luis attacks pizza.dallinking.com
#### Attack 1
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza-service.dallinking.com |
| Classification | Identification and Authentication Failures |
| Severity | 0 |
| Description | Attempted to bypass password verification on PUT /api/auth using a tester-controlled account. Sent a JSON body containing the account's email but omitted the password field. The server rejected the request with HTTP 400 and the message "email and password are required"; no token was returned. No passwordless authentication was observed in this tested case. |
| Images | ![img](images/Luis/DallinPasswordBypass.png)  |
| Suggested Corrections | None Required. |

#### Attack 2
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza-service.dallinking.com |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Attempted to modify the tester-controlled account with user ID 41 without authentication. Sent PUT /api/user/41 with profile fields, including the name "NoAuthTest", but supplied no Authorization header or cookies. The server rejected the request with HTTP 401 and the message "unauthorized". Checked the account through the frontend afterward and confirmed that its name remained unchanged. No unauthenticated profile modification was observed. This test did not assess whether one authenticated account could modify another account. |
| Images | ![img](images/Luis/DallinNameChange.png)  |
| Suggested Corrections | None Required |

#### Attack 3
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza-service.dallinking.com |
| Classification | Security Misconfiguration |
| Severity | 0 |
| Description | Tested invalid-input and malformed-JSON handling on PUT /api/auth. First submitted a numeric password instead of a string; the server returned HTTP 400 with "email and password are required". Then submitted the incomplete JSON body {"email":; the server returned HTTP 400 with "Unexpected end of JSON input". Neither response exposed a stack trace, SQL statement, credentials, or internal configuration. No information disclosure was observed in these tested responses. |
| Images | ![img](images/Luis/DallinInvalidPassword.png)  |
| Suggested Corrections | None Required |

#### Attack 4
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza.dallinking.com |
| Classification | Broken Access Control |
| Severity | 0 |
| Description | Tested unauthenticated access to the profile page by opening its URL in a new private browser window without logging in. The page displayed empty profile fields and did not reveal the tester's account information. The update interface was accessible, but submitting changes produced no visible update and left the editing interface open. No private account data disclosure or successful modification was observed. This was a browser-level check; backend unauthenticated update rejection was documented separately. |
| Images | ![img](images/Luis/DallinIncognitoUrl.png)  |
| Suggested Corrections | No security correction identified in this test. As a usability improvement, redirect unauthenticated visitors to login or disable profile editing and display a clear sign-in message. |

#### Attack 5
| Item | Result |
|---|---|
| Date | 12-07-26 |
| Target | pizza.dallinking.com |
| Classification | Identification and Authentication Failures |
| Severity | 0 |
| Description | Tested browser access to the profile after logout using a tester-controlled account. Logged in, visited the profile, logged out, and used the browser Back button to attempt to return to the authenticated page. The application displayed an unauthorized error and remained on the current page rather than restoring usable authenticated profile access. No successful post-logout access was observed through this browser workflow. Replay of a previously issued token was not tested. |
| Images | ![img](images/Luis/DallinLogoutReturn.png)  |
| Suggested Corrections | None Required |


### Second - Dallin attacks pizza.hazor25.click
#### Attack 1

| Item | Result |
|------|--------|
| Date | 12-07-26 |
| Target | `https://pizza.hazor25.click` (frontend) / `https://pizza-service.hazor25.click` (API) |
| Classification | Identification & Authentication Failures/Security Misconfiguration |
| Severity | 3 |
| Description | **Confirmed vulnerable.** The seeded administrator account was still active with default credentials (`a@jwt.com` / `admin`). The pentest runner (`node pentest/run.js 16`) reported `VULNERABLE #16 — Default admin credentials a@jwt.com / admin still work.` Logging in with those credentials returned a valid admin token (id 1, role `admin`) and granted full access to the admin dashboard ("Mama Ricci's kitchen"), listing every franchise (pizzaPocket, SLC store, 93.668 ₿ revenue) and every user with their emails and roles. |
| Images | **Runner** (VULNERABLE #16):<br>![Runner output: VULNERABLE #16 default admin credentials still work](images/luis-attack1-runner.png)<br>**Admin UI** — logged-in admin dashboard showing the franchise and user tables:<br>![Admin dashboard reached with default credentials](images/Dallin/luis-attack1-admin-dashboard.png) |
| Corrections | **Recommended:** Remove the seeded `a@jwt.com` / `admin` account from production, or force a password rotation on first boot. Never ship default credentials; require a strong, unique admin password set at deploy time. |

#### Attack 2

| Item | Result |
|------|--------|
| Date | 12-07-26 |
| Target | `https://pizza-service.hazor25.click` |
| Classification | Identification & Authentication Failures |
| Severity | 3 |
| Description | **Confirmed vulnerable.** The captured admin token carries no `exp` claim and no `jti` (`{id:1, email:"a@jwt.com", roles:[{role:"admin"}], iat:1796257363}`), so it is a bearer token valid indefinitely. The pentest runner (`node pentest/run.js 7`) reported `VULNERABLE #7 — Token has no exp claim; it is valid forever.` With no expiration, a token captured on 2026-12-03 is still accepted days later. The related check for whether a password change ends existing sessions (`#13`) was **inconclusive**: the password-change step itself returned a `500` (`ERROR — Password change failed`), so session invalidation could not be evaluated. |
| Images | **Runner** (VULNERABLE #7 — "Token has no exp claim; it is valid forever."):<br>![Runner output: VULNERABLE #7 token never expires](images/Dallin/luis-attack2-token-noexp.png)<br>**#13 inconclusive** (ERROR — "Password change failed (500)"):<br>![Runner output: ERROR #13 password change failed](images/Dallin/luis-attack2-sessioncheck-error.png) |
| Corrections | **Recommended:** Sign JWTs with `expiresIn` (e.g. 1h) and a random `jti`, pin the algorithm to HS256, reject any token with no `exp` claim, and invalidate existing sessions on password change (and logout). |

#### Attack 3

| Item | Result |
|------|--------|
| Date | 12-07-26 |
| Target | `https://pizza-service.hazor25.click` |
| Classification | Identification & Authentication Failures |
| Severity | 3 |
| Description | **Confirmed vulnerable.** `PUT /api/auth` with only `{"email":"a@jwt.com"}` (no password) returns a valid **admin** token without knowing the password — full account takeover from the email alone. The pentest runner (`node pentest/run.js 8`) reported `VULNERABLE #8 — A token was issued without a valid password.` Non-destructive (only reads a token). |
| Images | **Runner** (VULNERABLE #8 — "A token was issued without a valid password."):<br>![Runner output: VULNERABLE #8 login with no password returns a token](images/Dallin/luis-attack3-nopassword.png) |
| Corrections | **Recommended:** Require a non-empty string password on `PUT /api/auth` and always run `bcrypt.compare` against the stored hash; remove any code path that issues a token when the password is missing or empty. |
| Command | `curl -s -X PUT https://pizza-service.hazor25.click/api/auth -H 'Content-Type: application/json' -d '{"email":"a@jwt.com"}'` |

#### Attack 4

| Item | Result |
|------|--------|
| Date | 12-07-26 |
| Target | `https://pizza-service.hazor25.click` |
| Classification | Injection |
| Severity | 2 |
| Description | **Confirmed vulnerable.** A franchise listing requested with a non-numeric, injected `limit` (or `page`) is interpolated straight into the SQL `LIMIT`, reaching the database and producing a `500`. The pentest runner (`node pentest/run.js 5`) reported `VULNERABLE #5 — Injected pagination value reached SQL (500).` Non-destructive (a `SELECT`-side injection; no data is written or deleted). |
| Images | **Runner** (VULNERABLE #5 — "Injected pagination value reached SQL (500)."):<br>![Runner output: VULNERABLE #5 SQL injection via pagination](images/Dallin/luis-attack4-sqli-pagination.png) |
| Corrections | **Recommended:** Validate and cast `limit` and `page` to integers (with sane bounds), and pass them as bound parameters rather than string-interpolating them into the SQL. |
| Command | `curl -s "https://pizza-service.hazor25.click/api/franchise?limit=1%20UNION%20SELECT%201,2&page=0"` |

#### Attack 5

| Item | Result |
|------|--------|
| Date | 12-07-26 |
| Target | `https://pizza-service.hazor25.click` |
| Classification | Security Misconfiguration |
| Severity | 2 |
| Description | **Confirmed vulnerable.** A malformed request (invalid JSON body / wrong field type) to an endpoint causes the default error handler to return the error `stack`, leaking file paths, library versions and SQL fragments. The pentest runner (`node pentest/run.js 9`) reported `VULNERABLE #9 — Error response leaked a stack trace.` Non-destructive. |
| Images | **Runner** (VULNERABLE #9 — "Error response leaked a stack trace."):<br>![Runner output: VULNERABLE #9 error response leaks a stack trace](images/Dallin/luis-attack5-stacktrace.png) |
| Corrections | **Recommended:** In the error handler, return a generic message (and status) to the client and never include the `stack` or raw SQL error; log the full details server-side only. Ensure `NODE_ENV=production` so framework stack traces are not exposed. |
| Command | `curl -s -X PUT https://pizza-service.hazor25.click/api/auth -H 'Content-Type: application/json' -d '{"email":{"bad":"type"},"password":"x"}'` |



## Combined summary of learnings

We both favored different strategies of attacking/penetrating each others sites but generally had successes with some bigger than others. I learned that it is important to not exclusively test verification by means of manual frontend iteraction because, although it may be niche and unfamiliar to interact with websites through CLI, it is still a valid manner of connection and as such still capable of inducing harm. We also learned about the importance of sanitizing inputs as inputs crazy and deceptive inputs may have interactions with certain tech stacks that are unpredictable and may harm the site and thus users.

## Partner rated at https://pizza-factory.cs329.click/
5 Stars
