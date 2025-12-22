# Structural Foundation Documentation — Phase 5A
**ArtisanCrafts UI/UX Capstone Project**

**Created By:** Jim Zhao  
**Date:** December 19, 2025  
**Status:** ✅ Complete  
**Purpose:** Define grid systems, spacing standards, component sizing, and layout patterns before lo-fi wireframe creation

---

## Document Purpose

This document defines the **structural foundation** of the ArtisanCrafts design system—the underlying rules and systems that govern layout, spacing, and component sizing across all breakpoints. These standards **must be established before creating wireframes** (Phase 5B) because they determine how content is organized and positioned on the page.

**Critical Distinction:**
- **Structural Foundation (5A):** Grid, spacing, sizing rules → **Before wireframes**
- **Visual Design (5C):** Colors, typography, styling → **After wireframes**

---

## Table of Contents

1. [Grid Systems](#grid-systems)
2. [Spacing System](#spacing-system)
3. [Component Sizing Standards](#component-sizing-standards)
4. [Layout Patterns](#layout-patterns)
5. [Usage Guidelines](#usage-guidelines)
6. [Quality Assurance](#quality-assurance)

---

## Grid Systems

### Desktop Grid (1440px Viewport)

**Specifications:**
- **Viewport Width:** 1440px
- **Content Width:** 1280px (max-width for content)
- **Side Margins:** 80px each side
- **Columns:** 12 columns
- **Column Width:** 76px each
- **Gutters:** 24px between columns

**Formula:**
```
Content Width = (Columns × Column Width) + ((Columns - 1) × Gutter Width)
1280px = (12 × 76px) + (11 × 24px)
1280px = 912px + 264px = 1176px + 104px margin = 1280px ✓
```

**Usage:**
- **Full-width content:** Spans all 12 columns (1280px)
- **Two-column layouts:** 7 columns + gutter + 4 columns (60/40 split for PDP)
- **Three-column layouts:** 4 + 4 + 4 columns (equal thirds)
- **Four-column product grids:** 3 columns per card

**Visual Reference:**
See `component_library_with_structural_foundation.svg` Section 0.1 for grid visualization

---

### Mobile Grid (375px Viewport)

**Specifications:**
- **Viewport Width:** 375px
- **Content Width:** 343px
- **Side Margins:** 16px each side
- **Columns:** 4 columns
- **Column Width:** 69.75px each
- **Gutters:** 16px between columns

**Formula:**
```
Content Width = (Columns × Column Width) + ((Columns - 1) × Gutter Width)
343px = (4 × 69.75px) + (3 × 16px)
343px = 279px + 48px = 327px + 16px margin = 343px ✓
```

**Usage:**
- **Single-column layouts:** All 4 columns (343px width)
- **Two-column product grids:** 2 columns per card
- **Forms:** Full-width inputs span all 4 columns
- **CTAs:** Full-width sticky buttons span all 4 columns

**Visual Reference:**
See `component_library_with_structural_foundation.svg` Section 0.1 for grid visualization

---

### Breakpoint Strategy

| Breakpoint | Grid System | Use Case |
|------------|-------------|----------|
| **375px** (Mobile) | 4-column grid, 16px margins | Primary mobile experience (iPhone SE, base size) |
| **768px** (Tablet) | _Not prioritized for MVP_ | Optional future enhancement |
| **1440px** (Desktop) | 12-column grid, 80px margins | Primary desktop experience |

**Responsive Approach:**
- **Mobile-first design:** Start with 375px layouts, scale up to desktop
- **Content priority:** Most important content accessible on mobile
- **Progressive enhancement:** Desktop adds features (hover states, multi-column layouts)

---

## Spacing System

### 8px Base Unit

All spacing in the design system follows an **8px base unit** for consistency, rhythm, and alignment with common screen resolutions.

**Scale:**

| Token | Value | Usage | Example |
|-------|-------|-------|---------|
| **xs** | 8px | Tight spacing within components | Space between icon and text in button |
| **sm** | 16px | Spacing between related elements | Gap between form label and input field |
| **md** | 24px | Spacing between component groups | Space between product card content sections |
| **lg** | 40px | Spacing between major sections | Gap between homepage hero and featured products |
| **xl** | 64px | Hero-to-content, major page breaks | Space after full-width hero image |
| **xxl** | 80px | Page margins (desktop) | Left/right viewport margins on desktop |

**Visual Reference:**
See `component_library_with_structural_foundation.svg` Section 0.2 for spacing scale visualization

---

### Spacing in Context

**Example: Product Card Spacing**

```
[Product Image Area]
    ↓ md (24px) — Image to content transition
[Category Label] — CERAMICS
    ↓ sm (16px) — Category to title
[Product Title] — Handcrafted Bowl
    ↓ xs (8px) — Title to maker (tight relationship)
[Maker Name] — by Sarah Martinez
    ↓ md (24px) — Maker to price (new section)
[Price] — $45.00
```

**Why This Matters:**
- **xs (8px):** Shows tight relationship (title + maker are one unit)
- **sm (16px):** Separates distinct but related info (category from title)
- **md (24px):** Creates visual breaks between major sections (content from price)

---

### Spacing Guidelines

**DO:**
- ✅ Use spacing tokens consistently (xs, sm, md, lg, xl, xxl)
- ✅ Apply larger spacing (lg, xl) for major section breaks
- ✅ Use tighter spacing (xs, sm) within components
- ✅ Maintain consistent spacing across breakpoints (scale proportionally)

**DON'T:**
- ❌ Use arbitrary spacing values (e.g., 13px, 27px)
- ❌ Mix spacing inconsistently (different gaps for similar relationships)
- ❌ Ignore spacing tokens for "just this one case"

---

## Component Sizing Standards

### Touch Target Minimums

**Mobile Touch Targets:**
- **Minimum:** 44×44px (Apple Human Interface Guidelines)
- **Recommended:** 48×48px (our standard for buttons and icons)
- **Rationale:** Prevents mis-taps, improves accessibility, reduces user frustration

**Desktop Click Targets:**
- **Minimum:** 32×32px (mouse precision higher than touch)
- **Standard:** 40-48px (consistency with mobile)

**Visual Reference:**
See `component_library_with_structural_foundation.svg` Section 0.3 for touch target visualization

---

### Button Heights

| Size | Height | Usage | Breakpoint |
|------|--------|-------|------------|
| **Small** | 32px | Compact UI, tags, filters | Desktop only |
| **Medium** | 40px | Secondary actions, less prominent CTAs | Desktop + Mobile |
| **Standard** | 48px | Primary actions, form inputs | Desktop + Mobile (default) |
| **Large** | 56px | Mobile CTAs, sticky checkout buttons | Mobile only |

**Rationale:**
- **48px standard:** Meets 44px minimum with margin, easy to tap/click
- **56px large:** Emphasizes critical mobile CTAs (Add to Cart, Place Order)
- **32px small:** Desktop-only for compact layouts (sufficient for mouse precision)

---

### Form Input Heights

| Component | Height | Width | Notes |
|-----------|--------|-------|-------|
| **Text Input** | 48px | Flexible (min 200px) | Consistent with button height |
| **Textarea** | Variable | Flexible | Minimum 96px (2 rows) |
| **Dropdown** | 48px | Flexible | Matches input height |
| **Checkbox** | 24×24px | Fixed | Within 44px tap target area |
| **Radio Button** | 24×24px circle | Fixed | Within 44px tap target area |

**Padding:**
- **Horizontal:** 16px inside inputs
- **Vertical:** Auto-centered based on line-height

---

### Product Card Dimensions

| Size | Dimensions | Image Size | Breakpoint | Layout |
|------|-----------|------------|------------|--------|
| **Desktop Standard** | 280×420px | 280×280px | 1440px | 4-column grid |
| **Mobile Compact** | 180×260px | 180×180px | 375px | 2-column grid |

**Rationale:**
- **Square product images:** Consistent aspect ratio (1:1) simplifies design system
- **Fixed heights:** Ensures grid alignment, prevents ragged edges
- **Content area proportional:** ~33% of card height for text (title, maker, price)

---

## Layout Patterns

### Pattern 1: Single Column (Mobile)

**Usage:** All mobile layouts, vertical scrolling

**Structure:**
```
[Header - 48-64px fixed]
    ↓ md (24px)
[Hero / Main Content]
    ↓ md (24px)
[Section 2]
    ↓ md (24px)
[Section 3]
    ↓ lg (40px)
[Sticky CTA - 56px fixed]
```

**Characteristics:**
- Single-column vertical flow
- Full-width components (343px content width)
- Sticky CTAs at bottom (56px height)
- No left-right panning (except intentional carousels)

**Examples:**
- Homepage mobile view
- Product detail page mobile
- Cart and checkout flow mobile

**Visual Reference:**
See `component_library_with_structural_foundation.svg` Section 0.4 Pattern 1

---

### Pattern 2: Two-Column Sidebar (Desktop)

**Usage:** Product detail pages, content-heavy layouts

**Structure:**
```
[Main Content - 60% width (7.2 columns)]  |  [Sticky Sidebar - 40% width (4.8 columns)]
                                          |
[Product Gallery]                         |  [Product Info]
                                          |  [Add to Cart]
[Reviews Section]                         |  [Specifications]
                                          |  [Shipping Info]
```

**Specifications:**
- **Left Column:** 60% width (7.2 of 12 columns = 760px)
- **Right Column:** 40% width (4.8 of 12 columns = 488px)
- **Gutter:** 24px between columns
- **Sidebar Behavior:** Sticky positioning (remains visible on scroll)

**Why 60/40 Split:**
- **60% Gallery:** Prioritizes visual product assessment
- **40% Sidebar:** Provides persistent access to key actions (Add to Cart, specs)
- **Research-backed:** Product images are primary decision driver for e-commerce

**Examples:**
- Product detail page desktop
- Artisan profile page desktop (bio left, process photos right)

**Visual Reference:**
See `component_library_with_structural_foundation.svg` Section 0.4 Pattern 2

---

### Pattern 3: Product Grid Layouts

**Desktop (1440px): 4-Column Grid**

**Structure:**
```
[Card 1 - 3 cols]  [Card 2 - 3 cols]  [Card 3 - 3 cols]  [Card 4 - 3 cols]
```

**Specifications:**
- **Card Width:** 280px (spans 3 columns + 2 gutters)
- **Gutter:** 24px horizontal between cards
- **Rows:** 40px vertical spacing between rows
- **Cards per row:** 4

**Mobile (375px): 2-Column Grid**

**Structure:**
```
[Card 1 - 2 cols]  [Card 2 - 2 cols]
[Card 3 - 2 cols]  [Card 4 - 2 cols]
```

**Specifications:**
- **Card Width:** 163.5px (spans 2 columns + 1 gutter)
- **Gutter:** 16px horizontal between cards
- **Rows:** 24px vertical spacing between rows
- **Cards per row:** 2

**Examples:**
- Homepage featured products
- Shop page product listings
- "Shop This Maker" grid on artisan profiles

**Visual Reference:**
See `component_library_with_structural_foundation.svg` Section 0.4 Pattern 3

---

## Usage Guidelines

### When to Use This Document

**During Phase 5B (Lo-Fi Wireframes):**
- ✅ Reference grid systems to position content
- ✅ Apply spacing scale for section gaps
- ✅ Use component sizing standards for buttons, inputs, cards
- ✅ Follow layout patterns for page structures

**During Phase 5C (Visual Design):**
- Use this as structural foundation
- Add colors, typography, visual styling on top
- Maintain grid, spacing, sizing standards

**During Phase 5D (Hi-Fi Mockups):**
- Ensure all designs comply with these standards
- Validate spacing, sizing, grid alignment before handoff

**During Phase 09 (Developer Handoff):**
- Share this document with development team
- Use as reference for CSS grid implementation
- Ensure coded designs match specifications

---

### Design Decisions Framework

**Question:** "Should I use md (24px) or lg (40px) spacing here?"

**Decision Process:**
1. What's the relationship between elements?
   - **Same section/component:** Use sm (16px) or md (24px)
   - **Different major sections:** Use lg (40px) or xl (64px)

2. Does this create a visual hierarchy?
   - **Tighter spacing:** Groups related content together
   - **Wider spacing:** Separates distinct sections

3. Is this consistent with existing patterns?
   - Reference similar components in design system
   - Maintain consistency across all screens

**Example:**
```
Product Title
    ↓ xs (8px) — Tight relationship
Maker Name
    ↓ md (24px) — New information group
Price
    ↓ lg (40px) — Major section break
Customer Reviews
```

---

## Quality Assurance

### Structural Foundation Checklist

Before moving to Phase 5B (wireframes), validate:

#### Grid Compliance
- [ ] Desktop layouts use 12-column grid (76px columns, 24px gutters)
- [ ] Mobile layouts use 4-column grid (69.75px columns, 16px gutters)
- [ ] Content respects 80px desktop margins, 16px mobile margins
- [ ] Multi-column layouts align to grid columns (not arbitrary widths)

#### Spacing Consistency
- [ ] All spacing uses 8px base unit tokens (xs, sm, md, lg, xl, xxl)
- [ ] No arbitrary spacing values (e.g., 13px, 27px, 45px)
- [ ] Consistent spacing for similar relationships (e.g., all card gaps = md)
- [ ] Visual hierarchy clear through spacing (tight = related, wide = separate)

#### Component Sizing
- [ ] All touch targets ≥44×44px (mobile)
- [ ] Primary buttons = 48px height (standard)
- [ ] Mobile CTAs = 56px height (large, sticky)
- [ ] Form inputs = 48px height (consistent with buttons)
- [ ] Product cards = 280×420px (desktop) or 180×260px (mobile)

#### Layout Patterns
- [ ] Mobile uses single-column vertical flow
- [ ] Desktop uses appropriate multi-column layouts (2-col, 4-col grid)
- [ ] Sticky elements behave correctly (headers, CTAs, sidebars)
- [ ] Responsive breakpoints match specifications (375px, 1440px)

---

### Validation Methods

**Visual Inspection:**
- Overlay grid on wireframes in Figma
- Measure spacing with Figma measurement tools
- Check component heights with selection info

**Developer Handoff:**
- Export specs with measurements annotated
- Provide this document as reference
- Review coded implementation against specs

**QA Testing:**
- Test on actual devices (iPhone SE @ 375px, MacBook @ 1440px)
- Validate touch targets on mobile (can user tap accurately?)
- Check spacing consistency across all screens

---

## Related Documents

- **Component Library Visual:** `component_library_with_structural_foundation.svg` — Visual reference for all structural specs
- **Wireframe Planning:** `../wireframes/Wireframe_Planning_Document.md` — Detailed screen planning using this foundation
- **Component Inventory:** `component_inventory.md` — Detailed component specifications
- **Usage Guidelines:** `usage_guidelines.md` — Component usage patterns

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Dec 19, 2025 | Initial structural foundation documentation |

---

**Status:** ✅ Complete — Ready for Phase 5B (Lo-Fi Wireframes)  
**Next Step:** Create lo-fi wireframes using these structural standards  
**Designer:** Jim Zhao  
**Project:** ArtisanCrafts UI/UX Capstone
