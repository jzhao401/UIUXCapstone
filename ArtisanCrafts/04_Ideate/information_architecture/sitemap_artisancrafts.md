# Capstone Project: Creating an Initial Sitemap
**ArtisanCrafts Platform - Information Architecture**

**Created By:** Jim Zhao  
**Date:** December 18, 2025  
**Status:** ✅ Complete

---

## Step 1: Review Inputs

### Resources Collected and Referenced

**User Flow and Task Flow Diagrams:**
- User Flow 1: Discover and Purchase Handmade Product (Instagram → Homepage → Product → Checkout with trust verification)
- User Flow 2: Gift Discovery via Gift Guide (Homepage → Gift Guide → Product → Maker Profile → Purchase)
- Task Flow 1: Apply filters to find products (values-based filtering)
- Task Flow 2: Add item to cart from product page
- Task Flow 3: Calculate shipping cost before checkout
- Task Flow 4: Follow a maker for future updates
- Task Flow 5: Read and filter customer reviews
- Task Flow 6: Edit cart quantity before checkout

**Initial Screen Sketches:**
1. **Homepage/Product Discovery** - Maker spotlight, gift guides, featured products, browse CTAs, trust signals bar
2. **Product Detail Page** - Image gallery, specs, maker snippet card, reviews with photos, Apple Pay/Add to Cart CTAs
3. **Artisan Profile & Process** - Hero workspace image, bio, process photos/video, values & practices, shop this maker grid
4. **Cart & Checkout** - Cart summary with maker notes, shipping calculator, Apple Pay primary CTA, guest checkout option

**Persona Needs and Goals (Olivia Carter):**
- **Trust & Authenticity:** Verify products are genuinely handmade with transparent maker information (reduces 20+ min verification time)
- **Mobile-First Experience:** Seamless mobile UX for 70% of browsing activity
- **Emotional Connection:** Learn maker stories, processes, and values to feel connected beyond transaction
- **Informed Decisions:** Comprehensive product information (specs, materials, shipping, pricing transparency) upfront
- **Values-Aligned Shopping:** Filter by sustainability, ethics, local, women-owned

**User Interview Notes:**
- Primary discovery channel: Instagram → link-in-bio
- Research process: 20-30 minutes per purchase (photos, specs, reviews, maker verification)
- Pain points: Fake handmade skepticism, mobile checkout friction, missing specs, surprise shipping costs
- Trust builders: Customer reviews with photos, maker profiles with process content, social media verification
- Purchase motivators: Supporting makers directly, gift shopping for meaningful occasions

**Problem Statements:**
1. Ethical gift buyers need to quickly verify authenticity because they've been deceived by fake handmade claims
2. Values-driven mobile shoppers need frictionless checkout without forced accounts because 70% browse on phones
3. Conscious consumers need comprehensive product information upfront to justify premium pricing
4. Ethical shoppers need authentic maker stories to feel emotional connection beyond transaction

**Feature Ideas from Earlier Activities:**
- Maker spotlight hero section (Homepage)
- Trust signals bar (verified artisans, 100% handmade, direct support)
- Browse by Maker primary navigation (differentiator from Etsy)
- Gift guide tiles for occasion-based discovery
- Maker snippet cards on product pages with "Meet the Maker" link
- Apple Pay one-tap mobile checkout
- Guest checkout without forced account creation
- Shipping cost calculator in cart (before checkout)
- Customer reviews with photo filtering
- Maker profile with process photos/video
- Follow maker feature (email updates or Instagram)
- Values-based filtering (sustainable, local, women-owned)

---

## Step 2: Identify Core and Supporting Pages

### Core Pages (Primary User Flows - MVP Required)

**1. Homepage / Product Discovery**
- **Purpose:** Primary entry point; establish trust and brand values immediately
- **Key Features:** Maker spotlight hero, trust signals bar, browse by maker CTA, gift guide tiles, featured products grid
- **User Flow:** Entry → Discovery paths (maker-first, category, gift guides) → Product Detail
- **Why Core:** 100% of users enter here; sets brand tone; provides multiple discovery paths
- **Supporting Evidence:** User Flow 1 starts here; sketches show maker-first differentiation

**2. Product Detail Page**
- **Purpose:** Conversion page; provide ALL information needed for confident purchase decision
- **Key Features:** Image gallery, comprehensive specs, maker snippet card, reviews with photos, Apple Pay/Add to Cart CTAs, shipping calculator
- **User Flow:** Homepage/Category/Gift Guide → Product Detail → Cart OR Maker Profile (trust verification)
- **Why Core:** Critical conversion point; addresses information gaps and trust skepticism
- **Supporting Evidence:** User Flow 1 & 2 converge here; Task Flow 2 (add to cart) originates here; persona spends 20-30 min researching products

**3. Artisan Profile & Process Page**
- **Purpose:** Build emotional connection and validate handmade authenticity through maker storytelling
- **Key Features:** Hero workspace image, first-person bio, process photos/video, values & practices, shop this maker grid, follow CTAs
- **User Flow:** Product Detail → Maker Profile → Back to Product (trust established) → Purchase
- **Why Core:** Differentiates from competitors; addresses authenticity verification pain point; enables maker following for repeat purchases
- **Supporting Evidence:** User Flow 1 includes maker verification step; User Flow 2 emphasizes maker connection; persona quote: "The maker's story is one of the main reasons I shop handmade"

**4. Shopping Cart / Checkout Flow**
- **Purpose:** Seamless mobile purchase completion; prevent surprise costs and cart abandonment
- **Key Features:** Cart summary with maker notes, shipping calculator, Apple Pay primary CTA, guest checkout, multi-step flow (shipping → payment → review)
- **User Flow:** Product Detail → Add to Cart → Cart Summary → Checkout (Apple Pay or Guest) → Order Confirmation
- **Why Core:** Conversion critical; mobile friction here causes immediate abandonment
- **Supporting Evidence:** User Flow 1 ends here; Task Flow 3 (shipping calculator) prevents surprise costs; persona quote: "If the checkout doesn't work well on mobile, I'll get frustrated and abandon my cart"

### Supporting Pages (Enable Core Flows - MVP)

**5. Maker Directory**
- **Purpose:** Browse all artisans; supports maker-first discovery approach
- **Connects To:** Homepage "Browse by Maker" CTA → Maker Directory → Individual Maker Profiles
- **Why Supporting:** Enables primary discovery path but not sole entry point

**6. Category Pages (Product Catalog)**
- **Purpose:** Browse products by category with values filtering
- **Connects To:** Homepage "Shop by Category" → Category Page (filtered grid) → Product Detail
- **Why Supporting:** Alternative discovery path for users who prefer category browsing over maker-first

**7. Gift Guide Landing & Individual Guides**
- **Purpose:** Occasion-based curated collections; reduce decision fatigue for gift shoppers
- **Connects To:** Homepage Gift Guide Tiles → Individual Gift Guide → Product Detail
- **Why Supporting:** Critical for persona use case (gift shopping) but alternative path to product discovery

**8. Search Results Page**
- **Purpose:** Universal search across products, makers, and gift guides
- **Connects To:** Header Search Bar → Search Results (tabbed: Products, Makers, Guides) → Relevant Detail Page
- **Why Supporting:** Secondary discovery method; not primary navigation

### Tertiary Pages (Optional Features - Post-MVP or Footer Links)

**9. User Account Pages**
- Order History, Saved Addresses, Payment Methods, Favorites/Wishlist, Followed Makers, Account Settings
- **Why Tertiary:** Guest checkout available; account optional for convenience

**10. Static Informational Pages**
- About Us, How It Works, FAQ, Contact Us, Shipping & Returns Policy, Privacy Policy, Terms of Service
- **Why Tertiary:** Footer links; informational not transactional; support trust but not primary user goals

---

## Step 3: Group Pages by Purpose

### Navigation Groups (Content Categories)

**Group 1: Discovery & Browsing**
- **Purpose:** Multiple paths to product discovery
- **Pages:**
  - Homepage (entry point, multiple discovery paths)
  - Maker Directory (browse all artisans)
  - Category Pages (browse by product type: Home & Living, Kitchen & Dining, Art & Décor, Jewelry, Bath & Body)
  - Gift Guides Landing (browse by occasion)
    - Individual Gift Guides (Birthday, Housewarming, Wedding, Self-Care, Holiday, Under $50/$100)
  - Search Results (universal search)
- **Navigation Location:** Global header (Desktop: Browse by Maker, Shop by Category ▾, Gift Guides; Mobile: Bottom nav + Hamburger menu)

**Group 2: Product & Maker Details**
- **Purpose:** Deep content pages for decision-making
- **Pages:**
  - Product Detail Page (specifications, reviews, maker snippet, purchase CTAs)
  - Artisan Profile & Process Page (bio, workspace, process content, products by maker)
- **Navigation Location:** Accessed via discovery pages (not direct global nav); breadcrumbs for wayfinding

**Group 3: Order & Checkout**
- **Purpose:** Purchase flow from cart to confirmation
- **Pages:**
  - Shopping Cart Summary (line items, shipping calculator, checkout CTAs)
  - Checkout Flow:
    - Step 1: Shipping Information (email, address, shipping method)
    - Step 2: Payment Information (credit card, billing address)
    - Step 3: Order Review (final confirmation, editable sections)
  - Order Confirmation (order number, tracking, next steps)
- **Navigation Location:** Cart icon in global header; checkout flow is linear (no global nav access)

**Group 4: Account & Personalization** (Optional - Guest Checkout Available)
- **Purpose:** Saved information and preferences for returning customers
- **Pages:**
  - Order History & Order Detail
  - Saved Addresses
  - Payment Methods
  - Favorites/Wishlist (Saved Products + Followed Makers)
  - Account Settings (email preferences, profile info)
- **Navigation Location:** Account icon in global header (only if signed in); not required for purchase

**Group 5: Help & Information**
- **Purpose:** Support, legal, and educational content
- **Pages:**
  - About Us (our story, mission, team)
  - How It Works (for shoppers + for makers)
  - FAQ (ordering, shipping, returns, about handmade)
  - Contact Us (form, email, business hours)
  - Shipping & Returns Policy
  - Privacy Policy
  - Terms of Service
- **Navigation Location:** Footer links (secondary navigation)

---

## Step 4: Create a Sitemap

### Visual Sitemap (Hierarchical Structure)

```
ArtisanCrafts Platform
│
├── [CORE PAGE 1] Homepage (/)
│   │
│   ├── Components on Page:
│   │   ├── Hero: Maker Spotlight (rotating feature)
│   │   ├── Trust Signals Bar (verified artisans, 100% handmade, direct support)
│   │   ├── Primary CTAs: Browse by Maker | Shop by Category
│   │   ├── Gift Guides Section (tiles: Birthday, Housewarming, Wedding, Self-Care)
│   │   ├── Featured Products Grid (maker faces visible on cards)
│   │   ├── How It Works Explainer
│   │   ├── Instagram Feed Preview
│   │   └── Newsletter Signup
│   │
│   └── Links To:
│       ├── Maker Directory
│       ├── Category Pages
│       ├── Gift Guides
│       └── Product Detail Pages
│
├── [SUPPORTING] Maker Directory (/makers)
│   │
│   ├── Maker Grid (all artisans with photos and specialties)
│   ├── Filter by Specialty (Wood Worker, Ceramicist, Jewelry Maker, etc.)
│   ├── Filter by Location (Portland, Seattle, Denver, etc.)
│   ├── Search Makers (by name or specialty)
│   │
│   └── [CORE PAGE 3] Individual Maker Profile (/makers/[maker-slug])
│       │
│       ├── Components on Page:
│       │   ├── Hero: Maker in Workspace (full-width photo)
│       │   ├── Name, Location, Specialty Tags
│       │   ├── Follow CTAs (Instagram + Email Updates)
│       │   ├── Bio (first-person, 200-300 words)
│       │   ├── "How I Make It" Section (process photos + optional video)
│       │   ├── Values & Practices (materials sourcing, sustainability, giving back)
│       │   ├── Shop This Maker (product grid filtered to this artisan)
│       │   ├── Customer Reviews (mentioning this maker)
│       │   └── Instagram Feed Integration
│       │
│       └── Links To:
│           └── Product Detail Pages (this maker's products)
│
├── [SUPPORTING] Product Catalog (/shop)
│   │
│   ├── Category Pages:
│   │   ├── Home & Living (/shop/home-living)
│   │   ├── Kitchen & Dining (/shop/kitchen-dining)
│   │   ├── Art & Décor (/shop/art-decor)
│   │   ├── Jewelry & Accessories (/shop/jewelry-accessories)
│   │   └── Bath & Body (/shop/bath-body)
│   │
│   ├── Filter Panel (Values: Sustainable, Local, Women-Owned; Price; Materials)
│   ├── Sort Options (Newest, Price Low-High, Price High-Low, Popularity)
│   │
│   └── [CORE PAGE 2] Product Detail Page (/shop/[product-slug])
│       │
│       ├── Components on Page:
│       │   ├── Image Gallery (carousel with zoom, 5-8 photos)
│       │   ├── Product Title + Price
│       │   ├── Maker Snippet Card (photo + story + "Meet [Name]" link)
│       │   ├── Specifications Accordion (dimensions, materials, weight, care, safety)
│       │   ├── Values Badges (Sustainable, Handmade in Portland, Women-Owned)
│       │   ├── Add to Cart + Quantity Selector (sticky on mobile)
│       │   ├── Apple Pay Button (primary mobile CTA)
│       │   ├── Shipping Calculator (ZIP input for delivery estimate)
│       │   ├── Customer Reviews Section:
│       │   │   ├── Average Rating (4.8★) + Review Count (47)
│       │   │   ├── Filter: With Photos, Verified Purchases, Rating
│       │   │   ├── Sort: Most Recent, Most Helpful, Highest, Lowest
│       │   │   └── Photo Reviews Displayed First
│       │   ├── Related Products (More from This Maker + Similar Items)
│       │   └── Recently Viewed Products
│       │
│       └── Links To:
│           ├── Maker Profile (via snippet card "Meet [Name]" link)
│           └── Shopping Cart (via Add to Cart action)
│
├── [SUPPORTING] Gift Guides (/gifts)
│   │
│   ├── Gift Guide Landing (all occasions overview)
│   │
│   └── Individual Gift Guides:
│       ├── Birthday Gifts (/gifts/birthday)
│       ├── Housewarming Gifts (/gifts/housewarming)
│       ├── Wedding Gifts (/gifts/wedding)
│       ├── Self-Care Gifts (/gifts/self-care)
│       ├── Holiday Gifts (/gifts/holiday)
│       └── Gifts Under $50 / Under $100 (/gifts/under-50, /gifts/under-100)
│       │
│       └── Each Gift Guide Contains:
│           ├── Curated Product Collection (filtered by occasion)
│           ├── Category Filtering (optional: narrow within guide)
│           └── Links To: Product Detail Pages
│
├── [CORE PAGE 4] Shopping Cart (/cart)
│   │
│   ├── Components on Page:
│   │   ├── Cart Summary:
│   │   │   ├── Line Items (thumbnail, title, maker name, price, quantity +/-, remove)
│   │   │   ├── Maker Processing Time Notes (e.g., "Sarah will start Dec 20")
│   │   │   ├── Subtotal
│   │   ├── Shipping Calculator (ZIP input → shows cost + delivery estimate)
│   │   ├── Order Total Breakdown (Subtotal + Shipping + Tax = Total)
│   │   ├── Promo Code Field (optional, expandable)
│   │   └── Checkout CTAs:
│   │       ├── Apple Pay Button (primary, full-width mobile)
│   │       ├── Guest Checkout Button (secondary)
│   │       └── Sign In Link (tertiary, optional)
│   │
│   └── Links To: Checkout Flow
│
├── [CORE PAGE 4 CONTINUED] Checkout Flow (/checkout)
│   │
│   ├── Step 1: Shipping Information (/checkout/shipping)
│   │   ├── Email + Shipping Address Form (auto-fill friendly)
│   │   ├── Real-time Validation (green checks as fields complete)
│   │   ├── Shipping Method Selection (Standard / Express with costs and dates)
│   │   └── Progress Indicator: Step 1 of 3
│   │
│   ├── Step 2: Payment Information (/checkout/payment)
│   │   ├── Credit Card Form (Stripe integration)
│   │   ├── Billing Address (checkbox: same as shipping)
│   │   ├── Trust Badges (Secure Payment, SSL, Return Policy link)
│   │   └── Progress Indicator: Step 2 of 3
│   │
│   ├── Step 3: Order Review (/checkout/review)
│   │   ├── Full Order Summary (items, quantities, prices)
│   │   ├── Shipping Address Display (editable: click to change)
│   │   ├── Payment Method Display (last 4 digits, editable)
│   │   ├── Order Total (final)
│   │   ├── Maker-Specific Processing Notes (e.g., "Ships by Dec 28")
│   │   ├── Place Order CTA (sticky, shows total on button)
│   │   └── Progress Indicator: Step 3 of 3
│   │
│   └── Order Confirmation (/checkout/confirmation)
│       ├── Order Number
│       ├── Confirmation Message ("Your order is confirmed!")
│       ├── Delivery Estimate ("Arrives by Dec 28")
│       ├── Order Summary (items, shipping address, payment method)
│       ├── Next Steps (email confirmation sent, tracking link when shipped)
│       └── CTAs: Track Order, Continue Shopping, View Order History
│
├── [SUPPORTING] Search Results (/search?q=[query])
│   │
│   ├── Search Bar (global header, accessible from all pages)
│   ├── Results Tabs:
│   │   ├── Products Tab (matching product titles, descriptions, tags)
│   │   ├── Makers Tab (matching maker names, bios, specialties)
│   │   └── Gift Guides Tab (matching guide titles, descriptions)
│   ├── Filter Panel (same as /shop: values, price, category)
│   ├── Sort Options
│   │
│   └── Links To:
│       ├── Product Detail Pages
│       ├── Maker Profile Pages
│       └── Gift Guide Pages
│
├── [TERTIARY] User Account (/account) [Optional - Guest Checkout Available]
│   │
│   ├── Order History (/account/orders)
│   │   └── Order Detail (/account/orders/[order-id])
│   │       ├── Order Information (date, number, status)
│   │       ├── Items Purchased (with thumbnails)
│   │       ├── Shipping Address
│   │       ├── Payment Method (last 4 digits)
│   │       ├── Tracking Link (if shipped)
│   │       └── Download Invoice
│   │
│   ├── Saved Addresses (/account/addresses)
│   │   ├── Default Shipping Address
│   │   └── Add/Edit/Delete Addresses
│   │
│   ├── Payment Methods (/account/payment)
│   │   ├── Saved Credit Cards (last 4 digits)
│   │   └── Add/Edit/Delete Payment Methods
│   │
│   ├── Favorites / Wishlist (/account/favorites)
│   │   ├── Saved Products (grid with "Add to Cart" CTAs)
│   │   └── Followed Makers (grid with "Shop Their Work" CTAs)
│   │
│   └── Account Settings (/account/settings)
│       ├── Email Preferences (marketing emails, maker updates)
│       └── Profile Information (name, email, password change)
│
└── [TERTIARY] Static Content (Footer Links)
    │
    ├── About Us (/about)
    │   ├── Our Story (how ArtisanCrafts started)
    │   ├── Mission & Values (supporting makers, authenticity, sustainability)
    │   └── Meet the Team (founders/team members)
    │
    ├── How It Works (/how-it-works)
    │   ├── For Shoppers (how to browse, trust signals, checkout process)
    │   └── For Makers (how to join platform - waitlist form)
    │
    ├── FAQ (/faq)
    │   ├── Ordering & Payment (accepted payment methods, promo codes)
    │   ├── Shipping & Delivery (timelines, tracking, international)
    │   ├── Returns & Exchanges (policy, process, maker-specific timelines)
    │   └── About Handmade Products (variations, care, authenticity)
    │
    ├── Contact Us (/contact)
    │   ├── Contact Form (name, email, subject, message)
    │   ├── Email: support@artisancrafts.com
    │   ├── Business Hours
    │   └── FAQ link (for common questions)
    │
    ├── Shipping & Returns (/shipping-returns)
    │   ├── Shipping Policy (processing times, carriers, costs)
    │   ├── Return Policy (timeframe, conditions, process)
    │   └── Maker-Specific Timelines Explained
    │
    ├── Privacy Policy (/privacy)
    │   ├── Data Collection (what we collect, why)
    │   ├── Data Usage (how we use information)
    │   ├── Cookies Policy
    │   └── User Rights (access, deletion, opt-out)
    │
    └── Terms of Service (/terms)
        ├── User Responsibilities
        ├── Platform Rules
        ├── Intellectual Property
        └── Dispute Resolution
```

### Navigation Hierarchy Summary

**Global Header (Persistent on All Pages):**
- Logo (links to Homepage)
- Browse by Maker (links to Maker Directory)
- Shop by Category ▾ (dropdown: Home & Living, Kitchen & Dining, Art & Décor, Jewelry, Bath & Body)
- Gift Guides (links to Gift Guide Landing)
- Search Bar (opens Search Results)
- Cart Icon (links to Shopping Cart, badge shows item count)
- Account Icon (links to Account or Sign In)

**Mobile Bottom Navigation (Sticky):**
- Home (Homepage)
- Makers (Maker Directory)
- Gifts (Gift Guide Landing)
- Shop (Product Catalog with category dropdown)
- Account (Account pages or Sign In)

**Footer (Persistent on All Pages):**
- Column 1: Shop (Browse Makers, Shop by Category, Gift Guides, All Products)
- Column 2: Support (FAQ, Shipping & Returns, Contact Us, Track Order)
- Column 3: Company (About Us, How It Works, Become a Maker, Our Values)
- Column 4: Connect (Instagram icon, Email Newsletter Signup)
- Bottom Bar: © 2025 ArtisanCrafts, Privacy Policy, Terms of Service

---

## Step 5: Annotate and Refine (Optional)

### Annotations: Why This Structure Works

**Homepage Rationale:**
- **Maker Spotlight Hero:** Immediately establishes emotional connection and brand differentiation (not product-first like Etsy)
- **Trust Signals Bar:** Addresses authenticity skepticism upfront (verified artisans, 100% handmade, direct support)
- **Dual Primary CTAs:** "Browse by Maker" equal to "Shop by Category" reflects maker-first philosophy while accommodating category browsers
- **Gift Guides Prominence:** Primary persona use case (Olivia buys gifts); reduces decision fatigue with curated collections
- **Featured Products with Maker Faces:** Every product card shows maker photo to maintain human connection throughout browsing

**Product Detail Page Rationale:**
- **Maker Snippet Above Fold:** Emotional connection before specs; users can access full maker profile with 1 tap
- **Specifications Accordion:** Comprehensive info (dimensions, materials, care) addresses "missing specs" pain point; accordion prevents overwhelming
- **Apple Pay Primary CTA:** 70% mobile traffic + persona quote about mobile friction = one-tap checkout must be hero action
- **Reviews with Photo Filter:** Persona reads 10-20 reviews per purchase and prioritizes photo reviews; filter makes this instant
- **Shipping Calculator:** Prevents surprise costs (pain point); shows delivery estimate (critical for gift deadlines)

**Artisan Profile Page Rationale:**
- **Hero Workspace Image:** Authentic, not corporate headshot; validates handmade claim visually
- **First-Person Bio:** Maker's voice, not platform's marketing copy; builds personal connection
- **Process Section:** 4-6 photos or video showing how items are made; reduces 20-min external verification to <2 min on-site
- **Follow CTAs Above Fold:** Enables relationship-building for repeat purchases (persona behavior: follows trusted makers)
- **Shop This Maker:** Direct path from emotional connection to purchase; upsell opportunity

**Cart/Checkout Rationale:**
- **Shipping Calculator in Cart:** Addresses surprise costs pain point; users know total before entering checkout flow
- **Maker Processing Notes:** Sets expectations early (e.g., "Sarah starts Dec 20"); reduces delivery anxiety for gift shoppers
- **Apple Pay Primary, Guest Checkout Secondary:** Minimizes mobile friction; no forced account creation (persona abandons if forced)
- **Multi-Step Checkout:** 3 clear steps (Shipping → Payment → Review) with progress indicator; reduces mobile form fatigue vs. single-page scroll

**Maker Directory Rationale:**
- **Top-Level Navigation:** Maker-first philosophy requires equal prominence to categories; differentiates from competitors
- **Filter by Specialty + Location:** Values-aligned shopping (support local); specialty helps users find specific craft types
- **Grid with Photos:** Human faces build trust; users can browse makers before browsing products

**Gift Guides Rationale:**
- **Occasion-Based Organization:** Matches user mental model ("I need a housewarming gift" not "I need home décor")
- **Homepage Tiles:** Shortcut to decision-making; pre-filtered collections reduce overwhelm
- **Multiple Price Points:** Under $50/$100 guides accommodate budget constraints

**Search Results Tabbed Approach:**
- **Products, Makers, Gift Guides Tabs:** Universal search recognizes users may not know if they're seeking a product, a maker, or a curated collection
- **Filter Panel Consistent:** Same filtering UI across search, categories, and gift guides for learned interaction pattern

**Account Pages Optional:**
- **Guest Checkout Available:** Respects persona pain point (forced accounts cause abandonment)
- **Favorites/Wishlist Includes Followed Makers:** Relationship-building feature; users return for specific makers not just products
- **Order History → Re-order CTA:** Encourages repeat purchases from trusted makers

### Refinements Based on User Flows

**From User Flow 1 (Discover and Purchase):**
- ✅ Instagram discovery path accommodated: External social → Homepage entry point
- ✅ Trust verification loop included: Product → Maker Profile → Back to Product (breadcrumb or back button)
- ✅ Apple Pay path separate from guest checkout: Both options clearly differentiated on cart page

**From User Flow 2 (Gift Discovery):**
- ✅ Gift Guide → Product → Maker Profile → Purchase path fully supported
- ✅ "More from This Maker" on Product Detail Page enables upsell after emotional connection

**From Task Flow 3 (Shipping Calculator):**
- ✅ Calculator positioned in cart before checkout; prevents surprise at final step
- ✅ Delivery estimate shown (not just cost); addresses gift deadline anxiety

**From Task Flow 4 (Follow Maker):**
- ✅ Follow CTAs on Maker Profile above fold (don't require reading full bio first)
- ✅ Followed Makers accessible via Account → Favorites for future shopping

**From Task Flow 5 (Review Filtering):**
- ✅ Photo filter prioritized on Product Detail Page reviews section
- ✅ Sort options (Most Helpful, Most Recent) surface valuable reviews first

---

## Related Documents

- **User Flows & Task Flows:** [user_flows_documentation.md](../user_flows/user_flows_documentation.md)
- **Initial Sketches:** [initial_sketches_process.md](../sketches/initial_sketches_process.md)
- **Persona:** [persona_olivia_carter_documentation.md](../../03_Define/personas/persona_olivia_carter_documentation.md)
- **Problem Statements:** [Problem_Statements_ArtisanCrafts.md](../../03_Define/problem_statements/Problem_Statements_ArtisanCrafts.md)

---

**Status:** ✅ Complete - Sitemap Created per Template Structure  
**Last Updated:** December 18, 2025  
**Version:** 2.0 (Revised to match template format)
