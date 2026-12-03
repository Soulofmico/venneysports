# Session log · Thursday, December 3, 2026 (America/Chicago, CST)

This note records the v22.8.54 HTML ship. It does not change the app. No invite-code value, secret value, or API key is written here.

## v22.8.54 shipped live

- **Commit:** [`5c421153a4cf0faaf9d2b1c8518713f6ac32432f`](https://github.com/Soulofmico/venneysports/commit/5c421153a4cf0faaf9d2b1c8518713f6ac32432f) on `main` (Thu Dec 3, 2026 · 3:53 PM CST).
- **Message:** `v22.8.54: profile sign-in banner, shortened privacy notice, keep signed in, first-run gate timeout`.
- **File:** only `index.html` (same method as the v22.8.53 ship: GitHub `push_files`, so the HTML is not entity-decoded). The changelog PDF was not part of this commit (the connector cannot take it). CHANGELOG.md, this session note, and `docs/v22_8_54_NOTES.md` were pushed in a following docs commit.
- **index.html md5:** `c75aa806f8b013b412055de354941c0b` (2,148,035 bytes). This is the hash the security review cleared. A later favorites logo-URL escaping fix (F1) is still scheduled; it is not in this file.
- **Hosting-only:** functions, Firestore rules, and `firebase.json` were not changed. The existing `CNAME` file (`venneysports.com`) was left in place (it was not included in the HTML commit).
- **Rollback for the HTML, if needed:** `/workspace/vs-v53/index.html`, md5 `5d73458fb15feb562a18dd838f85af52` (v22.8.53, commit `8e8fc093f9b762bca02fed2b156b2de87b0c0e4e`).
- **PAYWALL_ENABLED** stays false.

What is in the HTML: signed-out Edit Profile sign-in banner; shortened first-run privacy notice with an in-app Privacy Policy link; favorite-teams pop-up only until the user has picked (local or synced); Keep me signed in (default on, Firebase local persistence); 21+ / privacy gates wait up to 5 seconds for auth or first sync, then fail closed from local `vs_ack` / `vs_consent`; hung `setPersistence` times out in 8 seconds.

v22.8.53 had shipped earlier the same day ([`8e8fc093f9b762bca02fed2b156b2de87b0c0e4e`](https://github.com/Soulofmico/venneysports/commit/8e8fc093f9b762bca02fed2b156b2de87b0c0e4e), 11:37 AM CST) and is replaced by v22.8.54.

## Not done in this ship (by design)

- No Cloud Functions deploy, no Firestore or Storage rules change, no `firebase.json` change.
- F1 (favorites logo-URL escaping) is not in this build.
- TERMS_VERSION was not bumped. Privacy Policy and Terms wording were not edited.
