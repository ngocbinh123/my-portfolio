# My Portfolio

Personal portfolio of Nguyen Ngoc Binh — Senior Mobile Solution Developer.

**Live site:** https://ngocbinh123.github.io/my-portfolio/

Built with React + Vite, deployed free to GitHub Pages via GitHub Actions.

## Local development

```bash
npm install
npm run dev      # start dev server
npm run build    # production build into dist/
npm run preview  # preview the production build
```

## Deployment

The site is hosted on [GitHub Pages](https://pages.github.com/) — free with any public GitHub repo. Every push to `master` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which:

1. Builds the site with `npm run build`.
2. Uploads `dist/` as a Pages artifact.
3. Publishes it to `https://ngocbinh123.github.io/my-portfolio/`.

Pages is auto-enabled by the workflow (`actions/configure-pages` with `enablement: true`), so there's nothing to click in the repo settings.

### Project configuration for Pages

- `vite.config.js` sets `base: '/my-portfolio/'` so built asset URLs match the repo-page path.
- `src/router.jsx` passes `import.meta.env.BASE_URL` as the React Router `basename`.
- `public/404.html` + a decoder in `index.html` implement the [spa-github-pages](https://github.com/rafgraph/spa-github-pages) trick so deep links and refreshes resolve correctly on a static host.

## Deploying your own changes

```bash
git checkout master
git merge <your-branch>
git push origin master
```

Then watch the run at https://github.com/ngocbinh123/my-portfolio/actions. When it goes green, your changes are live.
