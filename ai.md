# Bir Kannya Pritilata Trust — AI Project Tracker

> This file tracks all AI-assisted changes, project context, and instructions for the Pritilata Trust website.

---

## 📋 Project Overview

- **Project Name:** Bir Kannya Pritilata Trust Website
- **Tech Stack:** HTML5, CSS3, jQuery, Bootstrap, Owl Carousel, Nivo Slider
- **Theme Base:** Grant Foundation (CharityKit template)
- **Primary Color:** `#955c27` (Warm Brown)
- **Accent Color:** `#d8763d` (Burnt Orange)

---

## 📝 Instructions & Guidelines

1. **Template:** This is a static HTML website based on the "Grant Foundation" charity template.
2. **CSS Structure:** Global styles are imported via `master.css` which chains: bootstrap → font-awesome → owl.carousel → magnific-popup → owl.theme → nivo-slider → animate → meanmenu → main.css → style.css → responsive.css.
3. **JavaScript:** jQuery 3.6.0, Owl Carousel (v1 API), Nivo Slider, MixItUp, WOW.js, ScrollUp, MeanMenu.
4. **Branding:** Use `#955c27` as the primary brand color. White text on colored backgrounds.
5. **Images:** Place in `img/` subdirectories. Use `.jpeg` or `.jpg` format.
6. **Owl Carousel (v1):** Use `owlCarousel()` with options like `items`, `itemsDesktop`, `autoPlay`, etc. Initialize in `js/main.js`.

---

## 🔄 Change Log

### Session 1 — 2026-08-18

#### ✅ Activities Section → Carousel Slider
- **Section:** "Our Activities" (`help-us-area`, line ~483 in index.html)
- **What Changed:**
  - Converted the static 3-column Bootstrap grid into an **Owl Carousel slider**
  - Added 2 new activity cards: **Community Support** (heart icon) and **Education** (book icon) — now 5 total items
  - Carousel config: 3 items on desktop, 2 on tablet, 1 on mobile
  - Autoplay every 4 seconds, with navigation arrows and pagination dots
- **Files Modified:**
  - `index.html` — Replaced `<div class="row gy-4 help-us-content-area">` grid with `<div id="activities-carousel" class="owl-carousel owl-theme">` markup
  - `js/main.js` — Added `#activities-carousel` Owl Carousel initializer after the existing people-say-slide carousel
  - `style.css` — Added carousel-specific CSS at the bottom (navigation buttons, pagination dots, responsive help-text width)

#### ✅ Created `ai.md`
- This tracking file for project context, instructions, and change history

---

## 📁 Key File Map

| File | Purpose |
|------|---------|
| `index.html` | Main homepage |
| `style.css` | Primary custom styles |
| `master.css` | CSS import chain |
| `js/main.js` | jQuery plugins initialization |
| `css/responsive.css` | Media query overrides |
| `ai.md` | This file — AI project tracker |

---

## 🚧 Known Issues / TODOs

- [ ] Replace all "Lorem ipsum" placeholder text with real content
- [ ] Update activity card descriptions with actual trust activities
- [ ] Add real images for gallery section
- [ ] Update contact information (email, phone, address) in header and footer
- [ ] Set correct page title (currently "Grant || Home")
- [ ] Add meta description for SEO

---
