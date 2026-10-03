# KeyForge — Project 1

**Matt Coloma · ov2196 · CS 351**

[Open the live website](https://storage.googleapis.com/matt-coloma-cs351-lab1/Project1/index.html)

## Project overview

KeyForge is a fictional storefront selling 25 mechanical keyboards. It uses React, JSX, Bootstrap 5, custom CSS, and client-side JavaScript. Product data is stored in `src/data/products.json`.

The project runs entirely in the browser. Account forms demonstrate validation; they do not create real accounts or authenticate users. No database or payment processing is included.

## Architecture

In the source project, `src/main.jsx` mounts App. App manages the current hash route and shared shopping cart, then renders the navigation, footer, and selected view.

| View | Purpose |
|---|---|
| HomeView | Store introduction and featured keyboards |
| ShopView | Catalog, layout filters, and pagination |
| ProductDetailView | Specifications, options, quantity, and Add to Cart |
| AccountView | Sign-in validation demonstration |
| CreateAccountView | Account creation validation demonstration |
| CartView | Selected items, quantities, removal, and subtotal |

## Reusable components

- **ProductList** receives products through props and uses `.map()` to render ProductCard components.
- **ProductCard** displays product information and supports a detailed display mode.
- **Cart** receives cart items and callbacks through props and maps items into CartItem components.
- **CartItem** displays selected options, quantity, price, and controls for updating or removing an item.
- **AccountForm** shares form behavior between sign-in and account creation.
- **Navbar, Footer, and Icon** provide shared interface elements.

## State and user interactions

App stores cart items with React `useState`. Product details and cart views update that shared state through callback props.

Adding the same keyboard with the same color and switch type increases its quantity. Different options create separate cart lines. Inventory limits are checked across variants.

The cart count adds all quantities. Line totals and subtotals use cent-based arithmetic. The cart clears when the page reloads.

## Form validation

The product form checks required options and valid quantities before adding an item.

AccountForm uses controlled inputs and custom JavaScript validation for required username, password, and email fields, plus optional address and phone fields when provided. Invalid input produces field messages and an error summary. Successful submission displays demo feedback.

## Responsive design

Bootstrap provides the responsive grid and navigation styles. Product cards change from one column on small screens to two and then three columns as space increases.

The navigation displays horizontally on larger screens and uses a toggleable vertical menu on smaller screens. React state controls whether the mobile menu is open.

Custom `src/App.css` supplies the cream, charcoal, and lime theme, spacing, typography, focus styles, and additional responsive adjustments.

## Deployment

Vite builds the source into static HTML, CSS, JavaScript, and image files. Those files are hosted in the Google Cloud Storage `Project1` folder.

Hash routes such as `#shop` and `#product/1` support navigation without server-side route rewriting. Relative asset paths support deployment inside a bucket folder.

## Resources and attribution

ChatGPT/Codex assisted substantially with implementation, documentation, and testing. The Templates and other code page provides the detailed disclosure and resource references.

All product names, prices, descriptions, and ratings are fictional. Keyboard images are SVG illustrations.