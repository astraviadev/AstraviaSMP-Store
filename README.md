<div align="center">

<br/>

```
  █████╗ ███████╗████████╗██████╗  █████╗ ██╗   ██╗██╗ █████╗ 
 ██╔══██╗██╔════╝╚══██╔══╝██╔══██╗██╔══██╗██║   ██║██║██╔══██╗
 ███████║███████╗   ██║   ██████╔╝███████║██║   ██║██║███████║
 ██╔══██║╚════██║   ██║   ██╔══██╗██╔══██║╚██╗ ██╔╝██║██╔══██║
 ██║  ██║███████║   ██║   ██║  ██║██║  ██║ ╚████╔╝ ██║██║  ██║
 ╚═╝  ╚═╝╚══════╝   ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝  ╚═══╝  ╚═╝╚═╝  ╚═╝
                          S T O R E
```

**A premium dark glassmorphism design system for AstraviaSMP's web store**

[![Design by](https://img.shields.io/badge/Design%20by-RELLMC%20%26%20KYROZX-A78BFA?style=flat-square)](https://github.com/astraviadev)
[![License](https://img.shields.io/badge/License-MIT-4ADE80?style=flat-square)](#license)
[![Status](https://img.shields.io/badge/Status-In%20Development-F97316?style=flat-square)](#)
[![Live Preview](https://img.shields.io/badge/Live-store.astravia.my.id-22C55E?style=flat-square)](https://store.astravia.my.id)

<br/>

</div>

---

## ✦ Overview

AstraviaSMP Store is a web storefront for the **AstraviaSMP** Minecraft community, built on a bespoke dark glassmorphism design system. The store features rank purchases, premium item listings, and a seamless player experience — all wrapped in a sophisticated, gaming-first aesthetic.

> **Design System authored by:** `RELLMC` & `KYROZX`

---

## ✦ Design System Highlights

| Feature | Detail |
|---|---|
| **Visual Style** | Dark glassmorphism with translucent surfaces |
| **Primary Colors** | Deep Navy `#0A0C14` · Charcoal `#0A0C1E` |
| **Accent Colors** | Green `#4ADE80` · Purple `#A78BFA` · Orange `#F97316` |
| **Typography** | System font stack · 56px display → 12px caption hierarchy |
| **Border Radius** | `999px` pill buttons · `28px` cards |
| **Spacing Base** | 4px grid system |
| **Grid** | 3-col desktop · 2-col tablet · 1-col mobile |

---

## ✦ Rank Tier Color System

| Rank | Color | Hex |
|---|---|---|
| 🟢 AWAL | Bright Green | `#4ADE80` |
| 🔵 CITY / COUNCIL | Blue | `#4A5068` |
| 🟣 OFFICIAL | Purple | `#A78BFA` |
| 🟠 WAR / ELITE | Warm Orange | `#F97316` |
| 🟡 ROYAL | Amber | `#EAB308` |
| 🟩 RICH | Lime Green | `#84CC16` |

---

## ✦ File Structure

```
AstraviaSMP-Store/
├── design.md          # Full design system documentation
├── README.md          # This file
├── index.html         # Store homepage (coming soon)
├── assets/
│   ├── css/
│   ├── js/
│   └── img/
└── ranks/             # Individual rank pages
```

---

## ✦ Design Principles (Quick Reference)

```
✅ DO                              ❌ DON'T
────────────────────────────────   ────────────────────────────────
Use 4px spacing scale strictly     Invent arbitrary spacing values
Glassmorphic card backgrounds      Hard opaque backgrounds on cards
Pill-shaped buttons (999px)        Sharp corners on interactive UI
Semantic colors per rank tier      Use one color for all ranks
System font stack only             Import web fonts (performance!)
Layer shadows subtly               Overdo shadow drama
WCAG AA contrast on all text       Rely on color alone for meaning
```

---

## ✦ Component Tokens

```css
/* Core surfaces */
--surface-card:    rgba(255, 255, 255, 0.55);
--surface-nav:     rgba(240, 242, 247, 0.72);
--surface-input:   rgba(255, 255, 255, 0.75);

/* Base colors */
--color-primary:   #0A0C14;
--color-bg:        #0A0C1E;

/* Accents */
--accent-green:    #4ADE80;
--accent-purple:   #A78BFA;
--accent-orange:   #F97316;
--accent-lime:     #84CC16;

/* Text */
--text-primary:    #0A0C14;
--text-secondary:  #8892A8;
--text-tertiary:   #4A5068;

/* Borders */
--border-subtle:   rgba(10, 12, 30, 0.1);
--border-green:    rgba(34, 197, 94, 0.25);

/* Shadows */
--shadow-card:     rgba(10, 12, 30, 0.1) 0px 8px 32px 0px,
                   rgba(10, 12, 30, 0.06) 0px 2px 8px 0px,
                   rgba(255, 255, 255, 0.8) 0px 1px 0px 0px inset;
--shadow-btn:      rgba(10, 12, 30, 0.2) 0px 2px 8px 0px,
                   rgba(255, 255, 255, 0.12) 0px 1px 0px 0px inset;
```

---

## ✦ Responsive Breakpoints

| Breakpoint | Width | Card Grid | Container Padding |
|---|---|---|---|
| Mobile | 320–639px | 1 column | 16px |
| Tablet | 640–1023px | 2 columns | 20px |
| Desktop | 1024–1439px | 3 columns | 24px |
| Large Desktop | 1440px+ | 3 columns (max-width) | 24px |

---

## ✦ Live Preview

> 🌐 **[store.astravia.my.id](https://store.astravia.my.id)**

To run locally:

```bash
# Clone the repo
git clone https://github.com/astraviadev/AstraviaSMP-Store.git
cd AstraviaSMP-Store

# Open in browser (no build step needed for static)
open index.html
# or use a local server:
npx serve .
```

---

## ✦ Contributing

This is a closed design project by the Astravia team. If you'd like to suggest changes, open an [Issue](https://github.com/astraviadev/AstraviaSMP-Store/issues) or contact the designers directly.

---

## ✦ Credits

| Role | Person |
|---|---|
| UI/UX Design | `RELLMC` |
| UI/UX Design | `KYROZX` |
| Project | AstraviaSMP |

---

## ✦ License

This design system is released under the **MIT License** — feel free to reference for inspiration, but please don't directly resell or redistribute as your own.

---

<div align="center">

Made with ❤️ for the **AstraviaSMP** community

</div>
