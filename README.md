# Abandoned but Not Forgotten

An interactive, browser-based space exploration experience.

## Run locally

Open `index.html` in a modern web browser. An internet connection is needed to load the externally hosted Three.js library and Google Fonts.

## Deploy with GitHub Pages

1. Create a **public** GitHub repository.
2. Upload `index.html`, `README.md`, and `.nojekyll` to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will be shown in the Pages settings.

## Technology

- HTML5, CSS3, JavaScript
- Three.js r128 (loaded from cdnjs)
- Google Fonts (Inter, Space Grotesk, IBM Plex Mono)
- Browser Local Storage for locally saved progress/preferences

## Notes

- This is an independent educational project and is not an official NASA product.
- Three.js and Google Fonts are loaded from external services, so those features/fonts require an internet connection.
- Review scientific facts and mission-status labels against the cited primary sources before public release.
