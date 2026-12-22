# Deploying the site to Cloudflare Workers

The site is a fully static site (no build step) deployed as a **Workers static
assets Worker** — Cloudflare serves the files from its edge, no Worker script runs.

## What's here

| File | Purpose |
| --- | --- |
| `wrangler.jsonc` | Deploys the repo root as the Worker's assets (renaming it: see "Changing the Worker name" below) |
| `.assetsignore` | Keeps repo files (README, this file, `wrangler.jsonc`, `.github/`, …) out of the public site |
| `_headers` | Caching: `/assets/*` gets `Cache-Control: public, max-age=604800` (a week; the filenames aren't content-hashed, so no `immutable`) |
| `.github/workflows/deploy.yml` | Deploys on every push to `main`, and on demand via **Actions → Deploy to Cloudflare Workers → Run workflow** |

URL handling (wrangler default `auto-trailing-slash`): `/` serves `index.html`,
`/privacy` serves `privacy.html`, and the `.html` URLs redirect to the clean ones.

## One-time setup (GitHub side)

1. Create a Cloudflare API token with **Workers Scripts: Edit** (template
   "Edit Cloudflare Workers" works; it also includes the Workers Routes and
   account/user read permissions wrangler needs to resolve your account).
   Limit it to this site's Cloudflare account (Account Resources: include
   that one account only) and, under Zone Resources, to this site's zone; give
   it no other permissions. The workflow pins its actions by commit and
   wrangler by exact version, so only reviewed code ever sees the token.
2. In this repo: **Settings → Secrets and variables → Actions → New repository
   secret**, name `CLOUDFLARE_API_TOKEN`, paste the token.

That's the only secret the workflow needs. If your Cloudflare account has more
than one account id, also add a secret `CLOUDFLARE_ACCOUNT_ID` and uncomment
the `accountId` line in `.github/workflows/deploy.yml`.

## First deploy

Push to `main` (or trigger the workflow manually). Wrangler creates the Worker
`switchboard-website` on the first deploy if it doesn't exist yet; the site is
then live at `https://switchboard-website.<your-subdomain>.workers.dev`
(the subdomain is set under **Compute & Workers → Workers → your worker →
Settings → Domains & routes**, or on first deploy wrangler prints the URL).

## Re-deploying manually

- **From GitHub:** Actions → *Deploy to Cloudflare Workers* → *Run workflow*.
- **From a laptop:**

  ```sh
  npx wrangler@4 login
  npx wrangler@4 deploy
  ```

## Changing the Worker name

Edit `"name"` in `wrangler.jsonc` and redeploy. The old Worker is **not**
deleted automatically — remove it in the dashboard (**Workers & Pages → your
worker → … → Delete**) if you don't want it lingering, and note the
`*.workers.dev` URL changes with the name.

## Custom domain

The domain's zone must be on the same Cloudflare account as the Worker.
Dashboard: **Workers & Pages → switchboard-website → Settings → Domains &
Routes → Add → Custom domain**. Cloudflare creates the DNS record and the TLS
certificate automatically (the zone must be using Cloudflare nameservers).
Wrangler alternative: add a `"routes"` entry to `wrangler.jsonc` and redeploy:

```jsonc
"routes": [
  { "pattern": "example.com", "custom_domain": true }
]
```

## Reference

- Static assets on Workers: https://developers.cloudflare.com/workers/static-assets/
- `_headers` rules: https://developers.cloudflare.com/workers/static-assets/headers/
- `.assetsignore`: https://developers.cloudflare.com/workers/static-assets/binding/#ignoring-assets
- `wrangler-action`: https://github.com/cloudflare/wrangler-action
