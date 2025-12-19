# User Flows & Task Flows: ArtisanCrafts Platform
**UI/UX Capstone Project - Phase 04: Ideate**

**Created By:** Jim Zhao  
**Date:** December 18, 2025  
**Status:** ✅ Complete - Ready for IA/Sitemap

---

## Overview

This document maps user journeys and specific task completions for the ArtisanCrafts platform. Flows are grounded in Olivia Carter's persona needs and address identified pain points around trust verification, mobile experience, and emotional connection to makers.

**Flow Types Created:**
1. **User Flows:** High-level journeys showing how users navigate to complete broader goals
2. **Task Flows:** Focused flows outlining steps to complete single, specific actions

---

## Standard Flowchart Symbols

**Applied Consistently Across All Flows:**

- **Rounded Rectangles** = Entry/Exit points (Start/End)
- **Rectangles** = Screens or Actions
- **Diamonds** = Decision Points (Yes/No branching)
- **Arrows** = Movement/Direction

---

## User Flow 1: Discover and Purchase Handmade Product

### User Goal
Olivia wants to buy a unique, handmade gift for her friend's birthday while ensuring the product is authentically handmade and supports the artisan directly.

### Flow Description
This flow covers the complete journey from discovering ArtisanCrafts through Instagram to completing a purchase, including trust verification steps that address Olivia's skepticism about fake handmade claims.

### Flow Diagram

```mermaid
graph TD
    Start([START: Olivia sees Instagram post from artisan])
    Start --> A1[Clicks link-in-bio]
    A1 --> S1[Screen: Homepage/Product Discovery]
    S1 --> D1{Browse by Maker or Category?}
    
    D1 -->|Maker| S2[Screen: Maker Profile Page]
    S2 --> A2[Views maker story + process photos]
    A2 --> A3[Scrolls to 'Shop This Maker' section]
    A3 --> S3[Screen: Product Detail Page]
    
    D1 -->|Category| S4[Screen: Category Page]
    S4 --> A4[Applies values filter: Sustainable]
    A4 --> A5[Clicks product card]
    A5 --> S3
    
    S3 --> A6[Views product photos - swipe carousel]
    A6 --> A7[Reads specifications]
    A7 --> A8[Expands maker snippet]
    A8 --> A9[Scrolls to customer reviews]
    A9 --> A10[Filters reviews to 'With Photos']
    
    A10 --> D2{Trust established? Proceed?}
    D2 -->|No| A11[Clicks maker name to visit profile]
    A11 --> S5[Screen: Maker Profile Page]
    S5 --> A12[Views process photos + Instagram feed]
    A12 --> A13[Returns to product page]
    A13 --> D3{Trust now established?}
    D3 -->|Yes| A14[Taps Add to Cart]
    D3 -->|No| End1([END: Exits without purchase])
    
    D2 -->|Yes| A14
    A14 --> S6[Screen: Cart Summary]
    S6 --> A15[Enters ZIP code for shipping estimate]
    A15 --> A16[Reviews maker processing time note]
    
    A16 --> D4{Ready to checkout or continue shopping?}
    D4 -->|Continue| S1
    D4 -->|Checkout| D5{Apple Pay or Guest Checkout?}
    
    D5 -->|Apple Pay| A17[Taps Apple Pay button]
    A17 --> S7[Screen: Apple Pay confirmation]
    S7 --> A18[Confirms Face ID]
    
    D5 -->|Guest| S8[Screen: Checkout - Shipping Information]
    S8 --> A19[Enters email, shipping address]
    A19 --> S9[Screen: Checkout - Payment Information]
    S9 --> A20[Enters credit card details]
    A20 --> S10[Screen: Order Review]
    S10 --> A21[Taps Place Order]
    
    A18 --> S11[Screen: Order Confirmation]
    A21 --> S11
    S11 --> End2([END: Purchase complete, tracking email sent])
```

### Key Insights
- **Trust checkpoints** integrated throughout (reviews, maker profile, process photos)
- **Mobile-optimized actions** (swipe, tap, Apple Pay Face ID)
- **Transparency moments** (shipping estimate in cart, maker processing time noted)
- **Flexibility** in discovery (maker-first or category-first paths both supported)
- **Quick exit options** for users who don't establish trust (minimize wasted time)

---

## User Flow 2: Gift Discovery via Gift Guide

### User Goal
Olivia needs to find a housewarming gift quickly without browsing individual products, using curated gift guides for inspiration.

### Flow Description
This flow demonstrates how gift guides streamline discovery for occasion-based shopping, reducing decision fatigue while maintaining maker connection.

### Flow Diagram

```mermaid
graph TD
    Start([START: Olivia visits ArtisanCrafts homepage])
    Start --> S1[Screen: Homepage]
    S1 --> A1[Scrolls to Gift Guides section]
    A1 --> A2[Taps 'Housewarming Gifts' tile]
    A2 --> S2[Screen: Gift Guide - Housewarming]
    S2 --> A3[Browses curated collection - swipes horizontal]
    A3 --> A4[Taps product: Handmade Cutting Board]
    A4 --> S3[Screen: Product Detail Page]
    S3 --> A5[Reads maker snippet: Made by Sarah in Portland]
    A5 --> A6[Taps 'Meet Sarah' link]
    A6 --> S4[Screen: Maker Profile - Sarah]
    S4 --> A7[Views Sarah's story + workshop photos]
    A7 --> A8[Watches 30-second process video]
    
    A8 --> D1{Emotionally connected? Want to support Sarah?}
    D1 -->|Yes| A9[Taps 'Back to Product']
    D1 -->|Explore More| A10[Scrolls to 'More from Sarah' section]
    A10 --> A11[Taps 'Serving Board' product]
    A11 --> S5[Screen: Product Detail - Serving Board]
    S5 --> D2{Add both to cart?}
    D2 -->|Yes| A12[Adds Serving Board to cart]
    A12 --> S6[Screen: Cart - 2 items from Sarah]
    S6 --> A13[Proceeds to checkout]
    
    A9 --> S3B[Screen: Product Detail Page - cutting board]
    S3B --> A14[Adds to Cart]
    A14 --> S7[Screen: Cart Summary]
    S7 --> A15[Apple Pay checkout]
    A15 --> End([END: Purchase complete])
    A13 --> End
```

### Key Insights
- **Gift guides reduce decision fatigue** by pre-filtering to occasion
- **Maker connection workflow**: Product → Maker Profile → Back to Product maintains context
- **Upsell opportunity**: "More from this maker" leverages emotional connection
- **Video content** provides rapid trust-building (30 sec vs. 20 min external research)

---

## Task Flow 1: Apply Filters to Find Products

### Task Goal
Filter product listings by values (sustainable, local) and category to narrow down choices aligned with Olivia's ethics.

### Flow Description
Focused task flow for applying multiple filters to product discovery, essential for values-driven shopping.

### Flow Diagram

```mermaid
graph TD
    Start([START: User on Homepage or Category Page])
    Start --> A1[Taps 'Filter' icon/button]
    A1 --> S1[Screen: Filter Overlay/Modal]
    S1 --> A2[Selects 'Sustainable' checkbox under Values]
    A2 --> A3[Selects 'Local Portland' checkbox under Location]
    A3 --> A4[Selects 'Home & Living' checkbox under Category]
    A4 --> A5[Taps 'Apply Filters' button]
    A5 --> S2[Screen: Filtered Product Grid]
    S2 --> D1[Display: '12 products match your filters' header]
    D1 --> D2[Display: Active filter tags shown - removable with X]
    D2 --> End([END: Filtered results displayed])
    
    D2 -.->|Clear individual filter| A6[Taps X on 'Sustainable' filter tag]
    A6 -.-> S3[Screen: Product Grid refreshes - fewer filters active]
    S3 -.-> D3[Display: '24 products' shown instead of 12]
    
    D2 -.->|Clear all filters| A7[Taps 'Clear All Filters' link]
    A7 -.-> S4[Screen: Product Grid shows all products - no filters]
```

### Key Insights
- **Filter overlay** prevents leaving page (maintains browsing context)
- **Active filter tags** provide transparency on what's being filtered
- **Quick removal** via X icons allows iterative refinement
- **Result count** shown immediately for feedback

---

## Task Flow 2: Add Item to Cart from Product Page

### Task Goal
Add a single product to cart from the product detail page, including selecting quantity.

### Flow Description
Simple linear task flow for cart addition, critical for conversion.

### Flow Diagram

```mermaid
graph TD
    Start([START: User on Product Detail Page])
    Start --> A1[Adjusts quantity using +/- buttons - default: 1]
    A1 --> A2[Taps 'Add to Cart' button]
    A2 --> Sys1[System: Adds item to cart]
    Sys1 --> F1[Feedback: Button changes to 'Added! ✓' with green animation]
    F1 --> F2[Feedback: Cart icon badge updates - shows '1' or total count]
    
    F2 --> D1{Continue shopping or go to cart?}
    D1 -->|Continue| A3[Taps 'Continue Shopping' in confirmation toast]
    A3 --> End1([END: Remains on Product Detail Page, cart persists])
    
    D1 -->|View Cart| A4[Taps cart icon in header]
    A4 --> S1[Screen: Cart Summary]
    S1 --> End2([END: Ready to checkout or edit cart])
```

### Key Insights
- **Immediate visual feedback** (button animation, cart badge update) confirms action
- **Non-disruptive** - user stays on page unless explicitly navigates away
- **Toast notification** offers next action options without forcing navigation

---

## Task Flow 3: Calculate Shipping Cost Before Checkout

### Task Goal
Estimate shipping cost and delivery date before committing to checkout, preventing surprise costs.

### Flow Description
Addresses pain point of unexpected shipping fees revealed only at final checkout step.

### Flow Diagram

```mermaid
graph TD
    Start([START: User on Cart Summary page])
    Start --> A1[Taps 'Calculate Shipping' field/button]
    A1 --> S1[Screen: ZIP code input keyboard appears]
    S1 --> A2[Types ZIP code - e.g., '97213']
    A2 --> Sys1[System: Validates ZIP code format]
    
    Sys1 --> D1{Valid ZIP code?}
    D1 -->|No| F1[Feedback: 'Invalid ZIP code' error message]
    F1 --> A3[User corrects ZIP code]
    A3 --> Sys2[System: Re-validates]
    Sys2 --> D1
    
    D1 -->|Yes| Sys3[System: Calculates shipping cost and delivery estimate]
    Sys3 --> F2[Feedback: 'Standard Shipping: $8.50 - Arrives Dec 22-28']
    F2 --> D2[Display: Order total updates - Subtotal + Shipping = New Total]
    
    D2 --> D3{Standard or Express shipping?}
    D3 -->|Express| A4[Selects 'Express Shipping' radio button]
    A4 --> D4[Display: 'Express: $15.00 - Arrives Dec 20-22']
    D4 --> D5[Display: Order total updates with express cost]
    D5 --> End([END: Shipping cost transparent, proceed to checkout])
    
    D3 -->|Standard| End
```

### Key Insights
- **ZIP code validation** prevents errors downstream
- **Dual display**: cost AND delivery date addresses gift timing anxiety
- **Inline calculation** (no page navigation) maintains cart context
- **Shipping options** (standard/express) let user control timeline and cost

---

## Task Flow 4: Follow a Maker for Future Updates

### Task Goal
Follow an artisan to receive email updates or connect on Instagram for future product releases.

### Flow Description
Enables relationship-building for repeat purchases, addressing user desire to support specific makers over time.

### Flow Diagram

```mermaid
graph TD
    Start([START: User on Maker Profile Page])
    Start --> A1[Taps 'Follow Maker Name' button]
    A1 --> S1[Screen: Follow options modal/overlay]
    S1 --> D1[Display: Two options shown<br/>- Get Email Updates<br/>- Follow on Instagram]
    
    D1 --> D2{Email or Instagram?}
    D2 -->|Email| A2[Enters email address]
    A2 --> A3[Taps 'Subscribe' button]
    A3 --> Sys1[System: Validates email, adds to maker's subscriber list]
    Sys1 --> F1[Feedback: 'You're now following Sarah! Check your email for confirmation.']
    F1 --> D3[Display: Button changes to 'Following ✓']
    D3 --> End1([END: Subscribed to maker updates])
    
    D2 -->|Instagram| A4[Taps 'Follow on Instagram']
    A4 --> Sys2[System: Opens Instagram app - or web if app not installed]
    Sys2 --> S2[Screen: Maker's Instagram profile in Instagram app]
    S2 --> A5[User follows maker on Instagram]
    A5 --> End2([END: Connected via Instagram])
    
    Start -.->|Already following| D4{Already following this maker?}
    D4 -.->|Yes| D5[Display: 'Following ✓' button - grayed out, or 'Unfollow' option]
    D5 -.-> A6[Taps 'Unfollow' to remove subscription]
    A6 -.-> F2[Feedback: 'You've unfollowed Sarah']
```

### Key Insights
- **Dual follow options** (email vs. social) accommodate different preferences
- **No forced email signup** - Instagram link allows external relationship building
- **Follow state persisted** - button reflects current status (following vs. not)
- **Email confirmation** standard practice for trust

---

## Task Flow 5: Read and Filter Customer Reviews

### Task Goal
Read customer reviews with photos to validate product quality and authenticity before purchase.

### Flow Description
Critical trust-building task; Olivia reads 10-20 reviews per purchase and prioritizes photo reviews.

### Flow Diagram

```mermaid
graph TD
    Start([START: User on Product Detail Page, scrolled to Reviews section])
    Start --> D1[Display: Reviews section header - 'Customer Reviews 47']
    D1 --> D2[Display: Average rating - 4.8★ visual star display]
    D2 --> D3[Display: Filter/Sort options bar<br/>Sort: Most Recent | Most Helpful | Highest | Lowest<br/>Filter: With Photos | Verified | 5 Star | 4 Star]
    
    D3 --> A1[Taps 'With Photos' filter checkbox]
    A1 --> Sys1[System: Filters reviews to show only those with photo uploads]
    Sys1 --> D4[Display: '23 reviews with photos']
    D4 --> D5[Display: Photo reviews grid - photos displayed first, text below]
    
    D5 --> A2[Taps a review photo to expand]
    A2 --> S1[Screen: Photo modal/lightbox - full-size view]
    S1 --> A3[Swipes left/right to view all photos in that review]
    A3 --> A4[Taps X or back to close modal]
    A4 --> S2[Screen: Returns to Reviews section]
    
    S2 --> A5[Scrolls to read review text]
    A5 --> A6[Taps 'Helpful' button if review is useful]
    A6 --> F1[Feedback: 'Thanks for your feedback!']
    
    F1 --> D6{Read more reviews or proceed?}
    D6 -->|Proceed| A7[Scrolls back up to product details]
    A7 --> End([END: Trust established, ready to add to cart])
    
    D6 -.->|Sort by helpfulness| A8[Taps 'Sort' dropdown]
    A8 -.-> A9[Selects 'Most Helpful']
    A9 -.-> D7[Display: Reviews re-sorted - highest upvote count first]
    D7 -.-> End2([END: Curated list of most valuable reviews shown first])
```

### Key Insights
- **Photo reviews prioritized** - matches Olivia's research behavior
- **Filter + Sort combination** allows granular control
- **Photo modal** for detailed inspection without leaving reviews
- **Verified purchase badge** builds additional trust
- **Helpful voting** crowdsources quality signal

---

## Task Flow 6: Edit Cart Quantity Before Checkout

### Task Goal
Change product quantity in cart (increase or decrease) without leaving the cart page.

### Flow Description
Common cart management task ensuring users can adjust orders before committing.

### Flow Diagram

```mermaid
graph TD
    Start([START: User on Cart Summary page])
    Start --> D1[Display: Cart line item with quantity controls<br/>Product: Handmade Cutting Board<br/>Price: $85.00<br/>Quantity: - 1 +<br/>Subtotal: $85.00]
    
    D1 --> D2{Increase or decrease quantity?}
    D2 -->|Increase| A1[Taps '+' button]
    A1 --> Sys1[System: Increments quantity to 2]
    Sys1 --> D3[Display: Quantity updates to 2]
    D3 --> D4[Display: Subtotal updates to $170.00]
    D4 --> D5[Display: Order total updates if shipping calculated]
    D5 --> F1[Feedback: Subtle animation - number change, totals recalculate]
    F1 --> End1([END: Cart quantity updated])
    
    D2 -->|Decrease| A2[Taps '-' button]
    A2 --> D6{Quantity currently > 1?}
    
    D6 -->|Yes - e.g., quantity = 2| Sys2[System: Decrements quantity to 1]
    Sys2 --> D7[Display: Quantity and subtotal update]
    D7 --> End1
    
    D6 -->|No - quantity = 1| Sys3[System: Shows 'Remove item?' confirmation]
    Sys3 --> D8{Confirm removal?}
    D8 -->|Yes| Sys4[System: Removes item from cart]
    Sys4 --> D9[Display: Cart updates - item removed, totals recalculated]
    D9 --> F2[Feedback: 'Item removed from cart' toast notification]
    F2 --> End2([END: Item no longer in cart])
    
    D8 -->|No - cancel removal| A3[Taps 'Cancel' on confirmation]
    A3 --> D10[Display: Item remains in cart with quantity = 1]
    D10 --> End3([END: No changes made])
    
    Start -.->|Mobile swipe gesture| A4[Swipes left on cart line item]
    A4 -.-> D11[Display: 'Remove' button appears on right]
    D11 -.-> A5[Taps 'Remove']
    A5 -.-> Sys5[System: Removes item immediately - or shows undo option]
    Sys5 -.-> F3[Feedback: 'Item removed. Undo?' toast - 3-second window]
    F3 -.-> D12{User taps Undo?}
    D12 -.->|Yes| Sys6[System: Restores item to cart]
    D12 -.->|No - timeout| End4([END: Item permanently removed])
```

### Key Insights
- **Inline quantity adjustment** prevents page navigation
- **Real-time total updates** provide immediate feedback
- **Removal confirmation** prevents accidental deletion
- **Swipe-to-delete** aligns with mobile OS patterns (iOS, Android)
- **Undo option** for reversible actions reduces anxiety

---

## Flow Integration with User Goals

### How Flows Address Persona Pain Points

**Pain Point 1: Fake Handmade Skepticism (20+ min verification)**
- ✅ **User Flow 1:** Integrates trust checkpoints (reviews, maker profile, process photos) into natural discovery journey
- ✅ **User Flow 2:** Video content and workshop photos provide rapid authentication (30 sec vs. 20 min)
- ✅ **Task Flow 5:** Photo reviews with verified purchase badges build confidence

**Pain Point 2: Mobile Checkout Friction**
- ✅ **User Flow 1:** Apple Pay one-tap option streamlines mobile purchase
- ✅ **Task Flow 2:** Add-to-cart feedback confirms action without disrupting flow
- ✅ **Task Flow 3:** Shipping calculator prevents surprise costs

**Pain Point 3: Missing Product Information**
- ✅ **User Flow 1:** Specifications and reviews surfaced in natural product exploration flow
- ✅ **Task Flow 5:** Detailed reviews answer questions about dimensions, quality, materials in use

**Pain Point 4: Emotional Disconnection from Makers**
- ✅ **User Flow 2:** Gift guide → Product → Maker Profile workflow builds connection story
- ✅ **Task Flow 4:** Follow feature enables ongoing relationship, not one-time transaction

**Pain Point 5: Decision Fatigue from Overwhelming Choice**
- ✅ **User Flow 2:** Gift guides pre-filter by occasion, reducing cognitive load
- ✅ **Task Flow 1:** Values-based filtering narrows to ethical alignment quickly

---

## Flow Validation Checklist

### Completeness Check
- ✅ All user flows map to primary persona goals (Olivia Carter)
- ✅ Decision points reflect real user choices observed in research
- ✅ Alternative paths account for different user behaviors
- ✅ Task flows cover critical conversion actions (add to cart, checkout, reviews)
- ✅ Flows address identified pain points from problem statements

### Usability Check
- ✅ Flows are linear and easy to follow (no unnecessary complexity)
- ✅ Mobile interactions specified (swipe, tap, Face ID) where relevant
- ✅ Feedback mechanisms defined (visual confirmation, error states)
- ✅ Exit points allow users to abandon flow gracefully

### Design Implications Check
- ✅ Flows inform screen priority (homepage needs maker spotlight, gift guides)
- ✅ Navigation patterns emerge (maker-first vs. category-first paths)
- ✅ Component needs identified (filter overlay, review photo modal, shipping calculator)
- ✅ Content requirements clear (maker bios, process photos, review photos)

---

## Next Steps

### Phase 04 Progression:
1. ✅ **Initial Sketches** (Complete)
2. ✅ **User Flows & Task Flows** (Complete)
3. ✅ **Information Architecture / Sitemap** (Complete)
4. ⏩ **Feature Prioritization** (Optional)

### Design Application:
- **Wireframes (Phase 05):** Flows inform screen layouts and interaction patterns
- **Prototyping (Phase 06):** Flows become clickable paths in interactive prototype
- **Usability Testing (Phase 07):** Test flows against real users to validate assumptions

---

## Related Documents

- **Initial Sketches:** [initial_sketches_process.md](../sketches/initial_sketches_process.md)
- **Persona:** [persona_olivia_carter_documentation.md](../../03_Define/personas/persona_olivia_carter_documentation.md)
- **Problem Statements:** [Problem_Statements_ArtisanCrafts.md](../../03_Define/problem_statements/Problem_Statements_ArtisanCrafts.md)
- **Sitemap:** [sitemap_artisancrafts.md](../information_architecture/sitemap_artisancrafts.md)

---

**Status:** ✅ Complete - Revised with Mermaid Diagrams  
**Created:** December 18, 2025  
**Last Updated:** December 18, 2025  
**Version:** 2.0 (Mermaid Flowcharts)
