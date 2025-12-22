# Phase 5C: Implementation Roadmap
## Visual Design System - Component Library Completion

**Date:** December 19, 2025  
**Designer:** Jim Zhao  
**Status:** Ready for Implementation  
**Estimated Duration:** 6-10 hours across 5-6 focused sessions

---

## Current Status: 60-70% Complete

### ✅ Foundation Complete
- Color system (7 primary/neutral + 4 semantic tokens)
- Typography system (Playfair Display + Inter)
- Spacing grid (8px base unit)
- Component inventory documentation (25+)
- 40+ component nodes visible in Figma

### 🔄 In Progress - Needs Completion
- State variations (Hover, Active, Disabled, Focus, Error)
- Missing components (Icons, Loading states, some controls)
- Accessibility focus indicators
- Interaction specifications

---

## Implementation Strategy

### Layer 1: Add Missing States (2-3 hours)
Add to existing components in Figma:
- ✓ Hover states (all interactive elements)
- ✓ Focus states (2px border, all buttons/inputs)
- ✓ Error states (forms with red border + message)
- ✓ Disabled states (all interactive components)

**Priority:** HIGH - Needed for Phase 06 prototype

### Layer 2: Create Missing Components (2 hours)
New components in Figma:
- Badges (NEW, SALE, FEATURED, LIMITED)
- Alerts (Success, Error, Info)
- Icons (Search, Cart, User, Heart, Close, Menu - 6-7 icons)
- Checkboxes/Radio buttons

**Priority:** HIGH - MVP components

### Layer 3: Organization & Naming (1-2 hours)
Finalize Figma file:
- Rename all components: `[Type]/[Variant]/[State]`
- Add section dividers and labels
- Create color/typography reference visuals
- Organize into 8-9 clear sections

**Priority:** MEDIUM - Prepares for Dev Mode handoff

### Layer 4: Accessibility & QA (1 hour)
Verify production quality:
- Check all contrast ratios ≥4.5:1
- Verify focus states consistent
- Document keyboard navigation
- Update accessibility checklist

**Priority:** HIGH - Required for Phase 08 handoff

### Layer 5: Export & Documentation (1 hour)
Finalize deliverables:
- Export SVG (clean, portfolio-ready)
- Export PNG at 2x scale
- Update component inventory
- Create interaction specifications

**Priority:** MEDIUM - Needed for portfolio

---

## Components: Completion Checklist

### Buttons (Priority: P1)
- [ ] Primary/Default - ✅ Exists
- [ ] Primary/Hover - ✅ Exists
- [ ] Primary/Active - ✅ Exists
- [ ] Primary/Disabled - ✅ Exists
- [ ] Primary/Focus - ❌ Need to add
- [ ] Secondary/Default - ✅ Exists
- [ ] Secondary/Hover - ❌ Need to create
- [ ] Secondary/Active - ❌ Need to create
- [ ] Secondary/Disabled - ❌ Need to create
- [ ] Icon/Heart - ❌ Create 3 states
- [ ] Icon/Cart - ❌ Create 3 states
- [ ] Icon/Search - ❌ Create 3 states

**Status:** 4/12 states complete (33%)  
**Effort:** 1-1.5 hours

### Form Elements (Priority: P1)
- [ ] Input/Text/Default - ✅ Exists
- [ ] Input/Text/Focused - ❌ Need to add
- [ ] Input/Text/Filled - ❌ Need to add
- [ ] Input/Text/Error - ❌ Need to add
- [ ] Input/Text/Disabled - ❌ Need to add
- [ ] Checkbox/Unchecked - ❌ Create
- [ ] Checkbox/Checked - ❌ Create
- [ ] Checkbox/Disabled - ❌ Create
- [ ] RadioButton/Unselected - ❌ Create
- [ ] RadioButton/Selected - ❌ Create
- [ ] RadioButton/Disabled - ❌ Create

**Status:** 1/11 states complete (9%)  
**Effort:** 1.5-2 hours

### Product Cards (Priority: P1)
- [ ] Card/Product/Desktop/Default - ✅ Exists
- [ ] Card/Product/Desktop/Hover - ❌ Need to add
- [ ] Card/Product/Mobile - ❌ Create
- [ ] Card/Product/Mobile/Hover - ❌ Create

**Status:** 1/4 complete (25%)  
**Effort:** 45 minutes to 1 hour

### Badges & Status (Priority: P2)
- [ ] Badge/New - ❌ Create
- [ ] Badge/Sale - ❌ Create
- [ ] Badge/Featured - ❌ Create
- [ ] Badge/Limited - ❌ Create

**Status:** 0/4 complete (0%)  
**Effort:** 30-45 minutes

### Alerts (Priority: P1)
- [ ] Alert/Success - ❌ Create
- [ ] Alert/Error - ❌ Create
- [ ] Alert/Info - ❌ Create

**Status:** 0/3 complete (0%)  
**Effort:** 45 minutes to 1 hour

### Navigation (Priority: P2)
- [ ] Tabs/Tab Group - ❌ Create (3 tab states)
- [ ] Breadcrumbs - ❌ Create
- [ ] Pagination - ❌ Create

**Status:** 0/3 complete (0%)  
**Effort:** 1-1.5 hours (lower priority if needed for MVP)

### Loading States (Priority: P3)
- [ ] Spinner/Loading - ❌ Create
- [ ] ProgressBar - ❌ Create
- [ ] SkeletonLoader/Card - ❌ Create

**Status:** 0/3 complete (0%)  
**Effort:** 45 minutes (can defer if needed)

---

## Critical Observations & Action Items

### 🟡 Missing Focus States (Accessibility Issue)
**Current State:** No visible focus indicators in any component  
**Required:** 2px solid #8B6F47 border on all interactive elements  
**Action:** Add focus state to buttons, inputs, cards, tabs  
**Effort:** 1-1.5 hours  
**Deadline:** Before Phase 07 testing

### 🟡 Icons Not Defined
**Current State:** Rounded rectangles used as placeholders  
**Options:**
1. Create simple line icons (24×24px, 1.5px stroke)
2. Specify external icon set (Feather, Material, etc.)
3. Use generic symbol placeholders (document in specs)

**Recommendation:** Create simple line icons (15 minutes per icon × 6-7 icons = 1.5-2 hours)

**Core Icons Needed:**
- Search (magnifying glass)
- Shopping Cart (bag outline)
- User/Account (person circle)
- Heart/Wishlist (heart outline)
- Close/X (x symbol)
- Menu/Hamburger (3 lines)

### 🟡 Responsive Behavior Not Visual
**Current State:** Only desktop (1440px) sizes shown  
**Issue:** Phase 06 needs to show mobile behavior  
**Solution:** Document responsive specs (don't duplicate all components)
  - Create reference section: "Mobile Behavior"
  - Show card example at 180×260px
  - Document which elements resize vs reflow
  - List touch target minimums (44×44px)

**Effort:** 30 minutes documentation

### ⚠️ Component Naming Not Standardized
**Current State:** Inconsistent names (e.g., "Button/Primary" vs "Button/Primary Button")  
**Fix:** Standardize all names to: `[Type]/[Variant]/[State]`  
**Effort:** 30 minutes audit + rename

---

## Figma Implementation Guide

### How to Add States to Existing Button

**Example: Add Focus state to Primary Button**

1. **Select** existing "Button/Primary" component (hover state)
2. **Duplicate** it (Cmd+D on Mac)
3. **Modify** the duplicate:
   - Keep background color #8B6F47 (default)
   - Add stroke: 2px solid #2C1810
   - Move 12px to the right (spacing)
4. **Rename** the frame: "Button/Primary/Focus"
5. **Add label** below: "Focus" (12px gray text)

### How to Create New Badge Component

1. **Create rectangle** 80×28px, border-radius 14px
2. **Set background** to badge color (e.g., #C65D47 for NEW)
3. **Add text** "NEW" (Inter 12px 700 weight, #FDFBF7)
4. **Center** text horizontally and vertically
5. **Group** rectangle + text (Cmd+G)
6. **Rename** "Badge/New"
7. **Duplicate** 3 times for SALE, FEATURED, LIMITED with different colors

### How to Export Components

1. **Select** main frame "🔧 Component Library - Production Ready"
2. **File menu** → Export → SVG
3. **Save as:** `component_library_production_ready.svg`
4. **Location:** `05_Design/component_library/_svg_production/`
5. Repeat for PNG at 2x scale

---

## Session Breakdown

### Session 1: Button & Input States (2.5 hours)
- [ ] Add Primary Button Focus state
- [ ] Create Secondary Button Hover, Active, Disabled states
- [ ] Add Input Focus, Filled, Error, Disabled states
- [ ] Add labels for all states
- Result: 11 new component states added

### Session 2: Icons & Cards (1.5 hours)
- [ ] Create 6-7 core icons (line style, 24×24px)
- [ ] Add Product Card Hover state
- [ ] Create Mobile Product Card variants
- Result: Icons complete, card variations ready

### Session 3: Badges & Alerts (1.5 hours)
- [ ] Create 4 Badge components
- [ ] Create 3 Alert types (Success, Error, Info)
- [ ] Add labels and spacing
- Result: All badge/alert variants complete

### Session 4: Forms & Navigation (1.5 hours)
- [ ] Create Checkbox variants (3 states)
- [ ] Create RadioButton variants (3 states)
- [ ] Create Tab component with active state
- [ ] Create Breadcrumbs
- Result: All form controls complete

### Session 5: Polish & Organization (1-2 hours)
- [ ] Add section dividers
- [ ] Standardize all component names
- [ ] Add color/typography reference visuals
- [ ] Verify spacing consistency
- Result: Professional appearance, Dev-Mode ready

### Session 6: QA & Export (1 hour)
- [ ] Accessibility audit (contrast, focus, keyboard nav)
- [ ] Final visual review
- [ ] Export SVG and PNG
- [ ] Update documentation
- Result: Production-ready deliverable

---

## Success Criteria

✅ **Phase 5C Complete When:**

- [ ] 40+ components visible in single page
- [ ] Each interactive component has ≥3 states
- [ ] All focus states visible (2px border)
- [ ] All icons replaced with actual icons
- [ ] Color palette reference visual at top
- [ ] Typography scale examples shown
- [ ] Clear section organization
- [ ] Consistent naming convention
- [ ] Accessibility verified (100% WCAG 2.1 AA)
- [ ] SVG/PNG exports clean and ready
- [ ] Documentation complete and accurate

---

## Alignment with Project Template

**From PROJECT_README_TEMPLATE.md - Phase 05 Exit Criteria:**

- [ ] Lo-fi wireframes approved ✅
- [ ] Style guide finalized and documented ✅
- [ ] Hi-fi mockups complete (separate phase)
- [ ] Component library built with documentation 🔄 IN PROGRESS
- [ ] Accessibility review passed ⚠️ NEEDS VERIFICATION
- [ ] Consistent design system applied ✅

**Phase 05 Gates to Phase 06:**
- All exit criteria must be met
- Component library must be production-ready
- Design system must support interactive prototyping

---

## Figma Organization Best Practices

### Before Starting
1. ✅ Lock foundation elements (colors, typography, grid)
2. ✅ Use component assets panel for organization
3. ✅ Create team library if working with others
4. ✅ Document naming convention prominently

### During Implementation
1. ✅ Work layer-by-layer (all buttons, then all forms, etc.)
2. ✅ Test each state combination (desktop, tablet, mobile)
3. ✅ Verify accessibility as you add components
4. ✅ Keep file organized (sections, groups, clear naming)

### Before Export
1. ✅ Flatten any unnecessary groups
2. ✅ Remove test/scratch elements
3. ✅ Verify all colors match specs
4. ✅ Check typography sizes and weights
5. ✅ Document all design decisions

---

## Questions to Clarify Before Starting

1. **Icon Style:** Should icons be line style (1.5px stroke) or filled? Simple or detailed?
2. **Modals:** Required for MVP or can be deferred to Phase 06?
3. **Dark Mode:** Should component library show light mode only?
4. **Responsive Variants:** Show mobile sizes or document behavior in specs?
5. **Animations:** Should transition timing be shown visually or documented only?

---

## Notes for Developer Handoff (Phase 08)

This component library will support developer implementation. Document:
- ✅ All component names and variants
- ✅ All state transitions and triggers
- ✅ Responsive behavior specifications
- ✅ Accessibility requirements per component
- ✅ Interactive specifications (hover timing, transitions)
- ✅ Icon set and sizing grid
- ✅ Design tokens (colors, spacing, typography)

---

## Estimated Total Time Commitment

| Layer | Time | Sessions |
|-------|------|----------|
| Layer 1: States | 2-3 hrs | 2 sessions |
| Layer 2: Components | 2 hrs | 1 session |
| Layer 3: Organization | 1-2 hrs | 1 session |
| Layer 4: QA | 1 hr | 1 session |
| Layer 5: Export | 1 hr | 1 session |
| **TOTAL** | **7-9 hrs** | **5-6 sessions** |

**Recommended Pace:** 2-2.5 hours per session, 3-4 sessions per week

---

## Next Immediate Steps

1. ✅ Review this roadmap
2. ✅ Clarify 5 questions above
3. ✅ Begin Layer 1, Session 1: Add focus states
4. ✅ Schedule remaining sessions

**Start Time:** Recommended within next 1-2 days to complete by end of week

---

*Roadmap Version: 1.0*  
*Last Updated: December 19, 2025*  
*Ready for Implementation*