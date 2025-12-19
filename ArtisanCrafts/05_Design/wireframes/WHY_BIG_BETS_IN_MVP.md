# Why Big Bets Are in the MVP: Critical Task Flow Analysis
**Understanding the Strategic Inclusion of High-Effort Features**

**Created By:** Jim Zhao  
**Date:** December 18, 2025

---

## The Core Question

**"Why include Big Bets (high effort features) in MVP when we could just build Quick Wins (easy features)?"**

**Answer:** Because Big Bets are **HIGH IMPACT** features that solve critical user pain points and enable core task completion. Without them, the product cannot fulfill its value proposition, even if all the Quick Wins are built.

---

## Understanding "Big Bets" Definition

### What Makes a Feature a "Big Bet"?

A feature is classified as a Big Bet when it meets BOTH criteria:

1. **HIGH User Impact** - Addresses critical pain points from user research
2. **HIGH Development Effort** - Requires significant technical complexity (APIs, integrations, complex logic)

**Key Insight:** "Big Bet" does NOT mean "nice to have." It means "essential but expensive."

---

## The 2×2 Matrix Logic Explained

```
                    LOW EFFORT ←→ HIGH EFFORT
                    
    HIGH    │ QUICK WINS          │ BIG BETS
    IMPACT  │ (Easy + Important)  │ (Hard + Important)
            │ ✅ Build First      │ ✅ Build Strategically
    ────────┼─────────────────────┼─────────────────────
            │                     │
    LOW     │ LOW PRIORITY        │ AVOID/REVISIT
    IMPACT  │ (Easy + Optional)   │ (Hard + Optional)
            │ ⏸️ Defer to Phase 2 │ ❌ Don't Build
```

### MVP Decision Framework:

- **Quick Wins (High Impact + Low Effort)** → ✅ Build immediately (45 features)
- **Big Bets (High Impact + High Effort)** → ✅ Build strategically for MVP (40 of 62 features)
- **Low Priority (Low Impact + Low Effort)** → ⏸️ Defer to Phase 2 (34 features)
- **Avoid/Revisit (Low Impact + High Effort)** → ❌ Eliminate or redesign (35 features)

**The Rule:** If a feature is **HIGH IMPACT** (whether Quick Win or Big Bet), it must be in the MVP because it solves critical user problems. The difference is WHEN and HOW to build it, not WHETHER to build it.

---

## Why You Can't Skip Big Bets: The Product Won't Work

### Scenario: MVP with ONLY Quick Wins (No Big Bets)

Imagine we built only the 45 Quick Wins and skipped all Big Bets. Here's what would happen:

#### **Homepage (Without Big Bets):**
✅ Has trust signals bar (Quick Win)  
✅ Has gift guide tiles (Quick Win)  
✅ Has featured products grid (Quick Win)  
❌ **NO search bar** - Users can't search for specific products  
❌ **NO filters** - Can't filter by category, values, or price  
❌ **NO maker spotlight hero** - Missing primary emotional connection point  

**Result:** Users can only browse featured products. Can't find specific items. 🚫 **Breaks discovery task flow.**

---

#### **Product Detail Page (Without Big Bets):**
✅ Has product title and price (Quick Win)  
✅ Has maker snippet card (Quick Win)  
✅ Has Add to Cart button (Quick Win)  
❌ **NO image carousel** - Only 1 photo, can't see product from multiple angles  
❌ **NO image zoom** - Can't inspect details closely  
❌ **NO comprehensive specifications** - Missing dimensions, materials, care instructions  
❌ **NO customer reviews section** - No social proof or trust validation  
❌ **NO shipping calculator** - Surprise shipping costs at checkout  
❌ **NO Apple Pay** - Mobile checkout requires full form  

**Result:** Users can't make informed decisions. Missing critical information. Mobile checkout is clunky. 🚫 **Breaks informed purchase task flow.**

---

#### **Artisan Profile (Without Big Bets):**
✅ Has maker name/location (Quick Win)  
✅ Has first-person bio (Quick Win)  
✅ Has hero workspace image (Quick Win)  
❌ **NO process photos/video** - Can't validate handmade authenticity  
❌ **NO follow maker button** - Can't build relationship for repeat purchases  
❌ **NO Instagram feed integration** - Can't see ongoing maker content  
❌ **NO "Shop This Maker" grid** - Have to navigate elsewhere to buy  

**Result:** Users can read maker story but can't verify authenticity or easily purchase. 🚫 **Breaks emotional connection and trust verification task flows.**

---

#### **Cart/Checkout (Without Big Bets):**
✅ Has cart item thumbnails (Quick Win)  
✅ Has quantity adjustment (Quick Win)  
✅ Has order total (Quick Win)  
✅ Has guest checkout button (Quick Win)  
❌ **NO shipping calculator in cart** - Surprise costs only revealed at final step  
❌ **NO multi-step checkout form** - All fields on one long page (overwhelming on mobile)  
❌ **NO address autocomplete** - Manual typing, high error rate  
❌ **NO real-time validation** - Errors only after submit (frustrating)  
❌ **NO Stripe payment integration** - Can't actually process payments  
❌ **NO Apple Pay** - Mobile users forced to type card numbers  

**Result:** Users can add items to cart but checkout is so painful they abandon. 🚫 **Breaks conversion task flow.**

---

## The Critical Insight: High Impact = Must Have

### High Impact Features Solve Top Pain Points from Research

From Olivia Carter's interview and problem statements, the **top 4 pain points** are:

1. **Trust & Authenticity Verification** (20+ min verification time)
2. **Mobile Checkout Friction** (immediate cart abandonment)
3. **Missing Product Information** (can't make confident decisions)
4. **Lack of Emotional Connection to Makers** (why choose handmade over mass-produced)

**Most pain points require Big Bets to solve:**

| Pain Point | Quick Wins Alone Can't Solve | Big Bets Required |
|------------|------------------------------|-------------------|
| **Trust verification** | Verified badge helps (Quick Win) | Customer reviews with photos, process video, comprehensive specs (Big Bets) |
| **Mobile friction** | Guest checkout helps (Quick Win) | Apple Pay integration, multi-step wizard, autofill (Big Bets) |
| **Information gaps** | Basic specs help (Quick Win) | Shipping calculator, delivery estimate, comprehensive structured data (Big Bets) |
| **Emotional connection** | Maker snippet helps (Quick Win) | Process photos/video, Instagram feed, follow feature (Big Bets) |

**Pattern:** Quick Wins provide **baseline functionality**, but Big Bets provide the **differentiating value** that solves the problems deeply.

---

## How We Prioritized: 40 of 62 Big Bets

### Not ALL Big Bets Are Included - Strategic Selection

We didn't include all 62 Big Bets. We selected **40 critical Big Bets** for MVP and deferred **22 Big Bets** to Phase 2.

#### **Criteria for MVP Big Bets (40 included):**

1. **Blocks core task completion** - Can't browse, research, or purchase without this
2. **Solves top 4 pain points** - Directly addresses Olivia's critical needs
3. **Enables competitive differentiation** - Maker-first approach requires process video, follow feature
4. **Required for launch** - Payment processing, order confirmation are mandatory

#### **Criteria for Deferred Big Bets (22 excluded from MVP):**

1. **Enhances existing features** - Review sorting by "Most Helpful" improves reviews but reviews still work without it
2. **Convenience features** - Full account system (saved addresses, order history) nice but guest checkout sufficient for MVP
3. **Marketing features** - Promo code system valuable but not required for launch
4. **Complex moderation** - Maker response to reviews requires workflow, can be manual initially

---

## Examples: Critical Big Bets vs. Deferred Big Bets

### Critical Big Bets (MUST Include in MVP)

#### **1. Apple Pay Integration (Feature #66)**
- **Why Big Bet:** Requires Stripe Apple Pay API integration, payment flow logic
- **Why Critical for MVP:** 
  - Olivia's #1 pain point: "If mobile checkout doesn't work, I abandon cart"
  - 70% of traffic is mobile
  - Success metric: >50% mobile users should use Apple Pay
  - **Without this:** Mobile cart abandonment will be >70% (industry average), making product unusable for primary audience

---

#### **2. Image Carousel with Zoom (Features #53, #54)**
- **Why Big Bet:** Requires multi-image gallery, swipe gestures, zoom modal, responsive optimization
- **Why Critical for MVP:**
  - First thing users do is assess product quality visually
  - Olivia: "Inconsistent product photography" causes second-guessing
  - Multiple angles + zoom validates quality before purchase
  - **Without this:** Users can't properly evaluate products, leading to returns and dissatisfaction

---

#### **3. Shipping Calculator (Features #63, #80)**
- **Why Big Bet:** Requires ZIP code API integration, shipping cost calculation, tax estimation
- **Why Critical for MVP:**
  - Olivia's pain point: "Surprise shipping costs at checkout are jarring"
  - Success metric: <5% cart abandonment due to shipping surprises
  - Must show cost BEFORE checkout begins
  - **Without this:** Cart abandonment spikes when $15 shipping revealed on $30 item

---

#### **4. Customer Reviews with Photos (Features #56, #57, #60)**
- **Why Big Bet:** Requires user-generated content system, photo uploads, moderation, filtering
- **Why Critical for MVP:**
  - Olivia's #1 trust signal: "Customer reviews with photos"
  - Validates authenticity (fake handmade skepticism)
  - Success metric: >60% review section engagement
  - **Without this:** Users spend 20+ minutes verifying on external sites (Instagram, Google), breaking the experience

---

#### **5. Process Photos/Video (Features #71, #72)**
- **Why Big Bet:** Requires video hosting integration (YouTube/Vimeo), image galleries with captions
- **Why Critical for MVP:**
  - Core differentiator from Etsy (maker-first approach)
  - Validates handmade claims through transparency
  - Success metric: >70% process content engagement
  - **Without this:** Platform doesn't deliver on "authentic handmade" value proposition

---

### Deferred Big Bets (Can Wait for Phase 2)

#### **1. Review Sorting by "Most Helpful" (Feature #59)**
- **Why Big Bet:** Requires sorting algorithm, upvote/downvote system, helpfulness tracking
- **Why Deferred:**
  - Reviews work fine with just "Most Recent" sorting (included in MVP)
  - Users can manually scan reviews
  - Enhancement, not blocker
  - **Impact of deferring:** Slightly less convenient, but task still completable

---

#### **2. Maker Response to Reviews (Feature #61)**
- **Why Big Bet:** Requires threaded comments, moderation workflow, notification system
- **Why Deferred:**
  - Reviews provide social proof without maker responses
  - Can be handled manually via email initially
  - Nice to have, not blocking trust
  - **Impact of deferring:** Slightly less engagement, but reviews still build trust

---

#### **3. Full User Account System (Features #100-107)**
- **Why Big Bet:** Requires authentication, database for users/orders/addresses, password security
- **Why Deferred:**
  - Guest checkout (Quick Win) handles first-time purchases
  - Returning customers can re-enter info (less convenient but works)
  - Saved addresses/payment are convenience, not blockers
  - **Impact of deferring:** Repeat purchases take longer, but still possible

---

#### **4. Promo Code System (Feature #83)**
- **Why Big Bet:** Requires discount code validation, calculation logic, database for codes
- **Why Deferred:**
  - Can launch without discounts initially
  - Marketing feature, not core to user flow
  - Can implement when needed for campaigns
  - **Impact of deferring:** No launch discounts, but doesn't block purchases

---

## The Strategic Decision: Which Big Bets to Include?

### Decision Framework for Big Bets

For each Big Bet, we asked:

1. **Is this blocking a core task flow?**
   - Can users discover, research, and purchase without this?
   - YES → Include in MVP
   - NO → Continue to Q2

2. **Does this solve a top 4 pain point?**
   - Trust verification, mobile friction, information gaps, emotional connection?
   - YES → Include in MVP
   - NO → Continue to Q3

3. **Is this required for competitive differentiation?**
   - Does this make ArtisanCrafts different from Etsy?
   - YES → Include in MVP
   - NO → Continue to Q4

4. **Is this technically required to launch?**
   - Payment processing, order confirmation, basic checkout?
   - YES → Include in MVP
   - NO → Defer to Phase 2

### Result: 40 Critical Big Bets in MVP

**Breakdown by Screen:**
- **Homepage:** 7 Big Bets (search, filters, maker spotlight hero)
- **Product Detail:** 14 Big Bets (carousel, zoom, specs, reviews, shipping calc, Apple Pay)
- **Artisan Profile:** 11 Big Bets (process video, follow feature, Instagram, full layout)
- **Cart/Checkout:** 22 Big Bets (shipping calc, tax, multi-step, autofill, Stripe, Apple Pay)

**Total:** 54 Big Bet feature instances (some reused across screens) = 40 unique Big Bets

---

## Real-World Analogy: Building a Car

### Quick Wins Only MVP = Car with No Engine

Imagine building a car with only "Quick Wins":

✅ Has steering wheel (easy to install)  
✅ Has seats (easy to install)  
✅ Has tires (easy to install)  
✅ Has paint job (easy to apply)  
❌ NO ENGINE (complex to build, requires mechanical engineering)  
❌ NO TRANSMISSION (complex to build)  
❌ NO BRAKES (complex but critical for safety)  

**Result:** Beautiful car that doesn't drive. 🚗🚫

---

### Quick Wins + Critical Big Bets MVP = Functional Car

✅ Has steering wheel (Quick Win)  
✅ Has seats (Quick Win)  
✅ Has tires (Quick Win)  
✅ Has paint job (Quick Win)  
✅ **Has ENGINE** (Big Bet - expensive but car won't move without it)  
✅ **Has TRANSMISSION** (Big Bet - expensive but car can't shift without it)  
✅ **Has BRAKES** (Big Bet - expensive but safety-critical)  
❌ NO luxury features yet (heated seats, sunroof - deferred to Phase 2)  

**Result:** Functional car that drives safely. Can add luxury features later. ✅

---

### ArtisanCrafts Parallel

**Quick Wins Only:**
- Beautiful website that users can't search, can't verify trust, can't checkout on mobile
- Like a car with no engine

**Quick Wins + Big Bets:**
- Functional e-commerce platform where users can discover, research, and purchase
- Like a car that drives
- Can add enhancements (promo codes, account system) in Phase 2

---

## Summary: Why Big Bets Are in MVP

### 1. **High Impact = Critical to Value Proposition**
Big Bets are HIGH IMPACT features. They solve the problems users came to solve. Without them, the product doesn't fulfill its promise.

### 2. **Core Task Flows Require Them**
You identified this correctly. Big Bets enable critical task completion:
- **Discovery:** Search + filters (Big Bets) enable product finding
- **Research:** Image carousel, specs, reviews (Big Bets) enable informed decisions
- **Trust:** Process video, customer reviews (Big Bets) validate authenticity
- **Purchase:** Apple Pay, shipping calculator (Big Bets) enable friction-free checkout

### 3. **Quick Wins Provide Baseline, Big Bets Provide Differentiation**
- Quick Wins = Table stakes (verified badge, maker name, Add to Cart button)
- Big Bets = Competitive advantage (process video, Apple Pay, comprehensive specs)

### 4. **Strategic Selection: Not All Big Bets**
We included 40 of 62 Big Bets:
- ✅ 40 critical Big Bets that block task completion
- ❌ 22 enhancement Big Bets deferred to Phase 2

### 5. **The Formula**

```
MVP Scope = All Quick Wins + Critical Big Bets

MVP = 45 Quick Wins + 40 Big Bets = 85 features

Phase 2 = 22 Deferred Big Bets + 34 Low Priority = 56 features
```

---

## Takeaway

**Big Bets are in the MVP not because they're easy to build (they're not), but because they're ESSENTIAL to making the product work.**

The alternative (Quick Wins only) would result in a website that looks nice but doesn't solve the core user problems, leading to:
- High bounce rates (can't find products)
- Low conversion (can't verify trust, no mobile checkout)
- Poor user satisfaction (information gaps, friction)
- Business failure (doesn't differentiate from Etsy)

**High Impact (solving critical problems) ALWAYS trumps High Effort (hard to build) when defining MVP scope.**

The effort is worth it because without these features, the product simply doesn't work for its intended purpose.

---

## Related Documents

- **Feature Prioritization Matrix:** [feature_prioritization_matrix.md](../../04_Ideate/feature_prioritization/feature_prioritization_matrix.md)
- **Wireframe Planning Document:** [Wireframe_Planning_Document.md](./Wireframe_Planning_Document.md)
- **Success Metrics:** [success_metrics.md](../../04_Ideate/feature_prioritization/success_metrics.md)
- **Problem Statements:** [Problem_Statements_ArtisanCrafts.md](../../03_Define/problem_statements/Problem_Statements_ArtisanCrafts.md)

---

**Status:** ✅ Complete - Explanation Document  
**Created:** December 18, 2025  
**Version:** 1.0
