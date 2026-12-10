# LeadForge

A high-contrast B2B map lead discovery and cold outreach workspace. Built to surface local businesses without websites, run lightweight website checks, and send personalized outreach via Gmail OAuth 2.0 or WhatsApp without third-party SaaS subscriptions or paid map APIs.

![LeadForge Dashboard](docs/screenshots/01-dashboard.png)

## Key Features

- **Dark-Mode Interactive Map Discovery:** Click any point or drag the radius ring (`0.5–15 km`, `2.5 km` default) over a dark-filtered OpenStreetMap Leaflet canvas with instant category presets.
- **Photon-First + OSM Batch Hydration:** Discovers local businesses in the browser via Photon (`bbox`, `limit=60`), enriches missing contact/website metadata from OpenStreetMap v0.6 JSON endpoints, filters unnamed placeholders, and falls back to Overpass when needed.
- **No-Website Prioritization & Site Audits:** Ranks businesses missing a website at the top and inspects live websites on demand for missing HTTPS, slow loads, missing mobile viewports, and outdated copyright years.
- **1-Click Gmail OAuth 2.0 & WhatsApp Outreach:** Connect a Gmail account via OAuth 2.0 (`gmail.send`) to send personalized batches directly in the background with live progress (`Send All Selected`), or fall back to Gmail Web (`mail.google.com`), `mailto:`, and WhatsApp (`wa.me`).
- **Sender Identity, Live Preview & CRM Tracking:** Save sender details and pitch templates locally in the browser, preview variables live per lead, import/export CSVs, and track contacted statuses via SQLite or Supabase.

## Preview

### Map Discovery & Lead Prioritization
![Lead Discovery](docs/screenshots/02-lead-search.png)

### Connected Gmail OAuth & Bulk Outreach
![Outreach Workflow](docs/screenshots/03-outreach.png)

## Tech Stack

- **Backend:** Python, Flask, Gunicorn (`google-auth`, `google-auth-oauthlib`, `requests`, `beautifulsoup4`)
- **Frontend:** Vanilla JavaScript, Tailwind CSS, Leaflet.js, Lucide Icons, `Inter` & `JetBrains Mono`
- **Data & APIs:** OpenStreetMap / Photon Geocoder, Gmail REST API (OAuth 2.0), SQLite / Supabase

---

> Source code is kept private.
