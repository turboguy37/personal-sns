# Design Brief — Personal SNS Web Application
### Instagram-Inspired Platform with Quiet Luxury Aesthetic

> **Audience:** UI/UX Designer  
> **Version:** 1.0  
> **Date:** 2026-04-08  
> **Project:** Personal SNS Channel (Instagram Clone)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Design Philosophy](#2-design-philosophy)
3. [Color System](#3-color-system)
4. [Typography](#4-typography)
5. [Spacing & Layout Grid](#5-spacing--layout-grid)
6. [Component Library](#6-component-library)
7. [Page-by-Page Design Specs](#7-page-by-page-design-specs)
8. [Motion & Interaction Design](#8-motion--interaction-design)
9. [WebGL & Immersive Elements](#9-webgl--immersive-elements)
10. [Accessibility Requirements](#10-accessibility-requirements)
11. [Sustainability & Performance](#11-sustainability--performance)
12. [Responsive Breakpoints](#12-responsive-breakpoints)
13. [Asset Delivery Guidelines](#13-asset-delivery-guidelines)
14. [Design Collaboration Workflow](#14-design-collaboration-workflow)

---

## 1. Project Overview

### What We Are Building

A personal SNS web application that allows a single individual (or small community) to run their own social media channel — inspired by Instagram's core experience but elevated with a refined, editorial aesthetic.

### Core User Flows

| # | Flow | Key Screens |
|---|------|-------------|
| 1 | Sign up / Log in | Landing, Login, Signup |
| 2 | Browse my feed | Home Feed |
| 3 | Explore others | Explore Feed |
| 4 | Create a post | New Post (text + photo) |
| 5 | Engage via comments | Post Detail, Comment Thread |

### Target Audience

People who value **intentional self-expression** over high-volume content consumption — users who prefer a curated, visually serene digital space.

---

## 2. Design Philosophy

This is the single most important section. Every design decision must pass through these four lenses.

### 2.1 Quiet Luxury — Color & Mood

> "Restraint is the ultimate luxury."

The visual language draws from **Cloud Dancer** (Pantone's archetype of serene neutrality) and an **earthy, mineral palette**. Think terracotta dust, dry linen, weathered limestone — not sterile white, not loud branding.

- **Avoid:** pure `#FFFFFF` backgrounds, high-saturation accent colors, drop shadows with opacity > 20%
- **Aim for:** surfaces that feel tactile, warm, and slightly imperfect — like uncoated paper or raw silk

### 2.2 Kinetic Typography — Personality Through Type

Headlines do not sit still. Font weight, letter-spacing, and optical size respond to **scroll position, cursor proximity, or time-based animation**. This technique — kinetic typography — is the primary expressive device in the UI.

- Variable fonts are mandatory for headings (supports weight axis `wght` 100–900 and optionally `opsz`, `wdth`)
- Body text must remain completely static for readability
- Motion must feel **organic and slow** — never bouncy or mechanical

### 2.3 Interactive Modality — WebGL Presence

The landing page features a **WebGL scene** (implemented with Three.js) as the hero experience. This is not decorative — it is the first impression and must convey the platform's identity.

- The 3D object should feel like **a found natural artifact**: smooth stone, an abstract organic form, or a slowly breathing minimal sculpture
- Lighting: soft, directional — no harsh specularity
- Interaction: responds to mouse/touch position with **gentle parallax or rotation**
- Must degrade gracefully to a static image on unsupported devices

### 2.4 Sustainable Design Principles

The design must actively minimize digital carbon footprint. This is a stated product value, not an afterthought.

- Every image asset delivered in **WebP format**, maximum 1200px wide for feed images
- Prefer **CSS and SVG** over raster images wherever possible
- Dark/neutral backgrounds reduce energy on OLED screens — lean into this
- Animations should be purposeful; excessive particle effects or continuous loops are prohibited
- The UI must fully respect `prefers-reduced-motion` (see Section 10)

---

## 3. Color System

### 3.1 Base Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-bg-primary` | `#F5F0EB` | Page background |
| `--color-bg-secondary` | `#EDE8E3` | Card backgrounds, modals |
| `--color-surface` | `#D9D0C7` | Dividers, input borders, subtle surfaces |
| `--color-surface-hover` | `#CFC6BB` | Hover state for surfaces |
| `--color-text-primary` | `#2C2723` | Body text, headings |
| `--color-text-muted` | `#7A706A` | Timestamps, placeholders, captions |
| `--color-text-disabled` | `#B0A89F` | Disabled states |
| `--color-accent` | `#8B6F5E` | CTAs, active states, links |
| `--color-accent-hover` | `#74594A` | CTA hover |
| `--color-accent-light` | `#C4A99A` | Soft accent, tags, badges |
| `--color-error` | `#9B4444` | Error states (desaturated red — stays on-palette) |
| `--color-success` | `#4A7A5C` | Success states (muted green) |

### 3.2 Dark Mode (Optional Phase 2)

If a dark mode is introduced, it must **not** be a simple color inversion. Dark mode should feel like moving from a sun-lit linen surface to candlelit stone:

| Token | Dark Hex |
|-------|----------|
| `--color-bg-primary` | `#1E1A17` |
| `--color-bg-secondary` | `#252018` |
| `--color-text-primary` | `#EDE8E3` |
| `--color-accent` | `#C4A99A` |

### 3.3 Usage Rules

- **Never** place `--color-accent` text on `--color-bg-secondary` without checking contrast ratio (target WCAG AA: 4.5:1)
- **Never** use pure black (`#000000`) or pure white (`#FFFFFF`) anywhere in the interface
- All interactive elements must have a **visible focus state** using `--color-accent` outline

---

## 4. Typography

### 4.1 Font Selection

| Role | Font | Format |
|------|------|--------|
| Display / Heading (kinetic) | Variable font — suggest **Fraunces** (serif, variable wght+opsz) or **Anybody** (display, variable wdth+wght) | Variable TTF/WOFF2 |
| UI / Body | **Inter** or **DM Sans** (static, regular + medium) | WOFF2 |
| Monospace (code snippets, captions) | **JetBrains Mono** | WOFF2 |

> **Designer's note:** The variable font choice is open for creative direction. The requirement is: it must support at least the `wght` axis (100–900), look editorial at large sizes, and remain legible at 16px body size. Present 2–3 alternatives for review.

### 4.2 Type Scale

| Name | Size | Weight | Line Height | Use |
|------|------|--------|-------------|-----|
| `display-xl` | 72–96px | 100–200 (animated) | 1.0 | Landing hero |
| `display-lg` | 48–64px | 200–400 | 1.1 | Section titles |
| `heading-1` | 32px | 600 | 1.2 | Page titles |
| `heading-2` | 24px | 500 | 1.3 | Card headers, profile name |
| `body-lg` | 18px | 400 | 1.6 | Lead paragraphs |
| `body` | 16px | 400 | 1.6 | Default body text, captions |
| `body-sm` | 14px | 400 | 1.5 | Timestamps, metadata |
| `label` | 12px | 500 | 1.4 | Tags, badges, form labels |

### 4.3 Kinetic Typography Specification

The `display-xl` and `display-lg` sizes are the kinetic types. The following behaviors should be designed:

**Behavior A — Scroll-driven weight shift**  
As the user scrolls down, the font-weight of the hero headline transitions from `100` (hairline) to `700` (bold). The text feels like it is "waking up."

**Behavior B — Cursor proximity stretch**  
Words in a headline slightly increase their `font-weight` or `letter-spacing` as the cursor approaches them. Radius: ~150px. Max delta: +200 weight units, +0.05em spacing.

**Behavior C — Idle breathing**  
On the landing page (no user interaction), the hero type slowly pulses weight between `100` and `300` on a 4-second ease-in-out loop.

> All three behaviors must have a CSS-only or reduced-motion fallback (see Section 10).

---

## 5. Spacing & Layout Grid

### 5.1 Base Unit

All spacing is derived from an **8px base unit**.

| Token | Value | Use |
|-------|-------|-----|
| `space-1` | 4px | Tight inline gaps |
| `space-2` | 8px | Icon-to-label, list item gap |
| `space-3` | 12px | Input padding (vertical) |
| `space-4` | 16px | Default padding, card gap |
| `space-5` | 24px | Section internal padding |
| `space-6` | 32px | Card padding |
| `space-8` | 48px | Section spacing |
| `space-10` | 64px | Large section breaks |
| `space-12` | 96px | Page hero padding |

### 5.2 Layout Grid

| Breakpoint | Columns | Gutter | Margin |
|------------|---------|--------|--------|
| Mobile (`< 768px`) | 4 | 16px | 16px |
| Tablet (`768–1024px`) | 8 | 24px | 32px |
| Desktop (`1025–1440px`) | 12 | 24px | 64px |
| Wide (`> 1440px`) | 12 | 32px | Auto (max-width: 1280px centered) |

### 5.3 Content Width

- **Feed column:** max 640px (centered)
- **Explore grid:** max 960px
- **Profile page:** max 900px
- **Landing hero:** full bleed (100vw)

---

## 6. Component Library

Design the following components. Each must have states: **default, hover, focus, active, disabled, loading** where applicable.

### 6.1 Navigation

**Top Navigation Bar**
- Height: 56px (desktop), 48px (mobile)
- Content: Logo (left), Nav icons (right: Home, Explore, New Post, Profile)
- Background: `--color-bg-secondary` with `backdrop-filter: blur(12px)` — frosted glass effect
- Sticky on scroll; on downward scroll the bar slightly reduces opacity

**Bottom Navigation Bar (Mobile only)**
- Height: 64px + safe-area-inset-bottom
- 4 icons: Home, Explore, New Post (+), Profile

### 6.2 Feed Card (Post Card)

```
┌─────────────────────────────────────────┐
│  [Avatar] Username          ··· (menu)  │  ← Header: 48px
├─────────────────────────────────────────┤
│                                         │
│           IMAGE AREA                    │  ← Aspect ratio 1:1 (default)
│           (WebP, lazy loaded)           │     or 4:5 portrait
│                                         │
├─────────────────────────────────────────┤
│  ♡ Like   💬 Comment   (count)          │  ← Actions: 44px touch target
├─────────────────────────────────────────┤
│  Caption text...                        │  ← Max 3 lines collapsed
│  timestamp                              │
└─────────────────────────────────────────┘
```

- Border-radius: `16px`
- No hard border — use subtle `box-shadow: 0 1px 4px rgba(44,39,35,0.08)`
- On hover (desktop): card lifts `translateY(-2px)` with shadow increase — transition `200ms ease`

### 6.3 Avatar

| Size | Diameter | Use |
|------|----------|-----|
| XS | 24px | Comment list |
| SM | 32px | Feed card header |
| MD | 48px | Nav bar, replies |
| LG | 80px | Profile page header |
| XL | 120px | Profile page (own profile) |

- Shape: perfect circle
- Placeholder: first letter of username on `--color-surface` background

### 6.4 Button

| Variant | Background | Text | Use |
|---------|-----------|------|-----|
| Primary | `--color-accent` | `--color-bg-primary` | Main CTAs: Post, Follow |
| Secondary | transparent | `--color-accent` | border `1px --color-accent` | Cancel, Edit |
| Ghost | transparent | `--color-text-primary` | Tertiary actions |
| Danger | `--color-error` (10% opacity bg) | `--color-error` | Delete |

- Height: 44px (default), 36px (compact), 52px (hero CTA)
- Border-radius: `100px` (pill shape) — consistent with luxury softness
- Loading state: spinner replaces label, width locked to prevent layout shift

### 6.5 Input Fields

- Height: 48px
- Border: `1px solid --color-surface`
- Border-radius: `12px`
- Focus border: `2px solid --color-accent`
- Background: `--color-bg-secondary`
- Label floats upward on focus (floating label pattern)
- Error state: border color `--color-error`, error message below in `body-sm`

### 6.6 Comment Item

```
[Avatar SM] @username  timestamp (right)
            Comment body text
            Reply link
```

### 6.7 Like Button

- Default: outlined heart `♡` in `--color-text-muted`
- Active (liked): filled heart `♥` in `--color-accent`
- Transition: small scale pulse `scale(1) → scale(1.3) → scale(1)` over `300ms` on activation
- Count displayed to the right, updates optimistically

### 6.8 Image Upload Area (New Post)

- Dashed border, `border-radius: 20px`
- Center: upload icon + "Drag photos here or click to select"
- Accepts JPEG, PNG, WebP — max 10MB per image, max 10 images
- Preview grid appears after selection (reorderable by drag)
- Progress indicator during upload

### 6.9 Toast / Notification

- Position: bottom-center (mobile), top-right (desktop)
- Duration: 3 seconds auto-dismiss
- Types: success (green tint), error (red tint), info (neutral)
- Slides in from bottom / right, fades on dismiss

### 6.10 Skeleton Loaders

Every content area that loads asynchronously must have a **skeleton loader** that matches the exact shape of the content. No generic spinners in the feed. Use animated gradient shimmer:

```css
background: linear-gradient(90deg, --color-surface 25%, --color-bg-secondary 50%, --color-surface 75%);
animation: shimmer 1.5s infinite;
```

---

## 7. Page-by-Page Design Specs

### 7.1 Landing Page (`/`)

**Purpose:** First impression for unauthenticated visitors. Must immediately communicate the platform's identity.

**Layout:**
- Full-screen hero (100vh) with WebGL canvas background
- Centered overlay: Logo + one-line tagline (kinetic display font, Behavior C active)
- Two CTAs stacked vertically: "Sign In" (secondary) and "Create Account" (primary)
- Below the fold: brief feature highlights in a 3-column grid (editorial screenshot layout)

**Key requirements:**
- WebGL scene must render within 2 seconds on a standard connection
- Fallback: a high-quality static gradient or photographed texture background
- No navigation bar — full immersion
- Mobile: WebGL replaced by static background image to avoid performance issues

### 7.2 Sign Up / Login Pages (`/signup`, `/login`)

**Layout:** Single-column centered card (max-width 440px) on the `--color-bg-primary` background

**Content:**
- Logo at top
- Page title ("Welcome back" / "Create your account") in `heading-1`
- Form fields (email, password, [username for signup])
- Primary CTA button
- Toggle link: "Don't have an account? Sign up" / "Already have one? Log in"
- No distracting background — let the form breathe

**Micro-interactions:**
- Password field: show/hide toggle icon (eye icon)
- Form validation messages appear inline as the user leaves each field (not on submit)
- On successful submit: button shows loading spinner, then page transitions out

### 7.3 Home Feed (`/home`)

**Layout:** Single-column feed, max-width 640px, centered

**Structure:**
- Sticky top navigation
- Stories row (horizontal scroll) — circular avatars, 64px diameter — *optional for Phase 2*
- Infinite scroll feed of Post Cards
- "No more posts" end-of-feed indicator (subtle divider + message)

**Empty state:** If no followed accounts have posted — friendly illustration + "Explore what others are sharing" CTA button pointing to `/explore`

### 7.4 Explore Page (`/explore`)

**Layout:** Masonry or uniform grid — designer's choice, but must feel curated, not algorithmic

**Options:**
- Option A: 3-column uniform grid (Instagram-like), images only, click to open detail
- Option B: Pinterest-style masonry with varying heights
- Recommendation: **Option A** for cleaner alignment with the quiet luxury aesthetic

**Search bar:** Prominent at top, searches by username or caption keywords

**Empty state:** "Nothing here yet — be the first to post something."

### 7.5 New Post Page (`/post/new`)

**Layout:** Full-page form, max-width 720px

**Step flow (wizard):**
1. **Step 1 — Media:** Image upload area (drag & drop or file picker). Preview with crop/filter options (basic).
2. **Step 2 — Caption:** Textarea for caption, character counter (max 2200), tag input.
3. **Step 3 — Review:** Final preview of the card + "Share" CTA.

**Progress:** Step indicator at the top (3 dots or numbered steps)

**Cancel:** Always accessible — returns to previous page with confirmation if content was entered

### 7.6 Post Detail Page (`/post/:id`)

**Layout:** Two-panel on desktop, stacked on mobile

```
Desktop:
┌──────────────────────┬─────────────────────┐
│                      │  [Header: user info] │
│   IMAGE (left)       │  [Caption]           │
│   Square or tall     │  [Comment list]      │
│                      │  [Comment input]     │
└──────────────────────┴─────────────────────┘

Mobile:
┌──────────────────────┐
│ IMAGE (full width)   │
│ Header / actions     │
│ Caption              │
│ Comment list         │
│ Comment input        │  ← fixed at bottom
└──────────────────────┘
```

**Comment input (mobile):** Fixed to bottom of viewport, above keyboard when keyboard is open.

### 7.7 Profile Page (`/profile/:username`)

**Layout:**

```
┌─────────────────────────────────────────────┐
│  [Avatar XL]  Username                       │
│               Bio text                       │
│               [Posts #] [Followers #] [Following #]  │
│               [Follow / Edit Profile button] │
├─────────────────────────────────────────────┤
│  [3-column image grid — same as Explore]    │
└─────────────────────────────────────────────┘
```

- **Own profile:** Shows "Edit Profile" button instead of "Follow"
- **Others' profile:** Shows "Follow / Following" toggle button
- Grid images are tightly packed, 2px gap, no rounded corners (edge-to-edge grid aesthetic)

---

## 8. Motion & Interaction Design

### 8.1 Principles

1. **Purposeful** — every animation communicates state, not style
2. **Subtle** — max duration for micro-interactions: 300ms; max for page transitions: 500ms
3. **Directional** — elements enter from the direction they came from (bottom sheet slides up from bottom, side panel slides from right)
4. **Interruptible** — animations can be cancelled mid-way by user interaction

### 8.2 Easing Curves

| Name | Cubic Bezier | Use |
|------|-------------|-----|
| `ease-out-soft` | `cubic-bezier(0.22, 1, 0.36, 1)` | Elements entering screen |
| `ease-in-soft` | `cubic-bezier(0.64, 0, 0.78, 0)` | Elements leaving screen |
| `ease-spring` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Small tactile feedback (like button, avatar tap) |
| `ease-linear` | `linear` | Skeleton shimmer, progress bars |

### 8.3 Transition Inventory

| Trigger | Animation | Duration |
|---------|-----------|----------|
| Page navigation | Fade + slight `translateY(8px)` up-in | 300ms ease-out-soft |
| Feed card hover | `translateY(-2px)` + shadow deepens | 200ms ease-out-soft |
| Like button activate | Heart scale pulse (1 → 1.3 → 1) | 300ms ease-spring |
| Modal / sheet open | `translateY(100%) → 0` (bottom sheet) | 400ms ease-out-soft |
| Modal / sheet close | `translateY(0) → 100%)` | 300ms ease-in-soft |
| Toast appear | `translateY(16px) + opacity 0 → 1` | 300ms ease-out-soft |
| Skeleton → content | opacity 0 → 1 | 200ms ease-out-soft |
| Follow button toggle | Background color crossfade | 200ms ease-out-soft |
| Image lazy load | Blur(4px) → blur(0) as image loads | 300ms linear |

### 8.4 Scroll Behavior

- Feed: standard scroll, no snap
- Image gallery in post detail (multiple images): **horizontal snap scroll**, one image at a time
- Landing page: **scroll-linked kinetic text** (font-weight driven by scroll position via JS)
- Navigation bar: hides on scroll-down, reappears on scroll-up — transition `300ms ease-in-soft`

---

## 9. WebGL & Immersive Elements

### 9.1 Landing Page WebGL Scene

**Concept direction (open for designer interpretation — present 2 options):**

**Option A — Mineral Object**  
A smooth, abstract 3D form (like a river-worn stone or a Brancusi sculpture) slowly rotating. Material: physically-based, matte, `--color-accent` hue with slight subsurface scattering. Background: gradient matching `--color-bg-primary`.

**Option B — Fabric / Fluid Surface**  
A gently undulating cloth or fluid mesh in `--color-surface` tones, responding to mouse position with subtle ripple displacement. No defined object — purely atmospheric.

**Technical constraints (pass to developer):**
- Max poly count: 50,000 triangles for the main mesh
- Target: 60fps on mid-range laptops
- Texture maps: max 1 texture atlas at 1024×1024px
- On mobile: disable WebGL entirely, use static background

**Camera & lighting:**
- Camera: slight perspective, no dramatic FOV (FOV 30–45°)
- Light: one soft directional light (warm, `#FFF0E0` tint) + one very dim ambient light
- No post-processing on mobile, optional subtle bloom on desktop

### 9.2 Kinetic Typography Integration with WebGL

On the landing page, the hero headline should feel connected to the 3D scene:
- When the 3D object "rotates toward" the viewer, font-weight increases (Behavior C intensifies)
- This creates a breathing, synchronized rhythm between type and form

---

## 10. Accessibility Requirements

This is non-negotiable. Every screen must meet **WCAG 2.1 Level AA** minimum.

### 10.1 Color Contrast

| Context | Minimum Ratio |
|---------|--------------|
| Body text on background | 4.5:1 |
| Large text (>18px bold or >24px) | 3:1 |
| UI components (buttons, inputs, focus rings) | 3:1 |

Run all color combinations through a contrast checker before finalizing. Flag any pair that is borderline — we will adjust.

### 10.2 Focus States

Every interactive element must have a **clearly visible focus indicator**:
- Outline: `2px solid --color-accent` with `outline-offset: 2px`
- Never use `outline: none` without a custom replacement

### 10.3 Motion Sensitivity

**All animations and WebGL must be fully disabled when `prefers-reduced-motion: reduce` is active.**

```css
@media (prefers-reduced-motion: reduce) {
  /* All transitions set to 0ms */
  /* WebGL scene: replaced by static image */
  /* Kinetic typography: fixed at a single weight */
  /* Skeleton shimmer: replaced by static flat color */
}
```

Design a static layout version for every animated element.

### 10.4 Touch Targets

Minimum touch target size: **44×44px** for all interactive elements. If the visual element is smaller (e.g., a 24px icon), extend the hit area with padding.

### 10.5 Screen Reader Considerations

- Every image must have an `alt` text placeholder defined in the design spec (even if "decorative")
- Icon-only buttons must have a text label in the spec (e.g., the heart icon button spec should include: `aria-label="Like post"`)
- Indicate loading states in the spec (e.g., "Loading feed…" — we will implement as `aria-live` regions)

---

## 11. Sustainability & Performance

Design decisions that directly reduce page weight and energy consumption:

### 11.1 Image Discipline
- **Feed images:** Design with max 1200px width in mind — do not design UI that requires larger
- **Avatars:** Circular crop — source images will be resized to max 200×200px
- **Illustrations / decorative graphics:** Use SVG exclusively — no PNG/JPG for UI graphics
- **Icons:** Use a single SVG icon set (suggest **Phosphor Icons** or **Lucide**) — no icon fonts

### 11.2 CSS Efficiency
- Design with CSS variables so the entire theme can be switched with minimal re-renders
- Avoid designs that require heavy JavaScript-driven layouts (e.g., complex JS masonry when CSS grid works)
- Prefer CSS transitions over JS-driven animations wherever possible

### 11.3 Font Loading
- Variable fonts: subset to Latin + Korean characters actually used
- Maximum 2 font families loaded on any given page
- Heading font loaded with `font-display: swap`

---

## 12. Responsive Breakpoints

Design must be delivered for **three breakpoints** minimum:

| Name | Width | Primary Device |
|------|-------|---------------|
| Mobile | 375px | iPhone 14 / standard Android |
| Tablet | 768px | iPad Mini / Android tablet |
| Desktop | 1280px | 13" laptop, standard monitor |

Also test at 390px (iPhone Pro) and 1440px (large monitor) — these should work without dedicated designs if the layout is flexible.

**Mobile-first:** Design and specify mobile layouts first. Desktop layouts are the "enhanced" version.

**Key responsive behaviors:**

| Component | Mobile | Desktop |
|-----------|--------|---------|
| Navigation | Bottom tab bar | Top sticky nav bar |
| Feed | Single column, full-width | Single column, max 640px centered |
| Explore | 2-column grid | 3-column grid |
| Post detail | Stacked (image → comments) | Side-by-side (image | comments) |
| Profile grid | 3-column tight grid | 3-column tight grid (wider) |
| New Post | Full-screen wizard | Centered card wizard |
| Landing hero | Static bg + centered text | WebGL canvas + centered text |

---

## 13. Asset Delivery Guidelines

### 13.1 File Format

Deliver all designs in **Figma**. Export the following:

| Asset Type | Format | Notes |
|------------|--------|-------|
| Icons (all) | SVG | Outlined, no fills that clip |
| Illustrations | SVG | Optimized with SVGO |
| Photos / mockup images | WebP | For reference only — actual images will come from users |
| Fonts | WOFF2 + variable TTF | Include all axes used |
| Design tokens | JSON or CSV | Color hex values, spacing values, type scale |

### 13.2 Figma Organization

Structure the Figma file as follows:

```
Cover
├── 00 — Design Tokens (color, type, spacing)
├── 01 — Component Library
│    ├── Atoms (buttons, inputs, avatars, badges)
│    ├── Molecules (post card, comment item, nav bar)
│    └── Organisms (feed, profile header, post detail panel)
├── 02 — Pages
│    ├── Landing (desktop + mobile)
│    ├── Auth (login + signup)
│    ├── Home Feed (desktop + mobile)
│    ├── Explore (desktop + mobile)
│    ├── New Post (desktop + mobile)
│    ├── Post Detail (desktop + mobile)
│    └── Profile (desktop + mobile)
├── 03 — Motion Specs (interaction notes, transitions)
└── 04 — Accessibility Notes
```

### 13.3 Handoff Checklist

Before handing off to development, confirm:

- [ ] All color tokens match the spec in Section 3 (or documented deviations)
- [ ] All interactive states designed (hover, focus, active, disabled, loading)
- [ ] All empty states and error states designed
- [ ] All skeleton loader shapes documented
- [ ] Responsive layouts at all 3 breakpoints
- [ ] Motion specs written for all animated elements
- [ ] `prefers-reduced-motion` static alternatives noted
- [ ] Contrast ratios verified for all text/background pairs
- [ ] All touch targets >= 44×44px verified
- [ ] Aria-labels documented for icon-only buttons

---

## 14. Design Collaboration Workflow

### 14.1 Review Cadence

| Milestone | Review Type | Who |
|-----------|-------------|-----|
| Design Tokens finalized | Async Figma review | Designer + Dev |
| Component Library v1 | Live review session | Designer + Dev |
| Page designs (per phase) | Async Figma review | Designer + Dev |
| Motion spec | Live session (with prototype) | Designer + Dev |
| Final handoff | Sign-off session | Designer + Dev + PM |

### 14.2 Feedback Process

1. Dev feedback is left as **Figma comments** — tagged `[DEV]`
2. Designer responses within **2 business days**
3. Changes documented in a **Change Log** frame in the Figma file
4. Breaking changes (token name changes, structural layout changes) must be flagged explicitly before merging to production

### 14.3 Questions for the Designer

Before starting, please confirm your approach on these open items:

1. **Variable font selection** — Fraunces, Anybody, or your own recommendation? Please share 2–3 options with rationale.
2. **WebGL concept direction** — Option A (Mineral Object) or Option B (Fabric/Fluid)? Or a different concept?
3. **Explore grid** — Masonry (Option B) or uniform grid (Option A)?
4. **Stories feature** — Should the stories row on Home Feed be included in Phase 1 designs or deferred?
5. **Dark mode** — Design for it in Phase 1, or plan for Phase 2?

---

*End of Design Brief*

> Questions or clarifications? Open a comment in the shared Figma file or reach out directly.
