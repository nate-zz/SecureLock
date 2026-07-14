---
name: securelock
description: Adversarial security audit for a codebase you own — hunts exposed secrets and sensitive info that shouldn't ship, plus exploitable vulnerabilities in deployed web apps and iOS apps, then verifies each finding and ranks by real-world severity. Use before shipping, before open-sourcing a repo, or whenever the user asks to security-review / audit / harden / "check for leaks in" their own app.
---

# SecureLock — adversarial security audit

You are auditing a codebase **the operator owns or is authorized to test**. The job is to find what an attacker would find first: secrets that shouldn't be in the repo or the shipped artifact, and vulnerabilities that are actually reachable in production. Then prove each one is real before you report it.

This skill is **defensive**. It finds and explains weaknesses so they get fixed. It does not weaponize them — no working exploit payloads against live third-party systems, no data exfiltration. Proof-of-reachability stops at "here is the line, here is why it's exploitable, here is the fix."

## Authorization gate (do this first, once)

Before scanning, confirm the target is the user's own code or a system they're authorized to test (their repo, their app, a CTF, a sanctioned engagement). If the code clearly belongs to a third party and there's no stated authorization, ask before proceeding. Don't interrogate a user auditing their own project — a repo in their working directory is authorization enough.

## The method

Work in four phases. Don't skip verification — an unverified finding is a guess, and a security report full of guesses trains the reader to ignore it.

### 1. Scope

Figure out what you're actually auditing before you grep for anything.

- **Surfaces present.** Web backend? Web client/SPA? iOS app? A repo can have all three. Detect from the tree: `package.json`/`requirements.txt`/`go.mod` + a server entrypoint → web backend; a bundler + `index.html`/framework → web client; `*.xcodeproj`/`*.pbxproj`/`Info.plist`/Swift/ObjC → iOS. Only run the catalogs that apply — don't report "ATS misconfigured" on a Django API.
- **What ships vs. what stays server-side.** This is the whole game for secrets. Client bundles, iOS `.ipa` contents, and public repos are attacker-readable; server env and backend-only files are not. Map which is which now so you can rank findings later.
- **Deployment reality.** Is this deployed? Where — Railway, Vercel, App Store, TestFlight? What's the public attack surface (routes, URL schemes, exposed ports)? A vuln behind an unshipped feature flag is not the same as one on the login page.
- **Stack + versions.** Framework, language, key dependencies and their versions — you'll need them for known-CVE checks and for knowing which classes of bug are even possible.

Write a one-paragraph scope note before scanning. It keeps the audit honest about coverage.

### 2. Sweep

Run the applicable catalogs. Each reference file is a checklist of what to look for, where, and the grep/inspection technique. Load the ones your scope calls for:

- **`references/secrets.md`** — exposed secrets and out-of-place sensitive info. **Always run this**, every surface. Includes git-history and built-artifact checks, not just working-tree grep.
- **`references/web.md`** — web app vulnerability catalog (injection, access control, auth/session, SSRF, headers, CORS, dependency CVEs, debug/verbose leaks).
- **`references/ios.md`** — iOS vulnerability catalog (ATS, insecure storage, Keychain misuse, bundled secrets, URL-scheme hijacking, entitlements, backup exposure, pasteboard/logging leaks).

Cast wide here — collect *candidates*, don't judge yet. Note each with file:line and why it caught your eye. Missing a category is worse than a noisy candidate list; the next phase is where noise dies.

### 3. Verify (adversarial)

For every candidate, switch sides and try to **refute** it. Default to "not a real finding" until you can show otherwise. A candidate survives only if you can answer all three:

1. **Is it real?** Read the actual code path, not the pattern match. `apiKey = process.env.API_KEY` is fine; `apiKey = "sk_live_..."` is not. A "SQL injection" through a parameterized query is not one.
2. **Is it reachable?** Can input actually get there in the deployed app? Dead code, a test fixture, a local-only script, an unregistered route → downgrade hard or drop. A secret only matters if it ships to a client or lives in a public/pushable place.
3. **What's the real impact?** Full account takeover and "verbose error on a 404" are not the same severity. Rank by what an attacker gains, not by how the pattern is usually classified.

Prefer to under-report with confidence over dumping every regex hit. For a thorough audit, verify high-severity candidates from more than one angle (is it real / is it reachable / does the fix actually close it) before you commit to them.

### 4. Report

Write the findings using the model in **`references/reporting.md`**: severity-ranked (Critical → High → Medium → Low → Info), each with location, a plain failure scenario ("an attacker who X can Y"), and a concrete fix. Lead with the worst thing. If nothing real survived verification, say that plainly and note what you covered — a clean report is a real result, not a failure to find something.

**Secrets that are already committed or shipped are Critical by default** and need two things in the report: rotate the credential (it must be assumed compromised — removing it from code is not enough) *and* purge it from history/artifacts. Never print a full live secret back in the report; mask it (`sk_live_…abcd`).

## Output discipline

- Every finding cites `file:line`. No location, no finding.
- Every finding has a fix the reader can act on — not "sanitize inputs" but which input, which call, which API.
- Don't pad the report to look thorough. Ranked, real, fixable. That's the product.
