# Nexus — Responsive Landing Page

A responsive landing page with an interactive navigation menu built using pure **HTML**, **CSS**, and **JavaScript** — zero dependencies, zero frameworks.

---

## 🚀 Features

### Navigation Menu
- **Fixed Position** — Navbar stays locked at the top and is visible across all sections while scrolling
- **Scroll-Triggered Style Change** — Starts fully transparent; transitions to a frosted dark glass background once the user scrolls past 60px
- **Hover Effects** — Each nav link shows a glowing yellow underline and subtle background highlight on hover
- **Active Link Highlighting** — The corresponding nav link is automatically highlighted based on which section is currently in view
- **Mobile Hamburger Menu** — On smaller screens, nav links collapse into an animated hamburger toggle

### Page Sections
| Section | Description |
|---|---|
| **Hero** | Full-screen landing with animated floating orbs and CTA buttons |
| **Features** | 6 feature cards with hover lift effects and gradient overlays |
| **Stats** | Key metrics displayed in a responsive grid |
| **About** | Project overview with tech stack tags |
| **Contact** | Demo contact form with animated send feedback |

### Design
- Smooth CSS animations and micro-interactions
- CSS custom properties (variables) for consistent theming
- Responsive layout using Flexbox and CSS Grid
- Google Fonts — **Syne** (headings) + **DM Sans** (body)

---

## 🛠️ Tech Stack

- **HTML5** — Semantic structure
- **CSS3** — Custom properties, Flexbox, Grid, animations
- **Vanilla JavaScript** — Scroll events, IntersectionObserver, DOM manipulation

---

## 📁 Project Structure

```
landing_page.html   ← Single file (HTML + CSS + JS all-in-one)
README.md           ← This file
```

---

## ▶️ How to Run

No build tools or installations needed.

1. Download `landing_page.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. That's it — it works instantly!

---

## 🧠 JavaScript Concepts Used

### 1. Scroll Event — Navbar Style Change
```js
window.addEventListener('scroll', () => {
  if (window.scrollY > 60) {
    navbar.classList.add('scrolled');
  } else {
    navbar.classList.remove('scrolled');
  }
});
```

### 2. IntersectionObserver — Active Nav Link
```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // highlight the matching nav link
    }
  });
}, { rootMargin: '-40% 0px -55% 0px' });
```

### 3. Hamburger Menu Toggle
```js
hamburger.addEventListener('click', () => {
  hamburger.classList.toggle('open');
  navLinks.classList.toggle('open');
});
```

### 4. Contact Form — Demo Submit
```js
// Simulates a realistic send experience:
// "Sending…" → "✓ Message Sent!" → auto-reset after 4s
```

---

## 🎨 Color Palette

| Variable | Color | Usage |
|---|---|---|
| `--accent` | `#f5c842` | Yellow — highlights, buttons, underlines |
| `--accent2` | `#a78bfa` | Purple — badges, tags, focus rings |
| `--hero-bg1` | `#0b0720` | Deep dark navy — base background |
| `--text-light` | `#f0edff` | Off-white — primary text |
| `--text-muted` | `#9b91c8` | Muted purple — secondary text |

---

## 📱 Responsive Breakpoints

| Breakpoint | Behaviour |
|---|---|
| `> 900px` | Full desktop layout with side-by-side about section |
| `≤ 900px` | About visual hidden, single column layout |
| `≤ 768px` | Hamburger menu appears, form goes single column |

---

## 📝 Notes

- The contact form is a **frontend demo only** — it does not send real emails
- All animations use `animation-delay` for staggered page load reveals
- `scroll-behavior: smooth` is applied globally for anchor link navigation

---

*Built with HTML · CSS · JavaScript*
