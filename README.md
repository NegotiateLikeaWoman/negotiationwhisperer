# negotiationwhisperer.co

Static HTML, no build step. One Cloudflare Pages project (`negotiationwhisperer`)
builds from this repository and serves the `site/` folder.

```
site/                     negotiationwhisperer.co (and www.)
  index.html              the company home page
  privacy_policy.html     the privacy notice, at /privacy_policy — every cookie
                          banner on negotiatelikeawoman.co links here
  podcast/index.html      /podcast, the one page every podcast and talk points to
  404.html                served for any address with no file behind it
  121/index.html          /121, the 1:1 support page (was 121.negotiationwhisperer.co)
  _redirects              /school → systeme.io course area; podcast shortcuts (/pickavee)
  assets/                 analytics.js (copy of the NLAW one), photo
archive/                  the old per-podcast pages. NOT deployed; kept as a record.
```

Commit to `main` and the site redeploys in under a minute.

## Hosting

| | |
|---|---|
| Registrar | Spaceship |
| DNS | Cloudflare (moved from Spaceship nameservers, Dec 2026) |
| Hosting | Cloudflare Pages project `negotiationwhisperer` (output directory `site`) |
| Email | Google Workspace — MX, SPF, DKIM and DMARC records live in Cloudflare DNS. Never proxy them (grey cloud) and never delete them. |

Moved off Netlify in December 2026 because the Netlify free plan meters every
deploy against a monthly credit limit, and a project that runs out is paused.

## Old subdomains

`121.negotiationwhisperer.co` redirects to `/121`, keeping the rest of the
path, so links to its old social-card images still work.

`empathyatthetable.negotiationwhisperer.co` and
`womenwholeadandsell.negotiationwhisperer.co` are not hosted anywhere either. They are
Cloudflare **Redirect Rules** on the zone, sending any path to
`https://www.negotiationwhisperer.co/podcast` with `utm_source` set to the show,
so GA can tell the shows apart. Their old pages are in `archive/`.

For a new podcast, don't make a page: give the host
`negotiationwhisperer.co/podcast`. If you want to tell shows apart, give them
`negotiationwhisperer.co/podcast?utm_source=<show-name>&utm_medium=podcast`
for the show notes (lowercase, hyphens), or add a short address to
`site/_redirects`, e.g. `/pickavee` → `/podcast/?utm_source=pickavee&utm_medium=podcast`.

## Things that differ from Netlify

- **Redirects beat files.** A `_redirects` rule fires even when a file exists at
  that path. Never add a catch-all `/*`.
- **Clean URLs.** `privacy_policy.html` is served at `/privacy_policy`, and
  `/privacy_policy.html` redirects there.
- **Unknown addresses** get `404.html` with a real 404 status.

## Pages, not subdomains

New pages go in as folders (`site/<name>/index.html` → `/<name>`). Use a
subdomain only for something hosted on another platform. The old subdomains
were an accident of Netlify Drop, where each page had to be its own site.

## Known gaps

- The privacy notice doesn't yet cover cookies/analytics or name Cloudflare,
  Brevo or Tally as processors.
