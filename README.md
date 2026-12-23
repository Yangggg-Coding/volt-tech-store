# Volt Tech Store

A responsive tech store front end built with React, JavaScript, and CSS. Shop phones, computers, audio, gaming, smart home, and accessories. Products load from a local JSON file, so the app needs no backend.

This is a portfolio project. Prices, ratings, and review counts are demo data.

**Live demo:** https://yangggg-coding.github.io/volt-tech-store/

![Volt homepage](./docs/screenshot-home.png)

## Features

- Two-row navbar with category links
- Search by name, brand, category, or description, with a `Ctrl + K` shortcut
- Home page with a benefits bar, recommended products, and a trade-in calculator
- Sort by featured, price, rating, or newest
- Price, brand, and category filters
- Shareable filter URLs, such as `/shop?category=audio`
- Product pages with an option picker, color swatches, and a specs table
- Cart with quantities and totals, saved in localStorage
- Wishlist page and mobile menu
- Loading, error, and empty states

## Tech stack

React 19, JavaScript, CSS with variables, React Router, Lucide React, Font Awesome, Vite, ESLint, Prettier

## Getting started

You need Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/Yangggg-Coding/volt-tech-store.git
cd volt-tech-store
npm install
npm run dev
```

Other scripts: `npm run build`, `npm run preview`, `npm run lint`

## Project structure

```
public/
  products.json        # product data
  images/              # photos
src/
  components/          # layout, home, product, shop, cart
  pages/               # Home, Shop, ProductDetail, Cart, NotFound
  context/             # CartContext
  hooks/               # useProducts
  utils/               # sortProducts, filterProducts
  styles/              # CSS files
  App.jsx  main.jsx  index.css
```

## Routes

| Path | Page |
|---|---|
| `/` | Home |
| `/shop` | All products |
| `/shop?category=audio&sort=price-asc` | Filtered and sorted products |
| `/shop?q=sony` | Search results |
| `/product/:id` | Product detail |
| `/cart` | Cart |
| `*` | Not found |

Categories: `phones`, `computers`, `audio`, `gaming`, `smart-home`, `accessories`

## How it works

- `useProducts` fetches the JSON once and returns `products`, `loading`, and `error`.
- `useSearchParams` keeps category, search, and sort in the URL. Links, refresh, and Back keep the same view.
- `Shop` filters and sorts the products, then passes them to `ProductGrid`.
- `ProductDetail` reads the id with `useParams` and finds the product.
- CSS variables in `index.css` set colors and spacing.

## Data shape

```json
{
  "id": 1,
  "name": "iPhone 18 Pro",
  "brand": "Apple",
  "category": "phones",
  "description": "A20 Pro chip with a variable aperture camera.",
  "price": 1199,
  "originalPrice": null,
  "badge": "New",
  "options": ["256GB", "512GB"],
  "optionPrices": { "256GB": 1199, "512GB": 1399 },
  "finishes": ["#1c1c1e", "#a9c4e0"],
  "specs": { "screen": "6.3 inch OLED", "chip": "A20 Pro" },
  "image": "/images/hero/18pro.jpg",
  "rating": 4.8,
  "reviewCount": 1240,
  "releaseDate": "2026-09-18"
}
```

To add a category, add products with a new `category` value and a navbar link.

## Deployment

A GitHub Actions workflow deploys the app to GitHub Pages on every push to `main`. To set up your own copy, open **Settings > Pages** and set the source to **GitHub Actions**. Set `base` in the Vite config to your repository name. Check the **Actions** tab if a deployment fails.

## What I learned

- Splitting a UI into reusable React components
- Managing state with hooks and sharing cart data through Context
- Using URL parameters to keep search, filters, and sort after a refresh
- Loading JSON data and handling loading, error, and empty states
- Saving the cart in localStorage
- Deploying a Vite app with GitHub Actions

## What's next

- Add tests for the filter and sort functions
- Build a backend for product data
- Add user login

## AI assistance

I used Claude by Anthropic as a learning aid and pair programmer. I wrote most of the code. AI drafted some components and CSS from my Figma design, which I reviewed and tested.

**AI helped with**

- Explaining state, props, effects, routing, and custom hooks
- Suggesting the folder structure and build order
- Drafting some components and CSS
- Reviewing code and explaining bugs
- Finding sample product names, prices, and specs

**I handled**

- The Figma design and page sections
- Running and testing the code
- Fixing errors and connecting the parts
- Checking changes with `npm run lint` and manual testing

## Data notice

Product prices, specs, and dates come from public coverage and might be out of date. Ratings, review counts, and two sale prices are invented for the demo. Brand and product names belong to their owners. This project has no affiliation with any brand.

## Author

Heang Hongyang, [GitHub](https://github.com/Yangggg-Coding)

## License

MIT
