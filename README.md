# E-commerce Store

A complete full-stack **E-commerce Store** web application built with **HTML, CSS, JavaScript**, **Node.js + Express.js**, and **SQLite**.

## Features

- **Modern & Responsive Frontend**: Clean product cards, category showcase, search/filter/sort catalog, product details page with specs and quantity selector, shopping cart, checkout, and order history.
- **Full REST API**: Express.js API endpoints for products, authentication, shopping cart, and orders.
- **SQLite Persistence**: Built-in `node:sqlite` (`DatabaseSync`) storing users, products, cart items, orders, order line items, and HTTP sessions (`data/store.db`).
- **Secure Session Authentication**: `bcryptjs` password hashing, `express-session` backed by SQLite with `HttpOnly` & `SameSite=Lax` cookies, session regeneration on login/register, and automatic guest-cart merging on sign-in.
- **Input Validation & Atomic Checkout**: Server-side validation on all inputs and atomic SQLite transactions for order placement and stock decrement.
- **Pre-seeded Sample Products**: 8 curated products across Audio, Workspace, Wearables, Home & Living, and Carry & Travel with crisp local SVG product artwork.

## Project Structure

```text
.
├── data/                       # Created automatically; stores store.db
├── public/                     # Frontend static files
│   ├── css/styles.css          # Responsive design system & styles
│   ├── images/products/*.svg   # Sample product images
│   ├── js/
│   │   ├── api.js              # Shared API client, navbar & toast helpers
│   │   ├── auth.js             # Login & registration form handlers
│   │   ├── cart.js             # Cart quantity controls & checkout form
│   │   ├── home.js             # Home page categories & featured products
│   │   ├── orders.js           # Order history rendering
│   │   ├── product.js          # Product details & quantity selection
│   │   └── products.js         # Catalog search, category filter & sort
│   ├── index.html              # Home page
│   ├── products.html           # Products catalog page
│   ├── product.html            # Product details page
│   ├── cart.html               # Shopping cart & checkout page
│   ├── orders.html             # Order history page
│   ├── login.html              # User login page
│   └── register.html           # User registration page
├── src/
│   ├── middleware/
│   │   ├── auth.js             # Session user loader & requireAuth guard
│   │   └── validate.js         # Request input validation helpers
│   ├── routes/
│   │   ├── auth.js             # /api/auth/* routes
│   │   ├── cart.js             # /api/cart/* routes
│   │   ├── orders.js           # /api/orders/* routes
│   │   └── products.js         # /api/products/* routes
│   ├── services/
│   │   └── cartService.js      # Shared cart totals, queries & guest-to-user merge
│   ├── app.js                  # Express application setup
│   ├── db.js                   # SQLite schema & sample product seeding
│   └── sessionStore.js         # SQLite-backed express-session store
├── tests/
│   └── api.test.js             # Automated end-to-end API & database tests
├── package.json
├── server.js                   # Server entrypoint
└── README.md
```

## Prerequisites

- **Node.js v22.5+** (tested on Node v26.13.1, which includes built-in `node:sqlite`)
- **npm**

## Installation & Running Locally (VS Code / Antigravity Terminal)

1. Open the project folder in **VS Code** or **Antigravity**.
2. Open the integrated terminal (`Ctrl + \``).
3. Install dependencies:

   ```bash
   npm install
   ```

   *(Note: On Windows PowerShell, if `npm` script execution is restricted by ExecutionPolicy, run `npm.cmd install`.)*

4. Start the server:

   ```bash
   npm start
   ```

   Or run in watch mode during development:

   ```bash
   npm run dev
   ```

5. Open your browser and visit:

   ```text
   http://localhost:3000
   ```

## Running Automated Tests

```bash
npm test
```

## REST API Endpoints

### Auth
- `POST /api/auth/register` — Register a new user (`name`, `email`, `password`)
- `POST /api/auth/login` — Sign in with `email` and `password`
- `POST /api/auth/logout` — Destroy the current session
- `GET /api/auth/me` — Get currently authenticated user (or `null`)

### Products
- `GET /api/products` — List products (supports `?category=`, `?search=`, `?featured=true`, `?sort=price_asc|price_desc|name_asc|newest`)
- `GET /api/products/categories` — List categories with item counts
- `GET /api/products/:id` — Get full product details and related products

### Cart
- `GET /api/cart` — Fetch cart items and totals
- `POST /api/cart` — Add item to cart (`productId`, `quantity`)
- `PATCH /api/cart/:itemId` — Update item quantity (`quantity`; `0` removes item)
- `DELETE /api/cart/:itemId` — Remove item from cart
- `DELETE /api/cart` — Clear cart

### Orders *(Authentication Required)*
- `POST /api/orders` — Place an order (`fullName`, `address`, `city`, `postalCode`, `country`)
- `GET /api/orders` — List authenticated user's order history
- `GET /api/orders/:id` — Get details for a specific order
