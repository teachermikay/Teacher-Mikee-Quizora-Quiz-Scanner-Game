# QUIZORA — Smart Classroom Quiz System
Made by Teacher Mikee

## Included Files
- `index.html` — Teacher Dashboard (Library, Quiz Editor, Classes, Live Quiz Mode, Reports, Printable QR Cards 1–50, Backup/Restore).
- `scanner.html` — iPad Safari Multi-Card QR Scanner (simultaneous multi-card scanning & A/B/C/D orientation detection).
- `firebase/database.rules.json` — Secure Firebase Spark Realtime Database security rules.
- `firebase/config-template.js` — Firebase config JSON template.
- `sample-data/sample_science_quiz.quizora.json` — Sample quiz ready to import.

## Quick Setup (Firebase Spark Free Plan)
1. Create a free Firebase project at https://console.firebase.google.com/
2. Enable **Authentication → Sign-in method → Email/Password**.
3. Create a **Realtime Database** (start in locked mode).
4. Open the **Rules** tab and paste the contents of `firebase/database.rules.json`, then click **Publish**.
5. Go to **Project Settings → Your Apps → Web App** and copy your Firebase config object as valid JSON.
6. Open `index.html`, click **⚙ Cloud**, paste your config JSON, and sign in or create your teacher account.

## GitHub Pages Hosting (Required HTTPS for iPad Camera)
1. Push the `QUIZORA/` folder to a GitHub repository.
2. Go to **Settings → Pages → Build and deployment → Deploy from branch (main)**.
3. Open `https://<username>.github.io/<repo>/index.html` on your laptop and `scanner.html` on your iPad Safari.
