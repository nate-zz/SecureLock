# SecureLock

**Adversarial security audit for apps you're about to ship.** A Claude skill that hunts the two things that actually get people owned — secrets that leaked into the repo or the app bundle, and vulnerabilities that are genuinely reachable in production — then *verifies every finding before it tells you about it*. Web apps and iOS apps. No 400-line report of regex hits. Ranked, real, fixable.

Built by [@the.jacked.dev](https://github.com/nate-zz). Free. MIT.

## What it does

Point it at your codebase before you deploy or open-source it. It runs in four phases:

1. **Scope** — detects your surfaces (web backend / web client / iOS), maps what ships to the client vs. what stays server-side, and notes what's actually deployed. It won't lecture you about ATS on a Django API.
2. **Sweep** — runs the catalogs that apply: exposed secrets & out-of-place sensitive info (incl. **git history** and **built artifacts**, not just your working tree), web vulns (injection, broken access control, auth/session, SSRF, CORS, dep CVEs), iOS vulns (ATS, insecure storage, Keychain misuse, bundled secrets, URL-scheme hijacking, entitlements, backup/pasteboard/log leaks).
3. **Verify — adversarially.** Every candidate has to survive three questions: is it *real* (read the code path, not the pattern), is it *reachable* in the deployed app, and what's the *actual* impact. Guesses die here. That's the whole point.
4. **Report** — severity-ranked worst-first, each finding with `file:line`, a plain-English "an attacker who X can Y," and the exact fix. Secrets get masked and come with rotate-and-purge instructions, because deleting the line doesn't un-leak the key.

## What it won't do

It's a **defensive** tool. It finds weaknesses and explains how to close them. It does not write working exploits against live third-party systems, exfiltrate data, or help you audit code you don't own. First thing it does is confirm the target is yours or authorized.

## Install

Drop it into your Claude skills directory:

```sh
git clone https://github.com/nate-zz/SecureLock.git ~/.claude/skills/securelock
```

Or add it to a single project at `.claude/skills/securelock/`.

Then, in Claude Code:

```
/securelock
```

…or just ask: *"audit this repo for security issues before I deploy,"* *"check for leaked secrets,"* *"security-review the iOS app."*

## Layout

```
SKILL.md               the audit method (scope → sweep → verify → report)
references/
  secrets.md           exposed secrets + sensitive info, incl. history & bundles
  web.md               web app vulnerability catalog
  ios.md               iOS vulnerability catalog
  reporting.md         severity model + finding format
```

## The one rule

A security report full of maybes trains you to ignore it. SecureLock would rather hand you three findings it's sure about than thirty it isn't.
