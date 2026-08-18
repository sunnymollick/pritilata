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

#### ✅ Removed "Learn More" Buttons and Carousel Navigation
- Removed all 5 `<a class="btn-sm bo-ra-3">Learn More</a>` links from the carousel cards in `index.html`.
- Disabled the navigation arrows for `#activities-carousel` in `js/main.js` (`navigation: false`).
- Keeps design cleaner and consistent — cards now show icon + title + description only, and users navigate via pagination dots or swiping.

#### ✅ "Our Gallery" Section → Carousel Slider
- **Section:** "Our Gallery" (`our-gallery` area, line ~650 in `index.html`)
- **What Changed:**
  - Removed the MixItUp category navigation filter (`<nav>...<ul><li class="filter">...`).
  - Converted the 8-item grid into an **Owl Carousel slider** (`#gallery-carousel`).
  - Carousel config: 4 items on desktop, 3 on small desktop, 2 on tablet, 1 on mobile.
  - Kept consistent styling: added padding for items and themed pagination dots (matching the brand color `#955c27` on active).
  - **New:** Enforced a fixed image height (`220px` with `object-fit: cover`) to ensure perfect alignment and consistency across all carousel items regardless of original image aspect ratio.
- **Files Modified:**
  - `index.html` — Replaced grid markup and removed nav.
  - `js/main.js` — Removed `$("#gallery-filter").mixitup` and added `$("#gallery-carousel").owlCarousel`.
  - `style.css` — Appended styling for the `#gallery-carousel` items, pagination dots, and image constraints.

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
