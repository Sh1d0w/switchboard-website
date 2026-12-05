# switchboard-website

The Switchboard landing page: a static site, no build step.

Why static: the repo started empty (there was no existing stack to preserve), the site is a
single page, and plain HTML/CSS deploys anywhere — any static host, or a one-line server.
The user documentation lives separately, as Markdown in the switchboard repo's `docs/site/`,
ready for a docs generator of its own.

## Structure

- `index.html` — the page: the approved "night console" design (direction A of the redesign
  canvas): the app's own world, one committed accent (the app's yellow), screenshot-led
  feature sections
- `styles.css` — all styles; breakpoints at 1020 / 720 / 480 px stack the hero grids, the
  feature rows and the CTA band; one authored motion moment (the hero plate rise), guarded
  by `prefers-reduced-motion`
- `assets/*.webp` — the hero screenshot and the five feature screenshots, captured from the
  desktop app through its test harness (`SB_SHOTS`) and re-encoded at quality 78
- `assets/fonts/` — Bricolage Grotesque (OFL), self-hosted woff2 fetched with
  `impeccable font-fetch`; the display face, no system font stands in for it

No JavaScript, no dependencies, no external resources at runtime.

## Serve it

```sh
python3 -m http.server 8000
```

Then open <http://127.0.0.1:8000/>.

## Notes

- The design source is the design-canvas artifact "Switchboard landing page — redesign"
  (direction A, approved by the user 2026-12-05). The page ports it faithfully; the fixed
  1280 px board became a fluid layout.
- Nav and footer links are on-page anchors only for now: the project's GitHub repositories
  are private and no docs site is deployed yet, so external links would be dead. When public
  URLs exist, each link is a one-line addition.
- The screenshots show fixture data from the desktop app's test harness; the plan-panel and
  artifact-document fixtures were re-seeded in the switchboard repo so the captures read as
  real work.