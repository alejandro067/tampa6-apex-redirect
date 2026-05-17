# tampa6-apex-redirect

Single-purpose GitHub Pages site that redirects `https://tampa6.com` → `https://www.tampa6.com`.

Exists because Cloudflare Pages requires DNS authority for apex domains (impossible when Wix locks nameservers on Wix-registered domains). GitHub Pages provides free apex SSL via Let's Encrypt and stable anycast IPs for the apex A records.

DNS records at Wix:
- `tampa6.com` A 185.199.108.153
- `tampa6.com` A 185.199.109.153
- `tampa6.com` A 185.199.110.153
- `tampa6.com` A 185.199.111.153

Real site is at https://github.com/alejandro067/tampa6.
