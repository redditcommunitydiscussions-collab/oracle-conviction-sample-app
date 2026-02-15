# Oracle Conviction Sample App

This repository contains a shareable sample app that showcases six generated model prototypes from:

`stitch_oracle_conviction_summary/`

## Run locally

From `/Users/manmohansharma/Documents/New project`:

```bash
python3 -m http.server 8000
```

Then open:

`http://localhost:8000/index.html`

## What is included

- `index.html`: launcher/gallery app for all prototypes
- `stitch_oracle_conviction_summary/*/code.html`: individual prototype pages
- `stitch_oracle_conviction_summary/*/screen.png`: preview images

## Share with others

No build step is required. This project is static HTML/CSS/JS.

### GitHub Pages (auto deploy from `main`)

This repo includes:

- `.github/workflows/deploy-pages.yml`

One-time setup in GitHub:

1. Push this project to a GitHub repository.
2. Go to `Settings` -> `Pages`.
3. Under `Build and deployment`, set `Source` to `GitHub Actions`.
4. Push to `main` (or run the workflow manually from `Actions`).

After deploy, your app will be available at:

`https://<your-username>.github.io/<your-repo>/`

### Other hosts

- Netlify
- Vercel
