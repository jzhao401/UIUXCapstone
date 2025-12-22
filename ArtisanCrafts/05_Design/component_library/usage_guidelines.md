# Component Usage Guidelines

**Project:** ArtisanCrafts E-Commerce Platform  
**Purpose:** Standardized component implementation and usage patterns  
**Audience:** Designers, Developers, Content Creators

---

## Overview

This document provides detailed guidance on when, where, and how to use each component in the ArtisanCrafts design system. Following these guidelines ensures visual consistency, optimal user experience, and brand alignment across all touchpoints.

---

## 1. Button Usage Guidelines

### When to Use Primary Buttons
**Purpose:** Drive critical user actions that move users forward in their journey

**Appropriate Use:**
- ✅ "Add to Cart" on product pages
- ✅ "Proceed to Checkout" in cart
- ✅ "Submit Order" in checkout flow
- ✅ "Sign Up" on registration
- ✅ "Subscribe" for newsletter

**Inappropriate Use:**
- ❌ Multiple primary buttons in same view (max 1-2)
- ❌ Destructive actions (use secondary)
- ❌ Navigation that doesn't complete a task
- ❌ Less important actions

**Best Practices:**
- Only 1 primary action per screen section
- Place in expected location (bottom-right of forms, prominent on product cards)
- Use action-oriented labels: "Add to Cart" not "Add"
- Keep labels concise (2-3 words maximum)

---

### When to Use Secondary Buttons
**Purpose:** Provide alternative or supporting actions

**Appropriate Use:**
- ✅ "View Details" on product cards
- ✅ "Continue Shopping" after adding to cart
- ✅ "Cancel" in modal dialogs
- ✅ "Filter" and "Sort" controls
- ✅ Secondary navigation options

**Pairing Rules:**
- When paired with primary: Secondary should be less visually prominent
- Destructive actions ("Delete", "Remove") use secondary style
- Cancel actions always use secondary
- Maximum 2 buttons per action group (1 primary + 1 secondary)

---

### When to Use Text Link Buttons
**Purpose:** Inline navigation and tertiary actions

**Appropriate Use:**
- ✅ "Learn More" in product descriptions
- ✅ "Read Full Story" for artisan profiles
- ✅ Footer navigation links
- ✅ "Edit" and "Remove" in cart items
- ✅ Breadcrumb navigation

**Inappropriate Use:**
- ❌ Primary call-to-action
- ❌ Form submissions
- ❌ Actions requiring high visibility
- ❌ Mobile CTAs (harder to tap)

---

### Icon Button Usage
**Purpose:** Space-efficient actions with clear visual meaning

| Icon | Primary Use | Placement | State Behavior |
|------|-------------|-----------|----------------|
| Heart | Wishlist toggle | Product cards (top-right) | Outlined → Filled on save |
| Cart | Add to cart quick action | Product grid hover | Shows count badge when >0 |
| Search | Trigger search | Header navigation | Opens search overlay/expands input |

**Best Practices:**
- Always include ARIA labels for accessibility
- Provide visual feedback on interaction
- Use consistent icon sizes (24×24px for touch targets)
- Consider adding tooltips on desktop hover

---

## 2. Form Element Usage

### Text Input Guidelines

**When to Use:**
- Single-line text data (name, email, address)
- Search queries
- Short responses

**Label Requirements:**
- Always visible (never use placeholder-only)
- Clear, concise (1-4 words)
- Positioned above input
- Sentence case ("Email address" not "Email Address")

**Placeholder Text:**
- Provide example format: "your.email@example.com"
- Never essential information (not accessible when filled)
- Keep helpful but brief

**Validation Timing:**
- On blur (when user leaves field)
- On submit (full form validation)
- Real-time for password strength
- Never on keystroke for text inputs (too aggressive)

**Error Messages:**
- Specific: "Please enter a valid email address" not "Invalid input"
- Constructive: Tell user how to fix
- Position below input
- Use error icon + color

---

### Checkbox vs Radio Button

**Use Checkboxes When:**
- Multiple selections allowed
- Independent options
- Boolean choice (opt-in/out)
- Examples: Newsletter subscription, filter selections, terms agreement

**Use Radio Buttons When:**
- Only one selection allowed
- Mutually exclusive options
- Default selection required
- Examples: Shipping method, payment type, size selection

**Never:**
- ❌ Use single checkbox for yes/no (use toggle or radio group)
- ❌ Mix checkboxes and radios in same option group
- ❌ Use radio for >7 options (consider dropdown)

---

## 3. Product Card Usage

### Standard Card (280×420px)
**Best Use Cases:**
- Desktop product grid (3-4 columns)
- Featured product sections
- Related products carousel
- Category landing pages

**Content Requirements:**
- **Image:** 280×280px, 1:1 ratio, high quality (min 560px source)
- **Category:** Single category tag, uppercase
- **Title:** 2 lines maximum, truncate with ellipsis if longer
- **Artisan:** "by [First Name Last Name]"
- **Price:** Bold, no decimals if whole number ($45 not $45.00)

**Interactive Elements:**
- Wishlist icon always visible (not hover-only)
- Card clickable to product detail page
- Artisan name links to artisan profile

---

### Compact Card (180×260px)
**Best Use Cases:**
- Mobile product grid (2 columns)
- Tablet portrait (2-3 columns)
- Related products on mobile
- Sidebar recommendations

**Content Adjustments:**
- No category tag (space constraint)
- Title 1 line preferred, 2 max
- Smaller typography scale
- Same interactive behavior

**Responsive Rules:**
- Use compact variant at <768px width
- Maintain 16px grid gutters minimum
- Ensure 44×44px touch targets

---

## 4. Navigation Component Usage

### Breadcrumbs
**When to Display:**
- Product detail pages
- Category pages (2+ levels deep)
- Account pages
- Content pages

**When to Hide:**
- Homepage
- Search results
- Cart and checkout flow
- Mobile (space constraint — consider hamburger menu)

**Structure Rules:**
- Maximum 5 levels (Home → L1 → L2 → L3 → Current)
- Collapse middle levels on mobile (Home → ... → Current)
- Current page not clickable
- Use semantic naming (match navigation)

---

### Tabs
**Appropriate Use:**
- Product details (Overview, Reviews, Shipping)
- Account sections (Orders, Wishlist, Profile)
- Content with logical divisions
- 3-7 tab options (not 2, not 10+)

**Inappropriate Use:**
- ❌ Replacing primary navigation
- ❌ Progressive disclosure (use accordions)
- ❌ Mobile (consider accordion or cards instead)
- ❌ Critical workflow steps (use stepper)

**Content Guidelines:**
- Tab labels 1-2 words maximum
- Use nouns, not verbs ("Reviews" not "Read Reviews")
- Equal importance (no "Other" catch-all tab)

---

### Pagination
**When to Use:**
- Product listings with >24 items
- Search results
- Blog/content archives
- Order history

**Best Practices:**
- Show 5-7 page numbers maximum
- Include First/Last jumps if >20 pages
- Display total results: "Showing 1-24 of 250 products"
- Consider infinite scroll for mobile alternative
- Always provide "Previous" and "Next" even on first/last page (disabled state)

---

## 5. Badge and Tag Usage

### Status Badges

**NEW Badge:**
- Products added within last 30 days
- Automatically expires after 30 days
- Maximum 20% of visible products can have badge

**SALE Badge:**
- Products with price reduction
- Show original price as strikethrough
- Display discount percentage if >20% off

**FEATURED Badge:**
- Editor-curated selections
- Maximum 10 products per category
- Rotates monthly

**Badge Hierarchy:**
- Only 1 badge per product
- Priority: FEATURED > SALE > NEW > LIMITED

---

### Category Tags

**Filter Tags:**
- Display selected filters above product grid
- Include "Clear All" option when >2 filters
- Show result count: "Showing 48 products"
- Clickable to remove filter

**Product Tags:**
- Maximum 3 tags per product
- Primary category first
- Use established taxonomy (no custom tags)

---

## 6. Alert Usage

### Success Alerts
**Trigger Events:**
- Item added to cart
- Order placed successfully
- Account updated
- Email verified
- Wishlist item saved

**Display Rules:**
- Auto-dismiss after 5 seconds OR include close button
- Position: Top-right corner (toast) or below action button
- Include relevant action: "View Cart" link in cart success

---

### Error Alerts
**Trigger Events:**
- Form validation failures
- Payment declined
- Out of stock attempts
- Network errors
- Authentication failures

**Display Rules:**
- Persist until user dismisses or corrects
- Position: Inline above/below relevant section
- Provide clear next steps
- Never blame user ("We couldn't process" not "You entered wrong")

---

### Info Alerts
**Trigger Events:**
- Free shipping threshold
- Promotional messages
- Policy updates
- Feature announcements
- Cookie consent

**Display Rules:**
- Dismissible by user
- Don't block primary content
- Maximum 1 info alert per page
- Consider less intrusive UI (banner, inline)

---

## 7. Loading State Usage

### Spinner vs Progress Bar

**Use Spinner When:**
- Unknown duration (<10 seconds expected)
- General page loading
- Search results
- Indeterminate process

**Use Progress Bar When:**
- Known duration or steps
- File uploads
- Multi-step forms
- Long-running processes (>10 seconds)

---

### Skeleton Loader Best Practices

**When to Use:**
- Initial page load
- Infinite scroll loading more items
- Lazy-loaded images
- Dynamic content sections

**Implementation:**
- Match structure of actual content
- Maintain layout stability (no content shift)
- Show 3-6 skeleton items
- Replace with real content progressively (not all at once)

---

## Component Combination Patterns

### Product Listing Page
```
[Breadcrumbs]
[Page Title + Result Count]
[Category Tags (Filters)]
[Product Grid: Standard Cards]
  - 4 columns desktop
  - 3 columns tablet
  - 2 columns mobile
[Pagination]
```

### Product Detail Page
```
[Breadcrumbs]
[Product Images + Details]
  - Primary Button: "Add to Cart"
  - Icon Button: Wishlist
[Tabs: Overview | Reviews | Shipping]
[Related Products: Standard Cards Carousel]
```

### Checkout Flow
```
[Progress Bar] (3 steps)
[Form Sections with Text Inputs]
[Radio Buttons: Shipping/Payment Options]
[Order Summary Card]
[Primary Button: "Place Order"]
[Secondary Button: "Return to Cart"]
```

---

## Mobile-Specific Guidelines

### Touch Target Sizing
- **Minimum:** 44×44px for all interactive elements
- **Comfortable:** 48×48px preferred
- **Spacing:** 8px minimum between targets

### Component Adaptations
- **Buttons:** Full-width for primary actions in forms
- **Cards:** 2-column grid maximum, compact variant
- **Navigation:** Hamburger menu, sticky header
- **Forms:** Stack labels above inputs, increase input height to 48px
- **Modals:** Full-screen on mobile, partial on desktop

### Interaction Patterns
- No hover states (use active/pressed instead)
- Swipe gestures for carousels
- Pull-to-refresh where applicable
- Bottom sheet modals for actions

---

## Accessibility Best Practices

### Keyboard Navigation
- Tab order matches visual order
- Skip navigation link on pages with repetitive elements
- Clear focus indicators (2px solid #2C1810)
- Escape key closes modals/overlays

### Screen Reader Support
- Semantic HTML elements (`<button>`, `<nav>`, `<main>`)
- ARIA labels for icon-only buttons
- Live regions for dynamic content updates
- Alt text for all images (descriptive, not redundant)

### Color and Contrast
- Never rely on color alone to convey information
- Text meets 4.5:1 contrast minimum
- Interactive elements meet 3:1 contrast
- Provide text equivalents for visual status indicators

---

## Testing Checklist

Before implementing any component:
- [ ] Matches design system specifications
- [ ] All documented states included
- [ ] Responsive behavior tested (mobile, tablet, desktop)
- [ ] Keyboard navigation works
- [ ] Screen reader announces correctly
- [ ] Touch targets meet 44×44px minimum
- [ ] Color contrast verified
- [ ] Hover, focus, active states defined
- [ ] Error states handled gracefully
- [ ] Loading states implemented

---

## Common Mistakes to Avoid

### Don't:
- ❌ Use multiple primary buttons in same view
- ❌ Change component styles for "special cases"
- ❌ Create new components when existing ones work
- ❌ Ignore mobile breakpoints
- ❌ Use placeholder text as labels
- ❌ Auto-focus inputs on page load
- ❌ Disable buttons without explanation
- ❌ Use non-standard icon meanings
- ❌ Omit error messages
- ❌ Forget loading states

### Do:
- ✅ Follow established patterns
- ✅ Test with real content
- ✅ Consider edge cases (long names, no images)
- ✅ Provide feedback for all interactions
- ✅ Maintain consistent spacing
- ✅ Use semantic HTML
- ✅ Document deviations (with rationale)
- ✅ Test across devices and browsers

---

## Getting Help

**Questions About:**
- **Component Specs:** Reference `component_inventory.md`
- **Visual Reference:** See `component_library_visual.svg`
- **Design System:** Review `style_guide/`
- **Implementation:** Check Figma Dev Mode
- **Accessibility:** Consult WCAG 2.1 AA guidelines

---

**Last Updated:** December 18, 2024  
**Version:** 1.0  
**Maintained By:** Jim Zhao
