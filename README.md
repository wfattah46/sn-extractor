SN Extractor — GitHub Pages deploy package
--------------------------------------------------
Contents:
- index.html  (the single-page app you provided)
- .github/workflows/deploy-pages.yml  (GitHub Actions workflow to auto-deploy to GitHub Pages)
- README.md (this file)

How to host on GitHub Pages (quick steps)
1. Create a new repository on GitHub (e.g., `sn-extractor`).
2. Clone it locally:
     git clone https://github.com/<your-username>/<repo>.git
     cd <repo>
3. Copy the files from this ZIP into the repository folder (or unzip here).
4. Commit & push:
     git add .
     git commit -m "Initial site deploy"
     git push origin main
5. The included GitHub Actions workflow will automatically deploy the repository root to GitHub Pages.
   Give GitHub a minute — your site will be available at:
     https://<your-username>.github.io/<repo>/
Notes:
- If your repository is named <your-username>.github.io, the site will be published at https://<your-username>.github.io/ (root).
- The workflow uses the official GitHub Pages Actions (configure-pages/upload-pages-artifact/deploy-pages). No additional secrets required.
- If your browser blocks camera access when opening index.html directly, open the site over HTTPS (GitHub Pages provides HTTPS).
