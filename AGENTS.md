# AGENTS.md

## Architecture
Static site with no build step. Netlify publishes the `public/` directory (see `netlify.toml`).

## Key files
- `public/index.html` — the entire app (markup, styles and scripts inline), provided by the site owner.
- `netlify.toml` — sets the publish directory.

## Conventions
- Keep the site self-contained in `public/`; do not add a framework or bundler unless requested.
- User progress lives in browser `localStorage`; there is no backend.
