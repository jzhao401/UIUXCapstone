# Wireframe Planning Document: ArtisanCrafts Platform
**UI/UX Capstone Project - Phase 05: Design**

**Created By:** Jim Zhao  
**Date:** December 18, 2025  
**Status:** 🔵 In Progress - Ready for Lo-Fi Wireframe Creation

---

## Document Purpose

This wireframe planning document translates research insights, problem statements, personas, feature prioritization, and success metrics into a structured blueprint for lo-fi wireframe creation. It defines exactly what components, features, and content belong on each of the 4 core screens (both desktop and mobile), grounded in user needs and measurable success criteria.

---

## Step 1: Key Screen Selection

Based on the project brief constraint (4 responsive screens), user research findings, business goals, and feature prioritization matrix (85 MVP features), the following screens provide maximum value coverage:

### Selected Screens

1. **Homepage / Product Discovery**
2. **Product Detail Page (PDP)**
3. **Artisan Profile & Process Page**
4. **Shopping Cart / Checkout Flow**

### Screen Selection Rationale

| Screen | User Goals Addressed | Success Metrics Tied | MVP Features Included |
|--------|---------------------|---------------------|----------------------|
| **Homepage** | Quick discovery, trust building, emotional connection from entry | Homepage bounce rate <40%, Homepage to product page >70%, Gift guide engagement >40% | 8 Quick Wins features (maker spotlight, trust signals, gift guides, browse paths) |
| **Product Detail** | Informed purchase decisions, trust verification, mobile checkout | Add to cart rate >15%, Product to purchase >10%, Time to decision <5 min | 12 Quick Wins + 14 Big Bets (comprehensive specs, reviews, shipping calculator, Apple Pay) |
| **Artisan Profile** | Emotional connection to makers, authenticity validation, repeat purchase setup | Maker profile visit rate >60%, Process content engagement >70%, Follow maker rate >30% | 6 Quick Wins + 11 Big Bets (process photos/video, Instagram feed, shop this maker grid) |
| **Cart/Checkout** | Seamless mobile purchase completion, no surprise costs, trust during payment | Cart abandonment <40%, Checkout completion <3 min (guest), Apple Pay usage >50% mobile | 10 Quick Wins + 22 Big Bets (Apple Pay, guest checkout, shipping calculator, multi-step form) |

---

## Step 2: Insights from Previous Research

### From Persona (Olivia Carter)

**Critical User Needs:**
1. **Trust & Authenticity:** Needs quick verification that products are genuinely handmade with transparent maker information
   - Currently spends 20+ minutes cross-referencing social media, reviews, and policies
   - Target: Reduce verification time to <5 minutes

2. **Mobile-First Experience:** 70% of browsing happens on mobile; requires seamless mobile UX
   - Current pain point: Clunky mobile checkouts cause immediate cart abandonment
   - Target: >90% mobile checkout completion rate

3. **Emotional Connection:** Wants to learn maker stories, processes, and values to feel connected
   - Current gap: Generic or missing maker stories reduce emotional investment
   - Target: >60% of users visit maker profile, >30% follow makers

4. **Informed Decisions:** Needs comprehensive upfront information (specs, materials, shipping, pricing transparency)
   - Current pain point: Missing specs create purchase hesitation and cart abandonment
   - Target: Information completeness score >4.5/5.0, <5% cart abandonment due to "Need more info"

5. **Values-Aligned Shopping:** Needs to filter by sustainability, ethics, and support practices
   - Current gap: Unclear which products meet ethical criteria
   - Target: >70% engagement with values-based filtering

### From Problem Statements

**Problem 1: Trust & Authenticity Verification**
- **Problem:** Ethical gift buyers need to quickly verify products are genuinely handmade because they've been deceived by fake handmade claims and want confidence their purchases support real makers
- **Success Metric:** Time to verify authenticity <5 minutes (from 20+ min baseline)
- **Wireframe Implications:** 
  - Verified maker badges prominent on all maker mentions
  - Customer reviews with photos prioritized
  - Maker profile links easily accessible from product pages
  - Trust signals bar on homepage (100% handmade, verified artisans)

**Problem 2: Mobile Checkout Friction**
- **Problem:** Values-driven consumers shopping on mobile need to complete purchases quickly without friction or forced account creation because 70% of browsing happens on phones and they want convenience
- **Success Metric:** Mobile cart abandonment <40%, Apple Pay usage >50% mobile, checkout completion time <30 sec (Apple Pay) or <3 min (guest)
- **Wireframe Implications:**
  - Apple Pay button as primary CTA, equal visual weight to standard checkout
  - Guest checkout prominent, no forced account creation
  - Sticky Add to Cart button on mobile product pages
  - Shipping calculator in cart before checkout flow begins
  - Single-column vertical flow on mobile (no left-right panning)

**Problem 3: Informed Purchase Decisions**
- **Problem:** Conscious consumers need comprehensive product information upfront (dimensions, materials, care, shipping, maker compensation) because they make thoughtful values-aligned purchasing decisions
- **Success Metric:** Information completeness score >4.5/5.0, time to find product specifications <30 seconds
- **Wireframe Implications:**
  - Comprehensive specifications section on product page (dimensions, materials, weight, care, safety)
  - Shipping calculator with delivery estimate on product page and cart
  - Maker processing time clearly stated
  - Values badges visible (Sustainable, Local, Women-Owned)
  - Return policy easily accessible

**Problem 4: Emotional Connection to Makers**
- **Problem:** Ethical shoppers seeking meaningful purchases need to learn about artisans' stories, processes, and values in an authentic format because human connection to makers is a primary reason they choose handmade
- **Success Metric:** Maker profile visit rate >60%, process content engagement >70%, emotional connection score >4.0/5.0
- **Wireframe Implications:**
  - Maker spotlight hero on homepage
  - Maker snippet card on product pages (face photo, 2-3 sentence story, link to profile)
  - Dedicated artisan profile pages with first-person bios
  - Process photo/video section showing "How I Make It"
  - Instagram feed integration on maker profiles
  - "Shop This Maker" product grids

### From Feature Prioritization Matrix

**MVP Scope: 85 Features**
- **Quick Wins (All 45):** High impact, low effort features implemented immediately
- **Big Bets (40 of 62):** Core high-impact features requiring investment, strategically phased

**Quick Wins by Screen:**
- **Homepage:** 8 features (maker spotlight, trust bar, browse paths, gift guides, featured products, values filtering)
- **Product Detail:** 12 features (maker snippet, verified badge, sticky Add to Cart, specs, reviews, Apple Pay, values badges)
- **Artisan Profile:** 6 features (maker bio, verified badge, shop this maker grid, hero workspace image)
- **Cart/Checkout:** 10 features (cart summary, guest checkout, order total, Apple Pay, progress indicator, confirmation)

**Big Bets by Screen:**
- **Homepage:** 7 features (hero carousel, search bar, filters, sort options, dynamic content)
- **Product Detail:** 14 features (image carousel with zoom, comprehensive specs, customer reviews with filtering, shipping calculator, delivery estimate, Apple Pay integration)
- **Artisan Profile:** 11 features (full profile layout, follow feature, process photos/video, values section, Instagram feed, maker directory)
- **Cart/Checkout:** 22 features (shipping calculator, tax estimate, multi-step checkout, address autocomplete, real-time validation, Stripe integration, order tracking)

### From Success Metrics

**Pre-Launch Validation Targets (Usability Testing - Phase 07):**
- ✅ Task completion rate: >85% across all core tasks
- ✅ Time to verify authenticity: <5 minutes
- ✅ Mobile checkout completion: >90%
- ✅ SUS score: >80/100
- ✅ Information completeness: >4.5/5.0
- ✅ Emotional connection: >4.0/5.0

**Launch Targets (Behavioral Metrics - Post-Launch):**
- ✅ Overall conversion rate: >3%
- ✅ Mobile cart abandonment: <40%
- ✅ Maker profile visit rate: >60%
- ✅ Apple Pay adoption (mobile): >50%
- ✅ Add to cart rate: >15%
- ✅ Process content engagement: >70%

---

## Step 3: Wireframe Planning Table

### Screen 1: Homepage / Product Discovery

| Component/Section | User Goal/Task | Key Features | Visual Priority | Related Success Metrics |
|------------------|----------------|--------------|-----------------|------------------------|
| **Header (Sticky)** | Quick access to core functions | Logo, Search bar, Cart icon (item count badge), Account icon | HIGH | N/A (Always visible) |
| **Hero: Maker Spotlight** | Immediate emotional connection, trust building | Maker photo, 2-sentence story hook, "Shop Their Work" CTA, rotation indicators | HIGH | Homepage bounce rate <40%, Maker profile visit rate >60% |
| **Trust Signals Bar** | Instant credibility establishment | "100% Authentic Handmade", "Verified Artisans", "Direct Maker Support" icons/text | HIGH | Trust confidence score >4.0/5.0 |
| **Primary Navigation** | Maker-first discovery (differentiator) | "Browse by Maker" button (primary CTA), "Browse by Category" button (secondary) | HIGH | "Browse by Maker" click rate >30% |
| **Gift Guide Tiles** | Occasion-based browsing for gift shoppers | 3-5 curated tiles (Birthday, Housewarming, Self-Care) with images and labels | HIGH | Gift guide engagement >40% |
| **Featured Products Grid** | Quick product browsing with maker connection | Product cards (image, maker face overlay, product name, price, maker name) | MEDIUM | Featured products CTR >20%, Homepage to product page >70% |
| **How It Works** | Reduce uncertainty about platform process | 3-step explainer (Discover Makers, Shop Authentic, Support Artisans) with icons | MEDIUM | N/A (Educational, reduces bounce) |
| **Values Filter Bar** | Enable values-aligned discovery | Filter badges (Sustainable, Women-Owned, Local, Zero Waste) | MEDIUM | Values filter engagement (Phase 2 metric) |
| **Footer** | Access to support, legal, social | Links: About, FAQ, Contact, Policies, Social media icons | LOW | N/A (Standard e-commerce) |

**Mobile-Specific Notes:**
- Hero: Full-width, 60% viewport height
- Gift guide tiles: Horizontal scroll (3 visible, more off-screen)
- Featured products: 2-column grid
- All CTAs: Min 44x44px touch targets

**Desktop-Specific Notes:**
- Hero: Full-width with maker photo left, story + CTA right
- Gift guide tiles: All visible (no scrolling), 4-5 across
- Featured products: 4-column grid
- Hover states reveal quick-add and maker info overlay

---

### Screen 2: Product Detail Page (PDP)

| Component/Section | User Goal/Task | Key Features | Visual Priority | Related Success Metrics |
|------------------|----------------|--------------|-----------------|------------------------|
| **Sticky Header** | Persistent navigation | Logo, Search, Cart (with count), Back button | HIGH | N/A |
| **Image Gallery** | Visual assessment of quality, details | 5-8 product photos, swipe/tap navigation, zoom on tap, dot indicators | HIGH | Image carousel engagement >80% |
| **Quick Info Bar** | Essential purchase info always visible | Product title, Price, Maker name (clickable), Verified badge, In-stock status | HIGH | N/A (Always visible on scroll) |
| **Maker Snippet Card** | Emotional connection before purchase | Maker face photo (60px circle), 2-3 sentence first-person story, "Meet [Name]" link | HIGH | Maker profile visit rate >60%, Maker snippet click rate >30% |
| **Specifications** | Informed decision-making | Dimensions, Materials, Weight, Care instructions, Safety info (accordion on mobile) | HIGH | Time to find specs <30 sec, Information completeness >4.5/5.0 |
| **Add to Cart CTA** | Primary conversion action | Quantity selector, Add to Cart button (sticky bottom on mobile) | HIGH | Add to cart rate >15% |
| **Apple Pay Button** | One-tap mobile checkout | Standard Apple Pay button styling, equal prominence to Add to Cart | HIGH | Apple Pay usage >50% mobile |
| **Values Badges** | Trust signals and values alignment | Icons/badges (Sustainable, Handmade in Portland, Women-Owned) | MEDIUM | Trust confidence score >4.0/5.0 |
| **Shipping & Delivery** | Set expectations, reduce anxiety | Maker processing time note, Shipping calculator (enter ZIP), Delivery estimate | MEDIUM | Shipping calculator usage >70%, Delivery estimate clarity |
| **Customer Reviews** | Social proof and trust building | Star rating, review count, photo reviews prioritized, filter/sort options | MEDIUM | Review section engagement >60%, Review photo CTR >50% |
| **Return Policy Link** | Build confidence in purchase | Link to return policy modal or page | LOW | N/A (Reduces anxiety) |
| **More from This Maker** | Cross-sell and maker loyalty | 4-6 product cards from same maker | MEDIUM | "More from This Maker" click rate >40% |
| **Recently Viewed** | Personalized browsing continuity | 4-6 products user recently viewed (cookie-based) | LOW | N/A (Convenience feature) |

**Mobile-Specific Notes:**
- Image gallery: Full-width, swipeable carousel
- Quick info bar: Sticky on scroll
- Maker card: Full-width card, above specs
- Add to Cart: Sticky bottom bar (56px height)
- Specs: Accordion (headline specs visible, tap to expand)
- Reviews: Vertical stack, load more pattern

**Desktop-Specific Notes:**
- Image gallery: Left column (60% width), thumbnail strip below main image
- Product info: Right column (40% width), sticky sidebar
- Maker card: Within sidebar, above specs
- Add to Cart + Apple Pay: In sidebar, always visible
- Specs: Always expanded, no accordion needed
- Reviews: Below gallery, full-width section, filter/sort UI prominent

---

### Screen 3: Artisan Profile & Process Page

| Component/Section | User Goal/Task | Key Features | Visual Priority | Related Success Metrics |
|------------------|----------------|--------------|-----------------|------------------------|
| **Hero Image** | Authentic human connection | Maker in their workspace (not studio portrait), full-width, 60-80% viewport height | HIGH | Emotional connection score >4.0/5.0 |
| **Maker Header** | Essential maker information | Name, Location, Specialty tags, Verified badge | HIGH | N/A (Identity establishment) |
| **Follow CTAs** | Enable relationship for repeat purchases | "Follow on Instagram" button, "Get Email Updates" button | HIGH | Maker follow rate >30% |
| **Bio (First-Person)** | Personal connection through authentic voice | 200-300 word first-person story (origin, inspiration, values) | HIGH | Time to learn maker story <2 min |
| **"How I Make It" Section** | Validate handmade authenticity through transparency | 4-6 process photos (or video), captions explaining steps, "Behind the Scenes" framing | HIGH | Process content engagement >70%, Video completion rate >60% |
| **Values & Practices** | Transparency on ethics and sustainability | 3 cards: Materials Sourcing, Sustainability Efforts, Community Giving (icons + text) | MEDIUM | Perceived authenticity >80% agree |
| **Shop This Maker Grid** | Easy path to purchase after emotional connection | Product grid filtered to this maker (2-col mobile, 4-col desktop), "Shop All" CTA | HIGH | Maker profile to purchase rate >25%, "Shop This Maker" click >50% |
| **Customer Love** | Social proof for maker specifically | Reviews mentioning this maker, star rating for maker's products | MEDIUM | Trust confidence score >4.0/5.0 |
| **Instagram Feed** | Ongoing engagement and social proof | Recent Instagram posts (4-6 visible), "Follow on Instagram" CTA | MEDIUM | Instagram feed engagement >15% |
| **Contact Maker** | Direct communication option | "Send a Message" button or email link | LOW | N/A (Optional feature) |

**Mobile-Specific Notes:**
- Hero: Full-width, 60% viewport height
- Follow CTAs: Stacked buttons, before bio
- Bio: Full-width text, 3-4 paragraphs
- Process photos: Horizontal scroll gallery (4-6 images)
- Values cards: Stacked vertically
- Shop This Maker: 2-column grid

**Desktop-Specific Notes:**
- Hero: Full-width, 80% viewport height
- Bio + Follow: Left column (40% width)
- Process photos: Right column grid (2x3) or video embed
- Values cards: Horizontal layout (3 across)
- Shop This Maker: 4-column grid

---

### Screen 4: Shopping Cart / Checkout Flow

| Component/Section | User Goal/Task | Key Features | Visual Priority | Related Success Metrics |
|------------------|----------------|--------------|-----------------|------------------------|
| **Cart Header** | Context and navigation | "Your Cart" title, Continue Shopping link, Item count | HIGH | N/A |
| **Cart Item Cards** | Review cart contents | Product thumbnail (80px), Title, Maker name, Price, Quantity adjuster (+/-), Remove button | HIGH | N/A (Standard cart) |
| **Maker Processing Notes** | Set delivery expectations early | Text note per item: "Sarah will start your cutting board Dec 20" | MEDIUM | Delivery estimate clarity, Reduces anxiety |
| **Shipping Calculator** | Prevent surprise costs at checkout | ZIP code input, Calculate button, Shows delivery estimate + cost | HIGH | Shipping calculator usage >70%, Cart abandonment <40% |
| **Order Total Summary** | Transparent cost breakdown | Subtotal, Estimated Shipping, Estimated Tax, Order Total (bold/large) | HIGH | Cart to purchase conversion >60% |
| **Apple Pay CTA (Primary)** | One-tap mobile checkout (friction reducer) | Standard Apple Pay button (full-width mobile, 56px height), black styling | HIGH | Apple Pay usage >50% mobile, Checkout time <30 sec |
| **Guest Checkout CTA (Secondary)** | Allow purchase without account | "Checkout as Guest" button, below Apple Pay with "Or" divider | HIGH | Guest checkout rate >80% first-time buyers, Checkout completion >90% |
| **Optional Sign-In Link** | Offer convenience without forcing | Small link: "Already have an account? Sign in" | LOW | N/A (Optional path) |
| **Progress Indicator (Multi-Step)** | Wayfinding during checkout | Step indicator: Shipping → Payment → Review (1 of 3, 2 of 3, 3 of 3) | MEDIUM | Reduces checkout abandonment by clarity |
| **Shipping Form (Guest Path)** | Capture delivery information | Email, Address (autocomplete), Phone (optional), real-time validation | HIGH | Form error rate <5%, Checkout completion time <3 min |
| **Payment Form** | Secure payment capture | Credit card fields (Stripe), Billing address checkbox, Trust badges (SSL, Secure) | HIGH | Payment success rate >95%, Trust during checkout |
| **Order Review** | Final confidence check | All order details (items, shipping, payment last 4 digits, total), Editable sections, Maker-specific notes repeated | MEDIUM | Order review to completion >95% |
| **Place Order CTA** | Final conversion action | "Place Order - $127.50" button (full-width mobile, 56px, sticky), green/primary brand color | HIGH | Checkout completion rate >75% |
| **Order Confirmation** | Post-purchase reassurance | Order number, Confirmation message, Email confirmation text, Order details summary, Tracking link (when available) | HIGH | Customer satisfaction post-purchase |

**Mobile-Specific Notes (Guest Checkout Flow):**
1. **Cart Page:**
   - Item cards: Full-width, stacked vertically
   - Quantity adjusters: +/- buttons, min 44px
   - Shipping calculator: Full-width section
   - Total: Large font (20px), bold
   - Apple Pay: Primary CTA (56px height)
   - Guest Checkout: Secondary CTA below Apple Pay

2. **Shipping Form (Step 1 of 3):**
   - Progress indicator at top
   - Single-column vertical form
   - Autofill-friendly field attributes
   - Real-time validation (green checks)
   - Continue to Payment CTA (sticky bottom)

3. **Payment Form (Step 2 of 3):**
   - Progress indicator updated
   - Credit card fields (Stripe Elements)
   - Billing address checkbox
   - Trust badges below card fields
   - Continue to Review CTA (sticky bottom)

4. **Order Review (Step 3 of 3):**
   - Progress indicator updated
   - Order summary (items, addresses, total)
   - Editable sections (tap to return to step)
   - Maker notes repeated for confidence
   - Place Order CTA (sticky bottom, shows total)

5. **Order Confirmation:**
   - Order number (large, bold)
   - Success message
   - Email confirmation notification
   - Order details summary
   - Continue Shopping CTA

**Desktop-Specific Notes:**
- **Cart Page:** 
  - Cart items: Left column (60% width), table layout
  - Order summary: Right column (40% width), sticky sidebar
  - CTAs in sidebar (Apple Pay, Guest Checkout, Sign In)

- **Checkout Flow:**
  - Progress stepper at top (horizontal breadcrumb)
  - Two-column form layout (Shipping left, Payment right)
  - Order summary: Sticky right sidebar throughout
  - Place Order CTA: In right sidebar, always visible

---

## Step 4: Layout Considerations & Responsive Notes

### Screen 1: Homepage / Product Discovery

**Above-the-Fold Priority (Mobile - 667px viewport height):**
1. Header (logo, search, cart)
2. Hero: Maker spotlight (image + story hook)
3. Trust signals bar
4. Browse by Maker CTA (primary)
5. Gift guide tiles (3 visible, horizontal scroll)

**Scroll Behavior (Mobile):**
- Featured products grid starts after first scroll
- How It Works section mid-page
- Footer at bottom

**Above-the-Fold Priority (Desktop - 900px viewport height):**
1. Header
2. Hero: Maker spotlight (larger, more story)
3. Trust signals bar
4. Dual CTAs (Browse by Maker, Browse by Category)
5. Gift guide tiles (4-5 visible, no scroll)
6. Featured products grid (first 8 products visible)

**Mobile vs. Desktop Differences:**
- **Mobile:** Horizontal scroll for gift guides, 2-column product grid, stacked CTAs
- **Desktop:** All gift guides visible, 4-column product grid, side-by-side CTAs, hover states active

**Responsive Breakpoints:**
- Mobile: 375px (4-column grid, 16px margins)
- Desktop: 1440px (12-column grid, 80px margins)

---

### Screen 2: Product Detail Page (PDP)

**Above-the-Fold Priority (Mobile):**
1. Image carousel (first image visible, swipeable)
2. Quick info bar (title, price, maker, verified badge)
3. Maker snippet card (face photo, 2-3 sentence story)
4. Add to Cart button (sticky when scrolling)

**Scroll Behavior (Mobile):**
- Specifications section (accordion, headline specs always visible)
- Apple Pay button appears below Add to Cart
- Shipping calculator next
- Customer reviews (photos first)
- More from This Maker grid
- Recently viewed at bottom

**Above-the-Fold Priority (Desktop):**
1. Image gallery (left column, 60% width): Main image + thumbnail strip
2. Product info sidebar (right column, 40% width, sticky):
   - Title, price, maker, verified badge
   - Maker snippet card
   - Specifications (always expanded)
   - Add to Cart + Apple Pay
   - Shipping calculator

**Desktop Scroll Behavior:**
- Sidebar remains sticky during scroll
- Reviews section appears below image gallery (full-width)
- More from This Maker grid below reviews

**Mobile vs. Desktop Differences:**
- **Mobile:** Single-column vertical flow, sticky Add to Cart at bottom, accordion specs, vertical reviews
- **Desktop:** Two-column layout (gallery + sidebar), sticky sidebar, always-expanded specs, grid reviews with filters

**Responsive Breakpoints:**
- Mobile: 375px width, single column, sticky CTAs
- Desktop: 1440px width, 60/40 split (gallery/sidebar)

---

### Screen 3: Artisan Profile & Process Page

**Above-the-Fold Priority (Mobile):**
1. Hero image (maker in workspace, full-width)
2. Maker name, location, specialty
3. Follow CTAs (Instagram, Email)
4. First paragraph of bio

**Scroll Behavior (Mobile):**
- Full bio (200-300 words, 3-4 paragraphs)
- "How I Make It" section (horizontal scroll photo gallery)
- Values & Practices cards (stacked vertically)
- Shop This Maker grid (2-column)
- Customer reviews
- Instagram feed preview
- Contact options

**Above-the-Fold Priority (Desktop):**
1. Hero image (larger, 80% viewport height)
2. Maker name, location, specialty
3. Bio (left column, 40% width) + Follow CTAs
4. Process photos/video (right column, 60% width)

**Desktop Scroll Behavior:**
- Values & Practices cards (horizontal, 3 across)
- Shop This Maker grid (4-column, more products visible)
- Customer reviews (grid layout)
- Instagram feed (grid, 6 posts)

**Mobile vs. Desktop Differences:**
- **Mobile:** Full-width hero, stacked bio and process, horizontal scroll photo gallery, 2-column product grid
- **Desktop:** Larger hero, two-column layout (bio left, process right), grid photo layout, 4-column product grid

**Responsive Breakpoints:**
- Mobile: 375px, single column, horizontal scroll galleries
- Desktop: 1440px, two-column bio/process split, grid layouts

---

### Screen 4: Shopping Cart / Checkout Flow

**Above-the-Fold Priority (Mobile - Cart Page):**
1. Cart header (Your Cart, item count)
2. First cart item card (thumbnail, title, price, quantity)
3. Shipping calculator section
4. Order total (subtotal, shipping, tax, total)
5. Apple Pay button (primary CTA)

**Scroll Behavior (Mobile - Cart Page):**
- Additional cart items (if more than 1)
- Maker processing notes for each item
- Guest Checkout button (below Apple Pay)
- Optional Sign-In link

**Checkout Flow (Mobile - Multi-Step):**

**Step 1: Shipping Info (Above Fold):**
- Progress indicator (1 of 3)
- Email input
- Shipping address form (5-6 fields)
- Continue to Payment CTA (sticky bottom)

**Step 2: Payment Info (Above Fold):**
- Progress indicator (2 of 3)
- Credit card fields (Stripe)
- Billing address checkbox
- Trust badges
- Continue to Review CTA (sticky bottom)

**Step 3: Order Review (Above Fold):**
- Progress indicator (3 of 3)
- Order summary (items, addresses, total)
- Maker-specific notes
- Place Order CTA (sticky bottom, shows total)

**Order Confirmation (Above Fold):**
- Order number (large, bold)
- Success message
- Email confirmation notification
- Order details summary

**Desktop Layout Differences:**

**Cart Page:**
- Cart items: Left column table (60% width)
- Order summary: Right sticky sidebar (40% width)
- CTAs in sidebar (Apple Pay, Guest Checkout)

**Checkout Flow:**
- Progress stepper at top (horizontal)
- Two-column forms (Shipping left, Payment right)
- Order summary: Sticky right sidebar throughout all steps
- Place Order CTA: In sidebar, always visible

**Mobile vs. Desktop Differences:**
- **Mobile:** Single-column vertical flow, multi-step wizard (3 separate screens), sticky CTAs at bottom, progress indicator at top
- **Desktop:** Two-column layout (form left, summary right), single-page checkout (all steps on one long page with stepper), sticky sidebar summary

**Responsive Breakpoints:**
- Mobile: 375px, single column, wizard flow, sticky CTAs
- Desktop: 1440px, two-column (form/summary), single-page checkout

---

## Implementation Notes for Wireframe Creation

### Mobile-First Design Principles

1. **Touch Targets:** All interactive elements min 44x44px (Apple HIG standard)
2. **Thumb-Friendly Zone:** Primary CTAs within bottom 1/3 of screen for easy reach
3. **Vertical Scrolling:** Single-column layouts, no left-right panning except intentional carousels
4. **Sticky Elements:** Key CTAs (Add to Cart, Place Order) stick to bottom when scrolling
5. **Progressive Disclosure:** Use accordions for secondary information (specs, reviews) to reduce initial cognitive load

### Content Priority by User Need

**Trust-Building Elements (Always Prominent):**
- Verified maker badges
- Customer review ratings and photo count
- Trust signals (100% handmade, secure payment)
- Return policy access

**Efficiency Elements (Reduce Friction):**
- Apple Pay buttons (equal prominence to standard checkout)
- Guest checkout (no forced accounts)
- Shipping calculators (prevent surprise costs)
- Autofill-friendly forms
- Real-time validation

**Emotional Connection Elements (Drive Engagement):**
- Maker face photos (on product cards, profiles, snippets)
- First-person bios and stories
- Process photos/videos
- Instagram feed integration
- Follow maker CTAs

### Accessibility Considerations

1. **Color Contrast:** All text meets WCAG 2.1 AA (4.5:1 minimum for body text)
2. **Touch Targets:** 44x44px minimum for all tappable elements
3. **Form Labels:** All inputs have associated labels
4. **Focus Indicators:** Visible focus states for keyboard navigation
5. **Alt Text:** All images have descriptive alternatives (note in wireframes)
6. **Heading Hierarchy:** Logical H1-H6 structure (one H1 per page)

### Grid System

**Mobile (375px):**
- 4-column grid
- 16px side margins
- 16px gutters
- Content max-width: 343px

**Desktop (1440px):**
- 12-column grid
- 80px side margins
- 24px gutters
- Content max-width: 1280px

### Spacing System (8px Base Unit)

- **xs:** 8px (tight spacing within components)
- **sm:** 16px (spacing between related elements)
- **md:** 24px (spacing between component groups)
- **lg:** 40px (spacing between major sections)
- **xl:** 64px (spacing between hero and content, major breaks)

---

## Wireframe File Naming Convention

### Format
`wireframe_[screen]_[breakpoint]_v[version].[extension]`

### Examples
- `wireframe_homepage_mobile_v1.fig`
- `wireframe_homepage_desktop_v1.fig`
- `wireframe_pdp_mobile_v1.fig`
- `wireframe_pdp_desktop_v1.fig`
- `wireframe_artisan_profile_mobile_v1.fig`
- `wireframe_artisan_profile_desktop_v1.fig`
- `wireframe_cart_checkout_mobile_v1.fig`
- `wireframe_cart_checkout_desktop_v1.fig`

### Export Formats
- **Working Files:** Figma (.fig)
- **Documentation:** SVG (for README and presentations)
- **Archive:** PNG (for version history)

---

## Success Validation Checklist

Before moving to hi-fi mockups, validate wireframes against these criteria:

### User Goals Checklist

- [ ] **Trust Building:** Verified badges, reviews, maker profiles, trust signals all prominent
- [ ] **Mobile Optimization:** All screens work seamlessly on 375px width, thumb-friendly CTAs
- [ ] **Information Transparency:** Complete specs, shipping costs, delivery estimates upfront
- [ ] **Emotional Connection:** Maker stories, process content, follow CTAs clearly accessible
- [ ] **Friction Reduction:** Apple Pay, guest checkout, shipping calculator, minimal form fields

### Success Metrics Alignment

- [ ] **Homepage:** Maker spotlight hero, gift guides, browse paths support >70% homepage-to-product rate
- [ ] **Product Detail:** Comprehensive specs, reviews, shipping calculator support <5 min decision time
- [ ] **Artisan Profile:** Process content, bio, shop grid support >60% maker profile visit rate
- [ ] **Cart/Checkout:** Apple Pay, guest checkout, shipping calculator support <40% abandonment rate

### Feature Coverage (85 MVP Features)

- [ ] **Quick Wins (45):** All 45 Quick Win features included in wireframes
- [ ] **Big Bets (40):** 40 critical Big Bet features included (deferred 22 Big Bets to Phase 2)

### Accessibility Compliance

- [ ] Touch targets: 44x44px minimum
- [ ] Form labels: All inputs have labels
- [ ] Heading hierarchy: Logical structure
- [ ] Color contrast: Notes for WCAG AA compliance (validated in hi-fi)
- [ ] Focus states: Annotations for keyboard navigation

### Responsive Design

- [ ] Mobile wireframes: 375px width, single-column, vertical scroll, sticky CTAs
- [ ] Desktop wireframes: 1440px width, multi-column layouts, hover states, sidebar patterns
- [ ] Breakpoint consistency: Same content across devices, optimized layouts per breakpoint

---

## Next Steps

### Phase 05 Progression:
1. ✅ **Wireframe Planning Document** (Complete)
2. ⏩ **Lo-Fi Wireframes Creation** (Next)
   - Create wireframes in Figma for all 4 screens (mobile + desktop = 8 wireframe artboards)
   - Export SVG files for documentation
   - Document component inventory
3. ⏩ **Style Guide Development** (Following)
4. ⏩ **Hi-Fi Mockups** (Following)

### Wireframe Review Criteria:
- Do wireframes address all 4 problem statements?
- Are all 85 MVP features represented?
- Can users complete core tasks within success metric targets?
- Is mobile experience optimized (70% of traffic)?
- Are trust signals prominent throughout?

---

## Related Documents

- **Feature Prioritization Matrix:** [feature_prioritization_matrix.md](../../04_Ideate/feature_prioritization/feature_prioritization_matrix.md)
- **Success Metrics:** [success_metrics.md](../../04_Ideate/feature_prioritization/success_metrics.md)
- **Problem Statements:** [Problem_Statements_ArtisanCrafts.md](../../03_Define/problem_statements/Problem_Statements_ArtisanCrafts.md)
- **Persona:** [persona_olivia_carter_documentation.md](../../03_Define/personas/persona_olivia_carter_documentation.md)
- **Sketches:** [initial_sketches_process.md](../../04_Ideate/sketches/initial_sketches_process.md)
- **User Flows:** [user_flows_documentation.md](../../04_Ideate/user_flows/user_flows_documentation.md)

---

**Status:** 🔵 In Progress - Ready for Lo-Fi Wireframe Creation  
**Created:** December 18, 2025  
**Version:** 1.0
