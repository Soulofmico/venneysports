# v22.8.54 (shipped live · Thu Dec 3, 2026 · 3:53 PM CST)

Shipped live to GitHub Pages on Thu Dec 3, 2026 at 3:53 PM CST. Commit [`5c421153a4cf0faaf9d2b1c8518713f6ac32432f`](https://github.com/Soulofmico/venneysports/commit/5c421153a4cf0faaf9d2b1c8518713f6ac32432f) on `main` is the live `index.html`, md5 `c75aa806f8b013b412055de354941c0b` (2,148,035 bytes). Hosting-only: functions, Firestore rules, and firebase.json were not changed. The CNAME file was left in place.

- Current index.html md5: `c75aa806f8b013b412055de354941c0b` (2,148,035 bytes)
- Previous candidate builds kept (not shipped filenames): `/workspace/vs-v54/prev_index_29c2a569.html` (md5 `29c2a56907e9f934f58cf7980409bda1`, 2,146,691 bytes; the build the security bot rejected), `/workspace/vs-v54/prev_index_f94dbf04.html`, `/workspace/vs-v54/prev_index_506cb387.html`, and `/workspace/vs-v54/prev_index_e5ea0015.html`
- Rebuilt with `python3 src/build.py --skip-scores --skip-injuries --skip-tennis`
- TERMS_VERSION stays `2026-12-03` (not bumped)
- Privacy Policy and Terms wording were not edited
- The favorites logo-URL escaping fix (F1) is **not** in this build and remains scheduled

## What changed

### 1. Signed-out Edit Profile banner

When a signed-out user opens Edit Profile, a large card sits at the very top of the sheet:

- Heading: “Sign in to save your profile”
- One short line: “Your profile, bets and settings sync across devices”
- Two big buttons: **Sign in** (primary) and **Create account**, which close the sheet and open the existing sign-in / create-account modal

The small sign-in link at the bottom of the sheet is unchanged. Signed-in users do not see the banner. English and Spanish strings: `pe.signInTitle`, `pe.signInBody`, `pe.signIn`, `pe.createAccount`. The banner is also held back while a session is still restoring, so it cannot flash and then disappear.

### 2. First-run privacy screen wording, then shortened with a policy link

On the first-run data notice, every mention of “Google Firebase” (and “Google Cloud” naming the backend on that same screen) was replaced with “our cloud provider” / “nuestro proveedor de nube”. The live-odds line is “our own cloud server” / “nuestro propio servidor en la nube” (was “our own Google Cloud server”). The Spanish sign-in phrase in that earlier service text is “inicio de sesión con Google”. The notice still discloses that outside services may see your IP address, and that the cloud provider handles sign-in, account data, Community, Reviews, profile photos and optional push. “Google sign-in” remains the name of the Google button, not the backend.

The long per-service bullet list was then removed from the notice and replaced with a short paragraph and a tappable in-app link:

- EN short: “Our service providers may see your IP address and basic request details.”
- EN link: “See the full list of services and what each one sees”
- ES short: “Nuestros proveedores de servicios pueden ver tu dirección IP y datos básicos de la solicitud.”
- ES link: “Consulta la lista completa de servicios y qué ve cada uno”

The link calls the existing `openLegal('privacy')` path (via `openConsentPrivacy()`), opens above the notice, and scrolls to “Third-party services” / “Servicios de terceros”. Closing the policy returns to the notice; Accept is still required. Account / Community / Reviews (yours2), sportsbook-link terms, 21+ and 1-800-GAMBLER, and the Accept flow are unchanged. The Privacy Policy already contained the full breakdown, so the policy pages were not edited.

### 3. Favorite-teams pop-up only until the user has picked

The first-run / after-signup favorite-teams pop-up now shows only if the user has not picked favorites yet. A non-empty favorites list (sports or teams) or the persisted `vs_fav_welcome_done` flag suppresses it. Saving picks marks the flag, so clearing favorites later does not bring the pop-up back. Skip already marked the flag and still does (no re-nag). `vs_favorites` and `vs_fav_welcome_done` were added to the account sync key list so saved picks follow the signed-in account to a new device. The pop-up waits while auth is starting or a signed-in sync is still pending, so it cannot flash before synced favorites load; when sync applies, arriving picks hide it.

### 4. Keep me signed in, and no repeat pop-ups once signed in

Firebase Auth was already using `Persistence.LOCAL` on init. That stays the default. The sign-in and create-account screens now have a **Keep me signed in** checkbox (default checked; EN “Keep me signed in”, ES “Mantener la sesión iniciada”). Checked uses Firebase local persistence (survives reload and browser restart on the same origin). Unchecked uses session persistence (signed in until the browser session ends). The preference is stored as `vs_keep_signed_in` = `1` or `0` only — no tokens or passwords are stored by the app. Persistence is applied through the Firebase SDK (`setPersistence`) before email, password, or Google sign-in.

`onAuthStateChanged` still restores the user on reload when persistence is local, on the **same origin**. Auth state is per-origin, so someone who signed in on `soulofmico.github.io` must sign in again on `venneysports.com` (once). After they sign in on venneysports.com with Keep me signed in checked, reloads on that origin stay signed in.

The 21+ gate and first-run privacy notice wait until auth is ready, and if the user is signed in they also wait for the first sync, so those screens cannot flash during session restore. Acceptance (`vs_ack` and `vs_consent`) is still written to localStorage for the current TERMS_VERSION (`2026-12-03`, not bumped). Those two keys were also added to the existing `VS_SYNC_KV` list (kvJson only; no new Firestore fields or rules). A signed-in user who already accepted on this device is never re-prompted. On a new device the notice is shown once if the account has no synced acceptance yet (required); if sync brings a matching acceptance, the notice is not shown.

Signed-in users (and sessions that are still restoring) do not see the Edit Profile sign-in card, the Account “Sign in / Create account” buttons, or the favorite-teams pop-up (the last of those was already fixed in this candidate).


### 5. Security-bot fixes on the rejected 29c2a569 build (not deployed)

B1 (medium): `vsAuthRestorePending()` now stops waiting after 5 seconds from start-up (`VS_AUTH_RESTORE_WAIT_MS`). If Firebase init never finishes or the first signed-in sync hangs, the 21+ gate and privacy notice are shown from what is stored on the device (`vs_ack` / `vs_consent`). The gates fail closed (shown), not open. A deadline timer re-checks at 5 s so a hung init still surfaces the gate. When auth or sync later settles, the existing hook hides the notice if a signed-in user's synced acceptance arrives (same pattern as the favorite-teams pop-up). Even in that timeout path, a signed-in user (or any session) that already has vs_ack / vs_consent on the device is never asked again: the 21+ gate, privacy notice, and Edit Profile sign-in card stay hidden. The gate is shown after 5 s only when those records are missing.

B2 (low): `VSAuth.setPersistence(...)` on email and Google sign-in is wrapped in `caTimeout` for 8 seconds (`CA_PERSIST_MS`). A hang no longer leaves the button on “Working…” / “Waiting for Google…”; the existing “This is taking too long. Check your connection and try again.” error is shown.

A1 (low/info, documented only — behavior not changed): On a shared device, `vs_ack` and `vs_consent` stay in localStorage after sign-out (unless the user chooses “Sign out and clear this device”). Those keys are in the existing `VS_SYNC_KV` list. If the next person signs in to an account that has no cloud acceptance yet, the previous person's local ack/consent can be uploaded into that new account (last-writer-wins kvJson, same as the other synced keys). This is accepted and unchanged.

## Tests (local, no deploy)

- `node scripts/smoke_after_ship.js` — 10/10
- `node /workspace/vs-test/v22_8_54_i18n_keys_test.js` — 12/12
- `node /workspace/vs-test/v22_8_54_profile_signin_banner_test.js` — 30/30
- `node /workspace/vs-test/v22_8_54_consent_wording_test.js` — 18/18
- `node /workspace/vs-test/v22_8_54_favorites_welcome_test.js` — 12/12
- `node /workspace/vs-test/v22_8_54_keep_signed_in_test.js` — 17/17
- `node /workspace/vs-test/v22_8_54_auth_stall_test.js` — 10/10 (hung init: 21+ gate at 5389 ms; hung first sync: 21+ gate at 5348 ms; hung setPersistence: error at 8007 ms email / 8005 ms Google)

Screenshots: `screenshots/v22_8_54_profile_signed_out_375.png`, `screenshots/v22_8_54_profile_signed_in_375.png` (and `_sheet` crops), `screenshots/v22_8_54_privacy_screen_375.png` (and `_card` crop), `screenshots/v22_8_54_privacy_policy_from_link_375.png`, and `screenshots/v22_8_54_signin_keep_375.png` / `_sheet` / `_es_375` (sign-in screen with the checkbox; the red “Sign-in couldn’t load” line is from the offline file:// screenshot run, not the live site).
