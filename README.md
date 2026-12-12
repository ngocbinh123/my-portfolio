# My Portfolio

Personal portfolio site for Nguyen Ngoc Binh — Senior Mobile Solution Developer.

## Live site

**https://ngocbinh123.github.io/my-portfolio/**

Built with React 19 + Vite 7, deployed automatically to GitHub Pages on every push to `master`.

## Local development

```bash
npm install
npm run dev        # start dev server on http://localhost:5173
npm run build      # produce production build in dist/
npm run preview    # preview the production build locally
npm run lint       # run ESLint
```

## Deployment

The site deploys through **GitHub Actions + GitHub Pages** (both free for public repos):

- Workflow: [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)
- Trigger: every push to the `master` branch
- Steps: `npm ci` → `npm run build` → upload `dist/` artifact → publish to GitHub Pages
- Progress and logs: [Actions tab](https://github.com/ngocbinh123/my-portfolio/actions)

### One-time GitHub repo setup

The workflow is configured to enable Pages automatically (`actions/configure-pages` with `enablement: true`). If you need to do it by hand:

1. Open the repo on GitHub → **Settings → Pages**.
2. Set **Source** to **GitHub Actions**.
3. Push to `master` (or re-run the latest **Deploy to GitHub Pages** workflow) and wait for both `build` and `deploy` jobs to finish.

### Project base path

The app is served from `/my-portfolio/` (not the domain root), so:

- `vite.config.js` sets `base: '/my-portfolio/'` so built asset URLs are prefixed correctly.
- `public/404.html` + the decoder in `index.html` implement the standard [spa-github-pages](https://github.com/rafgraph/spa-github-pages) redirect, so deep links and refreshes work with React Router.

If you fork this repo under a different name, update `base` in `vite.config.js` and `pathSegmentsToKeep` in `public/404.html` to match the new project path.

## Project structure

```
.github/workflows/   CI + GitHub Pages deploy
public/              Static assets copied as-is (avatar, CV pdf, 404.html)
src/                 React app source
vite.config.js       Vite config (base path for GitHub Pages)
```

## License

[MIT](LICENSE)
