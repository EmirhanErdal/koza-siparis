# Koza Sipariş

**A mobile ordering app for the hotel, restaurant and café customers of a food importer.** Customers browse the full catalog, reorder their usual items in one tap, follow the delivery truck, and check invoices and their account balance.

![Koza Sipariş on desktop, shown in a phone frame](docs/screenshots/desktop-frame.webp)

**Live demo:** https://perabayt.github.io/koza-siparis/ (open on a phone for the full-screen app, or scan the QR code on desktop)
**Corporate site concept:** https://perabayt.github.io/koza-gida/

## What it does

- **Home.** Next delivery window with an order cut-off countdown, progress toward the minimum order amount, monthly offers from the company magazine, and a sales-rep contact card.
- **Catalog.** Browse by category or brand, search by product, brand or product code, with real product photos.
- **One-tap reorder.** "Her zamankiler" fills the cart with the customer's usual items.
- **Cart by temperature.** Lines are grouped as frozen, chilled or dry, the way the warehouse picks them. Includes quantity steppers and the total with VAT.
- **Orders.** Live delivery tracking on a route map, delivered orders with reorder, and an invoices tab.
- **Account.** Branch switcher for multi-location customers and the account balance.
- Installable: an add-to-home-screen prompt, a service worker, and haptic feedback on supported phones.
- On desktop the app runs inside a phone frame, next to a QR code that opens it on a phone.

## Tech

- React 19, TypeScript, Vite
- Framer Motion for transitions, lucide-react icons, `qrcode`
- Fraunces, Inter and Jost, self-hosted through Fontsource
- PWA: web app manifest and service worker
- Catalog images converted to WebP in two sizes

## Screens

Home, catalog, cart and order tracking:

![Mobile screens](docs/screenshots/mobile-screens.webp)

## Notes

- Prototype, not an official Koza Gıda product. Product names and photos come from Koza Gıda's public website. Customers, prices, stock, orders and invoices are sample data, and there is no backend.
- This repository contains the production build served by GitHub Pages. The source code is kept in a private repository.

---

© 2026 Emirhan Erdal · [emirhanerdal.com](https://emirhanerdal.com)
