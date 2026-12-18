# Tshepiso Lewele — GitHub Pages Portfolio

This is a static HTML/CSS/JavaScript portfolio designed to deploy directly to GitHub Pages.

## Repository structure

```text
.
├── index.html
├── README.md
└── assets/
    ├── logo.png
    ├── profile.jpg
    ├── dashboard_overview.gif
    └── Tshepiso_Lewele_CV.pdf
```

Add your existing `assets` files to the `assets/` folder. Keep the filenames exactly as shown because `index.html` references them using relative paths.

## Deploy with GitHub Pages

1. Create or open the repository `ImTshepi98.github.io` (for the root site) or your chosen portfolio repository.
2. Upload `index.html`, this README, and the complete `assets/` folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for the Pages deployment to finish and open the published URL.

## Compatibility notes

- No Node.js, npm, build step, server-side code, or framework is required.
- All local files use relative paths, so the site also works when deployed from a repository subpath.
- Google Fonts and Simple Icons are optional external resources; the page has system-font and text fallbacks if they cannot load.
- The Streamlit dashboard is embedded from its public URL. The project link remains available if embedding is blocked by the browser or hosting service.
- Update the Open Graph URL and image metadata in `index.html` if you publish under a URL other than `https://imtshepi98.github.io/`.
