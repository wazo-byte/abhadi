# AB HADI & CO Static Website

This is a basic static portfolio/company profile website for AB HADI & CO. It uses only:

- HTML
- CSS
- Basic JavaScript
- A Google Maps iframe

No database is needed.

## Files

- `index.html` — main website page
- `styles.css` — full styling and responsive layout
- `script.js` — mobile menu, dynamic year, and scroll reveal animation
- `logo.png` — company logo
- `navbar.html` and `footer.html` — optional reusable components, not required by `index.html`
- `favicon.png` — browser tab icon

## Before publishing

Replace these placeholders in `index.html`:

1. Phone number and WhatsApp number: `+60 12-345 6789` and `60123456789`
2. Email: `info@abhadiandco.com`
3. Office location: currently `Kuala Lumpur, Malaysia`
4. Google Maps iframe URL in the `#location` section
5. Website domain in canonical and Open Graph tags
6. LinkedIn URL if the company has an official page

## How to edit the Google Maps location

1. Open Google Maps.
2. Search the exact office address.
3. Click **Share**.
4. Click **Embed a map**.
5. Copy the iframe `src` URL.
6. Replace the current iframe `src` inside `index.html`.

## How to run

Open `index.html` in a browser. For best testing, use VS Code Live Server or upload the folder to Netlify, GitHub Pages, or regular hosting.
