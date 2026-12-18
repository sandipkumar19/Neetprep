# Neetprep


Single-file website. Ab app ka data **sirf Firestore me** save hota hai — localStorage me kuch nahi.

## Files
- `index.html` — poora app ek hi file me (rename karke `Neet_prep.html` bhi rakh sakte hain)

## Storage kaise kaam karta hai (naya)
- **localStorage me app data save nahi hota.** State sirf memory me rehti hai aur har change Firestore ke `users/{uid}` document me jata hai (800ms debounce ke saath).
- Login ke baad **pehle cloud se data aata hai**, phir dashboard khulta hai — isliye kisi bhi laptop par same Google account se login karo, wahi XP, streak, attempts, bookmarks, resume aur settings milti hain.
- Pehli baar login par agar browser me purana data pada hai (neetprep.v2 / neetprep.v1), wo **ek baar** cloud me upload hota hai aur phir browser se delete ho jata hai.
- Cloud load na ho (internet / Firestore band / rules galat) to app khulta nahi — login screen par error + **Retry** aata hai. Neeche chhota option **"Temporary mode me kholen (data save nahi hoga)"** bhi hai, taaki app dekh sakein; us mode me kuch save nahi hota.
- Logout karne par browser me kuch bacha nahi rehta — dobara login par cloud se hi sab wapas aata hai.

## Status indicator
Sidebar ke neeche aur Settings me:
- **Cloud sync: connected** (green) — sab save ho raha hai
- **Cloud sync: connecting…** — save/load chal raha hai
- **Cloud sync: error** — Firestore issue (rules / database / network)

## Firebase Console me ek baar ye kar lein
1. **Authentication → Sign-in method → Google → Enable**.
2. **Authentication → Settings → Authorized domains** me apna domain add karein (`localhost`, `neetprep.vercel.app`, `neetprepbeta.web.app`).
3. **Firestore Database → Create database** (production mode) + Rules:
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

## Deploy
GitHub repo me `index.html` (root) commit → Vercel → **Add New > Project** → import → Framework **Other**, build/output khaali → **Deploy**. Deploy ke baad domain Firebase ki Authorized domains me add karein.

## Baaki features (jaisa tha)
NTA jaisa exam screen, 100-student leaderboard, PYQ topic-wise + poora chapter, AI doubt solver, video solutions, rank predictor, performance analytics, layer-by-layer animations.
