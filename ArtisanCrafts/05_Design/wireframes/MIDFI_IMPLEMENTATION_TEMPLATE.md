# Mid-Fi Implementation Template
## ArtisanCrafts E-Commerce Platform — Phase 5D

**Designer:** Jim Zhao  
**Date:** December 19, 2025  
**Status:** 🔵 Ready for SVG Creation

---

## Quick Reference: Creating Mid-Fi SVG Layouts

### File Naming Convention
```
midfi_[screen]_[breakpoint].svg

Examples:
- midfi_homepage_desktop.svg
- midfi_homepage_mobile.svg
- midfi_pdp_desktop.svg
- midfi_pdp_mobile.svg
- midfi_artisan_desktop.svg
- midfi_artisan_mobile.svg
- midfi_cart_desktop.svg
- midfi_cart_mobile.svg
```

### SVG Base Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<svg viewBox="0 0 1440 [HEIGHT]" width="1440" height="[HEIGHT]" xmlns="http://www.w3.org/2000/svg">
  <title>[Screen Name] — [Breakpoint] Mid-Fi Layout</title>
  
  <!-- Background -->
  <rect width="1440" height="[HEIGHT]" fill="#FFFFFF"/>
  
  <!-- Grid (optional, toggle visibility) -->
  <g id="grid-12-column" opacity="0.1" display="none">
    <!-- 12 vertical lines for desktop grid alignment -->
  </g>
  
  <!-- CONTENT LAYERS BELOW -->
  
</svg>
```

### Key Spacing Values (8px Base Unit)
- **xs:** 8px — Tight component spacing
- **sm:** 16px — Related elements spacing
- **md:** 24px — Component group spacing
- **lg:** 40px — Major section breaks
- **xl:** 64px — Hero-to-content, page breaks
- **xxl:** 80px — Desktop page margins

### Component Heights
- **Touch targets (mobile):** 44×44px minimum
- **Standard buttons:** 48px height
- **Large mobile CTAs:** 56px height
- **Form inputs:** 48px height (matches buttons)
- **Header:** 64px height

### Color Tokens (From Phase 5C)
```
Primary: #8B6F47
Primary-Hover: #6B5D54
Text-Primary: #2C1810
Text-Secondary: #6B5D54
Text-Tertiary: #978D85
Background: #FFFFFF
Background-Subtle: #F5EFE7
Border-Light: #E8DED0
Border-Medium: #D4C5B9
Accent-Secondary: #C65D47
```

### Grid Systems
**Desktop (1440px):**
- Margins: 80px left/right
- Content width: 1280px
- Columns: 12 at 76px each
- Gutters: 24px between columns

**Mobile (375px):**
- Margins: 16px left/right
- Content width: 343px
- Columns: 4 at 69.75px each
- Gutters: 16px between columns

---

## Implementation Checklist

### Before Creating SVGs
- [ ] Review Wireframe_Planning_Document.md (screen layouts)
- [ ] Review structural_foundation_documentation.md (grid/spacing)
- [ ] Review component_inventory.md (component specs)
- [ ] Review PHASE_5C_VISUAL_DESIGN_SYSTEM.md (colors/typography)

### While Creating Each SVG
- [ ] ✅ Set viewBox and width/height correctly
- [ ] ✅ Name all groups semantically (e.g., `Header—sticky`, `Section—Hero`)
- [ ] ✅ Use phase 5C color hex values exactly
- [ ] ✅ Apply 8px grid spacing (xs, sm, md, lg, xl)
- [ ] ✅ Use correct component dimensions:
  - Buttons: 48px height (56px for mobile CTAs)
  - Product cards: 280×420px (desktop), 180×260px (mobile)
  - Form inputs: 48px height, min 320px width
- [ ] ✅ Include touch targets: 44×44px minimum (mobile)
- [ ] ✅ Add accessibility annotations (alt text notes, labels)
- [ ] ✅ Add responsive behavior notes (mobile vs. desktop)

### After Creating SVG
- [ ] Validate SVG syntax (no unclosed tags)
- [ ] Test SVG in browser (opens cleanly)
- [ ] Remove any CSS styles (use fill/stroke attributes)
- [ ] Remove external image references (use placeholders)
- [ ] Prepare for Figma import (copy SVG code)

### Figma Import
- [ ] Copy SVG XML code
- [ ] Create new Figma frame (correct dimensions)
- [ ] Paste SVG (Cmd+V / Ctrl+V)
- [ ] Verify all layers imported with group names intact
- [ ] Test all components are editable

### Component Creation in Figma
- [ ] Convert button groups to components
- [ ] Add variants: Default, Hover, Active, Disabled, Focus
- [ ] Convert form inputs to components
- [ ] Add variants for input states
- [ ] Convert product cards to components
- [ ] Add variants: Desktop, Mobile, (optional) Hover

### Prototype Interactions
- [ ] Link buttons to target screens (navigation)
- [ ] Add click/hover interactions on buttons
- [ ] Map form input states (click → focused)
- [ ] Create flow between 4 main screens
- [ ] Test prototype preview

---

## Screen-Specific Details

### Homepage (Desktop 1440px)
**File:** `midfi_homepage_desktop.svg`  
**Height:** ~2,600px

**Sections:**
1. Header (64px sticky)
2. Hero: Maker Spotlight (480px)
3. Trust Signals Bar (64px)
4. Navigation CTAs (48px)
5. Gift Guide Tiles (240px)
6. Featured Products Grid (880px) — 2 rows × 4 cols
7. How It Works (280px)
8. Values Filter Bar (56px)
9. Footer (200px)

**Key spacing:**
- Between major sections: xl (64px)
- Product card gaps: md (24px)
- Hero content internal: lg (40px) between heading and CTA

### Homepage (Mobile 375px)
**File:** `midfi_homepage_mobile.svg`  
**Height:** ~4,200px

**Sections:**
1. Header (64px sticky)
2. Hero (60% viewport = ~400px)
3. Trust Signals (single-column)
4. Browse CTAs (stacked)
5. Gift Guides (horizontal scroll, annotated)
6. Featured Products (2-col grid)
7. How It Works (stacked)
8. Footer

**Key differences:**
- Single column (343px content width)
- Full-width buttons and inputs
- 2-column product grid
- Horizontal scroll sections noted

### Product Detail Page (Desktop 1440px)
**File:** `midfi_pdp_desktop.svg`  
**Height:** ~2,400px

**Layout:** Two-column
- Left (60%, 760px): Image gallery
- Right (40%, 488px): Sticky sidebar with product info, CTA, specs

**Sections:**
1. Header (64px sticky)
2. Main gallery (600×600px image + thumbnails)
3. Quick info bar (sticky)
4. Specifications accordion
5. Add to Cart + Apple Pay (sticky sidebar)
6. Reviews section (full-width below gallery)
7. More from Maker (4-col grid)
8. Footer

### Product Detail Page (Mobile 375px)
**File:** `midfi_pdp_mobile.svg`  
**Height:** ~3,200px

**Layout:** Single column
- Vertical scrolling flow
- Image carousel (swipeable, noted)
- Sticky Add to Cart button at bottom (56px)

**Sections:**
1. Header (sticky)
2. Image carousel (full-width, swipeable, annotated)
3. Quick info bar
4. Maker snippet card
5. Specifications (accordion, headline specs visible)
6. Add to Cart button (sticky bottom, 56px)
7. Apple Pay button
8. Shipping calculator
9. Reviews (photo grid, 2-col)
10. More from Maker (2-col)

### Artisan Profile (Desktop 1440px)
**File:** `midfi_artisan_desktop.svg`  
**Height:** ~2,800px

**Layout:** Two-column (60/40 split)
- Left (40%, 576px): Bio, follow CTAs, values
- Right (60%, 864px): Process photos (2×3 grid)

**Sections:**
1. Header (sticky)
2. Hero image (full-width, full-bleed, 1440×640px)
3. Maker header + follow CTAs
4. Bio + Process photos (two-column)
5. Shop This Maker (4-col grid)
6. Customer reviews
7. Instagram feed (2×3)
8. Footer

### Artisan Profile (Mobile 375px)
**File:** `midfi_artisan_mobile.svg`  
**Height:** ~3,600px

**Layout:** Single column

**Sections:**
1. Header (sticky)
2. Hero image (full-width, 60% viewport height)
3. Maker header (stacked)
4. Follow CTAs (stacked buttons)
5. Bio
6. Process photos (horizontal scroll, annotated)
7. Values cards (stacked)
8. Shop This Maker (2-col)
9. Customer reviews
10. Instagram feed (2-col)

### Cart & Checkout (Desktop 1440px)
**File:** `midfi_cart_desktop.svg`  
**Height:** ~1,600px

**Layout:** Two-column (60/40)
- Left (60%): Cart items, shipping calculator
- Right (40%, sticky): Order summary, CTAs

**Sections:**
1. Header (sticky)
2. Cart items (variable height, stacked)
3. Shipping calculator
4. Checkout flow indicator (step 1 of 3)
5. Order total (sticky sidebar)
6. Apple Pay + Guest Checkout (sticky sidebar)
7. Footer (minimal)

### Cart & Checkout (Mobile 375px)
**File:** `midfi_cart_mobile.svg`  
**Height:** ~2,000px

**Layout:** Single column, multi-step wizard

**Sections:**
1. Header (sticky)
2. Cart items (full-width cards)
3. Shipping calculator
4. Order total
5. Apple Pay button (sticky bottom, 56px)
6. Guest Checkout button (below Apple Pay)
7. Optional sign-in link

**Step 2 (Shipping Form):**
- Replaces cart items content
- Single-column form (email, address fields)
- Continue to Payment CTA (sticky bottom)

**Step 3 (Payment Form):**
- Single-column form (card fields)
- Trust badges
- Continue to Review CTA (sticky bottom)

**Step 4 (Review/Confirmation):**
- Order summary
- Editable sections (tap to return)
- Place Order CTA (sticky bottom, shows total)

---

## SVG Code Snippets (Copy & Modify)

### Button Component

```xml
<!-- Primary Button (48px height standard) -->
<g id="Button/Primary—default">
  <rect x="0" y="0" width="200" height="48" rx="4" fill="#8B6F47"/>
  <text x="100" y="29" text-anchor="middle" font-family="Inter" font-size="16" font-weight="600" fill="#FDFBF7">
    Button Text
  </text>
</g>

<!-- Primary Button (56px height for mobile CTAs) -->
<g id="Button/Primary—large">
  <rect x="0" y="0" width="100%" height="56" rx="4" fill="#8B6F47"/>
  <text x="50%" y="35" text-anchor="middle" font-family="Inter" font-size="16" font-weight="600" fill="#FDFBF7">
    Button Text
  </text>
</g>

<!-- Secondary Button -->
<g id="Button/Secondary—default">
  <rect x="0" y="0" width="200" height="48" rx="4" fill="none" stroke="#8B6F47" stroke-width="2"/>
  <text x="100" y="29" text-anchor="middle" font-family="Inter" font-size="16" font-weight="600" fill="#8B6F47">
    Button Text
  </text>
</g>
```

### Product Card (Desktop)

```xml
<g id="Component/ProductCard—desktop">
  <!-- Card container -->
  <rect x="0" y="0" width="280" height="420" rx="8" fill="#FFFFFF" stroke="#E8DED0" stroke-width="1"/>
  
  <!-- Product Image -->
  <rect x="0" y="0" width="280" height="280" rx="8" fill="#E8DED0"/>
  <text x="140" y="140" text-anchor="middle" font-size="14" fill="#978D85">
    [Product Image - 1:1]
  </text>
  
  <!-- Wishlist Icon -->
  <g id="Button/IconButton—heart—default">
    <rect x="232" y="8" width="40" height="40" rx="50%" fill="#FFFFFF" opacity="0.95" stroke="#E8DED0" stroke-width="1"/>
    <text x="252" y="28" text-anchor="middle" font-size="20">♡</text>
  </g>
  
  <!-- Content -->
  <text x="16" y="310" font-family="Inter" font-size="12" font-weight="600" fill="#978D85" text-transform="uppercase">
    CERAMICS
  </text>
  <text x="16" y="338" font-family="Playfair Display" font-size="18" font-weight="600" fill="#2C1810">
    Handcrafted Bowl
  </text>
  <text x="16" y="362" font-family="Inter" font-size="14" fill="#6B5D54">
    by Sarah Martinez
  </text>
  <text x="16" y="398" font-family="Inter" font-size="20" font-weight="700" fill="#8B6F47">
    $45.00
  </text>
</g>
```

### Form Input (Text)

```xml
<!-- Default state -->
<g id="Form/TextInput—default">
  <rect x="0" y="0" width="320" height="48" rx="4" fill="#FFFFFF" stroke="#D4C5B9" stroke-width="1"/>
  <text x="16" y="32" font-family="Inter" font-size="16" fill="#978D85">
    Placeholder text...
  </text>
</g>

<!-- Focused state -->
<g id="Form/TextInput—focused">
  <rect x="0" y="0" width="320" height="48" rx="4" fill="#FFFFFF" stroke="#8B6F47" stroke-width="2"/>
  <text x="16" y="32" font-family="Inter" font-size="16" fill="#2C1810">
    user input
  </text>
  <!-- Focus ring -->
  <rect x="-2" y="-2" width="324" height="52" rx="4" fill="none" stroke="#8B6F47" stroke-width="2" opacity="0.3"/>
</g>
```

### Sticky Header

```xml
<g id="Header—sticky">
  <!-- Background -->
  <rect x="0" y="0" width="1440" height="64" fill="#F5EFE7"/>
  
  <!-- Logo -->
  <circle cx="120" cy="32" r="20" fill="#8B6F47"/>
  <text x="120" y="37" text-anchor="middle" font-family="Playfair Display" font-size="28" font-weight="700" fill="#FDFBF7">
    AC
  </text>
  
  <!-- Search -->
  <rect x="400" y="12" width="600" height="40" rx="20" fill="#FFFFFF" stroke="#D4C5B9" stroke-width="1"/>
  <text x="420" y="35" font-family="Inter" font-size="14" fill="#978D85">
    Search for handcrafted items...
  </text>
  
  <!-- Cart Icon -->
  <circle cx="1320" cy="32" r="20" fill="none" stroke="#8B6F47" stroke-width="2"/>
  <text x="1320" y="38" text-anchor="middle" font-size="16" fill="#8B6F47">🛒</text>
  <circle cx="1336" cy="20" r="8" fill="#C65D47"/>
  <text x="1336" y="24" text-anchor="middle" font-size="10" font-weight="700" fill="#FFFFFF">3</text>
</g>
```

---

## Annotation Examples (For Accessibility & Interaction)

### Alt Text Annotation

```xml
<!-- Add this as text layer note -->
<text x="0" y="-20" font-size="10" fill="#C65D47" font-style="italic">
  A11y Note: Product Image — Alt: "Handcrafted ceramic bowl in natural clay color, photographed from above"
</text>
```

### Interaction Annotation

```xml
<!-- Add near interactive elements -->
<text x="0" y="-20" font-size="10" fill="#6B5D54" font-style="italic">
  Interaction: Click → Navigate to Product Detail Page (PDP)
</text>
```

### Responsive Behavior Annotation

```xml
<!-- Add at bottom of layout -->
<text x="80" y="2550" font-size="10" fill="#978D85" font-style="italic">
  Mobile Note: Gift guides displayed in horizontal scroll (visible 3 at a time, swipe for more)
</text>
```

---

## Validation Before Figma Import

### SVG Structure Check
- [ ] Valid XML (<?xml version="1.0"?>)
- [ ] Closed tags (<rect/>, </g>, etc.)
- [ ] Named groups using semantic IDs
- [ ] ViewBox matches dimensions
- [ ] No CSS styles (use fill/stroke attributes)
- [ ] No external image references

### Content Check
- [ ] All spacing uses 8px grid tokens
- [ ] Component dimensions match specs:
  - Buttons: 48px (56px for mobile)
  - Cards: 280×420px (desktop), 180×260px (mobile)
  - Inputs: 48px height
- [ ] Colors match Phase 5C palette exactly
- [ ] Touch targets ≥44×44px
- [ ] Text uses proper `<text>` elements

### Annotation Check
- [ ] Accessibility notes present
- [ ] Interaction paths documented
- [ ] Responsive behavior explained
- [ ] Layer names semantic and consistent

---

## Related Documents

- **Wireframe Planning:** `/05_Design/wireframes/Wireframe_Planning_Document.md`
- **Structural Foundation:** `/05_Design/component_library/structural_foundation_documentation.md`
- **Component Inventory:** `/05_Design/component_library/component_inventory.md`
- **Visual Design System:** `/05_Design/component_library/PHASE_5C_VISUAL_DESIGN_SYSTEM.md`
- **Figma Implementation:** `/05_Design/component_library/PHASE_5C_IMPLEMENTATION_GUIDE.md`

---

## Quickstart Command

**Ready to start?**

1. Copy SVG template above
2. Open text editor (VS Code, Sublime, etc.)
3. Paste and customize for your screen
4. Save as `midfi_[screen]_[breakpoint].svg`
5. Validate XML syntax
6. Copy-paste into Figma (Cmd+V / Ctrl+V)

**Expected time per screen:**
- Desktop: 2-3 hours (complex layouts)
- Mobile: 2-3 hours (single-column, more variations)
- **Total for 8 files: 16-24 hours** (or ~4-6 hours with experience)

---

## Questions?

Refer to:
- Phase 5D Mid-Fi Layout Guide (comprehensive)
- Wireframe Planning Document (screen layouts)
- Component Inventory (component specs)
- PHASE_5C Visual Design System (colors, typography)

---

**Status:** 🔵 Ready for Implementation  
**Created:** December 19, 2025  
**Designer:** Jim Zhao  
**Project:** ArtisanCrafts UI/UX Capstone

*Last Updated: December 19, 2025*
