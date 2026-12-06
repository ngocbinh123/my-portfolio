# my-portfolio

Personal portfolio of Nguyen Ngoc Binh — Senior Mobile Solution Developer.

Live site: **https://ngocbinh123.github.io/my-portfolio/**

Built with React 19 + Vite 7 + React Router 7. Hosted free on GitHub Pages
via GitHub Actions.

## Local development

```bash
npm install
npm run dev       # start dev server at http://localhost:5173/my-portfolio/
npm run build     # production build into ./dist
npm run preview   # preview the production build
npm run lint      # run ESLint
```

## Deployment (GitHub Pages — free)

Deployment runs automatically on every push to the `master` branch via
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). The workflow:

1. Installs dependencies (`npm ci`) on Node 22.
2. Builds the site (`npm run build`), producing `./dist`.
3. Publishes `./dist` to GitHub Pages using the official
   `actions/configure-pages`, `actions/upload-pages-artifact`, and
   `actions/deploy-pages` actions.

The workflow also supports **manual runs**: in the repo on GitHub, open
`Actions → Deploy to GitHub Pages → Run workflow`.

### One-time repo setup

In the GitHub repo:

1. **Settings → Pages → Build and deployment → Source: `GitHub Actions`**
   (the workflow enables this automatically via
   `actions/configure-pages` with `enablement: true`, so usually no manual
   change is needed).
2. **Settings → Actions → General → Workflow permissions**: ensure
   workflows can read and write (default on new repos).

### How routing works on GitHub Pages

GitHub Pages serves static files only, so deep links like
`/my-portfolio/about` 404 by default. The project uses the
[rafgraph/spa-github-pages](https://github.com/rafgraph/spa-github-pages)
pattern:

- `public/404.html` catches unknown paths and redirects to the app root
  with the original path encoded in the query string.
- A small decoder script in `index.html` restores the real URL via
  `history.replaceState` before React Router boots.

Vite's `base` is set to `'/my-portfolio/'` in
[`vite.config.js`](vite.config.js) to match the repo name.

## Project layout

```
src/
├── components/     reusable UI pieces
├── context/        React contexts (theme, etc.)
├── data/           static content
├── pages/          route-level views
├── styles/         CSS
├── main.jsx        app entry
└── router.jsx      React Router config
public/
├── 404.html        SPA fallback for GitHub Pages
├── avatar.jpg
├── Nguyen-Ngoc-Binh-CV.pdf
└── vite.svg
```
