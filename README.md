# MoneyCalc India

Static bilingual finance calculator website. Built with HTML, CSS and vanilla JavaScript.

## Before publishing
1. Replace `https://YOUR-DOMAIN.example/` in every HTML canonical/OG URL, `robots.txt`, and `sitemap.xml` with your final deployed URL (Netlify subdomain first, custom domain later).
2. Update the contact email on `contact.html`.
3. Review legal pages and adapt them to your actual analytics/advertising setup.

## Run locally
Open `index.html` in a browser. For a local static server, use VS Code Live Server or `python -m http.server 8000` from this directory.

## Netlify
Import the GitHub repository in Netlify. Build command: leave blank. Publish directory: `.` (repository root). No build step required.

## Google Search Console
Add a Domain or URL-prefix property, verify ownership using the method Google provides, then submit `https://YOUR-SITE/sitemap.xml` under Sitemaps.

## Formula notes
- EMI uses monthly reducing-balance formula and a zero-rate branch.
- SIP uses effective monthly rate `(1 + annual/100)^(1/12)-1`, beginning-of-month contributions and zero-return branch.
- GST add/remove and intra/inter-state split are calculated in browser.
