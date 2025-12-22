# Sketches vs. Lo-Fi Wireframes: Do You Need Both?
**Understanding the Difference and Making the Decision**

**Created By:** Jim Zhao  
**Date:** December 18, 2025

---

## Your Question

> "I think I had sketches in ideate phase. Is that redundant to Lo-Fi Wireframes?"

**Short Answer:** It depends on the fidelity level of your sketches. You might be able to skip lo-fi wireframes if your sketches are already detailed enough.

---

## What You Have: Sketches (Phase 04)

### Your Existing Sketches:
- ✅ **8 SVG files** (4 screens × 2 breakpoints)
- ✅ Created in **Phase 04: Ideate**
- ✅ Location: `04_Ideate/sketches/`

**Files:**
1. `sketch_01_homepage_mobile.svg`
2. `sketch_01_homepage_desktop.svg`
3. `sketch_02_product_detail_mobile.svg`
4. `sketch_02_product_detail_desktop.svg`
5. `sketch_03_artisan_profile_mobile.svg`
6. `sketch_03_artisan_profile_desktop.svg`
7. `sketch_04_cart_checkout_mobile.svg`
8. `sketch_04_cart_checkout_desktop.svg`

---

## The Typical Fidelity Progression

### Standard UX Design Fidelity Levels:

```
1. Paper Sketches (Ideate Phase)
   ↓
2. Lo-Fi Wireframes (Design Phase)
   ↓
3. Mid-Fi Wireframes (Optional)
   ↓
4. Hi-Fi Mockups (Design Phase)
```

### The Question: Are Your "Sketches" Actually Lo-Fi Wireframes?

This depends on the **fidelity level** of your sketches.

---

## Sketches vs. Wireframes: The Key Differences

### **1. Traditional Paper/Whiteboard Sketches (Ideate Phase)**

**Characteristics:**
- ✏️ Hand-drawn on paper or whiteboard
- Very rough, quick iteration
- Focuses on layout zones, not details
- May have cross-outs, arrows, annotations
- Multiple variations explored rapidly
- Low commitment (easy to throw away and restart)

**Purpose:**
- Rapid ideation
- Exploring multiple layout options
- Quick validation with team
- Not meant for sharing with stakeholders

**Example:**
```
┌─────────────────────┐
│ [LOGO]    [SEARCH]  │  ← Header
├─────────────────────┤
│                     │
│   BIG IMAGE HERE    │  ← Hero section
│   [Button]          │
│                     │
├─────────────────────┤
│ [Box] [Box] [Box]   │  ← Product cards
├─────────────────────┤
```

---

### **2. Digital "Sketches" in Figma/SVG (Your Current Files)**

**Characteristics:**
- 🖥️ Created digitally in Figma or vector tool
- Simple boxes and rectangles (grayscale)
- Basic labels indicating content ("Product Image", "Add to Cart")
- Precise viewport sizes (375px mobile, 1440px desktop)
- Clean, professional appearance
- All screens structured and organized

**Purpose:**
- Document layout decisions after initial ideation
- Communicate structure to team/stakeholders
- Transition from rough ideas to structured design
- **This is actually closer to lo-fi wireframes**

**Example (Your SVG Sketches):**
```
┌───────────────────────────────────┐
│ [Logo]  [Search Bar]  [Cart Icon] │  ← 80px height header
├───────────────────────────────────┤
│                                   │
│  [Hero Image: Maker Photo]        │  ← 400px height
│  [Story Text Box]                 │
│  [Shop Their Work Button]         │  ← 48px height button
│                                   │
├───────────────────────────────────┤
│ [Product Card] [Product Card]     │  ← 2-column grid (mobile)
│ [Product Card] [Product Card]     │
├───────────────────────────────────┤
```

---

### **3. Lo-Fi Wireframes (Design Phase)**

**Characteristics:**
- 🖥️ Created digitally in Figma or wireframe tool
- Precise grid system applied (12-column desktop, 4-column mobile)
- Exact spacing defined (8px, 16px, 24px based on spacing system)
- All components with consistent sizing
- Includes interactive states (hover, active, disabled)
- Real content hierarchy (H1, H2, body text indicated)
- Annotations with measurements

**Purpose:**
- Define exact layout structure before visual design
- Establish component patterns and reusability
- Create blueprint for style guide application
- Validate with usability testing (optional)

**Example:**
```
┌────────────────────────────────────────────────────────────┐
│ [Logo: 120×40px]  [Search: 400×48px]  [Cart: 48×48px]     │  ← Header: 80px H, 16px padding
├────────────────────────────────────────────────────────────┤
│                                                            │
│  [Hero Image: 1440×560px]                                 │  ← Exact measurements
│  [H1: Inter 48px Bold]                                    │  ← Typography specified
│  [Body: Inter 16px Regular, 24px line height]             │
│  [Button: 180×56px, 16px border radius]                   │  ← Component specs
│                                                            │
├────────────────────────────────────────────────────────────┤
│ Grid: 12 columns, 24px gutters, 80px margins             │  ← Grid system applied
│ [Card: 280×400px] [Card] [Card] [Card]                   │  ← 4-column layout
│ 24px gap between cards                                    │
├────────────────────────────────────────────────────────────┤
```

---

## Assessing Your Sketches: Are They Lo-Fi Wireframes?

### Key Questions to Determine Fidelity Level:

#### **Question 1: Do your sketches have precise measurements?**
- ❓ Are component sizes consistent across screens?
- ❓ Do you have exact pixel dimensions for key elements?
- ❓ Is spacing measured (e.g., 16px, 24px, 40px)?

**If YES:** Your sketches are **lo-fi wireframes**  
**If NO:** Your sketches are **concept sketches** → Need lo-fi wireframes

---

#### **Question 2: Do your sketches apply a grid system?**
- ❓ Is there a 12-column grid on desktop layouts?
- ❓ Is there a 4-column grid on mobile layouts?
- ❓ Do all elements align to the grid?

**If YES:** Your sketches are **lo-fi wireframes**  
**If NO:** Your sketches are **concept sketches** → Need lo-fi wireframes

---

#### **Question 3: Do your sketches define component patterns?**
- ❓ Are buttons consistently sized across all screens?
- ❓ Are input fields standardized (height, padding)?
- ❓ Are card components reusable with same structure?

**If YES:** Your sketches are **lo-fi wireframes**  
**If NO:** Your sketches are **concept sketches** → Need lo-fi wireframes

---

#### **Question 4: Do your sketches show interactive states?**
- ❓ Are hover states defined for buttons/links?
- ❓ Are disabled states shown for form elements?
- ❓ Are error states defined for validation?

**If YES:** Your sketches are **detailed lo-fi wireframes**  
**If NO:** Your sketches are **basic lo-fi wireframes** → May need to add states

---

#### **Question 5: Could a developer build from your sketches (with a style guide)?**
- ❓ Are layouts structured enough to translate to code?
- ❓ Are responsive behaviors clear (mobile vs. desktop)?
- ❓ Are all component relationships defined?

**If YES:** Your sketches are **lo-fi wireframes** (sufficient for next phase)  
**If NO:** Your sketches are **concept sketches** → Need lo-fi wireframes

---

## Decision Framework: Do You Need Lo-Fi Wireframes?

### Scenario A: Your Sketches Are Detailed (Structure + Measurements)

**Characteristics:**
- ✅ Precise component sizes
- ✅ Grid system applied
- ✅ Consistent spacing
- ✅ Reusable component patterns
- ✅ All 85 MVP features represented

**Decision:** **Your sketches ARE lo-fi wireframes**

**Next Steps:**
1. ✅ Skip "lo-fi wireframes" deliverable (you already have them)
2. ⏩ Move directly to **Moodboard** (visual direction)
3. ⏩ Create **Style Guide** (colors, typography, spacing specs)
4. ⏩ Build **Component Library** (apply style guide to your wireframe components)
5. ⏩ Create **Hi-Fi Mockups** (add visual design to wireframes)

**Rename Files (Optional but Recommended):**
- Move or copy sketches to `05_Design/wireframes/lofi/`
- Rename: `sketch_01_homepage_mobile.svg` → `wireframe_homepage_mobile_v1.svg`
- Update documentation to call them "wireframes" instead of "sketches"

---

### Scenario B: Your Sketches Are Rough (Concept Only)

**Characteristics:**
- ❌ Approximate sizes (no exact pixels)
- ❌ No grid system applied
- ❌ Spacing is visual estimation, not measured
- ❌ Components vary in size across screens
- ❌ Some MVP features missing or unclear

**Decision:** **Your sketches are concept sketches**

**Next Steps:**
1. ⏩ Create new **Lo-Fi Wireframes** in Figma
   - Use sketches as reference for layout zones
   - Apply 12-column grid (desktop) and 4-column grid (mobile)
   - Define exact spacing (8px, 16px, 24px, 40px, 64px)
   - Standardize component sizes (buttons, inputs, cards)
   - Ensure all 85 MVP features are represented
2. ⏩ Then proceed to **Moodboard**
3. ⏩ Create **Style Guide**
4. ⏩ Build **Component Library**
5. ⏩ Create **Hi-Fi Mockups**

---

## How to Evaluate Your Sketches

### Quick Audit Checklist:

Open your sketch files and check:

- [ ] **Homepage Mobile (sketch_01_homepage_mobile.svg)**
  - Do all buttons have consistent heights (e.g., 48px or 56px)?
  - Are product cards exactly the same size?
  - Is spacing between sections measured (e.g., 24px, 40px)?

- [ ] **Product Detail Mobile (sketch_02_product_detail_mobile.svg)**
  - Is the "Add to Cart" button the same size as homepage buttons?
  - Are input fields (shipping calculator) consistent with cart page inputs?
  - Is the maker snippet card a reusable component pattern?

- [ ] **Grid System**
  - Does desktop layout use a 12-column grid with defined gutters?
  - Does mobile layout use a 4-column grid?
  - Do all elements align to the grid?

- [ ] **Component Consistency**
  - Are all H1 headings the same size across screens?
  - Are all body text blocks using the same font size/line height?
  - Are all primary buttons identical in appearance?

**If you checked ≥80% of boxes:** Your sketches are **lo-fi wireframes** → Skip creating new wireframes

**If you checked <80% of boxes:** Your sketches are **concept sketches** → Need lo-fi wireframes

---

## Industry Standard: What Do Professionals Do?

### Option 1: Sketch → Wireframe → Hi-Fi (Traditional)

```
Phase 04: Ideate
  ↓
Paper/Whiteboard Sketches (rough, multiple iterations)
  ↓
Phase 05: Design
  ↓
Lo-Fi Wireframes in Figma (precise, measured, grid-based)
  ↓
Style Guide + Components
  ↓
Hi-Fi Mockups
```

**When this works:**
- Large teams with dedicated UX vs. UI designers
- Projects with multiple stakeholders requiring frequent iteration
- Complex products needing extensive validation before visual design

---

### Option 2: Digital Sketches → Hi-Fi (Modern)

```
Phase 04: Ideate
  ↓
Digital "Sketches" in Figma (precise layouts, but grayscale)
  ↓
Phase 05: Design
  ↓
Style Guide + Components
  ↓
Apply style guide to digital sketches = Hi-Fi Mockups
```

**When this works:**
- Solo designers or small teams
- Tight timelines
- Projects with clear requirements and less iteration
- **Your digital sketches are already structured enough**

---

### Option 3: Skip Sketches Entirely (Rare but valid)

```
Phase 04: Ideate
  ↓
Wireframe Planning Document only
  ↓
Phase 05: Design
  ↓
Lo-Fi Wireframes in Figma (first visual output)
  ↓
Style Guide + Components
  ↓
Hi-Fi Mockups
```

**When this works:**
- Very experienced designers (can visualize without sketching)
- Projects with extremely tight deadlines
- Redesigns with existing patterns to follow

---

## My Assessment of Your Files

Based on your README_SKETCHES.md documentation, your "sketches" have:

✅ **Precise viewport sizes** (375px mobile, 1440px desktop)  
✅ **Organized file structure** (SVG exports from Figma)  
✅ **Comprehensive layouts** (all sections labeled and structured)  
✅ **Responsive considerations** (mobile vs. desktop differences documented)  
✅ **All 85 MVP features** represented across 4 screens  

**These characteristics suggest your sketches are actually lo-fi wireframes.**

### However, I Need to Verify:

Without seeing the actual SVG files, I can't confirm:
- ❓ Do components have exact pixel measurements?
- ❓ Is a grid system applied?
- ❓ Are spacing values defined (8px system)?
- ❓ Are component sizes consistent across screens?

---

## My Recommendation

### Path 1: If Your Sketches Are Detailed (Likely)

**DO THIS:**
1. ✅ **Rename your sketches to "wireframes"**
   - They're in the wrong directory (should be `05_Design/wireframes/lofi/`)
   - Copy or move files from `04_Ideate/sketches/` to `05_Design/wireframes/lofi/`
   - Rename: `sketch_XX_*` → `wireframe_XX_*`

2. ✅ **Skip creating new lo-fi wireframes** (avoid redundant work)

3. ⏩ **Proceed to visual design:**
   - Moodboard & visual direction
   - Brand & visual strategy
   - Style guide (comprehensive)
   - Component library
   - Hi-fi mockups (apply style guide to your existing wireframes)

**Time Saved:** 8-12 hours (don't recreate what you already have)

---

### Path 2: If Your Sketches Are Rough (Less Likely)

**DO THIS:**
1. ⏩ **Create new lo-fi wireframes in Figma**
   - Use sketches as layout reference
   - Apply proper grid system
   - Define exact measurements
   - Standardize components

2. ⏩ **Then proceed to visual design**

**Time Investment:** 8-12 hours for wireframes, then proceed as Path 1

---

## How to Decide RIGHT NOW

### Quick Test: Open One Sketch File

**Open:** `sketch_01_homepage_mobile.svg` in Figma

**Check These 3 Things:**

1. **Select a button** (e.g., "Shop Their Work" CTA)
   - Does the properties panel show exact dimensions (e.g., 343×56px)?
   - Or is it approximate/unlabeled?

2. **Turn on layout grid** (View → Layout Grids)
   - Is there a 4-column grid defined?
   - Do elements snap to the grid?

3. **Check spacing between sections**
   - Select two adjacent sections (e.g., hero and product grid)
   - Does the gap show as a measured value (e.g., 40px)?
   - Or is it just visually spaced?

**Results:**
- ✅ If all 3 = **YES** → Your sketches ARE wireframes, skip creating new ones
- ❌ If 2+ = **NO** → Your sketches are concept sketches, create new wireframes

---

## Summary: The Answer to Your Question

> "Are sketches redundant to lo-fi wireframes?"

**Answer:** **It depends on the fidelity level.**

- **If your sketches have precise measurements, grid systems, and consistent components** → They ARE lo-fi wireframes (skip creating new ones)

- **If your sketches are rough concept layouts without exact specs** → They are ideation sketches (need separate lo-fi wireframes)

**My Hypothesis:** Based on your documentation, your "sketches" are likely **detailed enough to be wireframes**. You probably don't need to create separate lo-fi wireframes.

**Next Step:** Verify by opening one sketch file and checking for precise measurements, grid system, and component consistency.

If verified: **Move to visual design phase** (moodboard, style guide, components, hi-fi mockups).

---

## Action Item

**Would you like me to:**
1. Help you audit your sketch files to determine fidelity level?
2. Create a checklist to evaluate whether they meet wireframe standards?
3. Proceed directly to creating moodboard, brand strategy, and style guide (assuming sketches = wireframes)?

Let me know which path makes sense!

---

**Status:** ✅ Analysis Complete - Decision Framework Provided  
**Created:** December 18, 2025  
**Version:** 1.0
