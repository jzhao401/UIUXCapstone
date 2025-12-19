# Sketch Files: ArtisanCrafts Platform
**UI/UX Capstone Project - Phase 04: Ideate**

**Created By:** Jim Zhao  
**Date:** December 18, 2025  
**Status:** ✅ Complete - All 4 Screens (8 SVG Files)

---

## Overview

This directory contains **8 SVG sketch files** for all 4 core screens of the ArtisanCrafts platform. Each screen includes both mobile (375px) and desktop (1440px) layouts with basic layout structure.

**Sketch Characteristics:**
- Simple layout boxes (no detailed colors or exact text)
- Basic labels indicating content areas
- Mobile-first approach with responsive considerations
- Grounded in user research and problem statements

---

## Complete Sketch File Inventory

### ✅ Screen 1: Homepage / Product Discovery
**Files:**
- `sketch_01_homepage_mobile.svg` (375px × 2400px)
- `sketch_01_homepage_desktop.svg` (1440px × 2800px)

**Layout Sections:**
- Header (sticky) with menu, logo, search, cart
- Hero maker spotlight (photo + story + CTA)
- Trust signals bar
- Browse by Maker + Shop by Category CTAs
- Gift guide tiles (horizontal scroll mobile / all visible desktop)
- Featured products grid (2-col mobile / 4-col desktop)
- How It Works explainer
- Instagram preview
- Newsletter signup
- Bottom navigation (mobile)

---

### ✅ Screen 2: Product Detail Page
**Files:**
- `sketch_02_product_detail_mobile.svg` (375px × 2600px)
- `sketch_02_product_detail_desktop.svg` (1440px × 2400px)

**Layout Sections:**
- Image carousel (mobile full-width / desktop with thumbnails)
- Quick info bar (sticky mobile) or sidebar (sticky desktop)
- Maker snippet card
- Specifications section
- Values badges
- Add to Cart + Apple Pay CTAs (sticky mobile / sidebar desktop)
- Shipping calculator
- Customer reviews with filtering
- Related products from same maker
- Recently viewed

---

### ✅ Screen 3: Artisan Profile & Process Page
**Files:**
- `sketch_03_artisan_profile_mobile.svg` (375px × 2000px)
- `sketch_03_artisan_profile_desktop.svg` (1440px × 1800px)

**Layout Sections:**
- Hero image: Maker in workspace (full-width)
- Maker info overlay (name, location, specialty)
- Follow CTAs (Instagram + Email)
- Bio section (first-person, 200-300 words)
- "How I Make It" process photos (horizontal scroll mobile / 2×3 grid desktop)
- Optional process video
- Values & Practices cards (materials, sustainability, giving back)
- "Shop This Maker" product grid (2-col mobile / 4-col desktop)
- Customer reviews mentioning maker
- Instagram feed preview
- Contact options

---

### ✅ Screen 4: Shopping Cart / Checkout Flow
**Files:**
- `sketch_04_cart_checkout_mobile.svg` (375px × 2200px)
- `sketch_04_cart_checkout_desktop.svg` (1440px × 1600px)

**Layout Sections:**

**Cart Summary:**
- Cart item cards (thumbnail, title, maker, price, quantity controls, remove)
- Maker processing time notes
- Shipping calculator (ZIP input)
- Order total breakdown (subtotal, shipping, tax, total)
- Promo code field

**Checkout CTAs:**
- Apple Pay button (primary)
- Guest Checkout button (secondary)
- Sign in link (tertiary, optional)

**Checkout Flow (3 Steps):**
- **Step 1: Shipping Information**
  - Email, full name, phone (optional)
  - Street address, city, state, ZIP
  - Shipping method selection (standard/express)
  
- **Step 2: Payment Information**
  - Card information fields
  - Billing address (checkbox: same as shipping)
  - Trust badges (secure payment, SSL)
  
- **Step 3: Order Review**
  - Order summary (items, quantities, total)
  - Shipping address display (editable)
  - Payment method display (editable)
  - Delivery estimate with maker-specific notes
  - Gift message option
  - Place Order CTA (sticky, shows total)

**Order Confirmation:**
- Order number
- Confirmation message
- Delivery estimate
- Email confirmation note
- Track Order + Continue Shopping CTAs

**Layout Differences:**
- **Mobile:** Vertical single-column flow, sticky CTAs
- **Desktop:** 2-column layout (cart items left / order summary right), sidebar sticky, checkout form 2-column

---

## Design Rationale by Screen

### Screen 1: Homepage
**Purpose:** Multiple discovery paths + immediate trust building + maker-first differentiation

**Key Decisions:**
- Maker spotlight hero establishes emotional connection from entry
- Trust signals address authenticity skepticism immediately
- Gift guide tiles reduce decision fatigue for occasion-based shopping
- Product cards show maker faces to maintain human connection throughout browsing

---

### Screen 2: Product Detail
**Purpose:** Comprehensive information + trust building + frictionless mobile purchase

**Key Decisions:**
- Maker snippet above fold creates emotional connection before purchase decision
- All specifications upfront (no "more info" links) addresses missing information pain point
- Sticky Add to Cart + Apple Pay on mobile prevents scrolling back up to purchase
- Shipping calculator in page prevents surprise costs at checkout
- Photo reviews prioritized for social proof

---

### Screen 3: Artisan Profile
**Purpose:** Validate handmade authenticity + build emotional connection + enable relationship

**Key Decisions:**
- Hero workspace photo validates authenticity visually (not studio portrait)
- Process photos/video replace 20-minute external verification with <2-minute on-site verification
- First-person bio builds personal connection (not third-person marketing copy)
- Follow CTAs enable ongoing relationship beyond single purchase
- "Shop This Maker" provides direct purchase path after emotional investment

---

### Screen 4: Cart/Checkout
**Purpose:** Prevent surprise costs + minimal friction + set expectations

**Key Decisions:**
- Shipping calculator before checkout prevents cart abandonment from surprise fees
- Maker processing notes set delivery expectations early (critical for gifts)
- Apple Pay as primary CTA reduces mobile friction from 5-min form to 5-sec tap
- Guest checkout prevents forced account barrier
- Multi-step flow (3 steps) reduces form fatigue vs. single-page scroll on mobile
- Order review step with maker notes provides final confidence before purchase

---

## File Format & Technical Specifications

**Format:** SVG (Scalable Vector Graphics)
- **Why SVG:** Clean import to Figma, scalable, text remains editable
- **Style:** Simple black/white/gray wireframe boxes
- **Labeling:** Minimal text labels indicating content areas
- **No Colors:** Grayscale only (except occasional fill for contrast)

**Viewport Sizes:**
- **Mobile:** 375px width (iPhone standard)
- **Desktop:** 1440px width (standard laptop/monitor)
- **Heights:** Variable based on scrollable content

---

## Next Steps: Sketch to Wireframe Transition

### Phase 05: Design (Wireframes)

**Lo-Fi Wireframes:**
1. Use these sketches as layout foundation
2. Apply precise grid system (12-column desktop, 4-column mobile)
3. Define exact spacing (8px base unit)
4. Create reusable component patterns
5. Add all interactive states (hover, active, disabled, error)

**Component Library:**
Extract repeating elements:
- Buttons (primary, secondary, tertiary)
- Cards (product, maker snippet, review)
- Forms (input fields, checkboxes, radio buttons)
- Navigation (header, footer, bottom nav, breadcrumbs)
- Badges (verified, values, in-stock)

**Responsive Breakpoints:**
- Mobile: 375px
- Tablet: 768px (optional for MVP)
- Desktop: 1440px

---

## Related Documents

- **Initial Sketches Process:** [initial_sketches_process.md](./initial_sketches_process.md)
- **User Flows:** [user_flows_documentation.md](../user_flows/user_flows_documentation.md)
- **Sitemap:** [sitemap_artisancrafts.md](../information_architecture/sitemap_artisancrafts.md)
- **Persona:** [persona_olivia_carter_documentation.md](../../03_Define/personas/persona_olivia_carter_documentation.md)

---

**Status:** ✅ Complete - All 4 Screens (8 SVG Files Created)  
**Last Updated:** December 18, 2025  
**Version:** 2.0
