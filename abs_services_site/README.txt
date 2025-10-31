ABS Advantech - Website Package
Folder name: abs_services_site

How to open locally:
1. Unzip the package.
2. Open the folder in VS Code.
3. Use Live Server extension to preview `index.html` or open `index.html` directly in your browser.

How to deploy to Netlify (drag-and-drop):
1. Go to https://app.netlify.com/drop
2. Drag the extracted folder (the folder that contains index.html) onto the page.
3. Netlify will deploy and provide a live URL.

How to deploy to GitHub Pages:
1. Create a new GitHub repository.
2. Push the contents of this folder to the repository root (index.html at root).
3. In the repo Settings → Pages, select branch `main` (or `gh-pages`) and root, then save.
4. GitHub Pages will host your site at https://<username>.github.io/<repo-name> (may take a minute).

Notes:
- Images are placed in the `images/` directory; all paths are relative so the site should work after upload.
- Contact section uses placeholder WhatsApp (+60 12-345 6789) and email (absadvantech@gmail.com). Update these in index.html if needed.
- Favicon is in images/favicon.ico.
