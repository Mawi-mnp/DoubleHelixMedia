# Double Helix Media - Website Files

Folder: C:\Users\MMirghani\Desktop\double-helix-site

## Files Included
- `index.html` — Main Double Helix Media agency website (UPDATED)
  - Double Helix Media branding
  - Correct email: admin@doublehelixmedia.uk
  - Free Quote & Free Preview form section
  - Portfolio showing your own designs: Nexus, Synapse, Double Helix Identity, Aurora
  - Services: Web Design, Brand Identity, E-Commerce
  - Updated testimonials
- `aurora.html` — Gradient experience example
- `synapse.html` — Interactive portfolio example
- `immersive-site.html` — Immersive studio example
- `doublehelix_brand.html` — Brand presentation example

## What's Fixed in index.html vs Old nexus.html

| Issue | Old | New |
|-------|-----|-----|
| Branding | NEXUS / Creative Studio | Double Helix Media / Web Design Agency |
| Email link | hello@nexus.studio | admin@doublehelixmedia.uk |
| Portfolio | Fake client names | Your actual site designs |
| Services | Brand Strategy, Web Experience, Digital Products | Web Design, Brand Identity, E-Commerce |
| Quote form | NONE (only email button) | Full quote form + free preview CTA |
| No phone number | — | Email only, clearly displayed |

## How to Deploy (from your home PC)

### Step 1 — Copy files
Copy the entire `double-helix-site` folder to your home PC.

### Step 2 — Re-deploy to Vercel (existing project)
Open PowerShell in the `double-helix-site` folder and run:

```powershell
cd "C:\Users\YOURNAME\Desktop\double-helix-site"
vercel --prod
```

When prompted, select your EXISTING project (don't create a new one). This updates the site at your current Vercel URL.

### Step 3 — Upload to GitHub
In the same folder:

```powershell
git init
git add .
git commit -m "Double Helix Media web design agency site"
git branch -M main

# Create GitHub repo
gh repo create double-helix-media --public --source=. --remote=origin --push
```

Or if you don't have `gh` CLI:
```powershell
git init
git add .
git commit -m "Double Helix Media web design agency site"
git remote add origin https://github.com/YOURUSERNAME/double-helix-media.git
# Then go to github.com and create a repo named double-helix-media
git push -u origin main
```

## Alternative: Manual Vercel deploy via website
1. Go to https://vercel.com
2. Click Import Project (select your existing project)
3. Upload the `index.html` file (drag and drop)
4. Deploy

## Contact on the site
The site now shows:
- admin@doublehelixmedia.uk everywhere
- Free Quote form that sends directly to admin@doublehelixmedia.uk
- Email Us button in the CTA section

---
Built and updated May 15, 2026
