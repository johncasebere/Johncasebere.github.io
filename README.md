# Casebere Violins — GitHub Pages (Custom Domain)

This repository hosts the Casebere Violins static website on GitHub Pages under the user **johncasebere** and uses a custom domain.

## Files
- `index.html` — the site
- `404.html` — optional not-found page
- `CNAME` — sets the custom domain for GitHub Pages (`www.casebereviolins.com`)
- `.nojekyll` — ensures GitHub Pages serves files as-is

## Publish steps
1. Create a repository named `johncasebere.github.io` (user site) **or** another repo name (project site).
2. Upload all files in this folder to the repository root and commit.
3. Open **Settings → Pages** and set:
   - **Source:** Deploy from branch
   - **Branch:** `main` and **Folder:** `/ (root)`
4. Wait 1–3 minutes for the first deploy.

## DNS at iPage
At iPage (DomainCentral → DNS), set:
- **A records** for apex `casebereviolins.com` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- **CNAME** for `www` → `johncasebere.github.io`

Then, in GitHub **Settings → Pages**, confirm the custom domain `www.casebereviolins.com` and enable **Enforce HTTPS** when available.

## Notes
- DNS propagation can take 5 minutes to 24 hours.
- Keep the `CNAME` file in the repo root; it must only contain the domain.
