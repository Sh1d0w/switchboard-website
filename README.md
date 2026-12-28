# switchboard-website

The Switchboard landing page and privacy policy: a static site, no build step.

Why static: the repo started empty (there was no existing stack to preserve), the site is
plain HTML/CSS, and it deploys anywhere — any static host, or a one-line server.
The user documentation lives separately, as Markdown in the switchboard repo's `docs/site/`,
ready for a docs generator of its own.

## Structure

- `index.html` — the page: the approved "product first" design (direction C of the redesign
  canvas), stark white with a huge thesis headline, the current coordinator chat as the hero
  shot, then a section per feature (setup/mesh, the Dashboard, a project's Work, coordinator
  and sub-agents, Needs you and the advisor, canvas/artifacts, local models, machines, memory
  and skills, automations, Android devices and video, context, Operator, sandboxing), the three apps
  (Linux desktop, Mac, Android on Google Play with the official badge), and the install
  band with the real command (`swbctl setup`)
- `privacy.html` — the privacy policy, required for the Google Play release. Written from the
  apps' actual code (no accounts, no analytics, no telemetry, one server you name); the
  effective date and contact email are filled in. Restyled to match the page; text unchanged
- `styles.css` — all styles; breakpoints at 1020 / 720 / 480 px stack the feature rows and
  the app rows (the nav collapses to the logo mark at 480 px). No motion, no JavaScript
- `assets/*.webp` — fifteen screenshots from the desktop repo's `bin/readme-shots`, the same
  captures as its README so the site and the README tell one story; `context-4`
  is cut taller for its fixed-height plate. `video-browser-2.webp` is one collage of two
  captures: the promo agent's chat with its video as a message, and the tester's browser
  session over the checkout page. A replaced screenshot gets a new filename (`-2`, `-3`…):
  `_headers` caches `/assets/*` for a week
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