# Session log · Thursday, December 3, 2026 (America/Chicago, CST)

This note records the v22.8.53 HTML ship and the same-day domain, secret, and invite work. It does not change the app. No invite-code value, secret value, or API key is written here.

## v22.8.53 shipped live

- **Commit:** [`8e8fc093f9b762bca02fed2b156b2de87b0c0e4e`](https://github.com/Soulofmico/venneysports/commit/8e8fc093f9b762bca02fed2b156b2de87b0c0e4e) on `main` (Thu Dec 3, 2026 · 11:37 AM CST).
- **Message:** `v22.8.53: follow fix, Tester removal, dropdowns, favorites, odds quota fix`.
- **File:** only `index.html` (same method as the v22.8.52 ship: GitHub `push_files`, so the HTML is not entity-decoded). CHANGELOG.md and the changelog PDF were not part of that commit.
- **index.html md5:** `5d73458fb15feb562a18dd838f85af52` (2,136,124 bytes). This is the hash the security review cleared. A later favorites logo-URL escaping fix (F1) is scheduled for v22.8.54; it is not in this file.
- **GitHub Pages:** build run 90 (`pages build and deployment`) finished successfully at 11:38:00 AM CST. A cache-busted fetch of https://soulofmico.github.io/venneysports/ at 11:38:14 AM CST matched the local file byte-for-byte (same md5 and size, contains `v22.8.53`, no HTML-entity corruption).
- **Firestore rules:** rules r4 were **not** published. The live app stays on rules r3. Firebase Storage stays on rules v44. Cloud Functions already deployed from the earlier v22.8.52 work were not republished as part of the HTML ship.
- **PAYWALL_ENABLED** stays false.

What is in the HTML: Tester role, badge, and card removed (Founding Tester stays); clearer follow and invite-admin errors; Subscription pricing/refund and Loyalty sections as closed-by-default dropdowns; favorite-team logos, in-place taps, and Save/Edit; stale odds-quota self-heal on refresh and on version change.

v22.8.52 had shipped earlier the same morning ([`66ec67552262a4624b196ca2812bf8f63373b2a1`](https://github.com/Soulofmico/venneysports/commit/66ec67552262a4624b196ca2812bf8f63373b2a1), 4:23 AM CST) and is replaced by v22.8.53.

Rollback for the HTML, if needed: the v22.8.52 file, md5 `10fb38e83a3c99ba7ee38fa7d96fbba2`. Rules do not need a rollback because r4 was not published.

## Owner secret reset and invite codes

Invite-code creation was failing until the owner secret was rotated and the owner functions were redeployed:

- The `OWNER_UID` secret was reset (new **version 2**). The secret value is not recorded here.
- The seven owner Cloud Functions were then redeployed so they pick up that version: `ownerCreateInviteCode`, `ownerSetInviteActive`, `ownerDeleteInviteCode`, `ownerSetMember`, `ownerSetMemberContact`, `ownerLookupMember`, and `ownerListAudit`.
- After that redeploy, the first invite code was created successfully. **The code value is not recorded in this file or in the changelog.**

## venneysports.com

The custom domain was wired to the same GitHub Pages site:

- **GoDaddy DNS:** apex A records for `venneysports.com` point at the GitHub Pages addresses `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`. `www` is a CNAME to `soulofmico.github.io`.
- **GitHub Pages:** a `CNAME` file for `venneysports.com` was pushed in commit [`ae986d19579d3cda22b86cfaa7eaab84c40f162a`](https://github.com/Soulofmico/venneysports/commit/ae986d19579d3cda22b86cfaa7eaab84c40f162a) (Thu Dec 3, 2026 · 11:56 AM CST). Enforce HTTPS is ticked.
- **Firebase Authentication:** authorized domains now include `venneysports.com` and `www.venneysports.com` (in addition to the existing GitHub Pages host).
- **Callables:** CORS for the new domain was verified OK.

## Known open issue

Sign-in on `venneysports.com` still shows **Cloud sync isn't turned on yet**. The suspected cause is an API key HTTP referrer restriction in Google Cloud Console that does not yet allow `https://venneysports.com/*` and `https://www.venneysports.com/*`. This needs to be checked and, if confirmed, updated in the Console. It is not an app-code change in v22.8.53, and it was not treated as a callable CORS problem (CORS for the new domain already checked out).

## Not done in this session (by design)

- No rules r4 publish, no other Firebase rules or Storage changes.
- No change to `index.html` or other app code after the 11:37 AM CST ship (the CNAME commit is a domain file only).
- This documentation update is local to the `/workspace/vs-v53` tree and is not pushed to GitHub in this step.
