# Design Guidelines: Wallet Management System

## Design Approach

**Selected Approach**: Modern Administrative Dashboard (Material Design foundation with Linear-inspired refinement)

**Justification**: This is a data-intensive administrative tool requiring clarity, efficiency, and trust. Drawing from Material Design's robust component library while incorporating Linear's clean typography and spatial principles ensures a professional, focused interface.

**Key Design Principles**:
- Clarity over decoration: Information hierarchy drives every decision
- Efficient data density: Display maximum useful information without overwhelming
- Trust through polish: Precise spacing and typography convey professionalism
- Task-oriented flows: Minimize clicks, maximize speed

---

## Typography System

**Font Families**:
- Primary: Inter (via Google Fonts) - all UI elements, forms, tables
- Monospace: JetBrains Mono - wallet numbers, card numbers, phone numbers

**Hierarchy**:
- Page Titles: Inter Bold, 32px (text-3xl), tight letter-spacing
- Section Headers: Inter Semibold, 24px (text-2xl)
- Card Titles: Inter Semibold, 18px (text-lg)
- Body Text: Inter Regular, 15px (text-base)
- Labels: Inter Medium, 13px (text-sm)
- Captions/Metadata: Inter Regular, 12px (text-xs)
- Data Fields (numbers): JetBrains Mono Regular, 14px

**Text Treatment**:
- Generous line-height (1.6) for readability in data tables
- Consistent label/input vertical rhythm
- Monospace numbers for easy scanning and comparison

---

## Layout System

**Spacing Primitives**: Use Tailwind units of **2, 4, 6, 8, 12, 16**
- Micro spacing: 2 (8px) - between related elements
- Component padding: 4 (16px) - inside cards, buttons
- Section spacing: 8 (32px) - between major sections
- Page margins: 12 (48px) - outer containers
- Hero/major spacing: 16 (64px) - dramatic separation

**Grid Structure**:
- Dashboard: 12-column grid with 16px gutters
- Form layouts: Single column max-w-2xl for focused data entry
- Data tables: Full-width with responsive horizontal scroll
- Statistics cards: 3-column grid on desktop (grid-cols-1 md:grid-cols-3)

**Container Strategy**:
- Dashboard wrapper: max-w-7xl mx-auto px-6
- Forms: max-w-2xl mx-auto
- Full-width tables: w-full with internal max-w-7xl

---

## Component Library

### Navigation & Layout

**Sidebar Navigation** (for admin123mhmdalko):
- Fixed left sidebar, 260px width
- Logo/brand at top with 16px padding
- Navigation items: 44px height (optimal touch target)
- Active state: subtle background treatment
- Collapsed state on mobile (hamburger icon)

**Top Bar**:
- 64px height, fixed position
- Left: Menu toggle (mobile) or breadcrumb (desktop)
- Right: Search icon, user profile, logout button
- Divider line at bottom (1px)

### Authentication

**Login Screen**:
- Centered card layout (max-w-md)
- Simple, focused form
- Large input fields (48px height)
- Single prominent login button
- Minimal branding/logo at top
- No background imagery - clean, professional

### Forms

**Input Fields**:
- Height: 48px (touch-friendly)
- Border: 2px solid, rounded-lg (8px radius)
- Label above input: 13px, medium weight
- Placeholder: 14px, subtle styling
- Focus state: thicker border, subtle shadow
- Required fields: asterisk (*) in label
- Optional fields: "(اختياري)" suffix in label

**Form Layout**:
- Vertical stacking with 24px spacing between fields
- Labels: 8px margin-bottom
- Field groups: 32px spacing between groups
- Submit button: Full-width on mobile, right-aligned on desktop

**Add Wallet Form**:
- Owner Name: Text input (required)
- Wallet Number: Text input with monospace font (required)
- Phone Number: Tel input with country code support (optional)
- Card Number: Text input with formatted display (optional)
- Timestamp: Auto-displayed, read-only, 12px caption text

### Data Display

**Table Design**:
- Header: Sticky position, semibold text, 14px
- Row height: 56px for comfortable scanning
- Alternating row treatment for easier reading
- Hover state: subtle background change
- Cell padding: 12px horizontal, 16px vertical
- Right-align numbers, left-align text
- Responsive: Horizontal scroll on mobile

**Columns** (admin123mhmdalko view):
1. Owner Name (bold, 15px)
2. Wallet Number (monospace, 14px)
3. Phone Number (monospace, if exists)
4. Card Number (monospace, masked, if exists)
5. Date Added (13px, medium weight)
6. Actions (icons: edit, delete)

**Columns** (namemhafd view):
1. Owner Name only (bold, 15px)
2. Date Added (13px, medium weight)

**Empty States**:
- Centered icon (48px)
- Primary message (18px)
- Secondary message (14px)
- Call-to-action button

### Search & Filtering

**Search Bar**:
- Full-width on mobile, 400px max-width on desktop
- 44px height
- Search icon left, clear icon right (when active)
- Rounded-full (9999px)
- Prominent placement: top of data table
- Real-time filtering (no search button)
- Placeholder: "ابحث عن اسم المالك، رقم المحفظة..."

**Search Results**:
- Highlight matching text
- Result count display
- Instant filtering of table

### Statistics Dashboard

**Stat Cards** (3-column grid):
- Card height: 120px
- Padding: 24px
- Rounded corners: 12px
- Shadow: subtle elevation
- Label: 13px, medium weight, uppercase
- Value: 36px, bold
- Change indicator: 13px with icon (up/down arrow)

**Stat Metrics**:
1. Total Wallets
2. Added Today
3. Added This Week

### Buttons

**Primary Action Button** (Add Wallet, Submit):
- Height: 48px
- Padding: 0 32px
- Rounded: 8px
- Font: 15px, semibold
- Shadow on hover: medium elevation

**Secondary Button** (Cancel, Back):
- Same dimensions as primary
- Outlined style with 2px border

**Icon Buttons** (Edit, Delete, Search):
- 40px × 40px
- Rounded: 6px
- Icon: 20px

**Logout Button**:
- Small size: 36px height
- Minimal styling, icon + text

### Modals & Overlays

**Confirmation Dialogs** (Delete wallet):
- Centered modal: max-w-md
- Title: 20px, semibold
- Message: 15px
- Two-button layout: Cancel (left), Confirm (right)
- Backdrop: semi-transparent overlay

**Toast Notifications**:
- Fixed top-right position
- Width: 360px max
- Auto-dismiss: 3 seconds
- Icon + message layout
- Slide-in animation

### Icons

**Icon System**: Heroicons (outline for navigation, solid for actions)
- Consistent 20px size for UI icons
- 24px for feature icons
- 16px for inline icons

**Key Icons**:
- Dashboard: home
- Add Wallet: plus-circle
- Search: magnifying-glass
- Edit: pencil
- Delete: trash
- User: user-circle
- Logout: arrow-right-on-rectangle

---

## Animations

**Minimal Motion Philosophy**: Use sparingly for feedback only

**Permitted Animations**:
- Button press: subtle scale (0.98) on active
- Form submission: spinner during loading
- Toast notifications: slide-in from top-right
- Modal appearance: fade + scale (0.95 to 1.0), 200ms
- Table row hover: background transition, 150ms

**No Animations**:
- Page transitions
- Scroll effects
- Decorative movements

---

## Images

**No Hero Images**: This is a functional admin tool - no marketing imagery needed

**Icons Only**:
- Login page: Simple icon logo (64px)
- Empty states: Illustrative icons (96px)
- User profile: Avatar placeholder (40px)

**Image Strategy**: Focus purely on data and functionality. Any imagery should be functional (user avatars, icons) not decorative.

---

## Accessibility

- All form inputs have visible labels
- Focus indicators: 3px outline offset 2px
- Minimum touch target: 44px × 44px
- Color contrast: Ensure AAA standard for text
- Keyboard navigation: Full support for tab through forms and tables
- Screen reader labels: All icons and actions
- Error messages: Clear, specific, positioned near relevant field

---

## Responsive Behavior

**Mobile** (< 768px):
- Sidebar becomes drawer (slide from left)
- Tables: Horizontal scroll with sticky first column
- Forms: Full-width inputs with 16px side padding
- Stat cards: Stack vertically
- Search: Full-width with 16px margins

**Tablet** (768px - 1024px):
- Condensed sidebar (icons only with tooltips)
- 2-column stat grid
- Maintain table structure

**Desktop** (> 1024px):
- Full sidebar navigation
- 3-column stat grid
- Optimal table display
- Right-aligned form actions