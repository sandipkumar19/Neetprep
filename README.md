# Neetprep


Single-file website. App data sirf Firestore me save hota hai, localStorage me nahi.
Ek hi file: laptop par desktop layout, phone par mobile layout — apne aap.

## Files
- `index.html` — poora app (rename karke `Neet_prep.html` bhi rakh sakte hain)

## Layout
- **Laptop/desktop (1024px se chaudi screen):** left sidebar + multi-column dashboard + wide NTA exam screen. (Pehle jaisa hi, kuch nahi badla.)
- **Mobile (1024px se chhoti screen):** topbar me hamburger menu se sidebar drawer khulta hai, single-column cards, exam screen stack hota hai (palette neeche), settings bottom sheet.

## Login ke liye zaroori
1. Site **http/https** par kholein (Vercel link ya localhost) — `file://` par Google login nahi chalta.
2. Firebase → **Authentication → Sign-in method → Google → Enable**.
3. Firebase → **Authentication → Settings → Authorized domains** me apna domain (`localhost`, `*.vercel.app`, `neetprepbeta.web.app`).
4. Firestore Database bana ho + Rules:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

## Data
XP, streak, daily target, attempts, bookmarks, resume, settings, AI key — sab `users/{uid}` document me. Kisi bhi laptop/phone par same Google account se login = wahi progress. localStorage me app data kabhi nahi likha jata.

## Deploy
GitHub repo me `index.html` (root) commit → Vercel → Add New > Project → import → Framework **Other**, build/output khaali → Deploy → domain Firebase ki Authorized domains me add karein.
