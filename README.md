# Omkar Malwadkar · Portfolio

A static personal portfolio site with no build step: plain HTML, CSS and JavaScript.

```
index.html                     page content
404.html                       "page not found" page (Netlify and GitHub Pages use it automatically)
css/style.css                  styles, light and dark themes, responsive layout
js/main.js                     theme toggle, mobile menu, scroll effects, typing effect, copy email
assets/Omkar_Malwadkar_Resume.pdf   résumé linked from the download buttons
assets/og-image.png            1200×630 preview image shown when the link is shared on LinkedIn
assets/projects/*.webp         screenshots of the live project sites
tools/og-image.html            source for og-image.png (regeneration command is inside the file)
.github/workflows/deploy.yml   GitHub Pages deploy with a broken-link check
robots.txt
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python -m http.server 8080
```

## Deploy (free)

**Netlify:** drag this folder onto https://app.netlify.com/drop, then rename the site
(for example `omkar-malwadkar.netlify.app`) under Site settings.

**GitHub Pages (automatic deploys):**
1. Create a repo named `omkarmalwadkar2004.github.io` and push these files to its `main` branch.
2. In the repo, go to Settings → Pages and set Source to **GitHub Actions**.
3. Every push to `main` now runs `.github/workflows/deploy.yml` and publishes to
   `https://omkarmalwadkar2004.github.io`.

> `404.html` uses root paths (`/css/style.css`), so it works on Netlify and on a
> `username.github.io` repo. On a project subpath (`username.github.io/portfolio/`), change
> them to relative paths.

## After deploying

- In `index.html`, change `og:image` and `twitter:image` to the **absolute** URL
  (`https://YOUR-DOMAIN/assets/og-image.png`) and add `og:url`. LinkedIn ignores relative image URLs.
- Paste your URL into https://www.linkedin.com/post-inspector/ to refresh LinkedIn's cached preview.
- On LinkedIn, add the URL under **Contact info → Website** and to the **Featured** section.

## Updating content

- **Résumé:** replace `assets/Omkar_Malwadkar_Resume.pdf` and keep the same file name.
- **New project:** copy one `<article class="project">` block in `index.html`. For a screenshot,
  save a 960×600 image to `assets/projects/`.
- **Typing effect words:** edit the `words` array in `js/main.js`.
