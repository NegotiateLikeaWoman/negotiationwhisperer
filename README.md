# negotiationwhisperer.co

Static HTML, no build step. Two Cloudflare Pages projects build from this one
repository, each from its own folder.

```
site/                     negotiationwhisperer.co (and www.)
  index.html              the company home page
  privacy_policy.html     the privacy notice, at /privacy_policy — every cookie
                          banner on negotiatelikeawoman.co links here
  podcast/index.html      /podcast, the one page every podcast and talk points to
  404.html                served for any address with no file behind it
  _redirects              /school → systeme.io course area
  assets/                 analytics.js (copy of the NLAW one), photo
121/                      121.negotiationwhisperer.co — the 1:1 support page
archive/                  the old per-podcast pages. NOT deployed; kept as a record.
```

Commit to `main` and both projects redeploy in under a minute.

## Hosting

| | |
|---|---|
| Registrar | Spaceship |
| DNS | Cloudflare (moved from Spaceship nameservers, Dec 2026) |
| Hosting | Cloudflare Pages: project for `site/`, project for `121/` |
| Email | Google Workspace — MX, SPF, DKIM and DMARC records live in Cloudflare DNS. Never proxy them (grey cloud) and never delete them. |

Moved off Netlify in December 2026 because the Netlify free plan meters every
deploy against a monthly credit limit, and a project that runs out is paused.

## Old podcast addresses

`empathyatthetable.negotiationwhisperer.co` and
`womenwholeadandsell.negotiationwhisperer.co` are not hosted anywhere. They are
Cloudflare **Redirect Rules** on the zone, sending any path to
`https://www.negotiationwhisperer.co/podcast` with `utm_source` set to the show,
so GA can tell the shows apart. Their old pages are in `archive/`.

For a new podcast, don't make a page: give the host
`negotiationwhisperer.co/podcast`. If you want to tell shows apart, give them
`negotiationwhisperer.co/podcast?utm_source=<show-name>&utm_medium=podcast`
for the show notes (lowercase, hyphens).

## Things that differ from Netlify

- **Redirects beat files.** A `_redirects` rule fires even when a file exists at
  that path. Never add a catch-all `/*`.
- **Clean URLs.** `privacy_policy.html` is served at `/privacy_policy`, and
  `/privacy_policy.html` redirects there.
- **Unknown addresses** get `404.html` with a real 404 status.

## Known gaps

- `121/index.html` loads Google Analytics on page load, without asking for
  consent first. `site/podcast` asks first (via `assets/analytics.js`). The
  121 page should be brought into line.
- The privacy notice doesn't yet cover cookies/analytics or name Cloudflare,
  Brevo or Tally as processors.
