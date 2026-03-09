# Brand Guidelines — Vercel Deployment

A complete brand identity web app ready for Vercel deployment.

## Files

```
brand-guidelines-vercel/
├── index.html       ← The brand guidelines app
├── vercel.json      ← Vercel config (routing, headers, caching)
└── README.md        ← This file
```

## Deploy in 60 Seconds

### Option A — Drag & Drop (No CLI needed)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the entire `brand-guidelines-vercel` folder onto the page
3. Click **Deploy** — done ✓

### Option B — Vercel CLI

```bash
# Install CLI (one-time)
npm install -g vercel

# Navigate to the project folder
cd brand-guidelines-vercel

# Login & deploy
vercel login
vercel --prod
```

### Option C — GitHub (recommended for ongoing updates)

1. Push this folder to a GitHub repo
2. Go to [vercel.com/new](https://vercel.com/new) → Import Git Repository
3. Select the repo → Deploy
4. Future pushes to `main` auto-deploy ✓

## Add a Custom Domain

1. In your Vercel project → **Settings → Domains**
2. Enter your domain e.g. `brand.yourcompany.com`
3. Add the DNS records Vercel provides at your registrar
4. SSL is provisioned automatically (free)

## Your Free Vercel URL

After deploying, Vercel assigns a URL like:
`https://brand-guidelines-[hash].vercel.app`

---

Built with the brand-styling skill · v2.1 · March 2026
