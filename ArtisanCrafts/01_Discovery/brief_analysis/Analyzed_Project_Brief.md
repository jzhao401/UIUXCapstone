# Assignment: Analyzing the Project Brief
**Capstone Project – ArtisanCrafts**

**Student:** Jim Zhao  
**Date:** December 17, 2025  
**Version:** 1.0  
**Status:** Complete

---

## 1. Business Goals

### Goal 1: Build Trust Through Authentic Storytelling
Tell the stories behind the artisans, their creative process, and their work to build trust with conscious buyers through high-quality product presentation. This reflects the brand's transition from personal pop-up market interactions to digital experience where trust signals must be communicated through design.

### Goal 2: Justify Premium Pricing Through Craftsmanship Narrative
Reflect the quality of craftsmanship and artisan authenticity to support premium pricing strategy. Unlike mass-market e-commerce, the platform must communicate the value of handmade, unique items that command higher prices through thoughtful product presentation and artisan profiles.

### Goal 3: Create Seamless Browsing and Purchase Flow
Make browsing and purchasing (checkout) seamless across both desktop and mobile devices. Support Sarah's expansion from seasonal markets to year-round national reach by removing friction in the digital shopping experience.

### Goal 4: Establish Scalable Digital Presence
Launch a responsive, user-friendly e-commerce platform that supports national customer base expansion while maintaining the boutique, artisan-focused brand identity. The platform must be visually distinctive yet functional, intuitive, and scalable for future growth.

### Emotional Tone to Convey:
- **Authenticity:** Genuine connection to makers and their stories
- **Trust:** Credible, transparent presentation of products and artisans
- **Premium Craft Value:** Justification for higher price points through quality signals
- **Warmth:** Human-centered, community-oriented shopping experience
- **Discovery:** Sense of finding unique, meaningful items not available elsewhere

---

## 2. User Needs (Stated and Implied)

### Stated Needs:

**Mobile-Friendly Design:**
- Responsive platform that works seamlessly on mobile devices
- Recognition that customers browse/shop on phones frequently

**Smooth Checkout Process:**
- Seamless purchasing flow mentioned explicitly in business goals
- Reduced friction from discovery to transaction completion

**High-Quality Product Presentation:**
- Visual presentation quality that builds trust
- Product imagery and descriptions that justify premium pricing

**Artisan Story Integration:**
- Access to information about makers, their process, and craft philosophy
- Content that creates emotional connection beyond transactional exchange

### Implied Needs:

**Trust Signals and Social Proof:**
- Given the transition from face-to-face markets to digital, users need alternative trust-building mechanisms (reviews, return policies, secure checkout indicators, maker profiles)
- Conscious buyers likely research ethical sourcing and production practices

**Discovery and Browsing Experience:**
- Users currently discover ArtisanCrafts through pop-up markets and social media, suggesting they value serendipitous discovery
- Browsing by artisan, category, or story rather than purely functional search
- Curated collections or featured products that replicate market browsing

**Product Information Depth:**
- Materials, dimensions, care instructions, customization options
- Production time/availability transparency
- Shipping policies and timelines

**Gift Shopping Support:**
- Handcrafted items are often purchased as gifts
- Gift messaging, wrapping options, recipient personalization
- Recommendation features ("Shop by Occasion" or "Gift Guides")

**Ethical/Conscious Shopping Validation:**
- Information about artisan support model
- Sustainability practices, fair pricing, maker compensation
- Brand values alignment (why buy handmade matters)

### User Behavior/Expectations:

**Existing Customer Base:**
- Already familiar with brand from pop-up markets
- Likely motivated by values alignment (supporting independent makers)
- May have personal connections to specific artisans
- Expect continuation of personal, authentic brand experience online

**Target Expansion Audience:**
- Conscious consumers seeking alternatives to mass-market retail
- Value uniqueness, quality, and ethical production
- Willing to pay premium for handcrafted authenticity
- Research-oriented buyers who read product details and stories

**E-Commerce Table Stakes:**
- Users expect standard online shopping features even from boutique brands: search, filtering, shopping cart, secure checkout, order tracking
- Comparison with platforms like Etsy will be inevitable
- Mobile commerce expectations are high (thumb-friendly navigation, fast loading, easy checkout)

---

## 3. Known Constraints

### Constraint 1: Limited Screen Count (4 Responsive Screens)
**Description:** Final design deliverable must include only four responsive screens, each designed for both desktop (1440px) and mobile (375px), totaling 8 screen designs.

**Impact on Design:**
- Forces ruthless prioritization of which pages/flows are most critical to business and user success
- Requires strategic selection that represents core user journey while maintaining scalability
- Screens must serve as templates/patterns applicable to other undesigned pages
- Cannot design every screen in typical e-commerce site (homepage, PLP, PDP, cart, checkout, account, about, etc.)

**Design Strategy Implications:**
- Screen selection must be evidence-based (user research, task analysis, business priorities)
- Must document clear rationale for 4-screen choice
- Design system and component library must be robust enough that developers can extend patterns to additional screens
- Focus on highest-value user flows and business outcomes

### Constraint 2: Remote Development Team (No In-House Development)
**Description:** ArtisanCrafts does not have an in-house development team, requiring clear, developer-friendly handoff with comprehensive documentation.

**Impact on Design:**
- Zero opportunity for real-time clarification or iterative collaboration during build phase
- Design specifications must be exhaustively detailed and unambiguous
- Component library must include all states, variations, and edge cases
- Requires video walkthroughs and written documentation for complex interactions

**Design Strategy Implications:**
- Must create comprehensive design system with documented components
- Redlines and annotations must leave no room for interpretation
- Accessibility specs must be explicit (ARIA labels, keyboard navigation patterns, focus states)
- Interaction states (hover, active, disabled, error, success) must be fully documented
- Spacing, typography, color tokens must be precisely specified

### Constraint 3: Accessibility and Scalability Requirements
**Description:** Platform must be accessible (WCAG 2.1 AA compliance) and scalable for future growth.

**Impact on Design:**
- Design system must be built with accessibility principles from the start (color contrast, keyboard navigation, screen reader compatibility, semantic HTML structure)
- Component library must support scalability (addition of new product categories, artisan profiles, content types)
- Responsive design must adapt gracefully to various screen sizes beyond specified breakpoints
- Design tokens and patterns must accommodate future feature expansion

**Design Strategy Implications:**
- Color palette must meet 4.5:1 contrast ratio minimum for all text
- Interactive elements must meet 44x44px minimum touch target size on mobile
- Typography must be scalable and readable at various sizes
- Component architecture must follow atomic design principles for reusability
- Design system documentation must enable consistent future expansion by other designers/developers

### Constraint 4: Figma as Primary Design Tool
**Description:** All design deliverables must be created in Figma with developer handoff using Figma's Dev Mode.

**Impact on Design:**
- Must leverage Figma's component, variant, and auto-layout features for consistency
- Prototyping interactions limited to Figma's capabilities
- Design system must be structured as Figma component library
- Handoff specs auto-generated from Figma design files

**Design Strategy Implications:**
- Design system architecture must align with Figma best practices (component structure, naming conventions)
- Must use Figma's design tokens/variables for colors, typography, spacing
- Component library must demonstrate responsive behavior using auto-layout
- Developer handoff includes direct Figma Dev Mode access with specifications

---

## 4. Open Questions

### User Research Questions:

#### Primary Users (Demographics & Goals):
- **Who are the primary users?** Age range, income level, geographic location, tech savviness?
- **What motivates handmade purchases?** Gift-giving vs. personal use? Values alignment? Quality? Uniqueness?
- **How do users currently discover artisan products?** Etsy? Instagram? Local markets? Referrals?
- **What is their shopping frequency?** Occasional special purchases or regular browsing?
- **Are existing customers different from target expansion audience?** How do needs differ between loyal pop-up market customers and new digital-first users?

#### Product Features & Priorities:
- **What information is critical for purchase decisions?** Product specs vs. artisan story vs. reviews vs. price?
- **How important is artisan storytelling vs. product functionality?** Do users want in-depth maker profiles or minimal narrative?
- **What filtering/search capabilities are essential?** By category, price, artisan, material, occasion, color?
- **Do users need customization options?** Personalization, size variations, color choices?
- **What trust signals are most important?** Return policy? Reviews? Secure payment icons? Artisan verification?

#### User Flows & Screen Selection:
- **What are the primary user tasks?** Browse → Purchase? Discover artisan → Explore products? Gift shopping?
- **Which 4 screens represent the most critical journey?** Homepage? Product listing? Product detail? Checkout? Artisan profile?
- **Where do users enter the site?** Homepage? Direct to product from social media? Google search?
- **What are common paths to conversion?** Linear browse-to-buy or exploratory with returns?
- **What causes abandonment?** Unclear shipping costs? Complicated checkout? Lack of information?

### Competitive & Market Questions:

#### Competitive Landscape:
- **What do competitors (Etsy, Amazon Handmade, Uncommon Goods) do well?** Features to adopt?
- **What pain points exist in competitor experiences?** Opportunities to differentiate?
- **What features are table stakes vs. unique differentiators?** Must-haves vs. nice-to-haves?
- **How do successful artisan platforms balance storytelling with commerce?** Content-to-transaction ratio?

#### Market Positioning:
- **What gaps exist in current artisan e-commerce market?** Unmet needs or underserved audiences?
- **How can ArtisanCrafts differentiate from Etsy's mass scale?** Curation? Quality? Artisan support model?
- **What price sensitivity exists for handcrafted goods?** Premium acceptable if justified?

### Content & Information Architecture:

#### Content Strategy:
- **How much artisan narrative is desired vs. overwhelming?** Short bios vs. detailed maker stories?
- **What visual content is needed?** Product photos (how many?), artisan photos, process/workshop images?
- **What trust-building content is essential?** About page? Values statement? Artisan selection criteria?

#### Information Architecture:
- **How should products be organized?** By category? By artisan? By occasion? By material?
- **What navigation patterns best support discovery?** Mega menu? Filters? Curated collections?
- **How should artisan profiles integrate with product pages?** Embedded? Separate section? Both?

### Technical & Business:

#### Technical Feasibility:
- **What e-commerce platform will be used for backend?** Shopify? Custom? WooCommerce?
- **What payment/shipping integrations are needed?** Stripe? PayPal? Multiple carriers?
- **What content management needs exist?** How frequently are products/artisans added?

#### Business Model:
- **What is Sarah's business model?** Commission on sales? Upfront artisan fees? Hybrid?
- **How many artisans currently?** Scale implications for IA and navigation?
- **What is average order value target?** Influences upselling/cross-selling features?

---

## 5. Assumptions

### User Assumptions:

**Assumption 1: Users are conscious consumers or gift buyers.**
- **Basis:** Brand positioning around authenticity, handmade values, and premium pricing suggests values-driven audience.
- **Risk if Wrong:** Feature priorities could shift if users are primarily bargain hunters or impulse buyers.
- **Validation Method:** User interviews and survey will reveal actual motivations, price sensitivity, and shopping behaviors.

**Assumption 2: Artisan storytelling is a key differentiator and purchasing motivator.**
- **Basis:** Client explicitly emphasized artisan narratives as core value proposition.
- **Risk if Wrong:** Over-investment in storytelling content could slow checkout flow if users prioritize speed/convenience.
- **Validation Method:** Task analysis in user research will reveal how much time/attention users give to artisan content vs. product specs.

**Assumption 3: Users are comfortable with premium pricing if value is justified.**
- **Basis:** Handcrafted goods inherently cost more; conscious consumers understand this trade-off.
- **Risk if Wrong:** Price sensitivity could limit conversion if justification isn't compelling enough.
- **Validation Method:** Survey questions about acceptable price ranges for handmade items; user interviews about perceived value signals.

**Assumption 4: Target audience is tech-savvy and expects modern UX patterns.**
- **Basis:** National expansion requires reaching digitally-native users beyond local market attendees.
- **Risk if Wrong:** If audience skews older or less tech-comfortable, simpler navigation and fewer features might be better.
- **Validation Method:** Demographics data from user research; task completion analysis in usability testing.

**Assumption 5: Mobile shopping is equally important as desktop.**
- **Basis:** General e-commerce trends show mobile dominance, especially for browsing and discovery.
- **Risk if Wrong:** If users primarily research on mobile but purchase on desktop, feature priorities shift.
- **Validation Method:** Analytics from any existing sales channels (social media, pop-up pre-orders); competitive benchmarks.

### Business Assumptions:

**Assumption 6: Sarah has sufficient artisan content (photos, bios, product descriptions) ready for launch.**
- **Basis:** Not stated in brief; assuming content creation is underway or complete.
- **Risk if Wrong:** Design could be delayed if content isn't available for realistic mockups and testing.
- **Validation Method:** Stakeholder interview will clarify content readiness and creation timeline.

**Assumption 7: ArtisanCrafts will use an existing e-commerce platform (e.g., Shopify) rather than fully custom build.**
- **Basis:** Small business with remote dev team suggests SaaS platform is more feasible than custom backend.
- **Risk if Wrong:** Platform constraints could limit design possibilities or require workarounds.
- **Validation Method:** Stakeholder interview will confirm technical infrastructure plans.

**Assumption 8: Four screens will adequately represent the brand and core user journey.**
- **Basis:** Client brief states this as deliverable scope.
- **Risk if Wrong:** Users may expect fuller site experience in prototype testing.
- **Validation Method:** Clear communication in usability testing that this is MVP; test core flows thoroughly.

### Design Assumptions:

**Assumption 9: Users expect standard e-commerce patterns (cart, checkout, account) even from boutique brands.**
- **Basis:** E-commerce conventions are well-established; users bring mental models from Amazon, Etsy, etc.
- **Risk if Wrong:** Over-innovation could confuse users; under-innovation could make brand feel generic.
- **Validation Method:** Competitive analysis will establish baseline expectations; user testing will validate pattern recognition.

**Assumption 10: Artisan profiles should be prominent and easily accessible throughout the experience.**
- **Basis:** Storytelling emphasis suggests artisan-centered architecture.
- **Risk if Wrong:** Could distract from product-focused shopping if users primarily care about items, not makers.
- **Validation Method:** Card sorting and user flow mapping in research phase will reveal mental models.

---

## 6. Project Scope Summary – Draft Content

### Project Overview:
ArtisanCrafts, a handmade goods brand founded by Sarah Chen, is transitioning from seasonal pop-up markets to a full-featured online platform to support national expansion. The project will deliver a responsive e-commerce website (4 key screens for desktop and mobile) that balances artisan storytelling with seamless shopping functionality, targeting conscious consumers who value authenticity, craftsmanship, and ethical purchasing. The design must build trust through high-quality product presentation, justify premium pricing through narrative, and create a scalable foundation that reflects the brand's values while meeting modern e-commerce expectations.

### User Focus:

**Initial Hypothesis on Key User Personas:**

**Persona 1: The Conscious Consumer (Primary)**
- **Demographics:** 28-45 years old, urban/suburban, college-educated, middle-to-upper income
- **Goals:** Purchase unique, ethically-made products that align with values; support independent makers; find quality items not available in mass-market retail
- **Behaviors:** Researches brands and products thoroughly; willing to pay premium for authenticity; shares purchases on social media; values sustainability and transparency
- **Pain Points:** Difficulty finding trustworthy handmade sources; overwhelmed by Etsy's scale; wants curation without sacrificing maker connection

**Persona 2: The Thoughtful Gift Giver (Secondary)**
- **Demographics:** 30-55 years old, mixed gender, professional, middle-income+
- **Goals:** Find meaningful, personalized gifts that feel special and show care; avoid generic department store options; support small businesses
- **Behaviors:** Shops seasonally (holidays, birthdays, weddings); browses by occasion; reads product stories to explain gift choice to recipient
- **Pain Points:** Time pressure conflicts with desire for unique finds; needs confidence that gift will arrive on time and meet expectations

**Persona 3: The Brand Loyalist (Tertiary)**
- **Demographics:** Existing pop-up market customers, local to current markets, various ages
- **Goals:** Continue supporting ArtisanCrafts and familiar artisans; purchase between market events; recommend brand to others
- **Behaviors:** Already trusts brand; may follow specific artisans; less price-sensitive; values personal connection to Sarah and the mission
- **Pain Points:** Losing direct interaction with makers and founder; wants online experience to maintain personal brand feel

*(Note: These personas are initial hypotheses pending user research validation in Phase 02.)*

### Success Criteria:

**User Experience Metrics:**
- **Task Completion Rate:** >80% of users successfully complete primary tasks (find product, add to cart, complete checkout) in usability testing
- **Time on Task:** Efficient flows that don't frustrate users, particularly checkout process (benchmark against competitors)
- **User Satisfaction:** >4/5 average rating in post-task satisfaction survey
- **Error Rate:** Minimal user errors in navigation or form completion (<10% error rate per task)

**Business Metrics:**
- **Conversion Rate:** Competitive with industry benchmarks for boutique e-commerce (2-3% baseline, 5%+ target)
- **Average Order Value:** Maintain or increase AOV compared to pop-up market sales
- **Mobile Commerce Rate:** 40-60% of purchases from mobile devices, reflecting modern shopping patterns
- **Repeat Purchase Rate:** Foster loyalty translating from in-person to digital

**Engagement Metrics:**
- **Artisan Profile Views:** Measure storytelling engagement (% of users who visit artisan pages)
- **Time on Site:** Balanced metric – not too short (indicates friction) or too long (indicates confusion)
- **Pages Per Session:** Users explore multiple products/artisans, suggesting healthy discovery behavior

**Quality Metrics:**
- **Heuristic Evaluation Score:** >90% compliance with Nielsen's 10 Usability Heuristics
- **Accessibility Compliance:** 100% WCAG 2.1 AA compliance (color contrast, keyboard navigation, screen reader compatibility)
- **Performance:** Fast load times (<3 seconds on mobile), smooth interactions, no layout shifts

**Brand Metrics:**
- **Brand Perception:** Users associate site with authenticity, quality, and trustworthiness (qualitative feedback)
- **Differentiation:** Users recognize ArtisanCrafts as distinct from mass-market options (positioning validation)

### Deliverables:

**Figma Design File Contents:**
1. **Low-Fidelity Wireframes** (4 screens × 2 breakpoints = 8 wireframes)
   - Desktop (1440px, 12-column grid)
   - Mobile (375px, 4-column grid)
   - Demonstrates layout, content hierarchy, interaction patterns without visual design

2. **High-Fidelity Mockups** (4 screens × 2 breakpoints = 8 hi-fi designs)
   - Fully designed screens with final visual style applied
   - Demonstrates color, typography, imagery, branding
   - Pixel-perfect, production-ready designs

3. **Style Guide** (Comprehensive)
   - **Color Palette:** Primary, secondary, accent colors with semantic tokens; accessibility validation (contrast ratios documented)
   - **Typography System:** Font family (Inter or similar), type scale (headings H1-H6, body, captions), weights, line heights
   - **Spacing System:** 8px base unit, consistent padding/margin scale
   - **Iconography:** Icon library, sizing guidelines, usage rules
   - **Imagery Guidelines:** Photo treatment, aspect ratios, brand photography style

4. **Component Library** (Atomic Design Structure)
   - **Atoms:** Buttons (primary, secondary, text), inputs, labels, icons, avatars
   - **Molecules:** Input fields with labels, search bars, card components (product card, artisan card), navigation items
   - **Organisms:** Header with navigation, footer, product grids, artisan profile modules, cart summary
   - **States:** Hover, active, focus, disabled, error, success states for all interactive components
   - **Documentation:** Usage guidelines, dos/don'ts, responsive behavior specs

5. **Interactive Prototype**
   - Clickable flows representing primary user tasks (e.g., Homepage → Product Detail → Add to Cart → Checkout)
   - Demonstrates navigation, interaction patterns, transitions
   - Testable for usability evaluation

6. **Developer Handoff Package**
   - Redlines with measurements (spacing, sizing, positioning)
   - Design tokens exported (CSS variables or equivalent)
   - Component specifications with code-friendly naming
   - Accessibility annotations (ARIA labels, semantic HTML recommendations, keyboard navigation patterns)
   - Asset exports (icons, logos in SVG; images optimized)
   - Implementation notes for complex interactions

**Documentation Package:**
1. **User Research Report** (Phase 02 output)
   - Stakeholder interview summary
   - User interview findings (8-10 participants)
   - Survey results analysis (50+ respondents)
   - Synthesis and insights

2. **Competitive Analysis Report** (Phase 02 output)
   - Analysis of 5 competitors (Etsy, Amazon Handmade, Uncommon Goods, + 2 others)
   - Feature comparison matrix
   - Heuristic evaluation of competitor sites
   - Opportunity identification

3. **Persona Documentation** (Phase 03 output)
   - 2-3 evidence-based personas with demographics, goals, behaviors, pain points, scenarios
   - Persona visuals/templates

4. **Journey Mapping** (Phase 03 output)
   - Journey maps for primary user scenarios
   - Touchpoint analysis, pain points, opportunities

5. **Information Architecture** (Phase 04 output)
   - Sitemap showing page hierarchy (even if only 4 designed)
   - Rationale for structure
   - Card sorting results (if conducted)

6. **User Flows** (Phase 04 output)
   - Flow diagrams for primary tasks
   - Screen selection rationale document (why these 4 screens)

7. **Design Rationale Document** (Phase 05 output)
   - Explains design decisions tied to research insights
   - Style guide justification
   - Screen layout reasoning

8. **Usability Testing Report** (Phase 07 output)
   - Test plan and scenarios
   - Session findings (minimum 5 participants)
   - Iteration recommendations

9. **Heuristic Evaluation Report** (Phase 07 output)
   - Nielsen's 10 principles applied to design
   - Severity ratings for issues
   - Score summary (target >90%)

10. **Accessibility Compliance Report** (Phase 07 output)
    - WCAG 2.1 AA checklist validation
    - Contrast analysis documentation
    - Keyboard navigation testing results
    - Screen reader compatibility notes

### Constraints:

**Scope Constraints:**
- **4 Responsive Screens Maximum:** Must strategically select which pages to design; cannot deliver full site (e.g., account pages, search results, artisan directory may be out of scope)
- **Limited Iterations:** Academic timeline constrains research and testing cycles; must prioritize high-impact validation

**Technical Constraints:**
- **No In-House Development Team:** Design handoff must be exhaustive; no iterative collaboration during build phase
- **Remote Development:** Communication limited to documentation and asynchronous review
- **Figma as Sole Design Tool:** All design and prototype work must use Figma's capabilities

**Resource Constraints:**
- **Solo Designer:** No design team for collaboration or division of labor; must manage entire process independently
- **Research Participants:** Recruitment may be limited by budget/access; must maximize insights from available participants (8-10 interviews, 50+ survey responses)

**Brand/Content Constraints:**
- **Content Availability Dependent on Sarah:** Product images, artisan bios, copy may require client coordination
- **Brand Assets:** May need to create brand identity elements (logo, brand colors) if not provided
- **Photography:** Likely using placeholder or stock images for mockups if professional product photography not available

**Compliance Constraints:**
- **WCAG 2.1 AA Mandatory:** All designs must meet accessibility standards (affects color, contrast, typography, interactive elements)
- **Responsive Design Required:** Must design and validate both desktop and mobile experiences

### Assumptions:

**User Assumptions:**
- Target audience consists primarily of conscious consumers (ages 28-45, values-driven, willing to pay premium for authenticity)
- Artisan storytelling is a key purchasing motivator, not just nice-to-have content
- Users are tech-savvy and expect modern e-commerce UX patterns
- Mobile shopping is equally important as desktop browsing/purchasing

**Business Assumptions:**
- Sarah has sufficient artisan content (photos, bios, descriptions) ready for launch or can provide during design phase
- ArtisanCrafts will use an existing e-commerce platform (Shopify, WooCommerce) rather than custom-built backend
- Four screens adequately represent core user journey and brand for MVP launch
- Remote development team has experience with Figma handoff and modern frontend frameworks

**Design Assumptions:**
- Users expect standard e-commerce conventions (cart, checkout, navigation patterns) even from boutique brands
- Artisan profiles should be prominent and easily accessible throughout the experience
- Product photography will be high-quality and consistent in style across artisans
- Design system created for 4 screens will scale to additional pages in future phases

*(All assumptions will be validated or invalidated through user research in Phase 02 and stakeholder interview.)*

### Out of Scope:

**Features Not Designed (Excluded from 4-Screen Limit):**
- User account/login pages (registration, login, password reset, profile management, order history)
- Advanced search functionality (search results page, filters, sorting)
- Shopping cart page (unless selected as one of 4 core screens; may be sidebar/overlay instead)
- Full checkout flow (multi-step checkout beyond single screen if checkout is selected)
- Artisan directory/listing page (unless selected as one of 4 core screens)
- Content pages (About Us, FAQ, Shipping/Returns Policy, Contact)
- Blog or editorial content
- Wishlist/favorites functionality
- Product reviews and ratings system
- Gift customization workflow
- Promotional/sale pages

**Technical Implementation Out of Scope:**
- Backend development (database, APIs, content management system)
- E-commerce platform configuration (Shopify setup, payment gateway integration, shipping integrations)
- Actual frontend code development (this is design deliverable only)
- Email templates (order confirmation, shipping notifications)
- Analytics implementation
- SEO optimization
- Performance optimization (designer provides optimized assets, but implementation is dev responsibility)

**Research Out of Scope (Due to Resource/Timeline Constraints):**
- Quantitative usability testing with large sample sizes (>20 participants)
- A/B testing or multivariate testing
- Eye-tracking or biometric research
- Longitudinal studies or post-launch analytics analysis
- International user research (focus on U.S. market for MVP)
- Accessibility testing with disabled users (rely on WCAG compliance and automated tools)

**Design System Scope Limitations:**
- Dark mode / alternative themes
- Animation/motion design system (basic transitions only)
- Internationalization/localization (design for English only)
- Print styles or downloadable assets
- Email design system

**Business/Strategy Out of Scope:**
- Marketing strategy or campaigns
- Social media content creation
- SEO/content strategy
- Pricing strategy recommendations
- Inventory management system design
- Artisan onboarding process/portal design

*(Clear scope boundaries prevent scope creep and set realistic expectations for deliverables within project timeline and 4-screen constraint.)*

---

## Document Control

**Author:** Jim Zhao  
**Project:** ArtisanCrafts Capstone  
**Version:** 1.0  
**Date:** December 17, 2025  
**Status:** Complete – Ready for Submission  
**File Name:** `Analyzed_Project_Brief.md`  
**Export for Submission:** `Submission_AnalyzedBrief.pdf`

**Related Documents:**
- [Project README](/ArtisanCrafts/README.md)
- [Full Brief Analysis](/ArtisanCrafts/01_Discovery/brief_analysis/01_brief_analysis.md)
- [Research Questions](/ArtisanCrafts/01_Discovery/brief_analysis/02_research_questions.md)
- [Discovery Summary](/ArtisanCrafts/01_Discovery/discovery_summary.md)

---

**End of Analyzed Project Brief**
