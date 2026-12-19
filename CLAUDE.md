# CLAUDE.md

This is a static personal sandbox site, served by GitHub Pages in production and by local nginx at `http://choisey.github.io.localhost/`.

- Full project context (layout, exact copy, styles, animation tuning, image sources, server setup): see `CONTEXT.md`.
- After every change, update `CONTEXT.md` so the site can be re-created from it alone.
- Keep the page low on text, with large photos and animation.
- Keep everything in `index.html` (inline CSS and JS) and photos in `img/` (1920px max, JPEG q72, progressive).
- Add no placeholder links or controls that don't work.
- GitHub Pages ignores `.htaccess`, so there is no server-side config to maintain.
