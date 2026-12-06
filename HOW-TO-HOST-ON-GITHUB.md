# Host the VeloJournal pages on GitHub Pages (free)

1. Replace YOUR-EMAIL@example.com in privacy.html and support.html with your contact email.
2. Sign in at https://github.com and click + (top right) > New repository.
   - Name: velojournal
   - Visibility: Public (GitHub Pages on a free account needs a public repo)
   - Click Create repository.
3. On the new repo page click "uploading an existing file", drag in
   index.html, privacy.html and support.html, then click Commit changes.
4. Go to Settings > Pages. Under "Build and deployment":
   - Source: Deploy from a branch
   - Branch: main, folder / (root) > Save.
5. Wait 1-2 minutes and refresh. The site is at
   https://YOUR-GITHUB-USERNAME.github.io/velojournal/
6. In App Store Connect paste:
   - Privacy Policy URL (App Privacy): https://YOUR-GITHUB-USERNAME.github.io/velojournal/privacy.html
   - Support URL (version page): https://YOUR-GITHUB-USERNAME.github.io/velojournal/support.html
   - Marketing URL (optional): https://YOUR-GITHUB-USERNAME.github.io/velojournal/

Open both links in a private browser window first to check they load.
