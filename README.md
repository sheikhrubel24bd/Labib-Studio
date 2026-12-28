# Labib Studio Website

Responsive Bengali story showcase website. Videos are hosted on YouTube/Facebook; this site only displays cards and opens the original link.

## Firebase setup required before deployment
1. Create/select a Firebase project and register a Web App.
2. Copy the Web App config into `firebase-config.js`.
3. Enable Firestore and Firebase Authentication (Email/Password).
4. Add site administrator in Firebase Authentication.
5. Create a `stories` collection. Each document: `title` (string), `url` (string), optional `coverUrl` (string), `published` (boolean), `createdAt` (timestamp).
6. Set `siteSettings.youtubeUrl` and `siteSettings.facebookUrl`.

No demo video records are included. No localStorage-based fake admin panel is included. Admin publishing interface will be added after the Firebase project details and admin account are configured.

## Deploy
Enable GitHub Pages for the repository root (main branch).