# Design System Timing: Before or After Lo-Fi Wireframes?
**Resolving the Circular Dependency**

**Created By:** Jim Zhao  
**Date:** December 18, 2025

---

## Your Question

> "Should I have design system first before Lo-Fi as the spacing and etc will need that?"

**Short Answer:** You need a **PARTIAL design system** (spacing, grid) before lo-fi wireframes, but the **FULL design system** (colors, typography, components with visual design) comes after.

---

## The Circular Dependency Problem

### The Confusion:

**Option A:** Design system BEFORE wireframes
- ✅ Wireframes can use correct spacing (8px, 16px, 24px)
- ✅ Wireframes can apply grid system (12-col, 4-col)
- ❌ But how do you define components without seeing layouts?
- ❌ How do you know what components you need?

**Option B:** Wireframes BEFORE design system
- ✅ Wireframes reveal what components you need
- ✅ Layout decisions inform component patterns
- ❌ But wireframes without spacing standards = inconsistent
- ❌ Wireframes without grid = misaligned elements

**The Problem:** You need spacing to make wireframes, but you need wireframes to know what components to build! 🔄

---

## The Solution: Split the Design System into Phases

### Phase 1: **Structural Foundation** (BEFORE Lo-Fi Wireframes)
These elements define layout structure, not visual appearance:

1. **Grid System**
   - 12-column desktop (1440px, 24px gutters, 80px margins)
   - 4-column mobile (375px, 16px gutters, 16px margins)
   
2. **Spacing System**
   - Base unit: 8px
   - Scale: 8px, 16px, 24px, 40px, 64px
   - Usage: Component padding, margins, gaps

3. **Breakpoints**
   - Mobile: 375px
   - Tablet: 768px (if needed)
   - Desktop: 1440px

4. **Component Sizing Standards** (Basic)
   - Touch targets: 44×44px minimum (Apple HIG)
   - Button heights: 48px or 56px
   - Input field heights: 48px
   - Header height: 64px or 80px

**Why These Come First:**
- These are **layout structure** decisions, not visual design
- They're needed to create consistent, professional wireframes
- They're based on **accessibility standards** and **platform conventions**, not aesthetics

---

### Phase 2: **Lo-Fi Wireframes** (Using Structural Foundation)
Create grayscale wireframes applying:
- ✅ Grid system
- ✅ Spacing system
- ✅ Basic component sizing
- ❌ NO colors (grayscale only)
- ❌ NO specific fonts (generic sans-serif)
- ❌ NO visual styling (no shadows, gradients, etc.)

**What You Learn from Wireframes:**
- What components you actually need (button types, card variations, form patterns)
- Component hierarchy and relationships
- Repetition patterns (what should be reusable)
- Layout complexity and challenges

---

### Phase 3: **Visual Design System** (AFTER Lo-Fi Wireframes)
Now you know what components exist, so you can define:

1. **Moodboard & Visual Direction**
   - Color inspiration
   - Typography references
   - Photography style
   - UI pattern examples

2. **Brand & Visual Strategy**
   - Brand personality (authentic, warm, trustworthy)
   - Visual principles
   - Competitive positioning

3. **Color Palette**
   - Primary colors (brand, CTAs)
   - Neutral colors (backgrounds, text)
   - Semantic colors (success, error, warning)
   - Accessibility validation

4. **Typography System**
   - Font families (primary, secondary)
   - Type scale (H1-H6, body, captions)
   - Line heights, weights

5. **Component Library** (Visual Design)
   - Apply colors and typography to wireframe components
   - Define all states (hover, active, focus, disabled, error)
   - Add visual effects (shadows, borders, gradients)
   - Document usage guidelines

6. **Iconography**
   - Icon library choice
   - Icon sizes and usage

7. **Effects & Elevation**
   - Shadow levels
   - Border radius
   - Opacity values

**Why These Come After:**
- You can't design components until you know what components exist
- Visual design decisions should be informed by layout structure
- Color/typography choices can be applied consistently once layouts are finalized

---

## The Correct Workflow

### ✅ The Right Order:

```
Phase 1: STRUCTURAL FOUNDATION (Before Wireframes)
├── Grid System (12-col desktop, 4-col mobile)
├── Spacing System (8px base unit, scale)
├── Breakpoints (375px, 1440px)
└── Basic Component Sizing (44px touch targets, 48px buttons)
    ↓
Phase 2: LO-FI WIREFRAMES (Using Foundation)
├── Apply grid to all layouts
├── Use spacing system for consistency
├── Create all screens in grayscale
└── Identify component patterns
    ↓
Phase 3: VISUAL DESIGN SYSTEM (After Wireframes)
├── Moodboard & Visual Direction
├── Brand & Visual Strategy
├── Color Palette
├── Typography System
├── Component Library (visual design)
├── Iconography
└── Effects & Elevation
    ↓
Phase 4: HI-FI MOCKUPS (Apply Visual System)
└── Add colors, typography, and visual design to wireframes
```

---

## What You Need BEFORE Lo-Fi Wireframes

### Minimal Design System (Structural Only)

Create this document first: **`design_system_structural_foundation.md`**

#### **1. Grid System**

**Desktop (1440px):**
- 12 columns
- 24px gutters
- 80px left/right margins
- Content max-width: 1280px

**Mobile (375px):**
- 4 columns
- 16px gutters
- 16px left/right margins
- Content width: 343px

**How to Apply in Figma:**
- Layout Grid settings: Columns, Count, Gutter, Margin
- Enable grid: View → Layout Grids → Show Layout Grids

---

#### **2. Spacing System**

**Base Unit:** 8px

**Scale:**
- **xs:** 8px (tight spacing within components)
- **sm:** 16px (spacing between related elements)
- **md:** 24px (spacing between component groups)
- **lg:** 40px (spacing between major sections)
- **xl:** 64px (spacing between hero and content)

**Usage Guidelines:**
- Component padding: 16px or 24px
- Section gaps: 40px or 64px
- Card margins: 16px or 24px
- Element gaps: 8px or 16px

**How to Apply in Figma:**
- Use Auto Layout with specific gap values (8, 16, 24, 40, 64)
- Set padding using Auto Layout (16px, 24px)

---

#### **3. Component Sizing Standards**

**Interactive Elements (Accessibility):**
- Touch targets: **44×44px minimum** (Apple HIG, WCAG)
- Exception: Dense UI can use 32×32px with adequate spacing

**Buttons:**
- Primary button height: **56px** (mobile) or **48px** (desktop)
- Button padding: **24px** horizontal (or 16px for compact)
- Icon-only buttons: **48×48px**

**Form Inputs:**
- Input field height: **48px**
- Input padding: **16px** horizontal
- Label spacing: **8px** above input

**Cards:**
- Minimum card height: **200px** (to accommodate content)
- Card padding: **24px** (or 16px for compact)

**Header/Navigation:**
- Header height: **64px** (mobile) or **80px** (desktop)
- Sticky header on scroll: same height

---

#### **4. Breakpoints**

**Mobile First Approach:**
- **Mobile:** 375px (primary design target - 70% of traffic)
- **Tablet:** 768px (optional for MVP)
- **Desktop:** 1440px (secondary target)

**Responsive Behavior:**
- Mobile: Single column, vertical stacking
- Desktop: Multi-column layouts, sidebars

---

### Time to Create Structural Foundation: 1-2 hours

This is a **lightweight document** focusing only on layout structure, not visual design.

---

## What You DON'T Need Before Wireframes

### Full Design System Elements (Come AFTER Wireframes)

❌ **Color Palette** - Not needed for grayscale wireframes  
❌ **Typography System** - Use generic sans-serif placeholder  
❌ **Font Families** - Wireframes don't specify actual fonts  
❌ **Component Visual Design** - Buttons are just gray rectangles in wireframes  
❌ **Iconography** - Use simple placeholder icons or [icon name] labels  
❌ **Shadows/Effects** - No shadows in lo-fi wireframes  
❌ **Brand Visual Strategy** - Comes after structure is validated

---

## Practical Example: Button in Each Phase

### Phase 1: Structural Foundation (Before Wireframes)
**Definition:**
- Height: 56px
- Horizontal padding: 24px
- Width: Auto (based on content)
- Minimum width: 120px
- Border radius: 8px (standard)

**Why Now:**
- Ensures all buttons in wireframes are consistently sized
- Based on accessibility (44px minimum touch target)

---

### Phase 2: Lo-Fi Wireframes (Using Foundation)
**Appearance:**
- Gray rectangle: 56px height
- Label: "Add to Cart" (generic sans-serif)
- No color (grayscale)
- No shadow
- No specific font

**Why Now:**
- Test if button placement works in layout
- Validate button is large enough and visible
- Ensure consistent button sizes across all screens

---

### Phase 3: Visual Design System (After Wireframes)
**Definition:**
- Colors:
  - Primary button: Brand color background (#2563EB)
  - Text: White (#FFFFFF)
  - Hover: Darker brand color (#1D4ED8)
- Typography:
  - Font: Inter SemiBold
  - Size: 16px
  - Line height: 24px
- Effects:
  - Shadow: 0 1px 2px rgba(0,0,0,0.05)
  - Border radius: 8px
- States:
  - Default, Hover, Active, Focus, Disabled

**Why Now:**
- You know buttons exist from wireframes
- You've validated placement and sizing
- Now add visual design that aligns with brand

---

### Phase 4: Hi-Fi Mockups (Apply Visual System)
**Appearance:**
- Blue button with "Add to Cart" in white Inter SemiBold
- Subtle shadow for depth
- All states designed (hover shows darker blue)

**Why Now:**
- Structure validated
- Visual system defined
- Ready for production design

---

## Your Specific Situation

Based on your project:

### What You Have:
- ✅ Sketches (8 SVG files) in `04_Ideate/sketches/`
- ✅ Wireframe Planning Document

### What You Need to Check:

**Option A: If your sketches already have spacing/grid:**
- Your sketches already applied structural foundation
- They ARE lo-fi wireframes
- **Next step:** Create visual design system (moodboard, colors, typography)

**Option B: If your sketches don't have precise spacing/grid:**
- Your sketches are concept layouts
- **Next step:** 
  1. First: Create structural foundation document (1-2 hours)
  2. Then: Create proper lo-fi wireframes applying foundation (8-12 hours)
  3. Then: Create visual design system

---

## Decision Framework

### Ask yourself:

**Question 1:** Do my current sketch files use consistent spacing?
- Can you measure gaps between sections and see 24px, 40px, 64px?
- Or are gaps approximate/eyeballed?

**Question 2:** Do my sketches apply a grid system?
- Are there visible grid lines in Figma?
- Do elements snap to columns?

**If YES to both:**
- ✅ Your sketches already used structural foundation
- ✅ Skip creating new wireframes
- ⏩ Move to visual design system

**If NO to either:**
- ⏩ Create structural foundation document first (1-2 hours)
- ⏩ Create new lo-fi wireframes using foundation (8-12 hours)
- ⏩ Then create visual design system

---

## Recommended Action Plan

### Path 1: Your Sketches Have Structure (Most Likely)

**Do This:**
1. ✅ **Audit your sketches** (30 min)
   - Check for consistent spacing
   - Check for grid system
   - Check for component sizing standards

2. ✅ **Document your existing structural foundation** (1 hour)
   - Extract spacing values you used (8px, 16px, 24px, etc.)
   - Document grid settings (columns, gutters, margins)
   - Document component sizing (button heights, input heights)
   - Create: `design_system_structural_foundation.md`

3. ✅ **Rename sketches to wireframes** (10 min)
   - Move to `05_Design/wireframes/lofi/`
   - Update documentation

4. ⏩ **Create visual design system** (20-30 hours)
   - Moodboard
   - Brand strategy
   - Color palette
   - Typography
   - Component library (visual)
   - Iconography
   - Effects

5. ⏩ **Create hi-fi mockups** (20-30 hours)
   - Apply visual system to wireframes

---

### Path 2: Your Sketches Are Rough (Less Likely)

**Do This:**
1. ⏩ **Create structural foundation** (1-2 hours)
   - Grid system specifications
   - Spacing system definition
   - Component sizing standards
   - Create: `design_system_structural_foundation.md`

2. ⏩ **Create lo-fi wireframes** (8-12 hours)
   - Apply structural foundation
   - Use sketches as layout reference
   - Create precise, measured wireframes

3. ⏩ **Create visual design system** (20-30 hours)
   - Moodboard through effects (as in Path 1)

4. ⏩ **Create hi-fi mockups** (20-30 hours)

---

## Summary: The Answer

> "Should I have design system first before Lo-Fi as the spacing and etc will need that?"

**Answer:** **Yes, but only the STRUCTURAL parts** (grid, spacing, sizing), **not the VISUAL parts** (colors, fonts, shadows).

### The Two-Part Design System:

**Part 1: Structural Foundation (Before Wireframes)**
- Grid system (12-col, 4-col)
- Spacing system (8px base unit)
- Component sizing (44px touch targets, 48px buttons)
- **Time:** 1-2 hours
- **Purpose:** Enable consistent, professional wireframes

**Part 2: Visual Design System (After Wireframes)**
- Moodboard, brand strategy, colors, typography, components, icons, effects
- **Time:** 20-30 hours
- **Purpose:** Define visual appearance for hi-fi mockups

---

## Next Step

**Would you like me to:**

1. **Create a Structural Foundation template** for you to fill out before/during wireframe creation?

2. **Help you audit your existing sketches** to see if they already have structural foundation applied?

3. **Create the full design system templates** (both structural and visual) so you have the complete framework?

Let me know which would be most helpful!

---

**Status:** ✅ Analysis Complete - Decision Framework Provided  
**Created:** December 18, 2025  
**Version:** 1.0
