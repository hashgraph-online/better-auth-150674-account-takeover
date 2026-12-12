# Mitigation for CVE-2026-150674 and CVE-2026-150675

Source: [HOL writeup](https://hol.org/blog/better-auth-150674-account-takeover).

## 1. Upgrade everything together

- Upgrade `better-auth` and all packages starting with `@better-auth/` to 1.7.16 (stable) or 1.8.0-beta.5 (beta). They are published together, so keep the versions identical.
- Redeploy every instance.

## 2. Rotate secrets if the Electron plugin was in use

- The Electron plugin advisory also covers disclosure of the server auth secret and some social provider client secrets. Treat them as disclosed.
- Change the auth secret and all social provider client secrets. Expect all existing sessions and one-time codes to be invalidated.

## 3. Protect high-value accounts

- Where the audit in DETECTION.md shows signs of either issue, issue a password reset through an out-of-band channel, starting with high-value accounts.
