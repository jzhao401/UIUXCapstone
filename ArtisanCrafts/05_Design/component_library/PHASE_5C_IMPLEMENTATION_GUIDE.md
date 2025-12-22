# Phase 5C Implementation Guide — Figma Updates Required

**Project:** ArtisanCrafts E-Commerce Platform  
**Status:** Visual Design System Specifications Complete → **Figma Implementation In Progress**  
**Date:** December 19, 2025  

---

## ✅ What's Complete

### Documentation & Specifications
- ✅ **PHASE_5C_VISUAL_DESIGN_SYSTEM.md** — Complete visual specifications
- ✅ **Color Palette** — All brand, neutral, and semantic colors defined with WCAG AA compliance verified
- ✅ **Typography System** — Font families, scale (H1-Caption), weights, line heights, letter spacing
- ✅ **Component Specifications** — Visual details for all 7 component categories
- ✅ **State Variations** — Complete state documentation for all interactive elements
- ✅ **Implementation Checklist** — Task tracking for Figma work and developer handoff
- ✅ **Structural Foundation (Phase 5A)** — Grid, spacing, layout patterns, sizing already complete

### Design System Foundation
- ✅ Grid systems documented (12-col desktop, 4-col mobile)
- ✅ Spacing scale (8px base: xs 8px → xxl 80px)
- ✅ Touch target minimums (44×44px, 48×48px standard)
- ✅ Component sizing standards documented
- ✅ Layout patterns (single-column, 60/40 sidebar, product grids)

---

## ⏳ What Needs Figma Implementation

### Priority 1: Core Components (Essential for Hi-Fi Mockups)

#### Buttons
- [ ] Primary Button — Create with 5 states (default, hover, active, disabled, focus)
  - Setup as Figma component with variants
  - Apply correct colors: #8B6F47 (default), #6B5D54 (hover)
  - Add shadow states and focus outline
  
- [ ] Secondary Button — 4 states (default, hover, active, disabled)
  - Border-based style with color changes
  - Hover background #F5EFE7
  
- [ ] Icon Buttons (Wishlist, Cart, Search) — 48×48px
  - Create as separate components
  - Include hover/active states

#### Form Elements
- [ ] Text Input — 5 states (default, focused, filled, error, disabled)
  - 320×48px dimensions
  - Proper label and helper text positioning
  - Error state with #C65D47 border
  
- [ ] Search Input — Pill-shaped variant
  - 400×48px, border-radius 24px
  - Icon positioning (search icon left)
  
- [ ] Checkboxes — 4 states (unchecked, checked, indeterminate, disabled)
  - 24×24px with 2px borders
  - Checkmark styling
  
- [ ] Radio Buttons — 3 states (unselected, selected, disabled)
  - Circular 24px with inner circle on select

#### Product Cards
- [ ] Desktop Card (280×420px)
  - Image area 280×280px
  - Content layout: category, title, maker, price
  - Wishlist icon top-right
  - Hover state: scale 1.02, shadow
  
- [ ] Mobile Card (180×260px) — Compact variant
  - Image 180×180px
  - Simplified content
  
- [ ] Skeleton Loader (280×420px)
  - Shimmer animation placeholder

---

### Priority 2: Navigation & Status (For Screen Layout)

#### Navigation
- [ ] Breadcrumbs
  - Typography: Inter 14px, links #8B6F47
  
- [ ] Tabs Component
  - 48px height, 3px underline indicator
  - Active/inactive states
  
- [ ] Pagination
  - 40×40px buttons
  - States: default, active, hover, disabled

#### Badges & Status
- [ ] Status Badges (NEW, SALE, FEATURED, LIMITED)
  - 28px height, pill shape (border-radius 14px)
  - Different colors per badge type
  
- [ ] Category Tags/Filters
  - 32px height, toggle between active/inactive
  - Color changes: #8B6F47 on active
  
- [ ] Verified Badge
  - Small icon badge for artisan verification

---

### Priority 3: Alerts & States

#### Alerts (Optional for MVP)
- [ ] Success Alert — #F5EFE7 background, #8B6F47 border
- [ ] Error Alert — #FEF5F3 background, #C65D47 border
- [ ] Info Alert — #F5F7FA background, #6B5D54 border

#### Loading States
- [ ] Loading Spinner — 40px diameter, rotating animation
- [ ] Progress Bar — 8px height with animated fill
- [ ] Skeleton Loader — Shimmer animation

---

## Figma Implementation Strategy

### Step 1: Organize Figma Pages
```
Design System (Main page - structure already exists)
├─ 01_Colors
├─ 02_Typography  
├─ 03_Buttons
├─ 04_Forms
├─ 05_Cards
├─ 06_Navigation
├─ 07_Badges
├─ 08_Alerts
├─ 09_Loading States
└─ 10_Icon Library
```

### Step 2: Create Components with Variants
For each component:
1. **Create main component** in Figma with proper structure
2. **Add design tokens** (colors, typography styles)
3. **Create variants** for each state (default, hover, active, disabled, focus)
4. **Document in description** for developer reference

**Example: Primary Button**
```
Component Name: Button/Primary
Variants:
  - State: Default / Size: Standard (48px)
  - State: Hover / Size: Standard
  - State: Active / Size: Standard
  - State: Disabled / Size: Standard
  - State: Focus / Size: Standard
```

### Step 3: Apply Design Tokens
- Create color styles in Figma for each color token
- Create text styles for each typography level
- Use these in components for consistency

### Step 4: Document Each Component
In Figma component description, include:
```
Component: Primary Button
States: Default, Hover, Active, Disabled, Focus
Size: 48px height (standard), 56px (mobile CTA)
Spacing: 16px horizontal padding
Typography: Inter 16px 600 weight
Colors: 
  - Default: #8B6F47
  - Hover: #6B5D54
  - Disabled: #D4C5B9
Notes: Use for main CTAs (Add to Cart, Checkout, etc.)
```

### Step 5: Organize for Developer Handoff
- Group related components in sections
- Create a "Components Overview" page with all variants
- Export specs with measurements and colors
- Prepare dev handoff annotations

---

## Color Tokens to Add to Figma

Create Color Styles with these tokens:

**Primary Colors**
- Primary/Dark: #8B6F47
- Primary/Hover: #6B5D54
- Accent/Secondary: #C65D47
- Accent/Light: #E8D5C4

**Neutral Colors**
- Text/Primary: #2C1810
- Text/Secondary: #6B5D54
- Text/Tertiary: #978D85
- Background/Primary: #FFFFFF
- Background/Subtle: #F5EFE7
- Border/Light: #E8DED0
- Border/Medium: #D4C5B9

**Semantic Colors**
- Success: #5B8C5A
- Warning: #D4A574
- Error: #C65D47
- Info: #5B7D8C

---

## Typography Styles to Add to Figma

Create Text Styles for each level:
- H1 / Playfair Display 48px 700
- H2 / Playfair Display 36px 700
- H3 / Playfair Display 28px 700
- H4 / Inter 18px 700
- Body/Large / Inter 18px 400
- Body/Standard / Inter 16px 400
- Body/Small / Inter 14px 400
- Label / Inter 14px 600
- Caption / Inter 12px 400
- Overline / Inter 12px 700
- Button / Inter 16px 600
- Input / Inter 16px 400

---

## Timeline & Dependencies

### Can Start Immediately
1. Organize Figma file structure
2. Add all color styles
3. Add all typography styles
4. Create button components

### Depends on Phase 5B (Wireframes)
- See exact measurements and spacings in wireframe context
- Understand component sizing in actual layouts
- Validate color/typography choices with full page context

### Before Phase 5D (Hi-Fi Mockups)
1. All components must be created with variants
2. All states must be visually specified
3. Accessibility must be verified (contrast, focus states)
4. Components ready to apply to wireframe screens

---

## Quality Checklist Before Developer Handoff

### Component Completeness
- [ ] All components have all documented states
- [ ] Hover states provide clear visual feedback
- [ ] Focus states have visible 2px outlines
- [ ] Disabled states are desaturated and clear
- [ ] Touch targets ≥44×44px (including spacing)

### Visual Consistency
- [ ] Colors match hex values exactly
- [ ] Typography matches scale (sizes, weights, line heights)
- [ ] Spacing follows 8px grid
- [ ] Border radius consistent (4px standard, 8px cards, 24px pills)
- [ ] Shadows consistent across components

### Accessibility Verification
- [ ] All text meets 4.5:1 contrast ratio (WCAG AA)
- [ ] Focus indicators visible and obvious
- [ ] Color not used as only indicator
- [ ] Interactive elements ≥44px (mobile), ≥32px (desktop)
- [ ] No animations causing motion sickness (< 3 seconds)

### Documentation
- [ ] Each component has usage notes
- [ ] Component variants clearly labeled
- [ ] Measurements annotated for key elements
- [ ] Developer notes included in component descriptions
- [ ] This specification linked in Figma file

---

## Files Reference

**Local Project Files:**
- `/05_Design/component_library/PHASE_5C_VISUAL_DESIGN_SYSTEM.md` — This document (specifications)
- `/05_Design/component_library/component_inventory.md` — Detailed component specs
- `/05_Design/component_library/structural_foundation_documentation.md` — Grid & spacing
- `/05_Design/component_library/usage_guidelines.md` — Implementation guidance

**Figma File:**
- Link: https://www.figma.com/design/646WtT37Ddvw5MBout8O3m/Artisan-Craft?node-id=9-2431
- Current status: Phase 5A complete, Phase 5C specs ready

---

## Next: Phase 5D (Hi-Fi Mockups)

Once all components are created in Figma with proper states and styling:

1. **Create hi-fi mockups** for 4 priority screens
   - Homepage / Product Discovery
   - Product Detail Page (PDP)
   - Artisan Profile & Process
   - Cart / Checkout Flow

2. **Apply visual components** to wireframe layouts

3. **Add real content** (product images, copy, testimonials)

4. **Validate accessibility** on final mockups

5. **Prepare for Phase 08: Handoff** with dev specs and assets

---

**Status:** ✅ Specifications Complete → ⏳ Figma Implementation In Progress  
**Next Step:** Create components in Figma using this specification  
**Estimated Completion:** When all components have variants and are documented

---

*Document created: December 19, 2025*  
*Designer: Jim Zhao*  
*Project: ArtisanCrafts UI/UX Capstone*