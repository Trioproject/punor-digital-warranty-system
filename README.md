# PUNOR Digital Warranty System (ពូណ / PUNOR)

A single-page web app for creating and checking warranty cards.

## Features

- Create, edit and search warranty cards
- Download a card as an image, with a QR code
- Clients scan the QR code to see their warranty
- Staff sign-in and sync with Firebase
- Export and import backups (JSON and CSV)

## Host with GitHub Pages

1. Rename `Warranty_Punor-v3.html` to `index.html`.
2. In `index.html`, set `PUBLIC_URL` to your site address:

   ```js
   const PUBLIC_URL = "https://YOUR-USERNAME.github.io/YOUR-REPO/";
   ```

3. Upload `index.html` and this `README.md` to your repository.
4. Go to **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
5. In Firebase, go to **Authentication > Settings > Authorized domains** and add `YOUR-USERNAME.github.io`.

## Firebase setup

1. Enable **Authentication > Email/Password** and add your user.
2. Create a **Firestore Database**.
3. Publish these rules, using your own User UID:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /shops/punor/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == 'YOUR_USER_UID';
       }
     }
   }
   ```

## How to use

1. Open the site and sign in.
2. Create a warranty card.
3. Download the card image and send it to the client.
4. The client scans the QR code.

## Important

- Never upload customer backups (`.json` or `.csv`) to the repository.
- Never put your password in the code.
- The QR code holds the client's details. If you edit a card, send a new image.
- The QR page is not proof on its own. Check claims against your records.
