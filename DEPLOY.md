# Deploying Pueblo Chido to Vercel

This is a **static site** (plain HTML/CSS/JS + images). No build step, no
framework, no dependencies. Vercel just serves the files as-is.

Project root for deployment = this folder (the one containing `index.html`).

------------------------------------------------------------------
## Option A — Vercel CLI (fastest, from this folder)
------------------------------------------------------------------
1. Install the CLI once (needs Node.js installed):

       npm i -g vercel

2. From inside this folder, log in and deploy a preview:

       cd "Pueblo-Chido"
       vercel login
       vercel

   Answer the prompts:
     - Set up and deploy? .............. Y
     - Which scope? .................... (your account)
     - Link to existing project? ....... N
     - Project name? ................... pueblo-chido   (or anything)
     - In which directory is your code?  ./   (just press Enter)
     - Override settings? .............. N

   You'll get a temporary *.vercel.app preview URL.

3. Ship it to the real production URL:

       vercel --prod

------------------------------------------------------------------
## Option B — GitHub + Vercel dashboard (best for ongoing edits)
------------------------------------------------------------------
1. Put this folder in a Git repo and push to GitHub:

       cd "Pueblo-Chido"
       git init
       git add .
       git commit -m "Pueblo Chido website"
       git branch -M main
       git remote add origin https://github.com/<you>/pueblo-chido.git
       git push -u origin main

2. Go to https://vercel.com/new → "Import" the repo.
   - Framework Preset: **Other**
   - Build Command: **(leave empty)**
   - Output Directory: **(leave empty / ./ )**
   - Click **Deploy**.

   Every future `git push` auto-deploys.

------------------------------------------------------------------
## Option C — No CLI, no Git (drag & drop)
------------------------------------------------------------------
- Go to https://vercel.com/new and drag this whole `Pueblo-Chido` folder
  onto the page. Done.
  (Or use https://app.netlify.com/drop for the same drag-and-drop on Netlify.)

------------------------------------------------------------------
## Custom domain (e.g. pueblochido.gr)
------------------------------------------------------------------
1. Vercel dashboard → your project → **Settings → Domains → Add**.
2. Enter your domain and follow the DNS records Vercel shows you
   (an A record / CNAME at your domain registrar). HTTPS is automatic.

------------------------------------------------------------------
## Notes
------------------------------------------------------------------
- `vercel.json` sets clean URLs, 1-year caching on /assets, and basic
  security headers — no action needed from you.
- `.vercelignore` keeps `source-photos/` and internal README files out of
  the live deploy.
- The reservation & newsletter forms are front-end demos (they confirm on
  screen but don't send anywhere yet). To make them actually deliver, wire
  them to a form service (Formspree / Vercel Forms / an email API) — ask and
  I'll set it up.
