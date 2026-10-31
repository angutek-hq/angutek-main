# angutek-web

Public corporate website for **ANGUTEK™** (`https://angutek.com`).

**Organisation (intended):** [angutek-hq](https://github.com/angutek-hq)  
**Legal entity:** ABDULLAH TRADING – F.Z.C  
**Tagline:** Adapt. Endure. Evolve.  
**Public contact:** admin@angutek.com

This repository is the production source for the static V1 site. Governance and permanent project memory live in `angutek-architecture` (separate repo).

## Stack

- Static HTML + CSS (no framework, no required JavaScript)
- Brand assets from Master Logo Kit v1.0 (frozen — do not redraw)
- Intended deploy: Cloudflare Pages / Workers static assets (zero-cost first)
- Canonical host: `https://angutek.com` (apex); `www` should redirect when DNS is configured

## Pages

| Path | Page |
|------|------|
| `/` | Home |
| `/about/` | About |
| `/story/` | Brand philosophy |
| `/ecosystem/` | Ecosystem (CURRENT / PLANNED / FUTURE) |
| `/contact/` | Contact (mailto only) |
| `/privacy/` | Privacy (LEGAL REVIEW REQUIRED) |
| `/terms/` | Terms (LEGAL REVIEW REQUIRED) |
| `/404.html` | Not found |

## Local preview

```bash
cd angutek-web
python3 -m http.server 8080
# open http://127.0.0.1:8080/
```

## Brand colours

`#071A33` · `#087BFF` · `#FFFFFF` · `#000000`

Use **™** with ANGUTEK. Do not use ® until trademark registration is evidenced.

## Rules

- Zero-cost first; no paid plans without owner approval.
- Never claim LIVE without Evidence Register proof.
- No secrets in this repository.
- Do not publish licence numbers, addresses, phones, or shareholder/manager personal details.
- Logo Kit v1.0 is frozen (see architecture repo ADR-0001).

## Security headers

`_headers` is in Cloudflare Pages / Workers static assets format.
