# 🛒 Amazon Shopping Website Clone

[![HTML](https://img.shields.io/badge/HTML-56.5%25-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-36.1%25-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-7.4%25-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A pixel-faithful front-end clone of the Amazon.com homepage, built from scratch using pure HTML, CSS, and vanilla JavaScript — no frameworks, no libraries, just clean hand-written code.

> ⚠️ **Disclaimer:** This project is built purely for **educational and portfolio purposes**. It is not affiliated with, endorsed by, or associated with Amazon.com, Inc. in any way. All product images and brand assets belong to their respective owners.

---

## 📑 Table of Contents

- [Overview](#overview)
- [Live Demo](#live-demo)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [File Structure](#file-structure)
- [Getting Started](#getting-started)
- [Key Sections](#key-sections)
- [Future Enhancements](#future-enhancements)
- [Author](#author)
- [License](#license)

---

## Overview

This project replicates the look and feel of Amazon's main shopping page, covering everything from the sticky navigation header down to the multi-column footer. It was built to practise real-world front-end layout techniques including Flexbox positioning, CSS-driven sidebar animations, and JavaScript-powered carousels — all without any external UI frameworks.

---

## 🔗 Live Demo

> *(Add your GitHub Pages / Vercel / Netlify link here once deployed)*

To deploy instantly with GitHub Pages:
1. Go to your repository **Settings → Pages**.
2. Set source to `main` branch, `/ (root)` folder.
3. Your site will be live at `https://<your-username>.github.io/Amazon-shopping-website-clone-/`.

---

## ✨ Features

- **Sticky Navigation Header** — logo, delivery location indicator, category search bar, language selector, account dropdown, and cart icon.
- **Animated Sidebar Menu** — slide-in hamburger menu with categorised navigation links (Digital Content & Devices, Shop By Department, Programs & Features).
- **Sign-In Dropdown** — hover-triggered panel showing Your Lists and Your Account sections.
- **Hero Image Slider** — auto/manual image carousel in the main banner area.
- **Product Category Grid** — browsable cards for Gaming Accessories, Shop By Category, Amazon Basics, Valentine's Day, Electronics, TVs, Easy Returns, Activity Trackers, Men's Clothing, Gaming Merchandise, Pet Supplies, Fitness, Strip Lights, Toys, and Kindle E-Readers.
- **Scrollable Product Carousels** — three horizontally scrollable product rows (Popular in Wireless, Popular in PC, Top Sellers in Books) with left/right navigation arrows.
- **Promotional Banner** — "Sign up for the Best Experience" call-to-action block.
- **Full Footer** — four-column link table (Get to Know Us, Make Money with Us, Amazon Payment Products, Let Us Help You) with a Back to Top button.
- **Font Awesome Icons** — search, cart, map marker, chevrons, and more via Font Awesome 6.2.

---

## 💻 Tech Stack

| Technology   | Version / Notes              | Usage                               |
|--------------|------------------------------|-------------------------------------|
| HTML5        | Semantic markup              | Page structure and content          |
| CSS3         | Flexbox, custom properties   | Layout, styling, animations         |
| JavaScript   | Vanilla ES6                  | Sliders, sidebar toggle, dropdowns  |
| Font Awesome | 6.2.0 (CDN)                  | Icons throughout the UI             |

---

## 📁 File Structure

```
Amazon-shopping-website-clone-/
│
├── index.html               # Main page — full Amazon homepage layout
├── style.css                # All custom styles and layout rules
├── app.js                   # Vanilla JS: sliders, sidebar, dropdowns
│
└── images/                  # All product and UI images
    ├── logo.png
    ├── usflag.jpg
    ├── banner.jpg
    ├── amazon basics.jpg
    ├── ga1.jpg – ga4.jpg           # Gaming Accessories
    ├── sc1.jpg – sc4.jpg           # Shop By Category
    ├── cm1.jpg – cm4.jpg           # Comfy Styles for Men
    ├── gm1.jpg – gm4.jpg           # Gaming Merchandise
    ├── pinter1.jpg – pinter15.jpg  # Wireless Products carousel
    ├── pc2.jpg – pc15.jpg          # PC Products carousel
    ├── b1.jpg – b10.jpg            # Books carousel
    └── ...                         # Other category images
```

---

## 🚀 Getting Started

No build tools or dependencies required — just open the file in your browser.

### Option 1 — Open Locally

```bash
# Clone the repository
git clone https://github.com/M-Mujtaba-Motiwala/Amazon-shopping-website-clone-.git

# Navigate into the project folder
cd Amazon-shopping-website-clone-

# Open in your browser
# Windows:
start index.html

# macOS:
open index.html

# Linux:
xdg-open index.html
```

### Option 2 — Use Live Server (Recommended)

If you have VS Code with the [Live Server extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer):

1. Open the project folder in VS Code.
2. Right-click `index.html` → **Open with Live Server**.
3. The page will open at `http://127.0.0.1:5500/`.

---

## 🗂️ Key Sections

| Section | Description |
|---|---|
| **Header (`.first`)** | Logo, delivery location, search bar with category dropdown, account menu, cart |
| **Sub-header (`.second`)** | Hamburger menu trigger, nav links (Today's Deal, Customer Service, etc.), promo text |
| **Sidebar (`.sidebar`)** | Hidden slide-in menu with three grouped category lists |
| **Sign-in Dropdown (`.hdn-sign`)** | Two-column hover panel for account and list management |
| **Hero Container (`.container`)** | Product grid cards + hero banner image slider |
| **Product Carousels (`.slide-sec`)** | Three scrollable product rows — Wireless, PC, and Books |
| **Mid-page Product Grids** | Category cards — wearables, clothing, gaming merch, pets, fitness, and more |
| **Footer (`.footer`)** | Back-to-top button + four-column informational link table |

---

## 🔮 Future Enhancements

- [ ] Make the site fully responsive for mobile and tablet viewports.
- [ ] Add a functional search bar with live product filtering.
- [ ] Implement a working cart with item count and total price.
- [ ] Add product detail pages with client-side routing.
- [ ] Integrate a mock login/signup flow.
- [ ] Replace static images with a dynamic product API (e.g., FakeStore API).
- [ ] Add a dark mode toggle.

---

## 👤 Author

**Muhammad Mujtaba Motiwala**
- GitHub: [@M-Mujtaba-Motiwala](https://github.com/M-Mujtaba-Motiwala)

---

## 📄 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT) — free to use, modify, and distribute for personal and educational purposes.
