# CVE-2026-150674 and CVE-2026-150675: Better Auth account takeover flaws (defensive notes)

Defensive companion to the HOL writeup: **[CVE-2026-150674 and CVE-2026-150675: Better Auth takeover flaws](https://hol.org/blog/better-auth-150674-account-takeover)**

This repository contains no exploit code or reproduction steps. It summarizes the public advisories and the fix and audit steps from the HOL post.

## Summary

| Field | Value |
| --- | --- |
| CVEs | CVE-2026-150674 (email OTP password reset), CVE-2026-150675 (Electron plugin 2FA bypass) |
| Product | Better Auth (`better-auth` and `@better-auth/*` packages) |
| Fixed versions | 1.7.16 stable, 1.8.0-beta.5 beta (released November 3, 2026) |
| Severity | CVE-2026-150674: CVSS v4 9.1, CWE-289, VulnCheck as CNA |
| Known exploitation | The HOL post covers how to audit for it; apps that stayed current in November were already fixed |

- **CVE-2026-150674:** with a database collation that ignores diacritics, a password reset by email one-time code could be requested for an accented variant of a victim's address and the code would go to the wrong person.
- **CVE-2026-150675:** when the `electron()` plugin ran before `twoFactor()`, a desktop auth code could be issued before the second factor was completed. The fix ties the code to the browser session so it is rejected once that session is removed.

## What to do now

1. Upgrade `better-auth` and every `@better-auth/*` package to the same fixed version (1.7.16, or 1.8.0-beta.5 on beta) and redeploy.
2. If you ran an affected Electron plugin, rotate the auth secret and all social provider client secrets. This invalidates existing sessions and one-time codes.
3. Audit past email OTP password resets and Electron token sessions, as described in [DETECTION.md](DETECTION.md).

See [MITIGATION.md](MITIGATION.md) for the full list.

## How HOL Guard helps

AI coding agents install dependencies, edit configuration, and pin versions on your behalf. HOL Guard sits between the agent and your machine and checks risky steps before they run, such as adding or keeping a dependency version with a known critical CVE. Guard can flag or block the step that pulls in an affected Better Auth version, so you can review it first.


- Download HOL Guard (free and open source): https://hol.org/guard/install

## References

- HOL writeup: https://hol.org/blog/better-auth-150674-account-takeover


Maintained by [Hashgraph Online (HOL)](https://hol.org).
