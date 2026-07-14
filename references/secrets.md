# Secrets & out-of-place sensitive info

Run this on **every** audit, every surface. The question is always the same: *is something that should be secret sitting somewhere an attacker can read it?* Attacker-readable = public repos, git history, client JS bundles, iOS `.ipa` contents, source maps, error responses.

## Where to look (not just the working tree)

A working-tree grep misses the two places secrets leak most:

- **Git history.** A key deleted in a later commit is still in history and still valid until rotated.
  `git log -p -S'BEGIN PRIVATE KEY'` · `git log --all --full-history -- '*.env'` · scan with `gitleaks detect` / `trufflehog git file://.` if available.
- **Built/shipped artifacts.** The repo can be clean while the *bundle* leaks. Grep `dist/`, `build/`, `.next/`, source maps (`*.map`), and for iOS the compiled `.app`/`.ipa` (`strings`, `plutil -p` on plists). Anything a `NEXT_PUBLIC_`/`VITE_`/`EXPO_PUBLIC_`/`REACT_APP_` prefix touches is compiled into client code — treat as public.

## What to grep for

High-signal patterns (tune to the stack):

- **Provider key formats**: `sk_live_`, `sk_test_`, `rk_live_` (Stripe) · `AKIA[0-9A-Z]{16}` (AWS access key) · `AIza[0-9A-Za-z_\-]{35}` (Google) · `ghp_`/`gho_`/`github_pat_` (GitHub) · `xox[baprs]-` (Slack) · `SG.` (SendGrid) · `re_` (Resend) · `-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----` · JWT `eyJ...` with three dot-segments.
- **Generic assignments**: `(api[_-]?key|secret|token|password|passwd|pwd|private[_-]?key|access[_-]?key|client[_-]?secret)\s*[:=]\s*['"][^'"]{8,}` — then read each hit; most are `= process.env.X` (fine) and a few are literals (not fine).
- **Connection strings**: `postgres://user:pass@`, `mongodb+srv://`, `redis://:pass@`, `amqp://` with inline credentials.
- **Cloud/service config**: `.aws/credentials`, `serviceAccount*.json` (GCP), `.npmrc` with `_authToken`, `firebase` config with `apiKey` (note: Firebase web keys are *designed* to be public — verify before flagging; the real risk is missing security rules, not the key).

## Files that shouldn't be in the repo at all

- `.env`, `.env.local`, `.env.production` (as opposed to `.env.example`) — and confirm `.gitignore` actually covers them. Check `git ls-files | grep -E '\.env($|\.)'` — gitignore doesn't retroactively untrack.
- `*.pem`, `*.key`, `*.p12`, `*.mobileprovision`, `*.keystore`, `id_rsa`, `*.pfx`.
- Database dumps, `*.sqlite` with real data, backup files, `*.log` with request/response bodies.

## Sensitive info that isn't a "key"

Out-of-place sensitive data the user asked about — beyond credentials:

- **PII in the repo**: real user emails/phones/addresses in seed data, fixtures, or logs. Test data should be synthetic.
- **Internal URLs / infra detail**: staging hosts, internal IPs, admin panel paths, S3 bucket names hardcoded in client code.
- **Debug backdoors**: `if (email === 'admin@…') bypass`, hardcoded test OTP `123456`, `DEBUG`/`devMode` flags that disable auth and can be set client-side.
- **Verbose telemetry**: analytics/crash SDKs configured to capture full request bodies, tokens in breadcrumbs, or console logging of auth responses.

## Verify before reporting

- Read the value. `process.env.X`, a placeholder (`your-key-here`, `xxxx`), or an obviously-public key (Firebase web API key, Sentry public DSN) is **not** a leak — confirm which it is.
- Determine reachability: committed to a **public** repo or shipped in a **client bundle** → Critical. Backend-only file in a private repo → still a finding (rotate + move to env) but lower.
- For any real committed/shipped secret, the report must say **rotate + purge history**, not just "delete the line."
