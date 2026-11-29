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
    function isSignedIn() { return request.auth != null; }
    function groupExists(gid) { return exists(/databases/$(database)/documents/community_groups/$(gid)); }
    function groupData(gid) { return get(/databases/$(database)/documents/community_groups/$(gid)).data; }
    function isMemberOf(gid) {
      return isSignedIn() && groupExists(gid) && groupData(gid).members.hasAny([request.auth.uid]);
    }
    function hasModsField() {
      return resource.data.keys().hasAny(['mods']) && resource.data.mods is list;
    }
    function isHost() { return isSignedIn() && request.auth.uid == resource.data.ownerUid; }
    function isMod() { return isSignedIn() && hasModsField() && resource.data.mods.hasAny([request.auth.uid]); }
    function modsUnchanged() {
      return (hasModsField() && request.resource.data.mods == resource.data.mods)
        || (!hasModsField() && request.resource.data.mods.size() == 0);
    }
    function modsAreValid() {
      return request.resource.data.mods is list
        && request.resource.data.mods.size() <= 50
        && !request.resource.data.mods.hasAny([resource.data.ownerUid])
        && request.resource.data.members.hasAll(request.resource.data.mods);
    }
    function selfJoin() {
      return request.resource.data.members.hasAll(resource.data.members)
        && request.resource.data.members.size() == resource.data.members.size() + 1
        && request.resource.data.members.hasAny([request.auth.uid])
        && !resource.data.members.hasAny([request.auth.uid])
        && modsUnchanged();
    }
    function selfLeave() {
      return request.auth.uid != resource.data.ownerUid
        && resource.data.members.hasAll(request.resource.data.members)
        && request.resource.data.members.size() == resource.data.members.size() - 1
        && resource.data.members.hasAny([request.auth.uid])
        && !request.resource.data.members.hasAny([request.auth.uid])
        && !request.resource.data.mods.hasAny([request.auth.uid])
        && (
          (!hasModsField() && request.resource.data.mods.size() == 0)
          || (hasModsField() && !resource.data.mods.hasAny([request.auth.uid]) && request.resource.data.mods == resource.data.mods)
          || (hasModsField() && resource.data.mods.hasAny([request.auth.uid]) && resource.data.mods.hasAll(request.resource.data.mods) && request.resource.data.mods.size() == resource.data.mods.size() - 1)
        );
    }
    function hostAdd() {
      return isHost()
        && request.resource.data.members.hasAll(resource.data.members)
        && request.resource.data.members.size() == resource.data.members.size() + 1
        && modsUnchanged();
    }
    function hostKick() {
      return isHost()
        && resource.data.members.hasAll(request.resource.data.members)
        && request.resource.data.members.size() == resource.data.members.size() - 1
        && (
          (!hasModsField() && request.resource.data.mods.size() == 0)
          || (hasModsField() && resource.data.mods.hasAll(request.resource.data.mods) && request.resource.data.mods.size() >= resource.data.mods.size() - 1)
        );
    }
    function modKick() {
      return isMod() && !isHost()
        && resource.data.members.hasAll(request.resource.data.members)
        && request.resource.data.members.size() == resource.data.members.size() - 1
        && modsUnchanged();
    }
    function hostChangeMods() {
      return isHost()
        && request.resource.data.members == resource.data.members
        && request.resource.data.memberCount == resource.data.memberCount;
    }

    // Official role helpers and the v22.8.11 moderation ladder. config/roles is unchanged (public read, no client writes).
    // get() / exists() of the same document count once per request, so role lookups and the poster's
    // moderation/{uid} check stay well under the 10-get limit (community create adds one; group-post create adds that plus the existing group membership get).
    function rolesMap() {
      return exists(/databases/$(database)/documents/config/roles)
        && get(/databases/$(database)/documents/config/roles).data.keys().hasAny(['uids'])
        ? get(/databases/$(database)/documents/config/roles).data.uids
        : {};
    }
    function roleOf(uid) {
      return rolesMap() is map
        && rolesMap().keys().hasAny([uid])
        && rolesMap()[uid] is map
        && rolesMap()[uid].keys().hasAny(['role'])
        ? rolesMap()[uid].role
        : '';
    }
    function roleRank(role) {
      return role == 'owner' ? 5
        : role == 'vp' ? 4
        : role == 'admin' ? 3
        : role == 'staff' ? 2
        : 0;
    }
    function myRole() { return isSignedIn() ? roleOf(request.auth.uid) : ''; }
    function myRank() { return roleRank(myRole()); }
    function isStaffPlus() { return isSignedIn() && myRank() >= 2; }
    function isAdminPlus() { return isSignedIn() && myRank() >= 3; }
    function isVpPlus() { return isSignedIn() && myRank() >= 4; }
    function canSanctionTarget(uid) {
      return isSignedIn() && request.auth.uid != uid && myRank() >= 2 && myRank() > roleRank(roleOf(uid));
    }
    // Single flag: set to false and republish these rules to cut off staff reads of private group posts.
    // Also set VS_STAFF_GROUP_MONITOR to false in the app so the disclosure hides.
    function staffGroupMonitorOn() { return true; }
    function isStaffGroupMonitor() { return staffGroupMonitorOn() && isStaffPlus(); }
    function hasActiveSanction(uid) {
      return exists(/databases/$(database)/documents/moderation/$(uid))
        && (
          get(/databases/$(database)/documents/moderation/$(uid)).data.type == 'ban'
          || (
            get(/databases/$(database)/documents/moderation/$(uid)).data.keys().hasAny(['until'])
            && get(/databases/$(database)/documents/moderation/$(uid)).data.until is number
            && get(/databases/$(database)/documents/moderation/$(uid)).data.until > request.time.toMillis()
          )
        );
    }
    function isPosterSanctioned() {
      return isSignedIn() && hasActiveSanction(request.auth.uid);
    }
    function sanctionDurationOk() {
      let d = request.resource.data;
      let now = request.time.toMillis();
      let slack = 120000;
      let hour = 3600000;
      let day = 86400000;
      return (d.type == 'ban' && isVpPlus() && d.until == null)
        || (d.type == 'mute' && isStaffPlus() && d.until is number && d.until > now && d.until <= now + day + slack)
        || (d.type == 'suspend' && isAdminPlus() && d.until is number && d.until >= now + hour - slack && d.until <= now + (30 * day) + slack);
    }
    function validSanctionDoc() {
      return request.resource.data.keys().hasOnly(['type', 'until', 'reason', 'byUid', 'byRole', 'at'])
        && request.resource.data.type in ['mute', 'suspend', 'ban']
        && request.resource.data.reason is string
        && request.resource.data.reason.size() > 0
        && request.resource.data.reason.size() <= 500
        && request.resource.data.byUid == request.auth.uid
        && request.resource.data.byRole == myRole()
        && request.resource.data.byRole in ['staff', 'admin', 'vp', 'owner']
        && request.resource.data.at is number
        && (
          (request.resource.data.type == 'ban' && request.resource.data.until == null)
          || (request.resource.data.type != 'ban' && request.resource.data.until is number)
        )
        && sanctionDurationOk();
    }
    function canLiftType(type) {
      return (type == 'ban' && isVpPlus())
        || (type == 'suspend' && isAdminPlus())
        || (type == 'mute' && isStaffPlus());
    }
    // Each signed-in user can read and write ONLY their own document.

    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
      // Personal ROI log (v22.8.7). Own-only read/write/delete. Validated fields and sizes. No one else can read or delete these bets.
      match /roi_bets/{betId} {
        allow read: if isSignedIn() && request.auth.uid == uid;
        allow create, update: if isSignedIn() && request.auth.uid == uid
          && request.resource.data.id == betId
          && request.resource.data.keys().hasOnly(['id', 'sport', 'pick', 'stake', 'odds', 'result', 'date', 'createdAt', 'updatedAt'])
          && request.resource.data.sport is string && request.resource.data.sport.size() <= 40
          && request.resource.data.pick is string && request.resource.data.pick.size() <= 200
          && request.resource.data.stake is number && request.resource.data.stake >= 0 && request.resource.data.stake <= 1000000
          && request.resource.data.odds is number
          && request.resource.data.result in ['win', 'loss', 'push', 'pending']
          && request.resource.data.date is string && request.resource.data.date.size() <= 16
          && request.resource.data.createdAt is number
          && request.resource.data.updatedAt is number;
        allow delete: if isSignedIn() && request.auth.uid == uid;
      }
    }
    // Official role badges (v22.7). Public read; writes only from the Firebase console (or later, an Admin SDK).
    // Document shape: config/roles = { uids: { "<firebaseUid>": { role: "owner"|"vp"|"admin"|"staff"|"founder"|"tester", testerNum?: 1 } } }
    // Use Firebase UIDs only. Never store emails, phone numbers, or addresses in this document.
    match /config/roles {
      allow read: if true;
      allow write: if false;
    }
    // Shared community feed (v22.8). Main-feed posts only (no groupId). Signed-in read. Create only as yourself; update likes/comments only; delete only by the author.
    match /community_posts/{postId} {
      allow read: if isSignedIn();
      allow create: if isSignedIn()
        && !isPosterSanctioned()
        && request.resource.data.authorUid == request.auth.uid
        && request.resource.data.id == postId
        && request.resource.data.keys().hasAll(['id', 'name', 'text', 'sport', 'bet', 'at', 'authorUid', 'likes', 'comments'])
        && request.resource.data.keys().hasOnly(['id', 'name', 'text', 'sport', 'bet', 'at', 'authorUid', 'likes', 'comments'])
        && request.resource.data.name is string && request.resource.data.name.size() <= 40
        && request.resource.data.text is string && request.resource.data.text.size() <= 2000
        && request.resource.data.sport is string && request.resource.data.sport.size() <= 40
        && request.resource.data.authorUid is string && request.resource.data.authorUid.size() > 0 && request.resource.data.authorUid.size() <= 128
        && request.resource.data.at is number
        && request.resource.data.likes is list && request.resource.data.likes.size() <= 500
        && request.resource.data.comments is list && request.resource.data.comments.size() <= 200;
      allow update: if isSignedIn()
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['likes', 'comments'])
        && request.resource.data.likes is list && request.resource.data.likes.size() <= 500
        && request.resource.data.comments is list && request.resource.data.comments.size() <= 200;
      allow delete: if isSignedIn() && request.auth.uid == resource.data.authorUid;
    }
    // Community groups (v22.8.6). Signed-in read of the group doc (name, description, members). Host is ownerUid; mods is a list of moderator UIDs (max 50, subset of members, host excluded).
    // Create as host with yourself as the only member and mods empty. Delete only by the host. Host cannot be removed from members. members capped at 200. No emails, phones, or other PII.
    // Updates may only change members, memberCount, and mods:
    //   self-join (add only yourself); self-leave (remove only yourself, not the host; drop yourself from mods if needed);
    //   host add (add one member); host kick (remove one member, not the host; drop them from mods if needed);
    //   moderator kick (remove one regular member only; cannot kick the host or a moderator; mods unchanged);
    //   host change mods only (promote or demote).
    // Document shape: community_groups/{groupId} = { id, name, description, ownerUid, createdAt, members, memberCount, mods }.
    match /community_groups/{groupId} {
      allow read: if isSignedIn();
      allow create: if isSignedIn()
        && request.resource.data.id == groupId
        && request.resource.data.ownerUid == request.auth.uid
        && request.resource.data.keys().hasOnly(['id', 'name', 'description', 'ownerUid', 'createdAt', 'members', 'memberCount', 'mods'])
        && request.resource.data.name is string && request.resource.data.name.size() > 0 && request.resource.data.name.size() <= 40
        && request.resource.data.description is string && request.resource.data.description.size() <= 200
        && request.resource.data.ownerUid is string && request.resource.data.ownerUid.size() > 0 && request.resource.data.ownerUid.size() <= 128
        && request.resource.data.createdAt is number
        && request.resource.data.members is list
        && request.resource.data.members.size() == 1
        && request.resource.data.members[0] == request.auth.uid
        && request.resource.data.memberCount == 1
        && request.resource.data.mods is list
        && request.resource.data.mods.size() == 0;
      allow update: if isSignedIn()
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['members', 'memberCount', 'mods'])
        && request.resource.data.members is list
        && request.resource.data.members.size() <= 200
        && request.resource.data.memberCount is number
        && request.resource.data.memberCount == request.resource.data.members.size()
        && request.resource.data.members.hasAny([resource.data.ownerUid])
        && modsAreValid()
        && (selfJoin() || selfLeave() || hostAdd() || hostKick() || modKick() || hostChangeMods());
      allow delete: if isSignedIn() && request.auth.uid == resource.data.ownerUid;
      // Private group posts (v22.8.6, staff monitor in v22.8.11). Members can read, create, and update likes/comments. Author can delete.
      // When staffGroupMonitorOn() is true, staff/admin/VP/owner may also read (including queries) to monitor conduct. Flip that flag and republish to cut off those reads.
      // Querying this subcollection is allowed in full for a member or a staff monitor, and denied in full for anyone else.
      match /posts/{postId} {
        allow read: if isMemberOf(groupId) || isStaffGroupMonitor();
        allow create: if isMemberOf(groupId)
          && !isPosterSanctioned()
          && request.resource.data.authorUid == request.auth.uid
          && request.resource.data.id == postId
          && request.resource.data.groupId == groupId
          && request.resource.data.keys().hasAll(['id', 'name', 'text', 'sport', 'bet', 'at', 'authorUid', 'likes', 'comments', 'groupId'])
          && request.resource.data.keys().hasOnly(['id', 'name', 'text', 'sport', 'bet', 'at', 'authorUid', 'likes', 'comments', 'groupId'])
          && request.resource.data.name is string && request.resource.data.name.size() <= 40
          && request.resource.data.text is string && request.resource.data.text.size() <= 2000
          && request.resource.data.sport is string && request.resource.data.sport.size() <= 40
          && request.resource.data.authorUid is string && request.resource.data.authorUid.size() > 0 && request.resource.data.authorUid.size() <= 128
          && request.resource.data.at is number
          && request.resource.data.likes is list && request.resource.data.likes.size() <= 500
          && request.resource.data.comments is list && request.resource.data.comments.size() <= 200
          && request.resource.data.groupId is string && request.resource.data.groupId.size() > 0 && request.resource.data.groupId.size() <= 128;
        allow update: if isMemberOf(groupId)
          && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['likes', 'comments'])
          && request.resource.data.likes is list && request.resource.data.likes.size() <= 500
          && request.resource.data.comments is list && request.resource.data.comments.size() <= 200;
        allow delete: if isSignedIn() && request.auth.uid == resource.data.authorUid;
      }
    }
    // Group invites (v22.8.6). group_invites/{groupId_inviteeUid} = { groupId, groupName, inviterUid, inviteeUid, createdAt, status }. No PII.
    // Only the host or a moderator of that group can create a pending invite. The invitee, inviter, or host can read or delete. No updates.
    match /group_invites/{inviteId} {
      allow read: if isSignedIn()
        && (
          request.auth.uid == resource.data.inviteeUid
          || request.auth.uid == resource.data.inviterUid
          || (groupExists(resource.data.groupId) && groupData(resource.data.groupId).ownerUid == request.auth.uid)
        );
      allow create: if isSignedIn()
        && request.resource.data.inviterUid == request.auth.uid
        && request.resource.data.inviteeUid is string
        && request.resource.data.inviteeUid.size() > 0
        && request.resource.data.inviteeUid.size() <= 128
        && request.resource.data.inviterUid != request.resource.data.inviteeUid
        && request.resource.data.groupId is string
        && request.resource.data.groupId.size() > 0
        && request.resource.data.groupId.size() <= 128
        && inviteId == request.resource.data.groupId + '_' + request.resource.data.inviteeUid
        && request.resource.data.keys().hasOnly(['groupId', 'groupName', 'inviterUid', 'inviteeUid', 'createdAt', 'status'])
        && request.resource.data.groupName is string && request.resource.data.groupName.size() <= 40
        && request.resource.data.createdAt is number
        && request.resource.data.status == 'pending'
        && groupExists(request.resource.data.groupId)
        && !groupData(request.resource.data.groupId).members.hasAny([request.resource.data.inviteeUid])
        && (
          groupData(request.resource.data.groupId).ownerUid == request.auth.uid
          || (groupData(request.resource.data.groupId).keys().hasAny(['mods']) && groupData(request.resource.data.groupId).mods is list && groupData(request.resource.data.groupId).mods.hasAny([request.auth.uid]))
        );
      allow update: if false;
      allow delete: if isSignedIn()
        && (
          request.auth.uid == resource.data.inviteeUid
          || request.auth.uid == resource.data.inviterUid
          || (groupExists(resource.data.groupId) && groupData(resource.data.groupId).ownerUid == request.auth.uid)
        );
    }
    // Follows (v22.8.5). Signed-in read. Create only as yourself, no self-follow. Delete only by the follower. No updates. No PII.
    // Document shape: follows/{followerUid_followedUid} = { followerUid, followedUid, createdAt }.
    match /follows/{followId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.resource.data.followerUid == request.auth.uid
        && request.resource.data.followedUid is string
        && request.resource.data.followedUid.size() > 0
        && request.resource.data.followedUid.size() <= 128
        && request.resource.data.followerUid != request.resource.data.followedUid
        && followId == request.resource.data.followerUid + '_' + request.resource.data.followedUid
        && request.resource.data.keys().hasOnly(['followerUid', 'followedUid', 'createdAt'])
        && request.resource.data.createdAt is number;
      allow update: if false;
      allow delete: if request.auth != null && request.auth.uid == resource.data.followerUid;
    }
    // Public username directory (v22.8.7). directory/{uid} = { uid, username, usernameLower }. Signed-in read. Create/update only by that uid. No deletes. No email, phone, badge, or other PII.
    match /directory/{uid} {
      allow read: if isSignedIn();
      allow create, update: if isSignedIn() && request.auth.uid == uid
        && request.resource.data.uid == uid
        && request.resource.data.keys().hasOnly(['uid', 'username', 'usernameLower'])
        && request.resource.data.username is string && request.resource.data.username.size() > 0 && request.resource.data.username.size() <= 40
        && request.resource.data.usernameLower is string && request.resource.data.usernameLower.size() > 0 && request.resource.data.usernameLower.size() <= 40
        && request.resource.data.usernameLower == request.resource.data.username.lower();
      allow delete: if false;
    }
    // Owner signup list (v22.8.2). Create-own only. The owner UID may read the list from a signed-in client; no client updates or deletes.
    // Document shape: signups/{uid} = { uid, username, email, createdAt, createdAtIso }.
    // The owner can also read and export this collection in the Firebase console (console access bypasses these rules).
    match /signups/{uid} {
      allow create: if request.auth != null
        && request.auth.uid == uid
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.keys().hasOnly(['uid', 'username', 'email', 'createdAt', 'createdAtIso'])
        && request.resource.data.uid is string && request.resource.data.uid.size() > 0 && request.resource.data.uid.size() <= 128
        && request.resource.data.username is string && request.resource.data.username.size() <= 40
        && request.resource.data.email is string && request.resource.data.email.size() <= 254
        && request.resource.data.createdAt is number
        && request.resource.data.createdAtIso is string && request.resource.data.createdAtIso.size() <= 40;
      allow read: if request.auth != null && request.auth.uid == 'KrCbOnCzNjTBSHfkJGGBkHvmM9W2';
      allow update, delete: if false;
    }
    // Moderation ladder (v22.8.11). moderation/{uid} = { type: 'mute'|'suspend'|'ban', until (ms, or null for a permanent ban), reason, byUid, byRole, at }.
    // Users can read their own doc. Staff and above can read any doc (to show status in Group Info and on posts).
    // Create/update only if the actor's role is strictly higher than the target's, and never against themselves.
    // Duration is role-gated: staff mute <= 24h; admin+ suspend 1h-30d; ban only VP/owner (until must be null).
    // Lift (delete): mute by staff+; suspend by admin+; ban only VP/owner. Lift of mute/suspend also requires a higher rank than the target.
    match /moderation/{uid} {
      allow read: if isSignedIn() && (request.auth.uid == uid || isStaffPlus());
      allow create, update: if canSanctionTarget(uid) && validSanctionDoc();
      allow delete: if isSignedIn()
        && request.auth.uid != uid
        && resource.data.type in ['mute', 'suspend', 'ban']
        && canLiftType(resource.data.type)
        && (resource.data.type == 'ban' || canSanctionTarget(uid));
    }
    // Append-only staff log. mod_log/{id} = { targetUid, action: 'sanction'|'lift', type, until, reason, byUid, byRole, at }. No client updates or deletes.
    match /mod_log/{logId} {
      allow read: if isStaffPlus();
      allow create: if isSignedIn()
        && request.resource.data.keys().hasOnly(['targetUid', 'action', 'type', 'until', 'reason', 'byUid', 'byRole', 'at'])
        && request.resource.data.targetUid is string
        && request.resource.data.targetUid.size() > 0
        && request.resource.data.targetUid.size() <= 128
        && request.resource.data.targetUid != request.auth.uid
        && request.resource.data.action in ['sanction', 'lift']
        && request.resource.data.type in ['mute', 'suspend', 'ban']
        && request.resource.data.reason is string
        && request.resource.data.reason.size() <= 500
        && request.resource.data.byUid == request.auth.uid
        && request.resource.data.byRole == myRole()
        && request.resource.data.byRole in ['staff', 'admin', 'vp', 'owner']
        && request.resource.data.at is number
        && (request.resource.data.until == null || request.resource.data.until is number)
        && (
          (request.resource.data.action == 'sanction'
            && request.resource.data.reason.size() > 0
            && canSanctionTarget(request.resource.data.targetUid)
            && sanctionDurationOk())
          || (request.resource.data.action == 'lift'
            && canLiftType(request.resource.data.type)
            && (request.resource.data.type == 'ban' || canSanctionTarget(request.resource.data.targetUid)))
        );
      allow update, delete: if false;
    }
    // Everything else is closed.
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

Each account's data lives in one document, `users/{uid}`. No one can read anyone else's. A personal ROI log (sport, pick, stake, American odds, result, date) lives in the subcollection `users/{uid}/roi_bets/{betId}`. Only that signed-in user can read, create, update, or delete their own bets; fields and sizes are validated in the rules. The previous recursive `users/{uid}/{document=**}` wildcard was removed so those checks cannot be bypassed. There are no other user subcollections today.

A signed-in username directory lives in `directory/{uid}` and stores only `{ uid, username, usernameLower }` — no email, phone, badge, or other personal information. Any signed-in user can read it (needed for a prefix search). A user can create or update only their own entry; deletes are denied. Starting in v22.8.8, the app writes the current user's own entry when they sign in or the app starts (not only after a successful cloud sync). If that write fails (for example the rules were not published yet), it retries on the next app focus, when a host or moderator opens the group Info / invite panel, and about every 60 seconds while that panel is open, up to a few tries. The invite panel shows whether your username is listed, or that it could not be listed yet. A search with no matches tells you the other person must open the app once while signed in after this update. Search also does an exact, case-insensitive `usernameLower` lookup if the prefix scan does not return an exact match. Role badges are still read from the already-public `config/roles` document, not stored on the directory doc. These retries do not change the Firestore rules. Starting in v22.8.8, group member lists, host/mod labels, invite search, and chat sender names resolve the current username from `directory/{uid}` (with a short in-memory cache, about 60 seconds) and only fall back to a name stored on the group or post if the directory entry is missing. Renaming your username still publishes your own directory entry. No new Firestore rules are required for that lookup — signed-in users can already read `directory/{uid}`. Feed comments are written to the existing `comments` array on the post (main feed or group post); that path is unchanged and still needs no new rules. Home preview cards no longer include a comment form, so they do not share the same comment input IDs as the Community feed. Group chat tap-to-reply stores a short quoted line at the start of the message text (a leading ↪ line) rather than a new document field, so you do not need to republish Firestore rules for replies.

Community posts live in `community_posts` (the main Community feed only). Only signed-in users can read them. A signed-in user can create a post only with their own `authorUid`, can update only `likes` and `comments`, and can delete only their own posts. Main-feed posts must not include a `groupId`.

Community groups live in `community_groups` (name up to 40 characters, description up to 200, host UID, member UIDs capped at 200, member count, and a `mods` list of moderator UIDs capped at 50). Only signed-in users can read the group document. A signed-in user can create a group as the host with themselves as the first member and no moderators. Groups stay open for self-join and self-leave (the host cannot leave and should delete the group instead). The host can add a member by account ID, remove members, assign or remove moderators, and delete the group. Moderators can remove regular members only — they cannot delete the group, change the host, remove the host or another moderator, or assign moderators. The host cannot be removed from the members list. Private group posts live in the subcollection `community_groups/{groupId}/posts`. Only current members can read those posts, create them, or update likes and comments; the author can delete their own post. Non-members cannot read group posts at all, including via a list query. Older v22.8.5 group posts that may exist on `community_posts` are ignored and are no longer created.

Invites live in `group_invites/{groupId_inviteeUid}` (group id, group name, inviter UID, invitee UID, created time, and status `pending`). Only the host or a moderator of that group can create an invite, and only for someone who is not already a member. The invitee, the inviter, or the host can read or delete an invite; invites are not updated. The invitee accepts by adding themselves to the group (same as a join) and deleting the invite, or declines by deleting it. Hosts and moderators can search locked usernames in the Invite members panel (case-insensitive prefix, at least 2 characters, a short result list). Search uses `directory` only — it never opens `users/{uid}` (own-only) or `signups` (admin-only). You can still invite or add someone by account ID (Firebase UID), and you can also invite someone from their Community profile. New group, invite, follow, and directory documents store UIDs and display names only — no emails, phone numbers, or other personal information.

Follows live in `follows/{followerUid_followedUid}` (follower UID, followed UID, created time). Only signed-in users can read them; you can create a follow only as yourself (no self-follow) and delete only your own follow.

v22.8.10 is a slip-parser fix only and does not change Firestore rules. **v22.8.11 adds the moderation ladder** (`moderation/{uid}` and append-only `mod_log/{id}`) and staff monitoring of private group posts, and you **must republish** these updated rules in the Firebase console (Firestore → Rules → Publish) for those features to be enforced in the cloud. This block also still includes the v22.8.7 `directory` and `users/{uid}/roi_bets` rules and the earlier group, invite, follow, and signup rules. Until you publish the v22.8.11 block, mutes, suspensions, and bans will not be enforced by Firestore, and staff will not be able to read private group posts they are not a member of. `config/roles` is unchanged (public read, no client writes). A compact, comment-stripped copy of the same rules is in `docs/rules_min.txt` (and `/workspace/rules_min.txt` on the build box).

New accounts also create a document in `signups` (username, email, signup time, and account id). Clients can only create their own document; they cannot update or delete the list. The owner account listed in the rules may read the list when signed in. You can also view and export the list in the Firebase console (see “New-account list and email alert” below).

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
6. Starting in v22.8.9, a signed-in user who has a role/badge can see a private **Your role** permission list on their own Account page and in Edit profile. That list describes what their role means (for the owner, this includes complimentary Veteran-tier access if the paywall is on). Users with no role do not see a permissions section. Nobody sees another person's permission list — Community profiles and Group Info still show only the public badge chips (CEO, VP, Admin, and so on). `config/roles` stays public-read so those badges can appear for signed-out and regular viewers. No Firestore rules change is required for this.

## v22.8.9 (History nav, Following, faster group chat, change password)

- **Bottom navigation** no longer includes History. The seven tabs are Home, Odds, Live, Add, Trends, Community, and More. History remains in the top-right menu and still opens the History page.
- **Community → Following** sits between Feed and Groups. It filters the posts the feed already loaded, keeping only authors you follow (`listFollows` by your UID, with a short session cache). Your own posts are excluded. There is no new posts query and no rules change. Empty states: signed out ("Sign in to see posts from people you follow."); signed in with no follows ("Follow people to see their posts here"); follows but no posts yet ("No posts from people you follow yet.").
- **Group chat** sends a message into the thread immediately (a sending state, then confirm or rollback). While a group chat is open, posts are listened to with `onSnapshot` (same collection as before); the listener is stopped when you leave Community or that chat. New messages update the thread instead of remounting the whole Community view. Independent work uses `Promise.all` where it is safe, invite counts are cached briefly, and `vsCommunityOpen` is not awaited on every group-chat render. This is meant to keep Spark-plan reads lower than refetching the thread on every send. No new dependencies and no rules change.
- **Change password** is on Account (and in Edit profile when you have a password). Email/password cloud accounts reauthenticate with `EmailAuthProvider.credential` and `reauthenticateWithCredential`, then `updatePassword`, with a 10 second timeout and a busy state. Google-only accounts see "You signed in with Google. There is no password to change on this account." Local-only device accounts re-verify the current password against the stored hash and then store a new salted hash (`pbkdf2-sha256`, same as sign-up). Passwords are never logged or stored in plain text. The new password must be at least 8 characters (same as sign-up), must match the confirmation, and must differ from the current password.

## v22.8.10 (settled slip payout)

See [SLIP_UPLOAD.md](SLIP_UPLOAD.md). Settled FanDuel slips that show **WON ON FANDUEL** (or WON $X / Paid $X) are now recorded as a win with profit = payout − stake. This release does not change Firebase config or Firestore rules.

## v22.8.11 (moderation ladder)

Staff and team can mute a member from posting for up to 24 hours (for bad language or bullying) and can monitor private group posts when the single `VS_STAFF_GROUP_MONITOR` / `staffGroupMonitorOn()` flag is on. That monitoring is disclosed in the group panel and in the Privacy Policy; flipping the flag in the app **and** in these rules (then republishing) turns it off. Admins can do everything staff can, plus suspend a member from community posts for 1 hour up to 30 days; admins cannot ban. VP and owner can do everything admins can, plus issue a permanent ban, which only a VP or owner can lift.

Sanctions live in `moderation/{uid}` = `{ type: 'mute'|'suspend'|'ban', until (ms, or null for a permanent ban), reason, byUid, byRole, at }`. Each action (and each lift) also appends `mod_log/{id}`. Users can read their own moderation document. The rules block self-sanctions, sanctions of an equal or higher role, and out-of-range durations. A sanctioned user cannot create community or group posts (the rules use `get()` of `moderation/{uid}` and stay under the 10-get limit). In the app, a Moderate action appears on posts and in Group Info member rows only for permitted roles. Sanctioned users see a banner and a disabled composer with time remaining.

`config/roles` is unchanged. PAYWALL_ENABLED and REQUIRE_LOGIN stay false. The slip-parser fix from v22.8.10 is still included.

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



## New-account list and email alert (v22.8.2)

When a new account is created (email/password sign-up, or a first-time Google sign-in), the app does two fire-and-forget things. A failure never blocks sign-up.

### Signup list in Firestore (always attempted)

The client creates `signups/{uid}` with `{ uid, username, email, createdAt, createdAtIso }`. `createdAt` is milliseconds since 1970-01-01 UTC; `createdAtIso` is the same instant as a UTC ISO-8601 string. Other app clients cannot update or delete these documents. The owner UID in the published rules may read them when signed in. You can also read the running list in the Firebase console (console access is not limited by the client rules):

1. Open the Firebase console and the `venneysports-6d774` project.
2. Go to **Build → Firestore Database**.
3. Open the `signups` collection.
4. Sort by `createdAt` (or `createdAtIso`). Newest signups have the largest `createdAt`.
5. To export a copy: use **Firestore → Import/Export** and follow Google's export steps, or copy from the document table. The console table, ordered by `createdAt`, is the live signup list.

Accounts created before this release are not backfilled. Only new sign-ups from v22.8.2 onward appear.

**You must publish the updated rules in section 5** (Firestore → Rules → Replace with the block in this guide → **Publish**). Until you do, signup writes are denied and the list stays empty. Sign-up itself still succeeds.

Signup emails are stored only in this Firestore collection (and, if you turn email alerts on, in the alert message). They are never written to the public GitHub repository or to the GitHub Pages site files.

### Email alert (v22.8.4: public Web3Forms key configured)

Email uses [Web3Forms](https://web3forms.com) on the free plan (250 submissions per month, no billing, no credit card). The access key is public by design: it is an alias for your inbox, not a secret API key, and it is safe to ship in client-side code. The recipient is bound to the key in the Web3Forms dashboard, so the inbox address is not stored in the app.

A public Web3Forms access key is now configured in the app, so new-account email alerts are on (free plan, 250 submissions per month, no billing). The access key is public by design: it is an alias for the operations inbox, not a secret API key. The recipient is bound to the key in the Web3Forms dashboard, so the inbox address is not stored in the app. Each alert is titled "New VenneySports signup" and says a new person signed up for the VenneySports app, with the username, email, and signup time in US Central Time.

If the key ever needs to be replaced:

1. Go to https://web3forms.com and create a form using the VenneySports operations Gmail inbox (the same inbox used for owner alerts). Do not use a tester inbox or a personal inbox.
2. Confirm the email Web3Forms sends to that inbox, then copy the access key.
3. Paste the key into `src/auth_config.js` as `window.VS_SIGNUP_NOTIFY.accessKey` (or ask the bot to paste it and rebuild). Rebuild and deploy the app.
4. Optional check: create a throwaway account, then look in the operations inbox (and spam) for a message titled "VenneySports new signup" with the username, email, and signup time.

The Firestore list still requires the updated rules in section 5 to be published; until then, signup writes to `signups` are denied and the list stays empty, but sign-up itself and the email alert still succeed. Google Cloud Functions and the Trigger Email extension are not used; those would require the Blaze (billing) plan.

Web3Forms can be abused the same way a published email address can (someone who sees the key can send mail to that inbox). The free plan includes spam protection. Restricting the key to this site's domain is a paid feature and is not used.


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
