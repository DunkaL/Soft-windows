# Soft-windows

**Landing page for a company manufacturing and installing soft windows from PVC film** for
gazebos, verandas, terraces, cafes and restaurants.

[![Demo](https://img.shields.io/badge/🌐_Live_Demo-https://dunkal.github.io/Soft--windows/-brightgreen?style=for-the-badge)](https://dunkal.github.io/Soft-windows/)

---

## 📸 Screenshots

<details>
<summary><strong>🖼 Click to expand screenshots</strong></summary>

### Main page

![Main page](screenshot.png)

<details>
<summary><strong>📱 Additional screens (click to expand)</strong></summary>
</details>

</details>

---

## 🛠 Technologies

### Frontend

| Technology                     | Purpose                                                 |
| ------------------------------ | ------------------------------------------------------- |
| **HTML5**                      | Semantic markup, Open Graph, Schema.org                 |
| **CSS3**                       | Flexbox, Grid, CSS Variables, Media Queries, Animations |
| **Vanilla JavaScript (ES6+)**  | Modular architecture, no frameworks                     |

### Libraries & Plugins

| Library              | Version | Usage                                             |
| -------------------- | ------- | ------------------------------------------------- |
| **GSAP (TweenMax)**  | 3.x     | Smooth animations, parallax, scroll triggers      |
| **Winwheel.js**      | 1.x     | Interactive "Wheel of Fortune" with prizes        |
| **IcoMoon**          | —       | Custom icon font                                  |
| **Blazy / LazyLoad** | —       | Lazy image loading (data-src)                     |

### Fonts

- **Roboto** (400, 700, 900) — main font
- **Roboto Slab** (700) — headings
- **IcoMoon** — UI icons

### Optimization & Quality

- CSS (`style.min.css`) and JS (`script.min.js`) minification
- WebP / optimized JPEG/PNG
- `font-display: swap` for web fonts
- Lazy-loading images (`b-lazy` class)
- Responsive images (separate src for desktop/mobile)
- Semantic markup, accessibility (ARIA, alt, labels)

### Development Tools

- Vanilla JS modular system (IIFE / Webpack-like bundle in `script.min.js`)
- No Node.js / package managers — pure static project

## 📁 Project Structure

```
Soft-windows/
├── index.html              # Main page
├── screenshot.png          # Screenshot for README
├── source code.zip         # Source files
├── css/
│   ├── style.css           # Source styles
│   └── style.min.css       # Minified styles (production)
├── js/
│   ├── script.min.js       # Minified bundle (production)
│   ├── TweenMax.min.js     # GSAP animations
│   └── Winwheel.min.js     # Wheel of fortune
├── img/                    # All images (optimized)
│   ├── products/           # Products
│   ├── services/           # Services
│   ├── instruction/        # Instructions
│   ├── koleso/             # Wheel of fortune assets
│   └── ...                 # Other sections
└── font/                   # Web fonts (woff2, woff, ttf, svg)
    ├── Roboto-*.woff2
    ├── RobotoSlab-*.woff2
    └── icomoon.*
```

---

## 📄 License

All rights to content (texts, images, brand) belong to their respective
owners.