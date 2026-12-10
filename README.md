# portfolio-trades-demo

Single-file static portfolio demo site for GrantOps Consulting's homepage `ProjectsGrid` surface. Brand: **Drygate Plasterworks** — fictional Glasgow plastering studio.

Deployed to `trades-demo.grantopsconsulting.com` via GitHub Actions OIDC on push to `main`. Infrastructure (S3 + Cloudflare DNS) lives in `GrantOps-Consulting/grantops-web-infra` under client slug `portfolio-trades-demo`.

## Notes

- `<meta name="robots" content="noindex, nofollow">` is in the head; the only intended path here is the curated link from grantopsconsulting.com.
- Footer carries: *Portfolio demo by GrantOps Consulting — no real business sits at this address. View our work at [grantopsconsulting.com](https://grantopsconsulting.com/).*
- No build step for this host: `index.html` ships exactly as committed. (The grantopsweb.co.uk copy below has a build.)

## Deploying

Push to `main`. The workflow at `.github/workflows/deploy.yml` syncs to the bucket via OIDC and purges Cloudflare cache.

## Outreach copy: trades-demo.grantopsweb.co.uk

Cold-outreach emails go from grantopsweb.co.uk and must never name grantopsconsulting.com, so the same files are also served, rewritten, at `https://trades-demo.grantopsweb.co.uk/` (noindex, like this host).

- `node scripts/build-outreach.mjs` copies the allow-listed files (`index.html`, `404.html`) into `dist/`, rewrites every `grantopsconsulting.com` to `grantopsweb.co.uk` (canonical, footer link and its text), writes a `_headers` file that adds `X-Robots-Tag: noindex, nofollow` to every path, then checks `dist/`: zero `grantopsconsulting` matches, noindex meta on every page, canonical on `https://grantopsweb.co.uk/`, footer link present. Any problem exits non-zero.
- Served by the Cloudflare Pages project `grantopsweb-trades-demo` (Git-connected to this repo, production branch `main`, build command `node scripts/build-outreach.mjs`, output directory `dist`, preview deployments off), with the custom domain `trades-demo.grantopsweb.co.uk`. Every push to `main` rebuilds it, so the two hosts never drift. A failed check fails the Pages build and the previous deployment stays live.
- `.github/workflows/check-outreach-build.yml` runs the same build and a grep on every PR.
- `scripts/` and `dist/` are excluded from the S3 sync in `deploy.yml`; the grantopsconsulting.com host is unchanged.
- A new page or asset must be added to `FILES` in the script, or it won't ship to the outreach host.
- Check the live copy: `curl -sSI https://trades-demo.grantopsweb.co.uk/ | grep -i x-robots-tag` and `curl -sS https://trades-demo.grantopsweb.co.uk/ | grep -ci grantopsconsulting` (must print 0).
