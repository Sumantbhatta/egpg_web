# EGPG — Easily Find Your Perfect PG

A cinematic, story-driven product website for EGPG.

## Deploy to Vercel in 60 seconds

### Option A — Vercel CLI
```bash
npm i -g vercel
vercel
```
Follow the prompts. Done.

### Option B — Vercel Dashboard (no CLI)
1. Go to [vercel.com/new](https://vercel.com/new)
2. Click **"Deploy from GitHub"** or **"Upload"**
3. Drag and drop this entire folder
4. Click **Deploy**

### Option C — GitHub + Vercel (recommended for updates)
1. Push this folder to a GitHub repo
2. Import the repo at [vercel.com/new](https://vercel.com/new)
3. Vercel auto-detects static HTML — no config needed
4. Every `git push` auto-deploys

## File Structure
```
egpg-vercel/
├── index.html      ← The entire website (single file)
├── vercel.json     ← Vercel routing + cache headers
└── README.md
```

## Customise
- **Google Play link**: Search for `play.google.com/store` and replace with your real app URL
- **Founder quote**: Search for `"I built what I desperately needed"` 
- **Stats**: The three numbers in the stats row are editable in the HTML
