# VenneySports Development Changelog

> This is not a gambling site. This is a tracker app.

Every date below comes from the real GitHub commit history of [`Soulofmico/venneysports`](https://github.com/Soulofmico/venneysports) (`main`). Times are US Central Time (America/Chicago, CST in November).

| | |
|---|---|
| Total commits | **75** |
| Releases on GitHub | **41** (v8 to v22.8.6) |
| Day 1 (first commit) | Tue Nov 24, 2026 · 2:16 PM CST ([`093fa9e`](https://github.com/Soulofmico/venneysports/commit/093fa9eb2b436901709369f3f009afd4b4e8aabb)) |
| Latest release | Sun Nov 29, 2026 · 4:24 AM CST ([`96bfcf2`](https://github.com/Soulofmico/venneysports/commit/96bfcf212eb939003b0f0f3ee3c0e59e939852f4)) |
| Active days | 6 (Nov 24, Nov 25, Nov 26, Nov 27, Nov 28, Nov 29) |
| Current live version | **v22.8.6** |
| Live app | https://soulofmico.github.io/venneysports/ |
| Generated | Nov 29, 2026 · 4:24 AM CST |

## Releases (newest first)

### v22.8.6 · Sun Nov 29, 2026 · 4:24 AM CST
Community groups are now private, like group messaging, and have a host, moderators, and invites. Group posts live in the Firestore subcollection community_groups/{groupId}/posts, so only current members can read them, create them, or update likes and comments. The main Community feed query is unchanged and never includes group posts. Non-members see the group name, description, member list, and a Join button, but no posts; leaving a group hides its posts again. The group creator is the host. The host can invite, add a member by account ID, remove members, assign or remove moderators, and delete the group. Moderators can invite and remove regular members, but cannot delete the group, change the host, remove the host or another moderator, or assign moderators. Groups stay open for self-join and self-leave (the host cannot leave). Invites are stored in group_invites/{groupId_inviteeUid} and show up on the Groups view with a count; the invitee can accept (join and delete the invite) or decline. There is no public username directory, so invites and host adds use an account ID (Firebase UID), and you can also invite someone from their Community profile. Emails are never shown. Follow, the main feed, locked usernames, badges, and eight-tab navigation are unchanged. These features will not write in the cloud until the updated Firestore rules in docs/ACCOUNTS_SETUP.md are published in the Firebase console. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. Tests: headless Chromium at 360, 390 and 1280 with a simulated Firestore adapter, The Odds API blocked (0 credits). The Firestore emulator was not run (it requires Java, which is not available on the build machine); rules were reviewed carefully so member-only list queries on the posts subcollection stay within the rules. New Groups, privacy, role, and invite checks 44/44. Existing locked-username 13/13, community 14/14, signup-notify 27/27, Community-tab and badge 24/24, nav-gap 30/30.

Commit [`96bfcf2`](https://github.com/Soulofmico/venneysports/commit/96bfcf212eb939003b0f0f3ee3c0e59e939852f4) · _v22.8.6: private group posts, host and moderators, and invites_

### v22.8.5 · Sun Nov 29, 2026 · 4:08 AM CST
Community now has Groups and Follow. Signed-in users can create a group (name up to 40 characters, description up to 200), join or leave, and post inside a group they have joined. Group posts are visible to signed-in users and stay off the main Community feed. Tapping a name or avatar opens a small profile with the display name, existing role badge, followers and following counts, and a Follow or Unfollow button (you cannot follow yourself). Groups are stored in Firestore community_groups and follows in follows/{followerUid_followedUid}; group posts reuse community_posts with an optional groupId. New documents store UIDs and display names only — no emails, phone numbers, or other personal information. The existing Community feed, locked username, role badges, and eight-tab navigation are unchanged. The Group bets page is separate and untouched. These features will not write in the cloud until the updated Firestore rules in docs/ACCOUNTS_SETUP.md are published in the Firebase console; the app shows a short message if a write is denied for that reason. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. Tests: headless Chromium at 360, 390 and 1280 with a simulated Firestore adapter, The Odds API blocked (0 credits). New Groups and Follow checks 31/31. Existing community 14/14, signup-notify 27/27, Community-tab and badge 24/24, nav-gap 30/30.

Commit [`2ce5088`](https://github.com/Soulofmico/venneysports/commit/2ce5088dab259946deedc674f58b7b270d439ef4) · _v22.8.5: add Community groups and follow_

### v22.8.4 · Sun Nov 29, 2026 · 3:42 AM CST
New-account email alerts are now on. A public Web3Forms key is configured, so when a new account is created the operations inbox gets a message titled "New VenneySports signup" that says a new person signed up for the VenneySports app and includes the username, email, and signup time in US Central Time. The key is public by design (an alias for the inbox, not a secret) and no recipient address is stored in the app. The fire-and-forget Firestore signups/{uid} list and the rest of the signup path are unchanged; email or list failures still never block sign-up. The setup guide notes that the public Web3Forms key is configured. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. Tests: headless Chromium with a simulated auth adapter, The Odds API blocked (0 credits). Existing signup-notify checks 27/27.

Commit [`e279641`](https://github.com/Soulofmico/venneysports/commit/e279641923f6d53be5aac89f92903cf364465f1c) · _v22.8.4: turn on new-account email alerts with the public Web3Forms key_

### v22.8.3 · Sun Nov 29, 2026 · 3:38 AM CST
Bottom navigation labels no longer crowd each other. With eight tabs, the Community label could sit tight against Trends and More, especially when that tab was active (the active color made the word look heavier). All eight labels now share a slightly smaller even size (0.58rem at 430px and below, tighter on narrower phones), the same font weight when a tab is active or not, tighter letter-spacing, and equal flex columns with overflow clipped. Measured label boxes keep at least a 3px gap at 320, 360, 375, 390, 430 and 1280 widths, with Community active and inactive. Icons, theme, and the rest of the app are unchanged. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. Tests: headless Chromium at those six widths, The Odds API blocked (0 credits), 30/30 gap and active-state checks.

Commit [`5d8bddc`](https://github.com/Soulofmico/venneysports/commit/5d8bddc4f622ad0c13c759862d84171c3c6abb3c) · _v22.8.3: space out bottom nav labels so Community does not crowd Trends or More_

### v22.8.2 · Sun Nov 29, 2026 · 3:21 AM CST
New-account alerts and a running signup list, a Community tab in the bottom bar, and the white ring around the corner role badge removed. When a new account is created (email/password sign-up or a first-time Google sign-in), the app writes a fire-and-forget record to Firestore, signups/{uid}, with username, email, createdAt (milliseconds) and createdAtIso (UTC). Clients can only create their own document; they cannot read, update, or delete the list. The owner views and exports the list in the Firebase console, ordered by createdAt. Signup emails are not written to the public GitHub repository or the Pages site. If a public Web3Forms access key is set, the app also sends a free email alert (250/month, no billing) whose body says a new person signed up for the VenneySports app and includes the username, email, and signup time in US Central Time. The recipient is bound to the key in the Web3Forms dashboard, so the inbox address is not stored in the app. Until that key is pasted into the signup-notify config, email alerts stay off and the Firestore list still works once the updated rules are published. A failure of the list write or the email never blocks sign-up. Existing sign-ins and returning Google accounts do not add a second record. The setup guide (docs/ACCOUNTS_SETUP.md) has the complete merged Firestore rules (users/{uid}, public-read config/roles, community_posts, and the new signups/{uid} create-own rule) and the steps to read the list and turn email on. Those rules must be published in the Firebase console before the signup list will fill in. Community is now a tab in the bottom navigation (Home, Odds, Live, Add, History, Trends, Community, More), using the same icon and label style as the other tabs and the same chat icon already used in the menu. The existing menu, Home “See all” / “Open Community”, and in-app links still work. Spacing tightens evenly on narrow screens so all eight tabs stay on one row at 320, 390×844, and 1280×800 without wrapping or overflowing. The white outline on the role-badge overlay at the bottom-right of avatars (the 2px #f5f3ff border) is removed; the badge image, size, and position are unchanged, and the dark theme separator around the mark is kept. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. The 21+ gate, splits disclaimer, midnight-purple theme, not-a-gambling-site banner and helplines are unchanged. Tests: headless Chromium at 320, 390×844 and 1280×800 with a simulated auth adapter, The Odds API blocked (0 credits). New signup-notify checks 27/27 (one signups document and one relay call on email sign-up, exact field shape and SoulOfMico username, email body names the VenneySports app with Central Time, sign-in does not write again, an empty key writes the list and sends no email, save or relay failures and a hanging list write do not block sign-up, a first-time Google account is recorded with no Google full name as the username, a returning Google sign-in is not). New Community-tab and badge checks 24/24 (tab present, click opens Community with the active state, existing menu entry remains, nav stays a single row with no overflow at 320 / 390 / 1280, the corner badge is present with no white border or outline).

Commit [`e02e3b6`](https://github.com/Soulofmico/venneysports/commit/e02e3b632286a8ba9c983261f0dd40827f3003bf) · _v22.8.2: signup list and email alert, Community tab, remove badge white ring_

### v22.8.1 · Sun Nov 29, 2026 · 3:10 AM CST
Community posts now use your account username as the display name. The username you enter at sign-up is the permanent default for that account and stays exactly as typed (including capital letters) until you change it in Edit profile; signing in, refreshing, or switching accounts does not overwrite, reset, or replace it. On a new or cleared device, signing in restores that username from the cloud account. While you are signed in, the Community Display name field is filled with your username, locked, and labeled "Uses your username; change it in Edit profile." New posts — saved on the device and in the shared community_posts collection — always use that username, even if the field is edited in the page, so the name cannot be spoofed. A later Edit profile change updates the username and the community display name for future posts only; existing posts keep the name they were saved with. If you are signed in without a username, you are asked to set one in Edit profile before posting. If you are signed out, the name field stays editable for any local-only use. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. The 21+ gate, splits disclaimer, midnight-purple theme, not-a-gambling-site banner and helplines are unchanged. Tests: headless Chromium at 390x844 and 1280x800 with simulated Auth and Firestore, The Odds API blocked (0 credits). New checks cover the locked composer, a tampered form value ignored on save, local and mocked Firestore posts using the account username, sign-up becoming the default, login on a cleared device restoring it, a profile edit changing both, and no change when the username is left alone.

Commit [`c2a46ca`](https://github.com/Soulofmico/venneysports/commit/c2a46ca08ae6edb0adc922548f1e6feaf7320efc) · _v22.8.1: lock community display name to the account username_

### v22.8.0 · Sun Nov 29, 2026 · 2:38 AM CST
Shared Community feed. Until now every Community post lived only in that device's local storage, so two signed-in people could not see each other's posts. When you are signed in, new posts are written to a Firestore collection, community_posts (id, name, text, sport, bet, time, authorUid, likes, comments), fetched when you open Community, and kept live. Posting requires sign-in. Each post shows only its author's role badge from config/roles by authorUid, never the viewer's badge. Posts already on a device are not deleted: if a local post has your authorUid it is uploaded once (idempotent by post id) so others can see it; older posts with no account id stay on that device only and are described that way in the feed. If you are signed out or offline, the app falls back to the local feed. Display names on posts keep capital letters exactly as typed, and the same language check as usernames applies (a rejected name is not written). The in-app Privacy Policy now says that signed-in Community posts are stored in Firebase and visible to other signed-in users. The setup guide (docs/ACCOUNTS_SETUP.md) has the complete merged Firestore rules: existing users/{uid} and public-read config/roles (no client writes), plus community_posts (read only when signed in; create only when signed in and authorUid matches the signed-in user, with size limits; update limited to likes and comments; delete only by the author; everything else closed). config/roles stays public-read. Those rules must be published in the Firebase console before shared Community works on the live site. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. The 21+ gate, splits disclaimer, midnight-purple theme, not-a-gambling-site banner and helplines are unchanged. Tests: headless Chromium at 390x844 and 1280x800 with simulated Auth and Firestore, The Odds API blocked (0 credits). New community checks 14/14 (two accounts see each other's posts, badges are the author's, local and legacy posts are retained, signed-out posting is refused and other people's posts are hidden, re-upload does not overwrite, SoulOfMico and Classic stay exact, a blocked display name is not stored). Identity, username, and language checks from v22.7 still passed on this build aside from version-string assertions that looked for v22.7.x.

Commit [`efdd4b5`](https://github.com/Soulofmico/venneysports/commit/efdd4b5af55caa6a8e63d936107ebf41eb07e259) · _v22.8.0: shared Firestore community feed so signed-in users can see each others posts_

### v22.7.3 · Sun Nov 29, 2026 · 2:29 AM CST
Usernames keep capital letters exactly as typed, and a language check rejects offensive names before they are saved. The editor and sign-up field used to force lowercase on every keystroke, and the stored handle, Community display name, Auth display name, and cloud account username were all written in lowercase, so a name like SoulOfMico became soulofmico. Those paths now save and display the exact spelling. Reserved and already-taken checks stay case-insensitive, so the same name with different capitalization cannot be taken twice. A built-in English language check also runs whenever a username or Community display name is set or changed (sign-up, Edit profile, and other handle writes). It catches common evasions (character substitutions, repeated letters, separators between letters, mixed case) and uses a segment/word-boundary approach so ordinary words are not blocked. A rejected name is not written to this device, the Auth display name, or the cloud account, and sign-up is stopped before the account is created. The message shown in the field is "Username not allowed". Usernames already stored are left unchanged. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. The 21+ gate, splits disclaimer, midnight-purple theme, not-a-gambling-site banner and helplines are unchanged. The setup guide (docs/ACCOUNTS_SETUP.md) documents exact-case usernames and the language check. Tests: headless Chromium at 390x844 and 1280x800 with a simulated auth adapter, The Odds API blocked (0 credits). New checks 18/18 (SoulOfMico stays SoulOfMico after sign-up, reload, and sign-out/in; Classic and Assassin-style names are allowed; blocked variants fail with the same message and are not stored; uniqueness is case-insensitive; an unedited stored handle is not rewritten). Username checks 13/13. Identity checks 23/23. Profile-editor checks 19/19. A live Firebase sign-up was not repeated for this patch.

Commit [`5f73ed2`](https://github.com/Soulofmico/venneysports/commit/5f73ed2e17fd5c3da55d85ac720c9afdfa5aadf2) · _v22.7.3: keep username capitalization exactly as typed and reject offensive usernames_

### v22.7.2 · Sun Nov 29, 2026 · 2:16 AM CST
Display names and community badges are now strictly per-account. Switching accounts could leave the previous username on the next profile, and every local Community post could show the viewer's own badge (all ADMIN in one feed) because a post marked author: local was treated as mine and painted with vsMyBadge(). Usernames are now parked and restored by Firebase UID (vs_user_profile:<uid> and vs_community_name:<uid>); signing out clears the active name so it cannot leak onto a signed-out or different profile, while the local post feed (vs_community_v1) is never deleted. New posts store authorUid when the author is signed in, never a role snapshot. Each post's badge is resolved only with vsBadgeForUid(authorUid) against config/roles. Posts with no author UID keep their original text, name, bet, likes, comments and time, and show no badge. The simulated test badge applies only to the signed-in user's own posts. If you do not change your username, it stays exactly as entered: sign-in, profile load, and saving Edit profile with the field unchanged will not replace it with an email prefix or a Google name. Saving a changed username in Edit profile now uploads immediately (sync on save, not only a delayed watcher) so a second device sees the new handle. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. The 21+ gate, splits disclaimer, midnight-purple theme, not-a-gambling-site banner and helplines are unchanged. The setup guide (docs/ACCOUNTS_SETUP.md) documents per-account names, author-only badges, and that older posts are left as typed. Tests: headless Chromium at 390x844 and 1280x800 with a simulated auth adapter, The Odds API blocked (0 credits). New identity checks 23/23 (owner and admin names stay isolated across a switch and sign-out, each post shows only its author's badge, seeded legacy posts are unchanged, an unedited username stays exact). Username checks 13/13 including a changed profile username updating the cloud copy and a fresh-device restore. Badge layout checks 77/77. Profile-editor checks 19/19. A live Firebase sign-up was not repeated for this patch. Community posts still live only on each device until a later shared-feed release.

Commit [`47c79f8`](https://github.com/Soulofmico/venneysports/commit/47c79f8a25ca05c3ce46f54fd8c91aa2e7393901) · _v22.7.2: keep display names per account, show each community post's author badge, and leave already-typed posts unchanged_

### v22.7.1 · Sun Nov 29, 2026 · 1:48 AM CST
Profile username now sticks between email logins and is set from the sign-up username. Root cause: the optional name on Create account was written only to Firebase Auth displayName, never into the profile record (vs_user_profile) or the cloud account document, while the Account screen still showed that Auth name, so it looked like a username was saved. Saving a username in Edit profile wrote it to this-device storage and relied on a 4-second sync watcher, and a later email sign-in could leave the profile empty (especially after Sign out and clear this device) because nothing restored the handle from the cloud or Auth, and a blank cloud value could overwrite a name the user already set. Create account now has an optional Username field with the same rules as Edit profile (3–20 characters, letters, numbers, underscores). A valid username is saved as the profile handle, the Community display name, the Firebase Auth display name, and account.username on the cloud document, and the first sync uploads it. Sign-in still asks only for email and password; after sign-in the app restores the username from the cloud profile, then the account record, then an Auth displayName that is already a handle. A blank value never overwrites a username already set. Saving in Edit profile also updates the Auth display name and starts a sync immediately. Google full names are not turned into a handle automatically. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. The 21+ gate, splits disclaimer, midnight-purple theme, not-a-gambling-site banner and helplines are unchanged. The setup guide (docs/ACCOUNTS_SETUP.md) now documents username storage and restore. Tests: headless Chromium at 390x844 and 1280x800 with a simulated auth adapter, The Odds API blocked (0 credits). 13/13 new username checks (sign-up writes the profile and cloud copy, invalid usernames are rejected, email sign-in on a cleared or fresh device restores the handle, Edit profile updates Auth and the cloud, a blank cloud value cannot overwrite a set username). Existing profile-editor checks 19/19. Mocked account-sync checks on the signed-in path all passed. Badge layout checks still passed (the one version-string check still looks for v22.7.0 by design). A live Firebase sign-up was not repeated for this patch.

Commit [`54194d6`](https://github.com/Soulofmico/venneysports/commit/54194d60f00659bdde515c48e098667e5fb61016) · _v22.7.1: persist profile username across email sign-in and set it from the sign-up username_

### v22.7.0 · Sun Nov 29, 2026 · 1:25 AM CST
Official role badges applied. The CEO / Owner badge on the Badges page and on profiles now uses the approved hexagon art (the older owner art is no longer embedded). A Vice President badge is added to the catalog (gold-framed diamond with wings) and wired so it can be assigned to the approved VP account. A numbered Tester badge (Tester #1, Tester #2, and so on) is also in the catalog; its circular T mark is generated at build time because no separately approved tester illustration existed. Roles are assigned in a Firestore document, config/roles, keyed only by Firebase UID (shape: { uids: { "<uid>": { role, testerNum? } } }). The public client never looks up roles by email, and no personal emails, phone numbers or addresses were added to the app, docs, changelog or commit messages. Until UIDs are written in the Firebase console, a badge will not appear on a live account. The approved VP does not have an account yet, so the VP badge cannot show on a real profile yet (it was verified with a local role simulation). Owner privileges and complimentary Veteran-tier access (when the paywall is later turned on) stay with the owner role only; VP and tester roles do not receive them. On user profiles the badge sits in the bottom corner of the profile photo, enlarged for glanceability, with a light ring, a midnight-purple backing, a tooltip / accessibility name, and a short text chip next to the name (CEO, VP, Admin, Staff, Founding Tester, Tester #N). The same corner badge and chip appear on Community posts, the Account screen, the Leaderboard row, the Edit Profile preview, and the header avatar. The Badges page lists all six roles. Version string v22.7.0 is in the HTML comment, a meta tag, a JS constant, and on the More / settings page. Firebase web config unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. The 21+ gate, splits disclaimer, midnight-purple theme, not-a-gambling-site banner and helplines are unchanged. The setup guide (docs/ACCOUNTS_SETUP.md) now includes the config/roles security rules (public read, console-only write) and the UID assignment steps. Tests: headless Chromium at 390x844 and 1280x800, The Odds API blocked (0 credits), 77/77 checks covering catalog order and image size, corner-badge size/contrast/label for every role, name chips, no overflow or clipping, no email addresses in markup, and theme/flags/version.

Commit [`b67c0b9`](https://github.com/Soulofmico/venneysports/commit/b67c0b9a423e1d5adf3ea21366311b1c4a4cd7ef) · _v22.7.0: official CEO hexagon and VP badges, corner badge on profiles, role map by UID_

### v22.6.6 · Sun Nov 29, 2026 · 12:37 AM CST
Fix: uploading a real FanDuel parlay screenshot flagged matchup, stake, sportsbook and result as missing even though all four were visible. Root cause (confirmed on the user's slip with real Tesseract): OCR already read the text after the existing dark-background invert, but the parser could not use it. Stake and payout sit above their labels ($45.22 above TOTAL WAGER, $147.81 above TOTAL PAYOUT), not after words like Wager or Stake. College teams are stacked on separate lines with score columns (Oregon State / Fresno State, Sacramento State / Hawaii) and are not in the NBA/NFL list, and there is no vs or @ between them. The FanDuel name never appears as text (logo only), only a REWARDS 180 PTS PENDING badge. Result words are LIVE and PTS PENDING, not a Status: Pending line. The ticket odds +226 sit on the 2 leg parlay header, but the parser took the last leg odds (-130). Now the parser reads value-above-label amounts (including split lines), pairs stacked team names after stripping scores and LIVE/down-and-distance text, treats 2-leg parlays and Over/Under legs correctly, uses the parlay header odds, infers FanDuel from the Rewards / PTS PENDING badge and TOTAL WAGER / TOTAL PAYOUT layout (still a guess you can change), and sets Pending from LIVE or PTS PENDING. College football cues (4th, 1st & 10, RZ) set sport/league to NCAAF instead of leaving the form on NBA. Images under 800px are upscaled; dark slips are still inverted. If the first reading misses key fields, a second Tesseract pass (sparse text) is tried and the better parse is kept. The screenshot is still read on the phone and never stored; you still review and tap Save Bet. Firebase config unchanged. Tests: real Tesseract on the user's FanDuel slip (all four fields plus +226, $45.22, $147.81, both matchups, Pending, NCAAF) and on 14 other dark/light slips (DraftKings, FanDuel, BetMGM, Caesars, ESPN BET, Fanatics, bet365, including labeled fixtures, a 3-leg parlay, a tennis match, and college parlays at 2x and 3x). Field hit rate on that 15-slip set went from 66/82 (80%) before the fix to 82/82 (100%) after. Form fill checked in Chrome at 390x844 and 1280x800 with The Odds API blocked (0 credits). Limitation: a book shown only as a logo still cannot be read as text; FanDuel is inferred from layout cues and should be reviewed. This build also includes the in-source live-odds labeling work described under v22.6.5, which had not yet shipped as its own release. Also in this release (built and tested as v22.6.5, shipped inside v22.6.6): live odds looked current on games already in progress (for example Oregon State +3 while leading by 21). Root cause: odds come from The Odds API and are only fetched on demand (kept up to 10 minutes, or from the saved offline snapshot), and nothing refreshes them during a game to save credits. Live scores already came from ESPN for free, but the lines next to them never said they were old, so a pregame line on a started game looked live. Now every odds block shows Odds as of h:mm CT. A started game shows a yellow Pregame line (game started) · not a live line label with dimmed lines unless odds were fetched in the last 3 minutes and the sportsbooks updated them after kickoff, which shows ● Live line · odds as of h:mm CT. Finished games say Final · closing line, not live. Game Detail labels ESPN lines as Pregame closing line (game started) or Final. On the Odds page, leagues with games in progress get a Refresh live odds button with the note Each league refresh uses 3 Odds API credits (moneyline, spread, total) and the credits left; a second tap within 60 seconds is refused without using credits, and live odds never refresh on their own. Free: ESPN scores and game status (about every 45 seconds while the app is open and visible). Paid: only the manual refresh (3 credits per league). The Odds API docs confirm its odds endpoint returns games that have started (in-play) alongside upcoming ones, but they do not list which US books post in-play lines. Tested with the Odds API and ESPN both simulated (0 credits) in Chrome and Safari engines at phone and laptop sizes.

Commit [`a5f0684`](https://github.com/Soulofmico/venneysports/commit/a5f0684de02ca340d6b479b6b97ee2313b2551d3) · _v22.6.6: bet-slip reader fills FanDuel-style stakes, stacked college matchups, logo-only books, and live/pending results_

### v22.6.4 · Sun Nov 29, 2026 · 12:20 AM CST
Email verification. A new sign-up got no confirmation email because the app never asked Firebase to send one (only password-reset emails existed). Now, right after an email/password account is created, the app sends the Firebase verification email and says "We sent a verification email. Check your inbox and spam." The Account screen shows Email not verified yet with Resend verification email (limited to once every 60 seconds, with a countdown; Firebase too-many-requests is explained in plain words) and I've verified, which reloads the account and shows Email verified. Google sign-ins skip this. Verification does not block app use or cloud sync. Tested with simulated Firebase in Chrome and Safari engines at phone and laptop sizes. 21+ age gate: all existing text kept, with one new bold line added under the heading, exactly: "VenneySports is not a sports betting app. It is a tracking app: you can't place bets here." The gate scrolls on short screens (tested down to 320x420) and its buttons stay clickable.

Commit [`379c618`](https://github.com/Soulofmico/venneysports/commit/379c61897b7edc9d9196f92df3fdce97b6531fdc) · _v22.6.4: email verification after sign-up (Resend with 60s limit, I've verified refresh) + 21+ gate line: not a sports betting app, a tracking app_

### v22.6.3 · Sat Nov 28, 2026 · 11:56 PM CST
Fix: buttons on the Create account / Sign in sheet could stop responding. Root cause: the sheet kept one shared busy flag while a sign-in attempt was running. If an attempt never finished (for example a Google sign-in window that was closed or lost, or a stalled connection), the flag stayed on, so Create account and Continue with Google stayed disabled even after ticking the 21+ box, and Sign in did nothing, until the app was reloaded. Now every attempt has a time limit (30 seconds for email, 60 seconds for Google), opening the sheet or switching tabs always starts with working buttons, a late answer from an old attempt is ignored, and the button reads Working… or Waiting for Google… while it waits, then shows a plain message if it times out. Firebase settings unchanged. New tests click and type in every sign-up field and press every button from five entry points in Chrome and Safari engines, at phone and laptop sizes, with Firebase simulated, blocked and slow.

Commit [`762d67d`](https://github.com/Soulofmico/venneysports/commit/762d67d013506c14aa46ea6657bef3dcf4d43e7d) · _v22.6.3: fix sign-up/sign-in sheet buttons getting stuck disabled after an unfinished sign-in attempt (time limits, reset on open/tab switch)_

### v22.6.2 · Sat Nov 28, 2026 · 10:49 PM CST
Cloud accounts switched on with the owner's Firebase project (no Analytics). If a sign-in method, the site address, or the cloud database isn't set up yet, the sign-in sheet says so in plain words and the app keeps working on the device: sync shows Offline and retries quietly instead of erroring. The website address was removed from the in-app Privacy Policy, from shared bet-slip text, and from the group-invite fallback message.

**Firebase accounts setup session · Sat Nov 28, 2026 (evening, CST)**

1. Firebase project created in the Firebase console: venneysports-6d774 (Google Analytics not used by the app).
2. A second project owner was added in Project settings > Users and permissions (no email addresses are recorded here).
3. Web app registered in the project (Firebase Hosting not used; the site stays on GitHub Pages). Firebase showed the public web config.
4. Authentication > Sign-in method: Email/Password enabled and Google enabled (project support email chosen in the console only).
5. Authentication > Settings > Authorized domains: the GitHub Pages domain added so Google sign-in is allowed from the live site.
6. Firestore Database created in production mode.
7. Firestore security rules published (10:36 PM CST version): each signed-in user can read and write only users/{their uid}; everything else is closed.
8. Config wired into the app: src/auth_config.js now holds the project's public web config (apiKey, authDomain, projectId, appId, storageBucket, messagingSenderId; no measurementId, no Analytics). The key itself is public by design and is not repeated in these docs.
9. Error handling for setup that is not finished yet: sign-in methods off, domain not authorized, Firestore missing or rules denying, or the Firebase files blocked all show a plain message and the app stays local-only (sync shows Offline). Tested with a simulated Firebase in Chrome and Safari engines; 0 Odds API credits used.
10. In-app Privacy Policy: the line naming the website address now reads "the VenneySports app and website (the 'Service')" with no domain. The domain was also removed from shared bet-slip text and the group-invite fallback message.
11. Deployed as v22.6.2 and the setup guide (docs/ACCOUNTS_SETUP.md) updated to say the config is wired in.

Commit [`0b4d59c`](https://github.com/Soulofmico/venneysports/commit/0b4d59c7f4d6da2e85f111a4584b4a919f790170) · _v22.6.2: Firebase config wired in (accounts on; friendly fallbacks until console setup is finished); remove site domain from in-app Privacy Policy and share text_

### v22.6.1 · Sat Nov 28, 2026 · 10:31 PM CST
Scroll fix. On a laptop, especially in Safari, the page could stop responding to scrolling after the new sign-in sheet had been opened and closed: the closed sheet kept the keyboard/scroll focus. Closed sheets now hand scrolling back to the page and cannot be tabbed into, Escape closes an open sheet, page or menu, and the 21+ notice can scroll on very short or zoomed screens. New scroll test covers every page, sheet and menu in Chrome and Safari engines on phone and laptop sizes.

Commit [`95d991d`](https://github.com/Soulofmico/venneysports/commit/95d991dbe9a8f4b154ed6e78e3ddb0686780a5fc) · _v22.6.1: fix page scroll after the sign-in sheet closes (Safari/WebKit keyboard scroll), Esc closes sheets, age gate scrolls on short screens_

### v22.6 · Sat Nov 28, 2026 · 9:53 PM CST
User accounts scaffold (off until the owner adds a Firebase config). One sign-in sheet for email/password and Continue with Google, with a 21+ and Terms/Privacy checkbox on sign-up and a forgot-password link. Signed-in bets, bankroll, goal, limits, books, watchlist, alert settings and profile sync to the user's own cloud document with a debounced save; first sign-in merges device and cloud bets by ID (newer edit wins) and shows a one-time Synced X bets toast. Sync status reads Synced, Syncing or Offline. New Account screen with Sync now, Sign out (keeps data), Sign out and clear this device, and Delete account. Account initial shows on the header and menu. Until configured the sheet shows Accounts are almost ready and the app stays fully on-device. Setup guide in docs/ACCOUNTS_SETUP.md.

Commit [`fa7fe19`](https://github.com/Soulofmico/venneysports/commit/fa7fe19c65245c8de4202b30c9f3ea0a2b7402b1) · _v22.6: user accounts scaffold (Firebase email/password + Google, cloud sync) — off until configured_

### v22.5 · Sat Nov 28, 2026 · 5:56 AM CST
Trends adds a Key Games | All Games toggle (remembered on this device). All Games lists every ESPN game on today's slate for NBA, NFL, NCAAB, NCAAF and NHL, grouped into Live, Upcoming and Final, with a team search and Show more paging for large college slates. Each row uses the same split-tap (matchup → Game Detail, chevron → trends/breakdown) and the same data sources as Key Games; missing stats stay in the honest empty state. No extra Odds API calls.

Commit [`460d2de`](https://github.com/Soulofmico/venneysports/commit/460d2de7da74786e51a870a1310bcab19c882dd0) · _v22.5: All Games on Trends (Key Games | All Games toggle, grouped slate, search, show more; same trends/breakdowns, no extra Odds API calls)_

### v22.4 · Fri Nov 27, 2026 · 9:24 PM CST
Upload a sportsbook bet-slip screenshot on the Add Bet page (and a small shortcut on Game Detail). Tesseract.js reads the image on your phone — it is never uploaded — and parseSlip() pre-fills the book, bet type, pick, odds, stake (converted to units), and result. You review and tap Save before anything is stored. The parser is a standalone function so an AI-vision backend can replace it later.

Commit [`1c105f3`](https://github.com/Soulofmico/venneysports/commit/1c105f31232f0daaab3ac8dac62537eb0c6c78c2) · _v22.4: upload a bet-slip screenshot and pre-fill Add Bet (on-device OCR, review before save, image never uploaded)_

### v22.3 · Fri Nov 27, 2026 · 12:29 PM CST
Home tagline ("The tracker that does the work. You just bet.") is now a bold bubble: 700-weight white text with a soft glow, lavender gradient fill, 1.5 px lavender border and a purple outer glow, on one line at 390 px and wrapping cleanly on narrower phones.

Commit [`900a292`](https://github.com/Soulofmico/venneysports/commit/900a2926d181ebbe2176a552b3c0b74e22ef165d) · _v22.3: Home tagline is now a bold lavender bubble (700 weight, white text, gradient fill, 1.5px border, glow)_

### v22.2 · Fri Nov 27, 2026 · 5:39 AM CST
Mid-size hamburger menu (228 px, up to about two-thirds of the screen, roomier rows, 18 px icons). New Badges page in the menu showing the 4 role badges (CEO / Owner, Admin, Staff / Team, Founding Tester). Membership is back in the menu with a Free / Starter / Veteran price strip, a compare table, and "Why upgrade" lists for Free to Starter and Starter to Veteran, matching Terms Section 8.

Commit [`e4930de`](https://github.com/Soulofmico/venneysports/commit/e4930de767c63f142adae30cf953ce197c06e0e8) · _v22.2: mid-size menu, Badges info page, Membership back in menu with Free/Starter/Veteran comparison_

### v22.1 · Fri Nov 27, 2026 · 5:14 AM CST
Compact hamburger menu: 190 px wide, anchored under the menu button, height capped at about half the screen with smooth internal scrolling, tighter rows and 16 px icons. It no longer covers the screen or reaches the bottom nav.

Commit [`c99a1ea`](https://github.com/Soulofmico/venneysports/commit/c99a1ea320f2921d0f382efa204c863d97a424de) · _v22.1: compact hamburger dropdown (190px, max-height min(52vh,420px), internal scroll, tighter rows; never reaches bottom nav)_

### v22 · Fri Nov 27, 2026 · 4:57 AM CST
Edit Profile opens straight from the header profile icon: @username with validation, photo upload or 8 preset avatars, 160-character bio, opt-in public stats, hide-dollars toggle, live public card preview. Membership now opens a Membership screen; Veteran includes unlimited linked sportsbooks; Terms tier section matches the Membership screen.

Commit [`34c8e49`](https://github.com/Soulofmico/venneysports/commit/34c8e49df995de7daadc9954a79b79946c90a1d3) · _v22 (VEN-27): Edit Profile from header icon; Membership opens Membership view; Veteran unlimited linked sportsbooks; Terms tier section synced_

### v21 · Fri Nov 27, 2026 · 4:46 AM CST
App-wide flat SVG icon system matched to the logo (header, bottom nav, menus, feature icons; emoji removed) and the Home tagline "The tracker that does the work. You just bet."

Commit [`294b6ab`](https://github.com/Soulofmico/venneysports/commit/294b6ab66e6c1fa15e797d16173db401c1a4919e) · _v21 (VEN-26): app-wide flat logo-matched SVG icon system, emoji removed; Home tagline_

### v20.3 · Fri Nov 27, 2026 · 4:34 AM CST
Game Detail "Odds & Lines" boxes are tappable (add to parlay, compare books). No login required.

Commit [`c06f534`](https://github.com/Soulofmico/venneysports/commit/c06f534d07d87687ae1e2e6d746dddf2eb13e7a8) · _v20.3: Game Detail Odds & Lines cells are tappable (add to parlay + compare books), no login required_

### v20.2 · Fri Nov 27, 2026 · 4:30 AM CST
Odds page split tap: matchup name opens Game Detail, chevron opens a quick pull-down. Restored the sportsbook comparison page.

Commit [`c8b420d`](https://github.com/Soulofmico/venneysports/commit/c8b420dfb309f341590207e8dc7660949b6aa4ef) · _v20.2: Odds page split tap (matchup -> Game Detail, chevron -> pull-down); fix openGameDetail name clash_

### v20.1 · Fri Nov 27, 2026 · 4:23 AM CST
Header shows the logo beside the VenneySports wordmark.

Commit [`70e911e`](https://github.com/Soulofmico/venneysports/commit/70e911edf5c7da0d98a85c1661d9919dc374584d) · _v20.1: header shows Option 3D logo beside the VenneySports wordmark_

### v20 · Fri Nov 27, 2026 · 4:20 AM CST
Full-screen Game Detail page: matchup hero, ESPN odds grid, open-to-current line movement, splits, trends and injuries, plus + Log Bet. Official Option 3D logo used for the favicon, app icons, header and 21+ gate.

Commit [`3831677`](https://github.com/Soulofmico/venneysports/commit/38316775c47b649dd3222fbe13a5d59b9d5c9137) · _v20: full-screen Game Detail page (hero, ESPN odds grid, open->current line movement, splits/trends, injuries, Log Bet), Trends title/chevron split tap, official V logo (header, 21+ gate, favicon, apple-touch, manifest icons)_

### v19 · Fri Nov 27, 2026 · 4:01 AM CST
Reports: Performance & Calendar, free for all users. Weekly, Monthly, Calendar, Year and All views, $ / units toggle, period-over-period deltas, daily P&L calendar, image and PDF export.

Commit [`98fe1de`](https://github.com/Soulofmico/venneysports/commit/98fe1de7a95a1dabe575873c48113b064c436488) · _v19: Reports Performance & Calendar (Weekly/Monthly/Calendar/Year/All, $/u toggle, deltas, day P&L calendar + day detail, export with best/worst) - all report.* keys free_

### v18.1 · Fri Nov 27, 2026 · 3:44 AM CST
Switched all ESPN requests to the site.web.api mirror so scores, schedules and game summaries load in every browser.

Commit [`ffa8a05`](https://github.com/Soulofmico/venneysports/commit/ffa8a0545851cfa16cbce3652ddf63ac77e9888f) · _v18.1: use ESPN site.web.api CORS mirror for scoreboards/schedules/summary (site.api now blocked in browsers)_

### v18 · Fri Nov 27, 2026 · 3:40 AM CST
"This is not a gambling site. This is a tracker app." disclaimer placed at the top of the Terms, Privacy Policy, Responsible Gambling page and store description drafts.

Commit [`8d1c253`](https://github.com/Soulofmico/venneysports/commit/8d1c253bd3658c55736058d443b06d711d4a6ba5) · _v18: 'This is not a gambling site. This is a tracker app.' callout atop Terms, Privacy, Responsible Gambling; legal view above 21+ gate_

### v17 · Fri Nov 27, 2026 · 3:18 AM CST
Injury Report manual Refresh button with an "Updated" timestamp.

Commit [`2269d54`](https://github.com/Soulofmico/venneysports/commit/2269d5468a7c3a1e826292d9ad0258e7f516395d) · _v17: Injury Report manual Refresh button + Updated timestamp (bypasses 10-min cache per game)_

### v16 · Fri Nov 27, 2026 · 3:10 AM CST
Injury Report inside each Trends game: status badges, Starter / Role Player from ESPN depth charts, Offense / Defense impact and a team summary.

Commit [`fe247f0`](https://github.com/Soulofmico/venneysports/commit/fe247f04736204a2baade296005730d9641db31b) · _v16: Trends Injury Report (status badges, Starter/Role Player from ESPN depth charts, Offense/Defense impact, team summary)_

### v15 · Thu Nov 26, 2026 · 1:44 PM CST
Live bet and parlay leg alerts (halfway, leg hit, parlay hit, missed), alerts feed with bell badge, leg progress pills and manual legs.

Commit [`4d3496f`](https://github.com/Soulofmico/venneysports/commit/4d3496f8e7e394a89adeb899955cc4134ed29ae9) · _v15: live bet & parlay leg alerts (halfway, leg hit, parlay hit, missed), alerts feed with bell badge, leg progress pills, manual parlay legs_

### v14 · Wed Nov 25, 2026 · 7:23 PM CST
Breakdowns by league, bet type and book with ROI; bankroll ledger, goal and risk limits; interactive dashboard charts; reports; betting-habit insights.

Commit [`89c9645`](https://github.com/Soulofmico/venneysports/commit/89c96455a480e724df85aebf681deddc1576bffa) · _v14: breakdowns by league/bet type/book with ROI, bankroll ledger/goal/risk limits, interactive dashboard charts, weekly/monthly reports, habit analytics_

### v13 · Wed Nov 25, 2026 · 4:43 PM CST
Midnight purple visual theme across the app.

Commit [`c5b8a64`](https://github.com/Soulofmico/venneysports/commit/c5b8a64b7eb1d6508dfa1bd9ebf2897b30a8751b) · _v13: midnight purple theme_

### v12 · Tue Nov 24, 2026 · 3:47 PM CST
Legal pages (Terms, Privacy, Responsible Gambling) and a 21+ age notice.

Commit [`b6a49fe`](https://github.com/Soulofmico/venneysports/commit/b6a49fe63e9527514c321b52d2a3cac93ea00ba7) · _v12: legal pages, responsible gambling, 21+ notice_

### v11 · Tue Nov 24, 2026 · 3:04 PM CST
Fixed team-name overlap in odds rows; turned the paywall off so every feature is unlocked.

Commit [`45c26db`](https://github.com/Soulofmico/venneysports/commit/45c26dbe8450d9d8f8ce2176f36e0017ad260130) · _v11: fix odds-row team name overlap; unlock all features (paywall off)_

### v10 · Tue Nov 24, 2026 · 2:53 PM CST
Live section, plans and 7-day trial (prepared, not charged), Community feed, value tools (implied odds, no-vig), injuries, betting splits, alerts, group bets and promos.

Commit [`1285c7e`](https://github.com/Soulofmico/venneysports/commit/1285c7e36eb2c0a8ce1c1ac55551a63f960397c4) · _v10: live section, plans & trial, community, value tools, injuries, splits, alerts, groups, promos_

### v9 · Tue Nov 24, 2026 · 2:25 PM CST
Live scores from ESPN on odds cards, line-movement tracking, and P&L stats.

Commit [`160d0bd`](https://github.com/Soulofmico/venneysports/commit/160d0bd5e0f64119dc63d4bc7d0ed6d309a20357) · _v9: live scores, line movement, P&L stats_

### v8 · Tue Nov 24, 2026 · 2:16 PM CST
First version published to GitHub Pages: bet tracker (add, history, P&L), live odds board from The Odds API, parlay bet slip, team search and team pages, Key-Game Trends, alt lines, offline odds snapshot and team logo sprite.

Commit [`d3d411a`](https://github.com/Soulofmico/venneysports/commit/d3d411ad8be48b6d3d34837210f45a59a9e0aa9d) · _Add VenneySports app (v8)_

### Before GitHub: local builds v1 to v7 (Day 1, Nov 24)

These builds were made on Day 1 before the repository existed. Times are the saved build-file timestamps on the build machine (CT); they are not commits.

| Version | Build file saved | What changed |
|---|---|---|
| v7 | Tue Nov 24, 2026 · 1:11 PM CST | Trends page and alternate lines. |
| v6 | Tue Nov 24, 2026 · 12:55 PM CST | Groundwork for Key-Game Trends. |
| v5 | Tue Nov 24, 2026 · 12:20 PM CST | Team logo sprite: file size cut from about 1.9 MB to about 290 KB. |
| v4 | Tue Nov 24, 2026 · 12:11 PM CST | Offline odds snapshot embedded so odds show without a connection. |
| v3 | Tue Nov 24, 2026 · 12:18 PM CST | Refinement build of v2 (same feature set). |
| v2 | Tue Nov 24, 2026 · 11:47 AM CST | Odds page, parlay bet slip, team search, local account sign-up. |
| v1 | Tue Nov 24, 2026 · 11:21 AM CST | Original single-file prototype: dashboard, add bet, bet history, sportsbooks list, settings, odds via The Odds API, game detail. |

## Full commit log (chronological)

| # | Date & time (CT) | Commit | Message |
|---|---|---|---|
| 1 | Tue Nov 24, 2026 · 2:16 PM CST | [`093fa9e`](https://github.com/Soulofmico/venneysports/commit/093fa9eb2b436901709369f3f009afd4b4e8aabb) | Initial commit |
| 2 | Tue Nov 24, 2026 · 2:16 PM CST | [`d3d411a`](https://github.com/Soulofmico/venneysports/commit/d3d411ad8be48b6d3d34837210f45a59a9e0aa9d) | Add VenneySports app (v8) |
| 3 | Tue Nov 24, 2026 · 2:16 PM CST | [`85ce1c6`](https://github.com/Soulofmico/venneysports/commit/85ce1c64049271afa7ebd8ba9f9fd6653816f7ee) | encoding test |
| 4 | Tue Nov 24, 2026 · 2:17 PM CST | [`c7ca105`](https://github.com/Soulofmico/venneysports/commit/c7ca105cb76340b86f33c7deab582d70bfe211a0) | Fix encoding: ship app as encoded bundle |
| 5 | Tue Nov 24, 2026 · 2:25 PM CST | [`160d0bd`](https://github.com/Soulofmico/venneysports/commit/160d0bd5e0f64119dc63d4bc7d0ed6d309a20357) | v9: live scores, line movement, P&L stats |
| 6 | Tue Nov 24, 2026 · 2:53 PM CST | [`1285c7e`](https://github.com/Soulofmico/venneysports/commit/1285c7e36eb2c0a8ce1c1ac55551a63f960397c4) | v10: live section, plans & trial, community, value tools, injuries, splits, alerts, groups, promos |
| 7 | Tue Nov 24, 2026 · 3:04 PM CST | [`45c26db`](https://github.com/Soulofmico/venneysports/commit/45c26dbe8450d9d8f8ce2176f36e0017ad260130) | v11: fix odds-row team name overlap; unlock all features (paywall off) |
| 8 | Tue Nov 24, 2026 · 3:47 PM CST | [`b6a49fe`](https://github.com/Soulofmico/venneysports/commit/b6a49fe63e9527514c321b52d2a3cac93ea00ba7) | v12: legal pages, responsible gambling, 21+ notice |
| 9 | Wed Nov 25, 2026 · 4:43 PM CST | [`c5b8a64`](https://github.com/Soulofmico/venneysports/commit/c5b8a64b7eb1d6508dfa1bd9ebf2897b30a8751b) | v13: midnight purple theme |
| 10 | Wed Nov 25, 2026 · 7:23 PM CST | [`89c9645`](https://github.com/Soulofmico/venneysports/commit/89c96455a480e724df85aebf681deddc1576bffa) | v14: breakdowns by league/bet type/book with ROI, bankroll ledger/goal/risk limits, interactive dashboard charts, weekly/monthly reports, habit analytics |
| 11 | Thu Nov 26, 2026 · 1:44 PM CST | [`4d3496f`](https://github.com/Soulofmico/venneysports/commit/4d3496f8e7e394a89adeb899955cc4134ed29ae9) | v15: live bet & parlay leg alerts (halfway, leg hit, parlay hit, missed), alerts feed with bell badge, leg progress pills, manual parlay legs |
| 12 | Fri Nov 27, 2026 · 3:10 AM CST | [`fe247f0`](https://github.com/Soulofmico/venneysports/commit/fe247f04736204a2baade296005730d9641db31b) | v16: Trends Injury Report (status badges, Starter/Role Player from ESPN depth charts, Offense/Defense impact, team summary) |
| 13 | Fri Nov 27, 2026 · 3:18 AM CST | [`2269d54`](https://github.com/Soulofmico/venneysports/commit/2269d5468a7c3a1e826292d9ad0258e7f516395d) | v17: Injury Report manual Refresh button + Updated timestamp (bypasses 10-min cache per game) |
| 14 | Fri Nov 27, 2026 · 3:40 AM CST | [`8d1c253`](https://github.com/Soulofmico/venneysports/commit/8d1c253bd3658c55736058d443b06d711d4a6ba5) | v18: 'This is not a gambling site. This is a tracker app.' callout atop Terms, Privacy, Responsible Gambling; legal view above 21+ gate |
| 15 | Fri Nov 27, 2026 · 3:44 AM CST | [`ffa8a05`](https://github.com/Soulofmico/venneysports/commit/ffa8a0545851cfa16cbce3652ddf63ac77e9888f) | v18.1: use ESPN site.web.api CORS mirror for scoreboards/schedules/summary (site.api now blocked in browsers) |
| 16 | Fri Nov 27, 2026 · 4:01 AM CST | [`98fe1de`](https://github.com/Soulofmico/venneysports/commit/98fe1de7a95a1dabe575873c48113b064c436488) | v19: Reports Performance & Calendar (Weekly/Monthly/Calendar/Year/All, $/u toggle, deltas, day P&L calendar + day detail, export with best/worst) - all report.* keys free |
| 17 | Fri Nov 27, 2026 · 4:20 AM CST | [`3831677`](https://github.com/Soulofmico/venneysports/commit/38316775c47b649dd3222fbe13a5d59b9d5c9137) | v20: full-screen Game Detail page (hero, ESPN odds grid, open->current line movement, splits/trends, injuries, Log Bet), Trends title/chevron split tap, official V logo (header, 21+ gate, favicon, apple-touch, manifest icons) |
| 18 | Fri Nov 27, 2026 · 4:23 AM CST | [`70e911e`](https://github.com/Soulofmico/venneysports/commit/70e911edf5c7da0d98a85c1661d9919dc374584d) | v20.1: header shows Option 3D logo beside the VenneySports wordmark |
| 19 | Fri Nov 27, 2026 · 4:30 AM CST | [`c8b420d`](https://github.com/Soulofmico/venneysports/commit/c8b420dfb309f341590207e8dc7660949b6aa4ef) | v20.2: Odds page split tap (matchup -> Game Detail, chevron -> pull-down); fix openGameDetail name clash |
| 20 | Fri Nov 27, 2026 · 4:34 AM CST | [`c06f534`](https://github.com/Soulofmico/venneysports/commit/c06f534d07d87687ae1e2e6d746dddf2eb13e7a8) | v20.3: Game Detail Odds & Lines cells are tappable (add to parlay + compare books), no login required |
| 21 | Fri Nov 27, 2026 · 4:46 AM CST | [`294b6ab`](https://github.com/Soulofmico/venneysports/commit/294b6ab66e6c1fa15e797d16173db401c1a4919e) | v21 (VEN-26): app-wide flat logo-matched SVG icon system, emoji removed; Home tagline |
| 22 | Fri Nov 27, 2026 · 4:57 AM CST | [`34c8e49`](https://github.com/Soulofmico/venneysports/commit/34c8e49df995de7daadc9954a79b79946c90a1d3) | v22 (VEN-27): Edit Profile from header icon; Membership opens Membership view; Veteran unlimited linked sportsbooks; Terms tier section synced |
| 23 | Fri Nov 27, 2026 · 5:04 AM CST | [`46c141a`](https://github.com/Soulofmico/venneysports/commit/46c141a2875379abde5dd8da9e77240e633fa552) | Add development changelog (Day 1 through v22, CT timestamps, real commit SHAs) |
| 24 | Fri Nov 27, 2026 · 5:14 AM CST | [`c99a1ea`](https://github.com/Soulofmico/venneysports/commit/c99a1ea320f2921d0f382efa204c863d97a424de) | v22.1: compact hamburger dropdown (190px, max-height min(52vh,420px), internal scroll, tighter rows; never reaches bottom nav) |
| 25 | Fri Nov 27, 2026 · 5:15 AM CST | [`b181e07`](https://github.com/Soulofmico/venneysports/commit/b181e07366094fee5497924cb688702dd5efd22e) | Changelog: add v22.1 (compact hamburger menu) |
| 26 | Fri Nov 27, 2026 · 5:39 AM CST | [`e4930de`](https://github.com/Soulofmico/venneysports/commit/e4930de767c63f142adae30cf953ce197c06e0e8) | v22.2: mid-size menu, Badges info page, Membership back in menu with Free/Starter/Veteran comparison |
| 27 | Fri Nov 27, 2026 · 5:39 AM CST | [`d592272`](https://github.com/Soulofmico/venneysports/commit/d592272c5413395f8d6081b1097eb73812e1ca24) | Changelog: add v22.2 (mid-size menu, Badges page, Membership comparison) |
| 28 | Fri Nov 27, 2026 · 12:29 PM CST | [`900a292`](https://github.com/Soulofmico/venneysports/commit/900a2926d181ebbe2176a552b3c0b74e22ef165d) | v22.3: Home tagline is now a bold lavender bubble (700 weight, white text, gradient fill, 1.5px border, glow) |
| 29 | Fri Nov 27, 2026 · 12:30 PM CST | [`bed3513`](https://github.com/Soulofmico/venneysports/commit/bed3513997d7917cc6c8222e669b570e5b51549f) | Changelog: add v22.3 (bold bubble Home tagline) |
| 30 | Fri Nov 27, 2026 · 9:24 PM CST | [`1c105f3`](https://github.com/Soulofmico/venneysports/commit/1c105f31232f0daaab3ac8dac62537eb0c6c78c2) | v22.4: upload a bet-slip screenshot and pre-fill Add Bet (on-device OCR, review before save, image never uploaded) |
| 31 | Fri Nov 27, 2026 · 9:24 PM CST | [`37f4911`](https://github.com/Soulofmico/venneysports/commit/37f4911172a09b77182c75ebb48f21c51ea8d91c) | Changelog: add v22.4 (on-device bet-slip upload and review) |
| 32 | Sat Nov 28, 2026 · 5:56 AM CST | [`460d2de`](https://github.com/Soulofmico/venneysports/commit/460d2de7da74786e51a870a1310bcab19c882dd0) | v22.5: All Games on Trends (Key Games \| All Games toggle, grouped slate, search, show more; same trends/breakdowns, no extra Odds API calls) |
| 33 | Sat Nov 28, 2026 · 5:56 AM CST | [`fe4ab55`](https://github.com/Soulofmico/venneysports/commit/fe4ab552feaf82130aceee500e45ff29fa17c72e) | Changelog: add v22.5 (Key Games \| All Games on Trends) |
| 34 | Sat Nov 28, 2026 · 9:53 PM CST | [`fa7fe19`](https://github.com/Soulofmico/venneysports/commit/fa7fe19c65245c8de4202b30c9f3ea0a2b7402b1) | v22.6: user accounts scaffold (Firebase email/password + Google, cloud sync) — off until configured |
| 35 | Sat Nov 28, 2026 · 9:53 PM CST | [`4fcc237`](https://github.com/Soulofmico/venneysports/commit/4fcc237e0acc9647c31f04fbaa3e2bd73cf1f46c) | docs: Firebase accounts setup guide (v22.6) |
| 36 | Sat Nov 28, 2026 · 9:53 PM CST | [`e030a81`](https://github.com/Soulofmico/venneysports/commit/e030a81dfa33d4b8843af32f5278ddb02fa81e0c) | changelog: v22.6 accounts scaffold |
| 37 | Sat Nov 28, 2026 · 10:31 PM CST | [`95d991d`](https://github.com/Soulofmico/venneysports/commit/95d991dbe9a8f4b154ed6e78e3ddb0686780a5fc) | v22.6.1: fix page scroll after the sign-in sheet closes (Safari/WebKit keyboard scroll), Esc closes sheets, age gate scrolls on short screens |
| 38 | Sat Nov 28, 2026 · 10:49 PM CST | [`0b4d59c`](https://github.com/Soulofmico/venneysports/commit/0b4d59c7f4d6da2e85f111a4584b4a919f790170) | v22.6.2: Firebase config wired in (accounts on; friendly fallbacks until console setup is finished); remove site domain from in-app Privacy Policy and share text |
| 39 | Sat Nov 28, 2026 · 10:49 PM CST | [`d1f726b`](https://github.com/Soulofmico/venneysports/commit/d1f726bf7e625964988a1f9d4b68e5b36ca9663c) | docs: note Firebase config is wired in as of v22.6.2 |
| 40 | Sat Nov 28, 2026 · 10:49 PM CST | [`abb9d3b`](https://github.com/Soulofmico/venneysports/commit/abb9d3ba2b1c2a3946f3ec197378c735b8698644) | changelog: v22.6.1 and v22.6.2 |
| 41 | Sat Nov 28, 2026 · 10:50 PM CST | [`29d21e6`](https://github.com/Soulofmico/venneysports/commit/29d21e63d322f5b8e72feaf182e723afaafe6f5f) | changelog: document Nov 28 Firebase setup session under v22.6.2 |
| 42 | Sat Nov 28, 2026 · 11:56 PM CST | [`762d67d`](https://github.com/Soulofmico/venneysports/commit/762d67d013506c14aa46ea6657bef3dcf4d43e7d) | v22.6.3: fix sign-up/sign-in sheet buttons getting stuck disabled after an unfinished sign-in attempt (time limits, reset on open/tab switch) |
| 43 | Sat Nov 28, 2026 · 11:56 PM CST | [`2bb54f1`](https://github.com/Soulofmico/venneysports/commit/2bb54f190fc66445f08741ee118d208e7a4bac68) | changelog: v22.6.3 sign-up sheet fix (root cause and fix) |
| 44 | Sun Nov 29, 2026 · 12:20 AM CST | [`379c618`](https://github.com/Soulofmico/venneysports/commit/379c61897b7edc9d9196f92df3fdce97b6531fdc) | v22.6.4: email verification after sign-up (Resend with 60s limit, I've verified refresh) + 21+ gate line: not a sports betting app, a tracking app |
| 45 | Sun Nov 29, 2026 · 12:20 AM CST | [`184f39d`](https://github.com/Soulofmico/venneysports/commit/184f39d93f1498fdb9f4c6b33648017c2555d994) | docs: email verification setup (v22.6.4) |
| 46 | Sun Nov 29, 2026 · 12:37 AM CST | [`a5f0684`](https://github.com/Soulofmico/venneysports/commit/a5f0684de02ca340d6b479b6b97ee2313b2551d3) | v22.6.6: bet-slip reader fills FanDuel-style stakes, stacked college matchups, logo-only books, and live/pending results |
| 47 | Sun Nov 29, 2026 · 12:38 AM CST | [`049949f`](https://github.com/Soulofmico/venneysports/commit/049949fcca0a63645fdc2de3fe25d81fbac4461f) | changelog: v22.6.6 bet-slip reader (root cause, fix, tests) |
| 48 | Sun Nov 29, 2026 · 12:40 AM CST | [`dea52d7`](https://github.com/Soulofmico/venneysports/commit/dea52d7791ce5767cc9f361a79d8cfa59a4f7518) | changelog: live-odds labeling fix (built as v22.6.5, shipped in v22.6.6) - root cause, free vs paid |
| 49 | Sun Nov 29, 2026 · 1:25 AM CST | [`b67c0b9`](https://github.com/Soulofmico/venneysports/commit/b67c0b9a423e1d5adf3ea21366311b1c4a4cd7ef) | v22.7.0: official CEO hexagon and VP badges, corner badge on profiles, role map by UID |
| 50 | Sun Nov 29, 2026 · 1:26 AM CST | [`5ac3bb7`](https://github.com/Soulofmico/venneysports/commit/5ac3bb72fd04ae92eb4f9a18e3500dee64518f49) | docs: Firestore config/roles rules for v22.7 official badges (UID only, no emails) |
| 51 | Sun Nov 29, 2026 · 1:27 AM CST | [`e12bb39`](https://github.com/Soulofmico/venneysports/commit/e12bb390c10d839e4a18a04cfc0c1810caa07f62) | changelog: v22.7.0 official CEO hexagon and VP badges, corner badge on profiles, UID role map |
| 52 | Sun Nov 29, 2026 · 1:48 AM CST | [`54194d6`](https://github.com/Soulofmico/venneysports/commit/54194d60f00659bdde515c48e098667e5fb61016) | v22.7.1: persist profile username across email sign-in and set it from the sign-up username |
| 53 | Sun Nov 29, 2026 · 1:49 AM CST | [`0662cc1`](https://github.com/Soulofmico/venneysports/commit/0662cc10a419bde096a4fec9023bdc294af6842f) | changelog: v22.7.1 persist profile username across email sign-in |
| 54 | Sun Nov 29, 2026 · 1:49 AM CST | [`78a85f9`](https://github.com/Soulofmico/venneysports/commit/78a85f9e7969d4d91dcf06c7959e3e988ff821b3) | docs: username storage and restore on email sign-in (v22.7.1) |
| 55 | Sun Nov 29, 2026 · 2:16 AM CST | [`47c79f8`](https://github.com/Soulofmico/venneysports/commit/47c79f8a25ca05c3ce46f54fd8c91aa2e7393901) | v22.7.2: keep display names per account, show each community post's author badge, and leave already-typed posts unchanged |
| 56 | Sun Nov 29, 2026 · 2:16 AM CST | [`a03f6c2`](https://github.com/Soulofmico/venneysports/commit/a03f6c2fcd839c978ed9a95fec1aa9f27edf5ac3) | changelog: v22.7.2 per-account display names and author-only community badges |
| 57 | Sun Nov 29, 2026 · 2:16 AM CST | [`c54dbad`](https://github.com/Soulofmico/venneysports/commit/c54dbad290a3276a841d2e11999d08779a712de5) | docs: v22.7.2 community posts, badges, and unchanged username stays exact |
| 58 | Sun Nov 29, 2026 · 2:29 AM CST | [`5f73ed2`](https://github.com/Soulofmico/venneysports/commit/5f73ed2e17fd5c3da55d85ac720c9afdfa5aadf2) | v22.7.3: keep username capitalization exactly as typed and reject offensive usernames |
| 59 | Sun Nov 29, 2026 · 2:29 AM CST | [`8e1ca20`](https://github.com/Soulofmico/venneysports/commit/8e1ca20c7e73d20b334d0e120ac4a61efe9f80ab) | changelog: v22.7.3 exact-case usernames and language check |
| 60 | Sun Nov 29, 2026 · 2:29 AM CST | [`2780d7f`](https://github.com/Soulofmico/venneysports/commit/2780d7f63a5ee0849937bbbdade0348bc5725c06) | docs: v22.7.3 exact-case usernames and language check |
| 61 | Sun Nov 29, 2026 · 2:38 AM CST | [`efdd4b5`](https://github.com/Soulofmico/venneysports/commit/efdd4b5af55caa6a8e63d936107ebf41eb07e259) | v22.8.0: shared Firestore community feed so signed-in users can see each others posts |
| 62 | Sun Nov 29, 2026 · 2:38 AM CST | [`a4f2fee`](https://github.com/Soulofmico/venneysports/commit/a4f2fee6d12d5d6631ab9579f80c347d0dbbfefa) | changelog: v22.8.0 shared Firestore community feed |
| 63 | Sun Nov 29, 2026 · 2:38 AM CST | [`14d5ab6`](https://github.com/Soulofmico/venneysports/commit/14d5ab6416b7aa1f1ec0b03e22d2b0936d1bf3da) | docs: v22.8.0 community_posts Firestore rules and setup notes |
| 64 | Sun Nov 29, 2026 · 2:47 AM CST | [`0ab3adc`](https://github.com/Soulofmico/venneysports/commit/0ab3adc6b2f870275dd8ffd36973fec2c50be495) | docs: community_posts reads require a signed-in user |
| 65 | Sun Nov 29, 2026 · 3:10 AM CST | [`c2a46ca`](https://github.com/Soulofmico/venneysports/commit/c2a46ca08ae6edb0adc922548f1e6feaf7320efc) | v22.8.1: lock community display name to the account username |
| 66 | Sun Nov 29, 2026 · 3:10 AM CST | [`9b21f5e`](https://github.com/Soulofmico/venneysports/commit/9b21f5e35b366c2bdabddf818044a3548f8147c4) | changelog: v22.8.1 lock community display name to the account username |
| 67 | Sun Nov 29, 2026 · 3:21 AM CST | [`e02e3b6`](https://github.com/Soulofmico/venneysports/commit/e02e3b632286a8ba9c983261f0dd40827f3003bf) | v22.8.2: signup list and email alert, Community tab, remove badge white ring |
| 68 | Sun Nov 29, 2026 · 3:21 AM CST | [`fecf079`](https://github.com/Soulofmico/venneysports/commit/fecf0794666b29ae509b50ea2bcdecf057d130ff) | changelog: v22.8.2 signup list and email alert, Community tab, badge ring |
| 69 | Sun Nov 29, 2026 · 3:38 AM CST | [`5d8bddc`](https://github.com/Soulofmico/venneysports/commit/5d8bddc4f622ad0c13c759862d84171c3c6abb3c) | v22.8.3: space out bottom nav labels so Community does not crowd Trends or More |
| 70 | Sun Nov 29, 2026 · 3:38 AM CST | [`b6162d2`](https://github.com/Soulofmico/venneysports/commit/b6162d2f07046bc7baf660c04c43bc68c8ae00ad) | changelog: v22.8.3 space out bottom nav labels |
| 71 | Sun Nov 29, 2026 · 3:42 AM CST | [`e279641`](https://github.com/Soulofmico/venneysports/commit/e279641923f6d53be5aac89f92903cf364465f1c) | v22.8.4: turn on new-account email alerts with the public Web3Forms key |
| 72 | Sun Nov 29, 2026 · 3:42 AM CST | [`25d8bab`](https://github.com/Soulofmico/venneysports/commit/25d8bab1520522301bb6084a243b7704badfd2e6) | changelog: v22.8.4 public Web3Forms key configured for signup alerts |
| 73 | Sun Nov 29, 2026 · 4:08 AM CST | [`2ce5088`](https://github.com/Soulofmico/venneysports/commit/2ce5088dab259946deedc674f58b7b270d439ef4) | v22.8.5: add Community groups and follow |
| 74 | Sun Nov 29, 2026 · 4:08 AM CST | [`7238257`](https://github.com/Soulofmico/venneysports/commit/723825720593fe2533169757eeca3d0f9ea3f734) | changelog: v22.8.5 Community groups and follow |
| 75 | Sun Nov 29, 2026 · 4:24 AM CST | [`96bfcf2`](https://github.com/Soulofmico/venneysports/commit/96bfcf212eb939003b0f0f3ee3c0e59e939852f4) | v22.8.6: private group posts, host and moderators, and invites |

---
Source: GitHub API commit list for `main`, fetched Nov 29, 2026 4:24 AM CST. Each SHA links to the commit on GitHub.
