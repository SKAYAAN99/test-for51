# COOL COMFORT — PHASE 1 BLUEPRINT
### Architecture, Design System & Engineering Specification
**Version 1.0 · Prepared for Development Handoff**

---

> **Studio Direction:** Dyson × Porsche × Cinematic Luxury
> This document is the single source of truth for all design and engineering decisions.
> Nothing ships without grounding in this blueprint.

---

## TABLE OF CONTENTS

1. [Project Folder Structure](#1-project-folder-structure)
2. [Design System Tokens](#2-design-system-tokens)
3. [Typography System](#3-typography-system)
4. [Spacing & Layout Grid](#4-spacing--layout-grid)
5. [Motion System](#5-motion-system)
6. [Component Library](#6-component-library)
7. [Page Wireframes](#7-page-wireframes)
8. [Three.js Architecture](#8-threejs-architecture)
9. [Firestore Database Schema](#9-firestore-database-schema)
10. [Admin Panel Architecture](#10-admin-panel-architecture)
11. [Technician Panel Architecture](#11-technician-panel-architecture)
12. [Responsive Breakpoint System](#12-responsive-breakpoint-system)
13. [Admin Editable Fields Registry](#13-admin-editable-fields-registry)
14. [PWA & Performance Targets](#14-pwa--performance-targets)

---

## 1. PROJECT FOLDER STRUCTURE

```
coolcomfort/
│
├── index.html                        ← Entry point (public-facing site)
├── manifest.json                     ← PWA manifest
├── service-worker.js                 ← Offline caching
├── firebase.json                     ← Firebase hosting config
├── .firebaserc                       ← Firebase project alias
│
├── assets/
│   ├── fonts/
│   │   ├── ClashDisplay/
│   │   │   ├── ClashDisplay-Light.woff2
│   │   │   ├── ClashDisplay-Regular.woff2
│   │   │   ├── ClashDisplay-Medium.woff2
│   │   │   ├── ClashDisplay-Semibold.woff2
│   │   │   └── ClashDisplay-Bold.woff2
│   │   ├── Inter/                    ← Self-hosted for performance
│   │   │   ├── Inter-300.woff2
│   │   │   ├── Inter-400.woff2
│   │   │   ├── Inter-500.woff2
│   │   │   └── Inter-600.woff2
│   │   └── IBMPlexMono/
│   │       ├── IBMPlexMono-400.woff2
│   │       └── IBMPlexMono-500.woff2
│   │
│   ├── images/
│   │   ├── logo/
│   │   │   ├── logo.svg
│   │   │   ├── logo-white.svg
│   │   │   └── logo-mark.svg         ← Icon only, for favicon/app icon
│   │   ├── og/
│   │   │   └── og-image.jpg          ← 1200×630 Open Graph image
│   │   └── uploads/                  ← Admin-uploaded content (Firebase Storage)
│   │       └── .gitkeep
│   │
│   └── icons/
│       ├── services/                 ← SVG icons for service cards
│       │   ├── ac.svg
│       │   ├── refrigerator.svg
│       │   ├── washing-machine.svg
│       │   ├── microwave.svg
│       │   ├── water-cooler.svg
│       │   └── commercial-ac.svg
│       └── ui/                       ← UI chrome icons
│           ├── arrow-right.svg
│           ├── chevron-down.svg
│           ├── close.svg
│           └── menu.svg
│
├── css/
│   ├── tokens.css                    ← Design tokens (single source of truth)
│   ├── reset.css                     ← Minimal opinionated reset
│   ├── typography.css                ← Font-face declarations, type scale
│   ├── layout.css                    ← Grid, containers, section spacing
│   ├── components/
│   │   ├── nav.css
│   │   ├── hero.css
│   │   ├── trust-bar.css
│   │   ├── services.css
│   │   ├── pricing.css
│   │   ├── diagnostic.css
│   │   ├── reviews.css
│   │   ├── areas.css
│   │   ├── contact.css
│   │   ├── footer.css
│   │   ├── modals.css
│   │   ├── cursor.css
│   │   └── notifications.css
│   ├── admin/
│   │   ├── admin-panel.css
│   │   └── technician-panel.css
│   ├── animations.css                ← Keyframes & transition utilities
│   └── utilities.css                 ← Atomic helpers (sr-only, etc.)
│
├── js/
│   ├── core/
│   │   ├── firebase.js               ← Firebase init & auth
│   │   ├── store.js                  ← Data store (Firestore reads/writes)
│   │   ├── router.js                 ← Hash-based routing for panels
│   │   └── events.js                 ← Custom event bus
│   │
│   ├── sections/
│   │   ├── nav.js                    ← Scroll behavior, mobile menu
│   │   ├── hero.js                   ← Hero orchestration + canvas init
│   │   ├── trust.js                  ← Counter animations
│   │   ├── services.js               ← Service cards behavior
│   │   ├── pricing.js                ← Pricing tab logic
│   │   ├── diagnostic.js             ← Diagnostic lab logic
│   │   ├── reviews.js                ← Review slider
│   │   ├── areas.js                  ← Areas tag cloud
│   │   └── contact.js                ← Form submission & WhatsApp
│   │
│   ├── three/
│   │   ├── scene.js                  ← Scene, camera, renderer setup
│   │   ├── ac-model.js               ← Split AC model builder
│   │   ├── airflow.js                ← Signature "Cinematic Air Flow" effect
│   │   ├── particles.js              ← Ambient dust particle system
│   │   ├── lighting.js               ← Lighting rig
│   │   └── diagnostic-3d.js          ← Diagnostic lab 3D element
│   │
│   ├── admin/
│   │   ├── auth.js                   ← OTP auth flow (Firebase Phone Auth)
│   │   ├── panel.js                  ← Admin panel renderer & controller
│   │   ├── editor.js                 ← Inline content editor
│   │   ├── bookings.js               ← Booking management
│   │   ├── customers.js              ← Customer database view
│   │   └── invoice.js                ← Invoice generator
│   │
│   ├── technician/
│   │   ├── auth.js                   ← Technician login
│   │   ├── dashboard.js              ← Job queue view
│   │   └── tracker.js                ← Repair status updater
│   │
│   └── utils/
│       ├── cursor.js                 ← Custom cursor
│       ├── scroll-observer.js        ← IntersectionObserver wrapper
│       ├── counter.js                ← Animated number counters
│       ├── toast.js                  ← Notification system
│       ├── date.js                   ← Date formatting helpers
│       └── whatsapp.js               ← WhatsApp message builder
│
└── panels/
    ├── admin.html                    ← Standalone admin panel page
    └── technician.html               ← Standalone technician panel page
```

---

## 2. DESIGN SYSTEM TOKENS

### 2.1 Color Tokens

```css
/* ============================================================
   COOL COMFORT — DESIGN TOKENS v1.0
   Palette Direction: Midnight Engineering × Cold Precision
   ============================================================ */

:root {

  /* ── Core Surfaces ─────────────────────────────────────── */
  --color-void:       #0A0C10;   /* Page background. Near-black with cold blue undertone */
  --color-depth:      #0E1118;   /* Slightly lifted surface. Hero areas */
  --color-graphite:   #20242C;   /* Cards, panels, modals */
  --color-slate:      #2C3240;   /* Elevated cards on hover */
  --color-mist:       #3A4050;   /* Borders, dividers */
  --color-steel:      #6B7585;   /* Secondary text, placeholders */
  --color-cloud:      #A8B0BE;   /* Body text, labels */
  --color-frost:      #F7F9FB;   /* Primary text. Slightly cool, not pure white */
  --color-white:      #FFFFFF;   /* Absolute white, used sparingly */

  /* ── Accent Colors ──────────────────────────────────────── */
  --color-steel-blue:       #3A6EA5;   /* Primary accent — controlled, engineered */
  --color-steel-blue-dim:   #2A5280;   /* Depressed state */
  --color-steel-blue-glow:  rgba(58, 110, 165, 0.16);
  --color-steel-blue-trace: rgba(58, 110, 165, 0.06);  /* For subtle bg tints */

  --color-champagne:        #C8B68A;   /* Premium marker. Prices, awards, highlights */
  --color-champagne-dim:    rgba(200, 182, 138, 0.12);

  /* ── Airflow Signature ──────────────────────────────────── */
  --color-airflow-core:     rgba(190, 220, 255, 0.55);  /* Bright centre of air trail */
  --color-airflow-mid:      rgba(140, 190, 240, 0.18);  /* Mid falloff */
  --color-airflow-edge:     rgba(100, 160, 220, 0.04);  /* Near-invisible edge */

  /* ── Semantic / Functional ──────────────────────────────── */
  --color-success:    #2ECC8A;
  --color-warning:    #E8A84A;
  --color-error:      #E05C5C;
  --color-info:       #4A90C4;
  --color-whatsapp:   #25D366;

  /* ── Borders ────────────────────────────────────────────── */
  --border-subtle:    1px solid rgba(255,255,255,0.05);
  --border-default:   1px solid rgba(255,255,255,0.09);
  --border-prominent: 1px solid rgba(255,255,255,0.16);
  --border-accent:    1px solid rgba(58, 110, 165, 0.35);
  --border-champagne: 1px solid rgba(200, 182, 138, 0.25);

  /* ── Shadows ────────────────────────────────────────────── */
  --shadow-card:  0 1px 3px rgba(0,0,0,0.4), 0 8px 24px rgba(0,0,0,0.25);
  --shadow-float: 0 4px 12px rgba(0,0,0,0.3), 0 24px 64px rgba(0,0,0,0.4);
  --shadow-modal: 0 0 0 1px rgba(255,255,255,0.06), 0 32px 80px rgba(0,0,0,0.7);
  --shadow-glow:  0 0 40px rgba(58, 110, 165, 0.2);

}
```

### 2.2 Color Usage Rules

```
HIERARCHY — who uses what:

Page backgrounds      → --color-void
Section alternates    → --color-depth
Cards & surfaces      → --color-graphite
Hover states          → --color-slate
Borders               → --color-mist (default), --color-steel-blue (accent)
Primary text          → --color-frost
Secondary text        → --color-cloud
Tertiary / disabled   → --color-steel
CTAs                  → --color-steel-blue fill, --color-frost text
Prices / Premium      → --color-champagne (IBM Plex Mono)
Airflow effect        → --color-airflow-* (Three.js only)

RATIO ENFORCEMENT:
  95% — void/depth/graphite surfaces
   4% — steel-blue accent touches
   1% — champagne (prices, awards only)

FORBIDDEN COMBOS:
  ✗ Gradients on backgrounds (hero or otherwise)
  ✗ Multiple accent colors in one section
  ✗ --color-white on backgrounds (too harsh)
  ✗ Neon or oversaturated tones anywhere
```

---

## 3. TYPOGRAPHY SYSTEM

### 3.1 Font Stack

```
DISPLAY    → Clash Display
  Roles:   Hero headline, section titles, pricing numbers
  Weights: Semibold (600), Bold (700)
  Features: Tight tracking, large sizes only (40px+)
  Rule:    Maximum 3 instances per page. Earn every use.

BODY       → Inter
  Roles:   Body copy, nav, labels, form inputs, subtitles
  Weights: Light (300), Regular (400), Medium (500), Semibold (600)
  Features: Optical size enabled, slightly tight tracking

UTILITY    → IBM Plex Mono
  Roles:   Prices, tracking IDs, booking refs, stats, code
  Weights: Regular (400), Medium (500)
  Features: Tabular numbers, uppercase often
  Rule:    Data that needs precision. Never decorative.
```

### 3.2 Type Scale

```css
:root {

  /* ── Display Scale (Clash Display) ─── */
  --type-display-xl:  clamp(64px, 8vw, 112px);   /* Hero headline */
  --type-display-lg:  clamp(48px, 6vw, 80px);    /* Section hero titles */
  --type-display-md:  clamp(36px, 4.5vw, 60px);  /* Subsection titles */
  --type-display-sm:  clamp(28px, 3.5vw, 44px);  /* Card titles */

  /* ── Body Scale (Inter) ──────────────── */
  --type-body-xl:     20px;   /* Large body text, hero sub */
  --type-body-lg:     17px;   /* Article body, card desc */
  --type-body-md:     15px;   /* Default body */
  --type-body-sm:     13px;   /* Captions, labels */
  --type-body-xs:     11px;   /* Micro-labels, badges */

  /* ── Mono Scale (IBM Plex Mono) ──────── */
  --type-mono-lg:     28px;   /* Large prices */
  --type-mono-md:     18px;   /* Stats, inline prices */
  --type-mono-sm:     14px;   /* Booking IDs, ref numbers */
  --type-mono-xs:     12px;   /* Metadata */

  /* ── Line Heights ────────────────────── */
  --lh-tight:   1.05;   /* Display headlines */
  --lh-snug:    1.25;   /* Large subheadings */
  --lh-normal:  1.55;   /* Body text */
  --lh-relaxed: 1.75;   /* Long-form copy */

  /* ── Letter Spacing ──────────────────── */
  --ls-display:   -0.04em;  /* Clash Display — tight */
  --ls-heading:   -0.02em;  /* Inter headings */
  --ls-body:      -0.01em;  /* Inter body */
  --ls-label:      0.08em;  /* Small uppercase labels */
  --ls-caption:    0.12em;  /* Eyebrow labels */
  --ls-mono:       0.00em;  /* IBM Plex Mono — neutral */

}
```

### 3.3 Typography Components

```
EYEBROW       IBM Plex Mono, 11px, 0.12em tracking, uppercase, --color-steel-blue
HEADLINE      Clash Display, display-xl, -0.04em, --color-frost
SUBHEADLINE   Inter Light 300, body-xl, --color-cloud
SECTION TITLE Clash Display, display-md, -0.03em, --color-frost
BODY COPY     Inter Regular 400, body-md, 1.55 lh, --color-cloud
CARD LABEL    Inter Medium 500, body-sm, 0.08em, --color-steel uppercase
PRICE         IBM Plex Mono Medium, mono-lg, --color-champagne
STAT NUMBER   IBM Plex Mono Medium, mono-lg, --color-frost
NAV LINK      Inter Regular 400, body-sm, --color-cloud → --color-frost hover
BUTTON TEXT   Inter Semibold 600, body-sm, 0.02em, uppercase
CAPTION       Inter Regular 400, body-xs, 0.12em, --color-steel uppercase
```

---

## 4. SPACING & LAYOUT GRID

### 4.1 Spacing Scale

```css
:root {
  --space-1:    4px;
  --space-2:    8px;
  --space-3:    12px;
  --space-4:    16px;
  --space-5:    24px;
  --space-6:    32px;
  --space-7:    48px;
  --space-8:    64px;
  --space-9:    80px;
  --space-10:   96px;
  --space-11:  128px;
  --space-12:  160px;
  --space-13:  200px;

  /* ── Section Rhythm ── */
  --section-padding-y:    clamp(80px, 10vw, 160px);
  --section-padding-x:    clamp(24px, 7vw, 100px);

  /* ── Container ── */
  --container-max:       1400px;
  --container-reading:    680px;  /* Long text blocks */
  --container-wide:      1600px;  /* Full-bleed sections with padding */
}
```

### 4.2 Grid System

```
DESKTOP (≥1280px)   12-column, 24px gutter, 100px outer margin
LAPTOP (≥1024px)    12-column, 20px gutter, 60px outer margin
TABLET (≥768px)      8-column, 16px gutter, 40px outer margin
MOBILE (≥390px)      4-column, 16px gutter, 24px outer margin

SECTION COLUMN PATTERNS:
  Hero:              7 + 5 (content + 3D canvas)
  Trust bar:         4 equal columns
  Services:          3 × 2 grid
  Pricing:           4 equal (2 × 2 on tablet)
  Diagnostic:        5 + 7 (text + interactive)
  Reviews:           slider, 3 visible
  Contact:           5 + 7 (info + form)
  Footer:            4 + 8 (logo/tagline + nav columns)
```

---

## 5. MOTION SYSTEM

### 5.1 Easing Tokens

```css
:root {
  /* Signature eases — these define the brand's physical feel */

  --ease-out-expo:   cubic-bezier(0.16, 1, 0.3, 1);    /* Primary. Confident deceleration */
  --ease-out-quart:  cubic-bezier(0.25, 1, 0.5, 1);    /* Lighter moves */
  --ease-in-out:     cubic-bezier(0.76, 0, 0.24, 1);   /* Transitions between states */
  --ease-spring:     cubic-bezier(0.34, 1.56, 0.64, 1);/* Micro-interactions only */
  --ease-linear:     linear;                            /* Infinite loops only */

  /* Duration tokens */
  --dur-instant:   80ms;    /* State feedback (button press) */
  --dur-fast:     160ms;    /* Hover transitions */
  --dur-normal:   280ms;    /* Component transitions */
  --dur-slow:     480ms;    /* Section reveals */
  --dur-cinematic: 900ms;   /* Hero entrance, modal open */
  --dur-drift:    6000ms;   /* Ambient / particle loops */
}
```

### 5.2 Animation Catalog

```
SCROLL REVEAL SYSTEM
  Trigger:      IntersectionObserver, threshold 0.12
  Transform:    translateY(32px) → translateY(0)
  Opacity:      0 → 1
  Duration:     --dur-slow
  Ease:         --ease-out-expo
  Stagger:      80ms per child element
  Rule:         Every non-hero element enters via this system

PAGE LOAD SEQUENCE
  0ms      Nav fades in (opacity 0 → 1, 480ms)
  120ms    Hero eyebrow slides up (translateY 16px → 0, 480ms)
  200ms    Hero headline line 1 (translateY 40px → 0, 600ms)
  320ms    Hero headline line 2 (same)
  440ms    Hero headline line 3 (same)
  560ms    Hero sub text (opacity, 400ms)
  680ms    CTA buttons (translateY 16px, 320ms)
  900ms    Three.js AC model fades in (opacity 0 → 1, 600ms)
  1200ms   Airflow effect initializes (800ms fade in)

COUNTER ANIMATION
  Easing:   easeOutCubic
  Duration: 2000ms
  Format:   toLocaleString() with comma separators

HOVER MICRO-INTERACTIONS
  Service card:  translateY(-3px), border-color → --border-accent, 160ms
  Price card:    translateY(-6px), shadow expands, 200ms
  Nav link:      color shift 160ms, subtle underline grows from left
  Button (CTA):  background brightness +5%, translateY(-1px), 120ms
  Area tag:      border-color, background tint, 120ms

REVIEW SLIDER
  Transition:   transform (translateX), 600ms --ease-out-expo
  Drag:         Pointer events, momentum decay

MODAL ENTRANCE
  Backdrop:     opacity 0 → 0.7, blur 0 → 12px, 400ms
  Panel:        translateX(100%) → translateX(0), 480ms --ease-out-expo (side panel)
  Dialog:       scale(0.97) → scale(1) + opacity 0 → 1, 320ms (center modal)

AIRFLOW SIGNATURE (Three.js)
  Type:         Bézier curve particle trails
  Opacity range: 0.03 – 0.08 (nearly invisible)
  Speed:        0.0004 units/frame (very slow drift)
  Lifetime:     120–180 frames per particle
  Color:        --color-airflow-* gradient along trail
  Trigger:      Always on in hero. Pauses on reduced-motion.

CUSTOM CURSOR
  Ring follow:  16ms lerp at 0.10 factor (lags behind dot)
  Dot follow:   2ms (near-instant)
  Hover expand: ring scale(1.6), dot scale(0), duration 160ms
  On dark bg:   ring color --color-steel-blue-glow
```

### 5.3 Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
  /* Three.js: disable airflow & rotation. Show static AC at resting angle */
}
```

---

## 6. COMPONENT LIBRARY

### 6.1 Component Inventory

```
ATOMS (no dependencies)
├── Button/Primary         ← CTA actions. Filled --color-steel-blue
├── Button/Ghost           ← Secondary. Border only
├── Button/WhatsApp        ← Tinted green border
├── Button/Danger          ← Admin: delete, clear
├── Badge                  ← Status chips (Pending, Confirmed, etc.)
├── Tag                    ← Area pills, filter tags
├── Eyebrow                ← Section label (MONO, uppercase)
├── Divider                ← Horizontal rule with optional label
├── Icon                   ← SVG wrapper with size/color props
├── Spinner                ← Loading indicator
├── Avatar                 ← Initials circle for reviews
└── Dot/Pulse              ← Live indicator (24×7 badge)

MOLECULES (composed from atoms)
├── NavLogo                ← Wordmark + mark
├── NavLink                ← Link with hover underline
├── ServiceCard            ← Icon + title + desc + arrow
├── PriceCard              ← Name + amount + features + CTA
├── ReviewCard             ← Stars + quote + author
├── StatItem               ← Number + label (trust bar)
├── ContactItem            ← Icon + label + value
├── AreaTag                ← Pill with hover state
├── FormField              ← Label + input + error state
├── DiagnosticSelect       ← Styled select with arrow
├── DiagnosticResult       ← Animated result panel
├── BookingSlot            ← Date/time selector cell
├── InvoiceLineItem        ← Description + price row
└── TechnicianJobCard      ← Job brief + status + actions

ORGANISMS (sections of the page)
├── Navigation             ← Full nav bar (transparent → frosted on scroll)
├── HeroSection            ← Text + Three.js canvas + airflow
├── TrustBar               ← 4 stats with counters
├── ServicesGrid           ← 3×2 card grid
├── PricingSection         ← 4 pricing cards
├── DiagnosticLab          ← Split layout + interactive UI + 3D
├── ReviewsSlider          ← Carousel with drag support
├── ServiceAreas           ← Tag cloud + map callout
├── ContactSection         ← Info column + booking form
├── Footer                 ← Full footer with links
├── WhatsAppFloat          ← Fixed bottom-right button
└── InstallBanner          ← PWA install prompt (bottom)

PANELS (full-page overlays)
├── BookingModal           ← Multi-step booking form
├── AdminLoginModal        ← OTP entry
├── AdminPanel             ← Right slide-out panel (full feature set)
├── TechnicianPanel        ← Technician dashboard
└── InvoiceModal           ← Print/send invoice

ADMIN-SPECIFIC COMPONENTS
├── AdminNav               ← Section tabs within admin panel
├── ContentEditor          ← Field + save button pair
├── ImageUploader          ← Drag & drop → Firebase Storage
├── PricingEditor          ← Editable pricing card
├── ReviewEditor           ← Review list with add/remove
├── BookingTable           ← Sortable booking rows
├── CustomerTable          ← Customer database view
├── StatEditor             ← Edit trust bar numbers
├── AreaEditor             ← Manage service area tags
└── ColorEditor            ← Accent color picker
```

### 6.2 Component Design Rules

```
CARDS
  Background:    --color-graphite
  Border:        --border-default
  Border-radius: 12px (standard), 16px (large)
  Padding:       40px 36px desktop, 28px 24px mobile
  Hover:         translateY(-3px), --border-accent, --shadow-card
  Transition:    all 200ms --ease-out-quart

BUTTONS
  Border-radius: 6px (standard)
  Padding:       14px 28px (primary), 12px 24px (secondary)
  Font:          Inter Semibold 600, 13px, 0.04em, uppercase
  Height:        48px (primary), 44px (secondary), 40px (small)

INPUTS
  Background:    --color-void (inputs sit below surface level)
  Border:        --border-default
  Focus-border:  --border-accent
  Border-radius: 8px
  Padding:       14px 18px
  Font:          Inter Regular 400, body-md, --color-frost
  Placeholder:   --color-steel

MODALS & PANELS
  Admin Panel:   Slides from right, 520px wide, full height
  Booking Modal: Centered, 560px max-width, 90vh max-height
  Backdrop:      rgba(10,12,16,0.75) + blur(12px)
```

---

## 7. PAGE WIREFRAMES

### 7.1 HOME PAGE (Desktop — 1440px)

```
┌─────────────────────────────────────────────────────────────────────┐
│ NAV                                                              100px│
│  [CC LOGO]    Services  Pricing  Diagnostic  Reviews  Contact        │
│                                      [Call Now]  [Book Service ▶]   │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ HERO SECTION                                               100vh min │
│                                                                      │
│  ┌─────────────────────────────┐  ┌──────────────────────────────┐  │
│  │ [· TRUSTED SINCE 2010]      │  │                              │  │
│  │                             │  │    ╔════════════════════╗     │  │
│  │ PREMIUM                     │  │    ║  ░░░░░░░░░░░░░░░░ ║     │  │
│  │ APPLIANCE                   │  │    ║  THREE.JS SPLIT AC  ║     │  │
│  │ CARE                        │  │    ║  SLOW Y ROTATION   ║     │  │
│  │                             │  │    ║  AIRFLOW TRAILS ≈≈ ║     │  │
│  │ Expert repair services      │  │    ╚════════════════════╝     │  │
│  │ trusted by thousands.       │  │                              │  │
│  │                             │  │   ≈≈≈ (airflow particles) ≈≈│  │
│  │ [Book Service ▶] [WhatsApp] │  └──────────────────────────────┘  │
│  │                             │                                    │
│  └─────────────────────────────┘                                    │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ TRUST BAR                                                        80px│
│                                                                      │
│  ┌───────────────┐ │ ┌───────────────┐ │ ┌───────────────┐ │ ┌───┐ │
│  │  5,000+       │ │ │  15+          │ │ │  24×7         │ │ │5+ │ │
│  │  IBM MONO     │ │ │  YEARS        │ │ │  EMERGENCY    │ │ │   │ │
│  │  Customers    │ │ │  EXPERIENCE   │ │ │  SUPPORT      │ │ │   │ │
│  └───────────────┘   └───────────────┘   └───────────────┘   └───┘ │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ SERVICES                                                         ──  │
│                                                                      │
│  [WHAT WE FIX]                                                       │
│  Expert Repair                                                       │
│  Services                                                            │
│                                                                      │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐                   │
│  │ [AC ICON]   │ │ [FRIDGE]    │ │ [WASHER]    │                   │
│  │             │ │             │ │             │                   │
│  │ AC Repair   │ │ Refrigerator│ │ Washing     │                   │
│  │             │ │ Repair      │ │ Machine     │                   │
│  │ Description │ │ Description │ │ Description │                   │
│  │             │ │             │ │             │                   │
│  │ Book Now →  │ │ Book Now →  │ │ Book Now →  │                   │
│  └─────────────┘ └─────────────┘ └─────────────┘                   │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐                   │
│  │ Microwave   │ │ Water Cooler│ │ Commercial  │                   │
│  │ Repair      │ │ Repair      │ │ AC Repair   │                   │
│  └─────────────┘ └─────────────┘ └─────────────┘                   │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ PRICING                                                          ──  │
│                                                                      │
│  [TRANSPARENT PRICING]                                               │
│  Service Packages                                                    │
│                                                                      │
│  ┌──────────┐  ┌────────────┐  ┌──────────┐  ┌──────────┐          │
│  │ BASIC    │  │ ADVANCED   │  │ FULL AC  │  │ GAS      │          │
│  │          │  │ ★ POPULAR  │  │ SERVICE  │  │ FILLING  │          │
│  │  ₹900    │  │  ₹1,600    │  │ ₹1,800+  │  │ ₹2,000+  │          │
│  │ IBM MONO │  │ CHAMPAGNE  │  │ IBM MONO │  │ IBM MONO │          │
│  │          │  │            │  │          │  │          │          │
│  │ features │  │  features  │  │ features │  │ features │          │
│  │          │  │            │  │          │  │          │          │
│  │ [Book]   │  │   [Book]   │  │  [Book]  │  │  [Book]  │          │
│  └──────────┘  └────────────┘  └──────────┘  └──────────┘          │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ DIAGNOSTIC LAB                                                   ──  │
│                                                                      │
│  ┌──────────────────────────────┐ ┌─────────────────────────────┐   │
│  │ [DIAGNOSTIC LAB]             │ │                             │   │
│  │ Find Out                     │ │  ┌─────────────────────┐   │   │
│  │ What's Wrong                 │ │  │ Select Appliance ▼  │   │   │
│  │                              │ │  └─────────────────────┘   │   │
│  │ Select your appliance and    │ │  ┌─────────────────────┐   │   │
│  │ describe the problem. Our    │ │  │ Select Problem ▼    │   │   │
│  │ system identifies causes     │ │  └─────────────────────┘   │   │
│  │ and estimated costs.         │ │                             │   │
│  │                              │ │  [ Run Diagnostic ]         │   │
│  │ ░░░░░░░░░░░░░░░░░░░░░░░░░░   │ │                             │   │
│  │ (small 3D appliance          │ │  ┌─────────────────────┐   │   │
│  │  schematic — optional)       │ │  │ RESULT PANEL        │   │   │
│  │                              │ │  │ • Cause 1           │   │   │
│  │                              │ │  │ • Cause 2           │   │   │
│  │                              │ │  │ ─────────────────── │   │   │
│  │                              │ │  │ Est. ₹800 – ₹3,500  │   │   │
│  │                              │ │  └─────────────────────┘   │   │
│  └──────────────────────────────┘ └─────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ REVIEWS                                                          ──  │
│                                                                      │
│  [CUSTOMER STORIES]   Trusted by Thousands                           │
│                                                                      │
│  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐     │
│  │ ★★★★★            │ │ ★★★★★            │ │ ★★★★★            │     │
│  │                  │ │                  │ │                  │     │
│  │ "Review text     │ │ "Review text     │ │ "Review text     │     │
│  │  italic quote    │ │  italic quote    │ │  italic quote    │     │
│  │  from customer"  │ │  from customer"  │ │  from customer"  │     │
│  │                  │ │                  │ │                  │     │
│  │ [A] Amit K.      │ │ [P] Priya D.     │ │ [R] Rahul S.     │     │
│  │     Aurangabad   │ │     Karmad       │ │     Aurangabad   │     │
│  └──────────────────┘ └──────────────────┘ └──────────────────┘     │
│                                                                      │
│                               [←] [→]                               │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ SERVICE AREAS                                                    ──  │
│                                                                      │
│  [COVERAGE]   We Serve Your Area                                     │
│                                                                      │
│  [Aurangabad] [Chitegaon] [Karmad] [Cidco] [Osmanpura]             │
│  [Garkheda] [Waluj] [Satara] [Kranti Chowk] [Nirala Bazar]         │
│  [TV Center] [Pundliknagar] [Bajajnagar] [Cantonment] [+More]      │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ CONTACT                                                          ──  │
│                                                                      │
│  ┌────────────────────────────┐  ┌──────────────────────────────┐   │
│  │ [GET IN TOUCH]             │  │ Request a Callback           │   │
│  │ Book Your Service Today    │  │                              │   │
│  │                            │  │ [Name ──────] [Phone ──────] │   │
│  │ ☎  70280 99480             │  │ [Service ──────────────────] │   │
│  │ 💬  WhatsApp Support        │  │ [Date ──────] [Time ──────]  │   │
│  │ ✉   coolcomfortpune@...    │  │ [Address ───────────────────]│   │
│  │ 📍  Faisal Complex...      │  │ [Problem description ───────]│   │
│  │ ⏰  8AM–11PM, 7 days       │  │                              │   │
│  │                            │  │ [ Request Callback ▶ ]       │   │
│  └────────────────────────────┘  └──────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ FOOTER                                                              │
│  CoolComfort          Services  Pricing  Policy  Admin              │
│  Premium Appliance                                                   │
│  Care Since 2010      ─────────────────────────────────────────     │
│                       © 2024 Cool Comfort · Aurangabad, MH         │
└─────────────────────────────────────────────────────────────────────┘

FLOATING ELEMENTS (always visible)
  Bottom-right:  WhatsApp button (56px circle, #25D366)
  Cursor:        Custom dot + lagging ring
```

---

### 7.2 ADMIN PANEL (Desktop — Right slide-over, 520px)

```
┌──────────────────────────────────────────┐
│ ADMIN PANEL                          [×] │
│ ─────────────────────────────────────── │
│                                          │
│ ┌──────────────────────────────────────┐ │
│ │ SECTION TABS (horizontal scroll)     │ │
│ │ [Business] [Hero] [Pricing] [Reviews]│ │
│ │ [Services] [Areas] [Bookings] [Custn]│ │
│ └──────────────────────────────────────┘ │
│                                          │
│ ── BUSINESS INFO ──────────────────────  │
│   Business Name                          │
│   [Cool Comfort ─────────────────────]   │
│                                          │
│   Phone                                  │
│   [7028099480 ─────────────────────── ]  │
│                                          │
│   WhatsApp                               │
│   [7028099480 ─────────────────────── ]  │
│                                          │
│   Email                                  │
│   [coolcomfort...@gmail.com ────────── ] │
│                                          │
│   Address                                │
│   [Faisal Complex... ───────────────── ] │
│                                          │
│   Business Hours                         │
│   [Open 7 Days, 8AM–11PM ─────────── ]   │
│                                          │
│ ── LOGO & BRANDING ───────────────────  │
│   [🖼 Upload Logo]                       │
│   Primary Accent Color: [████ #3A6EA5]  │
│                                          │
│ ── HERO SECTION ──────────────────────  │
│   Headline Line 1                        │
│   [Premium ──────────────────────────]  │
│   Headline Line 2                        │
│   [Appliance ────────────────────────]  │
│   Subtext                                │
│   [Expert AC and appliance repair... ]  │
│                                          │
│ ── STATISTICS ────────────────────────  │
│   Customers Served  [5000] suffix [+]   │
│   Years Experience  [15]   suffix [+]   │
│   Technicians       [5]    suffix [+]   │
│                                          │
│ ── PRICING ───────────────────────────  │
│   ┌──────────────────────────────────┐  │
│   │ Basic Jet Service                │  │
│   │ Amount: [₹900 ─] Note: [/unit ─] │  │
│   │ Features: [manage list]          │  │
│   └──────────────────────────────────┘  │
│   (×4 pricing cards)                    │
│                                          │
│ ── REVIEWS ───────────────────────────  │
│   [+ Add Review]                         │
│   ┌──────────────────────────────────┐  │
│   │ Rahul S. — Aurangabad     [edit] │  │
│   │ "Exceptional service!..." [del×] │  │
│   └──────────────────────────────────┘  │
│   (list continues)                       │
│                                          │
│ ── BOOKINGS ──────────────────────────  │
│   [Filter: All | Pending | Confirmed]    │
│   ┌──────────────────────────────────┐  │
│   │ #CC-2024-0041              [PEND]│  │
│   │ Amit K. · AC Repair · Dec 22    │  │
│   │ [Confirm]  [Assign Tech]  [More] │  │
│   └──────────────────────────────────┘  │
│                                          │
│ ── CUSTOMERS ─────────────────────────  │
│   Search: [─────────────────────── 🔍]  │
│   Name        Phone       Last Service  │
│   ─────────────────────────────────     │
│   Rahul S.   7028…      AC Repair       │
│                                          │
│ ┌──────────────────────────────────────┐ │
│ │     [ Save All Changes ▶ ]           │ │
│ └──────────────────────────────────────┘ │
└──────────────────────────────────────────┘
```

---

### 7.3 TECHNICIAN PANEL (Full page — panels/technician.html)

```
┌─────────────────────────────────────────────────────────────────────┐
│  CoolComfort Tech    ○ Online     [Amit Kulkarni]  [Logout]         │
│ ═══════════════════════════════════════════════════════════════════ │
│                                                                      │
│  ┌─────────────────┐  ┌────────────────────────────────────────┐    │
│  │ TODAY           │  │ JOB DETAILS — #CC-2024-0041            │    │
│  │                 │  │                                        │    │
│  │ 3 Jobs assigned │  │ Customer: Rahul Sharma                 │    │
│  │                 │  │ Phone:    70280 99480                  │    │
│  │ ─────────────── │  │ Address:  Waluj Naka, Aurangabad       │    │
│  │ ┌─────────────┐ │  │                                        │    │
│  │ │ #0039       │ │  │ Service: AC Repair (Not Cooling)       │    │
│  │ │ AC Repair   │ │  │ Scheduled: Today, 10AM–12PM            │    │
│  │ │ ● Pending   │ │  │                                        │    │
│  │ │ 8–10 AM     │ │  │ Notes: "Makes noise when starting"     │    │
│  │ └─────────────┘ │  │                                        │    │
│  │ ┌─────────────┐ │  │ ─────────────────────────────────────  │    │
│  │ │ #0041       │ │  │ UPDATE STATUS                          │    │
│  │ │ AC Repair   │ │  │ ○ En Route  ○ On-Site  ○ Completed    │    │
│  │ │ ● Active    │ │  │                                        │    │
│  │ │ 10AM–12PM   │ │  │ ─────────────────────────────────────  │    │
│  │ └─────────────┘ │  │ PARTS USED                             │    │
│  │ ┌─────────────┐ │  │ [+ Add Part/Labor Item]                │    │
│  │ │ #0042       │ │  │                                        │    │
│  │ │ Fridge Fix  │ │  │ ─────────────────────────────────────  │    │
│  │ │ ○ Upcoming  │ │  │                                        │    │
│  │ │ 2–4 PM      │ │  │ [ Generate Invoice ]  [ Mark Done ✓ ] │    │
│  │ └─────────────┘ │  │                                        │    │
│  └─────────────────┘  └────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 8. THREE.JS ARCHITECTURE

### 8.1 Scene Configuration

```javascript
// FILE: js/three/scene.js

Scene Configuration:
  renderer:
    antialias:        true
    alpha:            true        // transparent canvas bg
    powerPreference:  "high-performance"
    pixelRatio:       min(devicePixelRatio, 2)
    toneMapping:      ACESFilmicToneMapping
    toneMappingExp:   1.1
    outputEncoding:   sRGBEncoding
    shadowMap:        PCFSoftShadowMap

  camera:
    type:    PerspectiveCamera
    fov:     32                   // narrow = premium, minimal distortion
    near:    0.1
    far:     50
    pos:     (0, 0.2, 9)          // slightly above center
    target:  (0, 0, 0)

  canvas:
    container:  .hero-canvas-wrap (right column)
    sizing:     ResizeObserver on container
    zIndex:     1 (behind text)
```

### 8.2 Lighting Rig

```javascript
// FILE: js/three/lighting.js

LIGHTS:
  1. AmbientLight
     color:       0xC8D8F0  (cool daylight)
     intensity:   0.35

  2. MainLight (DirectionalLight)  ← Key light
     color:       0xF0F4FF
     intensity:   1.4
     pos:         (4, 6, 5)
     castShadow:  true
     shadow.blur: PCFSoft, mapSize 2048

  3. FillLight (DirectionalLight)  ← Cold fill
     color:       0x6090C0  (blue-tinted)
     intensity:   0.45
     pos:         (-5, 1, 3)

  4. RimLight (DirectionalLight)   ← Separation from bg
     color:       0x8AB0D8
     intensity:   0.3
     pos:         (0, -4, -6)

  5. AccentPoint (PointLight)      ← LED glow halo
     color:       0x3A6EA5  (matches --color-steel-blue)
     intensity:   2.0
     distance:    4
     decay:       2
     pos:         dynamically follows LED position

ANIMATION:
  AccentPoint intensity: 1.8 + sin(t * 1.8) * 0.2   ← subtle pulse
```

### 8.3 AC Model Architecture

```javascript
// FILE: js/three/ac-model.js

MODEL HIERARCHY:
  ACGroup (THREE.Group)
  │
  ├── Chassis (BoxGeometry 4.4 × 1.5 × 0.9)
  │     mat: MeshStandardMaterial
  │     color:     0xF0F2F5   (warm frost white)
  │     roughness: 0.10
  │     metalness: 0.08
  │
  ├── FrontPanel (BoxGeometry 4.35 × 1.4 × 0.04)
  │     pos: z+0.46
  │     mat: slightly brighter, more reflective
  │     roughness: 0.06
  │     metalness: 0.14
  │
  ├── GrilleGroup (Group)
  │     pos: (0, -0.18, 0.48)
  │     ├── Slats ×12 (BoxGeometry 3.9 × 0.03 × 0.25)
  │     │     rotation.x: -0.12 (slight downward angle)
  │     │     gap: 0.054
  │     │     mat: color 0xC8CCD4, roughness 0.35
  │     └── HorizontalBlade (animated ±10° on hover)
  │
  ├── AccentStripe (BoxGeometry 4.4 × 0.04 × 0.91)
  │     pos: y+0.45
  │     mat: emissive 0x2A5080, emissiveIntensity 0.4
  │     ← This is the only glow element on the body
  │
  ├── DisplayModule (Group)
  │     pos: (1.4, 0.28, 0.48)
  │     ├── Screen (BoxGeometry 0.75 × 0.22 × 0.015)
  │     │     mat: color 0x111520 (dark blue-black)
  │     ├── TempDigits ×3 (BoxGeometry 0.08 × 0.14 × 0.01)
  │     │     mat: emissive 0x3A6EA5, intensity 1.5–2.5 (pulsed)
  │     └── StatusLED (SphereGeometry r=0.045)
  │           mat: emissive 0x3A6EA5, intensity 3.0 (bright)
  │           ← LED glow halo via AccentPoint light nearby
  │
  ├── BrandZone (Group)
  │     pos: (-0.9, 0.52, 0.47)
  │     ├── NamePlate (BoxGeometry 1.6 × 0.12 × 0.008)
  │     │     mat: color 0xD8DCE4, roughness 0.5
  │     └── LogoMark (future: TextGeometry or sprite)
  │
  ├── LeftVentSlats (Group) ×5
  │     pos: left edge
  │     thin vertical slits
  │
  ├── RightDetail (Group)
  │     small circular control button
  │
  └── ShadowReceiver (PlaneGeometry 7 × 3)
        pos: (0, -1.4, 0.5)
        rotation.x: -PI/3.5
        mat: transparent black, opacity 0.22

ANIMATION BEHAVIOR:
  baseRotY:      -0.18
  baseRotX:       0.12
  Mouse follow:  targetRotY = baseRotY + (normX * 0.35)
                 targetRotX = baseRotX + (-normY * 0.18)
  Lerp factor:   0.035  (very smooth, slow follow)
  Idle drift:    sin(t * 0.35) * 0.025 on Y
  Breathe:       chassis scale y oscillates ±0.002 (imperceptible)
```

### 8.4 Signature "Cinematic Air Flow" Effect

```javascript
// FILE: js/three/airflow.js

CONCEPT:
  Cold air trails flow outward from the AC grille.
  Almost invisible — perceptible only in peripheral vision.
  Think: breath condensation on a winter morning.
  NEVER flashy. NEVER obvious. Just elegant presence.

IMPLEMENTATION:
  technique:  Custom ShaderMaterial on LineGeometry
              Each trail = a Catmull-Rom curve from grille origin
              outward and gently downward

  trail count:     18–24 simultaneous trails
  trail length:    40 control points
  trail width:     0.003 → 0.0005 (tapers to nothing)

  COLOR GRADIENT along trail:
    head:   rgba(190, 220, 255, 0.55)  ← --color-airflow-core
    mid:    rgba(140, 190, 240, 0.18)  ← --color-airflow-mid
    tail:   rgba(100, 160, 220, 0.03)  ← --color-airflow-edge

  MOTION:
    origin:    random point along grille (x: -1.8 to +1.8)
    direction: slightly random downward-forward vector
    speed:     0.0003–0.0006 units/frame
    lifetime:  160–220 frames, then respawn

  SPAWN RHYTHM:
    new trail every 12–18 frames
    never more than 24 alive simultaneously

  VERTEX SHADER concept:
    vary opacity by:
      - position along trail (linear taper)
      - distance from camera (far = more transparent)
      - time since spawn (fade in 20 frames, fade out 30 frames)

  PERFORMANCE GUARD:
    check: navigator.hardwareConcurrency < 4
    if true: reduce trail count to 8, disable on mobile

DIAGNOSTIC LAB 3D:
  Simple appliance outline (wireframe aesthetic)
  When appliance selected: relevant component highlights in --color-steel-blue
  Purely functional. No flourish.
```

### 8.5 Dust Particle System

```javascript
// FILE: js/three/particles.js

  count:      60
  geometry:   BufferGeometry (custom positions)
  material:   PointsMaterial
    color:      0x8AB0D8
    size:       0.018
    opacity:    0.25
    transparent: true
    sizeAttenuation: true

  movement:   per-particle random velocity
              (dx: ±0.0015, dy: ±0.0008, dz: ±0.0006)
  wrap:       toroidal (wrap around bounds)
  bounds:     ±5 × ±3 × ±3

  interaction: none (ambient only)
```

---

## 9. FIRESTORE DATABASE SCHEMA

### 9.1 Collection Overview

```
Firestore
├── /config                    ← Single document, all site content
│   └── site                   ← Document ID: "site"
│
├── /bookings                  ← One document per booking
│   └── {bookingId}
│
├── /customers                 ← Auto-populated from bookings
│   └── {phone}                ← Document ID = phone number
│
├── /reviews                   ← Public testimonials
│   └── {reviewId}
│
├── /technicians               ← Staff accounts
│   └── {uid}
│
├── /jobs                      ← Active technician jobs
│   └── {jobId}
│
└── /invoices                  ← Generated invoices
    └── {invoiceId}
```

### 9.2 /config/site Document Schema

```json
{
  "meta": {
    "lastUpdated": "Timestamp",
    "updatedBy": "string (admin phone)"
  },

  "business": {
    "name": "Cool Comfort",
    "tagline": "Premium Appliance Care Since 2010",
    "phone": "7028099480",
    "whatsapp": "7028099480",
    "email": "coolcomfortpune.com@gmail.com",
    "address": "Faisal Complex, Near City Chowk Police Station, Aurangabad – 431001",
    "hours": "Open 7 Days · 8 AM – 11 PM",
    "foundedYear": "2010",
    "logoURL": "string (Firebase Storage URL)",
    "founderName": "string"
  },

  "theme": {
    "accentColor": "#3A6EA5",
    "champagneColor": "#C8B68A"
  },

  "hero": {
    "headlineL1": "Premium",
    "headlineL2": "Appliance",
    "headlineL3": "Care",
    "subtext": "Expert AC and appliance repair services trusted by thousands.",
    "ctaPrimary": "Book Service",
    "ctaSecondary": "WhatsApp Support"
  },

  "stats": [
    { "id": "customers", "number": 5000, "suffix": "+", "label": "Customers Served", "static": false },
    { "id": "experience", "number": 15, "suffix": "+", "label": "Years Experience", "static": false },
    { "id": "support", "number": null, "suffix": "", "label": "Emergency Support", "static": true, "staticValue": "24×7" },
    { "id": "technicians", "number": 5, "suffix": "+", "label": "Expert Technicians", "static": false }
  ],

  "services": [
    {
      "id": "ac-repair",
      "name": "AC Repair",
      "description": "Split AC, window AC, cassette AC. Gas refill, PCB repair, compressor service.",
      "icon": "ac",
      "enabled": true,
      "order": 1
    }
    // ... ×6 total
  ],

  "pricing": [
    {
      "id": "basic-jet",
      "name": "Basic Jet Service",
      "amount": "₹900",
      "amountRaw": 900,
      "note": "Per unit",
      "featured": false,
      "enabled": true,
      "features": [
        "High-pressure jet wash",
        "Filter cleaning",
        "Basic inspection",
        "Performance check"
      ],
      "ctaLabel": "Book Now"
    }
    // ... ×4 total
  ],

  "areas": [
    "Aurangabad", "Chitegaon", "Karmad", "Cidco",
    "Osmanpura", "Garkheda", "Waluj", "Satara",
    "Kranti Chowk", "Nirala Bazar", "TV Center",
    "Pundliknagar", "Bajajnagar", "Cantonment"
  ],

  "policies": {
    "warranty": "30-day service warranty on all repairs",
    "cancellation": "Free cancellation up to 2 hours before appointment",
    "payment": "Pay after service completion"
  },

  "seo": {
    "title": "Cool Comfort — Premium AC & Appliance Repair, Aurangabad",
    "description": "Expert AC and appliance repair services trusted by 5000+ customers. Call 7028099480.",
    "keywords": "AC repair Aurangabad, appliance repair, refrigerator repair"
  }
}
```

### 9.3 /bookings/{bookingId} Schema

```json
{
  "id": "CC-2024-0041",
  "createdAt": "Timestamp",
  "updatedAt": "Timestamp",

  "customer": {
    "name": "Rahul Sharma",
    "phone": "9876543210",
    "email": "optional string",
    "address": "Waluj Naka, Aurangabad"
  },

  "service": {
    "type": "AC Repair",
    "appliance": "Split AC",
    "problem": "Not Cooling",
    "description": "Makes noise when starting",
    "estimatedCost": "₹800–₹3,500"
  },

  "schedule": {
    "date": "2024-12-22",
    "slot": "10AM–12PM",
    "confirmedAt": "Timestamp | null"
  },

  "status": "pending | confirmed | assigned | in-progress | completed | cancelled",

  "assignment": {
    "technicianId": "string | null",
    "technicianName": "string | null",
    "assignedAt": "Timestamp | null"
  },

  "invoice": {
    "invoiceId": "string | null",
    "finalAmount": "number | null",
    "paidAt": "Timestamp | null"
  },

  "source": "website | whatsapp | phone | walkin",
  "notes": "string"
}
```

### 9.4 /customers/{phone} Schema

```json
{
  "phone": "9876543210",
  "name": "Rahul Sharma",
  "email": "optional",
  "address": "Waluj Naka, Aurangabad",
  "createdAt": "Timestamp",
  "lastServiceAt": "Timestamp",
  "totalBookings": 3,
  "totalSpend": 4200,
  "bookingIds": ["CC-2024-0041", "CC-2024-0028", "CC-2023-0109"],
  "tags": ["loyal", "ac-specialist"]
}
```

### 9.5 /reviews/{reviewId} Schema

```json
{
  "id": "string",
  "name": "Priya Deshmukh",
  "location": "Karmad",
  "rating": 5,
  "text": "I called for an emergency AC repair...",
  "date": "March 2024",
  "approved": true,
  "source": "manual | google | whatsapp",
  "createdAt": "Timestamp",
  "order": 1
}
```

### 9.6 /technicians/{uid} Schema

```json
{
  "uid": "firebase-auth-uid",
  "name": "Amit Kulkarni",
  "phone": "9800000001",
  "email": "optional",
  "status": "online | offline | on-job",
  "specializations": ["AC", "Refrigerator"],
  "joinedAt": "Timestamp",
  "totalJobsCompleted": 142,
  "currentJobId": "string | null",
  "rating": 4.8
}
```

### 9.7 /invoices/{invoiceId} Schema

```json
{
  "id": "INV-2024-0041",
  "bookingId": "CC-2024-0041",
  "createdAt": "Timestamp",

  "customer": { "name": "...", "phone": "..." },
  "technician": { "name": "...", "uid": "..." },

  "items": [
    { "description": "AC Gas Refill (R410A)", "qty": 1, "rate": 2000, "amount": 2000 },
    { "description": "Labor Charges",         "qty": 1, "rate": 500,  "amount": 500  }
  ],

  "subtotal": 2500,
  "tax": 0,
  "discount": 0,
  "total": 2500,

  "status": "draft | sent | paid",
  "pdfURL": "string | null"
}
```

---

## 10. ADMIN PANEL ARCHITECTURE

### 10.1 Authentication Flow

```
ADMIN AUTH SEQUENCE:

1. User clicks [Admin] link in footer
2. AdminLoginModal opens (center dialog)
3. Enter registered phone number
4. Firebase Phone Auth sends OTP via SMS
   (Demo mode: hardcoded 999999 for testing)
5. OTP verified → Firebase returns idToken
6. Firestore rule checks:
   /admins/{uid} exists → grant access
7. AdminPanel slides in from right
8. Firestore listener initialized on /config/site
9. Any changes in panel → debounced write to Firestore
10. Frontend listens to onSnapshot → auto-updates live

SECURITY RULES (Firestore):
  /config/site:    read: true  write: admin only
  /bookings:       read: admin/tech  write: admin/website
  /customers:      read: admin  write: admin/website
  /reviews:        read: true  write: admin only
  /technicians:    read: admin/self  write: admin
  /invoices:       read: admin/tech  write: admin/tech
```

### 10.2 Admin Panel Tab Architecture

```
TAB 1: BUSINESS
  All /config/site.business fields
  Logo upload (→ Firebase Storage → updates logoURL)
  Theme color picker

TAB 2: CONTENT
  Hero headline (3 lines)
  Hero subtext
  Stats (number + suffix + label for each)
  Section subtitles

TAB 3: SERVICES
  Toggle each service on/off
  Edit name, description, icon
  Reorder (drag handle)

TAB 4: PRICING
  Edit each price card:
    name, amount, note, features list
    toggle featured badge
    toggle enabled

TAB 5: REVIEWS
  View all reviews (sorted by order)
  Add new review (manual entry form)
  Delete review
  Toggle approval
  Reorder (drag handle)

TAB 6: AREAS
  Edit tag list (add / remove)
  Tag pill with × to delete

TAB 7: BOOKINGS
  Filter by status
  View booking details
  Confirm booking
  Assign technician
  Update status
  Link to invoice

TAB 8: CUSTOMERS
  Search by name/phone
  View customer history
  All bookings listed

TAB 9: INVOICES
  View all invoices
  Create new invoice (linked to booking)
  Download PDF
  Mark as paid

TAB 10: POLICIES
  Warranty text
  Cancellation policy
  Payment terms
```

---

## 11. TECHNICIAN PANEL ARCHITECTURE

### 11.1 Access Model

```
URL:     /panels/technician.html
Auth:    Firebase Phone Auth (technician phone numbers whitelisted)
Role:    /technicians/{uid}.role = "technician"
Access:  Only own assigned jobs. Cannot see other technicians' jobs.
```

### 11.2 Features

```
DASHBOARD VIEW
  Header:      Name, status toggle (Online/Offline), logout
  Left panel:  Today's job list (from /jobs where technicianId == uid)
  Right panel: Selected job details

JOB ACTIONS
  Status updates:    Pending → En Route → On-Site → Completed
  Each update writes to /jobs/{id}.status + /bookings/{id}.status
  Notes field:       Technician can add notes per visit

PARTS & BILLING
  Add labor/parts items to job
  Each item: description, quantity, rate
  Totals shown
  Submit for invoice generation (writes to /invoices)

CUSTOMER CALL
  Single tap to call customer (tel: link)
  WhatsApp button with pre-filled message

COMPLETED JOBS
  Toggle to view past completed jobs
  View invoice for each
```

---

## 12. RESPONSIVE BREAKPOINT SYSTEM

```css
:root {
  --bp-mobile:   390px;   /* iPhone 14 base */
  --bp-mobileLg: 430px;   /* iPhone Plus/Max */
  --bp-tablet:   768px;   /* iPad portrait */
  --bp-tabletLg: 1024px;  /* iPad landscape / small laptop */
  --bp-desktop:  1280px;  /* Standard desktop */
  --bp-wide:     1440px;  /* Wide desktop */
  --bp-ultrawide:1800px;  /* Ultra-wide */
}
```

```
BREAKPOINT BEHAVIOR MAP:

COMPONENT          1280+        1024–1280     768–1024     <768
─────────────────────────────────────────────────────────────────
Nav links          visible       hidden        hidden       hidden
Nav mobile btn     hidden        visible       visible      visible
Hero layout        7col+5col     50/50         stack        stack
Hero headline      112px         80px          64px         44px
Hero 3D canvas     full height   500px         400px        300px
Trust bar          4 columns     4 columns     2×2 grid     2×2 grid
Services grid      3 columns     3 columns     2 columns    1 column
Pricing grid       4 columns     2 columns     2 columns    1 column
Diagnostic         55/45 split   stack         stack        stack
Reviews visible    3             2             1.5          1.2
Contact            40/60 split   stack         stack        stack
Admin panel        520px wide    520px wide    full screen  full screen
Cursor             visible       visible       hidden       hidden
```

---

## 13. ADMIN EDITABLE FIELDS REGISTRY

```
Every frontend content value that maps to a Firestore path:

SECTION          FIELD                     FIRESTORE PATH
────────────────────────────────────────────────────────────────────────
Business         Name                      config/site.business.name
Business         Tagline                   config/site.business.tagline
Business         Phone                     config/site.business.phone
Business         WhatsApp Number           config/site.business.whatsapp
Business         Email                     config/site.business.email
Business         Address                   config/site.business.address
Business         Hours                     config/site.business.hours
Business         Founder Name              config/site.business.founderName
Business         Logo Image                config/site.business.logoURL
Brand            Accent Color              config/site.theme.accentColor
Hero             Headline Line 1           config/site.hero.headlineL1
Hero             Headline Line 2           config/site.hero.headlineL2
Hero             Headline Line 3           config/site.hero.headlineL3
Hero             Subtext                   config/site.hero.subtext
Hero             Primary CTA Label         config/site.hero.ctaPrimary
Stats            Customers Count           config/site.stats[0].number
Stats            Customers Suffix          config/site.stats[0].suffix
Stats            Customers Label           config/site.stats[0].label
Stats            Experience Count          config/site.stats[1].number
Stats            Technicians Count         config/site.stats[3].number
Services         Name (×6)                 config/site.services[n].name
Services         Description (×6)          config/site.services[n].description
Services         Enabled Toggle (×6)       config/site.services[n].enabled
Pricing          Plan Name (×4)            config/site.pricing[n].name
Pricing          Amount (×4)               config/site.pricing[n].amount
Pricing          Note (×4)                 config/site.pricing[n].note
Pricing          Features List (×4)        config/site.pricing[n].features
Pricing          Featured Toggle (×4)      config/site.pricing[n].featured
Reviews          All fields (×n)           reviews/{id}.*
Areas            Tag list                  config/site.areas[]
Policies         Warranty                  config/site.policies.warranty
Policies         Cancellation              config/site.policies.cancellation
Policies         Payment Terms             config/site.policies.payment
SEO              Page Title                config/site.seo.title
SEO              Meta Description          config/site.seo.description
```

---

## 14. PWA & PERFORMANCE TARGETS

### 14.1 PWA Configuration

```json
// manifest.json
{
  "name": "Cool Comfort",
  "short_name": "CoolComfort",
  "description": "Premium AC & Appliance Repair",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#0A0C10",
  "theme_color": "#0A0C10",
  "icons": [
    { "src": "/assets/icons/app-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/assets/icons/app-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/assets/icons/app-512-mask.png", "sizes": "512x512", "purpose": "maskable" }
  ]
}
```

### 14.2 Performance Targets

```
Lighthouse Scores (target):
  Performance:    ≥ 90
  Accessibility:  ≥ 95
  Best Practices: ≥ 95
  SEO:            ≥ 95
  PWA:            ✓

Core Web Vitals:
  LCP:  < 2.5s   (hero Three.js loads non-blocking)
  FID:  < 100ms
  CLS:  < 0.1    (all dimensions declared, no layout shift)

Loading Strategy:
  CSS:           Critical inline, rest deferred
  Fonts:         font-display: swap, preloaded
  Three.js:      async/defer, initialized after LCP
  Firestore:     loaded after page paint
  Images:        lazy loading, WebP with fallback
  Admin JS:      loaded only when admin panel opens
```

### 14.3 Firebase Hosting Configuration

```json
// firebase.json
{
  "hosting": {
    "public": ".",
    "ignore": ["firebase.json", ".firebaserc", "node_modules"],
    "rewrites": [
      { "source": "**", "destination": "/index.html" }
    ],
    "headers": [
      {
        "source": "**/*.@(woff2|js|css)",
        "headers": [{ "key": "Cache-Control", "value": "max-age=31536000" }]
      }
    ]
  }
}
```

---

## PHASE 1 SIGN-OFF CHECKLIST

```
□  Folder structure reviewed and approved
□  Color tokens confirmed (no neon, no pure white bg)
□  Typography confirmed (Clash Display sourced, licensed)
□  Three.js approach confirmed (no excessive 3D)
□  Airflow effect concept approved (subtle, cinematic)
□  Firestore schema reviewed by developer
□  Admin fields registry complete (no hardcoded content)
□  Responsive behavior agreed
□  Motion system approved (no cheap animations)
□  Firebase project created and configured
□  Performance targets agreed

NEXT: PHASE 2 — HTML structure + CSS tokens + empty section shells
THEN: PHASE 3 — Section by section build (hero first)
THEN: PHASE 4 — Three.js implementation
THEN: PHASE 5 — Admin panel + Firebase integration
THEN: PHASE 6 — Polish, QA, deploy
```

---

*Cool Comfort Phase 1 Blueprint · v1.0*
*Design & Architecture by Studio Specification*
*All decisions documented here supersede verbal discussion.*
