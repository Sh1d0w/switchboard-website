# switchboard-website

The Switchboard landing page and privacy policy: a static site, no build step.

Why static: the repo started empty (there was no existing stack to preserve), the site is
plain HTML/CSS, and it deploys anywhere — any static host, or a one-line server.
The user documentation lives separately, as Markdown in the switchboard repo's `docs/site/`,
ready for a docs generator of its own.

## Structure

- `index.html` — the page: the approved "night console" design (direction A of the redesign
  canvas), reworked to cover every current feature with a real screenshot: hero, dashboard,
  review, canvas, context panel, machines, models, Android (marked *coming soon*: the app is
  not on the Play Store yet), a filmstrip of skills/advisor captures, and the install band
  with the real command (`swbctl setup`)
- `privacy.html` — the privacy policy, required for the Google Play release. Written from the
  apps' actual code (no accounts, no analytics, no telemetry, one server you name). Two
  placeholders marked with yellow chips (`class="ph"`): effective date and contact email;
  search for `class="ph"` to find them
- `styles.css` — all styles; breakpoints at 1020 / 720 / 480 px stack the hero grids, the
  feature rows and the filmstrip (the nav collapses to the logo mark at 480 px). Two authored
  motion moments, both guarded by `prefers-reduced-motion`: the hero plate rise, and the
  context panel revealing itself on scroll (CSS scroll-driven animations, no JavaScript;
  both are simply static in browsers without support)
- `assets/*.webp` — ten screenshots captured from the real apps (the desktop app's test
  harness via `SB_SHOTS`, and the context/machines panes rendered from the app's own QML),
  one consistent "Storefront" story across all of them
- `assets/fonts/` — Bricolage Grotesque (OFL), self-hosted woff2; the display face, no
  system font stands in for it

No JavaScript, no dependencies, no external resources at runtime.

## Serve it

```sh
python3 -m http.server 8000
```

Then open <http://127.0.0.1:8000/>.

For deploying to Cloudflare Workers (automatic on push to `main`), see
[DEPLOY.md](DEPLOY.md).

## Notes

- The design source is the design-canvas artifact "Switchboard website rework" (direction A
  approved 2026-12-05; the rework and the privacy policy reviewed on the same canvas).
  The page ports it faithfully; the fixed boards became a fluid layout.
- Nav and footer links are on-page and same-site only for now: the project's GitHub
  repositories are private and no docs site is deployed yet, so external links would be
  dead. When public URLs exist, each link is a one-line addition.
- The privacy policy describes what the apps do today; if a feature changes what data
  leaves a device (a new SDK, a sync service, crash reporting), the policy must change with
  it in the same change.