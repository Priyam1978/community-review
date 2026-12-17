# Jazba – public website setup (about 15 minutes, all free)

## 1. Create the database (Firebase)
1. Go to https://console.firebase.google.com and click **Add project** (any name, e.g. `jazba`). Turn Google Analytics off.
2. Left menu: **Build > Firestore Database > Create database**. Pick the region closest to you (e.g. `asia-south1`). Choose **production mode**.
3. Project settings (gear icon) > **Your apps** > click the web icon `</>` > register the app. Copy the `firebaseConfig` values.
4. Open `index.html`, find `const firebaseConfig={...}` near the top of the script and paste your values.

## 2. Add the safety rules
Firestore > **Rules** tab > replace everything with the text below > **Publish**.
These rules let anyone read and add reviews, but nobody can edit or delete them from the website.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /listings/{id} {
      allow read: if true;
      allow create: if request.resource.data.title is string
        && request.resource.data.title.size() <= 70
        && request.resource.data.desc is string
        && request.resource.data.desc.size() <= 240;
      allow update, delete: if false;
    }
    match /reviews/{id} {
      allow read: if true;
      allow create: if request.resource.data.s is int
        && request.resource.data.s >= 1 && request.resource.data.s <= 5
        && request.resource.data.n is string && request.resource.data.n.size() <= 40
        && request.resource.data.x is string && request.resource.data.x.size() <= 500;
      allow update, delete: if false;
    }
  }
}
```

## 3. Put it online (pick one)
- **Netlify (easiest):** open https://app.netlify.com/drop and drag this whole folder in. You get a public link right away.
- **Vercel / GitHub Pages:** upload the folder and deploy as a static site.

Share that link with anyone. The first visit adds 6 sample listings automatically.

## 4. Moderation
To remove a bad review or listing: Firebase console > Firestore Database > open the document > delete.
If you get spam later, turn on **Firebase App Check** and add a login (Google sign-in) before posting.
