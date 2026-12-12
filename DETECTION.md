# Detection notes for CVE-2026-150674 and CVE-2026-150675

Source: [HOL writeup](https://hol.org/blog/better-auth-150674-account-takeover). Defensive audit ideas only.

## Email OTP password resets (CVE-2026-150674)

- Review password resets made through email one-time codes.
- Look for resets where the address used to start the reset differs slightly from the account's known address, for example by an accent or other diacritic.
- Investigate each match to establish whether there was unauthorized access.
- Check whether your database collation is insensitive to diacritics. That is the condition the flaw depends on.

## Electron token sessions (CVE-2026-150675)

- If 2FA is enabled, review sessions created through the Electron token endpoint.
- Terminate sessions that appear to predate successful completion of 2FA.

## Limits

- Stored data cannot reliably separate an attacker's reset or session from a legitimate one. Combine the review with secret rotation and out-of-band resets for high-value accounts.
