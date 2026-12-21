# MyRecapV2 Firebase Online Setup

This repository now contains Firebase Authentication + Cloud Firestore integration scaffolding. The app will not authenticate/sync until the Firebase web config is added.

## 1. Create Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. Add a Web App in Project Overview > Add app > Web.
3. Copy the Firebase config values.
4. In `index.html`, replace `ISI_API_KEY`, `ISI_PROJECT_ID`, `ISI_SENDER_ID`, and `ISI_APP_ID` in `firebaseConfig` with the values from your Firebase web app. Keep the actual config values out of public screenshots/chats; Firebase security must be enforced by Firestore Rules.

## 2. Enable login
Firebase Console > Authentication > Get started > Sign-in method > enable Email/Password.

## 3. Create database
Firebase Console > Firestore Database > Create database. Choose production mode, then open Rules and paste contents of `firebase.rules`. Publish rules.

## 4. Create Admin account and profile
Authentication > Users > Add user: create an admin email and password.
Copy that user's UID. Firestore > Data > Start collection `users`; document ID must be exactly the UID. Add field:
- `role` (string): `admin`
- `email` (string): admin email

## 5. Create operator accounts
Add each operator in Authentication > Users. For each user, create a `users` document with document ID equal to UID and fields:
- `role` (string): `operator`
- `email` (string): operator email

## Data flow
Records saved while logged in are written to Firestore `records` and live listeners update the dashboard on all signed-in devices. Admin and operator profiles can read shared records. Operators may write records attributed to their own UID. Only admin should manage account roles in the Firebase Console.

## Build
Each commit to `main` triggers the GitHub Actions APK workflow. The APK is a client app; Firebase project setup is required before real online login can work.
