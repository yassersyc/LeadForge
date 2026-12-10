# LeadForge

A multi-tenant B2B local-business discovery, website auditing, and cold outreach SaaS engineered with strict OWASP security hardening, tenant-isolated storage, and a conversion-ready tiered contact-unlock model.

![LeadForge Dark-Mode Workspace & Masked Contacts](docs/screenshots/dashboard-masked.png)

## Architecture & Highlights

### Multi-Tenant Supabase Isolation & Spatial Caching
- **Row-Level Security (RLS):** Tenant data across user profiles, saved CRM leads, pitch templates, and OAuth tokens is strictly isolated at the PostgreSQL layer (`auth.uid() = user_id`), alongside trigger protections blocking client-side tampering of subscription tiers or credit balances.
- **Locked Spatial Cache (`place_cache`):** Public map searches run directly in the browser via Leaflet, Photon Geocoder, and OpenStreetMap hydration, then cache normalized business metadata behind a server-only backend table so anonymous and un-unlocked requests cannot query raw directory contacts directly.

### Tiered Monetization & Backend Contact Masking
- **Zero-Bypass Backend Masking:** Unauthenticated guests and locked leads receive server-masked identifiers (`j***@business.example`, `+1 ***-***-4821`) directly from API payloads — preventing DevTools DOM unblurring or network-tab scraping.
- **3-Tier Access Model:**
  - **Guest Visitors:** Full map discovery, `No Website` / `Has Website` filtering badges, and previewable outreach composer with masked contact details.
  - **Free Accounts (`5 Free Credits / month`):** Reveal and persist up to 5 real business contacts per month with manual `mailto:` and WhatsApp outreach launchers.
  - **Pro Unlimited:** Automatic unmasked contact visibility, batch website scraping & auditing (`10` URLs/batch), CSV import/export, synced CRM pipelines, and 1-click Gmail OAuth bulk outreach.

### OWASP Hardening & 512 MB Memory Discipline
- **DNS-Resolved & Redirect-Safe SSRF Defense:** Website auditing resolves hostnames via DNS and verifies every public IP (including IPv4-mapped IPv6 addresses) while manually checking HTTP redirects up to 3 hops, blocking loopback, private, link-local, and cloud metadata ranges.
- **Rate Limiting & HTTP Security Headers:** Sliding-window endpoint throttling (`30 req/min` per authenticated user or client IP on contact unlocks, scraping, and bulk sending) paired with strict `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, and `HSTS` headers.
- **Fernet Encrypted OAuth at Rest:** Optional Gmail OAuth connections use authenticated symmetric `Fernet` encryption (`AES-128-CBC + HMAC`) before persisting tokens, requesting strictly minimal scopes (`gmail.send`) with zero inbox reading.
- **Bounded Execution:** 5s request timeouts, 500 KB HTML streaming caps, bounded worker pools, and HMAC-verified subscription webhooks keep memory footprint stable on constrained cloud instances.

## UI Showcase

### Tiered Upgrade & Free-Credit Modal
![Upgrade to LeadForge Pro Modal](docs/screenshots/upgrade-modal.png)

### Compliance-Ready Dark-Mode Legal & Google API Disclosures
![LeadForge Privacy Policy & Legal UI](docs/screenshots/legal-pages.png)

## Technology Stack

- **Backend:** Python, Flask, Gunicorn, Flask-Limiter, Cryptography (`Fernet`), BeautifulSoup4
- **Frontend:** Vanilla JavaScript, Tailwind CSS, Leaflet.js, Lucide Icons, `Inter` & `JetBrains Mono`
- **Auth, Database & APIs:** Supabase (Auth + PostgreSQL RLS), OpenStreetMap / Photon Geocoder, Gmail REST API (OAuth 2.0)

---

> Source code, deployment configuration, and environment secrets are maintained in a private repository.
