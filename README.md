# WATER — Premium Streetwear

A responsive, front-end-only e-commerce portfolio concept built with semantic HTML, modern CSS and vanilla JavaScript.

## Run locally

Open `index.html` in a browser, or start a local static server from this folder:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Portfolio features

- Responsive landing page and mobile navigation
- Product catalogue with search, category filters and sorting
- Product details with selectable size, colour and quantity
- Shopping bag with quantity controls, remove actions and calculated totals
- Wishlist with LocalStorage persistence
- Demo checkout and order confirmation
- Demo sign-in / registration and order history
- About, Contact, Wishlist, Account and custom 404 pages
- Newsletter and contact form feedback states
- Toast notifications, keyboard escape handling and visible focus states
- SEO descriptions, Open Graph metadata and SVG favicon
- Reduced-motion support and responsive layouts

## Demo limitations

This is a portfolio demonstration, not a production commerce system:

- No backend, database, real account authentication or server-side order processing.
- No real payment is processed and no order is sent to a merchant.
- Demo account, cart, wishlist and order data are stored in the current browser's LocalStorage.
- Do not enter real passwords, payment details or other sensitive information.

## Deploy

### Netlify
1. Extract the project archive.
2. Drag the `water` folder (the folder containing `index.html`) into Netlify's deploy area, or connect the repository.
3. Netlify uses the included `netlify.toml` configuration and root `404.html`.

### GitHub Pages
1. Push the contents of this folder to a repository.
2. In repository Settings → Pages, choose the branch and root folder.
3. Save and wait for the published URL.

### Vercel
Import the repository and keep the project as a static site. No build command is required; set the output directory to `.`.

## Project structure

```text
water/
├── index.html
├── 404.html
├── favicon.svg
├── pages/
├── css/
│   ├── variables.css
│   ├── style.css
│   ├── components.css
│   ├── product.css
│   ├── shop.css
│   ├── responsive.css
│   └── animations.css
├── js/
│   └── app.js
├── images/
├── netlify.toml
└── README.md
```

## Final QA checklist

- [ ] Open every page on desktop and mobile widths.
- [ ] Add, update and remove cart items.
- [ ] Save and remove wishlist items.
- [ ] Complete a demo checkout and confirm the order appears in the account page.
- [ ] Test search, category filters and sorting.
- [ ] Test forms with valid and invalid input.
- [ ] Verify the deployed site's 404 page and all asset paths.
