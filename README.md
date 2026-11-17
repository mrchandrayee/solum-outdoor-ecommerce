# SOLUM — Outdoor Apparel E-commerce

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/solum-outdoor-ecommerce/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

Responsive vanilla HTML/CSS/JavaScript storefront recreation based on the supplied 23.3-second screen recording.

## Run locally
1. Extract `solum-outdoor-ecommerce.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.

No npm install, bundler or build step is required.

Optional local server:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Source video observations

The recording is a storefront walkthrough titled **“E-commerce website”**. The brand visible in the interface is **SOLUM**. The design is editorial and minimal: warm off-white canvas, dark forest-green typography, rounded floating navigation, large outdoor campaign imagery, condensed display typography, and product photography.

Visible navigation:
- SOLUM
- Shop
- Women
- Men
- Lookbook
- About
- Help
- Account and shopping bag

## Recreated pages and interactions

### Homepage
- Large cinematic outdoor hero with “GEAR THAT GOES THE DISTANCE.”
- Spring / Summer 2026 campaign label
- “Packed light, built to last” and “New shells for harder weather” editorial tiles
- Lookbook feature and “Shop the look” call to action
- New arrivals product grid
- Editorial brand story and newsletter signup

### Shop all
- Heading: “SHOP ALL”
- Product category filters: All, Jackets, Fleece & Hoodies, Vests & Packs, Tops, Accessories
- Gender and terrain filters
- Search products
- Sort by featured, price low-to-high, price high-to-low
- Product cards, save-to-wishlist heart and quick-add interaction

### Product detail
The video shows a product page for **Pinefall Storm Shell**:
- USD 214.00
- 4.9 rating / 302 reviews
- Colour Moss
- Sizes XS, S, M, L, XL
- Description: “A three-layer waterproof that packs into its own chest pocket.”
- Quantity selector, add to bag, wishlist and shipping/returns notes

### Shopping bag
- Slide-in cart drawer
- Product thumbnail, selected size, quantity controls and remove action
- Subtotal
- Complimentary shipping progress threshold at USD 150
- View bag and checkout actions

### Checkout and order confirmation
- Contact and delivery form
- Demo card fields
- Order summary and total
- Confirmation state with order reference and order-status timeline

## Implementation notes

The video does not show a source-code editor or readable code excerpt. Therefore, there is no original source code to transcribe from this recording. The files in this project are a new implementation reconstructed from the visible storefront screens and interactions.

## Demo limitations
- Product data, prices, stock labels, ratings and order state are local demo data.
- Product photography is loaded from Unsplash URLs and requires an internet connection; Google Fonts also loads online. The layout and interactions remain local.
- Cart contents persist in browser `localStorage`.
- Checkout is simulated. No payment is charged and no order is sent to a fulfilment system.
- Account, About, Help and Lookbook navigation destinations are visual placeholders.
- No commerce backend, inventory service, shipping provider, tax engine, authentication, payment gateway or CMS is connected.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
