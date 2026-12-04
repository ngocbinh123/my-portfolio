# Nguyen Ngoc Binh — Portfolio

Single-page React portfolio built with Vite, deployed free on GitHub Pages.

**Live site:** https://ngocbinh123.github.io/my-portfolio/

## Local development

```bash
npm install
npm run dev      # http://localhost:5173/my-portfolio/
npm run build    # production build into dist/
npm run preview  # preview the built site locally
npm run lint
```

## Deployment

Deployment is automatic. Every push to `master` triggers `.github/workflows/deploy.yml`, which builds the site with Vite and publishes `dist/` to GitHub Pages via the official `actions/deploy-pages` action — all on GitHub's free tier for public repos.

To deploy a change:

1. Merge your branch into `master` (e.g. via pull request).
2. The workflow runs automatically; progress is visible under the repo's **Actions** tab.
3. On success, the new version appears at the live URL above (usually within a minute).

## Configuration notes

- `vite.config.js` sets `base: '/my-portfolio/'` so built asset URLs match the GitHub Pages project path.
- `public/404.html` + the decoder in `index.html` implement the standard [SPA fallback](https://github.com/rafgraph/spa-github-pages) so deep links and page refreshes work with React Router.
- GitHub Pages is configured to serve from the **GitHub Actions** source (not a branch), which the deploy workflow expects.

## One-time GitHub setup (already done on this repo)

If forking this project, enable Pages once:

1. Repo **Settings → Pages → Build and deployment → Source**: `GitHub Actions`.
2. Push to `master`; the workflow handles the rest.
