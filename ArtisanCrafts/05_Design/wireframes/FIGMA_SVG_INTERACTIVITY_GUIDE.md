# Figma SVG Import & Component Interactivity Guide
## Phase 5D — Mid-Fi to Interactive Prototype

**Designer:** Jim Zhao  
**Date:** December 19, 2025  
**Purpose:** Step-by-step instructions for importing SVG layouts into Figma and enabling click-through interactions

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [SVG Preparation](#svg-preparation)
3. [Figma Import Methods](#figma-import-methods)
4. [Converting to Components](#converting-to-components)
5. [Creating Component Variants](#creating-component-variants)
6. [Enabling Interactions](#enabling-interactions)
7. [Testing Prototype](#testing-prototype)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required
- ✅ **Figma account** (free or paid)
- ✅ **Mid-Fi SVG files** (created following MIDFI_IMPLEMENTATION_TEMPLATE.md)
- ✅ **Text editor** (VS Code, Sublime Text, etc.) — to validate SVG code
- ✅ **Browser** (for testing SVG validity)

### Recommended
- ✅ Figma design system knowledge
- ✅ Basic understanding of components and variants
- ✅ Phase 5C Visual Design System specs (colors, typography)
- ✅ Component inventory documentation

### Files You'll Need
```
/05_Design/wireframes/lofi/
├── midfi_homepage_desktop.svg
├── midfi_homepage_mobile.svg
├── midfi_pdp_desktop.svg
├── midfi_pdp_mobile.svg
├── midfi_artisan_desktop.svg
├── midfi_artisan_mobile.svg
├── midfi_cart_desktop.svg
└── midfi_cart_mobile.svg

/05_Design/component_library/
├── component_library_with_structural_foundation.svg
├── component_inventory.md
└── PHASE_5C_VISUAL_DESIGN_SYSTEM.md
```

---

## SVG Preparation

### Step 1: Validate SVG Syntax

Before importing, ensure your SVG is valid XML:

#### **Method A: Browser Validation**
1. **Open** SVG file in web browser (drag & drop)
2. **If SVG displays correctly** → valid syntax ✅
3. **If browser shows error** → fix issues and retry

#### **Method B: VS Code Validation**
1. **Install extension:** "SVG" by jock.svg
2. **Open SVG file** in VS Code
3. **Check problems panel** (View → Problems)
4. **Fix any syntax errors** before import

#### **Common SVG Errors**
```xml
<!-- ❌ Unclosed tag -->
<rect x="0" y="0" width="100" height="100">

<!-- ✅ Self-closing -->
<rect x="0" y="0" width="100" height="100"/>

<!-- ❌ Invalid attribute -->
<text x="100" y="200" color="blue">Text</text>

<!-- ✅ Use fill/stroke, not color -->
<text x="100" y="200" fill="blue">Text</text>

<!-- ❌ Missing closing tag -->
<g id="group">
  <rect x="0" y="0" width="100" height="100"/>

<!-- ✅ Closed properly -->
<g id="group">
  <rect x="0" y="0" width="100" height="100"/>
</g>
```

### Step 2: Prepare SVG Code for Copy-Paste

1. **Open SVG file** in text editor
2. **Select all** (Cmd+A / Ctrl+A)
3. **Copy** (Cmd+C / Ctrl+C)
4. Keep SVG file open for reference during Figma work

### Step 3: Remove Any External References

Check for and remove:
- ❌ `<image href="...">` tags (won't import images)
- ❌ `<style>` blocks (use fill/stroke attributes instead)
- ❌ External font URLs (Figma will match to available fonts)

Replace with:
- ✅ Placeholder rectangles or text
- ✅ Inline fill/stroke attributes
- ✅ Explicit font-family names

---

## Figma Import Methods

### Method 1: Copy-Paste SVG Code (Recommended for Mid-Fi)

**This is the easiest method for converting SVG to editable Figma components.**

#### **Steps:**

1. **In Figma**, open your project file
   - New file → Create new file
   - Or open existing ArtisanCrafts design file

2. **Create new frame** for first layout
   - Click "+" → "Frame"
   - Set dimensions: **1440×2600px** (desktop) or **375×4200px** (mobile)
   - Name frame: "Homepage — Desktop" (semantic naming)

3. **Select frame** and prepare to paste
   - Frame should be selected (highlighted in blue)
   - Keep frame selected

4. **Paste SVG code**
   - Edit → Paste (Cmd+V / Ctrl+V)
   - Figma will convert SVG XML to native Figma layers

5. **Review imported content**
   - All elements should appear on canvas
   - Group names from SVG `<g id="...">` tags become layer names in Figma
   - Colors and positioning should match original SVG

#### **Expected Result:**

```
Frame: Homepage — Desktop
├── Group: Header—sticky
│   ├── Rect: Background
│   ├── Circle: Logo
│   ├── Rect: SearchInput
│   └── Circle: CartIcon
├── Group: Hero—MakerSpotlight
│   ├── Rect: HeroImage
│   ├── Text: OverlineText
│   ├── Text: HeadingText
│   ├── Text: StoryText
│   └── Group: Button/Primary—default
└── Group: Section—FeaturedProducts
    ├── Group: Component/ProductCard—desktop
    ├── Group: Component/ProductCard—desktop
    └── Group: Component/ProductCard—desktop
```

### Method 2: File Upload (For Version Control)

**Use if you want to maintain source SVG files in Figma.**

#### **Steps:**

1. **Open Assets panel** in Figma (right sidebar)
2. **Click "+" → "Upload file"**
3. **Select SVG file** from computer
4. Figma imports file and creates component library entry
5. Can update source SVG and re-import new version

#### **Pros & Cons:**
- ✅ Easy version control
- ✅ Can replace file without re-copying code
- ❌ Takes slightly longer to import
- ❌ Requires saving SVG files in accessible location

---

## Converting to Components

### Step 1: Identify Components in SVG

Based on component library (Phase 5C), identify:
- ✅ **Button components** (Primary, Secondary, Icon)
- ✅ **Form inputs** (Text, Checkbox, Radio)
- ✅ **Product cards** (Desktop, Mobile)
- ✅ **Navigation** (Breadcrumbs, Tabs)
- ✅ **Status badges**
- ✅ **Alerts**

### Step 2: Create Primary Components

For **each button type** in your layout:

#### **Creating a Primary Button Component**

1. **On canvas**, locate button element
   - E.g., "Button/Primary—default" group

2. **Right-click** on button group
   - Select "Create component" (or press Cmd+K / Ctrl+K)

3. **Figma creates component**
   - Shows diamond icon next to name
   - Shows in Assets panel under "Components"

4. **Name component properly**
   - Should match SVG group name: `Button/Primary`
   - Avoid including state in main component name

#### **Example:**
```
Original SVG group: <g id="Button/Primary—default">...</g>

After creating component in Figma:
Component name: Button/Primary (base name)
Instance name: default (state variant, added in next step)
```

### Step 3: Create Components for All Button Types

**Repeat for:**
- Button/Secondary
- Button/Icon (Heart, Cart, Search)
- Form/TextInput
- Component/ProductCard (Desktop size)
- Component/ProductCard (Mobile size)
- And any other reusable elements

**Timeline:** ~15-20 minutes for ~10 components

---

## Creating Component Variants

### Understanding Variants

**Variants** let you define multiple states of a single component (default, hover, active, disabled, focus).

Instead of creating 5 separate "Button Primary" components, you create 1 component with 5 variants.

### Step 1: Create Base Component

Already done in "Creating Primary Components" above.

### Step 2: Duplicate Component for States

For `Button/Primary`, you need:
1. Default
2. Hover
3. Active
4. Disabled
5. Focus

#### **Steps:**

1. **Right-click component** → "Create variant"
   - Figma creates a duplicate with variant structure

2. **Duplicate component** for each state
   - Variant 1: Button/Primary/State=Default
   - Variant 2: Button/Primary/State=Hover
   - Variant 3: Button/Primary/State=Active
   - etc.

3. **Modify each variant visually**
   - Default: background #8B6F47, text #FDFBF7
   - Hover: background #6B5D54, text #FDFBF7
   - Disabled: background #D4C5B9, text #978D85
   - Focus: background #8B6F47, border 2px #2C1810
   - Active: background #6B5D54, text #FDFBF7

#### **Variant Naming Convention**

Figma uses this format:
```
ComponentName / PropertyName = Value

Examples:
Button/Primary / State = Default
Button/Primary / State = Hover
Button/Primary / State = Disabled
Form/TextInput / State = Default
Form/TextInput / State = Focused
Form/TextInput / State = Error
Component/ProductCard / Size = Desktop
Component/ProductCard / Size = Mobile
```

### Step 3: Add Property to Component

In **component settings**:

1. **Select main component** (e.g., Button/Primary)
2. **Right panel** → "Component" section
3. **Click "+" → "Add property"**
4. **Select property type:** Variant
5. **Add variant values:**
   - Default
   - Hover
   - Active
   - Disabled
   - Focus

### Step 4: Assign Variants to Duplicates

In **Assets panel**:

1. **Open Components** folder
2. **Look for component group** (e.g., Button/Primary)
3. **Expand** to see all variants
4. **Right-click variant** → "Rename"
5. **Use naming convention:** `Property=Value`

#### **Result in Assets Panel:**
```
Button/Primary
├── State=Default
├── State=Hover
├── State=Active
├── State=Disabled
└── State=Focus
```

### Step 5: Repeat for All Components

**For each component type:**
- Buttons (Primary, Secondary, Icon)
- Form inputs
- Product cards
- Navigation components

**Total variants needed:**
- Buttons: 5 states × 3 types = 15 variants
- Form inputs: 4-5 states × 4 types = 16-20 variants
- Product cards: 2 sizes × 2 hover states = 4 variants
- ~35-40 total variants

---

## Enabling Interactions

### Step 1: Open Prototype Panel

In Figma:
1. **Right sidebar** → Click "Prototype" tab (arrow icon)
2. Shows interaction options for selected element

### Step 2: Add Click Interaction to Button

For **primary button** (e.g., "Add to Cart"):

1. **Select button component** on canvas
2. **In Prototype panel**, look for blue **"+"** icon
3. **Click to add interaction**
4. **Set trigger:** `Click`
5. **Set action:** `Navigate`
6. **Select destination:** Target frame (e.g., "Cart — Desktop")
7. **Set animation:**
   - Type: `Smart animate` or `Push right`
   - Duration: `300ms`
   - Easing: `Ease out`

#### **Configuration Example:**
```
Trigger: Click
Destination: Cart — Desktop
Animation: Push right
Duration: 300ms
Easing: Ease out
```

### Step 3: Add Hover Interaction (Desktop)

For **button hover effects**:

1. **Select button component**
2. **Add interaction** (blue "+")
3. **Set trigger:** `Hover`
4. **Set action:** `Change to variant`
5. **Select variant:** `Button/Primary / State = Hover`
6. **Set animation:** `Smart animate` (100ms)

#### **Configuration Example:**
```
Trigger: Hover
Action: Change to variant
Variant: Button/Primary / State=Hover
Animation: Smart animate
Duration: 100ms
```

### Step 4: Add Form Input Focus Interaction

For **text inputs** and other form elements:

1. **Select input element**
2. **Add interaction** (blue "+")
3. **Set trigger:** `Click` (or `Double click`)
4. **Set action:** `Change to variant`
5. **Select variant:** `Form/TextInput / State = Focused`
6. **Set animation:** `Smart animate` (200ms)

#### **Configuration Example:**
```
Trigger: Click
Action: Change to variant
Variant: Form/TextInput / State=Focused
Animation: Smart animate
Duration: 200ms
Easing: Ease out
```

### Step 5: Link Navigation Between Screens

**Create flow between 4 main screens:**

#### **Homepage → Product Detail**

1. **Select product card** on Homepage
2. **Add interaction** (blue "+")
3. **Trigger:** `Click`
4. **Destination:** Frame "PDP — Desktop" (or mobile equivalent)
5. **Animation:** `Smart animate` or `Push right`

#### **Product Detail → Artisan Profile**

1. **Select maker snippet card** on PDP
2. **Add interaction**
3. **Trigger:** `Click`
4. **Destination:** Frame "Artisan Profile — Desktop"
5. **Animation:** `Push right`

#### **Product Detail → Cart**

1. **Select "Add to Cart" button** on PDP
2. **Add interaction**
3. **Trigger:** `Click`
4. **Destination:** Frame "Cart — Desktop"
5. **Animation:** `Push right` or `Overlay`

#### **Cart → Checkout**

1. **Select "Checkout" or "Apple Pay" button** on Cart
2. **Add interaction**
3. **Trigger:** `Click`
4. **Destination:** Frame "Checkout — Step 1" (or next step)
5. **Animation:** `Push up` (for multi-step flow)

### Step 6: Testing Interactions

**Before finalizing:**

1. **Click "Play" button** (top right in Figma)
2. **Prototype preview opens** in new tab
3. **Click buttons and links** to test flow
4. **Verify:**
   - ✅ Correct screen appears after click
   - ✅ Animation plays smoothly
   - ✅ Navigation back works (if needed)
   - ✅ Hover states display correctly (on desktop)
   - ✅ All CTAs lead to correct destinations

---

## Creating Shared Component Library

### Step 1: Organize Components in Assets

In **Assets panel**, structure components by category:

```
Buttons
├── Primary (with all state variants)
├── Secondary (with all state variants)
└── Icon (heart, cart, search — with states)

Form Inputs
├── TextInput (default, focused, error, disabled)
├── Checkbox (checked, unchecked)
└── RadioButton (selected, unselected)

Product Cards
├── Desktop (280×420px, with hover variant)
└── Mobile (180×260px, with hover variant)

Navigation
├── Breadcrumbs
├── Tabs
└── Pagination

Status & Alerts
├── Badge (Featured, Sale, New, Limited)
├── Success Alert
├── Error Alert
└── Info Alert
```

### Step 2: Update Components on Layouts

Once components are created:

1. **On layout canvas**, select elements you want to replace with components
2. **Right-click** → "Swap with component" (if converting existing elements)
3. **Or drag components from Assets** panel onto canvas to create instances

### Step 3: Link Prototype Interactions

For each screen layout:

1. **Identify all interactive elements**
2. **Add interactions** (click, hover, focus) to each
3. **Test prototype** to verify all flows work

---

## Testing Prototype

### Full End-to-End Testing

#### **Test 1: Click Flow**

**Homepage → Product Detail → Cart**

1. **Click Play button** to open prototype
2. **Click product card** on Homepage
3. **Verify:** Lands on Product Detail
4. **Click "Add to Cart"** button
5. **Verify:** Lands on Cart screen

#### **Test 2: Hover States**

**Desktop only**

1. **In prototype preview**, hover over buttons
2. **Verify:** Hover state appears (color change)
3. **Move mouse away**, verify: Returns to default state

#### **Test 3: Form Input Focus**

1. **On PDP or Cart**, click on text input
2. **Verify:** Input focus state appears (border color change)
3. **Verify:** Focus ring visible (accessibility)

#### **Test 4: Mobile vs. Desktop**

1. **View prototype on mobile phone** (QR code in Figma)
2. **Or resize browser** to 375px width
3. **Verify:** Layout responsive, interactions still work

### Screenshot Test Flow

**To verify prototype works:**

```
START: Homepage
  ↓ Click "Featured Product"
Product Detail Page
  ↓ Click "Add to Cart"
Cart Page
  ↓ Hover over "Apple Pay" (desktop)
Button shows hover state
  ↓ Click "Checkout"
Checkout (multi-step)
  ↓ Fill form (conceptual test)
Order Confirmation
  ✅ Flow complete
```

---

## Troubleshooting

### SVG Won't Paste Into Figma

**Problem:** Copy-paste doesn't work or shows error

**Solutions:**

1. **Check SVG syntax**
   - Validate in browser first
   - Look for unclosed tags

2. **Remove problematic elements**
   - ❌ Delete `<style>` blocks
   - ❌ Remove `<image>` tags
   - ❌ Remove external font references

3. **Try pasting as code**
   - Open browser console
   - Create SVG element and append to DOM
   - Copy from rendered SVG

4. **Use Figma's import dialog**
   - File → Open → Upload file
   - Select SVG file directly

### Layers Not Named Correctly After Import

**Problem:** SVG groups didn't become Figma group names

**Solution:**

1. **Rename manually** in Figma layers panel
2. **Use naming convention:**
   - `Header—sticky`
   - `Section—Hero`
   - `Button/Primary—default`

3. **Or recreate SVG** with better semantic naming:
   ```xml
   <g id="Header—sticky">...</g>  <!-- Good -->
   <g id="header">...</g>          <!-- Not specific enough -->
   ```

### Components Not Appearing in Assets

**Problem:** Created component not showing in Assets panel

**Solutions:**

1. **Refresh Figma** (Cmd+R / Ctrl+R)
2. **Check component creation**
   - Right-click element → "Create component"
   - Should show diamond icon
3. **Look in main components** (not instances)
   - Assets panel → Filter by "Main components"

### Interactions Not Working

**Problem:** Prototype buttons don't trigger navigation

**Solutions:**

1. **Verify frames exist**
   - Check that destination frame is created and named
   - Interaction points to existing frame

2. **Check interaction settings**
   - Prototype tab → Verify trigger (Click, Hover, etc.)
   - Verify destination selected
   - Verify animation set

3. **Test in prototype mode**
   - Click Play button
   - Use Preview to test interactions

### Hover States Only Work in Preview

**Note:** Hover states ONLY work when:
- ✅ Viewing prototype (Play mode)
- ✅ On desktop (not mobile)

Mobile doesn't support hover, so test on desktop.

### Colors Don't Match Phase 5C Palette

**Problem:** Imported colors don't match design system

**Solutions:**

1. **Manually update colors**
   - Select element
   - Click color swatch
   - Input exact hex from Phase 5C

2. **Create color styles**
   - Right-click color → "Create style"
   - Name: `Primary`, `Primary-Hover`, etc.
   - Use styles on all elements

3. **Use design tokens**
   - In Figma, create local color variables
   - Apply to components for consistency

---

## Quality Checklist

Before considering Mid-Fi → Figma complete:

### ✅ All Layouts Imported
- [ ] Homepage (desktop + mobile)
- [ ] Product Detail Page (desktop + mobile)
- [ ] Artisan Profile (desktop + mobile)
- [ ] Cart/Checkout (desktop + mobile)

### ✅ All Components Created
- [ ] Buttons (Primary, Secondary, Icon)
- [ ] Form inputs (Text, Checkbox, Radio)
- [ ] Product cards (Desktop, Mobile)
- [ ] Navigation components (if used)
- [ ] Status badges (if used)

### ✅ All Variants Defined
- [ ] Button states: Default, Hover, Active, Disabled, Focus
- [ ] Input states: Default, Focused, Error, Disabled
- [ ] Product card sizes: Desktop, Mobile
- [ ] Hover variants created where needed

### ✅ All Interactions Enabled
- [ ] Navigation flows: Homepage → PDP → Artisan → Cart
- [ ] Button click interactions
- [ ] Hover state interactions (desktop)
- [ ] Form input focus interactions

### ✅ Prototype Tested
- [ ] All click flows work
- [ ] Navigation between screens smooth
- [ ] Hover states display correctly
- [ ] Mobile responsiveness verified

### ✅ Organization Complete
- [ ] Components in Assets organized by category
- [ ] Frames named semantically
- [ ] Layers named consistently
- [ ] Documentation updated

---

## Next Steps: Moving to Hi-Fi (Phase 5E)

Once Mid-Fi prototype is working:

1. **Apply full visual design**
   - Colors from Phase 5C palette
   - Typography with exact sizing
   - Shadows, borders, effects

2. **Refine components**
   - Add more state variants if needed
   - Polish micro-interactions
   - Add animations

3. **Create detailed mockups**
   - Replace placeholder images with real product photos
   - Add detailed content
   - Polish all visual details

4. **Prepare for developer handoff**
   - Add specs and measurements
   - Document all components
   - Export assets

---

## Related Documents

- **Mid-Fi Layout Guide:** `Phase 5D Mid-Fi Layout Guide`
- **Component Inventory:** `/05_Design/component_library/component_inventory.md`
- **Visual Design System:** `/05_Design/component_library/PHASE_5C_VISUAL_DESIGN_SYSTEM.md`
- **Wireframe Planning:** `/05_Design/wireframes/Wireframe_Planning_Document.md`

---

## Key Takeaways

✅ **SVG → Figma** via copy-paste is fastest for mid-fi  
✅ **Components with variants** enable efficient design system  
✅ **Interactions validate UX** before hi-fi investment  
✅ **Organized Assets** support scalability and reuse  
✅ **Prototype testing** catches issues early  

---

**Status:** 🔵 Ready for Implementation  
**Created:** December 19, 2025  
**Designer:** Jim Zhao  
**Project:** ArtisanCrafts UI/UX Capstone

*Last Updated: December 19, 2025*
