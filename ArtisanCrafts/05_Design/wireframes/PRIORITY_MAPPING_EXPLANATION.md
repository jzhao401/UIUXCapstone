# Priority Mapping: Feature Matrix → Wireframe Visual Priority
**Understanding the Relationship Between Feature Prioritization and UI Visual Hierarchy**

**Created By:** Jim Zhao  
**Date:** December 18, 2025  

---

## Overview

This document explains how features from the **Feature Prioritization Matrix** (which determines WHAT to build for MVP) translate into **Visual Priority rankings** in the Wireframe Planning tables (which determines WHERE and HOW PROMINENTLY to display those features).

**Key Distinction:**
- **Feature Prioritization Matrix** = **Development/Build Priority** (What goes in MVP vs. Phase 2?)
- **Wireframe Visual Priority** = **Screen Real Estate Priority** (What users see first on a page?)

These are **related but different** frameworks that work together.

---

## The Two Priority Systems Explained

### System 1: Feature Prioritization Matrix (Development Priority)

**Purpose:** Decide which features to build for MVP launch vs. defer to later phases

**Criteria:**
- **User Impact:** How important is this to solving user problems?
- **Effort to Build:** How much dev time/complexity does this require?

**Quadrants:**
1. **Quick Wins** (High Impact, Low Effort) → Build immediately for MVP
2. **Big Bets** (High Impact, High Effort) → Build strategically for MVP (40 of 62)
3. **Low Priority** (Low Impact, Low Effort) → Defer to Phase 2
4. **Avoid/Revisit** (Low Impact, High Effort) → Eliminate or redesign

**Output:** 85 features for MVP (45 Quick Wins + 40 Big Bets)

---

### System 2: Wireframe Visual Priority (Screen Layout Priority)

**Purpose:** Decide where features appear on the screen and how prominently

**Criteria:**
- **User's Mental Model:** What do users expect to see first?
- **Task Priority:** What do users need to complete their goal?
- **Information Hierarchy:** What information is critical for decision-making?
- **Conversion Optimization:** What drives users toward desired actions?

**Levels:**
- **HIGH:** Above the fold, largest size, most contrast, user sees first
- **MEDIUM:** Important but can be below fold, secondary visual weight
- **LOW:** Supporting information, footer links, tertiary content

**Output:** Layout blueprints showing component placement and size on each screen

---

## How They Work Together: The Relationship

### Rule 1: All MVP Features (Quick Wins + Big Bets) Must Appear in Wireframes
✅ If a feature is in the MVP scope (either Quick Win or Big Bet), it MUST be included in the wireframes  
✅ The wireframe planning tables show HOW to display each MVP feature

### Rule 2: Visual Priority ≠ Development Priority
A Quick Win feature (easy to build) might have LOW visual priority  
A Big Bet feature (hard to build) might have HIGH visual priority

**Why?** Because:
- Development priority = "Should we build this for MVP?"
- Visual priority = "Once built, where does it appear on screen?"

### Rule 3: User Goals Drive Visual Priority
Visual priority is determined by:
1. **What users need to see FIRST to trust/understand/act**
2. **What information is critical for completing their task**
3. **What drives conversion and reduces friction**

This is independent of how hard the feature is to build.

---

## Concrete Examples: Feature → Wireframe Mapping

### Example 1: Product Title and Price

**Feature Prioritization Matrix:**
- **Quadrant:** Quick Wins (High Impact, Low Effort)
- **Rationale:** Essential information, trivial implementation
- **MVP Status:** ✅ Included (Feature #9)

**Wireframe Visual Priority:**
- **Priority Level:** HIGH
- **Rationale:** Users need to immediately know what product they're viewing and if it fits their budget
- **Placement:** Above fold, in quick info bar (sticky on mobile)
- **Size/Prominence:** Large font for title (20-24px), bold price (18-20px)

**Why HIGH despite being a Quick Win?**
→ Because users need this information FIRST to make any purchase decision. It's critical to their mental model.

---

### Example 2: Newsletter Signup

**Feature Prioritization Matrix:**
- **Quadrant:** Quick Wins (High Impact, Low Effort)
- **Rationale:** Email list growth, simple form implementation
- **MVP Status:** ✅ Included (Feature #41)

**Wireframe Visual Priority:**
- **Priority Level:** LOW
- **Rationale:** Supporting marketing function, not critical for core purchase flow
- **Placement:** Footer, after all main content
- **Size/Prominence:** Standard input size (44px height), subtle CTA

**Why LOW despite being a Quick Win?**
→ Because users don't need this to complete their primary task (browsing/purchasing). It's valuable for the business but not part of the user's goal-driven flow.

---

### Example 3: Image Carousel with Zoom

**Feature Prioritization Matrix:**
- **Quadrant:** Big Bets (High Impact, High Effort)
- **Rationale:** Critical for product assessment, requires image gallery logic, zoom modal, swipe gestures
- **MVP Status:** ✅ Included (Feature #53)

**Wireframe Visual Priority:**
- **Priority Level:** HIGH
- **Rationale:** Visual quality assessment is the FIRST thing users do on product pages
- **Placement:** Top of product detail page, full-width on mobile, 60% width on desktop
- **Size/Prominence:** Largest element on page, interactive (swipe, tap to zoom)

**Why HIGH and also a Big Bet?**
→ Because users judge product quality visually FIRST, so it must be prominent (HIGH visual priority). It's also complex to build (zoom, carousel, responsive), making it a Big Bet in development terms.

---

### Example 4: Return Policy Link

**Feature Prioritization Matrix:**
- **Quadrant:** Quick Wins (High Impact, Low Effort)
- **Rationale:** Builds trust/confidence, simple hyperlink implementation
- **MVP Status:** ✅ Included (Feature #20)

**Wireframe Visual Priority:**
- **Priority Level:** LOW
- **Rationale:** Important for confidence but not something users need to see immediately; they'll look for it when needed
- **Placement:** Below product details, small link in footer area of product page
- **Size/Prominence:** Standard link size (14-16px), subtle styling

**Why LOW despite being High Impact (Quick Win)?**
→ Because while it's important for trust, users don't need to see it FIRST. They expect to find policy links in standard locations (footer, below product info). Making it HIGH priority would waste valuable above-fold space.

---

### Example 5: Shipping Calculator (in Cart)

**Feature Prioritization Matrix:**
- **Quadrant:** Big Bets (High Impact, High Effort)
- **Rationale:** Prevents surprise costs (critical pain point), requires ZIP API integration, tax calculation
- **MVP Status:** ✅ Included (Feature #80)

**Wireframe Visual Priority:**
- **Priority Level:** HIGH
- **Rationale:** Users need to know total cost INCLUDING shipping before committing to checkout
- **Placement:** Prominent section in cart page, above order total, full-width input on mobile
- **Size/Prominence:** Clear label, large input field (44px height), bold estimated cost display

**Why HIGH visual priority AND Big Bet development?**
→ Because surprise shipping costs cause immediate cart abandonment (user research finding), so this must be visually prominent and early in the flow (HIGH visual priority). It's also technically complex with API integration, making it a Big Bet to build.

---

## Pattern Recognition: When Quick Wins Get Different Visual Priorities

### Quick Wins with HIGH Visual Priority
These are essential, easy-to-build features that users need immediately:

| Feature | Why HIGH Visual Priority | Why Quick Win |
|---------|-------------------------|---------------|
| Product title and price | Users need to identify product and assess affordability first | Simple text display, no logic |
| Maker snippet card | Emotional connection is core differentiator, must be prominent | Reusable card component, simple layout |
| Verified maker badge | Trust signal must be visible immediately | Icon/badge component, trivial |
| Add to Cart button | Primary conversion action, must be obvious | Standard button, CSS sticky |
| Trust signals bar (homepage) | Establishes credibility from entry | Static content banner, no logic |

**Pattern:** These are fundamentally important to the user's mental model or task completion, but technically simple to implement.

---

### Quick Wins with MEDIUM Visual Priority
These are valuable features that users need, but not as the first thing they see:

| Feature | Why MEDIUM Visual Priority | Why Quick Win |
|---------|---------------------------|---------------|
| Values badges (Sustainable, etc.) | Supporting trust signals, but not primary decision factor | Icon badges, static display |
| Average rating display | Important for trust but not the first thing users assess | Star rating component, standard |
| Review count | Provides social proof context but not immediate need | Numeric display, simple |
| "How It Works" section | Educational, reduces uncertainty, but secondary to browsing | Static content section, 3-step explainer |

**Pattern:** These enhance the experience and build trust, but users can complete tasks without seeing them immediately. They're valuable but can be mid-page or below fold.

---

### Quick Wins with LOW Visual Priority
These are necessary features that users expect to find but don't need to see prominently:

| Feature | Why LOW Visual Priority | Why Quick Win |
|---------|------------------------|---------------|
| Newsletter signup | Marketing function, not part of core user goal | Email input + button, simple form |
| Return policy link | Important for confidence but expected in footer/fine print | Hyperlink, no functionality |
| FAQ page | Support content, users seek out when needed | Static content page, accordion UI |
| Privacy policy | Legal requirement, users don't actively look for it unless concerned | Static legal content page |
| Contact Us page | Support channel, accessed only when help is needed | Contact form, basic email submission |

**Pattern:** These are "hygiene factors" - expected to exist but not primary to the user's task. They're easy to build and belong in standard locations (footer, support section).

---

## Pattern Recognition: When Big Bets Get Different Visual Priorities

### Big Bets with HIGH Visual Priority
These are complex features that are also critical to the user's immediate needs:

| Feature | Why HIGH Visual Priority | Why Big Bet |
|---------|-------------------------|------------|
| Image carousel with zoom | First thing users do is assess product visually | Multi-image gallery, swipe gestures, zoom modal, responsive |
| Comprehensive specifications | Users need complete info to make informed decisions (key pain point) | Structured data display, 5-6 spec types, accordion logic |
| Customer reviews with photos | Social proof is critical for trust, photos prioritized | User-generated content, moderation, photo gallery, filtering |
| Shipping calculator (product page) | Users need delivery estimates before adding to cart | ZIP code API integration, calculation logic |
| Apple Pay button | One-tap checkout is primary mobile friction reducer | Stripe Apple Pay API integration, payment flow |
| Process photos/video (maker profile) | Validates authenticity, core differentiator | Video hosting integration, photo gallery with captions |

**Pattern:** These are both technically complex AND critical to solving user pain points or completing tasks. They require prominent placement and significant development effort.

---

### Big Bets with MEDIUM Visual Priority
These are complex features that are important but not the first thing users need:

| Feature | Why MEDIUM Visual Priority | Why Big Bet |
|---------|---------------------------|------------|
| Search bar with filters | Discovery tool, but not needed if browsing from homepage | Search functionality with database queries, filter state management |
| Review sorting (Most Recent/Helpful) | Enhances review browsing but not blocking | Sorting algorithms, multiple criteria |
| "More from This Maker" section | Cross-sell opportunity, but secondary to current product | Dynamic query filtered by maker ID |
| Order review (checkout) | Final confidence check but comes after other info | Complex state management, editable sections |

**Pattern:** These features add significant value but come into play AFTER users have engaged with primary content. They're complex to build but can be mid-page or secondary screens.

---

### Big Bets with LOW Visual Priority
These are complex features that provide backend functionality or tertiary support:

| Feature | Why LOW Visual Priority | Why Big Bet |
|---------|------------------------|------------|
| Real-time validation (forms) | Happens in the background as users type | Frontend + backend validation logic |
| Autofill support | Users don't see it working, it just makes forms easier | Browser autofill attributes, proper field naming |
| Order tracking link | Accessed post-purchase, not part of shopping flow | Integration with shipping carrier APIs |

**Pattern:** These are technically complex but invisible or tertiary to the user's primary task. They improve the experience but don't need visual prominence.

---

## Decision Framework: Assigning Visual Priority

When determining visual priority for an MVP feature in wireframes, ask these questions:

### Question 1: Is this information critical for the user's IMMEDIATE task?
- **YES → HIGH priority**
  - Example: Product title/price on PDP (user needs to know what they're buying)
  - Example: Add to Cart button (primary conversion action)
- **NO → Continue to Question 2**

### Question 2: Does this feature directly solve a top pain point from user research?
- **YES → HIGH priority**
  - Example: Shipping calculator (solves "surprise costs" pain point)
  - Example: Maker snippet card (solves "emotional connection" need)
- **NO → Continue to Question 3**

### Question 3: Is this feature part of the core task flow or a supporting function?
- **CORE TASK → MEDIUM priority**
  - Example: Customer reviews (important for trust but comes after visual assessment)
  - Example: Specifications accordion (needed for informed decisions but not first thing)
- **SUPPORTING → LOW priority**
  - Example: Newsletter signup (marketing, not part of purchase flow)
  - Example: Footer links (expected but not actively sought)

### Question 4: What do user mental models expect to see first?
- **Users expect this FIRST → HIGH priority**
  - Example: Homepage hero with maker spotlight (sets tone, builds immediate connection)
  - Example: Image gallery on product page (visual assessment is first action)
- **Users will look for this later → MEDIUM or LOW priority**
  - Example: FAQ (sought out only when questions arise)
  - Example: Contact form (accessed only when help needed)

---

## Practical Application: Homepage Example

Let's walk through the Homepage wireframe planning table to show how this works:

### Homepage Components with Priority Mapping

| Component | Feature Matrix Status | Visual Priority | Why? |
|-----------|----------------------|-----------------|------|
| **Hero: Maker Spotlight** | Quick Win (Feature #46, became Big Bet due to dynamic carousel) | HIGH | First thing users see; establishes brand differentiation and emotional connection immediately |
| **Trust Signals Bar** | Quick Win (Feature #6) | HIGH | Addresses "fake handmade" skepticism immediately; must be above fold |
| **Browse by Maker CTA** | Quick Win (Feature #1) | HIGH | Core differentiator from Etsy; primary discovery path |
| **Gift Guide Tiles** | Quick Win (Feature #3) | HIGH | Olivia's primary use case (gift shopping); high conversion value |
| **Featured Products Grid** | Quick Win (Feature #7) | MEDIUM | Important for browsing but comes after primary CTAs; users scroll to this |
| **How It Works** | Quick Win (Feature #42) | MEDIUM | Educational content reduces uncertainty but not blocking; mid-page acceptable |
| **Newsletter Signup** | Quick Win (Feature #41) | LOW | Marketing function; not part of core user goal; footer placement standard |
| **Footer Links** | Quick Win (Features #37-40, #44-45) | LOW | Expected to exist but not actively sought; standard footer location |

**Pattern Observed:**
- **Quick Wins span all three visual priorities** (HIGH, MEDIUM, LOW)
- Visual priority is determined by **user task priority**, not development ease
- Features solving top pain points get HIGH priority regardless of build complexity
- Supporting/marketing features get LOW priority even if easy to build

---

## Common Misconceptions Clarified

### Misconception 1: "Quick Wins should all be HIGH visual priority"
**FALSE.** Quick Wins means easy to build, not necessarily important to show first.

**Example:** Newsletter signup is a Quick Win (easy form) but LOW visual priority (footer placement) because it's not part of the user's primary task.

---

### Misconception 2: "Big Bets should all be HIGH visual priority"
**FALSE.** Big Bets means complex to build, which may or may not require prominent display.

**Example:** Real-time form validation is a Big Bet (complex logic) but LOW visual priority (background functionality) because users don't need to see the validation logic, just the result.

---

### Misconception 3: "Visual priority determines build order"
**FALSE.** Build order is determined by feature prioritization matrix (Quick Wins → Big Bets → Low Priority).

**Example:** You might build newsletter signup (Quick Win, LOW visual priority) before building image carousel zoom (Big Bet, HIGH visual priority) because Quick Wins are faster wins even if they end up in the footer.

---

### Misconception 4: "All features on one screen should have the same visual priority"
**FALSE.** Each screen has a hierarchy of priorities to guide the user's eye and task flow.

**Example:** Product Detail Page has HIGH priority (image gallery, maker card), MEDIUM priority (reviews, specs), and LOW priority (footer links, related products at bottom).

---

## Summary: The Two Systems Working Together

### Feature Prioritization Matrix (WHAT to build)
```
Development Priority = User Impact × Effort to Build

Quick Wins (High Impact, Low Effort) → Build first for MVP
Big Bets (High Impact, High Effort) → Build strategically for MVP
Low Priority (Low Impact, Low Effort) → Defer to Phase 2
Avoid/Revisit (Low Impact, High Effort) → Eliminate
```

### Wireframe Visual Priority (WHERE to show it)
```
Visual Priority = User Task Urgency × Information Criticality

HIGH = Above fold, large size, first seen, drives primary task
MEDIUM = Important but can be below fold, secondary visual weight
LOW = Supporting info, footer, accessed only when needed
```

### The Integration
1. **Feature Matrix determines MVP scope** (85 features: 45 Quick Wins + 40 Big Bets)
2. **All 85 MVP features MUST appear in wireframes**
3. **Wireframe visual priority determines WHERE and HOW PROMINENTLY each feature appears**
4. **Visual priority is driven by user goals, not development complexity**

### Key Insight
A **Quick Win** feature (easy to build) might have **LOW visual priority** (footer placement) if it's not critical to the user's immediate task.

A **Big Bet** feature (hard to build) might have **HIGH visual priority** (hero section) if it's critical for solving a top user pain point.

**Both are in the MVP. Both will be built. But they appear differently on screen based on user needs.**

---

## Visual Summary: The Mapping

```
FEATURE PRIORITIZATION MATRIX          WIREFRAME VISUAL PRIORITY
(What to build for MVP)               (Where to show on screen)

┌─────────────────────────┐           ┌──────────────────────────┐
│   QUICK WINS            │────┐      │   HIGH PRIORITY          │
│   (45 features)         │    │      │   - Above fold           │
│   Easy + Important      │    │      │   - Large size           │
│                         │    │      │   - User sees first      │
└─────────────────────────┘    │      └──────────────────────────┘
                               │               ▲
┌─────────────────────────┐    │               │
│   BIG BETS              │────┼───────────────┤
│   (40 of 62 for MVP)    │    │               │
│   Hard + Important      │    │               │
│                         │    │      ┌──────────────────────────┐
└─────────────────────────┘    │      │   MEDIUM PRIORITY        │
                               ├─────▶│   - Below fold OK        │
                               │      │   - Secondary weight     │
                               │      │   - Scroll to see        │
                               │      └──────────────────────────┘
                               │               │
                               │               │
                               │      ┌──────────────────────────┐
                               └─────▶│   LOW PRIORITY           │
                                      │   - Footer               │
                                      │   - Tertiary content     │
                                      │   - Accessed when needed │
                                      └──────────────────────────┘

All 85 MVP features (Quick Wins + Big Bets) appear in wireframes,
but distributed across HIGH/MEDIUM/LOW visual priority based on
user task importance, not development complexity.
```

---

## Takeaway for Wireframe Creation

When creating wireframes:

1. ✅ **Include all 85 MVP features** from the prioritization matrix
2. ✅ **Assign visual priority based on user task urgency**, not build complexity
3. ✅ **Use the wireframe planning tables** to understand where each feature belongs
4. ✅ **Validate against user goals**: Does the visual hierarchy match what users need to see first?
5. ✅ **Remember**: Quick Wins can be LOW visual priority; Big Bets can be HIGH visual priority

The result: Wireframes that include all MVP features but organize them according to how users think and what they need to accomplish their goals.

---

## Related Documents

- **Feature Prioritization Matrix:** [feature_prioritization_matrix.md](../../04_Ideate/feature_prioritization/feature_prioritization_matrix.md)
- **Wireframe Planning Document:** [Wireframe_Planning_Document.md](./Wireframe_Planning_Document.md)
- **Success Metrics:** [success_metrics.md](../../04_Ideate/feature_prioritization/success_metrics.md)

---

**Status:** ✅ Complete - Explanation Document  
**Created:** December 18, 2025  
**Version:** 1.0
