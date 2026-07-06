# Dr. Debdas Sikdar — Academic Portfolio

A single-page academic website built from Dr. Sikdar's CV: profile, research
interests, experience, education, publications, honors, and contact — styled
with a light/dark section rhythm and a chemistry-lattice motif.

## Files

```
index.html      Page content and structure
style.css       Design system (tokens, layout, components)
script.js       Nav toggle, scroll progress, reveal animations
assets/
  favicon.svg   Site icon
```

No build step, no dependencies to install — it's plain HTML/CSS/JS.

## Publish it on GitHub Pages

1. Create a new repository on GitHub, e.g. `debdas-sikdar`.
2. Upload all files in this folder to the repository root (keep the `assets`
   folder structure intact).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Pick the `main` branch and `/ (root)` folder, then **Save**.
6. GitHub will publish the site at:
   `https://<your-github-username>.github.io/<repository-name>/`
   (this can take a minute or two the first time).

## Personalize further

- **Photo:** add a real photo to `assets/` (e.g. `assets/photo.jpg`) and swap
  the initials mark in the header/hero for an `<img>` tag if you'd like a
  portrait instead of the monogram.
- **Colors:** all colors are defined once at the top of `style.css` under
  `:root` — change `--teal` and `--amber` to restyle the whole site.
- **Content:** every section pulls directly from the CV; edit the text inside
  `index.html` to update publications, positions, or contact details as they
  change.
- **Custom domain:** add a `CNAME` file with your domain name if you want the
  site on your own URL instead of `github.io`.
