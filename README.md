<div align="center">

# 🎨 Colour Palette Generator

A clean, responsive web application that generates random 5-color hex palettes and showcases curated color-theory palettes with one-click clipboard copying.

<!-- Paste your ShieldCN badges from https://shieldcn.dev/ below -->
[![HTML5](https://shieldcn.dev/badge/html5)](#)
[![CSS3](https://shieldcn.dev/badge/css3)](#)
[![JavaScript](https://shieldcn.dev/badge/javascript)](#)
[![Cloudflare Pages](https://shieldcn.dev/badge/cloudflare-pages)](#)
[![License: MIT](https://shieldcn.dev/badge/license-MIT)](#license)

**[Live Demo]()** <!-- Add your Cloudflare Pages URL inside the parentheses once deployed -->

</div>

---

## ✨ Features

- **Random Palette Generator:** Generate fresh 5-color hexadecimal palettes on demand.
- **Curated Colour Palettes:** Includes 5 ready-to-use palettes built around color harmony principles:
  - *Ocean Breeze* (Monochromatic Blue)
  - *Earthy Sunset* (Split-Complementary)
  - *Forest Mint* (Monochromatic Green)
  - *Pastel Dream* (Analogous)
  - *Vibrant Pop* (Triadic)
- **One-Click Hex Copy:** Click either the color swatch or the copy icon to copy any hex code directly to your clipboard, complete with instant green checkmark confirmation.
- **Responsive Design:** Adapts smoothly across desktop, tablet, and mobile viewports using CSS Grid and Flexbox.

---

## 🛠️ Tech Stack

- **Structure:** HTML5
- **Styling:** CSS3 (Custom Properties, Flexbox, CSS Grid, `Plus Jakarta Sans` via Google Fonts)
- **Logic:** Vanilla JavaScript (ES6+, Clipboard API, Event Delegation)
- **Icons:** Font Awesome
- **Hosting:** Cloudflare Pages

---

## 📂 Project Structure

```text
Colour-Palette/
├── index.html      # Main markup for the generator and curated palette rows
├── style.css       # Layout, gradient background, card animations, and media queries
├── script.js       # Random hex generation, DOM updates, and clipboard copy logic
└── README.md       # Project documentation
```

## 🚀 Getting Started

### Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/ShivaniDave66/Colour-Palette.git](https://github.com/ShivaniDave66/Colour-Palette.git)
   ```
2. **Navigate to the project folder:**
   ```bash
   cd Colour-Palette
   ```
3. **Open in browser:**
   Open `index.html` directly in your browser, or run it using the **Live Server** extension in VS Code.

---

## ☁️ Deployment (Cloudflare Pages)

1. Log in to the [Cloudflare Dashboard](https://dash.cloudflare.com/) and go to **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Select your repository.
3. Leave the **Build command** blank and set the **Build output directory** to `/` (root) since this is a static site.
4. Click **Save and Deploy**.

---

## 📄 License

This project is licensed under the **MIT License** see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  Created by <a href="https://github.com/ShivaniDave66"><strong>Shivani Dave</strong></a>
</div>