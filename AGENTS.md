# Portfolio project instructions

## Project layout

- `dist/index.html` is the portfolio homepage. `dist/showreel.html` is the project showreel. Both are standalone HTML files with inline CSS and JavaScript. There is no install or build step.
- In the wider Windows workspace, the root copies of `index.html` and `showreel.html` are mirrored under `sites/jeroen-elsen-portfolio/dist/`. When both copies are present, check for differences before editing and carry the intended changes into both. The `dist/` copies are the ones published to GitHub.

## Editing and preview

- Follow the existing visual style and keep links between the pages relative. Preserve keyboard focus, the skip link, and reduced-motion support when editing related markup or styles.
- Open `dist/index.html` in a browser and follow the showreel link and the links back to the homepage. For layout changes, check a narrow mobile viewport and a desktop viewport. For interactive changes, exercise the affected controls with the keyboard. If the chatbot changes, check its FAQ fallback and test the on-device path when available.

## Publishing

- Treat a request to publish the portfolio as a single release to both the existing private ChatGPT Site (https://jeroen-elsen-portfolio.edgedplover9.chatgpt.site/) and GitHub Pages (https://javerages.github.io/Personal-website/) through the Javerages/Personal-website repository. Use one destination only when the user explicitly limits the release to it.
- Publish the same intended portfolio changes to both destinations from the same reviewed files. Preserve each destination's hosting configuration and current audience. Verify both live releases and report the result for each.
- Before publishing or updating any document, webpage, or other artifact, scan the exact files being uploaded for API keys, access tokens, passwords, private keys, and other secrets. Resolve any findings before uploading and avoid reproducing secret values in logs or reports. After publishing, check the destination copy when accessible.
- Keep credentials out of browser code and static assets. Check the staged file list for local drafts, source materials, and other files outside the intended release.
- GitHub Pages publishes from `main` and `/ (root)` in the private repository. Treat tracked files on `main` as potentially public. Keep the repository-root `index.html` as the entry page that forwards to `dist/index.html`.
- After changes land on `main`, confirm the `pages build and deployment` run succeeds. Open the [public site](https://javerages.github.io/Personal-website/), follow the showreel link, and check the return link to the homepage.
