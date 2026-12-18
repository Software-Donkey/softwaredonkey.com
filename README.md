# softwaredonkey.com

Homepage for **SoftwareDonkey** — an independent app and agent studio — apps, private AI agent platforms, and training for small teams.
SoftwareDonkey is a DBA of JacobNollette.com LLC.

## How it works

- Static site, no build step, no dependencies. `index.html` is the home page. One page per value: `engineering.html`, `creative.html`, `financial.html`, `security.html`, `wellness.html`.
- Deployed to **GitHub Pages** by [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) on every push to `main`.
- Custom domain `softwaredonkey.com` — DNS lives in Cloudflare, managed as Terraform in the
  `jnllc/services` monorepo under `cloudflare/softwaredonkey.com/` (apex + `www` CNAME →
  `jnllc.github.io`, DNS-only so GitHub can provision the TLS certificate).

## Editing

Edit `index.html`, push to `main`. That's it — the donkey carries the rest.
