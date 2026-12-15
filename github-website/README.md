# Shikhone website

A static website ready for GitHub Pages. No build or installation is needed.

## Publish on GitHub Pages

1. Create a GitHub repository (for example, `shikhone-website`).
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root, not inside another folder.
3. Open the repository **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then click **Save**.
6. Once deployment finishes, open the website link shown on the Pages settings screen.

The address is normally `https://YOUR-USERNAME.github.io/shikhone-website/`.

## Files

- `index.html`: the existing Shikhone website, including its styles, scripts, and embedded images.
- `.nojekyll`: serves the website as static files without Jekyll processing.

## Editing and preview

Edit `index.html` and upload the updated file to GitHub. You can open `index.html` in a browser for a local preview.

The website uses Google Fonts and an existing Google Apps Script enquiry endpoint. Those services need internet access. Hosting on GitHub Pages does not configure or validate the enquiry service; verify a test submission after publishing.
