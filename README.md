# 4 Kings Club — Live Shared Tournament

This version uses Firebase Realtime Database + Firebase Authentication:
- Everyone opening the same GitHub Pages URL sees the same live table.
- Only the authenticated admin can edit scores, points, and match winners.
- The exact Round of 16 fixture order is retained.
- Top four in each group qualify automatically.
- Data is shared across devices through Firebase.

## 1. Create Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. Add a Web App (`</>` icon) and copy its Firebase config.
3. In Project settings → Your apps, copy the config values into `firebase-config.js`.
4. In Build → Realtime Database, create a database. Copy its database URL into `databaseURL` in `firebase-config.js`.
5. In Build → Authentication → Sign-in method, enable **Email/Password**.
6. In Authentication → Users, add your admin email and password.

## 2. Set database rules
1. In Realtime Database → Rules, paste the contents of `database.rules.json`.
2. Replace `PASTE_ADMIN_UID` with your admin user's UID from Authentication → Users.
3. Publish the rules.

These rules let anyone read the public tournament, but only that one signed-in UID can write. Do not make database writes public.

## 3. Publish on GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html`, `firebase-config.js`, and `database.rules.json` to the repository root.
3. Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.
4. Share the published `https://YOUR-USERNAME.github.io/REPOSITORY/` link.

## Important
- Keep the Firebase config in `firebase-config.js`; Firebase web config is not a password. Security is enforced by Authentication and Realtime Database Rules.
- Never share the admin password or admin UID with players.
- Admin must sign in on the website to edit. Visitors can view live updates.
- The first admin visit initializes the shared tournament if the database is empty.
