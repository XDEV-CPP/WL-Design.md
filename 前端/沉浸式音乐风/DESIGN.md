---
version: 1.0
name: "沉浸式音乐风"
description: "沉浸式音乐风：深色界面，画布 #252525，正文色 #ffffff，组件圆角 9999px。"
colors:
  spotify-green: "#1ed760"
  near-black: "#121212"
  dark-surface: "#181818"
  mid-dark: "#1f1f1f"
  white: "#ffffff"
  silver: "#b3b3b3"
  near-white: "#cbcbcb"
  light: "#fdfdfd"
  negative-red: "#f3727f"
  warning-orange: "#ffa42b"
  announcement-blue: "#539df5"
  dark-card: "#252525"
  mid-card: "#272727"
  border-gray: "#4d4d4d"
  light-border: "#7c7c7c"
  separator: "#b3b3b3"
  light-surface: "#eeeeee"
  spotify-green-border: "#1db954"
---

# 沉浸式音乐风

**定位**：Near-black immersive dark theme；Spotify Green as singular brand accent；SpotifyMixUI/CircularSp font family with global script

## 颜色

### Primary Brand

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Spotify Green | #1ed760 | Primary brand accent — play buttons, active states, CTAs |
| Near Black | #121212 | Deepest background surface |
| Dark Surface | #181818 | Cards, containers, elevated surfaces |
| Mid Dark | #1f1f1f | Button backgrounds, interactive surfaces |

### Text

| 名称 | 值 | 用途 |
| --- | --- | --- |
| White | #ffffff | --text-base, primary text |
| Silver | #b3b3b3 | Secondary text, muted labels, inactive nav |
| Near White | #cbcbcb | Slightly brighter secondary text |
| Light | #fdfdfd | Near-pure white for maximum emphasis |

### Semantic

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Negative Red | #f3727f | --text-negative, error states |
| Warning Orange | #ffa42b | --text-warning, warning states |
| Announcement Blue | #539df5 | --text-announcement, info states |

### Surface & Border

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Dark Card | #252525 | Elevated card surface |
| Mid Card | #272727 | Alternate card surface |
| Border Gray | #4d4d4d | Button borders on dark |
| Light Border | #7c7c7c | Outlined button borders, muted links |
| Separator | #b3b3b3 | Divider lines |
| Light Surface | #eeeeee | Light-mode buttons (rare) |
| Spotify Green Border | #1db954 | Green accent border variant |

### Shadows

- **Heavy** (`rgba(0,0,0,0.5) 0px 8px 24px`): Dialogs, menus, elevated panels
- **Medium** (`rgba(0,0,0,0.3) 0px 8px 8px`): Cards, dropdowns
- **Inset Border** (`rgb(18,18,18) 0px 1px 0px, rgb(124,124,124) 0px 0px 0px 1px inset`): Input border-shadow combo

## 字体

### Font Families

- **Title**: `SpotifyMixUITitle`, fallbacks: `CircularSp-Arab, CircularSp-Hebr, CircularSp-Cyrl, CircularSp-Grek, CircularSp-Deva, Helvetica Neue, helvetica, arial, Hiragino Sans, Hiragino Kaku Gothic ProN, Meiryo, MS Gothic`
- **UI / Body**: `SpotifyMixUI`, same fallback stack

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Section Title | SpotifyMixUITitle | 24px (1.50rem) | 700 | normal | normal | Bold title weight |
| Feature Heading | SpotifyMixUI | 18px (1.13rem) | 600 | 1.30 (tight) | normal | Semibold section heads |
| Body Bold | SpotifyMixUI | 16px (1.00rem) | 700 | normal | normal | Emphasized text |
| Body | SpotifyMixUI | 16px (1.00rem) | 400 | normal | normal | Standard body |
| Button Uppercase | SpotifyMixUI | 14px (0.88rem) | 600–700 | 1.00 (tight) | 1.4px–2px | `text-transform: uppercase` |
| Button | SpotifyMixUI | 14px (0.88rem) | 700 | normal | 0.14px | Standard button |
| Nav Link Bold | SpotifyMixUI | 14px (0.88rem) | 700 | normal | normal | Navigation |
| Nav Link | SpotifyMixUI | 14px (0.88rem) | 400 | normal | normal | Inactive nav |
| Caption Bold | SpotifyMixUI | 14px (0.88rem) | 700 | 1.50–1.54 | normal | Bold metadata |
| Caption | SpotifyMixUI | 14px (0.88rem) | 400 | normal | normal | Metadata |
| Small Bold | SpotifyMixUI | 12px (0.75rem) | 700 | 1.50 | normal | Tags, counts |
| Small | SpotifyMixUI | 12px (0.75rem) | 400 | normal | normal | Fine print |
| Badge | SpotifyMixUI | 10.5px (0.66rem) | 600 | 1.33 | normal | `text-transform: capitalize` |
| Micro | SpotifyMixUI | 10px (0.63rem) | 400 | normal | normal | Smallest text |

## 组件

### Buttons

**Dark Pill**

- Background: `#1f1f1f`
- Text: `#ffffff` or `#b3b3b3`
- Padding: 8px 16px
- Radius: 9999px (full pill)
- Use: Navigation pills, secondary actions

**Dark Large Pill**

- Background: `#181818`
- Text: `#ffffff`
- Padding: 0px 43px
- Radius: 500px
- Use: Primary app navigation buttons

**Light Pill**

- Background: `#eeeeee`
- Text: `#181818`
- Radius: 500px
- Use: Light-mode CTAs (cookie consent, marketing)

**Outlined Pill**

- Background: transparent
- Text: `#ffffff`
- Border: `1px solid #7c7c7c`
- Padding: 4px 16px 4px 36px (asymmetric for icon)
- Radius: 9999px
- Use: Follow buttons, secondary actions

**Circular Play**

- Background: `#1f1f1f`
- Text: `#ffffff`
- Padding: 12px
- Radius: 50% (circle)
- Use: Play/pause controls

### Cards & Containers

- Background: `#181818` or `#1f1f1f`
- Radius: 6px–8px
- No visible borders on most cards
- Hover: slight background lightening
- Shadow: `rgba(0,0,0,0.3) 0px 8px 8px` on elevated

### Inputs

- Search input: `#1f1f1f` background, `#ffffff` text
- Radius: 500px (pill)
- Padding: 12px 96px 12px 48px (icon-aware)
- Focus: border becomes `#000000`, outline `1px solid`

### Navigation

- Dark sidebar with SpotifyMixUI 14px weight 700 for active, 400 for inactive
- `#b3b3b3` muted color for inactive items, `#ffffff` for active
- Circular icon buttons (50% radius)
- Spotify logo top-left in green

## 布局

### Spacing System

- Base unit: 8px
- Scale: 1px, 2px, 3px, 4px, 5px, 6px, 8px, 10px, 12px, 14px, 15px, 16px, 20px

### Grid & Container

- Sidebar (fixed) + main content area
- Grid-based album/playlist cards
- Full-width now-playing bar at bottom
- Responsive content area fills remaining space

### Whitespace Philosophy

- **Dark compression**: Spotify packs content densely — playlist grids, track lists, and navigation are all tightly spaced. The dark background provides visual rest between elements without needing large gaps.
- **Content density over breathing room**: This is an app, not a marketing site. Every pixel serves the listening experience.

### Border Radius Scale

- Minimal (2px): Badges, explicit tags
- Subtle (4px): Inputs, small elements
- Standard (6px): Album art containers, cards
- Comfortable (8px): Sections, dialogs
- Medium (10px–20px): Panels, overlay elements
- Large (100px): Large pill buttons
- Pill (500px): Primary buttons, search input
- Full Pill (9999px): Navigation pills, search
- Circle (50%): Play buttons, avatars, icons

## 阴影与层级

| Level | Treatment | Use |
|-------|-----------|-----|
| Base (Level 0) | `#121212` background | Deepest layer, page background |
| Surface (Level 1) | `#181818` or `#1f1f1f` | Cards, sidebar, containers |
| Elevated (Level 2) | `rgba(0,0,0,0.3) 0px 8px 8px` | Dropdown menus, hover cards |
| Dialog (Level 3) | `rgba(0,0,0,0.5) 0px 8px 24px` | Modals, overlays, menus |
| Inset (Border) | `rgb(18,18,18) 0px 1px 0px, rgb(124,124,124) 0px 0px 0px 1px inset` | Input borders |

**Shadow Philosophy**: Spotify uses notably heavy shadows for a dark-themed app.

## 规则

### 必须

- Use near-black backgrounds (#121212–#1f1f1f)
- Apply Spotify Green (#1ed760) only for play controls, active states, and primary CTAs
- Use pill shape (500px–9999px) for all buttons
- Apply uppercase + wide letter-spacing (1.4px–2px) on button labels
- Keep typography compact (10px–24px range)
- Use heavy shadows (0.3–0.5 opacity) for elevated elements on dark backgrounds
- Let album art provide color
### 禁止

- Don't use Spotify Green decoratively or on backgrounds
- Don't use light backgrounds for primary surfaces
- Don't skip the pill/circle geometry on buttons
- Don't use thin/subtle shadows
- Don't add additional brand colors
- Don't use relaxed line-heights
- Don't expose raw gray borders

## 响应式

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile Small | <425px | Compact mobile layout |
| Mobile | 425–576px | Standard mobile |
| Tablet | 576–768px | 2-column grid |
| Tablet Large | 768–896px | Expanded layout |
| Desktop Small | 896–1024px | Sidebar visible |
| Desktop | 1024–1280px | Full desktop layout |
| Large Desktop | >1280px | Expanded grid |

### Collapsing Strategy

- Sidebar: full → collapsed → hidden
- Album grid: 5 columns → 3 → 2 → 1
- Now-playing bar: maintained at all sizes
- Search: pill input maintained, width adjusts
- Navigation: sidebar → bottom bar on mobile
