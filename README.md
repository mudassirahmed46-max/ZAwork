# Naqla (نقلة) — Saudi Truck Booking MVP

A self-contained, bilingual (English / Arabic RTL) truck-booking web app for Saudi Arabia.
Runs entirely in the browser — no server, no CDN, no build step. Data persists in `localStorage`.

## Features
- **Book a truck** across 21 Saudi cities with an inline SVG map, animated route, and live distance.
- **SAR pricing engine** — base fare + per-km + truck-type multiplier + surge + 15% VAT, shown as a freight waybill.
- **Admin console** — you set every rate and multiplier; changes apply to estimates instantly.
- **My bookings** — trip list with status (New → Assigned → In transit → Delivered).
- **English + Arabic** with full right-to-left layout and Arabic-Indic numerals.

## Deploy to GitHub Pages (2 minutes)
1. Create a new repo (e.g. `naqla`) or use your existing Pages repo.
2. Upload `index.html` to the repo root (drag-and-drop in the GitHub web UI works).
3. Repo **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
4. Live at `https://<your-username>.github.io/naqla/` within a minute.

To put it on your existing site: drop `index.html` into a `/naqla/` folder in
`mudassirahmed46-max.github.io` and it's live at `.../naqla/`.

## Reset data
Clear the browser's site data, or in the Admin tab use **Reset** to restore default rates.

## What this is / isn't
This is a working front-end MVP for demos and validation. Real payment capture (Mada/STC Pay),
driver apps, GPS hardware, ZATCA e-invoicing, and Wasl/TGA compliance are the next production phase.
