# Paradise Nursery Shopping Application

Paradise Nursery is an online plant shop built with React and Redux Toolkit. Customers can browse houseplants by category, add them to a shopping cart, change quantities and see the total cost before checkout.

## Features

- **Landing page** with a full-screen background image, the company name, an About Us section and a "Get Started" button.
- **Product listing page** with 30 houseplants in five categories (Air Purifying, Aromatic Fragrant, Insect Repellent, Medicinal and Low Maintenance). Each plant shows a thumbnail, name, description and price.
- **Add to Cart** buttons that add the plant, then disable themselves once the plant is in the cart.
- **Navigation bar** on the product and cart pages with links to Home, Plants and Cart. The cart icon shows the total number of items.
- **Shopping cart page** that shows each plant's thumbnail, name, unit price and subtotal, with buttons to increase, decrease or delete items, the total cart amount, a Continue Shopping button and a Checkout button (coming soon).

## Built with

- React 18 and Vite
- Redux Toolkit and React Redux for the cart state

## Run locally

```bash
npm install
npm run dev
```

## Project files

| File | Purpose |
|---|---|
| `src/App.jsx` | Landing page and switch to the product list |
| `src/AboutUs.jsx` | About Us details for Paradise Nursery |
| `src/ProductList.jsx` | Plant catalogue, Add to Cart buttons and navigation bar |
| `src/CartItem.jsx` | Shopping cart page |
| `src/CartSlice.jsx` | Redux slice for the cart (add, remove, update quantity) |
| `src/store.js` | Redux store |
