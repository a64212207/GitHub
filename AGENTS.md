# AGENTS.md

## Cursor Cloud specific instructions

This is a static GitHub Pages site (Merlot theme) with no build tools, package managers, test frameworks, or linters.

### Serving locally

Run a static HTTP server from the workspace root:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in a browser.

### Key files

- `index.html` — Single-page site entry point
- `params.json` — GitHub Pages metadata (do not delete)
- `stylesheets/` — CSS (Merlot theme)
- `javascripts/` — jQuery plugin (headsmart), Modernizr, and `main.js`
- `fonts/` — Open Sans webfont files
- `images/` — Theme image assets

### Notes

- jQuery 1.7.1 is loaded from `ajax.googleapis.com` CDN, so internet access is needed for full JS functionality.
- There are no lint, test, or build commands — the site is plain static HTML/CSS/JS.
- No dependencies to install; `python3 -m http.server` (pre-installed) is sufficient to serve the site.
