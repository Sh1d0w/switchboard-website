# switchboard-website

The Switchboard landing page: a static site, no build step.

Why static: the repo started empty (there was no existing stack to preserve), the site is a
single page, and plain HTML/CSS deploys anywhere — any static host, or a one-line server.
The user documentation lives separately, as Markdown in the switchboard repo's `docs/site/`,
ready for a docs generator of its own.

## Structure

- `index.html` — the page: direction B of the approved design canvas (v4)
- `styles.css` — all styles; breakpoints at 1020 / 720 / 480 px stack the two-column hero,
  the feature grid and the CTA band
- `assets/app-window.webp` — the hero screenshot of the desktop app (1000x720, webp q80)

No JavaScript, no dependencies, no external resources: system fonts and inline SVG only.

## Serve it

```sh
python3 -m http.server 8000
```

Then open <http://127.0.0.1:8000/>.

## Notes

- The design source is the design-canvas artifact "Switchboard landing page" (direction B,
  approved). The page ports it faithfully; the fixed 1280 px mock became a fluid layout.
- Nav and footer links are on-page anchors only for now: the project's GitHub repositories
  are private and no docs site is deployed yet, so external links would be dead. When public
  URLs exist, each link is a one-line addition.