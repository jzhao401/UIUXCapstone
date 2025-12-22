# Homepage "Values" Section - Design Revision
## Before vs. After Comparison

---

## Problem Statement

The original "Shop by Values" section used rectangular filter-style badges that:
- **Looked like clickable buttons** (stroked rectangles, button-like styling)
- **Created confusion** about navigation destination (where do they lead?)
- **Mixed content types** (brand storytelling presented as product filters)
- **Lacked visual distinction** from actual interactive filters

---

## Original Design (Deprecated)

```
┌─────────────────────────────────────────────────────────────────┐
│  Shop by Values                                                 │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │Sustainable│ │Women-Owned│  │  Local   │  │Zero Waste│      │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

**Visual Characteristics:**
- Rectangular badges with strokes
- Minimal height (32px)
- No context or explanation
- Button-like affordance
- Ambiguous purpose

**User Questions This Created:**
- "Are these filters? Do they filter products?"
- "Where do these lead when I click them?"
- "How are these different from categories?"

---

## Revised Design (Implemented)

```
┌─────────────────────────────────────────────────────────────────┐
│  Our Commitment                                                 │
│                                                                 │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   │
│  │    🌱    │   │   👩‍🎨    │   │    🤝    │   │    🏘️    │   │
│  │          │   │          │   │          │   │          │   │
│  │Sustainable│   │Women-Led │   │   Fair   │   │Community │   │
│  │Practices  │   │ Business │   │Compensation│  │  Impact  │   │
│  │          │   │          │   │          │   │          │   │
│  │All makers │   │Supporting│   │ Direct   │   │Celebrating│   │
│  │use ethical│   │  women   │   │  support │   │   local  │   │
│  │ materials │   │ artisans │   │  ensures │   │craftsman-│   │
│  │and sustain│   │and economic│  │  makers  │   │   ship   │   │
│  │methods    │   │empower   │   │ receive  │   │and comm- │   │
│  │          │   │          │   │   fair   │   │  unity   │   │
│  │          │   │          │   │ payment  │   │ building │   │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

**Visual Characteristics:**
- Card format (280×180px each)
- Icon + Title + Description structure
- Solid fill (no button-like strokes)
- Similar pattern to "How It Works" section
- Clear informational purpose

**Design Reasoning:**
1. **Visual hierarchy:** Icon → Title → Description tells a story
2. **No affordance:** Solid backgrounds signal static content
3. **Context provided:** Descriptions explain what each value means
4. **Consistent pattern:** Matches other informational sections
5. **Renamed section:** "Our Commitment" vs "Shop by Values" clarifies intent

---

## Design Decisions

### Why "Our Commitment" Instead of "Shop by Values"?

**"Shop by Values" implies:**
- ❌ Interactive filtering capability
- ❌ Product browsing by value attributes
- ❌ Navigation destination

**"Our Commitment" communicates:**
- ✅ Brand storytelling
- ✅ Trust-building content
- ✅ Informational, not interactive
- ✅ "Why shop with us" positioning

---

## Alternative Considered: Functional Filters

**If we wanted values to be actual filters:**

```
PLP Sidebar Filters:
├─ Category
├─ Price Range
├─ Maker
├─ Values ← Would go here
│  ├─ ☐ Sustainable
│  ├─ ☐ Women-Owned
│  ├─ ☐ Local
│  └─ ☐ Fair Trade
└─ Availability
```

**Why we didn't do this:**
1. Requires backend tagging system (products need value attributes)
2. Project brief emphasizes storytelling over filtering
3. PLP already has comprehensive filter sidebar
4. Homepage should focus on inspiration, not utility

**Future consideration:** If Sarah wants value filtering in Phase 2, add to PLP sidebar (not homepage).

---

## User Research Validation

**From Olivia Carter persona (primary user):**
- **Need:** "I want to know the maker's story before buying"
- **Pain point:** "I need to verify authenticity and ethics"
- **Goal:** "Support businesses that align with my values"

**How revised design addresses this:**
- ✅ Clearly states brand values (trust-building)
- ✅ Provides context without requiring click-through
- ✅ Positions values as brand promise, not product feature
- ✅ Reduces cognitive load (no decision: "Should I click this?")

---

## Mobile Considerations

### Desktop (1440px):
- 4 cards horizontal (280px each + 40px gaps)
- Icon + Title + 2-line description

### Mobile (375px):
- Would stack vertically (4 cards)
- Or use horizontal scroll container
- Same card structure (scaled appropriately)

**Note:** Mobile homepage SVG not yet updated (still shows old filter badges).

---

## Component Specifications

### Commitment Card Component

**Dimensions:** 280×180px  
**Structure:**
```
┌─────────────────────┐
│  [Icon Circle]      │ ← 28px radius, 15% opacity primary
│  Emoji 28px         │
│                     │
│  [Title]            │ ← Playfair Display 18px/600
│                     │
│  [Description]      │ ← Inter 14px/400, #6B5D54
│  Line 1             │    2 lines max
│  Line 2             │
└─────────────────────┘
```

**Colors:**
- Background: `#F5EFE7` (background-subtle)
- Icon background: `#8B6F47` at 15% opacity
- Title: `#2C1810` (text-primary)
- Description: `#6B5D54` (text-secondary)

**Spacing:**
- Padding: 24px all sides
- Icon to title: 32px vertical gap
- Title to description: 16px vertical gap
- Between cards: 40px horizontal gap

**Accessibility:**
- Semantic HTML: `<article>` or `<div role="complementary">`
- Text contrast: Passes WCAG AA (4.5:1 minimum)
- Not keyboard focusable (informational only)
- No ARIA labels needed (not interactive)

---

## Implementation Notes for Figma

When importing to Figma:

1. **Create component:** `CommitmentCard`
2. **Variants:** One per value (4 total)
3. **Properties:**
   - Icon (emoji or SVG)
   - Title (text)
   - Description (text, max 2 lines)
4. **Auto-layout:**
   - Vertical stack (icon → title → description)
   - Padding: 24px
   - Gap: 16-32px between elements
5. **Component set:**
   - Horizontal auto-layout container
   - Gap: 40px between cards
   - Padding: 40px vertical (section spacing)

---

## Content Strategy

### Current Values:
1. **Sustainable Practices** - Environmental responsibility
2. **Women-Led Business** - Economic empowerment
3. **Fair Compensation** - Ethical supply chain
4. **Community Impact** - Local economic development

### Future Expansion (if needed):
- Handcrafted Quality
- Cultural Preservation
- Small Batch Production
- Carbon Neutral Shipping

**Content Guidelines:**
- Title: 2-3 words max
- Description: 1-2 sentences, ~10-15 words each
- Focus on maker benefit, not product feature
- Use active voice ("Supporting women artisans" not "Women are supported")

---

## Lessons Learned

1. **Button affordance is powerful:** Strokes + rectangular shapes = buttons in users' minds
2. **Section naming matters:** Ambiguous labels create confusion about interaction models
3. **Visual consistency helps:** Matching pattern to other informational sections clarifies purpose
4. **Context reduces clicks:** Providing information upfront reduces exploratory clicking
5. **Brand storytelling ≠ product filtering:** Different content types need different UI patterns

---

## Before/After Summary Table

| Aspect | Before (v1) | After (v2) |
|--------|-------------|------------|
| Section title | "Shop by Values" | "Our Commitment" |
| Visual style | Rectangular badges with strokes | Cards with solid fills |
| Height | 32px (minimal) | 180px (substantial) |
| Content | Label only | Icon + Title + Description |
| Affordance | Button-like (clickable) | Card-like (informational) |
| Purpose clarity | Ambiguous | Clear (brand storytelling) |
| Pattern consistency | Unique (standalone) | Matches "How It Works" |
| User question | "Where does this go?" | "This explains their values" |

---

**Recommendation:** Use revised design (v2) in all future iterations.

**Status:** ✅ Implemented in `midfi_homepage_desktop_v2.svg`  
**Next:** Update mobile homepage to match revised pattern

*Document created: December 20, 2025*
