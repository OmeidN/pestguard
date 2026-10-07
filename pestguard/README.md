# PestGuard — Tracy, CA

Static informational website. No build step, no backend.

## Files
- `index.html` — the full single-page site
- `styles.css` — all styling
- `script.js` — mobile menu + footer year
- `404.html` — not-found page (Vercel serves it automatically)
- `favicon.svg` — shield logo
- `vercel.json` — clean URLs, security & cache headers

## Before going live, replace placeholders
Search and replace across files:
- Phone: `(209) 555-0142` and `+12095550142`
- Email: `hello@pestguard.com`
- License: `#XXXXXX` (footer of index.html)
- Hours, service area towns and plan details as needed

## Deploy to Vercel

**Option A — drag & drop / dashboard**
1. Push this folder to a GitHub repo.
2. In Vercel: Add New → Project → import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Deploy.

**Option B — CLI**
```bash
npm i -g vercel
cd pestguard
vercel        # preview deploy
vercel --prod # production deploy
```

## Preview locally
```bash
npx serve .
```
