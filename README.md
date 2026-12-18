# Neetprep


Single-file website. Koi build step nahi. Login sirf Google se; bina login app ka koi part use nahi hota.

## Files
- `index.html` — poora app ek hi file me (rename karke `Neet_prep.html` bhi rakh sakte hain)

## Is version me jo fix hua
1. **Atakna band** — "Sign-in check ho raha hai…" par page hamesha ke liye nahi rukta. 4 second ka safety timer hai; kuch bhi gadbad ho to splash hat jata hai, login screen par clear error + **Retry** button aata hai.
2. **Login hote hi dashboard turant** — Firestore load hone ka wait nahi hota. Auth state aate hi gate band, dashboard khul jata hai; sync background me chalta hai.
3. **Logged out** — turant login gate, Google button active.
4. **Google sign-in** — `signInWithPopup`; error par button dobara clickable + specific message (`auth/unauthorized-domain`, `auth/popup-blocked`, `auth/popup-closed-by-user`, `auth/network-request-failed`). Popup block ho to apne aap `signInWithRedirect` fallback, aur page load par `getRedirectResult` handle hota hai.
5. **Cloud sync non-blocking + safe** — sab Firestore calls try/catch me. Status sidebar/settings me:
   - **Cloud sync: connected** (green)
   - **Cloud sync: offline / local mode** (amber)
   - **Cloud sync: error** (red, jaise permission/rules ka issue)
   App har case me localStorage se normal chalta rehta hai.
6. **Logout** — Settings me **Account** section (naam + email), **Sync now**, aur **Logout** button; sidebar ke account chip par bhi sign-out icon. Logout par `signOut(auth)` + login gate wapas.
7. **Data** — login ke baad XP, streak, daily target, attempts, bookmarks, resume, settings sab `users/{uid}` document me sync. Pehli baar login par localStorage ka data cloud me upload hota hai; naye device par login karne par wahi data wapas aa jata hai. Ek hi browser me doosre Google account se login karne par purana local data clear ho jata hai (data leak nahi hota).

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
GitHub repo me `index.html` (root) commit karein → Vercel → **Add New > Project** → import → Framework **Other**, build/output khaali → **Deploy**. Deploy ke baad domain ko Firebase ki Authorized domains list me add karein.
