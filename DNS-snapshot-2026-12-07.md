# DNS for negotiationwhisperer.co at Spaceship — snapshot before the move

Taken 7 December 2026 from Spaceship → Advanced DNS, just before the
nameservers moved to Cloudflare. 17 records. Kept so the Cloudflare copy can
be checked against it, and so anything lost can be put back.

Long values are cut short here; the full values are in Cloudflare DNS (and
publicly in DNS).

| Host | Type | Value | Purpose | After the move |
|---|---|---|---|---|
| @ | A | 75.2.60.5 | Netlify (home page) | Replaced by the Pages custom domain |
| www | CNAME | beamish-sunflower-ca1544.netlify.app | Netlify (home page) | Replaced by the Pages custom domain |
| 121 | CNAME | heroic-arithmetic-d419ce.netlify.app | Netlify (121 page) | Replaced by the Pages custom domain |
| empathyatthetable | CNAME | fantastic-croissant-3d986c.netlify.app | Netlify (old podcast page) | Proxied placeholder + Redirect Rule → /podcast |
| womenwholeadandsell | CNAME | deft-malabi-471fa8.netlify.app | Netlify (old podcast page) | Proxied placeholder + Redirect Rule → /podcast |
| @ | MX 1 | smtp.google.com | **Google Workspace mail** | Keep exactly |
| @ | TXT | v=spf1 include:_spf.google.com ~all | **Email authentication (SPF)** | Keep exactly |
| google._domainkey | TXT | v=DKIM1; k=rsa; p=MIIBIjANBgkq… | **Google DKIM** | Keep exactly — check the full key |
| _dmarc | TXT | v=DMARC1; p=none; rua=mailto:thenegotiationwhisperer@gmail.com | **DMARC** | Keep exactly |
| @ | TXT | google-site-verification=8dJ6Fm_p7OFJ7yKpTBcaEGJPMmVjnTEyM1DU1H… | Google verification | Keep |
| @ | TXT | brevo-code:1179476ad7cd1bc9a9e1696bf462c990 | Brevo domain verification | Keep |
| brevo1._domainkey | CNAME | b1.negotiationwhisperer-co.dkim.brevo.com | **Brevo DKIM** | Keep, DNS only (never proxied) |
| brevo2._domainkey | CNAME | b2.negotiationwhisperer-co.dkim.brevo.com | **Brevo DKIM** | Keep, DNS only (never proxied) |
| si15270645… | CNAME | inbound.systeme.io | systeme.io sending | Keep, DNS only |
| systemeio1… | CNAME | key1.systeme.io | systeme.io DKIM | Keep, DNS only |
| systemeio2… | CNAME | key2.systeme.io | systeme.io DKIM | Keep, DNS only |
| subdomain… | TXT | 7919e61c5591bb31e2884cbb23eb2bf9 | Netlify subdomain ownership check | Keep for now; remove when Netlify is closed |

Email-related records are in bold. On Cloudflare every CNAME used for email
(DKIM, sending) must be **DNS only** (grey cloud): proxying breaks them.
