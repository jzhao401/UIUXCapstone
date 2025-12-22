# 🎯 Phase 5D — At a Glance
## Quick Visual Summary

**Designer:** Jim Zhao  
**Date:** December 19, 2025  
**Status:** 🔵 READY TO START

---

## What You're Building

### 8 SVG Files (4 Screens × 2 Breakpoints)

```
┌─────────────────────────────────────────────────────────────┐
│                      HOMEPAGE                              │
├──────────────────────────┬──────────────────────────────────┤
│    Desktop (1440px)      │      Mobile (375px)              │
│    2,600px height        │      4,200px height              │
│    ▸ Header (sticky)     │      ▸ Header (sticky)           │
│    ▸ Hero                │      ▸ Hero (full width)         │
│    ▸ Trust signals       │      ▸ Trust signals (stacked)   │
│    ▸ Navigation          │      ▸ Browse CTAs (stacked)     │
│    ▸ Gift guides (4)     │      ▸ Gift guides (scroll)      │
│    ▸ Products (4-col)    │      ▸ Products (2-col)          │
│    ▸ How it works        │      ▸ How it works              │
│    ▸ Values filter       │      ▸ Values filter             │
│    ▸ Footer              │      ▸ Footer                    │
└──────────────────────────┴──────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│            PRODUCT DETAIL PAGE (PDP)                        │
├──────────────────────────┬──────────────────────────────────┤
│    Desktop (1440px)      │      Mobile (375px)              │
│    2,400px height        │      3,200px height              │
│    ▸ Header              │      ▸ Header                    │
│    ▸ Image (left 60%)    │      ▸ Image carousel (scroll)   │
│    ▸ Info sidebar (right)│      ▸ Quick info bar            │
│    ▸ Sticky sidebar CTAs │      ▸ Maker snippet             │
│    ▸ Reviews (full-width)│      ▸ Specs (accordion)         │
│    ▸ More from maker     │      ▸ Add to cart (sticky)      │
│    ▸ Footer              │      ▸ Shipping calc             │
│                          │      ▸ Reviews                   │
└──────────────────────────┴──────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│          ARTISAN PROFILE & PROCESS                          │
├──────────────────────────┬──────────────────────────────────┤
│    Desktop (1440px)      │      Mobile (375px)              │
│    2,800px height        │      3,600px height              │
│    ▸ Header              │      ▸ Header                    │
│    ▸ Hero image (full)   │      ▸ Hero image (full)         │
│    ▸ Bio (left 40%)      │      ▸ Maker header (stacked)    │
│    ▸ Process (right 60%) │      ▸ Bio                       │
│    ▸ Follow CTAs         │      ▸ Follow CTAs (stacked)     │
│    ▸ Values cards        │      ▸ Process photos (scroll)   │
│    ▸ Shop maker grid     │      ▸ Values cards (stacked)    │
│    ▸ Reviews             │      ▸ Shop maker (2-col)        │
│    ▸ Instagram feed      │      ▸ Reviews                   │
└──────────────────────────┴──────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│         CART & CHECKOUT FLOW                                │
├──────────────────────────┬──────────────────────────────────┤
│    Desktop (1440px)      │      Mobile (375px)              │
│    1,600px height        │      2,000px height (per step)   │
│    ▸ Header              │      ▸ Header (sticky)           │
│    ▸ Cart items (left)   │      ▸ Cart items (single col)   │
│    ▸ Order summary (right│      ▸ Shipping calc             │
│      sticky)             │      ▸ Order total               │
│    ▸ Shipping calc       │      ▸ Apple Pay (56px, sticky)  │
│    ▸ Apple Pay + Guest   │      ▸ Guest Checkout            │
│    ▸ Footer              │      ▸ Step indicator             │
│                          │      ▸ Multi-step form           │
└──────────────────────────┴──────────────────────────────────┘
```

---

## Key Specifications

### Grid & Spacing

```
DESKTOP (1440px)
┌───────────────────────────────────────────────┐
│         80px         │   1280px   │   80px    │
│       margin         │   content  │   margin  │
│                                               │
│  12-column grid                              │
│  Column: 76px × 12 = 912px                  │
│  Gutter: 24px × 11 = 264px                  │
│  Total:  912px + 264px = 1176px + margin    │
└───────────────────────────────────────────────┘

MOBILE (375px)
┌─────────────────────────────────────┐
│  16px  │   343px   │   16px         │
│ margin │  content  │  margin        │
│                                     │
│  4-column grid                      │
│  Column: 69.75px × 4 = 279px        │
│  Gutter: 16px × 3 = 48px            │
│  Total:  279px + 48px = 327px + ..  │
└─────────────────────────────────────┘

SPACING SCALE (8px Base Unit)
xs:  8px  ├─ Tight component spacing (title + subtitle)
sm:  16px ├─ Related elements (form label + input)
md:  24px ├─ Component groups (card sections)
lg:  40px ├─ Section breaks (hero + products)
xl:  64px ├─ Major breaks (header height, footer gap)
xxl: 80px └─ Page margins (desktop only)
```

### Component Sizes

```
BUTTONS
Standard:       200-300px × 48px
Mobile CTA:     Full-width × 56px
Icon:           48×48px circle
Focus indicator: 2px outline

FORM INPUTS
Text Input:     320px × 48px
Search Input:   400px × 48px (pill)
Checkbox:       24×24px (44×44px touch target)
Radio Button:   24px diameter (44×44px touch target)

PRODUCT CARDS
Desktop:        280×420px (image 280×280px)
Mobile:         163.5×260px (image 163.5×163.5px)
Grid layout:    4-col desktop, 2-col mobile

HEADER
Height:         64px
Type:           Sticky (always visible)
Background:     #F5EFE7
```

### Color Palette

```
PRIMARY COLORS
#8B6F47  ← Primary brand (buttons, headings, active states)
#6B5D54  ← Hover state (darker version)
#C65D47  ← Accent/alerts (badges, error messages)

TEXT COLORS
#2C1810  ← Primary text (headings, body)     Contrast: 16.4:1 ✅
#6B5D54  ← Secondary text (subtitles)        Contrast: 10.2:1 ✅
#978D85  ← Tertiary text (labels, hints)     Contrast: 5.1:1 ✅

BACKGROUNDS & BORDERS
#FFFFFF   ← Primary background (content)
#F5EFE7   ← Subtle background (forms, sections)
#E8DED0   ← Medium border (card borders)
#D4C5B9   ← Dark border (input borders)

SEMANTIC COLORS
#5B8C5A   ← Success (green checkmarks)
#D4A574   ← Warning (caution messages)
#C65D47   ← Error (validation failures)
#5B7D8C   ← Info (helpful messages)
```

### Typography

```
HEADINGS (Playfair Display, 700 weight)
H1: 48px  ├─ Page titles
H2: 36px  ├─ Section headings
H3: 28px  ├─ Subsection headings
H4: 18px  └─ Component titles

BODY TEXT (Inter)
Large:    18px 400 ├─ Featured copy
Standard: 16px 400 ├─ Primary content (default)
Small:    14px 400 ├─ Secondary text
Label:    14px 600 ├─ Form labels
Caption:  12px 400 └─ Helper text, hints

All with line-height: 1.5 (Inter) / 1.33 (Playfair)
```

---

## Implementation Timeline

```
DAY 1: SETUP & SVG CREATION (8 hours)
│
├─ 9am-10am:   Review PHASE_5D_SUMMARY.md + SVG Layer Hierarchy
├─ 10am-1pm:   Create Homepage Desktop SVG (3 hours)
├─ 1pm-2pm:    Lunch break
├─ 2pm-5pm:    Create Homepage Mobile SVG (3 hours)
├─ 5pm-6pm:    Validate both SVGs in browser
└─ DONE:       2 SVG files complete ✅

DAY 2: MORE SVG CREATION (8 hours)
│
├─ 9am-12pm:   Create PDP Desktop SVG (3 hours)
├─ 12pm-1pm:   Lunch break
├─ 1pm-4pm:    Create PDP Mobile SVG (3 hours)
├─ 4pm-5pm:    Create Artisan Desktop SVG (1 hour)
└─ DONE:       3 more SVG files complete (5 total) ✅

DAY 3: REMAINING SVGS & FIGMA SETUP (8 hours)
│
├─ 9am-12pm:   Create Artisan Mobile + Cart Desktop SVGs (3 hours)
├─ 12pm-1pm:   Lunch break
├─ 1pm-2pm:    Create Cart Mobile SVG (1 hour)
├─ 2pm-3pm:    Validate all 8 SVGs ✅
├─ 3pm-5pm:    Import SVGs to Figma (2 hours)
└─ DONE:       All 8 SVGs created + imported to Figma ✅

DAY 4: COMPONENTS & INTERACTIONS (8 hours)
│
├─ 9am-11am:   Create button components + variants (2 hours)
├─ 11am-1pm:   Create form input + card components (2 hours)
├─ 1pm-2pm:    Lunch break
├─ 2pm-4pm:    Enable click/hover interactions (2 hours)
├─ 4pm-5pm:    Test prototype flows end-to-end (1 hour)
└─ DONE:       Interactive prototype ready! ✨

TOTAL: 32 hours / 4 days
```

---

## File Checklist

### Create These 8 Files

```
/05_Design/wireframes/lofi/

❑ midfi_homepage_desktop.svg     (1440×2600px)
❑ midfi_homepage_mobile.svg      (375×4200px)
❑ midfi_pdp_desktop.svg          (1440×2400px)
❑ midfi_pdp_mobile.svg           (375×3200px)
❑ midfi_artisan_desktop.svg      (1440×2800px)
❑ midfi_artisan_mobile.svg       (375×3600px)
❑ midfi_cart_desktop.svg         (1440×1600px)
❑ midfi_cart_mobile.svg          (375×2000px)

Total: 8 files
Formats: SVG (text-based XML)
```

### Reference Documents (Already Exist)

```
✅ PHASE_5D_SUMMARY.md                    (overview)
✅ MIDFI_IMPLEMENTATION_TEMPLATE.md       (practical)
✅ FIGMA_SVG_INTERACTIVITY_GUIDE.md       (Figma steps)
✅ SVG Layer Hierarchy & Naming Convention (reference artifact)

✅ Wireframe_Planning_Document.md         (Phase 5B)
✅ structural_foundation_documentation.md (Phase 5A)
✅ PHASE_5C_VISUAL_DESIGN_SYSTEM.md       (Phase 5C)
✅ component_inventory.md                 (Phase 5C)
```

---

## Success Criteria Checklist

### ✅ All SVG Files Created
- [ ] Homepage desktop (1440×2600)
- [ ] Homepage mobile (375×4200)
- [ ] PDP desktop (1440×2400)
- [ ] PDP mobile (375×3200)
- [ ] Artisan desktop (1440×2800)
- [ ] Artisan mobile (375×3600)
- [ ] Cart desktop (1440×1600)
- [ ] Cart mobile (375×2000)

### ✅ Design System Compliance
- [ ] Spacing: All gaps use 8px grid (xs/sm/md/lg/xl)
- [ ] Colors: Match Phase 5C palette exactly
- [ ] Grid: 12-col desktop (1440px), 4-col mobile (375px)
- [ ] Components: Match inventory specs
- [ ] Touch targets: 44×44px minimum (mobile), 48×48px (desktop)

### ✅ SVG Quality
- [ ] Valid XML syntax (opens in browser without errors)
- [ ] All groups have semantic `id` attributes
- [ ] Proper nesting: `<g id="Section—Name">` structure
- [ ] No CSS styles (use fill/stroke attributes)
- [ ] No external image references
- [ ] Text uses `<text>` elements (not images)

### ✅ Figma Integration
- [ ] All 8 SVGs imported successfully
- [ ] Layers preserve group names from SVG
- [ ] Components created from button/input/card groups
- [ ] Variants created for button states (default/hover/disabled/focus)
- [ ] Click interactions wired between screens
- [ ] Hover interactions working on desktop

### ✅ Prototype Testing
- [ ] All navigation flows work (Homepage → PDP → Artisan → Cart)
- [ ] Buttons trigger correct destination screens
- [ ] Hover states display correctly
- [ ] Focus states visible for keyboard navigation
- [ ] Mobile responsiveness verified
- [ ] No broken interactions

### ✅ Quality Assurance
- [ ] Colors verified against Phase 5C palette
- [ ] Spacing verified against 8px grid
- [ ] Component sizes verified against specs
- [ ] Accessibility annotations present
- [ ] Responsive behavior documented
- [ ] File organization clean and semantic

---

## Common Abbreviations

```
SVG  = Scalable Vector Graphics (text-based format)
PDP  = Product Detail Page
CTA  = Call-to-Action (button)
UX   = User Experience
UI   = User Interface
QA   = Quality Assurance
WCAG = Web Content Accessibility Guidelines
A11y = Accessibility (numeronym: a + 11 letters + y)
Px   = Pixels
Col  = Column
Mid-Fi = Mid-Fidelity
Hi-Fi = High-Fidelity
Lo-Fi = Low-Fidelity
```

---

## Key Takeaways

### What You're Doing
🎯 Creating **8 mid-fidelity SVG layouts** (bridge between wireframes and polished design)  
🎯 Importing to **Figma** and converting to **interactive components**  
🎯 Enabling **click-through prototype** for user testing  

### What Makes Mid-Fi Different
✅ **More detailed than wireframes** (real component sizes, spacing, colors)  
✅ **Less polished than hi-fi** (no shadows, gradients, or detailed effects)  
✅ **Design system applied** (grid, spacing, components, colors)  
✅ **Prototype-ready** (can click through flows, test UX)  

### Tools You Need
📝 **Text editor** (VS Code, Sublime) — to write SVG code  
🌐 **Browser** — to validate SVG files  
🎨 **Figma** — to import SVG and create interactive prototype  
📚 **Reference docs** — (keep open for lookups)  

### Time Investment
⏱️ **4 days** / **~30 hours** of focused work  
⏱️ **SVG creation:** 16-24 hours (bulk of work)  
⏱️ **Figma setup:** 4-6 hours  
⏱️ **Testing:** 2-4 hours  

---

## Next Phase Preview

Once Phase 5D is complete:

### Phase 5E: Hi-Fi Mockups
- Apply full visual design (colors, shadows, effects)
- Add detailed typography
- Refine micro-interactions
- ~10-15 hours

### Phase 5F: Developer Handoff
- Generate technical specs
- Export components and assets
- Create implementation documentation
- ~6-8 hours

---

## You're Ready! 🚀

You have:
✅ Clear understanding of what to build  
✅ Complete reference documents  
✅ SVG code snippets to copy  
✅ 4-day timeline  
✅ Quality checklist  

**Next step:** Read PHASE_5D_SUMMARY.md → Start with SVG template

---

**Status:** 🟢 **READY FOR PHASE 5D**

**Start Date:** Today  
**End Date:** 4 days from now  
**Result:** Interactive Figma prototype with all 4 screens  

**Let's build!** 🎨

---

*Quick Summary Created: December 19, 2025*  
*Designer: Jim Zhao*  
*Project: ArtisanCrafts UI/UX Capstone*
