# csdillinger — Beat Store

## Quick Deploy to Vercel

### Option A: GitHub + Vercel (recommended — auto-deploys on changes)

1. Go to https://github.com/new and create a repo called `csdillinger-site`
2. Upload all files from this folder to that repo
3. Go to https://vercel.com and sign up with GitHub
4. Click "Add New Project" → Import your `csdillinger-site` repo
5. Click "Deploy" — your site will be live in ~30 seconds
6. You'll get a URL like: https://csdillinger-site.vercel.app

### Option B: Vercel CLI (fastest)

```bash
npm install -g vercel
cd csdillinger-site
vercel
```

Follow the prompts. Done in 30 seconds.

---

## Add Custom Domain (csdillinger.com)

### Step 1: Buy the domain
- Go to https://domains.cloudflare.com
- Search for csdillinger.com
- Purchase (~$10.46/year)

### Step 2: Connect to Vercel
- In your Vercel project dashboard, go to Settings → Domains
- Type in: csdillinger.com
- Vercel will show you DNS records to add

### Step 3: Update DNS on Cloudflare
- Go to your Cloudflare dashboard → DNS → Records
- Add the records Vercel gave you:
  - Type: CNAME
  - Name: @ (or www)
  - Target: cname.vercel-dns.com
- If Vercel gives you an A record instead, use that

### Step 4: Wait
- DNS propagates in 5-10 minutes
- HTTPS certificate is auto-provisioned by Vercel
- Your site is live at https://csdillinger.com

---

## Files

- `index.html` — Your entire beat store (single file, self-contained)
- `vercel.json` — Vercel routing config
- `README.md` — This file

## Admin Panel

Click the gear icon (bottom-right) on your live site to access the admin panel.
All changes (beats, cover art, audio, branding, colors) persist in your browser.
