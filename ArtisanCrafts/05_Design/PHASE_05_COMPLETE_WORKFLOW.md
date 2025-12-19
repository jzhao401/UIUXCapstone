# Phase 05 Design: Complete Workflow & Missing Deliverables
**ArtisanCrafts Capstone Project - Design Stage Roadmap**

**Created By:** Jim Zhao  
**Date:** December 18, 2025  
**Status:** 🔵 Planning - Identifying Missing Deliverables

---

## Current Status: What We Have

### ✅ Completed (Phase 01-04):
- [x] Discovery & brief analysis
- [x] Competitive analysis
- [x] User research & persona (Olivia Carter)
- [x] Journey maps & empathy maps
- [x] Problem statements
- [x] Information architecture (sitemap)
- [x] User flows
- [x] Feature prioritization (85 MVP features)
- [x] Success metrics
- [x] Sketches (4 screens × 2 breakpoints)
- [x] **Wireframe Planning Document** ← Just completed

### 🔵 In Progress (Phase 05):
- [ ] Lo-fi wireframes
- [ ] **Moodboard** ← MISSING
- [ ] **Brand & Visual Strategy** ← MISSING
- [ ] **Style Guide (Comprehensive)** ← MISSING
- [ ] **Component Library & Inventory** ← MISSING
- [ ] Hi-fi mockups

---

## The Correct Phase 05 Workflow

### Standard UX/UI Design Process (Phase 05):

```
1. Wireframe Planning (✅ Complete)
   ↓
2. Lo-Fi Wireframes (⏩ Next)
   ↓
3. Visual Design Foundation (❌ MISSING - Need to create)
   ├── Moodboard
   ├── Brand Strategy
   └── Visual Direction
   ↓
4. Style Guide (❌ MISSING - Need to create)
   ├── Color Palette
   ├── Typography System
   ├── Spacing & Grid
   ├── Iconography
   └── Visual Principles
   ↓
5. Component Library (❌ MISSING - Need to create)
   ├── Component Inventory
   ├── Component States
   ├── Interaction Patterns
   └── Usage Guidelines
   ↓
6. Hi-Fi Mockups (⏸️ Cannot start without above)
   ├── Apply style guide
   ├── Use component library
   └── Create production-ready designs
```

---

## Missing Deliverables: What We Need to Create

### 1. **Moodboard & Visual Direction**

**Purpose:** Establish visual aesthetic before defining style guide

**What It Includes:**
- Reference images showing desired aesthetic (handcrafted, authentic, warm)
- Color inspiration from craft materials (wood, leather, clay, natural fibers)
- Typography examples showing personality (handmade but legible)
- Photography style (natural light, authentic, maker-focused)
- UI pattern references (warm e-commerce sites, artisan platforms)
- Competitive visual audit (what to emulate, what to avoid)

**Deliverable:**
- `moodboard_artisancrafts.md` - Documentation
- `moodboard_artisancrafts_visual.png` - Visual board (Figma export)
- References to brand values: authentic, warm, trustworthy, maker-centric

**Why We Need This:**
- Grounds style guide decisions in research and brand strategy
- Ensures visual design aligns with persona preferences (Olivia values authenticity)
- Provides reference for consistent aesthetic across all screens
- Validates design direction before investing in full style guide

---

### 2. **Brand & Visual Strategy Document**

**Purpose:** Define brand personality and visual principles before style guide

**What It Includes:**
- **Brand Personality:** How should ArtisanCrafts feel? (warm, trustworthy, authentic, maker-centric)
- **Visual Principles:** (from user research)
  - Authentic over polished (Olivia wants real maker stories, not corporate)
  - Warm over cold (handmade goods, human connection)
  - Clean over cluttered (premium pricing justification)
  - Accessible over exclusive (WCAG 2.1 AA minimum)
- **Competitive Positioning:** Visual differentiation from Etsy
- **User Preferences:** (from persona)
  - High-quality photography but authentic
  - Generous whitespace = premium feel
  - Clear hierarchy = easy scanning
  - Mobile-first = thumb-friendly

**Deliverable:**
- `brand_visual_strategy.md`

**Why We Need This:**
- Style guide decisions need justification rooted in brand and user needs
- Ensures color/typography/spacing choices support business goals
- Provides rationale for design decisions in capstone documentation

---

### 3. **Style Guide (Comprehensive)**

**Purpose:** Define visual language before creating hi-fi mockups

**What It Includes:**

#### A. **Color Palette**
- **Primary colors:** (2-3 colors)
  - Brand color (CTAs, accents)
  - Rationale tied to brand personality
- **Neutral colors:** (4-5 grays + white/black)
  - Text colors (body, headings, captions)
  - Background colors (primary, secondary, tertiary)
- **Semantic colors:** (success, error, warning, info)
- **Accessibility validation:** All combinations meet WCAG 2.1 AA (4.5:1 for body text, 3:1 for large text)

#### B. **Typography System**
- **Font families:** (primary, secondary if needed)
  - Rationale for font choice (legibility, personality, web-safe)
- **Type scale:** (modular scale based on base 16px)
  - H1, H2, H3, H4, H5, H6
  - Body text, captions, labels
  - Line heights for each
- **Font weights:** (regular, medium, semibold, bold)
- **Usage guidelines:** When to use each level

#### C. **Spacing System**
- **Base unit:** 8px (standard)
- **Spacing scale:** 8px, 16px, 24px, 40px, 64px
- **Usage guidelines:** Component spacing, section spacing

#### D. **Grid System**
- **Desktop:** 12-column grid, 1440px max-width, 80px margins, 24px gutters
- **Mobile:** 4-column grid, 375px width, 16px margins, 16px gutters

#### E. **Iconography**
- **Icon library:** (Lucide, Heroicons, custom)
- **Icon sizes:** 16px, 20px, 24px, 32px
- **Icon style:** Outline vs. filled
- **Usage guidelines:** When to use icons

#### F. **Effects & Elevation**
- **Shadows:** (0-4 levels for cards, modals, dropdowns)
- **Border radius:** (0px, 4px, 8px, 16px, full)
- **Opacity values:** (for overlays, disabled states)

**Deliverables:**
- `style_guide_comprehensive.md` - Full documentation
- `style_guide_visual.svg` - Visual reference (Figma export)
- `color_palette.md` - Detailed color specs with hex/RGB/accessibility notes
- `typography_system.md` - Detailed type scale and usage
- `spacing_grid.md` - Grid and spacing specifications
- `iconography_guidelines.md` - Icon usage rules

**Why We Need This:**
- Hi-fi mockups require defined colors, typography, spacing
- Ensures visual consistency across all screens
- Provides developer handoff specifications
- Academic requirement for capstone project

---

### 4. **Component Library & Inventory**

**Purpose:** Define reusable UI components before creating hi-fi mockups

**What It Includes:**

#### A. **Component Inventory** (List all components used in MVP)
Based on 85 MVP features, components include:

**Atoms (smallest elements):**
- Button (primary, secondary, ghost, icon)
- Input field (text, email, password, number)
- Label
- Icon
- Badge (verified, values like "Sustainable")
- Link
- Divider
- Spinner/loader

**Molecules (simple combinations):**
- Search bar (input + icon button)
- Quantity selector (+/- buttons + number display)
- Star rating (icons + count)
- Filter tag (label + remove icon)
- Form field (label + input + error message)
- Progress indicator (step numbers + labels)
- Breadcrumb

**Organisms (complex combinations):**
- Header (logo + search + cart + account)
- Product card (image + title + maker + price + badge)
- Maker snippet card (photo + bio + link)
- Review card (user + rating + text + photos)
- Cart item (thumbnail + details + quantity + remove)
- Footer (links + social + newsletter)
- Image carousel (images + dots + navigation)

**Templates (page layouts):**
- Homepage layout
- Product detail layout
- Artisan profile layout
- Cart/checkout layout

#### B. **Component States**
For each interactive component, define:
- **Default state** (resting)
- **Hover state** (desktop)
- **Active/pressed state**
- **Focus state** (keyboard navigation)
- **Disabled state**
- **Error state** (for form fields)
- **Loading state** (for async actions)

#### C. **Component Specifications**
For each component, document:
- **Dimensions:** Width, height, padding, margins
- **Colors:** Background, text, borders (from style guide)
- **Typography:** Font size, weight, line height (from style guide)
- **Spacing:** Internal and external spacing (from spacing system)
- **Interactions:** Click behavior, hover effects, animations
- **Accessibility:** ARIA labels, keyboard support, contrast

#### D. **Usage Guidelines**
For each component:
- **When to use:** Context and appropriate use cases
- **When not to use:** Anti-patterns
- **Best practices:** Content, copy, interaction guidelines
- **Examples:** Visual examples in different contexts

**Deliverables:**
- `component_inventory.md` - List of all components
- `component_specs/` folder with individual files per component
  - `button.md` - Button component specifications
  - `input.md` - Input field specifications
  - `product_card.md` - Product card specifications
  - (etc. for all components)
- `component_states_guide.md` - Interactive states documentation
- `usage_guidelines.md` - Component usage best practices

**Why We Need This:**
- Hi-fi mockups should reuse components for consistency
- Ensures all interactive states are designed (not just default)
- Provides component library for Figma (speed up design)
- Essential for developer handoff (Phase 08)

---

## The Problem: We Skipped Foundation Work

### What Happened:
We went from **Wireframe Planning** → directly planning for **Hi-Fi Mockups**

We skipped:
1. ❌ Moodboard (visual direction)
2. ❌ Brand strategy (design principles)
3. ❌ Style guide (colors, typography, spacing)
4. ❌ Component library (reusable UI elements)

### Why This Is a Problem:
- **Can't create hi-fi mockups without a style guide** (what colors? fonts? spacing?)
- **Can't be consistent without components** (will redesign same button 20 times)
- **Can't justify design decisions** (capstone requires rationale)
- **Won't pass academic review** (style guide is typically required deliverable)

---

## Correct Order: Phase 05 Design Workflow

### Step-by-Step Process:

#### **Step 1: Lo-Fi Wireframes** (We planned this ✅)
- Create wireframes in Figma based on Wireframe Planning Document
- 4 screens × 2 breakpoints = 8 wireframe artboards
- Grayscale, boxes and lines, no visual design
- Export as SVG for documentation

**Time estimate:** 8-12 hours  
**Deliverable:** `wireframes/lofi/` folder with 8 SVG files

---

#### **Step 2: Moodboard & Visual Direction** (MISSING ❌)
- Research visual references aligned with brand values
- Gather inspiration: colors, typography, photography, UI patterns
- Create visual board in Figma or Pinterest
- Document rationale connecting to persona and brand

**Time estimate:** 3-5 hours  
**Deliverable:** `moodboard_artisancrafts.md` + visual board image

---

#### **Step 3: Brand & Visual Strategy** (MISSING ❌)
- Define brand personality (authentic, warm, trustworthy)
- Establish visual principles from user research
- Document competitive visual differentiation
- Set accessibility standards (WCAG 2.1 AA)

**Time estimate:** 2-3 hours  
**Deliverable:** `brand_visual_strategy.md`

---

#### **Step 4: Style Guide Development** (MISSING ❌)

**Sub-step 4a: Color Palette**
- Define primary, neutral, semantic colors
- Validate accessibility (contrast ratios)
- Document hex codes, RGB, usage guidelines

**Sub-step 4b: Typography System**
- Choose font families (Google Fonts or system fonts)
- Define type scale (H1-H6, body, captions)
- Set line heights, weights, usage

**Sub-step 4c: Spacing & Grid**
- Establish 8px spacing system
- Define grid specifications (12-col desktop, 4-col mobile)
- Document spacing usage

**Sub-step 4d: Iconography**
- Choose icon library (Lucide, Heroicons, etc.)
- Define icon sizes and style
- Document usage guidelines

**Sub-step 4e: Effects & Elevation**
- Define shadow levels for depth
- Set border radius values
- Document opacity usage

**Time estimate:** 10-15 hours total  
**Deliverables:**
- `style_guide/style_guide_comprehensive.md`
- `style_guide/style_guide_visual.svg`
- `style_guide/color_palette.md`
- `style_guide/typography_system.md`
- `style_guide/spacing_grid.md`
- `style_guide/iconography_guidelines.md`

---

#### **Step 5: Component Library** (MISSING ❌)

**Sub-step 5a: Component Inventory**
- List all components from wireframes (atoms, molecules, organisms)
- Categorize by type

**Sub-step 5b: Component Design in Figma**
- Create master components in Figma using style guide
- Define all states (default, hover, active, focus, disabled, error, loading)
- Build component variants

**Sub-step 5c: Component Documentation**
- Document specs for each component (dimensions, colors, typography, spacing)
- Write usage guidelines (when to use, when not to use)
- Create examples showing components in context

**Time estimate:** 15-20 hours  
**Deliverables:**
- `component_library/component_inventory.md`
- `component_library/component_specs/` (individual .md files per component)
- `component_library/component_states_guide.md`
- `component_library/usage_guidelines.md`
- Figma component library (master components with variants)

---

#### **Step 6: Hi-Fi Mockups** (Planned but can't start yet ⏸️)
- Apply style guide to wireframes
- Use component library for consistency
- Create production-ready designs for all 4 screens × 2 breakpoints
- Ensure all interactive states are designed

**Time estimate:** 20-30 hours  
**Deliverable:** `hifi_mockups/` folder with designs

---

## Revised Phase 05 Timeline

| Step | Deliverable | Time Estimate | Status |
|------|-------------|---------------|--------|
| 1 | Wireframe Planning Document | 4 hours | ✅ Complete |
| 2 | Lo-Fi Wireframes (8 artboards) | 8-12 hours | ⏩ Next |
| 3 | Moodboard & Visual Direction | 3-5 hours | ⏸️ Pending |
| 4 | Brand & Visual Strategy | 2-3 hours | ⏸️ Pending |
| 5 | Style Guide (comprehensive) | 10-15 hours | ⏸️ Pending |
| 6 | Component Library | 15-20 hours | ⏸️ Pending |
| 7 | Hi-Fi Mockups (8 artboards) | 20-30 hours | ⏸️ Pending |

**Total Phase 05 Time:** 62-89 hours

---

## What to Do Next: Action Plan

### Immediate Next Steps:

1. ✅ **Create Lo-Fi Wireframes**
   - Use Wireframe Planning Document as blueprint
   - Create 8 wireframe artboards in Figma (4 screens × 2 breakpoints)
   - Export SVGs and document

2. ⏩ **Create Moodboard**
   - Research visual references
   - Build moodboard in Figma
   - Document rationale

3. ⏩ **Write Brand & Visual Strategy**
   - Define brand personality
   - Establish visual principles
   - Document competitive positioning

4. ⏩ **Develop Style Guide**
   - Define color palette (with accessibility validation)
   - Create typography system
   - Establish spacing and grid
   - Choose iconography
   - Define effects and elevation

5. ⏩ **Build Component Library**
   - Create component inventory
   - Design components in Figma
   - Document all states and specs
   - Write usage guidelines

6. ⏩ **Create Hi-Fi Mockups**
   - Apply style guide to wireframes
   - Use component library
   - Design all screens with full fidelity

---

## Academic Requirements Check

### Typical Capstone Requirements for Phase 05:

- [x] Wireframes (lo-fi) ← Planned
- [ ] **Style guide** ← MISSING (required)
- [ ] **Component library** ← MISSING (often required)
- [ ] Hi-fi mockups ← Planned but can't start without above
- [ ] **Design rationale** ← Partially covered in moodboard/brand strategy

### What Most Courses Require:
1. **Visual Design Foundation** (moodboard, brand strategy)
2. **Style Guide** (colors, typography, spacing, components)
3. **Component Documentation** (inventory, specs, states, guidelines)
4. **Design Rationale** (why these choices align with user research)

We have research and wireframes, but **missing the bridge between wireframes and hi-fi mockups** (the style guide and components).

---

## Template Needs

Based on typical UX courses, we should have templates for:

### Templates We Need to Create:
1. **Moodboard Template** (visual direction framework)
2. **Style Guide Template** (comprehensive visual language)
3. **Component Library Template** (component specs and states)
4. **Brand Strategy Template** (visual principles and rationale)

These are standard deliverables in professional UX projects and most academic programs.

---

## Summary: The Gap We Need to Fill

### We Have:
- ✅ Research foundation (persona, journey maps, problem statements)
- ✅ Strategic foundation (features, metrics, user flows)
- ✅ Structural foundation (wireframe planning)

### We're Missing:
- ❌ **Visual foundation** (moodboard, brand strategy)
- ❌ **Design system** (style guide, components)
- ❌ **Bridge from wireframes to hi-fi mockups**

### Why This Matters:
Without the visual foundation and design system:
- Can't create consistent hi-fi mockups
- No rationale for design decisions
- Won't meet academic requirements
- Will waste time redesigning same elements multiple times
- Can't properly hand off to developers

---

## Next Action: What Should We Build First?

I recommend we create these missing deliverables in order:

1. **First:** Moodboard & Visual Direction
2. **Second:** Brand & Visual Strategy
3. **Third:** Style Guide (comprehensive)
4. **Fourth:** Component Library
5. **Then:** Hi-Fi Mockups (using above)

Should I start creating these templates and documents for ArtisanCrafts?

---

**Status:** 🔵 Analysis Complete - Ready to Build Missing Deliverables  
**Created:** December 18, 2025  
**Version:** 1.0
