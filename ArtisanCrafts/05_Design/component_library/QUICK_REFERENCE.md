# Phase 5C Quick Reference — Component Building Guide

**Purpose:** Quick lookup while building components in Figma  
**Use this for:** Color hex values, sizes, typography, state variations

---

## 🎨 Color Palette (Copy Hex Values)

### Brand Colors
```
Primary-Dark:       #8B6F47
Primary-Hover:      #6B5D54
Accent-Secondary:   #C65D47
Accent-Light:       #E8D5C4
```

### Neutral Colors
```
Text-Primary:       #2C1810
Text-Secondary:     #6B5D54
Text-Tertiary:      #978D85
Background-Primary: #FFFFFF
Background-Subtle:  #F5EFE7
Border-Light:       #E8DED0
Border-Medium:      #D4C5B9
```

### Semantic Colors
```
Success:  #5B8C5A
Warning:  #D4A574
Error:    #C65D47
Info:     #5B7D8C
```

---

## 📝 Typography (Copy for Text Styles)

### Heading Styles
- **H1:** Playfair Display, 48px, 700, 1.33 line-height
- **H2:** Playfair Display, 36px, 700, 1.33 line-height
- **H3:** Playfair Display, 28px, 700, 1.33 line-height
- **H4:** Inter, 18px, 700, 1.21 line-height

### Body Styles
- **Body-Large:** Inter, 18px, 400, 1.21
- **Body-Standard:** Inter, 16px, 400, 1.21
- **Body-Small:** Inter, 14px, 400, 1.21

### UI Styles
- **Label:** Inter, 14px, 600, 1.21
- **Caption:** Inter, 12px, 400, 1.21
- **Button:** Inter, 16px, 600, 1.21
- **Input:** Inter, 16px, 400, 1.21

---

## 🔘 Button Component Sizes & States

### Primary Button
```
Size:           48px height (standard), 56px (mobile CTA)
Width:          Auto, minimum 200px
Border-Radius:  4px
Padding:        16px horizontal

States:
├─ Default:     bg #8B6F47, text #FDFBF7, no shadow
├─ Hover:       bg #6B5D54, text #FDFBF7, shadow 0 4px 12px
├─ Active:      bg #6B5D54, text #FDFBF7, inset shadow
├─ Disabled:    bg #D4C5B9, text #978D85, no shadow
└─ Focus:       bg #8B6F47, text #FDFBF7, outline 2px #2C1810
```

### Secondary Button
```
Size:           48px height
Border-Radius:  4px
Padding:        16px horizontal
Border:         2px solid

States:
├─ Default:     bg transparent, border #8B6F47, text #8B6F47
├─ Hover:       bg #F5EFE7, border #8B6F47, text #6B5D54
├─ Active:      bg #EBE3DB, border #6B5D54, text #6B5D54
├─ Disabled:    bg transparent, border #D4C5B9, text #D4C5B9
└─ Focus:       bg transparent, border #8B6F47, outline 2px
```

### Icon Button
```
Size:           48×48px (square), circular
Border:         2px solid #8B6F47
Icon Size:      24×24px
Padding:        12px all sides

States:
├─ Default:     bg transparent, icon #8B6F47
├─ Hover:       bg #F5EFE7, icon #6B5D54
└─ Focus:       bg transparent, outline 2px
```

---

## 📋 Form Input Sizes & States

### Text Input
```
Size:           320×48px
Border-Radius:  4px
Padding:        16px horizontal, 12px vertical
Border:         1px solid

States:
├─ Default:     border #D4C5B9, text #2C1810
├─ Focused:     border 2px #8B6F47, shadow 0 0 0 4px rgba(139,111,71,0.1)
├─ Error:       border 2px #C65D47, shadow 0 0 0 4px rgba(198,93,71,0.1)
└─ Disabled:    bg #F5EFE7, border #D4C5B9, text #978D85
```

### Search Input
```
Size:           400×48px
Border-Radius:  24px (pill)
Background:     #F5EFE7
Icon:           Search 16px #978D85 (left 16px)
Placeholder:    "Search for handcrafted items..."
```

### Checkbox
```
Size:           24×24px
Border-Radius:  4px
Border:         2px solid

States:
├─ Unchecked:   bg #FFFFFF, border #D4C5B9
├─ Checked:     bg #8B6F47, border #8B6F47, check #FDFBF7
└─ Disabled:    bg #F5EFE7, border #D4C5B9
```

### Radio Button
```
Size:           24px diameter
Border-Radius:  50% (circular)
Border:         2px solid

States:
├─ Unselected:  bg #FFFFFF, border #D4C5B9
├─ Selected:    bg #FFFFFF, border #8B6F47, inner circle #8B6F47 (12px)
└─ Disabled:    bg #F5EFE7, border #D4C5B9
```

---

## 🎴 Product Card Sizes

### Desktop Card
```
Outer:          280×420px
Image:          280×280px (1:1 ratio, no padding)
Content Area:   280×140px

Content Layout:
├─ Category:    Inter 12px 700 #978D85 (16px margin left)
├─ Gap:         16px
├─ Title:       Playfair Display 18px 700 #2C1810 (max 2 lines)
├─ Gap:         8px
├─ Maker:       Inter 14px 400 #6B5D54
├─ Gap:         24px (section break)
├─ Price:       Inter 20px 700 #8B6F47
└─ Margin:      16px all sides

Hover State:    Scale 1.02, shadow 0 8px 24px rgba(44,24,16,0.12)
Wishlist Icon:  48×48px circle, top-right, bg white 95% opacity
```

### Mobile Card
```
Outer:          180×260px
Image:          180×180px (1:1 ratio)
Content Area:   180×80px

Content:
├─ Title:       Inter 14px 600 #2C1810
├─ Maker:       Inter 12px 400 #6B5D54
└─ Price:       Inter 16px 700 #8B6F47
```

---

## 🏷️ Badge & Tag Sizes

### Status Badges
```
Height:         28px
Border-Radius:  14px (pill)
Typography:     Inter 12px 700 (uppercase)
Padding:        12px horizontal

Badge Types:
├─ NEW:         bg #C65D47, text #FDFBF7
├─ SALE:        bg #8B6F47, text #FDFBF7
├─ FEATURED:    bg #6B5D54, text #FDFBF7
└─ LIMITED:     bg #2C1810, text #FDFBF7
```

### Category Tags (Filters)
```
Height:         32px
Border-Radius:  4px
Typography:     Inter 14px 400
Padding:        12px horizontal
Border:         1px solid

States:
├─ Inactive:    bg transparent, border #D4C5B9, text #6B5D54
├─ Active:      bg #8B6F47, border #8B6F47, text #FDFBF7
└─ Hover:       bg #F5EFE7, border #8B6F47, text #6B5D54
```

---

## 🧭 Navigation Component Sizes

### Breadcrumbs
```
Typography:     Inter 14px 400
Link Color:     #8B6F47
Current Color:  #2C1810 (bold)
Separator:      "/" in #978D85
Spacing:        20px between elements
```

### Tabs
```
Height:         48px
Typography:     Inter 16px (400 inactive, 600 active)
Active Bar:     3px solid #8B6F47 (bottom)
Active Text:    #8B6F47
Inactive Text:  #978D85
Padding:        16px horizontal
```

### Pagination
```
Button Size:    40×40px
Typography:     Inter 16px 400
Border:         1px solid

States:
├─ Default:     bg transparent, text #978D85, border #D4C5B9
├─ Active:      bg #8B6F47, text #FDFBF7, border none
├─ Hover:       bg #F5EFE7, text #2C1810, border #D4C5B9
└─ Disabled:    bg transparent, text #D4C5B9, border #D4C5B9
```

---

## ⚠️ Alert Sizes & Colors

### Success Alert
```
Height:         64px (minimum)
Background:     #F5EFE7
Border:         2px solid #8B6F47
Icon:           ✓ 24px #8B6F47
Title:          Inter 16px 600 #2C1810
Description:    Inter 14px 400 #6B5D54
Padding:        16px all sides
```

### Error Alert
```
Height:         64px (minimum)
Background:     #FEF5F3
Border:         2px solid #C65D47
Icon:           ! 24px #C65D47
Title:          Inter 16px 600 #2C1810
Description:    Inter 14px 400 #6B5D54
```

### Info Alert
```
Height:         64px (minimum)
Background:     #F5F7FA
Border:         1px solid #6B5D54
Icon:           ⓘ 24px #6B5D54
Title:          Inter 16px 600 #2C1810
Description:    Inter 14px 400 #6B5D54
```

---

## ⏳ Loading States

### Spinner
```
Size:           40px diameter
Stroke Width:   3px
Background:     #E8DED0
Progress:       #8B6F47
Animation:      1s linear rotation (infinite)
```

### Progress Bar
```
Height:         8px
Width:          Variable (300px recommended)
Background:     #E8DED0
Fill:           #8B6F47
Border-Radius:  4px
Label:          Inter 12px #978D85 below ("X% Complete")
```

### Skeleton Loader
```
Background:     #F5EFE7
Shimmer:        #E8DED0 moving left-to-right
Duration:       1.5s infinite
Shape Radius:   Match content (4px for text, 8px for cards)
```

---

## 📐 Spacing Reference (8px Grid)

```
xs = 8px   (tight spacing within components)
sm = 16px  (spacing between related elements)
md = 24px  (spacing between component groups)
lg = 40px  (spacing between major sections)
xl = 64px  (hero-to-content breaks)
xxl = 80px (page margins, desktop)
```

---

## 🎯 Accessibility Checklist

**Touch Targets:**
- Minimum: 44×44px
- Standard: 48×48px
- Buttons: 48px height (all states)

**Color Contrast:**
- All text: 4.5:1 minimum (WCAG AA)
- Primary-Dark on White: 5.2:1 ✅
- Text-Primary on White: 16.4:1 ✅

**Focus States:**
- Outline: 2px solid #2C1810
- Offset: 2px
- Visible: Yes (not hidden)

**Keyboard Nav:**
- Tab order: Logical
- All interactive: Keyboard accessible
- No keyboard traps

---

## 🚀 Building Components in Figma

### Step 1: Create Main Component
```
Frame 280×420 → Rename "Button/Primary"
Add text "Button Text" (Inter 16px 600)
Add background rectangle #8B6F47
```

### Step 2: Add Variants
```
Right-click → Create component
Component → Create variant
Variant Properties:
  └─ State: Default / Hover / Active / Disabled / Focus
```

### Step 3: Apply Styles
```
Text → Select "Button" style from list
Background → Select "Primary/Dark" color
Shadows → Add from style library
```

### Step 4: Document
```
Component description (via right-click):
"Primary button for main CTAs (Add to Cart, Checkout)
States: Default, Hover, Active, Disabled, Focus
Size: 48px height, 16px horizontal padding
Typography: Inter 16px 600
Colors: #8B6F47 (default), #6B5D54 (hover)"
```

---

## 📌 Figma Organization

### Create These Pages
```
Design System/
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

### Create These Color Styles
```
Figma Assets → Colors
├─ Primary/Dark (#8B6F47)
├─ Primary/Hover (#6B5D54)
├─ Text/Primary (#2C1810)
├─ Background/Primary (#FFFFFF)
├─ Border/Medium (#D4C5B9)
└─ ... (13 total, see Color Palette section)
```

### Create These Text Styles
```
Figma Assets → Typography
├─ H1 (Playfair 48/700)
├─ H2 (Playfair 36/700)
├─ Body/Standard (Inter 16/400)
├─ Label (Inter 14/600)
├─ Button (Inter 16/600)
└─ ... (12 total, see Typography section)
```

---

## ✅ Quick Checklist

### Before Creating Component
- [ ] Color hex codes ready
- [ ] Typography scale selected
- [ ] Size/padding dimensions noted
- [ ] All states documented
- [ ] Accessibility requirements clear

### While Building
- [ ] Use color styles (not hardcoded)
- [ ] Use text styles (not hardcoded)
- [ ] Create variants for all states
- [ ] Test focus state visibility
- [ ] Verify touch target sizes (≥44px)

### After Creating
- [ ] Add component description
- [ ] Test in context (apply to mockup)
- [ ] Verify all states render correctly
- [ ] Check color contrast ratios
- [ ] Document for developers

---

## 🔗 Reference Documents

For more detail, see:
- `PHASE_5C_VISUAL_DESIGN_SYSTEM.md` — Complete specs
- `PHASE_5C_IMPLEMENTATION_GUIDE.md` — Figma strategy
- `component_inventory.md` — Component details

---

**Quick Reference Sheet**  
**Last Updated:** December 19, 2025  
**Designer:** Jim Zhao