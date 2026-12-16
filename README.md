# Clippy 97 — GitHub Pages setup

This folder is the browser-hosted version of Clippy 97. It uses the existing Clippy 97 HTML and loads its online libraries/Stockfish from their configured CDNs. It does not require local program files or an installer.

## Publish it on GitHub Pages

1. Sign in to GitHub and create a **new public repository** named `clippy97` (or another name you prefer).
2. On the repository page, choose **Add file → Upload files**.
3. Upload `index.html` from this folder and commit the upload to the `main` branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The site address will look like:
   `https://YOUR-GITHUB-USERNAME.github.io/clippy97/`
7. Open that HTTPS address in Chrome or Edge. Allow screen sharing only when you choose to start it. Use Clippy's pop-out control from a user click; browser support varies.

## Make a bookmark launcher

After Pages is live, create a browser bookmark with:

- **Name:** Clippy 97
- **URL:** `javascript:(()=>{window.open('https://YOUR-GITHUB-USERNAME.github.io/clippy97/','_blank','noopener');})();`

Replace `YOUR-GITHUB-USERNAME` with your GitHub username. To add it, bookmark any page, edit the bookmark, and paste the full `javascript:` URL into its URL/location field. Clicking the bookmark opens the hosted Clippy page. This is a launcher; the app itself is hosted on Pages rather than injected into GitHub.com.

## Important browser notes

- Screen sharing requires an HTTPS page and an explicit browser permission.
- Document Picture-in-Picture is available in supported Chromium browsers (not every browser/version).
- Stockfish needs network access to its configured public CDN hosts. School or network filters may block those hosts even if GitHub Pages itself loads.
- This package cannot bypass school device policies or browser restrictions.
