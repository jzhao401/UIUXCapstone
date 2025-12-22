# Lo-Fi Wireframe Creation Progress
**ArtisanCrafts UI/UX Capstone Project - Phase 5B**

**Created By:** Jim Zhao  
**Date Started:** December 19, 2025  
**Status:** 🔵 In Progress (2/8 Complete)

---

## Overview

This document tracks the creation of all 8 lo-fi wireframes (4 screens × 2 breakpoints) for the ArtisanCrafts platform. Each wireframe is created in grayscale SVG format, optimized for Figma import, and follows the structural foundation defined in Phase 5A.

---

## Wireframe Completion Checklist

### Screen 1: Homepage / Product Discovery
- [x] **Desktop (1440px)** - `wireframe_homepage_desktop_v1.svg` ✅ COMPLETE
  - Header with logo, search, cart
  - Hero maker spotlight (60/40 layout)
  - Trust signals bar
  - Primary navigation CTAs
  - Gift guide tiles (4 across)
  - Featured products grid (4-column, 2 rows = 8 products)
  - How It Works section
  - Footer with links and social

- [x] **Mobile (375px)** - `wireframe_homepage_mobile_v1.svg` ✅ COMPLETE
  - Sticky header with logo, search icon, cart
  - Hero maker spotlight (full-width photo + story)
  - Trust signals (horizontal scroll)
  - Stacked navigation CTAs
  - Gift guide tiles (horizontal scroll)
  - Featured products grid (2-column, 4 rows = 8 products)
  - How It Works section (stacked vertically)
  - Footer (stacked sections)

---

### Screen 2: Product Detail Page (PDP)
- [ ] **Desktop (1440px)** - `wireframe_pdp_desktop_v1.svg` ⏳ TO CREATE
  - Two-column layout (60/40 split)
  - Left: Image gallery with thumbnails
  - Right: Sticky sidebar with:
    - Product title, price, maker info
    - Maker snippet card
    - Specifications (expanded)
    - Add to Cart + Apple Pay CTAs
    - Shipping calculator
  - Below gallery: Customer reviews (full-width)
  - More from This Maker grid (4-column)

- [ ] **Mobile (375px)** - `wireframe_pdp_mobile_v1.svg` ⏳ TO CREATE
  - Single-column vertical flow
  - Image carousel (swipeable)
  - Quick info bar (sticky on scroll)
  - Maker snippet card
  - Specifications (accordion)
  - Sticky Add to Cart button (bottom)
  - Apple Pay button
  - Shipping calculator
  - Customer reviews (vertical stack)
  - More from This Maker (2-column)

---

### Screen 3: Artisan Profile & Process Page
- [ ] **Desktop (1440px)** - `wireframe_artisan_profile_desktop_v1.svg` ⏳ TO CREATE
  - Hero workspace image (full-width, 80% viewport height)
  - Two-column layout below hero:
    - Left (40%): Maker name, bio, Follow CTAs
    - Right (60%): "How I Make It" process photos/video
  - Values & Practices cards (3 across)
  - Shop This Maker grid (4-column)
  - Customer reviews
  - Instagram feed

- [ ] **Mobile (375px)** - `wireframe_artisan_profile_mobile_v1.svg` ⏳ TO CREATE
  - Hero workspace image (60% viewport height)
  - Maker name, location, verified badge
  - Follow CTAs (stacked)
  - Bio (first-person, 3-4 paragraphs)
  - "How I Make It" (horizontal scroll photo gallery)
  - Values & Practices cards (stacked)
  - Shop This Maker grid (2-column)
  - Customer reviews
  - Instagram feed preview

---

### Screen 4: Shopping Cart / Checkout Flow
- [ ] **Desktop (1440px)** - `wireframe_cart_checkout_desktop_v1.svg` ⏳ TO CREATE
  - Two-column layout:
    - Left (60%): Cart items table, forms (shipping/payment)
    - Right (40%): Sticky order summary sidebar
  - Progress stepper at top (horizontal breadcrumb)
  - Apple Pay + Guest Checkout CTAs in sidebar
  - Single-page checkout (all steps visible)

- [ ] **Mobile (375px)** - `wireframe_cart_checkout_mobile_v1.svg` ⏳ TO CREATE
  - **Cart Page:**
    - Cart header with item count
    - Cart item cards (stacked)
    - Shipping calculator
    - Order total summary
    - Apple Pay button (primary, 56px height)
    - Guest Checkout button (secondary)
  
  - **Multi-Step Wizard:**
    - Step 1: Shipping Info (progress indicator 1 of 3)
    - Step 2: Payment Info (progress indicator 2 of 3)
    - Step 3: Order Review (progress indicator 3 of 3)
    - Order Confirmation
  
  - Sticky CTAs at bottom of each step

---

## Completion Status

| Screen | Desktop | Mobile | Total |
|--------|---------|--------|-------|
| **Homepage** | ✅ | ✅ | 2/2 |
| **Product Detail** | ⏳ | ⏳ | 0/2 |
| **Artisan Profile** | ⏳ | ⏳ | 0/2 |
| **Cart/Checkout** | ⏳ | ⏳ | 0/2 |
| **TOTAL** | 1/4 | 1/4 | **2/8** |

**Overall Progress:** 25% Complete (2/8 wireframes)

---

## Design Standards Applied

### Grid Systems
- **Desktop:** 12-column grid, 1280px content width, 80px margins, 24px gutters
- **Mobile:** 4-column grid, 343px content width, 16px margins, 16px gutters

### Spacing System (8px base unit)
- **xs:** 8px (tight spacing)
- **sm:** 16px (related elements)
- **md:** 24px (component groups)
- **lg:** 40px (major sections)
- **xl:** 64px (hero breaks)

### Color Palette (Grayscale Only)
- **#000000** - Pure black (text headings)
- **#333333** - Dark gray (body text, primary CTAs)
- **#666666** - Medium gray (secondary text, icons)
- **#999999** - Light gray (placeholder text, meta info)
- **#CCCCCC** - Image placeholders, borders
- **#F5F5F5** - Background fills, cards
- **#FFFFFF** - White backgrounds

### Accent Colors (Semantic)
- **#4CAF50** - Success/verified (green checkmarks, trust badges)
- **#2196F3** - Info/primary actions (blue highlights)
- **#FF9800** - Warning/attention (orange icons)
- **#FF0000** - Error/notification (red badge numbers)

### Component Sizing
- **Touch targets (mobile):** Minimum 44×44px
- **Desktop buttons:** 48px height minimum
- **Mobile buttons:** 48-56px height (full-width sticky CTAs)
- **Form inputs:** 48px height (desktop), 56px height (mobile)

---

## Key Wireframe Features Implemented

### Homepage (Complete ✅)

**Desktop Features:**
- Sticky header with search bar (400px width)
- Hero maker spotlight (768px image + 488px story)
- Trust signals bar (3 icons with labels)
- Dual navigation CTAs (primary + secondary styling)
- Gift guide tiles (4 across, 304px each)
- Featured products grid (4-column, 304px cards)
- Product cards with maker face overlay
- How It Works 3-step explainer
- Comprehensive footer (4 columns)

**Mobile Features:**
- Compact header (logo + search icon + cart badge)
- Full-width hero (240px image + story below)
- Horizontal scroll gift guides (160px tiles)
- 2-column product grid (165px cards)
- Stacked navigation CTAs (full-width, 48px)
- Stacked How It Works steps
- Stacked footer sections

**Research Alignment:**
- ✅ Maker spotlight addresses "emotional connection" user goal
- ✅ Trust signals address "authenticity verification" pain point
- ✅ "Browse by Maker" CTA prioritizes differentiator
- ✅ Gift guides address occasion-based shopping behavior
- ✅ Verified badges on all product cards build trust
- ✅ How It Works reduces platform uncertainty

---

## Quality Assurance Checklist

### Per Wireframe Review
- [ ] Uses correct grid system (12-col desktop, 4-col mobile)
- [ ] Spacing follows 8px increments
- [ ] Touch targets meet 44×44px minimum (mobile)
- [ ] Interactive elements clearly distinguishable
- [ ] Visual hierarchy clear in grayscale
- [ ] Component consistency across screens
- [ ] Annotations for interactions (if needed)
- [ ] File exported as clean SVG
- [ ] Figma-ready formatting

### Homepage Wireframes QA (Complete)
- [x] **Desktop:** Grid applied correctly ✅
- [x] **Desktop:** Spacing follows 8px system ✅
- [x] **Desktop:** Visual hierarchy clear ✅
- [x] **Desktop:** Component consistency ✅
- [x] **Mobile:** 4-column grid applied ✅
- [x] **Mobile:** Touch targets 44×44px minimum ✅
- [x] **Mobile:** Single-column flow ✅
- [x] **Mobile:** Sticky CTAs at appropriate heights ✅

---

## Next Steps

### Immediate Tasks
1. ✅ Create Homepage Desktop wireframe
2. ✅ Create Homepage Mobile wireframe
3. ⏩ Create Product Detail Desktop wireframe (NEXT)
4. ⏳ Create Product Detail Mobile wireframe
5. ⏳ Create Artisan Profile Desktop wireframe
6. ⏳ Create Artisan Profile Mobile wireframe
7. ⏳ Create Cart/Checkout Desktop wireframe
8. ⏳ Create Cart/Checkout Mobile wireframe

### Documentation Tasks
- [ ] Create comprehensive wireframe documentation (design decisions)
- [ ] Export all 8 wireframes as PNG for presentation
- [ ] Create wireframe comparison sheets (mobile vs desktop)
- [ ] Document component inventory across all screens
- [ ] Create accessibility annotation document

### Handoff Preparation
- [ ] Package all SVG files for Figma import
- [ ] Create wireframe setup guide for Figma
- [ ] Document grid system implementation notes
- [ ] Create component cross-reference (which screens use which components)

---

## Wireframe Design Decisions Log

### Homepage
**Decision 1: Hero Maker Spotlight**
- **Rationale:** Primary differentiation is maker-first approach. Research shows emotional connection drives purchases.
- **Evidence:** Persona Olivia "wants to learn maker stories" (User Goal #3). Problem Statement #4: "Emotional connection to makers."
- **Implementation:** Desktop 60/40 split (large maker photo + story), Mobile full-width photo with story below.

**Decision 2: Trust Signals Bar**
- **Rationale:** Immediate credibility needed given user pain point of fake handmade claims.
- **Evidence:** Problem Statement #1: "Time to verify authenticity <5 minutes." Olivia spends 20+ min cross-referencing.
- **Implementation:** Always visible below hero, 3 key trust messages with icons.

**Decision 3: "Browse by Maker" as Primary CTA**
- **Rationale:** Platform differentiator is maker-centric vs. product-centric.
- **Evidence:** Business goal: "Tell artisan stories." Success metric: "Maker profile visit rate >60%."
- **Implementation:** Primary button styling (filled) vs. secondary "Browse by Category" (outline).

**Decision 4: Gift Guide Tiles**
- **Rationale:** Research insight: gift-giving is primary use case for handmade purchases.
- **Evidence:** Feature prioritization: Gift guides = Quick Win. Success metric: "Gift guide engagement >40%."
- **Implementation:** Desktop 4 tiles visible, Mobile horizontal scroll.

**Decision 5: Maker Face Overlay on Product Cards**
- **Rationale:** Constant reinforcement of maker-first approach, humanize products.
- **Evidence:** Emotional connection user goal. Distinguishes from mass-market e-commerce.
- **Implementation:** 24px circle (desktop) / 16px circle (mobile) in top-right of product image.

---

## File Naming Convention

### Format
`wireframe_[screen]_[breakpoint]_v[version].svg`

### Current Files
- `wireframe_homepage_desktop_v1.svg` ✅
- `wireframe_homepage_mobile_v1.svg` ✅
- `wireframe_pdp_desktop_v1.svg` ⏳
- `wireframe_pdp_mobile_v1.svg` ⏳
- `wireframe_artisan_profile_desktop_v1.svg` ⏳
- `wireframe_artisan_profile_mobile_v1.svg` ⏳
- `wireframe_cart_checkout_desktop_v1.svg` ⏳
- `wireframe_cart_checkout_mobile_v1.svg` ⏳

---

## Related Documents

- **Wireframe Planning:** `../Wireframe_Planning_Document.md` (Complete)
- **Structural Foundation:** `../../component_library/structural_foundation_documentation.md` (Complete)
- **Feature List:** `../../../04_Ideate/feature_prioritization/feature_list.md` (Complete)
- **User Flows:** `../../../04_Ideate/user_flows/user_flows_documentation.md` (Complete)
- **Persona:** `../../../03_Define/personas/persona_olivia_carter_documentation.md` (Complete)

---

**Last Updated:** December 19, 2025  
**Version:** 1.0  
**Status:** 2/8 wireframes complete (25%)
