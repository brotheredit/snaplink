
# SnapLink — Firebase Full (Colorful + Dark Mode)
A multi‑page, mobile‑friendly social app UI with **Firebase Auth** (incl. **Google Sign‑In**), **Firestore**, **Storage**, **App Check**, **followers**, **real‑time notifications**, and **email verification before posting**.

## Pages
- `index.html` (Feed with composer + stories + posts)
- `explore.html` (Trending & Discover)
- `messages.html` (Messenger‑style chat)
- `profile.html` (Profile with followers + posts grid)
- `settings.html` (Account, privacy, dark mode, email verification)
- `404.html`

## Quick Start (Firebase)
1. Create a **Firebase** project and a **Web app**. Copy the SDK config.
2. Enable **Authentication** providers: *Email/Password* and *Google*.
3. Enable **Firestore** (production mode), **Storage**.
4. (Recommended) Set up **App Check** with reCAPTCHA v3; copy the site key.
5. In `/scripts/firebase-config.js`, paste your config and site key.
6. Deploy locally or with Firebase Hosting.

### Security Rules
- Firestore: see `firestore.rules`. Requires **email verified** to create posts.
- Storage: see `storage.rules`.

## Google Sign‑In
Click **Login** in the top bar to sign in with Google. Email verification required for Email/Password accounts before posting (`Settings` → "Send verification email").

## Followers & Notifications
- Follow from Profile page (Follow/Unfollow).
- Notifications appear as toasts (follow, like, message) via Firestore **onSnapshot**.

## Deploy
- Quick test: open `index.html` with a local server (VS Code Live Server) or Firebase Hosting.
- Firebase Hosting:
  ```bash
  npm i -g firebase-tools
  firebase login
  firebase init hosting  # choose 'Use an existing project' and set public to '.'
  firebase deploy
  ```

## Notes
- This is a **front‑end** demo. For production, consider Cloud Functions to validate likes/comments and send push notifications.
- You can swap the styles in `styles.css` to adjust colors or spacing.


## v4 — Distinct UI + Push + Profile URLs
- **Unique visual language** (no lookalike components): three‑column layout, masonry feed, pill controls, new actions (Applaud/Reply/Boost), custom icons.
- **Push notifications (FCM)**: add your VAPID key and config; service worker included.
- **Profile URLs**: `/@handle` routes to `profile.html?u=...` via Firebase Hosting rewrite.
- **People to Follow**: suggestions panel on Feed.
