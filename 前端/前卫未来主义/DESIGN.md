---
version: 1.0
name: "前卫未来主义"
description: "前卫未来主义：深色界面，画布 #000000，正文色 #FFFFFF。"
colors:
  lamborghini-gold: "#FFC000"
  pure-white: "#FFFFFF"
  dark-gold: "#917300"
  gold-text: "#FFCE3E"
  cyan-pulse: "#29ABE2"
  link-blue: "#3860BE"
  absolute-black: "#000000"
  charcoal: "#202020"
  dark-iron: "#181818"
  near-white: "#F8F8F8"
  mist: "#E6E6E6"
  pure-white: "#FFFFFF"
  smoke: "#F5F5F5"
  graphite: "#494949"
  ash: "#7D7D7D"
  steel: "#969696"
  slate: "#666666"
  iron: "#555555"
  shadow: "#313131"
  cyan-pulse: "#29ABE2"
  link-blue: "#3860BE"
  teal-action: "#1EAEDB"
---

# 前卫未来主义

**定位**：True black dominant surfaces with white and gold；LamboType custom Neo-Grotesk font with 12° angled；Lamborghini Gold as the sole accent color

## 颜色

### Primary

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Lamborghini Gold | #FFC000 | The signature accent color — a warm, saturated amber-gold… |
| Pure White | #FFFFFF | Primary text color on dark surfaces, logo rendering, nav… |

### Secondary & Accent

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Dark Gold | #917300 | Hover/pressed state for gold buttons — a deep amber (rgb… |
| Gold Text | #FFCE3E | Slightly lighter gold variant (rgb 255, 206, 62) used for… |
| Cyan Pulse | #29ABE2 | Electric blue-cyan (rgb 41, 171, 226) appearing as an… |
| Link Blue | #3860BE | Medium blue (rgb 56, 96, 190) used universally for link… |

### Surface & Background

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Absolute Black | #000000 | The dominant surface color — used for page background… |
| Charcoal | #202020 | Elevated dark surface (rgb 32, 32, 32) — the primary… |
| Dark Iron | #181818 | Subtle surface variant (rgb 24, 24, 24) — barely… |
| Near White | #F8F8F8 | Rare light surface (rgb 248, 248, 248) for content blocks… |
| Mist | #E6E6E6 | Light gray surface for secondary light-mode containers |

### Neutrals & Text

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Pure White | #FFFFFF | Primary text on dark backgrounds — headlines, body, nav… |
| Smoke | #F5F5F5 | Secondary text on dark surfaces — slightly softer than… |
| Graphite | #494949 | Dark gray text on light surfaces (rgb 73, 73, 73) |
| Ash | #7D7D7D | Mid-range gray for muted text, timestamps, and metadata… |
| Steel | #969696 | Lighter gray for disabled text and subtle labels (rgb… |
| Slate | #666666 | Alternative mid-gray for secondary content |
| Iron | #555555 | Dark mid-gray for body text variants |
| Shadow | #313131 | Very dark gray for text on dark surfaces where white is… |

### Semantic & Accent

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Cyan Pulse | #29ABE2 | Used for informational highlights and interactive feedback |
| Link Blue | #3860BE | Universal hover state for all hyperlinks |
| Teal Action | #1EAEDB | Button hover background for transparent/ghost variants… |

### Gradient System

- No explicit gradients in the color palette — the dark-to-light progression is achieved through surface layering: `#000000` → `#181818` → `#202020` → `#494949` → `#7D7D7D`
- Video heroes use natural atmospheric gradients from the content itself
- Top-of-page gradient: subtle dark-to-darker fade at the edges of full-bleed imagery

## 字体

### Font Family

- **Display & UI**: `LamboType`, Roboto, Helvetica Neue, Arial — custom Neo-Grotesk typeface by Character Type for Lamborghini's 2024 brand refresh. Available in widths from Normal to Ultracompressed and weights from Light (300) to Black. Features 12° angled terminals inspired by aerodynamic car geometry, hexagonal construction logic, and support for 200+ languages including Latin, Cyrillic, and Greek
- **Fallback/UI**: `Open Sans` — used for some button/form contexts as system fallback
- **No italic variants** observed on the marketing site — the brand voice is always upright

### Hierarchy

| Role | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|--------|-------------|----------------|-------|
| Hero Display | 120px (7.50rem) | 400 | 0.92 | normal | LamboType, uppercase, maximum impact |
| Display 2 | 80px (5.00rem) | 400 | 1.13 | normal | LamboType, uppercase, major section titles |
| Section Title | 54px (3.38rem) | 400 | 1.19 | normal | LamboType, uppercase |
| Sub-section | 40px (2.50rem) | 400 | 1.15 | normal | LamboType, uppercase |
| Feature Heading | 27px (1.69rem) | 400 | 1.37 | normal | LamboType, uppercase |
| Card Title | 24px (1.50rem) | 400 | — | normal | LamboType |
| Body Large | 18px (1.13rem) | 400 | 1.56 | normal | LamboType, mixed case and uppercase variants |
| Body / UI | 16px (1.00rem) | 400/700 | 1.50 | normal/0.16px | LamboType, primary body text |
| Button Large | 16px (1.00rem) | 400 | 1.50 | normal | Gold CTA buttons |
| Button Standard | 14.4px (0.90rem) | 300/700 | 1.00 | 0.14–0.2px | LamboType, uppercase, ghost buttons |
| Button Small | 13px (0.81rem) | 300/500 | 1.20 | 0.13–0.2px | LamboType, compact button variant |
| Caption | 14px (0.88rem) | 600/700 | 1.14–1.50 | -0.42px | LamboType, uppercase, negative tracking |
| Label | 12px (0.75rem) | 400/500 | 1.83 | 0.96px | LamboType, uppercase badges and micro labels |
| Micro | 10px (0.63rem) | 400 | 1.00–2.00 | 0.225px | LamboType, uppercase, smallest text |

## 组件

### Buttons

All buttons use **zero border-radius** — sharp, angular rectangles that echo the aggressive lines of Lamborghini vehicles.

- Default: bg `#FFC000` (Lamborghini Gold), text `#000000`, padding 24px, fontSize 16px, fontWeight 400, borderRadius 0px, no border
- Hover: bg `#917300` (Dark Gold), darkens significantly
- Class: `btn-accent btn-large`
- Used for: "Discover More", "Tickets", "Start Configuration"

- Default: bg transparent, text `#FFFFFF`, border 1px solid `#FFFFFF`, padding 16px, opacity 0.5
- Hover: bg `#1EAEDB` (Teal Action), text white, opacity 0.7
- Focus: bg `#1EAEDB`, border 1px solid `#000000`, outline 2px solid `#000000`
- Used for: secondary CTAs on hero sections and dark panels

- Default: bg `#FFFFFF`, text `#202020`, no border
- Used for: CTAs on dark sections where gold isn't appropriate

- Default: bg `#000000`, text `#202020`
- Used for: Inverted CTA on light sections

- Default: bg `#969696`, text `#202020`
- Used for: secondary/tertiary actions, badge-like buttons

### Cards & Containers

- Background: `#202020` (Charcoal) on black canvas, or `#000000` on lighter sections
- Border: `0px 1px solid #202020` bottom borders for section dividers
- Border-radius: 0px (completely sharp corners)
- Shadow: minimal, uses overlay opacity for depth
- Content: full-bleed photography + overlaid text in white

### Inputs & Forms

- Minimal form presence on the marketing site
- Switch elements: border-radius 20px (the only rounded element), border 1px solid `#DDDDDD`
- Cookie banner input style: white text on black with `#7D7D7D` borders

### Navigation

- **Desktop**: Centered bull logo, "MENU" hamburger with icon on left, search icon + bookmarks icon on right
- **Background**: Transparent (inherits black page background)
- **Sticky**: Fixed to top, floats above content
- **No visible borders or shadows** — elements float in the darkness
- **"MENU" label**: White text at 14px weight 400, uppercase, accompanies hamburger icon
- **Hexagonal motifs**: Pause button on hero sections uses hexagonal outline shape

### Image Treatment

- **Hero**: Full-viewport video sections (100vh) with cinematic event/vehicle footage
- **Event photography**: Full-bleed aerial shots of Lamborghini Arena events
- **Vehicle imagery**: High-contrast studio shots on dark backgrounds, full-width
- **Aspect ratios**: Predominantly 16:9 and wider for cinematic feel
- **Dark gradient overlays**: Subtle darkening at top/bottom edges of video to ensure text legibility

### Distinctive Components

- **Hexagonal Pause Button**: Video control uses a hexagonal outline (matching the brand's geometric DNA from the typeface), positioned bottom-right of hero sections
- **Progress Bar**: Thin white line at bottom of hero sections indicating video/slide progress
- **Badge/Tag**: bg `#969696`, text white, padding 8px, fontSize 10px, borderRadius 2px — tiny metallic pills

## 布局

### Spacing System

- **Base unit**: 8px
- **Full scale**: 2px, 4px, 5px, 8px, 10px, 12px, 15px, 16px, 20px, 24px, 32px, 40px, 48px, 56px
- **Button padding**: 16px (ghost), 24px (gold accent)
- **Section padding**: 48–56px vertical, 40px horizontal
- **Small spacing**: 2–5px for fine adjustments (badge padding, border spacing)

### Grid & Container

- **Framework**: Bootstrap grid system (container + row + col)
- **Max width**: 1440px (largest breakpoint)
- **Columns**: Standard 12-column Bootstrap grid
- **Full-bleed**: Hero sections break out of grid to fill viewport edge-to-edge
- **Content areas**: Centered within 1200px max-width containers

### Whitespace Philosophy

Lamborghini uses darkness as whitespace.

### Border Radius Scale

| Value | Context |
|-------|---------|
| 0px | Default for everything — buttons, cards, containers, images |
| 1px | Subtle span elements |
| 2px | Badges, close buttons, cookie elements — barely perceptible |
| 20px | Toggle switches only — the sole rounded element |

## 阴影与层级

| Level | Treatment | Use |
|-------|-----------|-----|
| Level 0 (Abyss) | `#000000` flat | Page background, deepest layer |
| Level 1 (Surface) | `#181818` or `#202020` | Cards, content panels, elevated sections |
| Level 2 (Overlay) | `rgba(0,0,0,0.7)` | Modal backdrops, video dimming |
| Level 3 (Fog) | `rgba(0,0,0,0.5)` | Lighter overlays, hover states |
| Level 4 (Mist) | `rgba(0,0,0,0.25)` | Subtle depth hints |

### Shadow Philosophy

On a black canvas, traditional drop shadows are invisible — instead, the system creates elevation by shifting from absolute black to progressively lighter dark grays: `#000000` → `#181818` → `#202020` → `#494949`.

### Decorative Depth

- Full-bleed video provides atmospheric depth through cinematic lighting
- The hexagonal pause button floats with a thin white outline stroke
- Progress bars at hero section bottoms create a subtle horizon line
- No gradients, glows, or blur effects on UI elements — the photography provides all visual richness

## 规则

### 必须

- Use absolute black (#000000) as the primary background
- Apply Lamborghini Gold (#FFC000) exclusively for primary CTA buttons
- Set all display headings in uppercase with LamboType
- Use zero border-radius on buttons and cards
- Maintain tight line-heights (0.92–1.19) on display type to create dense, architectural text blocks
- Use the transparent ghost button (white border, 50% opacity) as the secondary CTA on dark backgrounds
- Let full-viewport video/photography carry emotional weight
- Reserve hexagonal geometry for UI icons and the video control button
- Use weight 400 (regular) for headlines
- Keep the gray palette achromatic
### 禁止

- Introduce additional accent colors beyond gold
- Apply border-radius to buttons or cards
- Use LamboType in italic or decorative styles
- Add gradients to buttons or surfaces
- Use light backgrounds as the primary canvas
- Mix lowercase into display headings
- Add hover animations with scale or translate
- Use Open Sans for display text
- Create busy layouts with many small elements
- Apply shadows to elements

## 响应式

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile Small | <425px | Single column, reduced type scale, stacked buttons |
| Mobile | 425-576px | Single column, hamburger nav, hero text ~40px |
| Tablet Small | 576-768px | 2-column grid begins, padding adjusts |
| Tablet | 768-1024px | 2-column layout, expanded hero, vehicle cards side-by-side |
| Desktop | 1024-1280px | Full navigation, 3+ column grids, display text at 80px |
| Desktop Large | 1280-1440px | Full layout, hero at 120px display, max-width containers |
| Wide | >1440px | Content centered, margins expand, hero fills viewport |

### Touch Targets

- Gold CTA buttons: 48px+ minimum height with 24px padding (exceeds WCAG 44×44px)
- Ghost buttons: 48px+ with 16px padding
- Hamburger menu: large touch target (~48px square)
- Hexagonal pause button: approximately 48px diameter

### Collapsing Strategy

- **Navigation**: Always hamburger-based ("MENU" + icon) — no horizontal nav expansion on any breakpoint
- **Hero video**: Maintains full-viewport height across all breakpoints, adjusting object-fit
- **Display type**: Scales from 120px (desktop) → 80px (tablet) → 54px/40px (mobile)
- **Button layout**: Side-by-side on desktop, stacks vertically on mobile
- **Grid columns**: 3-column → 2-column → 1-column progression
- **Section spacing**: Reduces from 56px → 40px → 24px vertical padding

### Image Behavior

- Hero videos use `object-fit: cover` to maintain cinematic framing at all sizes
- Vehicle images scale within their containers with maintained aspect ratios
- Event photography crops to viewport width on narrow screens
- Background images darken at edges to maintain text contrast on all viewports

## 其他参数

- on a black background — hover state changes to Teal Action (#1EAEDB) background with 70% opacity"
