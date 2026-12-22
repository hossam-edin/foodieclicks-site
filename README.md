# Foodieclicks website

Live at https://foodieclicks-in.com/ (GitHub Pages, custom domain, HTTPS enforced).

Trilingual static site — no build step:
- `index.html` — English
- `ar.html` — Arabic (RTL, contemporary simplified Fusha)
- `ru.html` — Russian
- `faq-en.js`, `faq-ar.js`, `faq-ru.js` — prepared assistant Q&A (2,000 each)
- `assets/` — hero/presentation/scan-order videos and menu-theme images
- `CNAME` — foodieclicks-in.com

Foodieclicks is a digital menu (QR ordering) and full restaurant-management platform: accounting, staff/HR, suppliers, inventory and reports. Plans are shown without prices; contact is email-only (support@foodieclicks-in.com) until licence renewal.

## Preview locally
Serve the folder: `python3 -m http.server 8000`

## Deploy
Push to `main` in hossam-edin/foodieclicks-site; GitHub Pages publishes automatically. Verify in a private window after deploy (cache can lag).
