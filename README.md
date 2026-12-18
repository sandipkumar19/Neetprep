# Neetprep


Single-file website. Koi build step nahi, koi dependency nahi.

## Files
- `index.html` — poora app (HTML + CSS + JS + question data + logo, sab ek hi file me)

## Local par dekhna
`index.html` ko laptop par Chrome/Edge me double-click karein. Layout laptop/desktop ke liye bana hai (minimum width 1200px).

## GitHub + Vercel par host karne ke steps
1. GitHub par naya repository banayein.
2. Us repo me **sirf `index.html`** upload karein (Add file > Upload files), file root me aur naam `index.html` hi rahe.
3. Commit karein.
4. [vercel.com](https://vercel.com) → **Add New > Project** → apna GitHub repo import karein.
5. Framework Preset: **Other**. Build Command khaali, Output Directory khaali.
6. **Deploy** dabayein. Link mil jayega (jaise `neet-prep.vercel.app`).

## Beta me kya hai
- **Leaderboard 100 students ka** — 100 naam, XP ke saath live standings, top-3 podium, aapki rank 101 me se. "Ye sab bots hain" wali line hata di gayi hai.
- **Layer-by-layer opening** — splash → dashboard cards ek ke baad ek (staggered) aate hain; list rows bhi halke stagger se aate hain; exam screen ke header, strip, question, palette, footer alag-alag layer me khulte hain.
- **UI polish** — BETA badge, softer shadows, better spacing, hover states, leaderboard panel with podium aur scroll, leaderboard single-column wide layout.
- **Question practice screen ekdum NTA jaisa** — NEET (UG) header (Candidate Name, Subject, Time Left), section strip, Question No./MCQ/+4/−1 strip, radio options, right side Question Palette (legend + numbered grid + Submit), neeche Save & Next / Clear Response / Mark for Review & Next / Previous / Next.
- **AI aur Video solution** pehle jaisa.
- **PYQ** me topic-wise aur poora chapter dono.
- Bug sweep kiya gaya — home, sections, subject, chapter, quiz (practice + test), result, bookmarks, performance, rank, leaderboard, builder, settings: koi JS error nahi.

## APK ke baare me
Is file me app poora hai, par `.apk` banane ke liye Java + Android SDK chahiye, jo yahan available nahi hai. Zaroorat ho to GitHub Actions workflow se APK build karne ka setup alag se diya ja sakta hai.

## Zaroori baatein
- Progress, XP, bookmarks browser ke localStorage me save hote hain — server par kuch nahi jata.
- Question images aur videos internet se load hote hain (static.pw.live / YouTube).
- AI Doubt Solver ke liye user apni Groq API key Settings me daalta hai.
