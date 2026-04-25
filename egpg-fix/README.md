# EGPG — Easily Find Your Perfect PG

## Deploy to Vercel

### Option A — Vercel Dashboard (drag & drop, easiest)
1. Go to [vercel.com/new](https://vercel.com/new)
2. Click **"Upload"** (not "Import Git Repository")  
3. Drag this entire folder onto the page
4. Click **Deploy** — done in ~10 seconds

### Option B — Vercel CLI
```bash
npm i -g vercel
cd egpg-vercel
vercel
```
When asked "What's your project's name?" just press Enter.  
When asked "In which directory is your code located?" type `.` and press Enter.

### Option C — GitHub (best for ongoing updates)
1. Create a new GitHub repo and push this folder to it
2. Go to [vercel.com/new](https://vercel.com/new) → Import Git Repository
3. Select your repo → click Deploy
4. Every `git push` will auto-deploy

## File Structure
```
egpg-vercel/
├── index.html    ← The entire website
├── vercel.json   ← Tells Vercel to serve from current directory
└── README.md
```

## Customise
- **Google Play link**: Find `play.google.com/store` and replace with your real app URL  
- **Stats row**: Search for `10<span>M+</span>` to find the three numbers  
- **Founder quote**: Search for `"I built what I desperately needed"`
