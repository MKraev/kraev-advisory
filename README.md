# kraev-advisory

Business website of Kraev Advisory: interim delivery leadership for payments and card programmes.
One static page with no build step: `index.html`, plus `favicon.svg` and `404.html`.

The personal site (CV, research, blog) is a separate project, `milen-kraev-site`, published at
https://mkraev.github.io/. It links here through `advisory.url` in its `_config.yml`.

## Edit

All text is in `index.html`, one `<section>` per block: hero, services, experience, how I work, about, contact.
Each section's styles sit in a `<style>` tag directly above it. Colours are the CSS variables at the top of
the file (`--acc` is the pink accent). The page follows the visitor's light or dark setting.

Preview: open `index.html` in a browser.

## Publish on GitHub Pages (free)

1. Create a **public** repository named `kraev-advisory` under the same GitHub account as the personal site.
2. Push this folder:
   ```bash
   git remote add origin https://github.com/MKraev/kraev-advisory.git
   git push -u origin main
   ```
3. In the repository: **Settings → Pages → Source: "Deploy from a branch"**, branch `main`, folder `/ (root)`.
4. The site is live at `https://mkraev.github.io/kraev-advisory/` after about a minute.

If you use another repository name or a custom domain, update `advisory.url` in the personal site's `_config.yml`.

### Custom domain (optional)

Buy a domain (e.g. `kraevadvisory.com`), enter it under **Settings → Pages → Custom domain**, add a `CNAME`
DNS record for `www` pointing to `mkraev.github.io` (and the four GitHub `A` records for the bare domain:
`185.199.108.153` to `185.199.111.153`), then tick **Enforce HTTPS**.
