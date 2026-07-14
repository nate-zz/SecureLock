# Reporting

The report is the product. It gets read by someone who wants to fix things fast, so: ranked worst-first, every item real and located, every item with a fix. No padding.

## Severity model

Rank by **what an attacker actually gains**, factoring reachability — not by the textbook class of the bug.

- **Critical** — remote account/data compromise with little effort, or a live secret already committed/shipped. Exposed working credential, auth bypass, SQLi on a reachable endpoint, IDOR exposing all users' data, ATS-off + no pinning on an auth API shipping in the store build.
- **High** — serious but needs a condition: stored XSS behind login, SSRF to internal services, weak password hashing, a secret in a private-repo backend file (still rotate).
- **Medium** — real weakness, limited blast radius or harder to hit: missing security headers, verbose errors leaking internals, sensitive data in `UserDefaults`, missing rate limit on login.
- **Low** — hardening gaps, defense-in-depth: missing `SameSite`, over-broad entitlement, pasteboard exposure of non-critical data.
- **Info** — not exploitable but worth noting: outdated dep with no reachable CVE, a Firebase web key flagged then cleared, a debug flag that's actually server-gated.

When reachability is uncertain, say so and rank at the lower bound — don't inflate.

## Finding format

```
[SEVERITY] Short title
Location:  path/to/file.ext:line  (+ others if it recurs)
Surface:   web-client | web-backend | ios | repo/history
Risk:      An attacker who <does X> can <achieve Y>.   ← concrete, plain language
Evidence:  the specific code/config, secret MASKED (sk_live_…abcd)
Fix:       the exact change — which call, which config, which flag.
           For a leaked secret: (1) rotate now — assume compromised;
           (2) purge from git history / rebuild the artifact.
```

## Report shape

1. **Scope & coverage** — one paragraph: what was audited (surfaces, stack, deployment), what catalogs ran, and what was explicitly *not* covered (e.g. "no live-traffic testing; static review only"). Honesty about coverage is part of the deliverable.
2. **Summary count** — findings by severity (e.g. `2 Critical · 1 High · 3 Medium`). Lead with the Criticals in one line each.
3. **Findings** — full format above, Critical → Info.
4. **Clean areas** — briefly, what you checked and found solid. Tells the reader the audit was real, not just a list of hits.

## Rules

- **Mask every secret.** Never echo a full live credential, even in "evidence." First/last few chars only.
- **No exploit weaponization.** Explain reachability and impact; don't hand over a runnable attack against a live third-party system or a data-exfil script.
- **A clean report is a valid result.** If nothing survived verification, say so, show coverage, and stop. Don't manufacture Lows to look thorough.
- **Every finding is actionable.** If you can't state a concrete fix, you don't understand the finding well enough to report it yet.
