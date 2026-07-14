# Web app vulnerability catalog

For deployed web backends and clients. Only flag what's **reachable in the deployed app** — a bug behind an unregistered route or a disabled flag is not a live vuln. Read the code path; don't report the pattern.

## Injection

- **SQL / NoSQL.** String-built queries with user input: `` `SELECT … WHERE id = ${req.params.id}` ``, `db.query("… " + input)`, Mongo `$where`/`{$gt: req.query.x}` passthrough. **Not** a finding if parameterized (`$1`/`?` placeholders, an ORM binding params). Trace the input to the sink.
- **Command / path.** `exec`/`spawn`/`system` with concatenated input; `fs.readFile(userPath)` without a whitelist → path traversal (`../../etc/passwd`).
- **Template / SSTI.** User input rendered as a template (`res.render` with user-controlled template, or `eval`-adjacent template engines).
- **XSS.** `innerHTML = userInput`, `dangerouslySetInnerHTML`, `v-html`, `document.write`, unescaped interpolation in a non-auto-escaping template. Trace whether the sink actually receives untrusted data and whether the framework auto-escapes.

## Broken access control (the #1 real-world web bug)

- **IDOR.** Endpoint takes an object id and doesn't check ownership: `GET /api/orders/:id` returns any order. Look for handlers that fetch by id from params/body without an `owner_id = currentUser` clause.
- **Missing authz on routes.** Auth middleware applied inconsistently — one route in a group forgets `requireAuth`. Admin/internal routes reachable without a role check.
- **Mass assignment.** `User.update(req.body)` letting a client set `role`/`isAdmin`/`credits`.
- **Forced browsing.** Admin panels, `/debug`, `/metrics`, `.git/`, `/actuator`, swagger/openapi UIs exposed in prod.

## Authentication & session

- Passwords: plaintext or fast-hash (`md5`/`sha1`/unsalted) instead of bcrypt/argon2/scrypt.
- JWT: `alg: none` accepted, signature not verified, secret weak/hardcoded, no expiry, sensitive claims trusted from an unverified token.
- Sessions: cookies missing `HttpOnly`/`Secure`/`SameSite`; predictable tokens; no rotation on privilege change; no server-side invalidation on logout.
- Reset/verify flows: tokens that don't expire, are guessable, or leak in URLs; user-enumeration via differing responses; no rate limit on login/OTP (credential stuffing / brute force).

## Server-side request forgery (SSRF)

Server fetches a user-supplied URL (webhooks, "import from URL", image proxies, link previews) with no allowlist → attacker hits internal services / cloud metadata (`169.254.169.254`). Flag any outbound request whose host comes from user input.

## Transport, headers, CORS

- HTTP endpoints in prod; missing HSTS; mixed content.
- Missing security headers: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options`/`frame-ancestors` (clickjacking), `Referrer-Policy`.
- **CORS**: `Access-Control-Allow-Origin: *` **with** `Allow-Credentials: true`, or reflecting the `Origin` header unchecked → any site can make authenticated requests. High-signal, commonly wrong.

## Dependencies & supply chain

- `npm audit` / `pip-audit` / `osv-scanner` for known CVEs in pinned versions — report only ones reachable from app code, at the CVE's real severity.
- Lockfile integrity; suspicious/typosquatted packages; postinstall scripts pulling remote code.

## Info leakage & misc

- Verbose errors: stack traces, SQL errors, framework debug pages (`DEBUG=True` in prod) returned to clients.
- Rate limiting absent on expensive/abuseable endpoints.
- File upload: no type/size limits, stored in web-servable path, executable extensions allowed.
- Open redirect: `res.redirect(req.query.next)` unchecked (phishing aid).
- Business-logic: negative quantities, price/qty tampering, race conditions on balance/inventory (money-adjacent flows deserve extra scrutiny).

## Verify

Trace input → sink for injection; confirm the missing check for authz; confirm the header/CORS combo in the actual response, not just config intent. Downgrade or drop anything you can't show is reachable in the deployed build.
