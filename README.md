# Thomas Digital Shop

Website for Thomas Digital Shop — a single-page storefront for digital subscriptions, AI tools and software in Myanmar.

Live site: https://thomasdigitalshop.vercel.app/

## What the site is

A single-page website (`index.html`) presenting Thomas Digital Shop's digital products. Visitors can browse products by category, view a product's plans and price, choose a quantity, and see a total in Myanmar kyat (Ks).

## What it lists

Categories and products shown on the site include:

- **AI tools:** ChatGPT, Gemini Veo3, Claude AI, Grok, Perplexity, Leonardo, and others
- **VPN:** Express VPN, NordVPN, Surfshark VPN
- **PC software:** Internet Download Manager, Filmora 14, DaVinci Resolve Studio 19 2024, Edius Pro 2019, and others
- **Software and productivity:** Microsoft 365, Windows License, Replit, and others
- **Editing apps:** CapCut Pro, Canva Pro, Alight Motion, and others
- **Design tools:** Wink
- **Streaming and music:** Netflix, YouTube Premium, Spotify, Apple Music
- **Social and communication:** Telegram Premium, TikTok Japan, Zoom
- **Storage and cloud:** Google One, Google Drive, TeraBox
- **Education and reading:** Duolingo Super, Coursera, Scribd, Wattpad
- **Adobe:** Adobe Creative Cloud, Photoshop Web, Illustrator, Premiere Pro, After Effects, Adobe InDesign
- **Payments:** PayPal, Wise, Payoneer

Prices are shown on the site in Myanmar kyat (Ks) and vary by product and plan. Check the live site for current prices.

## How ordering works on the site

1. Choose a product and a plan, and set a quantity. The site shows the total in Ks.
2. Choose "PAY NOW". The site shows a payment note: only KBZPay and WavePay are accepted.
3. Copy the order receipt from the site and message the admin on Telegram to complete the order: https://t.me/Thomas_Shops

Ordering is completed through Telegram; the site itself does not process a payment in the browser.

## Opening hours shown on the site

- Monday–Friday: 4:30 PM–12:00 AM
- Saturday: 9:30 AM–12:00 AM
- Sunday: OFF

## Contact

- Telegram: https://t.me/Thomas_Shops

## View the site locally

No build step is needed. Open `index.html` in a browser, or serve the folder with any static file server. The page loads Tailwind CSS, Font Awesome, and the Plus Jakarta Sans font from CDNs, and its product images from external hosts, so an internet connection is needed for those assets to load as designed.

## Files in this repository

- `index.html` — the whole single-page site
- `ThomasDigitalShop.jpg` — the shop image referenced by the site (favicon)
- `LICENSE` — MIT License
- `README.md` — this file
-  `DAILY_LOG.md` - daily log entries

## Scope

This repository contains only the static storefront. It has no backend, no user accounts, and no in-browser payment processing.
