# Neetprep


Single-file website. App data sirf Firestore me save hota hai, localStorage me nahi.

## Files
- `index.html` — poora app (rename karke `Neet_prep.html` bhi rakh sakte hain)

## Login ke liye SABSE ZAROORI (yahi "login nahi ho raha" ka kaaran hota hai)
1. **file:// se mat kholein.** HTML file par double-click karne se Google login kabhi nahi chalega (Firebase sirf http/https par kaam karta hai). Ab app khud yeh message dikha deta hai.
   - Local test: folder me terminal kholkar `python -m http.server 8000` chalayein, phir `http://localhost:8000/index.html` kholein.
   - Ya seedha Vercel wala live link use karein.
2. **Firebase Console → Authentication → Sign-in method → Google → Enable.**
3. **Authentication → Settings → Authorized domains** me apna domain ho: `localhost`, `neetprepbeta.web.app`, `neetprepbeta.firebaseapp.com`, aur apna `*.vercel.app` domain.
4. **Firestore Database** bana hua ho + rules:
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

## Is build me kya fix hua
- **file:// detection** — seedha file kholne par saaf message + local server ke steps, aur "Temporary mode" ka option.
- **Login kabhi atakta nahi** — 4.5s ka safety timer; Firebase load na ho to error + **Retry**.
- **Popup + Redirect dono** — popup block ho to "Redirect se login karein" button; `getRedirectResult` handle hota hai.
- **Har error ka saaf message** — `auth/unauthorized-domain` (saath me origin → authDomain dikhta hai), `auth/popup-blocked`, `auth/popup-closed-by-user`, `auth/network-request-failed`, `auth/operation-not-allowed` wagairah. Button har error ke baad dobara clickable.
- **Firestore fail ho to app band nahi hota** — dashboard khul jata hai, upar laal bar me "Cloud sync error" + Retry, aur har 20s auto-retry. Sync chalu hote hi bar gayab.
- **Cloud-only data** — XP, streak, daily target, attempts, bookmarks, resume, settings sab `users/{uid}` me. Kisi bhi laptop par same account se login = wahi progress.
- **Logout** — Settings me Account + Sync now + Logout; sidebar ke account chip par bhi sign-out.

## Status
Sidebar/Settings me: **Cloud sync: connected** (green), **connecting…**, **offline / local mode**, **error**.

## Deploy
GitHub repo me `index.html` (root) commit → Vercel → Add New > Project → import → Framework **Other**, build/output khaali → Deploy → domain Firebase ki Authorized domains me add karein.
