# Feature Prioritization Matrix: ArtisanCrafts Platform
**UI/UX Capstone Project - Phase 04: Ideate**

**Created By:** Jim Zhao  
**Date:** December 18, 2025  
**Status:** ✅ Complete

---

## Overview

This document applies a 2×2 prioritization matrix to the 176 identified features for ArtisanCrafts. Features are evaluated based on:
- **User Impact (Value):** How important is this feature to users based on research insights?
- **Effort to Build:** How much development effort will this feature require?

**Matrix Quadrants:**
1. **Quick Wins (High Impact, Low Effort)** - Prioritize immediately for MVP
2. **Big Bets (High Impact, High Effort)** - Plan strategically, core features requiring investment
3. **Low Priority (Low Impact, Low Effort)** - Consider only if time/budget allows
4. **Avoid/Revisit (Low Impact, High Effort)** - Eliminate or redesign

---

## Prioritization Matrix Visualization

```
                    LOW EFFORT ←→ HIGH EFFORT
                    
    HIGH    │ QUICK WINS          │ BIG BETS
    IMPACT  │ (Prioritize Now)    │ (Plan Strategically)
            │                     │
    ────────┼─────────────────────┼─────────────────────
            │                     │
    LOW     │ LOW PRIORITY        │ AVOID/REVISIT
    IMPACT  │ (If Time Allows)    │ (Eliminate/Redesign)
```

---

## Quadrant 1: Quick Wins (High Impact, Low Effort)

**Priority: Implement Immediately - MVP Core Features**

These features deliver maximum value with minimal development complexity. They address critical user pain points and enable core functionality.

### Discovery & Browsing (8 features)

1. **Browse by Maker primary navigation** - Differentiator, easy link implementation
2. **Browse by Category navigation** - Standard e-commerce pattern
3. **Gift guide landing page** - Static page with links, high conversion value
4. **Product grid layout (responsive)** - Standard grid component
5. **Result count display** - Simple text output
6. **Trust signals bar (homepage)** - Static content banner, builds immediate credibility
7. **Featured products grid** - Reuses product card component
8. **Active filter tags (removable)** - Standard UI pattern, improves filter UX

**Impact Rationale:** Addresses decision fatigue (gift guides), maker-first differentiation (browse by maker), trust building (trust signals). All identified in problem statements.

**Effort Rationale:** Standard web components, no complex logic, mostly static content or simple dynamic lists.

---

### Product Detail (12 features)

9. **Product title and price** - Essential information, trivial implementation
10. **Maker snippet card with link** - Reusable card component, addresses emotional connection
11. **Verified maker badge** - Icon/badge component, high trust signal
12. **Add to Cart button (sticky mobile)** - CSS position:sticky, critical conversion CTA
13. **Quantity selector** - Standard +/- component
14. **In-stock status** - Simple boolean display
15. **Values badges** - Icon badges (Sustainable, Local, Women-Owned), trust building
16. **Maker processing time note** - Text field, sets expectations (reduces anxiety)
17. **Average rating display** - Star rating component (standard)
18. **Review count** - Numeric display linked to reviews section
19. **Recently Viewed section** - Cookie/localStorage tracking, 4-6 products
20. **Return policy link** - Hyperlink to policy page

**Impact Rationale:** Addresses informed decisions (specs, badges, processing time), trust building (verified badge, ratings), emotional connection (maker card). All high-priority pain points.

**Effort Rationale:** Standard components, minimal backend logic, mostly frontend display of existing data.

---

### Maker Profiles (6 features)

21. **Maker name/location/specialty** - Essential info, text display
22. **Verified maker badge** - Reused from product pages
23. **First-person bio (200-300 words)** - Text content field
24. **Shop This Maker grid** - Filtered product grid (reuse component)
25. **Maker grid display (directory)** - Grid of makers with photos/names
26. **Hero workspace image** - Large image hero section, standard pattern

**Impact Rationale:** Addresses emotional connection, validates authenticity (workspace photo, bio). Core differentiator from Etsy.

**Effort Rationale:** Standard layout components, text/image display, product grid filtering.

---

### Cart & Checkout (10 features)

27. **Cart item thumbnails** - Image display in list
28. **Cart item details** - Text display (title, maker, price)
29. **Quantity adjustment (+/-)** - Standard increment/decrement buttons
30. **Remove item button** - Delete action with confirmation
31. **Cart subtotal** - Sum calculation
32. **Order total** - Sum of subtotal + shipping + tax
33. **Guest checkout button** - Form flow without account creation
34. **Progress indicator** - Step indicator component (1 of 3, etc.)
35. **Order number display** - Text display on confirmation
36. **Email confirmation notification** - Text message, triggers email send

**Impact Rationale:** Addresses mobile friction (guest checkout, simple controls), prevents surprise costs (clear totals). Critical conversion path.

**Effort Rationale:** Standard cart logic, form submission, basic calculations. No complex payment processing (Stripe handles that).

---

### Trust & Transparency (4 features)

37. **Secure payment indicators** - SSL badge icons, static display
38. **Shipping & Returns policy page** - Static content page
39. **Privacy policy page** - Static legal content
40. **Terms of service page** - Static legal content

**Impact Rationale:** Legal requirements, trust building, addresses authenticity skepticism.

**Effort Rationale:** Static pages, no dynamic functionality.

---

### Support & Marketing (5 features)

41. **Newsletter signup** - Email input + submit button, email list integration
42. **How It Works section** - Static content section (3-step explainer)
43. **FAQ page** - Static content with expandable sections
44. **About Us page** - Static content page
45. **Contact Us page with form** - Contact form with email submission

**Impact Rationale:** Reduces support burden (FAQ), builds trust (About), enables communication (Contact).

**Effort Rationale:** Static pages or simple forms, minimal backend.

---

**Quick Wins Total: 45 features**

---

## Quadrant 2: Big Bets (High Impact, High Effort)

**Priority: Plan Strategically - Core MVP Features Requiring Investment**

These features are essential for the product's value proposition but require significant development effort. Prioritize based on critical path and phasing.

### Discovery & Browsing (7 features)

46. **Homepage with maker spotlight hero** - Dynamic carousel with images/stories, requires CMS
47. **Search bar with keyword search** - Search functionality with database queries
48. **Category filters** - Filter logic with state management
49. **Values filters** - Multi-select filtering with API queries
50. **Sort options** - Database sorting with multiple criteria
51. **Price range filter** - Range slider with dynamic query
52. **Search results page** - Dynamic page with filters and search integration

**Impact Rationale:** Critical discovery paths (search, filters), maker spotlight differentiates brand.

**Effort Rationale:** Database queries, state management, CMS integration for dynamic content, search indexing.

---

### Product Detail (14 features)

53. **Image carousel (5-8 photos)** - Multi-image gallery with swipe/navigation
54. **Image zoom functionality** - Modal/lightbox with high-res images
55. **Specifications section (comprehensive)** - Structured data display with 5-6 spec types
56. **Customer reviews section** - User-generated content display with moderation
57. **Review filter: With Photos** - Filter logic for reviews with images
58. **Review filter: Verified Purchases** - Filter tied to order history
59. **Review sort: Most Recent / Most Helpful** - Sorting algorithms for reviews
60. **Review photo gallery** - Photo grid with lightbox
61. **Maker response to reviews** - Threaded comments, moderation workflow
62. **More from This Maker section** - Dynamic query filtered by maker ID
63. **Shipping calculator** - ZIP code API integration, shipping cost calculation
64. **Delivery estimate** - Calculation based on maker processing time + shipping method
65. **Shipping method preview** - Display standard/express options with dates
66. **Apple Pay button** - Payment gateway integration (Stripe Apple Pay API)

**Impact Rationale:** Addresses informed decisions (specs, shipping calculator), trust building (reviews with photos, verified purchases), mobile friction (Apple Pay). All critical pain points.

**Effort Rationale:** Payment integration, review system with moderation, dynamic filtering/sorting, API integrations.

---

### Maker Profiles (11 features)

67. **Maker profile page (full layout)** - Complex page with multiple sections
68. **Follow maker button** - User relationship tracking, email list management
69. **Follow via email option** - Email subscription system
70. **Following status indicator** - User state tracking across sessions
71. **Process photo section (4-6 photos)** - Image gallery with captions
72. **Process video embed** - Video hosting integration (YouTube/Vimeo or self-hosted)
73. **Values & Practices section (3 cards)** - Structured content display
74. **Customer reviews mentioning maker** - Query reviews filtered by maker
75. **Instagram feed integration** - Instagram API integration (oEmbed or Graph API)
76. **Maker directory page** - Paginated list with search/filter
77. **Filter makers by specialty** - Filter logic for maker attributes

**Impact Rationale:** Validates authenticity (process photos/video), enables relationships (follow feature), emotional connection (bio, Instagram). Core differentiator.

**Effort Rationale:** Video hosting, Instagram API, email subscription system, user relationship tracking database.

---

### Cart & Checkout (22 features)

78. **Shopping cart page (full layout)** - Complex page with calculations and state
79. **Maker processing notes in cart** - Dynamic text based on maker settings
80. **Shipping calculator in cart** - ZIP API integration, recalculates totals
81. **Shipping cost display** - Dynamic based on ZIP and items
82. **Tax estimate** - Tax calculation API (Avalara or TaxJar)
83. **Promo code field** - Discount code validation and application
84. **Multi-step checkout** - Form wizard with validation and state persistence
85. **Email input (validation)** - Real-time email format validation
86. **Address inputs** - Address autocomplete API (Google Maps)
87. **Real-time validation** - Frontend + backend validation for all form fields
88. **Autofill support** - Browser autofill attributes, proper field naming
89. **Save address checkbox** - User data persistence (if opted in)
90. **Shipping method selection** - Dynamic pricing based on selected method
91. **Credit card input (Stripe)** - Stripe Elements integration
92. **Trust badges display** - SSL, secure payment icons
93. **Order summary (review step)** - Comprehensive display of all order details
94. **Editable shipping address** - In-line editing or modal return to step 1
95. **Editable payment method** - Return to step 2 functionality
96. **Delivery estimate with maker notes** - Combination of shipping + processing time
97. **Place Order button (sticky)** - Submit order, trigger payment processing
98. **Order confirmation page** - Dynamic page with order details from database
99. **Tracking link** - Integration with shipping carrier APIs

**Impact Rationale:** Critical conversion path, addresses mobile friction (autofill, Apple Pay), prevents surprise costs (shipping calculator, tax display), sets expectations (delivery estimate). Solves multiple pain points.

**Effort Rationale:** Payment gateway integration (Stripe), shipping APIs, tax APIs, form wizard with state management, address autocomplete, order processing backend.

---

### Account Features (8 features)

100. **User account system** - Authentication, authorization, user database
101. **Sign in page** - Login form with password encryption
102. **Password reset** - Email-based password reset flow
103. **Order history page** - Query user's past orders
104. **Order detail with tracking** - Individual order display with carrier tracking
105. **Saved addresses management** - CRUD operations for addresses
106. **Saved payment methods** - Tokenized payment storage (Stripe)
107. **Favorites/Wishlist page** - User-product relationship tracking

**Impact Rationale:** Convenience for repeat purchases, enables followed makers list, order tracking. Optional but valuable.

**Effort Rationale:** Full authentication system, database schema for users/orders/relationships, password security, payment tokenization.

---

**Big Bets Total: 62 features**

---

## Quadrant 3: Low Priority (Low Impact, Low Effort)

**Priority: Consider If Time/Budget Allows - Nice-to-Have Enhancements**

These features enhance experience but aren't critical for MVP. Implement if time permits or defer to post-launch iterations.

### Discovery & Browsing (5 features)

108. **Clear all filters button** - Single click to reset all filters
109. **Pagination** - Standard pagination component (vs. infinite scroll)
110. **Instagram preview (homepage)** - Instagram feed widget (static images)
111. **Search autocomplete** - Typeahead suggestions (simple implementation)
112. **Maker directory search** - Search makers by name

**Impact Rationale:** Convenience features, not blockers. Users can manually clear filters, scroll, or browse without autocomplete.

**Effort Rationale:** Simple UI components or widgets.

---

### Product Detail (10 features)

113. **Thumbnail strip (desktop)** - Small images below main image
114. **Specifications accordion (mobile)** - Collapsible sections for specs
115. **Add to Favorites button** - Requires account/wishlist system
116. **Review filter: By Rating** - Additional filter option
117. **Review sort: Highest/Lowest Rating** - Additional sort options
118. **Load More reviews** - Pagination for reviews (vs. show all)
119. **Helpful vote button** - Upvote/downvote reviews (requires voting system)
120. **Similar Items section** - Recommendation algorithm (simple: same category)
121. **Share product button** - Social sharing links
122. **Compare products** - Side-by-side comparison view

**Impact Rationale:** Convenience and discovery enhancements, not blocking core use cases.

**Effort Rationale:** Simple components, basic recommendation logic.

---

### Maker Profiles (5 features)

123. **Follow on Instagram link** - External link (trivial)
124. **Process photo scroll (mobile)** - Horizontal scroll container
125. **Process photo grid (desktop)** - Grid layout for images
126. **Contact maker option** - Email link or form submission
127. **Filter makers by location** - Filter in maker directory

**Impact Rationale:** Nice enhancements for maker engagement, not critical for core flow.

**Effort Rationale:** Simple UI patterns or external links.

---

### Cart & Checkout (8 features)

128. **Quantity removal confirmation** - Modal dialog when removing item
129. **Continue shopping link** - Link back to previous page or homepage
130. **Google Pay button** - Additional payment option (after Apple Pay)
131. **Phone input (optional)** - Optional field in checkout
132. **Gift message input** - Text field for gift note
133. **Continue shopping button (confirmation)** - CTA on order confirmation
134. **View order details button** - Link to order detail page
135. **Cart persistence** - Save cart across sessions (cookie/localStorage)

**Impact Rationale:** Convenience features, alternative options. Core checkout works without these.

**Effort Rationale:** Simple UI additions or browser storage.

---

### Support & Marketing (6 features)

136. **Social media links (footer)** - External links with icons
137. **Email marketing opt-in** - Checkbox on signup/checkout
138. **Business hours display** - Static text on contact page
139. **Social proof testimonials** - Static testimonials section
140. **Press/media mentions** - Static page or section
141. **Testimonials page** - Dedicated page for customer stories

**Impact Rationale:** Marketing enhancements, not blocking core transactions.

**Effort Rationale:** Static content or simple checkbox.

---

**Low Priority Total: 34 features**

---

## Quadrant 4: Avoid/Revisit (Low Impact, High Effort)

**Priority: Eliminate or Redesign - Not Worth Development Cost for MVP**

These features require significant effort but deliver minimal user value based on current research. Eliminate from MVP or redesign to reduce complexity.

### Discovery & Browsing (5 features)

142. **Advanced multi-category filters** - Complex filter combinations with state management
143. **Search with natural language processing** - AI/ML integration for search
144. **Voice search** - Voice input API integration
145. **Product recommendations on homepage** - Personalization algorithm
146. **"People also bought" suggestions** - Collaborative filtering algorithm

**Avoid Rationale:** Advanced search/filters not requested by users. Olivia's research process is deliberate, not algorithm-dependent. Basic filters sufficient.

**Effort Rationale:** Machine learning, complex algorithms, API integrations.

---

### Product Detail (8 features)

147. **360° product view** - 3D photography, complex viewer
148. **Augmented reality preview** - AR SDK integration (WebXR)
149. **Size guide with visualizer** - Interactive visualization tool
150. **Virtual try-on** - Computer vision, AR integration
151. **Compare products (advanced)** - Complex comparison matrix UI
152. **Product customization preview** - Real-time rendering of custom options
153. **Live inventory count** - Real-time inventory system
154. **Notify me when in stock** - Email notification system for out-of-stock items

**Avoid Rationale:** Not requested in research. Handmade items don't need AR preview or try-on. Inventory counts create urgency but weren't identified as trust signals needed. Size visualizer complex for varied handmade products.

**Effort Rationale:** 3D assets, AR/VR SDKs, real-time systems, complex rendering.

---

### Maker Profiles (2 features)

155. **Maker interview series (video content hub)** - Content production, video hosting platform
156. **Maker ratings/stats (seller metrics)** - Complex rating algorithm, badge system

**Avoid Rationale:** Content creation burden high. Verified badge + reviews sufficient for trust. Seller metrics (response time, fulfillment rate) add complexity without clear user demand.

**Effort Rationale:** Content production infrastructure, algorithm development.

---

### Cart & Checkout (6 features)

157. **Swipe-to-delete (mobile)** - Custom gesture implementation, platform-specific
158. **Undo removal** - State management for cart history
159. **Save cart for later** - Database persistence, requires account
160. **Split payment options** - Multiple payment methods per order
161. **Gift wrapping service** - Additional SKU inventory, fulfillment complexity
162. **Subscription/recurring orders** - Subscription billing system (Stripe subscriptions)

**Avoid Rationale:** Swipe-to-delete nice but remove button sufficient. Undo adds complexity; confirm delete simpler. Split payment not requested. Gift wrap complicates fulfillment for handmade. Subscriptions not mentioned in research.

**Effort Rationale:** Complex state management, subscription billing, custom gestures.

---

### Account Features (2 features)

163. **Social login (Google, Facebook)** - OAuth integration, account merging logic
164. **Loyalty points program** - Points system database, redemption logic, UI

**Avoid Rationale:** Account entirely optional; adding social login doesn't align with optional account strategy. Loyalty program complex; direct maker support more important than platform points.

**Effort Rationale:** OAuth providers integration, complex loyalty system backend.

---

### Support & Marketing (12 features)

165. **Live chat support** - Chat platform integration (Intercom, Zendesk)
166. **Chatbot (AI assistant)** - AI training, NLP integration
167. **Push notifications** - Push notification service, requires mobile app or browser permissions
168. **Mobile app (native iOS/Android)** - Full native app development
169. **Referral program** - Referral tracking system, rewards fulfillment
170. **Affiliate program for makers** - Affiliate tracking, commission calculations
171. **Blog/content hub (CMS)** - Full CMS implementation, content creation workflow
172. **Gift cards** - Gift card purchase, redemption, balance tracking system
173. **Wholesale inquiry system** - Separate B2B flow, pricing logic
174. **Multi-language support** - Translation system, localized content
175. **Multi-currency support** - Currency conversion, international payment processing
176. **Advanced analytics dashboard (for makers)** - Analytics platform, data visualization

**Avoid Rationale:** Live chat/chatbot high cost, email/form sufficient for MVP. Push notifications require app. Mobile app out of scope (web-first). Referral/affiliate complex programs not validated by research. Blog requires ongoing content creation. Gift cards, wholesale, internationalization, analytics all add significant complexity without current demand.

**Effort Rationale:** Platform integrations, native app development, complex tracking systems, CMS infrastructure, internationalization, financial systems.

---

**Avoid/Revisit Total: 35 features**

---

## Prioritization Summary

**Total Features Analyzed: 176**

| Quadrant | Count | Percentage | Action |
|----------|-------|------------|--------|
| Quick Wins (High Impact, Low Effort) | 45 | 26% | **Implement immediately for MVP** |
| Big Bets (High Impact, High Effort) | 62 | 35% | **Plan strategically, phase if needed** |
| Low Priority (Low Impact, Low Effort) | 34 | 19% | **Consider if time allows, post-MVP** |
| Avoid/Revisit (Low Impact, High Effort) | 35 | 20% | **Eliminate from MVP, revisit later** |

---

## MVP Scope Recommendation

### Phase 1: MVP Launch (Quick Wins + Critical Big Bets)

**Quick Wins (All 45)** + **Big Bets (Core 40 of 62)** = **85 features**

**Critical Big Bets for MVP (40 features):**
- Homepage with maker spotlight
- Search bar with filters (category, values, price)
- Sort options
- Image carousel and zoom
- Comprehensive specifications
- Customer reviews with photo filtering
- Shipping calculator and delivery estimate
- Apple Pay integration
- Maker profile pages with process photos/video
- Follow maker feature
- Instagram feed integration
- Maker directory
- Shopping cart with calculations
- Shipping cost calculator in cart
- Multi-step checkout flow
- Address autofill
- Stripe payment processing
- Order confirmation and tracking

**Deferred Big Bets for Phase 2 (22 features):**
- Review sorting (Most Helpful)
- Maker response to reviews (moderation workflow)
- Full account system (keep guest checkout only for MVP)
- Saved addresses/payment methods
- Favorites/wishlist
- Order history
- Promo code system
- Tax calculation API (use flat rate or manual for MVP)
- Advanced review filtering
- Instagram API integration (use static embed initially)

### Phase 2: Post-Launch Enhancements

**Low Priority features (34)** + **Deferred Big Bets (22)** = **56 features**

### Phase 3+: Future Innovation

**Avoid/Revisit features (35)** - Reevaluate based on user feedback and analytics after launch

---

## Feature Prioritization Rationale

### Research-Driven Decisions

**Quick Wins prioritization based on:**
- Direct quotes from Olivia Carter interview
- Problem statements (trust, mobile friction, information gaps, emotional connection)
- Task flows showing critical conversion paths
- Low implementation complexity (standard patterns)

**Big Bets inclusion based on:**
- Core to value proposition (maker-first platform, authenticity verification)
- Addresses multiple pain points simultaneously (e.g., Apple Pay solves mobile friction + reduces checkout time)
- Competitive analysis shows these as table stakes for e-commerce
- User flows depend on these features

**Low Priority deferral based on:**
- Convenience enhancements, not blockers
- User research didn't explicitly request these
- Can be added post-launch without disrupting core experience

**Avoid/Revisit elimination based on:**
- No evidence in user research of need
- High complexity doesn't justify unclear benefit
- Alternative simpler solutions exist (e.g., verified badge vs. complex seller rating system)
- Out of scope for web-first MVP (mobile app, push notifications)

---

## Next Steps

1. ✅ **Feature List Complete** (176 features)
2. ✅ **Prioritization Matrix Complete** (85 for MVP, 56 Phase 2, 35 Future)
3. ⏩ **Wireframes (Phase 05)** - Design 85 MVP features across 4 core screens
4. ⏩ **Component Library** - Build reusable components for Quick Wins
5. ⏩ **Prototype (Phase 06)** - Implement core user flows with MVP features

---

## Related Documents

- **Feature List:** [feature_list.md](./feature_list.md)
- **User Flows:** [user_flows_documentation.md](../user_flows/user_flows_documentation.md)
- **Sitemap:** [sitemap_artisancrafts.md](../information_architecture/sitemap_artisancrafts.md)
- **Problem Statements:** [Problem_Statements_ArtisanCrafts.md](../../03_Define/problem_statements/Problem_Statements_ArtisanCrafts.md)

---

**Status:** ✅ Complete - MVP Scope Defined (85 Features)  
**Created:** December 18, 2025  
**Version:** 1.0
