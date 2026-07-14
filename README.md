# Monalisa Patra — TPM Portfolio

A single-page portfolio site for Monalisa Patra, Technical Program Manager.

## Files
- `index.html` — the entire site (self-contained: HTML, CSS, and JS in one file, no build step)

## Host it on GitHub Pages (free)

1. **Create a new repository** on GitHub (e.g. `monalisa-portfolio`). Keep it Public — GitHub Pages needs a public repo unless you're on GitHub Pro/Team/Enterprise.
2. **Add these files to the repo.** In this folder, run:
   ```
   git init
   git add .
   git commit -m "Add TPM portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/monalisa-portfolio.git
   git push -u origin main
   ```
3. **Turn on Pages:** on GitHub, go to the repo → **Settings → Pages**. Under "Build and deployment," set **Source** to `Deploy from a branch`, choose branch `main` and folder `/ (root)`, then **Save**.
4. Wait ~1 minute, then the site is live at:
   ```
   https://<your-username>.github.io/monalisa-portfolio/
   ```

## Before going live
- Replace the placeholder LinkedIn link in `index.html` (search for `href="#"` near the footer) with her real profile URL.
- Double check she's comfortable with her phone number being public on the site — remove that line in the footer if not.

## Using a custom domain (optional)
Add a `CNAME` file to the repo root containing just the domain (e.g. `monalisapatra.com`), then point the domain's DNS at GitHub Pages per [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
