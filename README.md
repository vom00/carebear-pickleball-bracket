# Carebear Baskets — Live Pickleball Bracket 🥒🏓

A single-page, live single-elimination tournament bracket for the **Carebear Baskets**
charity pickleball tournament. Viewers watch the bracket update in real time; admins log
in to set winners, assign byes, and fix team names.

It's **one static file** (`index.html`) — no build step, no server of your own.

---

## How it works

- **Viewer mode (default):** anyone can watch the bracket. Read-only. No login.
- **Admin mode:** click **Admin login** → `admin` / `ilovepickles`. Tap a team in any
  match to advance it; re-tap (or **Undo**) to re-pick. Use **Edit teams** to fix
  names/players. Changes sync to everyone instantly (with Firebase) or are saved locally
  (without it).

> ⚠️ **Security note:** the admin password is hardcoded in the page's JavaScript, so it's
> visible to anyone who views the source. That's fine for a low-stakes school event (worst
> case: someone edits a pickleball bracket). For real security, switch to **Firebase
> Authentication + Firestore Security Rules** so the password never lives in the browser.
> This is also noted in a comment at the top of `index.html`.

---

## 1) Run it locally

It's just a file — open `index.html` in any browser, or serve it:

```bash
# from this folder
python -m http.server 8000
# then visit http://localhost:8000
```

Without a Firebase config it automatically runs in **local demo mode** (saves to your
browser's `localStorage`). Great for testing. Edits won't sync between devices in this mode.

---

## 2) Turn on live sync (Firebase — free)

Live cross-device sync uses Firebase Firestore (free Spark tier).

1. Go to <https://console.firebase.google.com> → **Add project** (any name, free).
2. **Build → Firestore Database → Create database** → start in **test mode** (fine for the
   event). Pick a region close to you.
3. **Project settings** (⚙️ gear) → scroll to **Your apps** → click the **Web** icon
   `</>` → register the app → copy the `firebaseConfig` values.
4. Open `index.html`, find the block marked **`👉 PASTE YOUR CONFIG HERE 👈`**, and paste
   your values:

   ```js
   const firebaseConfig = {
     apiKey: "AIza...",          // <-- your values
     authDomain: "yourproj.firebaseapp.com",
     projectId: "yourproj",
     storageBucket: "yourproj.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234:web:abcd"
   };
   ```

That's it. As soon as `apiKey` is filled in, the app switches from localStorage to live
Firestore automatically. The whole bracket is stored as one document:
collection **`tournament`**, document **`bracket`**.

> **Test mode** leaves the database open for ~30 days. For an event that's fine. If you want
> it locked down, use the rules below.

### Optional: Firestore security rules

In the Firebase console go to **Firestore Database → Rules**, paste this, and click
**Publish**. It's safer than wide-open test mode: it limits everything to the single bracket
document, lets anyone *read* it, and auto-expires *write* access after your event date.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // The only document this app uses.
    match /tournament/bracket {
      allow read: if true;                                  // anyone can watch the bracket
      allow write: if request.time < timestamp.date(2026, 6, 12);  // edits allowed until the day after the event
    }

    // Everything else is locked.
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

> **Honest caveat:** because this app uses a hardcoded password instead of Firebase
> Authentication, these rules can't tell an "admin" from anyone else — during the event,
> anyone who finds the link *could* technically write to the bracket. That matches the same
> low-stakes trust model as the password. For true admin-only writes, add **Firebase Auth**
> and change the write rule to `allow write: if request.auth != null;`.

---

## 3) Deploy to Netlify (no server needed)

**Easiest — drag & drop:**

1. Go to <https://app.netlify.com/drop>.
2. Drag this whole folder (the one containing `index.html`) onto the page.
3. Netlify gives you a live URL. Done. Share it with everyone.

**Or connect a Git repo:** push this folder to GitHub, then in Netlify choose
*Add new site → Import from Git*. Leave the build command **empty** and set the publish
directory to the folder with `index.html` (usually `.`). It's a static site, so there's
nothing to build.

To update later, change `index.html` and drag the folder again (or push to Git).

---

## Editing the tournament

Everything is editable from **Admin mode** in the browser (team names, players, winners,
byes, full reset). If you'd rather pre-edit the starting data, the seed teams and the 14
first-round pairings live near the top of `index.html` under **`SEED DATA`**.

## Bracket structure & byes

28 teams → the bracket reduces by half each round: **28 → 14 → 7 → 4 → 2 → 1**
(Round of 28 → Round of 14 → Quarterfinals → Semifinals → Final → Champion).

Because 28 isn't a power of two, the 7-team round produces one **bye**: that match is
clearly labelled *"Bye round"* and the lone team advances automatically — never silently.
Admins can also give an ad-hoc bye to any present team (e.g. a no-show opponent) just by
tapping that team. Changing a winner upstream automatically re-flows and clears any stale
results below it.

---

Made with 💗 for Carebear Baskets. Main site: <https://carebearbaskets.netlify.app/>
