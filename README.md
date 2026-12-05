<!-- ============================================================
     PROJECT HEADER
     Recruiters spend ~30 seconds here. Make it count.
     ============================================================ -->

<div align="center">

# Deeksha Udayasankar — Experience Intelligence Portfolio

**A zero-dependency, interactive UI/UX designer portfolio exploring the intersection of usability, visual craft, and intelligent systems.**

[![Repo Size](https://img.shields.io/github/repo-size/Bilalyzr/Deeksha-portfolio)](https://github.com/Bilalyzr/Deeksha-portfolio)
[![Last Commit](https://img.shields.io/github/last-commit/Bilalyzr/Deeksha-portfolio?branch=main)](https://github.com/Bilalyzr/Deeksha-portfolio/commits/main)
[![Languages](https://img.shields.io/github/languages/top/Bilalyzr/Deeksha-portfolio)](https://github.com/Bilalyzr/Deeksha-portfolio)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

[**Report Bug**](https://github.com/Bilalyzr/Deeksha-portfolio/issues/new?labels=bug) · [**Request Feature**](https://github.com/Bilalyzr/Deeksha-portfolio/issues/new?labels=enhancement)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🔍 Overview

### The Problem
Many designer portfolios rely on heavy frameworks, third-party animation libraries, or external CSS CDNs that slow down initial load, introduce runtime dependencies, and feel like static templates rather than crafted product experiences.

### The Solution
This portfolio is built entirely with vanilla HTML, CSS, and JavaScript—delivering a dark-mode, glassmorphic **Experience Intelligence** showcase with custom hardware-accelerated interactions, a 3D navigation cube, an interactive orbital design framework dial, and a 3D layered UI/UX stack without any build step or external JS/CSS framework dependencies.

### Highlights
- ⚡ **Zero build dependencies** — pure HTML5, CSS3, and vanilla ES6+ JavaScript (only Google Fonts `Space Grotesk` & `Inter` loaded externally)
- 🎨 **Self-contained utility layer** — custom `tw-compat.css` replaces the Tailwind CDN with 399 lines of hand-written CSS utilities
- 🧩 **9+ custom interactive modules** orchestrated cleanly inside `script.js`

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎬 **Interactive Name Preloader** | Custom curtain reveal animation for *Deeksha Udayasankar — UI / UX Designer* on initial load |
| 🌌 **Particle Network & Cursor Aura** | Cursor-reactive constellation `<canvas>` (`#particle-network`), pointer aura glow, and top scroll-progress bar |
| 🧊 **3D CSS Nav Cube & Contact Stack** | Rotating 6-face 3D UI/UX cube in the sticky header and an interactive 3-layer 3D tilt stack (*01 Wireframe*, *02 Visual Craft*, *03 UX Logic*) in Contact |
| 🛸 **Orbital Framework Dial** | Interactive *Discover → Define → Design → Deliver* framework with synchronized SVG orbital progress ring (desktop) and card switcher (mobile) |
| 🃏 **Spotlight Cards, 3D Swap & Carousel** | Mouse-tracking spotlight grid, magnetic spring buttons, 3D depth card stack swapper, and glide exploration carousel |
| 📱 **Responsive Navigation** | Adaptive sticky header with mobile hamburger drawer (`#nav-toggle` / `#mobile-menu`) |

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **Markup** | Semantic HTML5, inline SVG icons & SVG favicon |
| **Styling** | Custom CSS3 (`style.css`), hand-written utility classes (`tw-compat.css`), CSS 3D transforms & glassmorphism |
| **Interactivity** | Vanilla JavaScript (`script.js` with `defer`), HTML5 `<canvas>`, `IntersectionObserver` |
| **Typography** | Google Fonts — `Space Grotesk` (display) & `Inter` (body) |
| **Hosting / VCS** | Git & GitHub (static-host ready) |

---

## 🏗 Architecture

```mermaid
flowchart LR
    A[index.html] --> B[style.css]
    A --> C[tw-compat.css]
    A --> D[script.js]
    D --> E[Preloader & Scroll Reveal]
    D --> F[Particle Canvas & Cursor Aura]
    D --> G[Orbital Framework & Carousel]
    D --> H[3D Tilt Stack & Magnet Buttons]
```

**Key design decisions:**
- **Why `tw-compat.css` instead of the Tailwind CDN?** Replacing `cdn.tailwindcss.com` with a minimal, hand-written utility stylesheet eliminates render-blocking third-party script execution and keeps styling predictable offline and in production.
- **Why zero-framework vanilla JS?** A single deferred `script.js` keeps the bundle lightweight, avoids build tooling overhead, and gives direct control over `requestAnimationFrame` loops, pointer coordinates, and `IntersectionObserver` thresholds.

---

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Edge, Firefox, or Safari)
- [Git](https://git-scm.com/) (to clone the repository)
- Optional: any local static server (e.g., VS Code **Live Server**, `npx serve`, or Python `http.server`)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Bilalyzr/Deeksha-portfolio.git
cd Deeksha-portfolio

# 2. Serve locally (pick any option)
python -m http.server 8080
# or: npx serve .
```

Then open `http://localhost:8080` in your browser (or open `index.html` directly).

### Environment Variables

No environment variables or `.env` configuration are required — this is a 100% client-side static site.

---

## 💻 Usage

Navigate through the sections via the sticky top bar, mobile drawer, or smooth scrolling:

1. **Hero (`#hero`)** — Introduction and quick links to **View Work** (`#projects`) and **Explore Philosophy** (`#philosophy`)
2. **Experience Intelligence (`#philosophy`)** — Core design philosophy
3. **Expertise (`#expertise`)** — Interactive mouse-tracking spotlight cards
4. **Framework (`#framework`)** — Clickable orbital dial / detail card across design phases
5. **Projects (`#projects`) & Gallery (`#gallery`)** — Featured work and interactive 3D depth card swapper
6. **Future (`#future`)** — Interactive exploration carousel and staggered opportunity list
7. **About (`#about`) & Contact (`#contact`)** — Interactive 3D UI/UX layer stack and direct social/email channels

---

## 📁 Project Structure

```
Deeksha-portfolio/
├── index.html       # Main semantic markup & section layouts (preloader through contact)
├── style.css        # Core theme, animations, glassmorphism, 3D cube & 3D stack styles
├── tw-compat.css    # Hand-written CSS utility classes replacing the Tailwind CDN
├── script.js        # Deferred runtime engine (preloader, particles, orbital dial, 3D tilt, carousel)
└── README.md        # Project documentation
```

---

## 🧪 Testing

This project has no automated test suite. To verify changes manually:

1. Serve the project locally and inspect **Desktop** and **Mobile** viewports in browser DevTools.
2. Verify there are zero console errors and all interactive components respond smoothly (preloader dismiss, orbital dial switching, 3D card swap, carousel prev/next, mobile menu toggle, and 3D contact stack tilt).

---

## 📦 Deployment

Because the site consists solely of static assets (`index.html`, `style.css`, `tw-compat.css`, `script.js`), it can be deployed directly to any static host with no build command:

- **GitHub Pages**: Enable Pages on the `main` branch (`/` root) in repository **Settings → Pages**.
- **Vercel / Netlify / Cloudflare Pages**: Connect the repository with no build command and output directory set to `.`.

---

## 🗺 Roadmap

- [x] Preloader name reveal & hardware-anchored scroll reveals
- [x] Plain-CSS refactor (`tw-compat.css`) removing Tailwind CDN dependency
- [x] 3D CSS navigation cube & interactive 3D contact layer stack
- [ ] Populate full case-study pages for featured projects
- [ ] Replace placeholder contact email/social handles with final production links

See [open issues](https://github.com/Bilalyzr/Deeksha-portfolio/issues) for the full list.

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "feat: add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

No license file is currently included in this repository. All rights reserved unless a `LICENSE` file is added.

---

## 📬 Contact

**Deeksha Udayasankar** — UI / UX Designer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com)
[![Behance](https://img.shields.io/badge/Behance-1769FF?style=flat&logo=behance&logoColor=white)](https://behance.net)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:deeksha@example.com)

Project Link: [https://github.com/Bilalyzr/Deeksha-portfolio](https://github.com/Bilalyzr/Deeksha-portfolio)

---

## 🙏 Acknowledgments

- [Google Fonts](https://fonts.google.com/) — `Space Grotesk` & `Inter` typefaces
- [Shields.io](https://shields.io/) — README badges

<div align="center">

⭐ **If you found this useful, consider giving it a star!** ⭐

</div>
