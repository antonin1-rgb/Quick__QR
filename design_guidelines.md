# QuickQR - Design Guidelines

## Design Approach
**System-Based Approach** using Material Design principles with modern web adaptations. This utility-focused application prioritizes speed, clarity, and mobile-first usability over decorative elements.

## Core Design Principles
1. **Action-First Interface** - Main functions immediately accessible
2. **Minimal Cognitive Load** - Clear visual hierarchy, single-purpose screens
3. **Speed & Efficiency** - Instant feedback, smooth transitions
4. **Mobile-Optimized** - Touch-friendly targets, thumb-zone consideration

---

## Color Palette

### Light Mode
- **Primary**: 239 84% 67% (vibrant purple-pink)
- **Primary Variant**: 258 90% 66% (deeper purple)
- **Background**: 0 0% 98%
- **Surface**: 0 0% 100%
- **Text Primary**: 240 10% 15%
- **Text Secondary**: 240 5% 45%
- **Border**: 240 6% 90%
- **Success**: 142 71% 45%
- **Error**: 0 84% 60%

### Dark Mode
- **Primary**: 239 84% 67%
- **Primary Variant**: 258 90% 66%
- **Background**: 240 10% 10%
- **Surface**: 240 10% 15%
- **Text Primary**: 0 0% 95%
- **Text Secondary**: 240 5% 65%
- **Border**: 240 6% 25%
- **Success**: 142 71% 45%
- **Error**: 0 84% 60%

---

## Typography
- **Primary Font**: Inter (Google Fonts)
- **Headings**: 700 weight, tight tracking
- **Body**: 400 weight, relaxed line-height (1.6)
- **Scale**: 
  - H1: text-4xl (36px)
  - H2: text-2xl (24px)
  - H3: text-xl (20px)
  - Body: text-base (16px)
  - Small: text-sm (14px)

---

## Layout System

### Spacing Scale
Consistent use of Tailwind units: **4, 6, 8, 12, 16, 24** (p-4, m-6, gap-8, py-12, px-16, py-24)

### Grid Structure
- **Mobile**: Single column, full-width actions
- **Tablet/Desktop**: max-w-6xl centered container
- **Component Spacing**: gap-6 between cards, py-8 section padding

### Screen Layouts

**Main Dashboard** (No Hero Section):
- Sticky header with logo and theme toggle (h-16, border-b)
- Two primary action cards prominently displayed (grid-cols-1 md:grid-cols-2)
- History section below with card-based list
- Ad placement between action cards and history

**Scanner Screen**:
- Full-screen camera view
- Floating scan result card with backdrop blur
- Bottom action bar for copy/open/share

**Generator Screen**:
- Input form in centered card (max-w-md)
- QR preview with customization panel side-by-side on desktop
- Download/share buttons below preview

---

## Component Library

### Primary Actions
- **Large Touch Targets**: min-h-32, rounded-2xl cards
- **Icon + Label**: Centered vertical stack, icon size-12
- **Elevation**: shadow-lg on light, border on dark
- **States**: Subtle scale on tap (scale-98), primary color ring on focus

### QR Display
- **Container**: Centered, white background always (for scannability)
- **Size**: Responsive - w-64 on mobile, w-80 on desktop
- **Download Format**: PNG, 512x512px base resolution

### Customization Panel
- **Color Picker**: Grid of preset colors (grid-cols-4, gap-3)
- **Style Toggles**: Segmented control (rounded, square, dots patterns)
- **Live Preview**: Updates QR in real-time

### History Items
- **Card Layout**: Thumbnail + metadata + actions
- **Thumbnail**: 64x64px QR preview, rounded-lg
- **Metadata**: Title, timestamp, category badge
- **Actions**: Icon buttons (copy, share, delete)

### Ad Placements
- **Banner Ads**: Fixed bottom on mobile (h-16), inline between sections on desktop
- **Interstitial Points**: After QR generation success, after 3 scans
- **Ad Container**: Subtle border, "Ad" label (text-xs, opacity-50)

---

## Navigation & Flow

### Bottom Navigation (Mobile)
- Fixed bottom bar, 4 icons: Scanner, Generator, History, Settings
- Active state: primary color, inactive: text-secondary
- Safe area padding for notched devices

### Desktop Navigation
- Horizontal tabs in header
- Persistent actions available from any screen

---

## Iconography
Use **Heroicons** (outline style) via CDN:
- Camera icon (scanner)
- QrCode icon (generator)
- Clock icon (history)
- Cog icon (settings)
- Share, Download, Copy, Trash icons for actions

---

## Animations
**Minimal & Purposeful**:
- Scan success: Gentle scale + checkmark (300ms)
- QR generation: Fade in (200ms)
- Card interactions: Subtle lift (100ms)
- Screen transitions: Slide (250ms ease-out)
- **No** continuous animations or distracting effects

---

## Accessibility
- Minimum touch target: 44x44px
- Focus rings visible on keyboard navigation
- Screen reader labels for all icon buttons
- High contrast in both modes (WCAG AA)
- Dark mode respects system preference

---

## Images
**No Hero Image Required** - This is a utility-first interface.

**Image Usage**:
- Empty state illustrations (simple line art, max-w-xs centered)
- QR code thumbnails in history (functional, not decorative)
- Category icons for organization (16x16px, monochrome)

All images should be minimal, functional, and never decorative. Focus remains on speed and action.