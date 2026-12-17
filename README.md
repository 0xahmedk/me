# 0xahmedk.github.io/me

Personal site. Plain HTML and CSS in `site/`, no build step.

- `site/index.html`: the page. Content must be traceable to the career knowledge base
  (career-hub/knowledge-base).
- `site/style.css`: Source Serif 4 + Fraunces (self-hosted, OFL), one accent colour,
  light/dark via `prefers-color-scheme`.
- `site/analytics.js`: page-view beacon to my own Cloudflare Worker. No cookies.

Preview: `pnpm serve` then http://localhost:8090
Deploy: `pnpm install && pnpm deploy` (publishes `site/` to the gh-pages branch).
