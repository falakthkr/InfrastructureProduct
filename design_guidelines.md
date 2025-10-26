# FreightFlow Design Guidelines

## Design Approach

**Selected Approach**: Design System (Linear + Stripe hybrid)
**Rationale**: FreightFlow is a utility-focused logistics platform where trust, clarity, and operational efficiency are paramount. Drawing from Linear's clean B2B interfaces and Stripe's transaction-focused design creates the perfect foundation for a platform handling real freight and money.

**Core Principles**:
- Operational clarity over decoration
- Data density with breathing room
- Trust through consistency and polish
- Mobile-first for drivers, desktop-optimized for logistics managers

---

## Typography System

**Font Stack**: Inter (via Google Fonts CDN)
- **Display/Hero**: 600 weight, 48-72px (responsive)
- **Page Titles**: 600 weight, 32-40px
- **Section Headers**: 600 weight, 24-28px
- **Card Titles**: 600 weight, 18-20px
- **Body Large**: 400 weight, 18px, 1.6 line-height
- **Body Standard**: 400 weight, 16px, 1.5 line-height
- **Body Small**: 400 weight, 14px, 1.4 line-height
- **Labels/Meta**: 500 weight, 12-13px, uppercase tracking-wide
- **Numbers/Metrics**: 600 weight (tabular-nums for alignment)

---

## Layout & Spacing System

**Tailwind Units**: Standardize on 2, 4, 6, 8, 12, 16, 20, 24
- **Micro spacing** (inside components): 2, 4
- **Component padding**: 4, 6, 8
- **Section spacing**: 12, 16, 20, 24
- **Page margins**: 8, 12, 16

**Container Strategy**:
- **Marketing pages**: max-w-7xl with px-6 lg:px-8
- **Application dashboards**: Full-width with inner max-w-screen-2xl
- **Forms/Content**: max-w-2xl centered
- **Data tables**: Full-width within section containers

**Grid Systems**:
- **Landing features**: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 with gap-8
- **Dashboard metrics**: grid-cols-2 md:grid-cols-4 with gap-4
- **Shipment cards**: grid-cols-1 lg:grid-cols-2 xl:grid-cols-3 with gap-6

---

## Component Library

### Navigation
**Main Navigation** (Sticky top, backdrop-blur):
- Logo left (24-28px height)
- Primary links center (16px, 500 weight, gap-8)
- CTAs/Auth right (button + avatar)
- Mobile: Hamburger with slide-out drawer
- Secondary nav bar for dashboard: Tabs with active indicator (2px bottom border)

### Hero Section (Marketing)
**Layout**: Asymmetric split - 55% content / 45% visual
- Large headline (56-72px, 600 weight, tight leading)
- Subheadline (20-24px, 400 weight, max-w-2xl)
- Dual CTAs (primary + secondary) with gap-4
- Trust indicators below CTAs (metrics badges: "10,000+ shipments", "30% cost savings")
- Right side: Dashboard screenshot or route visualization mockup with subtle shadow
- Background: Minimal geometric pattern or gradient overlay

### Cards
**Shipment Card**:
- 24px padding, rounded-xl, border with subtle shadow
- Header: Status badge + shipment ID (small caps)
- Body: Grid layout - pickup/drop locations, dimensions, pricing
- Footer: Timeline indicator + action buttons
- Hover: Lift shadow, border accent

**Metric Card** (Dashboard):
- 16px padding, rounded-lg
- Large number (36-48px, 600 weight)
- Label below (12px uppercase)
- Trend indicator (arrow icon + percentage, 14px)
- Compact, scannable grid arrangement

**Carrier Card**:
- Vehicle icon/image left (48px)
- Name + rating (stars) + verification badge
- Capacity + location metadata (14px)
- Availability status indicator (dot + text)

### Forms
**Input Fields**:
- 12px padding vertical, 16px horizontal
- 14px text size
- Labels: 13px, 500 weight, 8px margin-bottom
- Helper text: 12px below input, 4px margin-top
- Error state: Red accent border + error icon + message
- Rounded-lg borders

**Button Hierarchy**:
- **Primary**: 12px vertical padding, 24px horizontal, 600 weight, rounded-lg, full shadow on hover
- **Secondary**: Same padding, border-2, no fill, 500 weight
- **Ghost**: Minimal padding, text-only with icon, hover background
- **Icon-only**: 40px square, centered icon, rounded-lg
- States: Hover lifts slightly, active presses down, disabled reduces opacity

### Data Displays
**Route Visualization**:
- Map component: Full section height (min-h-96)
- Route lines with direction indicators
- Location pins: Pickup (circle), Drop (square), Waypoints (small circles)
- Info cards overlay on map (absolute positioned, 16px from edges)

**Tracking Timeline**:
- Vertical line with nodes (12px circles)
- Active node: Filled, larger (16px)
- Completed: Filled with checkmark icon
- Future: Outlined
- Each node: Timestamp + status text + 8px padding

**Pricing Table**:
- Comparison grid: 3-4 columns
- Header: Plan name (24px, 600 weight)
- Pricing: Large number (48px) + period (14px)
- Feature list: Checkmark icons + 16px text
- CTA button at bottom (full-width within column)

**Dashboard Table**:
- Sticky header (backdrop-blur)
- Zebra striping (subtle) for rows
- 12px vertical padding per row
- Left-aligned text, right-aligned numbers
- Action column (icons) always right-most
- Sortable headers with caret icons

### Status Indicators
**Badges**:
- 6px vertical padding, 12px horizontal
- Rounded-full
- 12px text, 600 weight, uppercase tracking-wide
- States: In-Transit, Delivered, Pending, Cancelled (no colors specified)

**Live Indicators**:
- Pulsing dot (8px) + "Live" text (12px, 500 weight)
- Used for active tracking, online drivers

---

## Page Layouts

### Landing Page Structure
1. **Hero** (80vh): Asymmetric content/visual split, trust badges
2. **Value Props** (py-24): 3-column grid of benefit cards with icons
3. **How It Works** (py-20): Alternating content blocks (text + visualization)
4. **Metrics/Social Proof** (py-16): 4-column stats grid + testimonial carousel
5. **Platform Features** (py-24): Tabbed interface showing shipper/carrier views with screenshots
6. **Pricing** (py-20): 3-tier comparison table
7. **CTA Section** (py-20): Centered headline + dual CTAs + trust footer
8. **Footer** (py-16): Multi-column (Company, Product, Resources, Contact) + newsletter signup

### Dashboard Layout (Shipper View)
- **Top bar** (64px height): Logo, search, notifications, profile
- **Side navigation** (240px width): Collapsible on mobile
  - Dashboard, Shipments, Tracking, Pricing, Reports, Settings
  - Each item: Icon (20px) + label (15px), 12px padding vertical
- **Main content area**: 
  - Page header (24px title, breadcrumbs, action buttons)
  - Metrics row (4-card grid, 16px gap)
  - Content sections (tables/cards with 20px spacing)
  - Filters sidebar (right, 280px width, collapsible)

### Driver Mobile App (PWA)
- **Top bar** (56px): Back + page title + context menu
- **Status card** (fixed top after nav): Current earnings, trips today, rating
- **Main feed**: Assignment cards, full-width, 12px gap
- **Bottom nav** (60px): Home, Routes, Earnings, Profile (icons + labels)
- **Floating action button**: For quick check-in/POD capture

### Shipment Creation Flow
- **Progress stepper** (top): 4 steps with connecting lines
- **Form sections**: Single column, max-w-2xl, 20px gap between sections
- **Section cards**: Rounded borders, 24px padding
- **Summary sidebar** (right, 320px): Sticky, shows pricing as user fills form
- **Action bar** (bottom, sticky): Back + Save Draft + Continue buttons

---

## Icons & Imagery

**Icons**: Heroicons (outline for navigation, solid for status/actions)
- Consistent 20-24px sizing
- Inline with text or standalone in cards
- Key icons: Truck, Package, MapPin, Clock, CurrencyRupee, User, CheckCircle

### Images Strategy

**Hero Section Image**: 
- Right-side placement (45% width)
- Content: Clean dashboard screenshot showing route optimization map with multiple shipment pins and optimized routes
- Treatment: Subtle shadow, slight tilt (rotate-1), rounded-lg borders
- Mobile: Hidden, content takes full width

**Feature Section Images**:
- **Route optimization visual**: Isometric-style map showing before/after route efficiency
- **Driver app mockup**: Phone frame showing active delivery interface
- **Dashboard analytics**: Screenshot of metrics and reports interface
- Placement: Alternating left/right in feature sections

**Testimonial Section**:
- Circular avatars (48-64px) for shipper/carrier testimonials
- Company logos below quotes (grayscale, 80px max-width)

**Trust/Proof Section**:
- Partner logos (grayscale, uniform height 40px)
- Certification badges if applicable

---

## Animations & Micro-interactions

**Minimal Animation Strategy** (use sparingly):
- **Hero entry**: Subtle fade-up for headline (300ms delay)
- **Card hovers**: Lift shadow (150ms ease-out)
- **Button states**: Scale 0.98 on active (100ms)
- **Data loading**: Skeleton screens (pulsing gradient)
- **Route drawing**: Animated polyline drawing on tracking map (1.5s)
- **Status changes**: Badge color transition (200ms)

**Avoid**: Scroll-triggered animations, parallax, complex transitions

---

## Responsive Breakpoints

- **Mobile**: < 768px (single column, stacked navigation)
- **Tablet**: 768-1024px (2-column grids, side nav overlay)
- **Desktop**: > 1024px (multi-column, full dashboard layout)
- **Wide**: > 1536px (max-width containers, optimized data tables)

**Key Responsive Patterns**:
- Hero: Stacked on mobile, split on desktop
- Grids: 1 col → 2 col → 3-4 col
- Forms: Full-width mobile, centered constrained desktop
- Navigation: Bottom bar mobile, side rail desktop
- Tables: Horizontal scroll mobile, full view desktop

---

## Accessibility Implementation

- **Focus states**: 2px offset ring on all interactive elements
- **Skip links**: "Skip to main content" for keyboard users
- **ARIA labels**: On all icon-only buttons and controls
- **Color contrast**: Text meets WCAG AA minimum (will be verified with color selection)
- **Form validation**: Real-time with clear error messages
- **Keyboard navigation**: Logical tab order, enter to submit, escape to close
- **Screen reader**: Semantic HTML, proper heading hierarchy (h1 → h6)

---

This design system creates a professional, trust-worthy logistics platform that balances operational efficiency with modern web polish. The Linear-inspired cleanliness combined with Stripe's transactional clarity ensures users feel confident managing real freight and payments through FreightFlow.