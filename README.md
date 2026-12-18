# quinteirosm.github.io

Root GitHub Pages site of the account. It holds no content of its own:

- `robots.txt`: served at `https://quinteirosm.github.io/robots.txt`, the only place crawlers read it.
  Its rules cover every project site under the domain: the
  [portfolio](https://github.com/quinteirosm/portfolio) (`/portfolio/`) and its test copy
  [portfolio-staging](https://github.com/quinteirosm/portfolio-staging) (`/portfolio-staging/`, closed to all crawlers).
  The AI-crawler and scraper lists come from `[params.protection]` in the portfolio's `hugo.toml`:
  update this file when that list changes.
- `index.html`: sends `https://quinteirosm.github.io/` to the portfolio. It repeats the portfolio's link-preview tags (title, description, image), because preview bots do not follow redirects: keep them in sync if the portfolio's change.
- `favicon.ico`: copy of the portfolio favicon, for browsers and apps that ask for `/favicon.ico`.
- `.nojekyll`: files are served as they are.

Pages publishes the `master` branch as is (Settings → Pages → Deploy from a branch).
