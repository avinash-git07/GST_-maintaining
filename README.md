# Royal Bullet Accessories — Billing & Inventory PWA

A lightweight, installable Progressive Web App for small retail shops to manage stock and generate GST-compliant invoices — built for and actively used by a bike accessories store.

**Live app:** https://royalbulletacc.netlify.app

## Why I built this

A friend running a bike accessories shop needed a simple way to (1) track what's in stock and (2) generate proper GST bills for customers — without paying for heavyweight accounting software. This app covers both, works offline-first so it never depends on the shop's internet connection for day-to-day billing, and installs like a native app on any laptop or phone.

## Features

- **Multi-tenant accounts** — any shop can sign up with email/password and get their own isolated data
- **Offline-first** — adding stock, editing products, and generating invoices all work with zero internet connection; changes sync to the cloud in the background whenever a connection is available
- **Inventory management** — add products with category, GST slab, stock quantity, HSN code, and an optional reference price; live search; low-stock alerts with a one-click restock flow
- **GST billing** — pick products, set price and discount per line item, apply CGST+SGST (same state) or IGST (interstate) automatically
- **Showroom-style tax invoices** — seller/buyer detail blocks, itemized GST table, print-ready single-page layout, WhatsApp sharing
- **Sales history** — searchable log of past invoices with day-by-day revenue breakdown
- **Cross-device access** — log in from any device to pull existing shop data; a manual "Sync Now" avoids the reliability issues of continuous real-time sync
- **Installable (PWA)** — "Add to Home Screen" / desktop install, opens in its own window like native software
- **Dark / light theme**

## Tech stack

- Vanilla HTML, CSS, JavaScript — no build step, no framework
- Firebase Authentication (email/password) + Firestore for cloud sync
- Service Worker + Web App Manifest for PWA installability and offline caching
- `localStorage` as the always-available local source of truth (offline-first architecture)
- Deployed as a static site on Netlify

## Project structure

```
├── index.html        # entire application (UI + logic)
├── manifest.json      # PWA manifest (name, icons, theme)
├── sw.js               # service worker (offline caching)
└── icons/              # app icons for install/home screen
```

## Running locally

No build tools needed — clone and serve statically:

```bash
git clone https://github.com/<your-username>/royal-bullet-billing.git
cd royal-bullet-billing
npx serve .
```

You'll need your own Firebase project (Authentication + Firestore enabled) — replace the `firebaseConfig` object near the bottom of `index.html` with your own project's config, and publish Firestore security rules that scope each shop's data to its own `uid`.

(A local static server is needed for the service worker to register — opening `index.html` directly via `file://` will work for billing but not for offline install.)

## Notable engineering decisions

- **Local-first data model**: every write (stock update, invoice, delete) is saved to `localStorage` synchronously first and rendered immediately, then synced to Firestore in the background. This was a deliberate redesign after an earlier version used continuous real-time listeners, which caused race conditions — stock silently reverting, duplicate invoices, and invoice numbering getting out of sync — under real shop usage.
- **GST tax logic**: per-item discount and GST rate, with CGST/SGST vs IGST split based on buyer state, matching real Indian GST invoice conventions.
- **Print layout debugging**: fixed a bug where the app's hidden UI still occupied layout space during printing, pushing invoices onto a second page.

## License

MIT
