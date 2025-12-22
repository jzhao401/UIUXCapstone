# ArtisanCrafts Component System - Quick Reference
## One-Page Component Specifications

**Date:** December 21, 2025 | **Version:** 2.0

---

## 🎨 Colors (13 Tokens)

| Token | Hex | Usage |
|-------|-----|-------|
| Primary-Dark | #8B6F47 | CTAs, links, active states |
| Primary-Hover | #6B5D54 | Hover states |
| Secondary-Accent | #C65D47 | Badges, alerts, errors |
| Accent-Light | #E8D5C4 | Subtle backgrounds |
| Text-Primary | #2C1810 | Headings, body text |
| Text-Secondary | #6B5D54 | Labels, secondary text |
| Text-Tertiary | #978D85 | Placeholders, disabled |
| Background-Primary | #FDFBF7 | Main backgrounds |
| Background-Subtle | #F5EFE7 | Input backgrounds |
| Border-Light | #E8DED0 | Subtle borders |
| Border-Medium | #D4C5B9 | Standard borders |
| Success | #5B8C5A | Success messages |
| Error | #C65D47 | Error messages |

---

## 📝 Typography

| Style | Font | Size | Weight | Usage |
|-------|------|------|--------|-------|
| H1-Display | Playfair Display | 48px | 700 | Hero headlines |
| H2-Large | Playfair Display | 32px | 700 | Section headings |
| H3-Medium | Playfair Display | 24px | 700 | Subsections |
| H4-Small | Playfair Display | 20px | 700 | Card titles |
| Body-Large | Inter | 16px | 400 | Primary body |
| Body-Standard | Inter | 14px | 400 | Standard text |
| Body-Small | Inter | 13px | 400 | Labels |
| Caption | Inter | 12px | 400 | Helper text |
| Button | Inter | 16px | 700 | Button text |

---

## 📏 Spacing (8px Grid)

| Token | Value | Usage |
|-------|-------|-------|
| xxs | 4px | Tight spacing |
| xs | 8px | Compact spacing |
| sm | 16px | Standard padding |
| md | 24px | Section padding |
| lg | 40px | Large gaps |
| xl | 64px | Major sections |
| xxl | 100px | Hero padding |

---

## 🔘 Buttons

### Primary Button
- **Size:** 240×48px (standard), 240×56px (large)
- **Radius:** 4px
- **Background:** #8B6F47 (default), #6B5D54 (hover)
- **Text:** Inter 16px 700, #FDFBF7
- **States:** Default, Hover, Active, Disabled, Focus

### Secondary Button
- **Size:** 240×48px
- **Border:** 2px solid #8B6F47
- **Background:** Transparent (default), #F5EFE7 (hover)
- **Text:** Inter 16px 700, #8B6F47

### Icon Button (Heart)
- **Size:** 40×40px (circle)
- **Icon:** 20×20px, ♡ (default), ♥ (saved)
- **Border:** 1px solid #E8DED0

---

## 📝 Forms

### Text Input
- **Size:** 320×40px
- **Radius:** 4px
- **Border:** 1px #D4C5B9 (default), 2px #8B6F47 (focus), 2px #C65D47 (error)
- **Background:** #FFFFFF
- **Text:** Inter 14px 400

### Search Input
- **Size:** 600×40px
- **Radius:** 24px (pill)
- **Background:** #F5EFE7
- **Placeholder:** "🔍 Search for handcrafted items..."

### Checkbox
- **Size:** 18×18px
- **Radius:** 4px
- **Border:** 2px
- **Checked:** #8B6F47 fill with ✓

### Quantity Selector
- **Size:** 80×32px (3 segments)
- **Buttons:** #8B6F47 text
- **Background:** #FFFFFF

---

## 🛍️ Product Cards

### Standard Card
- **Size:** 280×422px
- **Image:** 280×280px (1:1 ratio)
- **Content:** 16px padding
- **Components:**
  - Category: Inter 11px 700 uppercase, #978D85
  - Title: Playfair Display 16px 700, #2C1810
  - Maker: Inter 12px 400, #6B5D54
  - Price: Inter 18px 700, #8B6F47
- **Heart:** Absolute position, top-right

### Related Card
- **Size:** 250×380px (compact)
- **Image:** 250×250px

### Maker Snippet
- **Size:** 408×100px
- **Avatar:** 60×60px circle
- **Layout:** Horizontal, 16px padding

---

## 🎨 Content Components

### Review Card
- **Size:** 600×140px
- **Layout:** Stars + Name, Quote, Timestamp
- **Rating:** 13px #8B6F47
- **Text:** Inter 12px, #6B5D54

### Badge (Verified)
- **Text:** "✓ Verified Handmade"
- **Font:** Inter 12px 700
- **Color:** #5B8C5A

### Filter Chip
- **Size:** Auto × 32px
- **Radius:** 16px (pill)
- **Background:** #F5EFE7
- **Border:** 1px #D4C5B9

### Process Card
- **Size:** 280×120px
- **Radius:** 8px
- **Background:** #F5EFE7
- **Content:** Number + Title + Description

### Commitment Card
- **Size:** 280×180px
- **Radius:** 8px
- **Background:** #F5EFE7
- **Content:** Emoji (28px) + Title + Description (centered)

---

## 🧭 Navigation

### Header
- **Size:** 1440×64px (desktop), 375×64px (mobile)
- **Background:** #8B6F47
- **Padding:** 0 100px (desktop), 0 20px (mobile)
- **Components:** Logo (left), Search (center), Cart (right)

### Breadcrumbs
- **Font:** Inter 13px 400
- **Links:** #8B6F47
- **Current:** #2C1810 bold
- **Separator:** "/" in #978D85

### Footer
- **Height:** 200px minimum
- **Background:** #F5EFE7
- **Padding:** 40px 100px
- **Layout:** 4 columns

---

## ⚡ Interactive

### Pagination
- **Components:** Page info + Previous + Next
- **Buttons:** Secondary (prev), Primary (next)
- **Disabled:** #D4C5B9

### Cart Item Row
- **Height:** 120px
- **Image:** 100×100px
- **Border-bottom:** 1px #E8DED0
- **Remove:** Inter 12px 700, #C65D47

### Filter Sidebar
- **Width:** 280px
- **Background:** #FFFFFF or #F5EFE7
- **Components:** Checkboxes with counts
- **Groups:** Collapsible sections

---

## 📐 Layout

### Section Container
- **Max-width:** 1240px
- **Padding:** 0 100px (desktop), 0 20px (mobile)
- **Margin:** 0 auto (centered)

### Product Grid
- **Columns:** 4 (desktop), 2 (mobile)
- **Gap:** 30px (column) × 40px (row)
- **Max-width:** 1240px

### Sticky Sidebar (PDP)
- **Width:** 408px
- **Position:** Sticky, top: 80px
- **Max-height:** 80vh

---

## ✅ Accessibility

- **Contrast:** 4.5:1 minimum (WCAG AA)
- **Touch Targets:** 44×44px minimum
- **Focus:** 2px visible outline
- **Text:** 16px minimum for body
- **Alt Text:** All images
- **Keyboard:** All interactive elements

---

## 🎯 Breakpoints

| Device | Width | Grid |
|--------|-------|------|
| Desktop | 1440px | 12 columns |
| Tablet | 768px | 8 columns |
| Mobile | 375px | 4 columns |

---

## 📊 Component Count

- **Total Components:** 33
- **Total Variants:** ~110
- **States per Component:** 2-5 average
- **Build Time:** 6-7 hours estimated

---

*Quick Reference v2.0 | ArtisanCrafts | Jim Zhao*
