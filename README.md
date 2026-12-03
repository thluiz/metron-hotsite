# metron-hotsite

Hotsite of Metron Showrunners at [`hybris.world`](https://hybris.world) and
[`metron.hybris.world`](https://metron.hybris.world), via Cloudflare Pages.

**Production repository — content isn't edited here.** It arrives via PR,
promoted from beta
([`thluiz/metron-hotsite-beta`](https://github.com/thluiz/metron-hotsite-beta)
→ `metron-beta.hybris.world`).

Working rules and known pitfalls: [`AGENTS.md`](AGENTS.md).

## The site

Plain static files in `public/`, no framework (Astro was removed on
2026-11-26). The home is a 7-slide key-art carousel of the Metron
Showrunners projects, with one call-to-action per slide, followed by the
Metron Publishing shelf and a footer. Details in [`AGENTS.md`](AGENTS.md).

Standalone pages:

- `/hybris/` — Hybris page, with `series-bible.html`.
- `/laya-synopsis/` — Laya visual synopsis.
- `/hotsite.zip`, `/hybris.zip`, `/laya-visual-synopsis.zip` — download
  packages. `/hotsite/*` redirects (301) to the home.

The project links point to sites in other repositories:
[`files.hybris.world`](https://files.hybris.world)
([`thluiz/files-hybris-world`](https://github.com/thluiz/files-hybris-world)),
`files-laya.metronshowrunners.com` and `files-ned.metronshowrunners.com`.

## How content gets here

In the beta repo: **Actions → Promote to production → Run workflow**. This
opens a PR here, and **the merge triggers the deploy**.

Promote copies everything except `.github/` and this `README.md` — that's
why this file is maintained by hand. If there are open Dependabot PRs, merge
the promote one first: both touch `package-lock.json`.

## Running

```bash
npm install
npm run build     # public/ → dist/
npm run preview   # serves dist/ on :4321
npm test          # build + Playwright (starts the preview by itself)
```

30 tests: 10 cases on iPhone 12, iPhone SE and iPhone 14 Pro Max.

Tests use WebKit. If you get `Executable doesn't exist`:
`npx playwright install webkit`.

## Deploy

Push to `main` triggers `.github/workflows/deploy.yml`. Secrets:
`CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

## Domains

Five hostnames serve this same project (`metron-hotsite` on Cloudflare Pages):

- `hybris.world` — canonical. `CNAME` to `metron-hotsite.pages.dev` on the
  apex, proxied; works via CNAME flattening, no ALIAS needed.
- `metron.hybris.world` — same `CNAME`.
- `www.hybris.world` — 301 Redirect Rule to the apex.
- `metronshowrunners.com` — separate own domain, separate zone on the same
  Cloudflare account. Same scheme: `CNAME` to `metron-hotsite.pages.dev` on
  the apex, proxied.
- `www.metronshowrunners.com` — 301 Redirect Rule to the apex.

**Pitfall:** the DNS record alone isn't enough. Every hostname also needs to
be listed under **Workers & Pages → `metron-hotsite` → Custom domains**.
Without that, Cloudflare responds **522**, because the proxy doesn't know
which project serves that `Host:` — and the symptom is misleading, since the
DNS looks correct. That's what blocked the apex cutover in August 2026.
