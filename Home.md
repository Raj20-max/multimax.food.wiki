Welcome to the multimax.food wiki!

# Multimax.Food — Project Wiki

> **Project:** Multimax.Food

> **Slogan:** Delicious UX, lightning-fast orders.

---

## Table of Contents

1. Overview
2. Key Features
3. Demo / Preview
4. Installation (Local)
5. Project Structure
6. How to Use
7. Development & Contribution
8. Styling & Assets
9. Troubleshooting
10. Roadmap
11. License
12. Contact

---

## 1. Overview

**Multimax.Food** is a lightweight, responsive food-ordering website built with plain HTML, CSS and JavaScript. It's designed as a demo/production-ready front-end for restaurants or food delivery concepts, focusing on a clean UI, product menu, cart, wishlist, and order flow.

This repo contains the frontend code and sample assets to run locally or as a static GitHub Pages site.

---

## 2. Key Features

* Responsive menu grid and category filters
* Add to cart / adjust quantity
* Persistent wishlist using localStorage
* Simple client-side order flow (mock checkout)
* Product cards with image, price, rating and tags
* Easy to customize: colors, fonts, and product data

---

## 3. Demo / Preview

> **Local preview:** Run a static server (see Installation) and open `http://localhost:8000` (or use Live Server in VS Code).

> **Screenshots:** Add images to `/docs/assets/` and link them here for visual docs.

---

## 4. Installation (Local)

**Requirements:** Any modern browser. Node is optional if you use a local server.

### Quick start (static):

```bash
# clone the repo
git clone https://github.com/Raj20-max/multimax.food.git
cd multimax.food
# open index.html directly or run a static server
# python 3
python -m http.server 8000
# then open http://localhost:8000
```

### Using Live Server (VS Code):

1. Install Live Server extension.
2. Open project folder in VS Code.
3. Right-click `index.html` -> "Open with Live Server".

---

## 5. Project Structure

```
multimax.food/
├─ index.html            # Home / Menu
├─ menu.html             # Menu listing (if split)
├─ wishlist.html         # Wishlist page
├─ cart.html             # Cart & checkout
├─ styles/
│  └─ main.css
├─ scripts/
│  └─ app.js
├─ images/               # Product images
├─ docs/                 # Screenshots, design notes
└─ README.md
```

> Note: Your repo may use a single-page approach (index + sections). Update this structure if you reorganize files.

---

## 6. How to Use

### Add a product

* Add a product object in `scripts/products.js` (or wherever `products` array is defined).
* Fields: `id`, `name`, `price`, `rating`, `img`, `category`, `desc`.

### Wishlist & Cart

* Wishlist uses `localStorage` under the key `multimax_wishlist`.
* Cart uses `localStorage` under `multimax_cart`.
* When you click the heart icon, the product ID is toggled in wishlist and the UI updates.
* Cart updates quantity and recalculates totals in `app.js`.

### Common commands

* Clear wishlist: `localStorage.removeItem('multimax_wishlist')`
* Clear cart: `localStorage.removeItem('multimax_cart')`

---

## 7. Development & Contribution

Thanks for wanting to contribute! Follow these steps:

1. Fork the repo.
2. Create a feature branch: `git checkout -b feature/awesome`
3. Commit changes with clear messages.
4. Open a Pull Request and describe the change.

**Coding style:**

* Keep HTML semantic.
* Use BEM-like classes for CSS to avoid collisions.
* Keep scripts modular: one file per feature when possible (cart, wishlist, products).

**Issues & Labels**

* `bug` — functionality not working
* `enhancement` — UX / feature improvements
* `good first issue` — easy tasks for newcomers

---

## 8. Styling & Assets

* Colors are defined in `:root` variables inside `styles/main.css`. Change `--accent` to rebrand quickly.
* Place product images under `images/products/` and update paths in the product objects.

---

## 9. Troubleshooting

**White screen / blank page:**

* Check console for JS errors. Syntax error in `app.js` often halts rendering.
* Confirm correct file paths for CSS and JS in the HTML `head` / before `</body>`.

**Wishlist not persisting:**

* Ensure `localStorage` keys are consistent.
* If testing across different browsers, localStorage is per origin.

**Wishlist not showing on wishlist page:**

* Confirm the wishlist page reads `multimax_wishlist` and renders product IDs present there. Many bugs happen because different pages use different variable names.

---

## 10. Roadmap

* [ ] Server-side order persistence (Express + MongoDB)
* [ ] User auth (email / OAuth)
* [ ] Admin dashboard for product and order management
* [ ] Mobile app wrapper (React Native / Capacitor)

---

## 11. License

This repo uses the **MIT License**. Add `LICENSE` file with MIT text if not present.

---

## 12. Contact

**Maintainer:** Raj — CEO of Multimax

* GitHub: `Raj20-max` 
* Email: [multimax305@gmail.com]---

### Screenshots

---

