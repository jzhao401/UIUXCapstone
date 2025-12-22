# ArtisanCrafts Component Library Inventory

**Project:** ArtisanCrafts E-Commerce Platform  
**Version:** 1.0  
**Date:** December 2024  
**Designer:** Jim Zhao

---

## Overview

This component library provides a comprehensive set of reusable UI components for the ArtisanCrafts e-commerce platform. All components follow atomic design principles and are optimized for responsive design across desktop (1440px) and mobile (375px) breakpoints.

**Design System Foundation:**
- **Typography:** Playfair Display (headings), Inter (body)
- **Color Palette:** Earth tones emphasizing craftsmanship and authenticity
- **Spacing:** 8px base unit grid system
- **Border Radius:** 4px standard, 8px for cards, 24px for pills
- **Accessibility:** WCAG 2.1 AA compliant

---

## 1. Buttons

### 1.1 Primary Buttons
**Purpose:** Main call-to-action elements for critical user interactions

**Specifications:**
- **Size:** 200px × 48px (width flexible, height fixed)
- **Border Radius:** 4px
- **Typography:** Inter, 16px, 600 weight
- **Touch Target:** Minimum 44×44px (mobile)

**States:**
| State | Background | Text Color | Border | Usage |
|-------|------------|------------|--------|-------|
| Default | #8B6F47 | #FDFBF7 | None | Normal interactive state |
| Hover | #6B5D54 | #FDFBF7 | None | Mouse hover |
| Disabled | #D4C5B9 | #978D85 | None | Action unavailable |
| Focus | #8B6F47 | #FDFBF7 | 2px solid #2C1810 | Keyboard focus |

**Use Cases:**
- Add to Cart
- Proceed to Checkout
- Submit Forms
- Primary navigation actions

**Accessibility Notes:**
- Contrast ratio: 5.2:1 (AA compliant)
- Clear focus indicators for keyboard navigation
- Minimum touch target 44×44px for mobile

---

### 1.2 Secondary Buttons
**Purpose:** Supporting actions, less prominent than primary

**Specifications:**
- **Size:** 200px × 48px
- **Border Radius:** 4px
- **Typography:** Inter, 16px, 600 weight
- **Border:** 2px solid

**States:**
| State | Background | Text Color | Border Color | Usage |
|-------|------------|------------|--------------|-------|
| Default | Transparent | #8B6F47 | #8B6F47 | Normal state |
| Hover | #F5EFE7 | #8B6F47 | #8B6F47 | Mouse hover |
| Disabled | Transparent | #D4C5B9 | #D4C5B9 | Unavailable |

**Use Cases:**
- View Details
- Continue Shopping
- Secondary navigation
- Cancel actions

---

### 1.3 Text Link Buttons
**Purpose:** Inline navigation and tertiary actions

**Specifications:**
- **Typography:** Inter, 16px, 600 weight
- **Text Decoration:** Underline on default, hover
- **Color:** #8B6F47 (default), #6B5D54 (hover)

**Use Cases:**
- Learn More links
- Account navigation
- Footer links
- Contextual actions

---

### 1.4 Icon Buttons
**Purpose:** Compact actions with visual iconography

**Specifications:**
- **Size:** 48px × 48px (circle)
- **Icon Size:** 24px × 24px
- **Border:** 2px solid #8B6F47
- **Background:** Transparent (default), #F5EFE7 (hover)

**Icon Set:**
1. **Heart (Wishlist)**
   - Purpose: Add/remove items from wishlist
   - States: Outlined (not saved), Filled (saved)

2. **Shopping Cart**
   - Purpose: View cart, add to cart
   - Badge: Shows item count when >0

3. **Search**
   - Purpose: Trigger search functionality
   - Placement: Header navigation

**Accessibility:**
- ARIA labels required for screen readers
- Clear focus indicators
- Sufficient touch target size (48×48px)

---

## 2. Form Elements

### 2.1 Text Inputs
**Purpose:** Collect text-based user information

**Specifications:**
- **Size:** 320px × 48px (width flexible)
- **Border Radius:** 4px
- **Typography:** Inter, 16px
- **Padding:** 16px horizontal

**States:**
| State | Background | Border | Text Color | Notes |
|-------|------------|--------|------------|-------|
| Default | #FFFFFF | 1px #D4C5B9 | #978D85 | Placeholder text |
| Focused | #FFFFFF | 2px #8B6F47 | #2C1810 | Active input |
| Filled | #FFFFFF | 1px #D4C5B9 | #2C1810 | Contains text |
| Error | #FFFFFF | 2px #C65D47 | #2C1810 | Validation failed |
| Disabled | #F5EFE7 | 1px #D4C5B9 | #978D85 | Unavailable |

**Components:**
- **Label:** Inter, 14px, 600 weight, #6B5D54
- **Helper Text:** Inter, 12px, #978D85 (below input)
- **Error Message:** Inter, 12px, #C65D47 (below input)

**Validation Rules:**
- Real-time validation on blur
- Error messages must be descriptive
- Success state optional (subtle indication)

**Accessibility:**
- Label always visible (no placeholder-only labels)
- Error messages announced to screen readers
- Clear focus indicators

---

### 2.2 Search Input
**Purpose:** Global and contextual search functionality

**Specifications:**
- **Size:** 400px × 48px (flexible width)
- **Border Radius:** 24px (pill shape)
- **Background:** #F5EFE7
- **Icon:** Search icon left-aligned, 16px from edge

**Features:**
- Auto-complete suggestions (future)
- Recent searches (future)
- Category filtering (future)

**Placeholder Text:** "Search for handcrafted items..."

---

### 2.3 Checkboxes
**Purpose:** Multi-select options

**Specifications:**
- **Size:** 24px × 24px
- **Border Radius:** 4px
- **Border:** 2px solid

**States:**
| State | Background | Border | Checkmark | Usage |
|-------|------------|--------|-----------|-------|
| Unchecked | #FFFFFF | #D4C5B9 | None | Not selected |
| Checked | #8B6F47 | #8B6F47 | #FDFBF7 | Selected |
| Indeterminate | #8B6F47 | #8B6F47 | Dash | Partial selection |
| Disabled | #F5EFE7 | #D4C5B9 | None/Dash | Unavailable |

**Label:**
- Inter, 16px, #2C1810
- 12px spacing from checkbox

**Use Cases:**
- Filter selections
- Newsletter subscriptions
- Terms agreement
- Multi-select product options

---

### 2.4 Radio Buttons
**Purpose:** Single-select options

**Specifications:**
- **Size:** 24px diameter
- **Border:** 2px solid
- **Inner Circle:** 12px diameter (when selected)

**States:**
| State | Background | Border | Inner Circle | Usage |
|-------|------------|--------|--------------|-------|
| Unselected | #FFFFFF | #D4C5B9 | None | Not selected |
| Selected | #FFFFFF | #8B6F47 | #8B6F47 | Selected |
| Disabled | #F5EFE7 | #D4C5B9 | None | Unavailable |

**Use Cases:**
- Shipping options
- Payment methods
- Size/variant selection
- Survey responses

---

## 3. Product Cards

### 3.1 Standard Product Card
**Purpose:** Primary product display for grid layouts

**Specifications:**
- **Dimensions:** 280px × 420px
- **Border Radius:** 8px
- **Border:** 1px solid #E8DED0
- **Background:** #FFFFFF
- **Shadow:** 0px 2px 8px rgba(44, 24, 16, 0.08) on hover

**Layout Structure:**
```
┌─────────────────────────────┐
│                             │
│     Product Image           │ 280×280px
│     (Square 1:1 ratio)      │
│                             │
├─────────────────────────────┤
│ CATEGORY TAG                │ 12px, 600, #978D85
│ Product Title               │ 18px, 600, Playfair Display
│ by Artisan Name             │ 14px, #6B5D54
│                             │
│ $45.00                      │ 20px, 700, #8B6F47
└─────────────────────────────┘
```

**Interactive Elements:**
- **Wishlist Icon:** Top-right corner, 20px circle, #FFFFFF background (95% opacity)
- **Hover State:** Subtle scale (1.02), shadow increase

**Content Guidelines:**
- **Category:** All caps, 12px
- **Title:** 2-line maximum, truncate with ellipsis
- **Artisan Name:** "by [Name]", clickable link
- **Price:** Bold, prominent

**Accessibility:**
- Alt text for product images
- Semantic heading for title
- Clear clickable areas

---

### 3.2 Compact Product Card (Mobile)
**Purpose:** Optimized for mobile grid layouts

**Specifications:**
- **Dimensions:** 180px × 260px
- **Border Radius:** 8px
- **Border:** 1px solid #E8DED0

**Layout Structure:**
```
┌───────────────┐
│               │
│ Product Image │ 180×180px
│               │
├───────────────┤
│ Product Title │ 14px, 600
│ Artisan Name  │ 12px
│ $45.00        │ 16px, 700
└───────────────┘
```

**Optimizations:**
- Removed category tag (space constraint)
- Simplified typography
- Touch-optimized spacing

---

## 4. Navigation Components

### 4.1 Breadcrumbs
**Purpose:** Show page hierarchy and enable backward navigation

**Specifications:**
- **Typography:** Inter, 14px
- **Separator:** "/" character, #978D85
- **Spacing:** 20px between elements

**States:**
| Element | Color | Interaction |
|---------|-------|-------------|
| Link | #8B6F47 | Clickable, hover underline |
| Current | #2C1810 | Not clickable, bold weight |
| Separator | #978D85 | Non-interactive |

**Example:** Home / Shop / Ceramics / Handcrafted Bowl

**Accessibility:**
- Semantic `<nav>` element with `aria-label="Breadcrumb"`
- Current page marked with `aria-current="page"`

---

### 4.2 Tabs
**Purpose:** Content organization and navigation

**Specifications:**
- **Height:** 48px
- **Width:** Variable (auto-sized to content)
- **Typography:** Inter, 16px
- **Active Indicator:** 3px solid bar, #8B6F47

**States:**
| State | Text Color | Text Weight | Indicator | Interaction |
|-------|------------|-------------|-----------|-------------|
| Active | #8B6F47 | 600 | 3px bar below | Current view |
| Inactive | #978D85 | 400 | None | Clickable |
| Hover | #6B5D54 | 400 | None | Mouse over |

**Use Cases:**
- Product detail views (Overview, Reviews, Shipping)
- Account sections
- Category filtering

---

### 4.3 Pagination
**Purpose:** Navigate through multi-page content

**Specifications:**
- **Button Size:** 40px × 40px
- **Border Radius:** 4px
- **Typography:** Inter, 16px
- **Spacing:** 12px between elements

**Components:**
| Element | Style | Purpose |
|---------|-------|---------|
| Previous/Next | Arrows (‹ ›) | Navigate pages |
| Page Numbers | Numbers | Direct navigation |
| Active Page | #8B6F47 background | Current page |
| Ellipsis (...) | Non-interactive | Indicates skipped pages |

**States:**
| State | Background | Text | Border |
|-------|------------|------|--------|
| Default | Transparent | #978D85 | 1px #D4C5B9 |
| Active | #8B6F47 | #FDFBF7 | None |
| Hover | #F5EFE7 | #2C1810 | 1px #D4C5B9 |
| Disabled | Transparent | #D4C5B9 | 1px #D4C5B9 |

**Accessibility:**
- ARIA labels for screen readers
- Keyboard navigation support
- Clear focus indicators

---

## 5. Badges & Tags

### 5.1 Status Badges
**Purpose:** Highlight special product states

**Specifications:**
- **Size:** Auto-width × 28px height
- **Border Radius:** 14px (pill)
- **Typography:** Inter, 12px, 600 weight, uppercase
- **Padding:** 12px horizontal

**Badge Types:**
| Badge | Background | Text Color | Use Case |
|-------|------------|------------|----------|
| NEW | #C65D47 | #FDFBF7 | Recently added products |
| SALE | #8B6F47 | #FDFBF7 | Discounted items |
| FEATURED | #6B5D54 | #FDFBF7 | Curated selections |
| LIMITED | #2C1810 | #FDFBF7 | Limited availability |

**Placement:** Top-left corner of product cards

---

### 5.2 Category Tags
**Purpose:** Filter and categorize products

**Specifications:**
- **Size:** Auto-width × 32px height
- **Border Radius:** 4px
- **Border:** 1px solid #D4C5B9
- **Typography:** Inter, 14px, #6B5D54
- **Padding:** 12px horizontal

**States:**
| State | Background | Border | Text | Usage |
|-------|------------|--------|------|-------|
| Default | Transparent | #D4C5B9 | #6B5D54 | Not selected |
| Active | #8B6F47 | #8B6F47 | #FDFBF7 | Selected filter |
| Hover | #F5EFE7 | #8B6F47 | #6B5D54 | Mouse over |

**Examples:** Ceramics, Jewelry, Textiles, Woodwork, Fiber Arts

---

## 6. Alerts & Notifications

### 6.1 Success Alert
**Purpose:** Confirm successful actions

**Specifications:**
- **Size:** 600px × 64px (flexible width)
- **Border Radius:** 8px
- **Background:** #F5EFE7
- **Border:** 2px solid #8B6F47
- **Icon:** Checkmark circle, 24px, #8B6F47

**Content:**
- **Title:** Inter, 16px, 600 weight, #2C1810
- **Description:** Inter, 14px, #6B5D54
- **Icon Placement:** 28px from left edge

**Use Cases:**
- Item added to cart
- Order placed successfully
- Profile updated
- Email verified

---

### 6.2 Error Alert
**Purpose:** Communicate errors and failures

**Specifications:**
- **Size:** 600px × 64px (flexible width)
- **Border Radius:** 8px
- **Background:** #FEF5F3
- **Border:** 2px solid #C65D47
- **Icon:** Exclamation circle, 24px, #C65D47

**Content:**
- **Title:** Inter, 16px, 600 weight, #2C1810
- **Description:** Inter, 14px, #6B5D54
- **Dismissible:** Close button optional

**Use Cases:**
- Payment failed
- Form validation errors
- Out of stock
- Network errors

---

### 6.3 Info Alert
**Purpose:** Provide helpful information

**Specifications:**
- **Size:** 600px × 64px (flexible width)
- **Border Radius:** 8px
- **Background:** #F5F7FA
- **Border:** 1px solid #6B5D54
- **Icon:** Info circle, 24px, #6B5D54

**Use Cases:**
- Shipping thresholds
- Promotional messages
- Policy updates
- Feature announcements

---

## 7. Loading & Empty States

### 7.1 Loading Spinner
**Purpose:** Indicate content loading

**Specifications:**
- **Size:** 40px diameter
- **Stroke Width:** 3px
- **Colors:** #E8DED0 (background), #8B6F47 (progress)
- **Animation:** Continuous rotation, 1s duration

**Use Cases:**
- Page loading
- Form submission
- Image loading
- Search results

---

### 7.2 Progress Bar
**Purpose:** Show definite progress

**Specifications:**
- **Size:** 300px × 8px (flexible width)
- **Border Radius:** 4px
- **Background:** #E8DED0
- **Progress:** #8B6F47

**Label:** "X% Complete" below bar, Inter, 12px, #978D85

**Use Cases:**
- File uploads
- Multi-step forms
- Account setup
- Tutorial progress

---

### 7.3 Skeleton Loader
**Purpose:** Indicate content structure while loading

**Specifications:**
- **Colors:** #F5EFE7 (shapes), #E8DED0 (highlights)
- **Animation:** Subtle shimmer effect
- **Shape:** Matches final content structure

**Product Card Skeleton:**
- Rectangle 240×240px (image)
- Line 80×12px (category)
- Line 160×16px (title)
- Line 120×12px (artisan name)

---

## Component Usage Guidelines

### Responsive Behavior
- **Desktop (1440px):** Full components, all states visible
- **Tablet (768px):** Adjusted spacing, simplified layouts
- **Mobile (375px):** Compact variants, touch-optimized sizing

### Accessibility Standards
- **WCAG 2.1 AA:** All components meet minimum standards
- **Color Contrast:** 4.5:1 for text, 3:1 for interactive elements
- **Touch Targets:** Minimum 44×44px for mobile
- **Keyboard Navigation:** All interactive elements accessible via keyboard
- **Screen Readers:** Semantic HTML, ARIA labels where needed

### Implementation Notes
- Components built with atomic design methodology
- Design tokens for colors, spacing, typography
- Figma variants for state management
- Auto-layout for responsive behavior

---

## Version History

**v1.0 (December 2024)**
- Initial component library release
- 7 major component categories
- 25+ individual components
- Full responsive specifications
- WCAG 2.1 AA compliance

---

**Last Updated:** December 18, 2024  
**Next Review:** Upon hi-fi mockup completion  
**Maintained By:** Jim Zhao
