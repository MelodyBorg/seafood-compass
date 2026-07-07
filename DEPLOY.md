# Deploying The Seafood Compass on GitHub Pages

The site is a single static file, so hosting is free and takes a few minutes.

## Option A: GitHub website (no command line)

1. Go to https://github.com/new and create a repository named
   `seafood-compass` (public). Do not add a README, the files already have one.
2. On the new empty repo page, click **uploading an existing file**.
3. Drag in every file from this folder: `index.html`, `README.md`, `DEPLOY.md`,
   `LICENSE`, and `.nojekyll`. (If your file browser hides `.nojekyll` because it
   starts with a dot, don't worry, it is optional for a single-page site.)
4. Click **Commit changes**.
5. Go to **Settings → Pages**.
6. Under **Build and deployment → Source**, choose **Deploy from a branch**.
7. Set the branch to **main** and the folder to **/ (root)**, then **Save**.
8. Wait about a minute, then reload. Your site will be live at:
   `https://YOUR-USERNAME.github.io/seafood-compass/`

## Option B: Command line (git)

Replace `YOUR-USERNAME` with your GitHub username.

```bash
cd seafood-compass
git init
git add .
git commit -m "Initial commit: The Seafood Compass prototype"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/seafood-compass.git
git push -u origin main
```

Then enable Pages once, in the browser:

- **Settings → Pages → Source → Deploy from a branch → main → / (root) → Save**

Your site goes live at `https://YOUR-USERNAME.github.io/seafood-compass/`
within a minute or two.

## Updating the site later

Any change you push to `main` (or upload through the website) redeploys
automatically within a minute. To edit content, open `index.html`, the species
data lives in the `const FISH = [...]` array near the top of the `<script>` block
and the simulator toggles live in `const CONSTRAINTS = [...]` just below.

## Custom domain (optional)

If you own a domain, add it under **Settings → Pages → Custom domain** and create
a `CNAME` file in the repo root containing just your domain name. GitHub walks you
through the DNS records.

## Troubleshooting

- **Blank page or 404:** confirm the file is named exactly `index.html` and sits
  in the repo root, and that Pages is set to the `main` branch, `/ (root)` folder.
- **Fonts not loading:** the page pulls Fraunces, Inter, and IBM Plex Mono from
  Google Fonts over the network. If a viewer is fully offline the layout still
  works, it just falls back to system fonts.
