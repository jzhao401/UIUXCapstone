# Figma Component Import Checklist
## Step-by-Step Component Build Guide

**Project:** ArtisanCrafts E-Commerce Platform  
**Date:** December 21, 2025  
**Status:** Ready for Implementation

---

## Pre-Build Setup (15 minutes)

### ✅ File Organization
- [ ] Create new Figma page: "Components"
- [ ] Create new page: "Component Library Reference"
- [ ] Import `ArtisanCrafts_Component_System_v2_0.svg` as reference
- [ ] Create sections for each component category

### ✅ Design System Foundation
- [ ] **Create 13 Color Styles:**
  - [ ] Color/Primary/Dark (#8B6F47)
  - [ ] Color/Primary/Hover (#6B5D54)
  - [ ] Color/Secondary/Accent (#C65D47)
  - [ ] Color/Accent/Light (#E8D5C4)
  - [ ] Color/Text/Primary (#2C1810)
  - [ ] Color/Text/Secondary (#6B5D54)
  - [ ] Color/Text/Tertiary (#978D85)
  - [ ] Color/Background/Primary (#FDFBF7)
  - [ ] Color/Background/Subtle (#F5EFE7)
  - [ ] Color/Border/Light (#E8DED0)
  - [ ] Color/Border/Medium (#D4C5B9)
  - [ ] Color/Semantic/Success (#5B8C5A)
  - [ ] Color/Semantic/Error (#C65D47)

- [ ] **Create 14 Text Styles:**
  - [ ] Heading/H1-Display (Playfair 48px 700)
  - [ ] Heading/H2-Large (Playfair 32px 700)
  - [ ] Heading/H3-Medium (Playfair 24px 700)
  - [ ] Heading/H4-Small (Playfair 20px 700)
  - [ ] Heading/H5-UI (Playfair 16px 700)
  - [ ] Body/XL (Inter 18px 400)
  - [ ] Body/Large (Inter 16px 400)
  - [ ] Body/Standard (Inter 14px 400)
  - [ ] Body/Small (Inter 13px 400)
  - [ ] Caption (Inter 12px 400)
  - [ ] Overline (Inter 11px 700 uppercase)
  - [ ] Button/Large (Inter 16px 700)
  - [ ] Button/Standard (Inter 14px 700)
  - [ ] Button/Small (Inter 12px 700)

---

## Component Build Order

### 1. Buttons (45 minutes)

#### Primary Button
- [ ] Create frame: 240×48px, radius 4px
- [ ] Add Auto Layout: Horizontal, padding 16px horizontal
- [ ] Add text: "Add to Cart", apply Button/Large style
- [ ] Apply color: Background #8B6F47, Text #FDFBF7
- [ ] Create component (Cmd/Ctrl + Alt + K)
- [ ] Add variant property: State (Default, Hover, Disabled, Focus)
- [ ] Configure hover: Background #6B5D54
- [ ] Configure disabled: Background #D4C5B9, Text #978D85
- [ ] Configure focus: Add 2px outline #2C1810
- [ ] Add variant property: Size (Standard 48px, Large 56px)
- [ ] Test resizing behavior

#### Secondary Button
- [ ] Create frame: 240×48px, radius 4px
- [ ] Add Auto Layout: Horizontal, padding 16px
- [ ] Add border: 2px solid #8B6F47
- [ ] Background: Transparent
- [ ] Add text: "Continue Shopping", apply Button/Large style
- [ ] Text color: #8B6F47
- [ ] Create component
- [ ] Add variant: State (Default, Hover, Disabled)
- [ ] Configure hover: Background #F5EFE7
- [ ] Configure disabled: Border #D4C5B9, Text #D4C5B9
- [ ] Test resizing

#### Apple Pay Button
- [ ] Create frame: 400×56px, radius 8px
- [ ] Add Auto Layout: Horizontal, padding 24px
- [ ] Background: #000000
- [ ] Add text: " Pay with Apple Pay", Button/Large style
- [ ] Text color: #FFFFFF
- [ ] Create component
- [ ] Add variant: State (Default, Hover, Disabled)
- [ ] Configure hover: Background #1C1C1C
- [ ] Test width flexibility

#### Icon Button (Heart)
- [ ] Create circle: 40px diameter
- [ ] Fill: #FFFFFF
- [ ] Border: 1px solid #E8DED0
- [ ] Add icon layer: "♡" text, 20px, #8B6F47
- [ ] Create component
- [ ] Add variant: State (Default, Hover, Saved)
- [ ] Configure saved: Icon "♥", color #C65D47, border #C65D47
- [ ] Configure hover: Border #8B6F47, icon #8B6F47
- [ ] Add boolean property: "IsSaved"

#### Text Link Button
- [ ] Create text layer: "Meet the maker →"
- [ ] Apply Body/Small style
- [ ] Color: #8B6F47
- [ ] Create component
- [ ] Add variant: State (Default, Hover, Visited)
- [ ] Configure hover: Color #6B5D54, add underline
- [ ] Test inline behavior

---

### 2. Form Elements (60 minutes)

#### Text Input
- [ ] Create frame: 320×40px, radius 4px
- [ ] Add Auto Layout: Horizontal, padding 16px
- [ ] Background: #FFFFFF
- [ ] Border: 1px solid #D4C5B9
- [ ] Add text layer: Placeholder text, Body/Standard style
- [ ] Text color: #978D85
- [ ] Create label text above: Inter 12px 700, #6B5D54
- [ ] Create component
- [ ] Add variant: State (Default, Focus, Filled, Error, Disabled)
- [ ] Configure focus: Border 2px #8B6F47
- [ ] Configure error: Border 2px #C65D47, add error message below
- [ ] Configure disabled: Background #F5EFE7, text #978D85
- [ ] Add text property: "Placeholder"
- [ ] Add text property: "Label"
- [ ] Test with different content lengths

#### Search Input
- [ ] Create frame: 600×40px, radius 24px (pill)
- [ ] Add Auto Layout: Horizontal, padding 20px
- [ ] Background: #F5EFE7
- [ ] Add icon: "🔍" or search icon, 16px
- [ ] Add text: "Search for handcrafted items...", Body/Standard
- [ ] Text color: #978D85
- [ ] Create component
- [ ] Add variant: State (Default, Focus, Filled)
- [ ] Configure focus: Border 2px #8B6F47
- [ ] Test width flexibility

#### Checkbox
- [ ] Create frame: 18×18px, radius 4px
- [ ] Border: 2px solid #D4C5B9
- [ ] Background: #FFFFFF
- [ ] Add checkmark text layer: "✓", 12px 700, #FDFBF7 (hidden)
- [ ] Add label text: Inter 13px 400, #2C1810, 8px spacing
- [ ] Add count text: "(24)", #978D85, right-aligned
- [ ] Create component
- [ ] Add variant: State (Unchecked, Checked, Hover, Disabled)
- [ ] Configure checked: Background #8B6F47, border #8B6F47, show checkmark
- [ ] Configure hover: Border #8B6F47
- [ ] Add text property: "Label"
- [ ] Add text property: "Count"
- [ ] Test with different label lengths

#### Dropdown
- [ ] Create frame: 240×48px, radius 4px
- [ ] Add Auto Layout: Horizontal, padding 16px, space-between
- [ ] Background: #FFFFFF
- [ ] Border: 1px solid #D4C5B9
- [ ] Add text: "Sort by: Featured", Body/Standard, #2C1810
- [ ] Add arrow icon: "▼", 14px, #978D85
- [ ] Create component
- [ ] Add variant: State (Default, Hover, Open, Disabled)
- [ ] Configure hover: Border #8B6F47
- [ ] Configure open: Border 2px #8B6F47
- [ ] Add text property: "SelectedOption"

#### Quantity Selector
- [ ] Create frame: 80×32px, radius 4px
- [ ] Add Auto Layout: Horizontal, gap 0
- [ ] Border: 1px solid #D4C5B9
- [ ] Create 3 segments:
  - [ ] Decrease button: "−", 28px width
  - [ ] Quantity display: "1", 24px width, center-aligned
  - [ ] Increase button: "+", 28px width
- [ ] Add divider lines between segments
- [ ] Button text: #8B6F47, 13px 600
- [ ] Number text: #2C1810, 13px 600
- [ ] Create component
- [ ] Add variant: MinReached (true/false for disable decrease)
- [ ] Add variant: MaxReached (true/false for disable increase)
- [ ] Add text property: "Quantity"
- [ ] Test increment/decrement states

---

### 3. Product Cards (45 minutes)

#### Standard Product Card
- [ ] Create frame: 280×422px, radius 8px
- [ ] Add Auto Layout: Vertical, gap 0, padding 0
- [ ] Background: #FFFFFF
- [ ] Border: 1px solid #E8DED0
- [ ] Add image container: 280×280px, #F5EFE7
- [ ] Add heart icon (absolute): Icon button component, top-right 8px
- [ ] Create content group (16px padding):
  - [ ] Category label: Overline style, #978D85
  - [ ] Product title: Heading/H5-UI, #2C1810, max 2 lines
  - [ ] Maker name: Body/Small, #6B5D54, "by " prefix
  - [ ] Price: Body/XL 700, #8B6F47
- [ ] Create component
- [ ] Add variant: Type (Standard, Featured, Sale)
- [ ] Add text property: "Category"
- [ ] Add text property: "ProductTitle"
- [ ] Add text property: "MakerName"
- [ ] Add text property: "Price"
- [ ] Add instance swap: "ProductImage"
- [ ] Add instance swap: "HeartButton"
- [ ] Configure hover: Border #8B6F47, shadow
- [ ] Test with different text lengths

#### Related Product Card
- [ ] Duplicate standard card
- [ ] Resize to: 250×380px
- [ ] Image: 250×250px
- [ ] Reduce content padding to 12px
- [ ] Adjust typography scales:
  - [ ] Title: H5-UI → Body/Large
  - [ ] Price: Body/XL → Body/Large
- [ ] Create as separate component or variant
- [ ] Test in horizontal scroll context

#### Maker Snippet
- [ ] Create frame: 408×100px, radius 8px
- [ ] Add Auto Layout: Horizontal, padding 16px, gap 16px
- [ ] Background: #F5EFE7
- [ ] Border: 1px solid #E8DED0
- [ ] Add avatar: 60×60px circle, #D4C5B9 fill, 2px border #E8DED0
- [ ] Create text group (vertical):
  - [ ] Maker name: Body/Small 700, #2C1810
  - [ ] Craft type: Caption, #6B5D54
  - [ ] Link text: Caption 700, #8B6F47, "Meet the maker →"
- [ ] Create component
- [ ] Add text property: "MakerName"
- [ ] Add text property: "CraftType"
- [ ] Add instance swap: "AvatarImage"
- [ ] Configure hover: Background #FDFBF7, link underlined
- [ ] Make entire component clickable

---

### 4. Content Components (90 minutes)

#### Review Card
- [ ] Create frame: 600×140px, radius 8px
- [ ] Add Auto Layout: Vertical, padding 20px, gap 8px
- [ ] Background: #F5EFE7 or transparent
- [ ] Border-bottom: 1px solid #E8DED0
- [ ] Add rating + name line (horizontal):
  - [ ] Stars: "⭐⭐⭐⭐⭐", 13px, #8B6F47
  - [ ] Name: Body/Small 700, #2C1810
- [ ] Add review text: Body/Small, #6B5D54, max 3 lines
- [ ] Add timestamp: Caption, #978D85
- [ ] Create component
- [ ] Add text property: "ReviewerName"
- [ ] Add text property: "ReviewText"
- [ ] Add text property: "Timestamp"
- [ ] Add number property: "Rating" (1-5)
- [ ] Test with varying text lengths

#### Badge (Verified)
- [ ] Create text component: "✓ Verified Handmade"
- [ ] Apply Caption 700 style
- [ ] Color: #5B8C5A
- [ ] Create component
- [ ] Test inline with other content

#### Filter Chip
- [ ] Create frame: auto-width × 32px, radius 16px
- [ ] Add Auto Layout: Horizontal, padding 12px 8px, gap 8px
- [ ] Background: #F5EFE7
- [ ] Border: 1px solid #D4C5B9
- [ ] Add label text: Caption, #2C1810
- [ ] Add remove icon: "×", 14px, #8B6F47
- [ ] Create component
- [ ] Add text property: "Label"
- [ ] Configure hover: Border #8B6F47, remove icon #C65D47
- [ ] Make remove icon clickable

#### Value Card (Inline)
- [ ] Create horizontal Auto Layout
- [ ] Add emoji: 16px
- [ ] Add text: Overline, #8B6F47
- [ ] Spacing: 4px between icon and text
- [ ] Create component
- [ ] Add text property: "IconEmoji"
- [ ] Add text property: "ValueText"
- [ ] Test inline display

#### Process Card
- [ ] Create frame: 280×120px, radius 8px
- [ ] Add Auto Layout: Vertical, padding 24px, gap 16px
- [ ] Background: #F5EFE7
- [ ] Add number: Body/Standard 700, #8B6F47
- [ ] Add heading: Heading/H5-UI, #2C1810
- [ ] Add description: Body/Standard, #6B5D54, max 2 lines
- [ ] Create component
- [ ] Add text property: "Number"
- [ ] Add text property: "Title"
- [ ] Add text property: "Description"
- [ ] Test with varying text

#### Gift Guide Card
- [ ] Create frame: 280×120px, radius 8px
- [ ] Add Auto Layout: Vertical, center alignment
- [ ] Background: #E8D5C4
- [ ] Border: 1px solid #D4C5B9
- [ ] Add title: Body/Large 700, #2C1810, centered
- [ ] Create component
- [ ] Add variant: Style (Default, WithImage)
- [ ] Add text property: "Title"
- [ ] Configure hover: Border #8B6F47
- [ ] Make entire card clickable

#### Commitment Card
- [ ] Create frame: 280×180px, radius 8px
- [ ] Add Auto Layout: Vertical, padding 32px, center alignment
- [ ] Background: #F5EFE7
- [ ] Border: 1px solid #E8DED0
- [ ] Add emoji: 28px, centered
- [ ] Add heading: Heading/H5-UI, #2C1810, centered
- [ ] Add description: Body/Standard, #6B5D54, centered, max 2 lines
- [ ] Create component
- [ ] Add text property: "IconEmoji"
- [ ] Add text property: "Title"
- [ ] Add text property: "Description"
- [ ] Test content variations

---

### 5. Navigation Components (60 minutes)

#### Header (Desktop)
- [ ] Create frame: 1440×64px, radius 0
- [ ] Add Auto Layout: Horizontal, padding 0 100px, space-between
- [ ] Background: #8B6F47
- [ ] Add logo component (left): "AC" text, Playfair 28px 700 italic, #FDFBF7
- [ ] Add search input component (center): 600px width
- [ ] Add cart icon button (right): With badge
- [ ] Create component
- [ ] Add instance swap: "Logo"
- [ ] Add instance swap: "SearchInput"
- [ ] Add instance swap: "CartButton"
- [ ] Add text property: "CartCount"
- [ ] Configure shadow on scroll (optional variant)
- [ ] Make logo clickable

#### Header (Mobile)
- [ ] Duplicate desktop header
- [ ] Resize to: 375×64px
- [ ] Padding: 0 20px
- [ ] Collapse search (or full-width minus logo and cart)
- [ ] Create as separate component or responsive variant
- [ ] Test at 375px width

#### Breadcrumbs
- [ ] Create horizontal Auto Layout frame
- [ ] Add text layers: "Home" / "Category" / "Product"
- [ ] Apply Body/Small style
- [ ] Links: #8B6F47, Current: #2C1810 bold
- [ ] Separator: "/" in #978D85
- [ ] Create component
- [ ] Add text property: "Level1"
- [ ] Add text property: "Level2"
- [ ] Add text property: "Level3" (optional)
- [ ] Make links clickable (except current)
- [ ] Test with varying levels

#### Footer
- [ ] Create frame: 1440×200px
- [ ] Add Auto Layout: Horizontal, padding 40px 100px, space-between
- [ ] Background: #F5EFE7
- [ ] Create 3 column groups (vertical Auto Layouts):
  - [ ] About column
  - [ ] Support column
  - [ ] Policies column
- [ ] Add section headers: Body/Standard 700, #2C1810
- [ ] Add links: Body/Small, #6B5D54
- [ ] Add copyright at bottom: Caption, #978D85
- [ ] Create component
- [ ] Add instance swap for columns (if needed)
- [ ] Configure link hovers: #8B6F47, underline
- [ ] Test responsive behavior

---

### 6. Interactive Components (45 minutes)

#### Pagination
- [ ] Create horizontal Auto Layout frame
- [ ] Add page info text: "Page 1 of 11", Body/Standard, #6B5D54
- [ ] Add Previous button: Secondary button component
- [ ] Add Next button: Primary button component
- [ ] Spacing: 16px between elements
- [ ] Create component
- [ ] Add variant: PrevState (Enabled, Disabled)
- [ ] Add variant: NextState (Enabled, Disabled)
- [ ] Add text property: "CurrentPage"
- [ ] Add text property: "TotalPages"
- [ ] Link to button components via instance swap

#### Cart Item Row
- [ ] Create frame: 760×120px
- [ ] Add Auto Layout: Horizontal, padding 20px 0, gap 16px, space-between
- [ ] Border-bottom: 1px solid #E8DED0
- [ ] Add product image: 100×100px, radius 8px
- [ ] Add product info group (vertical):
  - [ ] Title: Heading/H5-UI, #2C1810
  - [ ] Maker: Body/Small, #6B5D54
  - [ ] Price: Body/Standard 700, #8B6F47
- [ ] Add quantity selector component
- [ ] Add remove link: Caption 700, #C65D47
- [ ] Create component
- [ ] Add text property: "ProductTitle"
- [ ] Add text property: "MakerName"
- [ ] Add text property: "Price"
- [ ] Add instance swap: "ProductImage"
- [ ] Add instance swap: "QuantitySelector"
- [ ] Make remove link clickable

#### Filter Sidebar
- [ ] Create frame: 280×auto, radius 0
- [ ] Add Auto Layout: Vertical, padding 24px, gap 24px
- [ ] Background: #FFFFFF or #F5EFE7
- [ ] Border-right: 1px solid #E8DED0
- [ ] Add header (horizontal):
  - [ ] Title: Body/Large 700, #2C1810
  - [ ] Clear All link: Body/Small 700, #8B6F47
- [ ] Add filter groups (each as component):
  - [ ] Category group
  - [ ] Price range group
  - [ ] Maker group
  - [ ] Values group
  - [ ] Availability group
- [ ] Add Apply button at bottom: Primary button, full-width
- [ ] Create component
- [ ] Add boolean properties for expanded/collapsed groups
- [ ] Make checkboxes interactive
- [ ] Test scrolling behavior

---

## Post-Build Quality Assurance (60 minutes)

### Visual Verification
- [ ] All colors match design system exactly
- [ ] Typography matches specifications
- [ ] Spacing follows 8px grid (use 8px grid overlay)
- [ ] Border radius consistent per component type
- [ ] All shadows and effects applied correctly

### Component Functionality
- [ ] All components created as components (not frames)
- [ ] Auto Layout configured on all containers
- [ ] Variants created for all states
- [ ] Component properties defined correctly
- [ ] Instance swap properties work correctly
- [ ] Constraints set appropriately for resizing
- [ ] Component naming follows convention
- [ ] All layers named semantically

### Interaction Testing
- [ ] All button states visible and correct
- [ ] Hover states trigger appropriately
- [ ] Focus states visible for keyboard navigation
- [ ] Disabled states clearly differentiated
- [ ] Form states (focus, error, filled) work correctly
- [ ] Interactive components respond to clicks

### Accessibility Check
- [ ] Minimum 44×44px touch targets (mobile)
- [ ] Color contrast 4.5:1 minimum verified
- [ ] Focus indicators visible and clear
- [ ] Text readable at specified sizes
- [ ] Component semantics appropriate

### Responsive Testing
- [ ] Components tested at 1440px (desktop)
- [ ] Components tested at 768px (tablet)
- [ ] Components tested at 375px (mobile)
- [ ] Auto Layout behaves correctly when resized
- [ ] Text truncates gracefully when needed
- [ ] Images scale proportionally

### Documentation
- [ ] Component descriptions added
- [ ] Usage notes included where appropriate
- [ ] Do's and don'ts documented
- [ ] Example usage shown
- [ ] Components published to library (if team)

---

## Final Steps

### Organization
- [ ] Components organized in logical categories
- [ ] Component page clean and organized
- [ ] Reference SVG kept in separate page
- [ ] Example screens created showing usage
- [ ] Testing page created for variants

### Export & Share
- [ ] Save Figma file
- [ ] Publish components to team library
- [ ] Share with stakeholders for review
- [ ] Document any feedback
- [ ] Make necessary revisions

---

## Component Build Summary

| Category | Components | Variants | Time | Status |
|----------|------------|----------|------|--------|
| Buttons | 5 | ~30 | 45 min | ⬜ |
| Forms | 5 | ~25 | 60 min | ⬜ |
| Product | 3 | ~15 | 45 min | ⬜ |
| Content | 6 | ~12 | 90 min | ⬜ |
| Navigation | 4 | ~15 | 60 min | ⬜ |
| Interactive | 3 | ~8 | 45 min | ⬜ |
| QA | — | — | 60 min | ⬜ |
| **TOTAL** | **26** | **~105** | **6-7 hrs** | ⬜ |

---

## Status Tracking

**Started:** ___________  
**Completed:** ___________  
**Time Taken:** ___________  
**Issues Encountered:** ___________

**Notes:**
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________

---

*Checklist v2.0 | ArtisanCrafts | Jim Zhao*
