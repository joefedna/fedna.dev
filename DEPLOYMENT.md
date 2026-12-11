# Deployment: fedna.dev

_Last updated 2026-12-11._

## How it deploys

- **Host:** Cloudflare Workers (Fedna Research account), Worker `fedna-dev`, serving a static export. Railway and the GitHub Pages workflow are retired.
- **Automatic:** this repo is connected to the `fedna-dev` Worker (Cloudflare dashboard → Workers & Pages → fedna-dev → Settings → Build). Every push to `main` builds and deploys. Build command: leave empty (`wrangler.jsonc` runs the build). Deploy command: `npx wrangler deploy`.
- **By hand:**
  ```bash
  set -a; source ~/Projects/Deployments/deploy.env; set +a   # CLOUDFLARE_API_TOKEN, CLOUDFLARE_ACCOUNT_ID
  pnpm run deploy
  ```
- **Preview URL:** https://fedna-dev.fedna-research.workers.dev
- **Domain:** fedna.dev is a custom domain on the Worker; DNS is a Cloudflare zone.

## DNS: other fedna.dev subdomains

The zone also carries records for services that are **not** this site and still run elsewhere: `crm`, `irm` (Twenty), `monitor` (Beszel), `workflow` (n8n), `pacallagent` (Fia Phone) on Railway, `cf` (findmycourse), plus Google mail (MX) and site verification. They are DNS-only (grey cloud) records copied unchanged from Hostinger; Railway needs them unproxied to issue certificates. Don't delete them when editing the zone.

## Stack notes

- `next build` with `GITHUB_PAGES=true` produces a static site in `out/`; `wrangler.jsonc` serves it with `404.html` for unknown paths.
