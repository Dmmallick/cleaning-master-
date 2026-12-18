# CleanMate — shared room cleaning PWA

Cross-platform installable web app starter for 9 roommates (Android + iPhone), English UI.

## Included
- Create a room and share a 6-character join code
- Up to 9 member profiles, ERP number, weekly day off and duty day
- Weekly schedule view
- Cleaning photo upload, date, note and 1–5 star rating
- Shared cleaning history and leaderboard
- PWA manifest and installable app shell

## Important before real use
This is a deployable starter, not a hosted production service. A Firebase project and deployment are required before members can share data. Browser notifications are not scheduled push reminders yet; production push needs Firebase Cloud Messaging, a service worker, VAPID credentials and a scheduled Cloud Function. The starter also uses anonymous Firebase accounts; add verified phone/email sign-in and stricter admin controls before storing sensitive ERP data.

## Setup
1. Install Node.js 20+.
2. Create a Firebase project: https://console.firebase.google.com/
3. Add a Web App and copy its config into a new `.env.local` using `.env.example`.
4. In Firebase Authentication, enable **Anonymous** sign-in (for prototype testing).
5. Create Firestore Database and Firebase Storage.
6. Deploy `firestore.rules` and `storage.rules` from Firebase Console.
7. Install and run:

   ```bash
   npm install
   npm run dev
   ```

8. Build for hosting:

   ```bash
   npm run build
   ```

   Deploy the `dist` folder to Firebase Hosting, Vercel, or another HTTPS host.

## Install on phones
- Android: open the HTTPS app URL in Chrome → menu → Install app / Add to Home screen.
- iPhone: open the HTTPS app URL in Safari → Share → Add to Home Screen.

## Known production work still required
- Cloud Function to enforce room membership and 9-person cap transactionally (the client-side cap is not a security boundary).
- Admin-only member management and review/rating workflow. Currently the submitter selects their own star rating; change this to peer/admin review before rewards are used.
- Scheduled push reminders based on duty day and member time zone.
- Server-side fair rotation and conflict checks for overlapping days-off.
- Verified identity, privacy policy, data retention and ERP-number access controls.
- Automated tests, abuse protection, monitoring and backups.

Do not treat this starter as bug-free or production-secure until the items above are completed and tested.
