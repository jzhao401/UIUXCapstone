# [Project Name] UI/UX Design Project - Enhanced Process Template
## [Project Type] - Course [X]

**Version:** 2.0 (Enhanced with Process Flow & Artifact Dependencies)  
**Client:** [Client Name & Title]  
**Project Type:** [Responsive Web | Mobile App | Desktop Application]  
**Start Date:** [Month Year]  
**Status:** 🔵 Phase [XX] - [Phase Name]

---

## Table of Contents

1. [Quick Navigation](#quick-navigation)
2. [UX Process Overview](#ux-process-overview)
3. [Artifact Dependency Matrix](#artifact-dependency-matrix)
4. [Detailed Phase Workflow](#detailed-phase-workflow)
5. [Phase Gate Checklists](#phase-gate-checklists)
6. [Directory Structure](#directory-structure)
7. [Quality Standards](#quality-standards)

---

## Quick Navigation

| Phase | Status | Directory | Key Deliverables | Critical Dependencies |
|-------|--------|-----------|------------------|----------------------|
| 00 | ✅ Active | `00_Project_Management/` | Timeline, decisions log | Client brief |
| 01 | 🔵 In Progress | `01_Discovery/` | Brief analysis, scope draft | Phase 00 |
| 02 | ⚪ Not Started | `02_Research/` | User research, competitive analysis | Phase 01 questions |
| 03 | ⚪ Not Started | `03_Define/` | Personas, journey maps, problem statements | Phase 02 data |
| 04 | ⚪ Not Started | `04_Ideate/` | IA, user flows, feature prioritization | Phase 03 problems |
| 05 | ⚪ Not Started | `05_Design/` | Wireframes, style guide, hi-fi mockups | Phase 04 structure |
| 06 | ⚪ Not Started | `06_Prototype/` | Interactive prototype | Phase 05 mockups |
| 07 | ⚪ Not Started | `07_Test/` | Usability testing, heuristic eval | Phase 06 prototype |
| 08 | ⚪ Not Started | `08_Iterate/` | Issue fixes, refined designs | Phase 07 findings |
| 09 | ⚪ Not Started | `09_Handoff/` | Dev specs, assets | Phase 08 final designs |

**Legend:** ✅ Complete | 🔵 In Progress | 🟡 Review | ⚪ Not Started | 🔴 Blocked | 🔄 Iterating

---

## UX Process Overview

### Complete Process Flow Diagram

```
START: Project Kickoff / Client Brief
   ↓
┌─────────────────────────────────────────────────────┐
│ PHASE 01: DISCOVERY                                 │
│ Initial Scoping Draft from Brief                    │
│ • Analyze client brief                              │
│ • Generate research questions                       │
│ • Draft initial scope                               │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────────┐
│ PHASE 02: RESEARCH (Empathize & Gather Data)       │
│ • User interviews & surveys                         │
│ • Competitive analysis                              │
│ • Empathy mapping                                   │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────────┐
│ PHASE 03: DEFINE (Synthesis & Finalize Scope)      │
│ • Affinity mapping                                  │
│ • Persona construction                              │
│ • User journey mapping                              │
│ • Problem statements                                │
│ • Project scoping (refined)                         │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────────┐
│ PHASE 04: IDEATE (Structure Solutions)             │
│ • Card sorting → Info architecture                  │
│ • User flows                                        │
│ • Feature planning                                  │
│ • Concept sketches                                  │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────────┐
│ PHASE 05: DESIGN (Create Visuals & Systems)        │
│ Sub-Phase 5A: Structural Foundation                │
│   • Grid system                                     │
│   • Spacing system                                  │
│   • Component sizing standards                      │
│                                                     │
│ Sub-Phase 5B: Lo-Fi Wireframes                     │
│   • Grayscale layouts                               │
│   • Apply grid & spacing                            │
│                                                     │
│ Sub-Phase 5C: Visual Design System                 │
│   • Moodboard → Visual style/colors/imagery         │
│   • Typography → Fonts/sizes/hierarchies            │
│   • Components → Reusable UI elements               │
│   • Design system → Guidelines for consistency      │
│                                                     │
│ Sub-Phase 5D: Hi-Fi Mockups                        │
│   • Apply visual system to wireframes               │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────────┐
│ PHASE 06: PROTOTYPE (Build & Validate)             │
│ • Interactive clickable prototype                   │
│ • Animations & microinteractions                    │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────────┐
│ PHASE 07: TEST (User Validation)                   │
│ • Usability testing                                 │
│ • Tree testing (IA validation)                      │
│ • Heuristic evaluation                              │
│ • Accessibility audit                               │
└──────────────────┬──────────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────────┐
│ PHASE 08: ITERATE & PRIORITIZE (Refine)            │
│ • Issue priority ranking                            │
│ • Feature prioritization                            │
│ • Design refinement                                 │
└──────────────────┬──────────────────────────────────┘
                   │
                   ↓ Loop back as needed 🔄
                   ├─→ Phase 02 (if need more user data)
                   ├─→ Phase 03 (if problem framing wrong)
                   ├─→ Phase 04 (if structure doesn't work)
                   └─→ Phase 05 (if visual design issues)
                   │
                   ↓ (When iteration complete)
┌─────────────────────────────────────────────────────┐
│ PHASE 09: HANDOFF (Deliver)                        │
│ • Dev specs & assets                                │
│ • Documentation                                     │
│ • Final presentation                                │
└──────────────────┬──────────────────────────────────┘
                   ↓
                 END
```

---

## Artifact Dependency Matrix

### Understanding the Matrix

**How to Read:**
- **Rows** = Artifacts being created
- **Columns** = Required inputs for that artifact
- ✅ = Direct dependency (must have)
- ⚠️ = Indirect dependency (informs/influences)
- 🔄 = Bidirectional (iteration loop)

### Complete Dependency Matrix

| Artifact | Brief | Research | Personas | Journeys | Problems | IA | Flows | Features | Grid/Spacing | Wireframes | Visual System | Mockups | Prototype | Tests |
|----------|-------|----------|----------|----------|----------|----|----|----------|--------------|------------|---------------|---------|-----------|-------|
| **Brief Analysis** | ✅ | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **Research Questions** | ✅ | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **Initial Scope** | ✅ | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **Research Findings** | ⚠️ | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **Competitive Analysis** | ⚠️ | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **Empathy Maps** | ⚠️ | ✅ | - | - | - | - | - | - | - | - | - | - | - | - |
| **Affinity Mapping** | - | ✅ | - | - | - | - | - | - | - | - | - | - | - | - |
| **Personas** | ⚠️ | ✅ | - | - | - | - | - | - | - | - | - | - | - | 🔄 |
| **Journey Maps** | ⚠️ | ✅ | ✅ | - | - | - | - | - | - | - | - | - | - | 🔄 |
| **Problem Statements** | ⚠️ | ✅ | ✅ | ✅ | - | - | - | - | - | - | - | - | - | 🔄 |
| **Refined Scope** | ✅ | ✅ | ✅ | ✅ | ✅ | - | - | - | - | - | - | - | - | - |
| **Card Sorting** | - | ⚠️ | ✅ | - | - | - | - | - | - | - | - | - | - | - |
| **IA/Sitemap** | ⚠️ | ⚠️ | ✅ | ✅ | ✅ | - | - | - | - | - | - | - | - | 🔄 |
| **User Flows** | - | ⚠️ | ✅ | ✅ | ✅ | ✅ | - | - | - | - | - | - | - | 🔄 |
| **Feature List** | ⚠️ | ⚠️ | ✅ | ✅ | ✅ | ⚠️ | ✅ | - | - | - | - | - | - | 🔄 |
| **Success Metrics** | ⚠️ | ⚠️ | ✅ | - | ✅ | - | - | ✅ | - | - | - | - | - | - |
| **Concept Sketches** | - | - | ⚠️ | - | - | ✅ | ✅ | ✅ | - | - | - | - | - | - |
| **Grid/Spacing System** | - | - | - | - | - | ⚠️ | - | - | - | - | - | - | - | - |
| **Wireframe Planning** | - | - | ⚠️ | - | - | ✅ | ✅ | ✅ | - | - | - | - | - | - |
| **Lo-Fi Wireframes** | - | - | ⚠️ | - | - | ✅ | ✅ | ✅ | ✅ | - | - | - | - | 🔄 |
| **Moodboard** | - | - | ⚠️ | - | - | - | - | - | - | ⚠️ | - | - | - | - |
| **Brand Strategy** | ⚠️ | ⚠️ | ✅ | - | - | - | - | - | - | - | - | - | - | - |
| **Color Palette** | ⚠️ | - | ⚠️ | - | - | - | - | - | - | - | - | - | - | 🔄 |
| **Typography System** | - | - | ⚠️ | - | - | - | - | - | - | - | - | - | - | - |
| **Component Library** | - | - | - | - | - | - | - | ✅ | ⚠️ | ✅ | - | - | - | 🔄 |
| **Style Guide** | - | - | ⚠️ | - | - | - | - | - | ⚠️ | ⚠️ | - | - | - | 🔄 |
| **Hi-Fi Mockups** | - | - | - | - | - | - | - | ✅ | ⚠️ | ✅ | ✅ | - | - | 🔄 |
| **Prototype** | - | - | - | - | - | - | ✅ | - | - | - | - | ✅ | - | - |
| **Test Plan** | - | ⚠️ | ✅ | ✅ | ✅ | - | ✅ | - | - | - | - | - | ✅ | - |
| **Test Results** | - | - | - | - | - | - | - | - | - | - | - | - | ✅ | - |
| **Issue Prioritization** | - | - | - | - | - | - | - | - | - | - | - | - | - | ✅ |
| **Final Designs** | - | - | - | - | - | - | - | - | - | - | - | ✅ | - | ✅ |
| **Dev Specs** | - | - | - | - | - | - | - | - | ✅ | - | ✅ | ✅ | - | - |

---

### Critical Dependency Chains

#### **Chain 1: Research → Problem Definition**
```
Brief Analysis → Research Findings → Personas + Journeys + Problems → Refined Scope
```
**Why Critical:** Cannot define problems without understanding users. Scope must be research-informed.

---

#### **Chain 2: Problems → Structure**
```
Problems → Feature List + IA/Sitemap + User Flows → Wireframe Planning
```
**Why Critical:** Solutions must solve identified problems. Structure must support user tasks.

---

#### **Chain 3: Structure → Visual Design**
```
Wireframes + (Personas for brand) → Visual Design System → Hi-Fi Mockups
```
**Why Critical:** Visual design applies to structural foundation. Cannot design visuals without knowing layout.

---

#### **Chain 4: Design → Validation → Iteration**
```
Hi-Fi Mockups → Prototype → Test Results → 🔄 Loop back to fix
```
**Why Critical:** Testing validates design. Iteration fixes issues at appropriate level.

---

### Iteration Loop Decision Matrix

| Test Finding | Severity | Loop Back To | Artifacts to Revise |
|--------------|----------|--------------|---------------------|
| Users can't find content | High | Phase 04 | IA/Sitemap, User Flows |
| Task flow confusing | High | Phase 04 | User Flows, Wireframes |
| Users don't understand value | High | Phase 03 | Problem Statements, Messaging |
| Wrong target audience | Critical | Phase 02 | Research, Personas |
| Visual design off-brand | Medium | Phase 05 | Style Guide, Mockups |
| Interactions clunky | Medium | Phase 06 | Prototype, Interactions |
| Color contrast fails | Low | Phase 05 | Color Palette, Mockups |
| Component inconsistency | Low | Phase 05 | Component Library |

---

## Detailed Phase Workflow

### Phase 01: Discovery (3-5 hours)

**Purpose:** Analyze brief and create initial scope

**Inputs:**
- Client brief
- Business requirements

**Key Activities:**
1. Break down client brief
2. Identify assumptions vs. facts
3. Generate research questions
4. Draft initial scope (subject to refinement)

**Outputs:**
- Brief analysis document
- Research questions list
- Initial scope draft
- Discovery summary

**Exit Criteria:**
- [ ] Brief fully understood
- [ ] Research questions prioritized
- [ ] Initial scope documented
- [ ] Stakeholder alignment

---

### Phase 02: Research (15-25 hours)

**Purpose:** Understand users and market

**Inputs:**
- Research questions from Phase 01
- Initial scope

**Key Activities:**
1. **User Research**
   - Conduct 5-10 interviews
   - Deploy surveys (if applicable)
   - Create empathy maps

2. **Competitive Analysis**
   - Analyze 3-5 competitors
   - Screenshot key patterns
   - Document strengths/weaknesses

3. **Synthesis**
   - Synthesize findings
   - Identify patterns

**Outputs:**
- Interview transcripts
- Survey results
- Empathy maps
- Competitive analysis report
- Research synthesis

**Exit Criteria:**
- [ ] Minimum interviews complete
- [ ] Key insights identified
- [ ] User needs documented
- [ ] Research questions answered

---

### Phase 03: Define (12-18 hours)

**Purpose:** Synthesize research into actionable insights

**Inputs:**
- Research findings from Phase 02
- Empathy maps

**Key Activities:**
1. **Affinity Mapping**
   - Group insights into themes
   - Identify patterns

2. **Persona Development**
   - Create 2-3 personas
   - Ground in research data
   - Include empathy maps

3. **Journey Mapping**
   - Map current-state journeys
   - Identify pain points

4. **Problem Framing**
   - Write "How Might We" statements
   - Prioritize problems

5. **Scope Refinement**
   - Update scope based on findings

**Outputs:**
- Affinity mapping results
- 2-3 persona profiles + visuals
- Journey maps
- Problem statements
- Refined scope
- Insights summary

**Exit Criteria:**
- [ ] Personas research-backed
- [ ] Problems prioritized
- [ ] Scope refined and approved
- [ ] Design opportunities identified

---

### Phase 04: Ideate (15-25 hours)

**Purpose:** Define structure and features

**Inputs:**
- Personas, journey maps, problems from Phase 03
- Refined scope

**Key Activities:**
1. **Card Sorting** (optional)
   - Validate mental models
   - Inform IA

2. **Information Architecture**
   - Create sitemap
   - Document rationale

3. **User Flows**
   - Map primary task flows
   - Include edge cases

4. **Feature Planning**
   - Generate feature list
   - Prioritize (MoSCoW or 2×2 matrix)
   - Define MVP scope

5. **Success Metrics**
   - Define measurable targets

6. **Concept Sketches**
   - Rapid layout exploration

**Outputs:**
- Card sorting results (if done)
- Sitemap
- IA rationale
- User flow diagrams
- Feature list & prioritization
- Success metrics
- Concept sketches

**Exit Criteria:**
- [ ] IA validated
- [ ] Primary flows mapped
- [ ] MVP features defined
- [ ] Success metrics clear

---

### Phase 05: Design (40-60 hours)

**Purpose:** Create visual design and system

**CRITICAL:** This phase has 4 sub-phases that MUST happen in order

#### **Sub-Phase 5A: Structural Foundation (1-2 hours)**

**Purpose:** Define layout rules BEFORE wireframes

**Activities:**
- Define grid system (12-col desktop, 4-col mobile)
- Define spacing system (8px base unit)
- Set component sizing standards (44px touch targets)

**Output:**
- Structural foundation document

---

#### **Sub-Phase 5B: Lo-Fi Wireframes (10-15 hours)**

**Purpose:** Apply structure in grayscale

**Inputs:**
- Structural foundation
- IA, user flows, features from Phase 04

**Activities:**
1. Wireframe planning (components per screen)
2. Create grayscale layouts using grid/spacing
3. Ensure component consistency

**Outputs:**
- Wireframe planning document
- Lo-fi wireframes (all screens × breakpoints)
- Wireframe documentation

---

#### **Sub-Phase 5C: Visual Design System (20-30 hours)**

**Purpose:** Define visual language AFTER structure validated

**Inputs:**
- Wireframes (to know what components exist)
- Personas (for brand alignment)

**Activities:**
1. **Moodboard** - Visual inspiration
2. **Brand Strategy** - Personality and principles
3. **Color Palette** - With accessibility validation
4. **Typography** - Font families and scale
5. **Component Library** - Visual design + all states
6. **Iconography** - Icon library choice
7. **Effects** - Shadows, radius, opacity

**Outputs:**
- Moodboard + documentation
- Brand & visual strategy doc
- Style guide (comprehensive)
- Style guide (visual one-pager)
- Component library (Figma + docs)
- Component specifications
- Usage guidelines

---

#### **Sub-Phase 5D: Hi-Fi Mockups (10-15 hours)**

**Purpose:** Apply visual system to wireframes

**Inputs:**
- Wireframes (structure)
- Visual design system (aesthetics)

**Activities:**
- Apply colors, typography, components
- Design all interactive states
- Ensure visual consistency

**Outputs:**
- Hi-fi mockups (all screens × breakpoints)
- Mockup documentation
- Design rationale

**Exit Criteria:**
- [ ] All MVP features designed
- [ ] Visual consistency validated
- [ ] Accessibility passed (contrast)
- [ ] Design rationale documented

---

### Phase 06: Prototype (8-15 hours)

**Purpose:** Create testable interactive version

**Inputs:**
- Hi-fi mockups from Phase 05
- User flows from Phase 04

**Activities:**
1. Plan which flows to prototype
2. Link screens in Figma
3. Add animations and transitions
4. Include edge cases and error states

**Outputs:**
- Interactive prototype (Figma link)
- Prototype flow documentation
- Interaction specifications
- Animation documentation
- Prototype testing plan

**Exit Criteria:**
- [ ] Primary flows clickable end-to-end
- [ ] Realistic interactions (not placeholders)
- [ ] Edge cases included
- [ ] Ready for user testing

---

### Phase 07: Test (20-35 hours)

**Purpose:** Validate design with users and experts

**Inputs:**
- Interactive prototype from Phase 06

**Activities:**
1. **Usability Testing**
   - Recruit 5-8 participants
   - Conduct moderated sessions
   - Synthesize findings

2. **Tree Testing** (optional)
   - Validate IA findability

3. **Heuristic Evaluation**
   - Evaluate against Nielsen's 10
   - Calculate compliance score

4. **Accessibility Audit**
   - Test WCAG 2.1 AA compliance
   - Validate contrast, keyboard nav

**Outputs:**
- Usability test results
- Tree testing results (if done)
- Heuristic evaluation report
- Accessibility audit report
- QA summary

**Exit Criteria:**
- [ ] Usability testing complete
- [ ] Heuristic score calculated
- [ ] Accessibility audit passed
- [ ] All issues documented

**Quality Targets:**
- Task completion: >80%
- Satisfaction: >4/5
- Heuristic score: <1.0
- Accessibility: 100% WCAG 2.1 AA

---

### Phase 08: Iterate (15-30 hours)

**Purpose:** Prioritize and fix issues

**Inputs:**
- Test findings from Phase 07

**Activities:**
1. Prioritize issues (severity × frequency)
2. Update feature prioritization if needed
3. Plan iterations
4. Fix critical and high-priority issues
5. Validate fixes

**Outputs:**
- Issue priority ranking
- Updated feature prioritization
- Iteration plan
- Updated designs
- Iteration documentation

**Loop Triggers:**
- Critical usability → Phase 05
- IA problems → Phase 04
- Feature confusion → Phase 03
- Wrong users → Phase 02

**Exit Criteria:**
- [ ] Critical issues fixed
- [ ] Quality metrics met
- [ ] Stakeholder approval
- [ ] Ready for handoff

---

### Phase 09: Handoff (10-20 hours)

**Purpose:** Package for development

**Inputs:**
- Final designs from Phase 08
- Component library from Phase 05

**Activities:**
1. Document specifications
2. Export assets
3. Write developer guide
4. Conduct handoff meeting

**Outputs:**
- Design specifications
- Component specs
- Exported assets + manifest
- Developer handoff guide
- Implementation notes
- Design system docs
- Handoff checklist
- Final presentation

**Exit Criteria:**
- [ ] All specs documented
- [ ] Assets exported
- [ ] Dev team confirms complete
- [ ] Project retrospective done

---

## Phase Gate Checklists

[Each phase includes specific exit criteria to proceed - see detailed workflow above]

---

## Directory Structure

```
[ProjectName]/
├── README.md (this file with process overview)
├── 00_Project_Management/
├── 01_Discovery/
│   ├── brief_analysis/
│   ├── research_questions.md
│   └── initial_scope.md
├── 02_Research/
│   ├── competitive_analysis/
│   ├── user_research/
│   │   ├── interview_transcripts/
│   │   ├── survey_results/
│   │   └── empathy_maps/
│   └── research_synthesis.md
├── 03_Define/
│   ├── affinity_mapping/
│   ├── personas/
│   ├── journey_maps/
│   ├── problem_statements/
│   └── refined_scope.md
├── 04_Ideate/
│   ├── card_sorting/
│   ├── information_architecture/
│   ├── user_flows/
│   ├── feature_prioritization/
│   │   ├── feature_list.md
│   │   ├── prioritization_matrix.md
│   │   └── success_metrics.md
│   └── sketches/
├── 05_Design/
│   ├── structural_foundation/
│   ├── wireframes/
│   │   ├── wireframe_planning.md
│   │   └── lofi/
│   ├── visual_direction/
│   │   ├── moodboard.md
│   │   └── brand_visual_strategy.md
│   ├── style_guide/
│   │   ├── comprehensive.md
│   │   ├── color_palette.md
│   │   ├── typography_system.md
│   │   ├── spacing_grid.md
│   │   └── iconography.md
│   ├── component_library/
│   │   ├── inventory.md
│   │   ├── specs/ (per component)
│   │   └── usage_guidelines.md
│   └── hifi_mockups/
├── 06_Prototype/
│   ├── interactive/
│   └── animations/
├── 07_Test/
│   ├── usability_testing/
│   ├── heuristic_evaluation/
│   └── accessibility_audit/
├── 08_Iterate/
│   ├── issue_priority_ranking.md
│   ├── iteration_plan.md
│   └── final_designs/
└── 09_Handoff/
    ├── specs/
    ├── assets_export/
    └── documentation/
```

---

## Quality Standards

### Heuristic Evaluation (Nielsen's 10)

**Scoring:** 0-4 per heuristic (0=compliant, 4=catastrophic)  
**Target:** Average <1.0 (90%+ compliance)

1. Visibility of system status
2. Match system and real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency
8. Aesthetic and minimalist design
9. Help recognize/recover from errors
10. Help and documentation

### Accessibility (WCAG 2.1 AA)

**Target:** 100% compliance

- [ ] Color contrast: 4.5:1 (body), 3:1 (large text)
- [ ] Touch targets: 44×44px minimum
- [ ] Keyboard navigation: All interactions accessible
- [ ] Alt text: All images described
- [ ] Focus indicators: Visible focus states
- [ ] Semantic HTML: Proper heading hierarchy
- [ ] Color independence: Not color-alone information

---

*Template Version: 2.0 (Enhanced)*  
*Last Updated: December 18, 2025*  
*Created by: Jim Zhao*
