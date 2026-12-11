# test-2
# KINETIC — Modern Tech, Apparel & Lifestyle Objects

A responsive single-page storefront built with HTML5, Tailwind CSS (via CDN), Google Fonts (`Inter`), and vanilla JavaScript. Designed around a high-contrast `obsidian` (`#0A0A0C`) and `zinc` editorial aesthetic with interactive product filtering, quick-view modals, and a slide-out shopping bag.

## Features

- **Announcement & Sticky Navigation:** Top promotional bar (`Complimentary Express Shipping on Orders Over $150 • Series 04 Now Live`), responsive mobile menu drawer, smooth section scrolling, and a live bag counter badge.
- **Hero Showcase:** Editorial capsule header with trust metrics (`4.9★` across `14,000+` reviews, `2-Yr` studio warranty, `30-Day` risk-free trial) and a featured spotlight card for the **Aether ANC Studio Pro** with a `+ Quick Add` trigger.
- **Filterable Product Catalog (`#catalog`):** Category filter tabs (`All`, `Tech`, `Apparel`, `Accessories`) backed by an 8-item `products` array rendered dynamically into a responsive grid (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`).
- **Featured Drop Banner (`#featured`):** Dedicated Series 04 showcase for the **Monolith Storm Shell** with quick-view inspection and direct bag addition.
- **Customer Testimonials (`#reviews`):** Three-column review grid featuring verified buyers across audio, architecture, and product design.
- **Newsletter & Footer (`#newsletter`):** Email subscription form with confirmation feedback (`KINETIC10`) and multi-column navigation (`Shop`, `Support`, `Studios`).
- **Interactive Modals, Bag Drawer & Toast:** Quick-view modal (`#quickview-modal`) for product specifications, slide-out shopping bag (`#cart-drawer`) with a `$150` free express shipping progress bar, and toast notifications (`#toast`).

## Catalog Overview

| ID | Product | Category | Price | Badge |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Aether ANC Studio Pro | Tech | $320 | Bestseller |
| 2 | Chrono Minimalist GMT | Accessories | $245 | New |
| 3 | Monolith Storm Shell | Apparel | $285 | Series 04 |
| 4 | Pulse Mechanical Key 65 | Tech | $195 | Limited |
| 5 | AeroKnit Heavyweight Hoodie | Apparel | $135 | Core |
| 6 | Vector Ballistic Sling | Accessories | $115 | Bestseller |
| 7 | Flux MagSafe Desk Dock | Tech | $110 | New |
| 8 | Kinetic Pace Cargo Pant | Apparel | $165 | Series 04 |

## Tech Stack

- **Markup:** Semantic HTML5 (`scroll-smooth`)
- **Styling:** Tailwind CSS (CDN script with custom `Inter` font family and `obsidian`, `charcoal`, `ash`, and `accent` color tokens)
- **Interactivity:** Vanilla JavaScript (`products` data array, `activeCategory` and `cart` state variables, and DOM rendering functions)
- **Media & Fallbacks:** Unsplash photography URLs with `placehold.co` `onerror` fallbacks

## Getting Started

1. Save `index.html` in the root folder of your project.
2. Open `index.html` directly in any modern web browser, or serve the folder with a local static server (such as `npx serve` or VS Code Live Server).
