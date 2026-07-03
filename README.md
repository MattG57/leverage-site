# Turning Agentic Capacity into Compounding Leverage

A single-page, self-contained infographic (no build step, no dependencies).

## Shareable URLs

- **Full story:** the site root, e.g. `https://YOURNAME.github.io/REPO/`
- **Single insight:** append a hash:
  - `#capacity` — Capacity is becoming elastic
  - `#conversion` — The conversion problem
  - `#solution` — The improvement solution
  - `#pillars` — How GitHub enables compounding improvement
  - `#cycle` — The compounding cycle
  - `#outcome` — The outcome over time

Each section also has a link icon that copies its deep link to the clipboard.

## Publish with GitHub Pages

1. Create a new repository on GitHub (e.g. `leverage`).
2. From this folder, run:

   ```bash
   git init
   git add .
   git commit -m "Add compounding leverage infographic"
   git branch -M main
   git remote add origin https://github.com/YOURNAME/leverage.git
   git push -u origin main
   ```

3. In the repo: **Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. After a minute or two, the site is live at `https://YOURNAME.github.io/leverage/`.

## Alternative hosts

The same folder works as-is on Netlify Drop, Vercel, S3, or any static file server — just upload the contents.

## Notes

- `.nojekyll` disables Jekyll processing on GitHub Pages (not strictly needed for one file, but avoids surprises).
- The original filename is preserved as `compounding-leverage-infographic.html` if you prefer a named URL; `index.html` is what serves at the root.
