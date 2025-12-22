# ArtisanCrafts Component System Implementation Guide
## Complete SVG Component Library

**Project:** ArtisanCrafts E-Commerce Platform  
**Designer:** Jim Zhao  
**Date:** December 21, 2025  
**Version:** 2.0  
**Status:** ✅ Ready for Figma Import

---

## Overview

This guide accompanies the **ArtisanCrafts_Component_System_v2_0.svg** file and provides complete implementation instructions for importing components into Figma and building your hi-fi mockups.

---

## File Location

```
/05_Design/component_library/
└── ArtisanCrafts_Component_System_v2_0.svg
```

**View the SVG:**
- Open in browser for interactive viewing
- Import into Figma for component creation
- Use as visual reference during implementation

---

## What's Included in the SVG

The component system SVG includes **7 major sections**:

### 1. Color Palette (13 Colors)
- **Primary Colors:** Primary Dark, Primary Hover, Secondary Accent, Accent Light
- **Text Colors:** Text Primary, Text Secondary, Text Tertiary
- **Background Colors:** Background Primary, Background Subtle
- **Semantic Colors:** Success, Error

**Usage:** Copy hex values directly from SVG for Figma color styles

### 2. Buttons (5 Types, Multiple States)
- **Primary Button:** Default, Hover, Disabled states
- **Secondary Button:** Default, Hover states
- **Apple Pay Button:** Express checkout
- **Icon Button:** Heart/wishlist (outlined/filled)
- **Text Link Button:** Inline navigation

**Implementation:** Create Figma button components with variants for each state

### 3. Form Elements (5 Components)
- **Text Input:** Default, Focus, Error, Disabled states
- **Search Input:** Header search with pill shape
- **Checkboxes:** Unchecked, Checked states with counts
- **Dropdown:** Sort selector with arrow
- **Quantity Selector:** 3-segment control (-, number, +)

**Implementation:** Build form components with all state variations

### 4. Product Cards (3 Variants)
- **Standard Card:** 280×422px with image, category, title, maker, price
- **Related Card:** 250×380px compact version for carousels
- **Maker Snippet:** 408×100px artisan profile link

**Implementation:** Create card components with Auto Layout for responsive behavior

### 5. Content Components (6 Types)
- **Review Card:** Star rating + testimonial + timestamp
- **Badges/Chips:** Verified badge, filter chips with remove
- **Value Cards:** Inline icon + text (Sustainable, Women-Owned, etc.)
- **Process Card:** How It Works step cards
- **Gift Guide Card:** Curated collection links
- **Commitment Card:** Brand values showcase

**Implementation:** Build content modules with consistent spacing

### 6. Navigation Components (3 Major Elements)
- **Header:** Sticky navigation with logo, search, cart
- **Breadcrumbs:** Hierarchical navigation
- **Footer:** 4-column layout with links and copyright

**Implementation:** Create reusable nav components that remain consistent across screens

### 7. Interactive Components (3 Types)
- **Pagination:** Page info + Previous/Next buttons
- **Cart Item Row:** Product image + details + quantity + remove
- **Filter Sidebar:** Collapsible filter groups with checkboxes

**Implementation:** Build with interactive states and proper event handling

### 8. Spacing System
- **Visual demonstration** of 8px grid system
- Tokens: xxs (4px), xs (8px), sm (16px), md (24px), lg (40px), xl (64px)

**Implementation:** Use for consistent padding, margins, gaps

---

## How to Use This SVG

### Method 1: Import Entire SVG to Figma

**Steps:**
1. Open your Figma file
2. Create a new page called "Component Library Reference"
3. Go to File → Place Image (or Cmd/Ctrl + Shift + K)
4. Select `ArtisanCrafts_Component_System_v2_0.svg`
5. Place on canvas at 100% scale

**Benefits:**
- ✅ Complete visual reference in Figma
- ✅ All components visible at once
- ✅ Easy to copy colors and measurements
- ✅ Can be used as style guide for team

**Note:** This creates a flattened image. Use it as reference, not for direct component creation.

---

### Method 2: Extract Individual Components

**For creating actual Figma components, follow this process:**

#### Step 1: Create Color Styles
1. Open Figma file
2. Create local color styles for all 13 colors
3. Name using token convention:
   - `Color/Primary/Dark` → #8B6F47
   - `Color/Primary/Hover` → #6B5D54
   - `Color/Text/Primary` → #2C1810
   - (etc.)

#### Step 2: Create Text Styles
1. Create text styles for typography scale
2. Name using convention:
   - `Heading/H1-Display` → Playfair Display, 48px, 700
   - `Heading/H2-Large` → Playfair Display, 32px, 700
   - `Body/Standard` → Inter, 16px, 400
   - (etc.)

#### Step 3: Build Button Components

**Primary Button:**
```
1. Create frame: 240×48px, border-radius 4px
2. Apply Auto Layout:
   - Direction: Horizontal
   - Padding: 16px horizontal, 12px vertical
   - Gap: 8px (if icon included)
   - Alignment: Center
3. Add text layer: "Add to Cart", Inter 16px 700
4. Create component (Cmd/Ctrl + Alt + K)
5. Add variants:
   - Property: State (Default, Hover, Disabled, Focus)
   - Property: Size (Standard 48px, Large 56px)
6. Apply color styles to each variant
```

**Repeat for Secondary, Apple Pay, Icon, Text Link buttons**

#### Step 4: Build Form Components

**Text Input:**
```
1. Create frame: 320×40px, border-radius 4px
2. Add background fill: #FFFFFF
3. Add border: 1px solid #D4C5B9
4. Add text layer (placeholder): Inter 14px
5. Create component with variants:
   - State: Default, Focus, Filled, Error, Disabled
6. For Focus state: Change border to 2px #8B6F47
7. For Error state: Change border to 2px #C65D47, add error message
```

**Repeat for Search Input, Checkbox, Dropdown, Quantity Selector**

#### Step 5: Build Product Cards

**Standard Product Card:**
```
1. Create frame: 280×422px, border-radius 8px
2. Apply Auto Layout:
   - Direction: Vertical
   - Gap: 0px (image fills top)
   - Padding: 16px (content area only)
3. Add image container: 280×280px, background #F5EFE7
4. Add content group:
   - Category label: Inter 11px 700 uppercase
   - Title: Playfair Display 16px 700
   - Maker: Inter 12px 400
   - Price: Inter 18px 700
5. Add heart icon (absolute position, top-right)
6. Create component
7. Add variants if needed (Featured, Sale, etc.)
```

**Repeat for Related Card, Maker Snippet**

#### Step 6: Build Content Components

Follow similar process for:
- Review Cards
- Badges/Chips
- Value Cards
- Process Cards
- Gift Guide Cards
- Commitment Cards

**Key principle:** Use Auto Layout for all cards to ensure responsive behavior

#### Step 7: Build Navigation Components

**Header:**
```
1. Create frame: 1440×64px (desktop), 375×64px (mobile)
2. Apply Auto Layout:
   - Direction: Horizontal
   - Padding: 0 100px (desktop), 0 20px (mobile)
   - Alignment: Space between
3. Add logo component (left)
4. Add search input (center)
5. Add cart icon button (right)
6. Create component
7. Make instance swap properties for:
   - Logo (can swap between variations)
   - Cart badge number (text property)
```

**Repeat for Breadcrumbs, Footer**

#### Step 8: Build Interactive Components

**Pagination:**
```
1. Create horizontal Auto Layout frame
2. Add page info text (left)
3. Add Previous button (secondary style)
4. Add Next button (primary style)
5. Create component with variants:
   - Previous State: Enabled, Disabled
   - Next State: Enabled, Disabled
6. Link to actual button components via instance swap
```

**Repeat for Cart Item Row, Filter Sidebar**

---

## Component Organization in Figma

Organize your components page using this structure:

```
📄 Components Page
├── 🎨 Design System
│   ├── Colors (styles only)
│   ├── Typography (styles only)
│   ├── Spacing (documentation frame)
│   └── Grid (documentation frame)
├── 🔘 Buttons
│   ├── Primary
│   ├── Secondary
│   ├── Apple Pay
│   ├── Icon
│   └── Text Link
├── 📝 Forms
│   ├── Text Input
│   ├── Search Input
│   ├── Checkbox
│   ├── Dropdown
│   └── Quantity Selector
├── 🛍️ Product
│   ├── Product Card
│   ├── Product Card (Related)
│   └── Maker Snippet
├── 📄 Content
│   ├── Review Card
│   ├── Badge
│   ├── Value Card
│   ├── Process Card
│   ├── Gift Guide Card
│   └── Commitment Card
├── 🧭 Navigation
│   ├── Header
│   ├── Breadcrumbs
│   └── Footer
└── ⚡ Interactive
    ├── Pagination
    ├── Cart Item
    └── Filter Sidebar
```

---

## Naming Convention

Use this consistent naming pattern:

### Component Naming
```
Category/ComponentName
```

**Examples:**
- `Button/Primary`
- `Form/TextInput`
- `Product/Card`
- `Navigation/Header`

### Variant Property Naming
```
Property: State
Values: Default, Hover, Active, Disabled, Focus
```

**Examples:**
- Button/Primary → State: Default, Hover, Disabled
- Form/TextInput → State: Default, Focus, Filled, Error
- Product/Card → Type: Standard, Featured, Sale

### Layer Naming
```
ComponentName/Element—modifier
```

**Examples:**
- `Button—text`
- `Card—image`
- `Input—placeholder`
- `Icon—heart`

---

## Quality Checklist

Before considering components complete:

### Visual Accuracy
- [ ] All colors match design system exactly
- [ ] Typography matches specifications
- [ ] Spacing follows 8px grid
- [ ] Border radius consistent per component type
- [ ] Shadows and effects applied correctly

### Component Setup
- [ ] All components created from frames
- [ ] Auto Layout configured on all cards/containers
- [ ] Variants created for all states
- [ ] Component properties defined
- [ ] Instance swap properties where needed
- [ ] Constraints set appropriately

### Naming & Organization
- [ ] Components named consistently (Category/Name)
- [ ] Variants named clearly (State: Default, Hover, etc.)
- [ ] Layers named semantically
- [ ] Components organized in logical groups
- [ ] Published to team library (if applicable)

### Accessibility
- [ ] Minimum 44×44px touch targets
- [ ] Color contrast 4.5:1 minimum
- [ ] Focus indicators visible
- [ ] Text styles readable at size
- [ ] Alt text considered for images

### Responsiveness
- [ ] Auto Layout configured for flexibility
- [ ] Constraints set for resizing
- [ ] Min/max width set where appropriate
- [ ] Components tested at multiple sizes
- [ ] Mobile variants created where needed

---

## Implementation Timeline

**Estimated time to build all components in Figma:**

| Task | Time | Notes |
|------|------|-------|
| Set up color styles | 15 min | 13 colors |
| Set up text styles | 20 min | 14 text styles |
| Build button components | 45 min | 5 types with variants |
| Build form components | 60 min | 5 types with states |
| Build product cards | 45 min | 3 variants |
| Build content components | 90 min | 6 types |
| Build navigation | 60 min | Header, breadcrumbs, footer |
| Build interactive components | 45 min | Pagination, cart, filters |
| QA and refinement | 60 min | Testing, adjustments |
| **TOTAL** | **6-7 hours** | One focused work session |

---

## Next Steps

### Immediate Actions

1. **Import SVG to Figma**
   - Create "Component Library Reference" page
   - Place SVG at 100% scale
   - Use as visual guide

2. **Set Up Design System**
   - Create all 13 color styles
   - Create all 14 text styles
   - Document spacing tokens

3. **Start Building Components**
   - Begin with buttons (quickest)
   - Move to forms
   - Build product cards
   - Complete remaining components

4. **Test Components**
   - Place components in actual screen context
   - Test Auto Layout behavior
   - Verify all states work correctly
   - Check responsive behavior

5. **Document Usage**
   - Add component descriptions
   - Note usage guidelines
   - Document do's and don'ts
   - Create example screens

### Integration with Phase 5E

Once components are built:

1. **Apply to Mid-Fi Screens**
   - Replace mid-fi elements with new components
   - Update colors to match design system
   - Apply proper typography styles
   - Ensure spacing consistency

2. **Build Hi-Fi Mockups**
   - Desktop: Homepage, PLP, PDP, Cart
   - Mobile: All 4 screens
   - Use component instances (not duplicates)
   - Link variants for state changes

3. **Create Prototype**
   - Add interactions between screens
   - Set up hover states
   - Configure click actions
   - Test user flows

4. **Prepare for Handoff**
   - Annotate measurements
   - Document component behavior
   - Export assets
   - Create developer guide

---

## Troubleshooting

### Common Issues

**Issue:** SVG imports as raster image
**Solution:** In Figma, use File → Place Image for vector import. Alternatively, copy individual SVG code for specific components.

**Issue:** Colors don't match after import
**Solution:** Create color styles first, then apply to components manually. SVG may not preserve exact color values.

**Issue:** Auto Layout not working as expected
**Solution:** Check resizing settings (Hug, Fill, Fixed). Ensure proper constraints set.

**Issue:** Components look different in prototype vs. design
**Solution:** Verify all variants configured. Check interaction settings. Test in presentation mode.

**Issue:** Text styles not applying
**Solution:** Detach from component, reapply text style, then update component master.

---

## Resources

### Figma Documentation
- Auto Layout: https://help.figma.com/hc/en-us/articles/360040451373
- Components: https://help.figma.com/hc/en-us/articles/360038662654
- Variants: https://help.figma.com/hc/en-us/articles/360056440594

### Design System References
- Material Design: https://material.io/design
- Apple HIG: https://developer.apple.com/design/human-interface-guidelines/
- WCAG Guidelines: https://www.w3.org/WAI/WCAG21/quickref/

### Project Files
- Component Library v2.0 (Markdown): `UI_COMPONENT_LIBRARY_v2_0.md`
- Component System SVG: `ArtisanCrafts_Component_System_v2_0.svg`
- Phase 5C Visual Design System: `PHASE_5C_VISUAL_DESIGN_SYSTEM.md`
- Phase 5D Resource Index: `PHASE_5D_RESOURCE_INDEX.md`

---

## Summary

This component system provides:

✅ **Visual reference** for all 33 components  
✅ **Complete specifications** for implementation  
✅ **Figma import instructions** step-by-step  
✅ **Quality checklist** for validation  
✅ **Timeline estimate** for planning  
✅ **Troubleshooting guide** for common issues  

**Status:** 🎨 Ready for Figma Implementation  
**Next Phase:** Phase 5E — Hi-Fi Mockup Creation  
**Estimated Completion:** 6-7 hours for component build  

---

*Document Version: 2.0*  
*Last Updated: December 21, 2025*  
*Designer: Jim Zhao*  
*Project: ArtisanCrafts UI/UX Capstone*
