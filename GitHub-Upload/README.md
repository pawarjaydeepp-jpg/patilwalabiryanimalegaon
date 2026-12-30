# Patil Biryani Wala — Demonstration Website

Luxury restaurant demonstration website for **Patil Biryani Wala** (Owner: **Prem Patil**), Malegaon, Nashik, Maharashtra, India.

- **Contact / WhatsApp:** `9370338536`
- **Delivery:** Free Home Delivery
- **Location:** [Google Maps](https://maps.app.goo.gl/TTpz14pqDpmkcaYf7)

## Architecture

This is a **zero-build production React 18 website** (not a Vite app):
- `index.html` — Entry page with SEO metadata, favicon, and structured data
- `src/vendor/` — Pre-bundled production builds of React `18.3.1`, ReactDOM `18.3.1`, and Lucide `0.460.0`
- `src/components/` — Modular React components (`Navbar`, `Hero`, `Founder`, `Menu`, `Delivery`, `WhyChooseUs`, `Gallery`, `Contact`, `Footer`, `Preloader`, `FloatingWhatsApp`, `Icon`, `MarqueeRibbon`)
- `src/data/brand.js` — Confirmed business info, WhatsApp ordering helpers, menu & gallery data
- `src/styles/` — Design tokens (`tokens.css`) and responsive styles (`main.css`)
- `assets/` — Official logo (`logo-official.png`), owner photograph (`owner-prem-patil.jpg`), and `assets/images/` photography

All paths are relative (`assets/...`, `src/...`), so the site deploys cleanly under any GitHub Pages repository subpath including `/patilwalabiryanimalegaon/`.

## Deploy on GitHub Pages

1. Upload the contents of this folder to the root of your **`patilwalabiryanimalegaon`** repository (`main` branch).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Wait 1–2 minutes for GitHub Pages to publish your live site.

> Optional: `.github/workflows/deploy.yml` is also included if you prefer **GitHub Actions** as the Pages source.
