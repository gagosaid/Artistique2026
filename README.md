# Artistique2026 — Landing page

A responsive, bilingual (English/French) static landing page for the Artistique2026 Etsy art shop.

## Files
- `index.html` — page structure and SEO metadata
- `styles.css` — responsive modern-art-gallery styling
- `script.js` — artwork catalogue, category filters and language switch

## Run locally
Open `index.html` in a browser. No build step, framework, server, API key or paid service is required.

## Publish for free
### GitHub Pages
1. Create a GitHub repository (for example `artistique2026`).
2. Upload `index.html`, `styles.css`, `script.js` and this README.
3. In the repository, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. GitHub will provide the public website address. A custom domain can be connected later.

### Netlify Drop
1. Open Netlify Drop at https://app.netlify.com/drop
2. Drag the complete `artistique2026` folder onto the page.
3. Netlify will publish the site and provide a temporary `netlify.app` URL.

## Editing artwork details
The catalogue is the `artworks` array near the top of `script.js`. Each entry contains a title, price, category, Etsy listing URL, image URL and image description. Update these values when an Etsy listing changes.

## Important notes
- Prices are the USD prices visible on the Etsy shop when this page was prepared. Etsy may change prices, currency display or availability; review the catalogue periodically.
- Product photos are loaded from Etsy's public image CDN. If Etsy changes an image URL, replace it in `script.js` with the current listing image URL.
- Orders, checkout, shipping and returns remain on Etsy. This site does not collect payments or customer information.
- Social profile links and a contact email were not added because verified URLs/addresses were not provided.

- WhatsApp contact button opens `https://wa.me/212670305573`.
