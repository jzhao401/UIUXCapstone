# Mid-Fi Creation Session Plan
**ArtisanCrafts | Phase 5B→5D Bridge**  
**Date:** December 19, 2025  
**Status:** 🟡 Ready to Implement

---

## Executive Summary

You have:
- ✅ **5 Mid-Fi frames** already created (Mobile page)
- ⏳ **8 frames remaining** to create
- 📋 **Comprehensive annotation requirements** documented

**Total Work:** 8-10 hours across 2-3 focused sessions

---

## Current Figma State

### ✅ Existing (5 frames):
Located in "Mobile Mid-Fi" page:
1. 📱 03. Artisan Profile
2. 📱 04a. Shopping Cart
3. 📱 04b. Checkout-Step1-Shipping
4. 🖥️ 02. Product Detail Page
5. 🖥️ 03. Artisan Profile

### ⏳ Missing (8 frames):
Need to create in new "Desktop Mid-Fi" page + Mobile additions:

**Desktop (2 frames):**
- 🖥️ 01. Homepage (1440×1200px)
- 🖥️ 04. Cart & Checkout Flow (1440×2000px)

**Mobile (6 frames):**
- 📱 01. Homepage (375×3800px)
- 📱 02. Product Detail Page (375×3000px)
- 📱 04c. Checkout-Step2-Payment (375×1600px)
- 📱 04d. Checkout-Step3-Review (375×1400px)
- 📱 04e. Order Confirmation (375×1200px)
- *(04a & 04b already exist)*

---

## Session 1: Homepage Mid-Fi (2-3 hours)

### 1. Create 📱 Homepage Mobile (30 min)
**Using:** `wireframe_homepage_mobile.svg` as visual reference

**Steps:**
1. Duplicate existing mobile frame as template
2. Set dimensions: 375×3800px
3. Recreate homepage sections:
   - Sticky header (64px)
   - Hero: Maker spotlight (400px)
   - Trust signals bar (72px)
   - Gift guides (horizontal scroll)
   - Featured products grid (2-column)
   - How It Works section
   - Footer

**Key Annotations:**
- Hero CTA: "Shop Her Work" → Maker's product listing
- Gift guide tiles: Tap → Filter by occasion
- Product cards: Tap → Product Detail Page
- Maker name on card: Tap → Artisan Profile Page

---

### 2. Create 🖥️ Homepage Desktop (30 min)
**Using:** `wireframe_homepage_desktop.svg` as reference

**Steps:**
1. Create frame: 1440×1200px (scrollable content)
2. Set up 12-column grid (80px margins)
3. Adapt mobile sections to desktop:
   - Hero: Left-right split instead of stacked
   - Gift guides: All 4-5 visible (no horizontal scroll)
   - Product grid: 4-column instead of 2-column
   - How It Works: 3-column layout

**Key Differences from Mobile:**
- Dual CTAs side-by-side: "Browse by Maker" + "Browse by Category"
- Hero story on right side with maker photo on left
- All gift guide tiles visible simultaneously
- Hover states on product cards (reveal quick-add)

**Annotations:**
- Same as mobile, plus:
  - Hover state on product cards
  - Sidebar category/filter options

---

### 3. Add Flow Visualization (30 min)
**For both Homepage frames:**

Draw primary flow:
```
Enter Homepage
    ↓
[View Hero Maker Spotlight]
    ↓ (User wants to explore)
[Browse by Maker] OR [Browse by Category]
    ↓
[Click Gift Guide] OR [Browse Featured Products]
    ↓
[View Product Card] → [Click to Open PDP]
```

**Visual Implementation:**
- Use connector lines with arrows
- Color: Brand color (#8B6F47)
- Number steps (1, 2, 3, 4, 5...)
- Label each junction

---

### 4. Add Interaction Annotations (30 min)
**For each interactive element:**

Example format (use consistently):
```
[ELEMENT NAME]
├─ Tap: [What happens]
├─ Destination: [Where it goes]
├─ States: [Default/Hover/Active/Disabled/Focus]
├─ Component: [Design System Reference]
└─ Accessibility: [Screen reader label]
```

**All Elements to Annotate:**
- [ ] Hero maker photo (visual only, not clickable)
- [ ] "Shop Her Work" button (lead to maker's product listing)
- [ ] Gift guide tiles (filter by occasion)
- [ ] Browse CTAs (Browse by Maker, Browse by Category)
- [ ] Product cards (navigate to PDP)
- [ ] Maker names on cards (navigate to Artisan Profile)
- [ ] Pricing/product info (display only)
- [ ] Header elements (Logo, Search, Cart)
- [ ] Footer links (About, FAQ, Contact, etc.)

---

## Session 2: Product Detail Page & Artisan Profile (2-3 hours)

### 1. Create 📱 Product Detail Page Mobile (30 min)
**Using:** `wireframe_pdp_mobile.svg` reference

**Sections:**
- Sticky header (64px, stays visible on scroll)
- Image carousel (full-width, swipeable)
- Quick info bar (product name, price, maker, verified badge)
- Maker snippet card (face photo + 2-3 sentence story)
- Specs section (accordion - expand/collapse)
- Add to Cart button (sticky bottom)
- Apple Pay button (below or alternative)
- Shipping calculator (ZIP input + Calculate button)
- Customer reviews (photo reviews first)
- More from This Maker grid
- Recently viewed products

**Key Annotations:**
- Image carousel: Show swipe gestures, dot indicators
- Maker snippet: Clickable → Artisan Profile Page
- Specs: Accordion toggle states (open/closed)
- Add to Cart: Sticky position indicator + success state
- Shipping calc: Input validation states
- Reviews: Filter/sort UI
- "More from Maker": Grid shows 2-column mobile

---

### 2. Enhance Existing 🖥️ Product Detail Page (20 min)
**Already exists, but needs annotations:**

Review and ensure it has:
- [ ] Two-column layout (image left 60%, info right 40%)
- [ ] Sticky sidebar (stays fixed while scrolling gallery)
- [ ] Image gallery with thumbnail strip
- [ ] All interactive elements annotated
- [ ] Component references added
- [ ] Hover states documented

---

### 3. Create 📱 Artisan Profile Mobile (30 min)
**Using:** `wireframe_artisan_mobile.svg` reference

**Sections:**
- Hero image (maker in workspace, full-width, 60% viewport height)
- Maker name, location, specialty tags, verified badge
- Follow CTAs: "Follow on Instagram" + "Get Email Updates"
- Bio (first-person, 200-300 words, 3-4 paragraphs)
- "How I Make It" section (4-6 process photos, horizontal scroll)
- Values & Practices cards (3 cards, stacked vertically on mobile)
- Shop This Maker grid (2-column product grid)
- Customer Love / Reviews section
- Instagram feed preview
- Contact Maker option

**Key Annotations:**
- Hero image: Display only (visual trust-builder)
- Follow buttons: External links + Modal signup
- Bio: Display only
- Process photos: Horizontal carousel (swipeable)
- Values cards: Expandable on tap (optional)
- Shop grid: 2-column grid, tap product → PDP
- Instagram feed: External link when tapped

---

### 4. Enhance Existing 🖥️ Artisan Profile (20 min)
**Already exists, add:**
- [ ] Two-column layout (bio left 40%, process photos right 60%)
- [ ] Process photos in grid (2×3 or 3×2)
- [ ] Values cards horizontal (3 across)
- [ ] Shop This Maker: 4-column grid
- [ ] Instagram feed: Grid layout (6 visible)
- [ ] All annotations complete

---

### 5. Add All Flow Visualizations & Annotations (30 min)
**Both mobile and desktop PDP + Artisan Profile:**

Flows to show:
```
PDP Flow:
[View product] → [Read specs] → [See maker] → [Add to cart] → [Checkout]

Artisan Profile Flow:
[View maker story] → [See process] → [Browse products] → [Select product] → [PDP]
```

---

## Session 3: Cart & Checkout Flow (2.5-3 hours)

### 1. Enhance 📱 Cart Mobile (25 min)
**Existing 04a, review and complete:**

Ensure includes:
- [ ] Cart items (thumbnails, names, prices, quantities)
- [ ] Quantity adjusters (+/- buttons, 44×44px minimum)
- [ ] Shipping calculator section (sticky, visible while scrolling items)
- [ ] Order total summary (subtotal, tax, shipping, total)
- [ ] Apple Pay button (primary CTA, full-width)
- [ ] Guest Checkout button (secondary CTA, full-width)
- [ ] Optional Sign-In link

**Annotations Needed:**
- [ ] Quantity adjuster: +/- actions, min/max quantity
- [ ] Remove item: Swipe or button action
- [ ] Shipping calculator: ZIP input field + Calculate button + Result display
- [ ] Apple Pay: One-tap checkout (no form needed)
- [ ] Guest Checkout: Navigate to Shipping form (Step 1)

---

### 2. Enhance 📱 Checkout-Step1-Shipping (25 min)
**Existing 04b, complete annotations:**

Form fields:
- [ ] Email address input (text field)
- [ ] Shipping address (multiple fields or autocomplete)
- [ ] Phone number (optional)
- [ ] Real-time validation states (green check or red error)
- [ ] Progress indicator: "1 of 3" at top
- [ ] "Continue to Payment" button (sticky bottom)

**Annotations:**
- [ ] Each input field: Label, placeholder, validation rules
- [ ] Error states: Show error messages (e.g., "Invalid ZIP code")
- [ ] Valid states: Show green checkmarks
- [ ] Button: "Continue to Payment" action → Step 2

---

### 3. Create 📱 Checkout-Step2-Payment (30 min)
**New frame (04c):**

Form fields:
- [ ] Progress indicator: "2 of 3" at top
- [ ] Credit card fields (Stripe integration - 4 groups)
- [ ] CVV field
- [ ] Billing address checkbox ("Same as shipping" - pre-checked)
- [ ] Trust badges (SSL icon, "Secure", Stripe badge)
- [ ] "Continue to Review" button (sticky bottom)

**Annotations:**
- [ ] Card field groups: [XXXX] [XXXX] [XXXX] [XXXX]
- [ ] CVV field: Validation (3-4 digits)
- [ ] Billing checkbox: Toggle state
- [ ] Trust indicators: Placement and styling notes
- [ ] Button: "Continue to Review" → Step 3

---

### 4. Create 📱 Checkout-Step3-Review (25 min)
**New frame (04d):**

Content:
- [ ] Progress indicator: "3 of 3" at top
- [ ] Order items summary (product name, quantity, price each)
- [ ] Shipping address (display-only, with "Edit" link)
- [ ] Payment method (last 4 digits of card)
- [ ] Maker processing notes (reminder of timeline per item)
- [ ] Order total (large, bold, prominent)
- [ ] "Place Order - $[TOTAL]" button (sticky bottom, shows actual total)

**Annotations:**
- [ ] "Edit" links on sections: Tap → Return to previous step
- [ ] Maker notes: Communicate processing timelines
- [ ] Order total: Large font (20px+), prominent styling
- [ ] CTA button: Shows actual calculated total

---

### 5. Create 📱 Order Confirmation (20 min)
**New frame (04e):**

Content:
- [ ] Success message: "Thank you for your order!"
- [ ] Order number (24px+, bold, prominent)
- [ ] Confirmation message: "Check your email for confirmation"
- [ ] Order details summary (items, quantities, total, shipping address)
- [ ] "Track your order" link (if applicable)
- [ ] "Continue Shopping" CTA button
- [ ] Optional: "View Your Account" link

**Annotations:**
- [ ] Order number: Copy-to-clipboard button (optional)
- [ ] Email confirmation: Visual indicator that email was sent
- [ ] Tracking: External link or internal order tracking page
- [ ] CTAs: Primary action ("Continue Shopping"), secondary ("View Account")

---

### 6. Create 🖥️ Cart & Checkout Desktop (40 min)
**New frame (04 combined):**

Layout: Two-column (form left 60%, sidebar right 40%)

Sections:
- [ ] **Cart Page:**
  - Cart items in table layout (columns: Product, Qty, Price, Total)
  - Quantity adjusters
  - Remove item buttons
  - Order summary sidebar (sticky: Subtotal, Shipping, Tax, Total)
  - CTAs in sidebar: Apple Pay, Guest Checkout

- [ ] **Checkout Flow:**
  - Progress stepper at top (visual breadcrumb: Shipping → Payment → Review)
  - Form sections below stepper
  - Shipping form (two-column layout where applicable)
  - Payment form (card fields + billing checkbox)
  - Review section (all order details)
  - Order summary sidebar remains sticky throughout

**Key Desktop Differences from Mobile:**
- Sidebar always visible (no sticky scrolling needed)
- Form fields side-by-side where appropriate
- All steps visible in vertical scroll (not multi-screen wizard)
- Stepper at top shows progress
- Hover states on interactive elements
- More spacious layout (1440px width)

**Annotations:**
- [ ] Stepper states: Current step highlighted, previous steps marked complete
- [ ] Form layout: Indicate two-column sections
- [ ] Sidebar: Show it remains sticky while scrolling main content
- [ ] All same interactive annotations as mobile, plus hover states

---

### 7. Add Flow Visualization for Cart/Checkout (25 min)

**Primary Flow:**
```
Enter Cart
    ↓
[View items] → [Adjust quantities] → [Calculate shipping]
    ↓
[Choose checkout method: Apple Pay OR Guest Checkout]
    ↓ (if Apple Pay) → One-tap checkout → Confirmation
    ↓ (if Guest) → Continue to Shipping form
         ↓
    [Enter shipping info] → [Validate] → Continue to Payment
         ↓
    [Enter payment info] → [Validate] → Continue to Review
         ↓
    [Verify order] → [Place Order] → Confirmation
```

**Color coding:**
- Primary path: Brand color (#8B6F47)
- Apple Pay shortcut: Secondary color (#666666)
- Validation success: Green (#4CAF50)
- Validation error: Alert color (#C65D47)

---

## QA Checklist (All Frames)

For each of the 13 mid-fi frames, verify:

### Content & Structure
- [ ] Frame dimensions correct (Mobile 375px or Desktop 1440px width)
- [ ] All sections present (header, content, footer)
- [ ] Layout matches lo-fi wireframe
- [ ] Margins and gutters correct (Mobile: 16px, Desktop: 80px)
- [ ] Responsive behavior noted

### Interaction Flows
- [ ] Primary user flow visualized with arrows
- [ ] Flow steps numbered and labeled
- [ ] Secondary flows shown (alternatives)
- [ ] Flow colors consistent (primary/secondary/error)

### Interactive Element Annotations
- [ ] All clickable elements identified
- [ ] Annotations include: Action → Destination
- [ ] Touch targets noted (44×44px minimum)
- [ ] State changes documented
- [ ] Component library references included

### Component Mapping
- [ ] All components linked to design system
- [ ] Component variants specified (size, color, state)
- [ ] Usage examples clear
- [ ] Sizing specifications noted

### States & Accessibility
- [ ] Hover states documented (desktop)
- [ ] Active/pressed states shown
- [ ] Disabled states explained
- [ ] Focus states visible (keyboard navigation)
- [ ] ARIA labels and accessibility notes included
- [ ] Alt text placeholders for images

### Mobile vs Desktop
- [ ] Responsive differences clearly noted
- [ ] Layout changes explained
- [ ] Sticky element behavior documented
- [ ] Touch-friendly spacing confirmed (mobile)
- [ ] Hover effects only on desktop

---

## Deliverables Location

### Save All to Project Structure:
```
/05_Design/
├── MIDFI_CREATION_SESSION_PLAN.md (this file) ✅
├── wireframes/
│   ├── lofi/
│   │   └── [existing lo-fi SVGs]
│   └── midfi/
│       ├── MIDFI_FRAMES_COMPLETE.md
│       └── MIDFI_ANNOTATION_KEY.md
│
└── FIGMA FILES:
    ├── Mobile Mid-Fi page (5 existing + 6 new)
    └── Desktop Mid-Fi page (create new, 3 frames)
```

### Documents to Create:
1. **MIDFI_FRAMES_COMPLETE.md** - Completion status per frame
2. **MIDFI_ANNOTATION_KEY.md** - Legend for all annotation types
3. **MIDFI_COMPONENT_REFERENCE.md** - Map of components used

---

## Timeline & Milestones

| Session | Focus | Frames | Duration | Status |
|---------|-------|--------|----------|--------|
| 1 | Homepage | 2 (Mobile + Desktop) | 2-3 hrs | 🟡 Ready |
| 2 | PDP + Artisan | 4 (2 mobile + enhance 2 desktop) | 2-3 hrs | 🟡 Ready |
| 3 | Cart/Checkout | 5 (mobile + desktop) | 2.5-3 hrs | 🟡 Ready |
| QA | Final check | All 13 | 1 hr | ⏳ After content |

**Total Time:** 8-10 hours (can be compressed to 2 intensive days or spread over 1 week)

---

## Success Metrics

**Mid-Fi Phase Complete When:**
- [x] All 13 frames created and organized
- [x] Each frame has primary user flow visualized
- [x] All interactive elements annotated
- [x] All components referenced to design system
- [x] States documented (hover, active, disabled, focus)
- [x] Accessibility notes complete
- [x] Ready for Phase 5D (Hi-Fi) mockup application
- [x] All documentation complete and linked

---

## Next Steps

### Immediately After Mid-Fi:
1. Export all 13 frames as PNG/SVG for portfolio
2. Create Mid-Fi summary document for review
3. Document any design decisions/exceptions

### Before Phase 5D (Hi-Fi):
1. Review design system colors, typography, components
2. Prepare component library in Figma
3. Set up Hi-Fi file structure
4. Plan component application strategy

### Phase 5D Readiness:
- Mid-Fi serves as complete specification
- Hi-Fi applies visual design system
- Components are pre-selected
- Interactions documented for prototype

---

## Notes & Observations

### Design System Integration Points
- All buttons must use Button components (Primary, Secondary, Icon)
- All form inputs must use Input components with labels
- All product cards must use Card_Product component
- All badges must use Badge component (Verified, Icons, etc.)
- All text must follow typography scale (H1-H6, Body, Caption)
- All colors must use color tokens from design system

### Developer Handoff Preparation
- Mid-Fi creates complete spec document
- All interactions clearly documented
- Component library pre-selected
- Measurements and spacing precise
- States and variations defined

### Quality Standards Applied
- WCAG 2.1 AA accessibility verified
- 44×44px minimum touch targets
- 8px grid alignment maintained
- Consistent spacing applied
- Responsive behavior documented

---

## Questions & Clarifications

**For Jim before starting:**

1. Annotation detail level - numbered steps or conceptual flows?
2. Should we show error paths (form validation failures)?
3. Component library reference format - use exact names?
4. Include animation/transition notes?
5. Any screens/flows beyond these 4 core user journeys?

---

**Status:** 🟡 Ready to Begin Implementation  
**Created:** December 19, 2025, 10:00 PM  
**Designer:** Jim Zhao  
**Project:** ArtisanCrafts E-Commerce Platform  
**Phase:** 5B→5D Bridge (Mid-Fi Creation)
