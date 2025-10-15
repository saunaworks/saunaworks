# SaunaWorks Website

Static single-page site for SaunaWorks.

## Quick Deploy Options

### GitHub Pages (free)
1. Create a **public** repository named `saunaworks` (or any name).
2. Upload the contents of this folder (keep files in the root).
3. Go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**.
5. Select branch `main` (or `master`) and folder **/(root)**.
6. Open the URL shown in Pages settings (e.g. `https://<your-username>.github.io/<repo>/`).

> Custom domain later: add a DNS `CNAME` record to your domain pointing to `<your-username>.github.io` and create a `CNAME` file in the repo root with your domain (e.g. `www.saunaworks.com`).

### Netlify (free)
1. Drag & drop this folder at https://app.netlify.com/drop  
   or connect the GitHub repo.
2. Site will deploy automatically.  
3. Optional: set a custom domain and add DNS records per Netlify instructions.

### Vercel (free)
1. Import the GitHub repo at https://vercel.com/new .
2. Framework preset: **Other** (plain HTML).
3. Build output directory: **/** (root).

## Edit Contact
The contact form uses a `mailto:` link to `info@saunaworks.com`. To use a hosted form service, replace the form `action` with your form endpoint.

## No Country/Region Mention
The site text is global and contains no country-specific references.

---
© 2025 SaunaWorks — All rights reserved.
