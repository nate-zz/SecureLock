# iOS app vulnerability catalog

For native iOS (Swift/ObjC) apps. The threat model: the `.ipa` is attacker-readable (anyone can unzip a shipped app), the device may be jailbroken, and the app talks to a network an attacker may control. Reachability here means "present in the shipped bundle / actual runtime behavior," not a lab exploit.

## Bundled secrets (overlaps secrets.md — check both)

- Anything compiled into the app ships to the attacker. `strings` on the binary, `plutil -p Info.plist`, and grep the source for API keys, tokens, signing secrets, hardcoded backend credentials. Client "secrets" are not secret — the fix is usually moving the privileged call server-side, not obfuscation.
- Hardcoded encryption keys / IVs in source defeat the encryption they guard.

## App Transport Security (ATS)

`Info.plist` → `NSAppTransportSecurity`:
- `NSAllowsArbitraryLoads = true` disables TLS enforcement app-wide → MITM. High. Per-domain exceptions are narrower but still justify each one.
- Exceptions lowering `NSExceptionMinimumTLSVersion` or allowing insecure HTTP loads.

## Insecure local storage

Sensitive data must not sit in world-readable-on-jailbreak stores:
- **`UserDefaults`** holding tokens, passwords, PII, or feature entitlements → it's a plist in the container, trivially read. Tokens/secrets belong in **Keychain**.
- Core Data / SQLite / plist files with unencrypted sensitive data.
- Caching sensitive API responses to disk (`URLCache`, image caches) or writing them to `Documents`/`tmp`.

## Keychain misuse

- Storing secrets with `kSecAttrAccessibleAlways` / `…AlwaysThisDeviceOnly` instead of `…WhenUnlocked(ThisDeviceOnly)` — readable when locked / over backup.
- Missing `ThisDeviceOnly` on items that shouldn't migrate to a new device via backup.

## Network & trust

- No certificate/public-key pinning for high-value APIs (auth, payments) where the threat model warrants it — pair with the ATS finding.
- Custom `URLSession` delegate that blindly trusts server certs (`.performDefaultHandling` bypass, accepting any `SecTrust`) → defeats TLS.
- Sensitive data in URL query strings (logged by proxies/servers) instead of bodies/headers.

## URL schemes & universal links

- Custom URL scheme (`CFBundleURLSchemes`) that performs privileged actions from parameters without validating the caller → any app can invoke it (scheme hijacking, since schemes aren't unique).
- Universal Links / deep links that trust unvalidated parameters (open-redirect / injection into a webview).

## WebViews

- `WKWebView` loading remote content with `javaScriptEnabled` and a JS bridge exposing native functions to untrusted pages.
- Loading `http://` or user-controllable URLs; `allowFileAccessFromFileURLs`.

## Entitlements & capabilities

- Over-broad entitlements: unused capabilities, wildcard associated domains, App Groups sharing more than needed, background modes not actually used (review surface + App Review risk).
- `get-task-allow = true` in a **release** build → debugger can attach to the shipped app. Should be false outside dev.

## Leaks through platform features

- **Logging**: `print`/`NSLog`/`os_log` of tokens, PII, or full responses — readable via Console/sysdiagnose.
- **Pasteboard**: copying secrets/OTPs to the general pasteboard (other apps read it); use `.setItems` with expiry / local-only where possible.
- **Snapshot**: sensitive screens not obscured on backgrounding → the app-switcher snapshot caches them.
- **Backup**: sensitive files not excluded from iCloud/iTunes backup (`isExcludedFromBackup`) when they shouldn't leave the device.
- **Third-party SDKs**: analytics/ads/crash SDKs auto-capturing screen contents, pasteboard, or network bodies.

## Verify

Confirm the setting in the *shipped* config (release `Info.plist`/build settings, not a debug variant), and confirm sensitive data actually flows into the insecure store/log/scheme. A `UserDefaults` write of a non-sensitive UI preference is not a finding — trace what's stored.
