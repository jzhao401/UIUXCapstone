# [Project Name] UI/UX Design Project - Enhanced Process Template
## [Project Type] - Course [X]

**SEE COMPLETE VERSION:** `PROJECT_README_TEMPLATE_V2.md` for full process flow, artifact dependencies, and detailed workflows.

This file contains the essential template. For the complete enhanced version with:
- Visual process flow diagram
- Complete artifact dependency matrix (which artifacts depend on which)
- Detailed phase-by-phase workflows
- Iteration loop decision framework
- Critical dependency chains

**Please refer to `PROJECT_README_TEMPLATE_V2.md`**

---

**Version:** 2.0 (Enhanced with Process Flow & Dependencies)  
**Client:** [Client Name & Title]  
**Project Type:** [Responsive Web | Mobile App | Desktop Application]  
**Start Date:** [Month Year]  
**Status:** 🔵 Phase [XX] - [Phase Name]

---

## Quick Process Reference

```
Brief → Discovery → Research → Define → Ideate → Design → Prototype → Test → Iterate → Handoff
         ↓           ↓           ↓         ↓        ↓          ↓         ↓       ↓
      Questions    Users      Problems  Structure Visuals  Interactive Validate Fix
                                                                              ↓
                                                                    Loop back as needed 🔄
```

### Key Process Insights

1. **Research before Solutions:** Cannot design until you understand users and problems
2. **Structure before Visuals:** Cannot design visuals until you know layout structure
3. **Validation drives Iteration:** Testing always reveals issues - plan to loop back
4. **Dependencies are Critical:** Each artifact depends on previous artifacts

---

## Complete Phase Overview

| Phase | Purpose | Key Outputs | Time | Critical Dependencies |
|-------|---------|-------------|------|---------------------|
| 01 Discovery | Understand brief | Research questions, initial scope | 3-5h | Client brief |
| 02 Research | Gather user data | Interviews, competitive analysis | 15-25h | Phase 01 questions |
| 03 Define | Synthesize insights | Personas, journeys, problems | 12-18h | Phase 02 data |
| 04 Ideate | Structure solutions | IA, flows, features | 15-25h | Phase 03 problems |
| 05 Design | Create visuals | Wireframes, style guide, mockups | 40-60h | Phase 04 structure |
| 06 Prototype | Build interactive | Clickable prototype | 8-15h | Phase 05 mockups |
| 07 Test | Validate design | Usability tests, heuristic eval | 20-35h | Phase 06 prototype |
| 08 Iterate | Fix issues | Refined designs | 15-30h | Phase 07 findings |
| 09 Handoff | Package for dev | Specs, assets, docs | 10-20h | Phase 08 final |

**Total:** 138-233 hours

---

## Phase 05 Design: Critical Sub-Phases

⚠️ **IMPORTANT:** Phase 05 has 4 sub-phases that must happen in this order:

### 5A: Structural Foundation (BEFORE Wireframes)
- Grid system (12-col desktop, 4-col mobile)
- Spacing system (8px base unit)
- Component sizing (44px touch targets)
- **Time:** 1-2 hours

### 5B: Lo-Fi Wireframes (Apply Structure)
- Grayscale layouts using grid/spacing
- All screens, all breakpoints
- **Time:** 10-15 hours
- **Depends on:** 5A (grid/spacing)

### 5C: Visual Design System (AFTER Wireframes)
- Moodboard, brand strategy
- Colors, typography, components, icons
- **Time:** 20-30 hours
- **Depends on:** 5B (to know what components exist)

### 5D: Hi-Fi Mockups (Apply Visuals)
- Add visual design to wireframes
- **Time:** 10-15 hours
- **Depends on:** 5B (structure) + 5C (visuals)

**Why This Order:**
- Need spacing to create consistent wireframes
- Need wireframes to know what components to design
- Need visual system to create mockups

---

## Artifact Dependency Quick Reference

### What Needs What?

**Personas need:**
- ✅ Research findings (interview data)

**Journey Maps need:**
- ✅ Personas (who we're mapping)
- ✅ Research findings (what actually happens)

**Problem Statements need:**
- ✅ Personas (who has problems)
- ✅ Journey maps (where problems occur)

**IA/Sitemap needs:**
- ✅ Personas (who's navigating)
- ✅ Journey maps (what tasks)
- ✅ Problem statements (what to solve)

**User Flows need:**
- ✅ IA (what pages exist)
- ✅ Journey maps (what tasks)
- ✅ Problem statements (what to solve)

**Wireframes need:**
- ✅ IA (what pages to design)
- ✅ User flows (what interactions)
- ✅ Features (what functionality)
- ✅ Grid/spacing system (structural rules)

**Visual Design System needs:**
- ⚠️ Wireframes (to know what components)
- ⚠️ Personas (for brand alignment)

**Hi-Fi Mockups need:**
- ✅ Wireframes (structure)
- ✅ Visual design system (aesthetics)

**Prototype needs:**
- ✅ Hi-Fi mockups (what to link)
- ✅ User flows (interaction sequences)

**Test Results need:**
- ✅ Prototype (what to test)

**Final Designs need:**
- ✅ Hi-Fi mockups (starting point)
- ✅ Test results (what to fix)

---

## Iteration Loop Guide

### When Tests Reveal Issues:

| Issue Type | Loop Back To | Fix What |
|------------|--------------|----------|
| Can't find content | Phase 04 | IA/Sitemap |
| Task flow confusing | Phase 04 | User Flows |
| Don't understand value | Phase 03 | Problem Statements |
| Wrong users | Phase 02 | Research, Personas |
| Visual off-brand | Phase 05 | Style Guide |
| Interactions clunky | Phase 06 | Prototype |
| Color contrast fails | Phase 05 | Color Palette |

---

## Quality Targets

### Pre-Launch (Phase 07 Testing):
- ✅ Task completion: >80%
- ✅ User satisfaction: >4/5
- ✅ Heuristic score: <1.0 (>90% compliance)
- ✅ Accessibility: 100% WCAG 2.1 AA

### Post-Launch (If Applicable):
- ✅ Conversion rate: [Define target]
- ✅ Task time: [Define target]
- ✅ Error rate: <5%

---

## Essential Deliverables Checklist

### Research & Strategy
- [ ] Brief analysis
- [ ] User research findings
- [ ] Competitive analysis
- [ ] Personas (2-3) with empathy maps
- [ ] Journey maps
- [ ] Problem statements
- [ ] Refined scope

### Structure & Planning
- [ ] Sitemap
- [ ] User flows
- [ ] Feature prioritization matrix
- [ ] Success metrics

### Design System
- [ ] Structural foundation (grid, spacing)
- [ ] Wireframe planning
- [ ] Lo-fi wireframes
- [ ] Moodboard
- [ ] Style guide (colors, typography, spacing, icons)
- [ ] Component library (with all states)

### Final Design
- [ ] Hi-fi mockups (all screens × breakpoints)
- [ ] Interactive prototype
- [ ] Design rationale document

### Validation
- [ ] Usability test results
- [ ] Heuristic evaluation
- [ ] Accessibility audit
- [ ] Issue prioritization
- [ ] Iteration documentation

### Handoff
- [ ] Design specifications
- [ ] Component specifications
- [ ] Exported assets
- [ ] Developer guide
- [ ] Handoff checklist

---

## Directory Structure

```
[ProjectName]/
├── README.md (project overview)
├── 01_Discovery/
│   └── brief_analysis/, research_questions.md
├── 02_Research/
│   └── competitive_analysis/, user_research/, empathy_maps/
├── 03_Define/
│   └── affinity_mapping/, personas/, journey_maps/, problem_statements/
├── 04_Ideate/
│   └── ia/, user_flows/, feature_prioritization/, sketches/
├── 05_Design/
│   ├── structural_foundation/
│   ├── wireframes/
│   ├── visual_direction/ (moodboard, brand strategy)
│   ├── style_guide/
│   ├── component_library/
│   └── hifi_mockups/
├── 06_Prototype/
├── 07_Test/
├── 08_Iterate/
└── 09_Handoff/
```

---

## Key Process Reminders

### 1. Research First
❌ Don't skip user research to start designing  
✅ Design decisions must be research-informed

### 2. Structure Before Visuals
❌ Don't start with colors and fonts  
✅ Define grid, spacing, and wireframes first

### 3. Test Early and Often
❌ Don't wait until end to test  
✅ Validate assumptions throughout

### 4. Iterate is Normal
❌ Don't expect perfect first try  
✅ Plan to loop back and fix issues

### 5. Document Everything
❌ Don't rely on memory  
✅ Document rationale for all decisions

---

## Common Mistakes to Avoid

1. **Skipping Research** → Designing for wrong users
2. **No Wireframes** → Inconsistent layouts, wasted time
3. **Visual Design First** → No structural foundation
4. **No Component Library** → Inconsistent design, redesigning same elements
5. **Skipping Testing** → Shipping broken experiences
6. **No Iteration Plan** → Not fixing critical issues
7. **Poor Documentation** → Developers can't build
8. **No Rationale** → Can't defend design decisions

---

## File Naming Conventions

```
[phase]_[type]_[description]_[version].[ext]

Examples:
- 02_research_competitive_analysis_v1.md
- 05_design_homepage_desktop_v3.svg
- 03_define_persona_sarah_chen.md
```

---

## Communication

### Stakeholder Information
**Designer:** [Your Name]  
**Client:** [Name & Role]  
**Instructor:** [If applicable]

### Review Cadence
- **Phase Reviews:** End of each phase
- **Design Critiques:** Weekly during Phase 05
- **Feedback Method:** Figma comments + decisions log

---

## Tools

### Design
- Figma (design, prototype, handoff)
- FigJam (research, brainstorming)

### Documentation
- Markdown (technical specs)
- SVG/PNG (visual exports)

### Testing
- [Usability testing platform]
- [Survey tool]

---

## For Complete Details

**See:** `PROJECT_README_TEMPLATE_V2.md` for:
- Complete process flow diagram
- Full artifact dependency matrix
- Detailed workflows per phase
- Extended quality standards
- Complete directory structure

---

*Template Version: 2.0*  
*Last Updated: December 18, 2025*  
*Created by: Jim Zhao*
