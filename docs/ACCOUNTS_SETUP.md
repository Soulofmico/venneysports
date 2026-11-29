# VenneySports Accounts Setup (Firebase)

VenneySports v22.6 ships with cloud accounts **built but switched off**. Until you finish the steps below, the app shows "Accounts are almost ready" and keeps everything on the device, just like before. Nothing breaks and nobody loses data.

Plan on about 15 minutes. Firebase's free Spark plan is enough.

---

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and click **Add project**.
2. Name it, for example `venneysports`. Google Analytics is optional; you can leave it off.
3. Open the new project, click the **Web** icon (`</>`) under "Get started by adding Firebase to your app", and register a web app called `VenneySports`. You do **not** need Firebase Hosting, because the site stays on GitHub Pages.
4. Firebase now shows a `firebaseConfig` block. Keep that tab open; you'll need it in step 6.

## 2. Turn on sign-in methods
Go to **Build → Authentication → Get started → Sign-in method**:
1. **Email/Password**: Enable it and save. Leave "Email link" off.
2. **Google**: Enable it, pick a **project support email** from the dropdown, and save.
   - The support email lives only in the Firebase console. It is never added to the app's code or UI.

## 3. Authorize the site's domain
Go to **Authentication → Settings → Authorized domains → Add domain** and add:
```
soulofmico.github.io
```
(`localhost` and `<project>.firebaseapp.com` are already listed by default.) Without this, Google sign-in fails with an "unauthorized domain" message.

## 4. Create the Firestore database
Go to **Build → Firestore Database → Create database**:
- Choose a location near your users (for example `nam5 (us-central)`). This can't be changed later.
- Start in **production mode**.

## 5. Paste the security rules
In **Firestore Database → Rules**, replace everything with the rules below and click **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Each signed-in user can read and write ONLY their own document.
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
      match /{document=**} {
        allow read, write: if request.auth != null && request.auth.uid == uid;
      }
    }
    // Official role badges (v22.7). Public read; writes only from the Firebase console (or later, an Admin SDK).
    // Document shape: config/roles = { uids: { "<firebaseUid>": { role: "owner"|"vp"|"admin"|"staff"|"founder"|"tester", testerNum?: 1 } } }
    // Use Firebase UIDs only. Never store emails, phone numbers, or addresses in this document.
    match /config/roles {
      allow read: if true;
      allow write: if false;
    }
    // Shared community feed (v22.8). Signed-in read. Create only as yourself; update likes/comments only; delete only by the author.
    match /community_posts/{postId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.resource.data.authorUid == request.auth.uid
        && request.resource.data.id == postId
        && request.resource.data.keys().hasAll(['id', 'name', 'text', 'sport', 'bet', 'at', 'authorUid', 'likes', 'comments'])
        && request.resource.data.name is string && request.resource.data.name.size() <= 40
        && request.resource.data.text is string && request.resource.data.text.size() <= 2000
        && request.resource.data.sport is string && request.resource.data.sport.size() <= 40
        && request.resource.data.authorUid is string && request.resource.data.authorUid.size() > 0 && request.resource.data.authorUid.size() <= 128
        && request.resource.data.at is number
        && request.resource.data.likes is list && request.resource.data.likes.size() <= 500
        && request.resource.data.comments is list && request.resource.data.comments.size() <= 200;
      allow update: if request.auth != null
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['likes', 'comments'])
        && request.resource.data.likes is list && request.resource.data.likes.size() <= 500
        && request.resource.data.comments is list && request.resource.data.comments.size() <= 200;
      allow delete: if request.auth != null && request.auth.uid == resource.data.authorUid;
    }
    // Everything else is closed.
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

Each account's data lives in one document, `users/{uid}`. No one can read anyone else's.

Community posts live in `community_posts`. Only signed-in users can read them. A signed-in user can create a post only with their own `authorUid`, can update only `likes` and `comments`, and can delete only their own posts. **You must publish these updated rules in the Firebase console** (Firestore → Rules → Publish) before shared Community works on the live site. Until then, posts stay on each device.

Role badges (CEO / Owner, VP, Admin, Staff, Founding Tester, numbered Tester) are assigned in a separate document, `config/roles`, keyed by Firebase UID. The app never looks up roles by email, and it never ships personal emails in the client. Until you publish the updated rules above and add UIDs to `config/roles`, badges can still be previewed locally for testing, but they will not appear on a live account.

### Assigning badges (after an account exists)
1. In **Authentication → Users**, copy the Firebase UID of the account (not the email).
2. In **Firestore**, create or edit the document `config/roles` with a map like:

```
{
  "uids": {
    "THE_OWNER_UID": { "role": "owner" },
    "THE_VP_UID": { "role": "vp" },
    "A_TESTER_UID": { "role": "tester", "testerNum": 2 }
  }
}
```

3. Allowed `role` values: `owner`, `vp`, `admin`, `staff`, `founder`, `tester`. For `tester`, set `testerNum` to the tester number (1, 2, …).
4. The CEO / Owner role also unlocks complimentary Veteran-tier access when the paywall is turned on. That privilege stays with the owner UID only. VP, Admin, Staff, Founding Tester and numbered Tester do not receive owner privileges.
5. The VP badge cannot show on a real account until that person has signed up and you have added their UID as `role: "vp"`.

## 6. Paste the config into the app

> **Done in v22.6.2:** the config for project `venneysports-6d774` is already in `src/auth_config.js` and live. Until steps 2–5 are finished, the app shows plain messages such as "This sign-in option isn't turned on yet" or "Cloud sync isn't turned on yet" and keeps everything on the device. The instructions below are only needed if the project ever changes.
Open `src/auth_config.js` and fill in the values from step 1:

```js
const VS_AUTH_CONFIG = {
  apiKey: 'AIza...',
  authDomain: 'your-project.firebaseapp.com',
  projectId: 'your-project',
  appId: '1:1234567890:web:abc123',
  storageBucket: 'your-project.appspot.com',   // optional
  messagingSenderId: '1234567890'              // optional
};
```

Accounts switch on only when `apiKey`, `authDomain`, `projectId` and `appId` are all filled in. Then rebuild and redeploy (`python3 build.py` and the usual deploy). You can also just send the config block to the bot and ask it to wire it in.

> **Is it safe to publish this config?** Yes. A Firebase *web* config is public by design: it only identifies the project. Security comes from the Firestore rules in step 5 and the authorized domains in step 3. Never put a **service-account key** or any admin secret in the app.

## 7. Before you announce accounts (important)
- **Update the Privacy Policy and Terms of Service in the app.** Right now they say data stays on the device. With accounts on, a signed-in user's bets and settings are also stored in your Firebase project. Say what is stored, that it's used only for sync, and that users can delete it from Account → "Delete account and cloud data".
- Optional: in **Authentication → Templates**, customize the **Email address verification** and **Password reset** emails (sender name, wording). Since v22.6.4 the app sends the verification email automatically after an email/password sign-up. Google accounts don't need one.
- Optional: in **Authentication → Settings → User actions**, keep "Enable create (sign-up)" and "Enable delete" on.

## 8. Test it live
1. Open https://soulofmico.github.io/venneysports/ on your phone, then ☰ → **Sign in / Create account**.
2. Create an account with email, then sign out and sign back in.
3. Try **Continue with Google**. On iPhone Safari, if the popup is blocked, the app falls back to a full-page redirect automatically.
4. Open the app on a second device, sign in, and your bets should appear.
5. In the Firebase console, open **Firestore → users**. You should see one document per account.

---

## Email verification (v22.6.4)
- Right after creating an account with email and password, the app asks Firebase to send a verification email and says "We sent a verification email. Check your inbox and spam."
- Account screen: **Resend verification email** (once every 60 seconds; Firebase's own too-many-requests limit is shown in plain words) and **I've verified**, which reloads the account and shows "Email verified".
- Verification does **not** block using the app or cloud sync yet. Firestore rules don't require it.
- If emails don't arrive: check spam, check **Authentication → Templates → Email address verification** is enabled, and check **Authentication → Users** to confirm the account exists. Firebase's default sender is `noreply@<project>.firebaseapp.com`.

## Usernames (v22.7.1)
- On **Create account**, there is an optional **Username** field (3–20 characters, letters, numbers and underscores only). If you enter one, it becomes your profile handle (@username), the name on the Account screen, your Community display name, and the Firebase Auth display name, and it is stored on your cloud account document.
- Sign-in still asks only for email and password. After you sign in, the app restores the username from the cloud profile (or from the account record / a handle already saved as the Auth display name). A blank value never overwrites a username you already set.
- Saving a username in **Edit profile** also updates the Auth display name and uploads with the next sync (triggered immediately, not only on the 4-second watcher).
- If you do not change your username, it stays exactly as entered and stored. Sign-in, profile load, sync, and saving Edit profile with the field unchanged will not reset it or replace it with an email prefix or a Google name.
- Google full names (for example a first and last name) are not turned into a handle automatically. You can still pick a username in Edit profile; the editor will suggest a sanitized version of the Google name if you do not already have one.


## Usernames (v22.7.3)
- Capital letters are kept exactly as typed on sign-up, Edit profile, the Community display name, the Auth display name, and the cloud account username, and they are shown that way everywhere. Reserved and already-taken checks are case-insensitive, so the same name with different capitalization cannot be taken twice.
- A username or Community display name that contains offensive language is rejected with the message "Username not allowed" and is not written to the device, the Auth display name, or the cloud account. The same check runs at sign-up before an account is created. Usernames already stored are left unchanged.

## Community posts and badges (v22.7.2)
- Each community post stores the author's Firebase UID (`authorUid`) when it is created. The badge on a post is resolved only from that UID against `config/roles`. The viewer's own badge is never applied to someone else's post.
- Older posts that have no author UID are left exactly as typed (text, name, attached bet, likes, comments, time). They render with their stored name and with no badge.
- Sign-out and switching accounts do not delete the local post feed (`vs_community_v1`). Profile usernames are kept per account so one sign-in cannot overwrite another.



## Community posts (v22.8.0)
- When you are signed in, new Community posts are written to the Firestore collection `community_posts` (id, name, text, sport, bet, at, authorUid, likes, comments) and are visible to every signed-in user. The feed is fetched (and kept live) when you open Community.
- Posting requires sign-in. The author's badge comes from `config/roles` by `authorUid`, never from the viewer's role.
- Posts already on a device are not deleted. If a local post has your `authorUid`, it is uploaded once (idempotent by post id) so others can see it. Older posts with no account id stay on that device only.
- If you are signed out or offline, the app falls back to the local feed on this device.
- Display names on posts keep capital letters exactly as typed, and the same language check as usernames applies ("Username not allowed").
- The in-app Privacy Policy now states that signed-in Community posts are stored in Firebase and visible to other signed-in users.


## Community display name (v22.8.1)
- The username you enter at sign-up is the permanent default username for that account. It stays exactly as typed (including capital letters) until you change it in **Edit profile**. Signing in, refreshing the page, or switching accounts does not overwrite, reset, or replace it with a fallback name.
- On a new or cleared device, signing in restores that username from your cloud account (the profile document, the Auth display name, and the account record).
- While you are signed in, the Community **Display name** field is filled with your username, locked, and labeled "Uses your username; change it in Edit profile." New posts (saved on the device and in `community_posts`) always use that username as `name`, even if the field is edited in the page. Changing your username later only affects future posts; existing posts keep the name they were saved with.
- If you are signed in but have not set a username, you must set one in Edit profile before posting. If you are signed out, the display name field stays editable for any local-only use.

## What syncs
- Bets (including parlay legs and bets added from the slip reader)
- Starting bankroll, unit size, goal, bankroll ledger, risk limits, sportsbooks list
- Watchlist, alert settings, profile (username, avatar, bio, public-stats and hide-dollars flags), open bet slip, a few view preferences, groups and promos you saved

## What stays on the device
- Odds and trends caches, API quota counters, the notification feed
- The 21+ age confirmation (asked on each device)
- Older device-only profiles and their password hashes (never uploaded)
- Bet slip screenshots (never stored or uploaded anywhere)
- Community posts made without an account (no `authorUid`) — they are not uploaded

## How sync works (short version)
- Your phone stays the main copy, so the app works fully offline.
- Changes upload about 1.5 seconds after you save. The status reads **Synced / Syncing… / Offline**.
- On first sign-in, local bets and cloud bets are **merged**: matched by bet ID, with the newer edit winning. Nothing is thrown away. A one-time toast says "Synced X bets to your account".
- **Sign out** keeps the data on the device. **Sign out and clear this device** removes it locally, while the cloud copy stays. **Delete account** removes the cloud document and the login. Firebase may ask you to sign in again first, as a security step.
