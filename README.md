# Neetprep


Single-file website. Koi build step nahi, koi dependency nahi. Login sirf Google se, aur bina login app ka koi part use nahi hota.

## Files
- `index.html` — poora app (HTML + CSS + JS + question data + logo + Firebase login, sab ek hi file me)

## Local par dekhna
`index.html` ko laptop par Chrome/Edge me double-click karein. (Login ke liye internet chahiye.)

## Firebase console me 3 cheezein ek baar kar lein
Project: **neetprepbeta**

1. **Authentication → Sign-in method → Google → Enable** (support email select karke Save).
2. **Authentication → Settings → Authorized domains** me apna domain add karein:
   - `localhost`
   - `neetprep.vercel.app` (jo bhi Vercel domain ho)
   - `neetprepbeta.web.app` / `neetprepbeta.firebaseapp.com`
3. **Firestore Database → Create database** (Production mode) aur Rules ye rakhein:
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

## Kaam kaise karta hai
- App khulte hi **login screen** aati hai — sirf "Continue with Google".
- Login ke bina app start hi nahi hota (koi bhi section, test ya settings nahi khulti).
- Login ke baad data Firestore me `users/<uid>` document me save hota hai: XP, attempts, bookmarks, resume, daily target, topic stats, seasons — sab kuch.
- Pehli baar login par browser ka purana localStorage data cloud me upload ho jata hai; dusre device par login karne par wahi data wapas aa jata hai.
- localStorage sirf cache ki tarah rakha gaya hai (offline/instant load ke liye).
- Sidebar ke neeche account (naam + email) aur **sign out** button hai. "Cloud sync: on/off" bhi wahin dikhta hai.

## GitHub + Vercel par host karne ke steps
1. GitHub repo me `index.html` (root me) commit karein.
2. [vercel.com](https://vercel.com) → **Add New > Project** → repo import → Framework **Other**, build/output khaali → **Deploy**.
3. Deploy ke baad jo domain mile, use Firebase → Authorized domains me add kar dein.

## Beta me kya hai
- NTA jaisa exam screen (palette, Save & Next, Clear Response, Mark for Review).
- 100 students ka leaderboard (top-3 podium ke saath), koi "bots" wali line nahi.
- Layer-by-layer opening animation, PYQ me topic-wise + poora chapter, AI + video solution, rank predictor, performance analytics.

## Zaroori baatein
- Question images/videos internet se load hote hain (static.pw.live / YouTube).
- AI Doubt Solver ki Groq key user apni Settings me daalta hai (cloud me uske hi account ke saath save hoti hai).
- `.apk` banane ke liye Java + Android SDK chahiye; yahan wo available nahi hai.
