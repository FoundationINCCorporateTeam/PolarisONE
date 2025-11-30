# PolarisONE

**AI-Powered Roblox Management Platform** — By Astroyds

A premium, production-ready frontend website featuring a newsroom aesthetic with modern cinematic UI. Built with HTML5, vanilla JavaScript (ES6+), and TailwindCSS.

![PolarisONE](assets/og-image.svg)

---

## 🚀 Quick Start

### Running Locally

Simply open `index.html` in your browser. No build process required.

For a better development experience with live reload:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (npx)
npx serve

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

---

## 📁 Project Structure

```
PolarisONE/
├── index.html                    # Home page
├── solutions.html                # Solutions overview
├── pricing.html                  # Pricing tiers
├── enterprise.html               # Enterprise contact
├── features/
│   ├── index.html                # Features landing
│   ├── ai-application-centers.html
│   ├── rank-centers.html
│   ├── ai-training-centers.html
│   ├── ai-in-game-analytics.html (Coming Soon)
│   ├── ai-moderation.html        (Coming Soon)
│   └── ai-customer-support.html
├── css/
│   └── styles.css                # Custom styles (1200+ lines)
├── js/
│   └── app.js                    # Interactive behaviors
├── assets/
│   ├── favicon.svg               # Site favicon
│   ├── logo.svg                  # Full logo
│   └── og-image.svg              # Open Graph image
└── README.md                     # This file
```

---

## 🎨 Design System

### Typography

| Role      | Font              | Fallbacks                         |
|-----------|-------------------|-----------------------------------|
| Headlines | Playfair Display  | Georgia, Times New Roman, serif   |
| Body      | Inter             | system-ui, Segoe UI, sans-serif   |

Fonts are loaded via Google Fonts CDN with `display=swap` for optimal performance.

### Color Palette

| Token           | Vintage Mode       | Sleek Mode        |
|-----------------|--------------------|--------------------|
| Paper           | `#f5f2eb`          | `#0f0f14`          |
| Charcoal        | `#1a1a1a`          | `#ffffff`          |
| Sepia           | `#8b7355`          | `#00d4ff`          |
| Accent (Cyan)   | `#00d4ff`          | `#00d4ff`          |
| Polaris Blue    | `#3a7bd5`          | `#3a7bd5`          |

### CSS Variables

All design tokens are available as CSS custom properties:

```css
--color-paper, --color-charcoal, --color-accent
--font-headline, --font-body
--text-xs through --text-6xl (fluid typography)
--space-1 through --space-24
--shadow-sm, --shadow-md, --shadow-lg, --shadow-glow
--transition-fast, --transition-base, --transition-slow
```

---

## ✨ Features

### Visual Effects

- **Paper Texture**: SVG noise overlay for tactile feel
- **Vignette**: Radial gradient for cinematic edges
- **Film Grain**: Animated noise with mix-blend-mode
- **Parallax**: Subtle depth on scroll (respects reduced motion)
- **Typewriter**: Character-by-character text reveal
- **Ink Reveal**: Gradient sweep animation
- **SVG Line Draw**: Stroke-dashoffset animations

### Mode Toggle

Toggle between **Vintage Mode** (warm, paper-like) and **Sleek Mode** (dark, modern). Preference is saved to localStorage.

### Animations

- Scroll-triggered reveals using IntersectionObserver
- Staggered children animations
- Counter animations for statistics
- Pure CSS transitions where possible
- JavaScript only for intersection observers and modals

### Accessibility

- Semantic HTML5 structure
- ARIA labels and roles
- Skip link for keyboard navigation
- Focus-visible styling
- `prefers-reduced-motion` support
- Alt text for all images

---

## 📦 Dependencies

| Dependency    | Version | CDN                                     |
|---------------|---------|------------------------------------------|
| TailwindCSS   | Latest  | cdn.tailwindcss.com                      |
| Playfair Display | Latest | fonts.googleapis.com                   |
| Inter         | Latest  | fonts.googleapis.com                     |

**No build tools required.** All dependencies are loaded via CDN.

---

## 🔧 Customization

### Adding New Pages

1. Copy an existing HTML file as a template
2. Update breadcrumb navigation
3. Update JSON-LD structured data
4. Update navigation links

### Modifying Theme

Edit CSS variables in `/css/styles.css`:

```css
:root {
  --color-accent: #00d4ff;  /* Change primary accent */
  --font-headline: 'Your Font', serif;
}
```

### Adding Animations

Add animation classes to elements:

```html
<div class="fade-in">Fades in on scroll</div>
<div class="fade-in-left">Slides from left</div>
<div class="stagger-children">
  <div>Child 1</div>
  <div>Child 2</div>
</div>
```

---

## ♿ Accessibility Summary

| Criteria                    | Status |
|-----------------------------|--------|
| Semantic HTML               | ✅     |
| Keyboard Navigation         | ✅     |
| Screen Reader Support       | ✅     |
| Color Contrast (WCAG AA)    | ✅     |
| Focus Indicators            | ✅     |
| Reduced Motion Support      | ✅     |
| ARIA Labels                 | ✅     |
| Skip Links                  | ✅     |

### Lighthouse Targets

- **Accessibility**: ≥ 90
- **Performance**: ≥ 70 (mobile)

---

## 📄 Structured Data

All pages include JSON-LD for:

- **Organization**: Company information
- **BreadcrumbList**: Navigation hierarchy

Example:

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "PolarisONE",
  "description": "AI-powered management platform for Roblox",
  "url": "https://polarisone.com"
}
```

---

## 🖼️ Assets

| File          | Purpose                    |
|---------------|----------------------------|
| favicon.svg   | Browser tab icon           |
| logo.svg      | Full horizontal logo       |
| og-image.svg  | Social media preview       |

Placeholder images use [Placehold.co](https://placehold.co) with brand colors.

---

## 🌐 Browser Support

| Browser          | Support |
|------------------|---------|
| Chrome 80+       | ✅      |
| Firefox 75+      | ✅      |
| Safari 13+       | ✅      |
| Edge 80+         | ✅      |

CSS fallbacks are provided for:
- `backdrop-filter`
- `mask-image`
- CSS Grid

---

## 📝 License

© 2024 PolarisONE by Astroyds. All rights reserved.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test across browsers
5. Submit a pull request

---

Built with ❤️ by the PolarisONE team