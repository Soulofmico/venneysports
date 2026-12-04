# Session log · Thursday, December 3, 2026 (America/Chicago, CST)

This note records the v22.8.55 HTML ship. It does not change the app. No invite-code value, secret value, or API key is written here.

## v22.8.55 shipped live

- **Commit:** [`f5366667b0b33a02fec2813cfa1a2f21117d6a55`](https://github.com/Soulofmico/venneysports/commit/f5366667b0b33a02fec2813cfa1a2f21117d6a55) on `main` (Thu Dec 3, 2026 · 7:58 PM CST).
- **Message:** `v22.8.55: live-odds refresh on the game page, Fresno State and college logos, injury and weather security follow-ups`.
- **File:** only `index.html` (same method as the v22.8.54 ship: GitHub `push_files`, so the HTML is not entity-decoded). Local `VenneySports.html` and `v22_8_55.html` are byte-identical copies of this file but were not included (v22.8.54 also shipped only `index.html`). The changelog PDF was not part of this commit (the connector cannot take it byte-safely); it stays in `docs/` locally.
- **index.html md5:** `1f7f6446bf448c2d522dd489028b0ff2` (2,233,168 bytes). This is the hash the security review cleared. The durable copy is `/workspace/outbox/sec_review/cleared_builds/v22_8_55_1f7f6446.html`. The GitHub blob is byte-identical.
- **Hosting-only:** functions, Firestore rules, and `firebase.json` were not changed. The existing `CNAME` file (`venneysports.com`) was left in place (it was not included in the HTML commit). `TERMS_VERSION` stays `2026-12-03`.
- **Docs follow-up:** CHANGELOG.md, `docs/v22_8_55_NOTES.md`, this session note, `changelog-work/gen.py`, and `changelog-work/changelog.html` are pushed in a following docs commit.
- **Rollback for the HTML, if needed:** live v22.8.54, commit [`5c421153a4cf0faaf9d2b1c8518713f6ac32432f`](https://github.com/Soulofmico/venneysports/commit/5c421153a4cf0faaf9d2b1c8518713f6ac32432f), md5 `c75aa806f8b013b412055de354941c0b` (`/workspace/vs-v54/index.html`). Earlier cleared v22.8.55 candidate copy: `/workspace/outbox/sec_review/cleared_builds/v22_8_55_77084b18.html`, md5 `77084b18363f1d771d9a10d31ee9bd92`.
- **PAYWALL_ENABLED** stays false.

What is in the HTML: game-day weather and conditions research on NFL/NCAAF game pages; injury report tabs and season averages; on-open and 10-minute visible live-odds refresh with a Refresh button and clearer banners; college logos (including “Fresno State” / “Fresno St” → ESPN id 278, plus an initials badge when no logo exists); injury-report request cap and safer ESPN ids/logo URLs; weather league-cache prune.

v22.8.54 had shipped earlier the same day ([`5c421153a4cf0faaf9d2b1c8518713f6ac32432f`](https://github.com/Soulofmico/venneysports/commit/5c421153a4cf0faaf9d2b1c8518713f6ac32432f), 3:53 PM CST) and is replaced by v22.8.55.

## Not done in this ship (by design)

- No Cloud Functions deploy, no Firestore or Storage rules change, no `firebase.json` change.
- TERMS_VERSION was not bumped.
- The changelog PDF was not pushed.
