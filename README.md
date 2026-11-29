# ZAJ's Family Birthdays (GitHub Pages + Firebase, installable app)

Static site + Firebase Auth (Google sign-in) + Firestore. Free Spark plan is enough.

## Files
- `index.html` the whole app (English / Malay, light / dark)
- `manifest.webmanifest`, `sw.js`, `panda.png` and the 5 icon `.png` files make it installable (icon = the panda). Everything sits in ONE flat folder, no sub-folders.
- `firestore.rules` security rules (publish these in Firebase)
- `firebase.json` only needed if you also use Firebase Hosting

## Setup
1. Firebase console > project `zaj-birthday`: enable **Authentication > Google**, create **Firestore**.
2. Firestore > Rules: paste `firestore.rules`, **Publish**. (Owner email is `zulfa37z@gmail.com`; change it here AND in `index.html` if needed.)
3. Authentication > Settings > **Authorized domains**: add `<username>.github.io`.
4. Upload ALL 11 files to the ROOT of the repo (same level as index.html), then Settings > Pages > main / root.
5. Open the site, sign in as the owner, tap **Load the original 44 people** (shown when the list is empty).

## Install on a phone
- Android / Chrome: menu (avatar) > **Install app**, or Chrome menu > Install app.
- iPhone / Safari: Share > **Add to Home Screen**.

## Updating the app later
Replace the files in GitHub. If the phone still shows the old version, close the app and open it again once.
If you change files a lot, bump `CACHE = 'zaj-birthdays-v1'` in `sw.js` to `v2`.
