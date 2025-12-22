# ArtisanCrafts Navigation Flow - Complete Reference
## Updated: December 20, 2025

---

## Visual Navigation Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                          HOMEPAGE (Entry)                           │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ Hero: Featured Maker → [Shop Their Work] ──────────┐         │  │
│  │                                                     │         │  │
│  │ Navigation CTAs:                                    ▼         │  │
│  │   [Browse by Maker] ────────────────────┐   Maker Profile    │  │
│  │   [Browse by Category] ──────────┐      │         │          │  │
│  │                                  │      │    [View Products] │  │
│  │ Gift Guides:                     │      │         │          │  │
│  │   [Birthday] [Housewarming] ─────┼──────┤         │          │  │
│  │   [Self-Care] [New Home]         │      │         │          │  │
│  │                                  ▼      ▼         ▼          │  │
│  │ Featured Products (8 cards) ───> Product Listing Page (PLP) │  │
│  │     │                                    │                   │  │
│  │     └────────────────────────────────────┤                   │  │
│  │                                          │                   │  │
│  │ How It Works (3 steps)                   │                   │  │
│  │ Our Commitment (4 values)                │                   │  │
│  └──────────────────────────────────────────┼───────────────────┘  │
└─────────────────────────────────────────────┼──────────────────────┘
                                              │
                        ┌─────────────────────┴──────────────────────┐
                        │                                            │
            ┌───────────▼───────────┐                    ┌───────────▼──────────┐
            │  PRODUCT LISTING PAGE │                    │  PRODUCT DETAIL PAGE │
            │        (PLP)          │                    │        (PDP)         │
            │  ┌─────────────────┐  │                    │  ┌────────────────┐  │
            │  │ Filters:        │  │                    │  │ Image Gallery  │  │
            │  │ • Category      │  │                    │  │ Product Info   │  │
            │  │ • Price Range   │  │                    │  │ Maker Snippet  │  │
            │  │ • Maker         │  │                    │  │   ├─ Photo    │  │
            │  │ • Values        │  │                    │  │   ├─ Bio      │  │
            │  │ • Availability  │  │                    │  │   └─ [Profile]│  │
            │  └─────────────────┘  │                    │  │ Reviews        │  │
            │  ┌─────────────────┐  │                    │  │ Specs          │  │
            │  │ Product Grid    │──┼────────────────────┤  │                │  │
            │  │ (4 cols × rows) │  │                    │  └────────────────┘  │
            │  │ [12+ products]  │  │                    │  [Add to Cart]       │  │
            │  └─────────────────┘  │                    │         │            │
            │  [Pagination]         │                    │         │            │
            └───────────────────────┘                    └─────────┼────────────┘
                                                                   │
                                                      ┌────────────▼────────────┐
                                                      │   SHOPPING CART         │
                                                      │  ┌──────────────────┐   │
                                                      │  │ Cart Items       │   │
                                                      │  │ Order Summary    │   │
                                                      │  │ Shipping Calc    │   │
                                                      │  └──────────────────┘   │
                                                      │  [Checkout] (Phase 2)   │
                                                      └─────────────────────────┘
```

---

## Button Destination Matrix

### Homepage Buttons

| Button/Link | Destination | Filter Applied | Notes |
|-------------|-------------|----------------|-------|
| **Hero CTA:** "Shop Their Work" | Maker Profile | N/A | Featured maker page |
| **"Browse by Maker"** | PLP | Maker dropdown active | Opens maker filter |
| **"Browse by Category"** | PLP | Category sidebar active | Shows all categories |
| **Gift Guide: Birthday** | PLP | Collection: "birthday" | Tagged products |
| **Gift Guide: Housewarming** | PLP | Collection: "housewarming" | Tagged products |
| **Gift Guide: Self-Care** | PLP | Collection: "self-care" | Tagged products |
| **Gift Guide: New Home** | PLP | Collection: "new-home" | Tagged products |
| **Product Card (any)** | PDP | N/A | Specific product page |
| **Search bar** | PLP | Search query active | Keyword search |

### PLP (Product Listing Page) Interactions

| Element | Destination | Action | Notes |
|---------|-------------|--------|-------|
| **Breadcrumb: "Home"** | Homepage | Navigate back | Standard breadcrumb |
| **Product Card (any)** | PDP | View product | Click anywhere on card |
| **Wishlist ♡ icon** | Wishlist (future) | Add/remove | Icon only, no navigate |
| **Filter: Category checkbox** | PLP (refresh) | Apply category filter | Updates grid |
| **Filter: Maker checkbox** | PLP (refresh) | Apply maker filter | Updates grid |
| **Filter: Values checkbox** | PLP (refresh) | Apply value tag filter | Future feature |
| **Filter Chip: [X]** | PLP (refresh) | Remove filter | Clears that filter |
| **"Clear All" button** | PLP (refresh) | Remove all filters | Resets to default |
| **"Apply Filters" (mobile)** | PLP | Close modal, apply | Bottom sheet dismiss |
| **Sort dropdown** | PLP (refresh) | Re-sort grid | Featured/Price/New |
| **Pagination: Next** | PLP (page 2) | Load next page | Server-side pagination |

### PDP (Product Detail Page) Interactions

| Element | Destination | Action | Notes |
|---------|-------------|--------|-------|
| **Breadcrumb: Category** | PLP | Category filter active | Back to category |
| **Maker Photo/Name** | Maker Profile | View maker page | Inline snippet link |
| **"View Maker Profile"** | Maker Profile | Full maker bio | Explicit CTA |
| **"Add to Cart"** | Shopping Cart | Add item, navigate | Primary CTA |
| **"Add to Wishlist" ♡** | Wishlist (future) | Save item | Icon only |
| **"More from Maker"** | PLP | Maker filter active | Related products |
| **Review "Read More"** | PDP (expanded) | Expand review | Inline expand |
| **"Write a Review"** | Review form | Open modal | Future feature |

### Maker Profile Interactions

| Element | Destination | Action | Notes |
|---------|-------------|--------|-------|
| **"View All Products"** | PLP | Maker filter active | Show maker's products |
| **Product Card (any)** | PDP | View product | Specific product |
| **"Follow Maker"** | Profile (updated) | Follow/unfollow | Future feature |
| **Process Photo** | Lightbox | View full image | Modal overlay |
| **Instagram Feed** | Instagram | External link | Opens new tab |

### Shopping Cart Interactions

| Element | Destination | Action | Notes |
|---------|-------------|--------|-------|
| **"Continue Shopping"** | Previous page | Navigate back | Back button |
| **Product thumbnail** | PDP | View product | Quick edit |
| **"Remove" link** | Cart (refresh) | Delete item | Updates cart |
| **Quantity +/-** | Cart (refresh) | Update quantity | Inline update |
| **"Apply Coupon"** | Cart (refresh) | Apply discount | Validates code |
| **"Checkout"** | Checkout (Phase 2) | Begin checkout | Primary CTA |
| **"Guest Checkout"** | Checkout | Skip login | Alternative path |

---

## User Journey Scenarios

### **Scenario 1: Browse by Category (Jewelry)**

```
1. Homepage
   └─> Click "Browse by Category"
       └─> PLP opens with category sidebar
           └─> Click "Jewelry" checkbox
               └─> Grid shows jewelry products
                   └─> Click product card
                       └─> PDP (Silver Earrings)
                           └─> Click "Add to Cart"
                               └─> Shopping Cart
```

**Screens touched:** Homepage → PLP → PDP → Cart (4 screens)

---

### **Scenario 2: Browse by Maker (Featured Maker from Hero)**

```
1. Homepage
   └─> Click "Shop Their Work" (Hero CTA)
       └─> Maker Profile (Sarah Martinez)
           └─> Scroll to "Products by This Maker"
               └─> Click product card
                   └─> PDP (Handcrafted Bowl)
                       └─> Click "Add to Cart"
                           └─> Shopping Cart
```

**Screens touched:** Homepage → Maker Profile → PDP → Cart (4 screens)

---

### **Scenario 3: Gift Guide (Birthday Gifts)**

```
1. Homepage
   └─> Click "Birthday Gifts" card
       └─> PLP with "birthday" collection filter
           └─> Browse grid, apply price filter ($50-$100)
               └─> Click product card
                   └─> PDP (Ceramic Vase)
                       └─> Click maker snippet
                           └─> Maker Profile
                               └─> Click "View All Products"
                                   └─> PLP (maker filtered)
```

**Screens touched:** Homepage → PLP → PDP → Maker Profile → PLP (5 screens)

---

### **Scenario 4: Search Flow**

```
1. Homepage
   └─> Type "handmade jewelry" in search
       └─> Press Enter
           └─> PLP with search query active
               └─> Refine with filters (Category: Jewelry, Price: $50-$150)
                   └─> Click product card
                       └─> PDP
                           └─> Add to Cart
```

**Screens touched:** Homepage → PLP → PDP → Cart (4 screens)

---

## Mobile-Specific Navigation Patterns

### **Filter Interaction (Mobile)**

```
Mobile PLP:
1. Tap "Filter" button (top right)
   └─> Bottom sheet slides up
       └─> Expand "Category" accordion
           └─> Check "Jewelry" checkbox
               └─> Tap "Apply Filters (31)" button
                   └─> Bottom sheet dismisses
                       └─> Grid updates with filtered products
```

**No page navigation - modal interaction only**

---

### **Product Card Interaction (Mobile)**

```
Mobile PLP Grid (2 columns):
1. Tap product card
   └─> PDP opens (full screen)
       └─> Swipe image carousel
           └─> Scroll to "Add to Cart" (sticky bottom)
               └─> Tap "Add to Cart"
                   └─> Cart badge updates (+1)
                       └─> Continue shopping (back to PLP)
```

---

## Navigation Edge Cases

### **What if user clicks logo?**
- **From:** Any page
- **To:** Homepage
- **State:** Resets to default (no filters)

### **What if user uses browser back button?**
- **From PDP → PLP:** Returns to filtered state (maintain filter selection)
- **From PLP → Homepage:** Returns to scroll position
- **From Cart → PDP:** Returns to product page

### **What if user bookmarks PLP with filters?**
- URL should encode filter state: `/products?category=jewelry&price=50-150`
- Direct load preserves filter state
- Shows active filter chips

### **What if user searches with filters active?**
- Search query AND existing filters combine
- Can remove filters individually via chips
- "Clear All" removes both search and filters

---

## Accessibility Navigation

### **Keyboard Navigation Order**

```
PLP Desktop:
1. Skip to main content link (hidden)
2. Header: Logo → Search → Cart
3. Breadcrumb: Home → Browse Products
4. Page title (H1)
5. Sort dropdown
6. Filter sidebar:
   - Category checkboxes (Tab through)
   - Price range sliders (Arrow keys)
   - Maker search input
   - Maker checkboxes
   - Values checkboxes
   - Availability checkboxes
   - Apply button
7. Product grid (Tab through cards, left-to-right, top-to-bottom)
8. Pagination buttons
9. Footer links
```

### **Screen Reader Announcements**

| Action | Announcement |
|--------|--------------|
| Apply filter | "31 results found. Grid updated." |
| Remove filter chip | "Jewelry filter removed. 127 results found." |
| Sort change | "Sorting by Price: Low to High. Grid updated." |
| Add to cart | "Silver Earrings added to cart. Cart now has 3 items." |
| Load more (mobile) | "Loading 16 more products. Please wait." |

---

## URL Structure (Recommended)

```
Homepage:          /
Product Listing:   /products
                  /products?category=jewelry
                  /products?maker=elena-torres
                  /products?collection=birthday
                  /products?search=handmade+bowls
Product Detail:    /products/silver-earrings-elena-torres
                  /products/[slug]
Maker Profile:     /makers/elena-torres
                  /makers/[slug]
Shopping Cart:     /cart
Checkout:          /checkout (Phase 2)
```

---

## Quick Reference: "Where am I?"

| Page | Breadcrumb | Page Title | URL |
|------|-----------|------------|-----|
| Homepage | N/A | (Hero: Maker name) | `/` |
| PLP | Home / Browse Products | "All Products" | `/products` |
| PLP (filtered) | Home / Browse Products | "All Products" | `/products?category=jewelry` |
| PDP | Home / Category / Product | Product name | `/products/silver-earrings` |
| Maker Profile | Home / Makers / Maker | Maker name | `/makers/elena-torres` |
| Cart | Home / Shopping Cart | "Shopping Cart" | `/cart` |

---

## Future Navigation (Phase 2+)

### **Additional Pages (Not in MVP):**
- User Account Dashboard
- Order History
- Wishlist/Favorites
- Saved Searches
- Checkout Flow (multi-step)
- Order Confirmation
- Maker Application Portal

### **Enhanced Features:**
- Persistent cart (login/logout)
- Recently viewed products
- Product recommendations ("You may also like")
- Related products by style/color
- Quick view modals (PLP)

---

**Status:** ✅ Complete navigation map for 5-screen MVP  
**Next:** Implement in Figma prototype with interactive hotspots  
**Reference:** Use this document for prototype connection setup

*Last updated: December 20, 2025*
