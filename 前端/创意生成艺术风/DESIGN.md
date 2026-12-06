---
version: 1.0
name: "创意生成艺术风"
description: "创意生成艺术风：浅色界面，画布 #e9ecf2，正文色 #404040。"
colors:
  runway-black: "#000000"
  deep-black: "#030303"
  dark-surface: "#1a1a1a"
  pure-white: "#ffffff"
  near-white: "#fefefe"
  cool-cloud: "#e9ecf2"
  border-dark: "#27272a"
  charcoal: "#404040"
  near-charcoal: "#3f3f3f"
  cool-slate: "#767d88"
  mid-slate: "#7d848e"
  muted-gray: "#a7a7a7"
  cool-silver: "#c9ccd1"
  light-silver: "#d0d4d4"
  tailwind-gray: "#6b7280"
  dark-link: "#0c0c0c"
  footer-gray: "#999999"
---

# 创意生成艺术风

**定位**：Cinematic full-bleed photography and video as primary；Single typeface system: abcNormal for everything from；Dark-dominant palette with cool-toned neutrals

## 颜色

### Primary

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Runway Black | #000000 | The primary page background and maximum-emphasis text |
| Deep Black | #030303 | A near-imperceptible variant for layered dark surfaces |
| Dark Surface | #1a1a1a | Card backgrounds and elevated dark containers |
| Pure White | #ffffff | Primary text on dark surfaces and light-section… |

### Surface & Background

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Near White | #fefefe | The lightest surface — barely distinguishable from pure… |
| Cool Cloud | #e9ecf2 | Light section backgrounds with a cool blue-gray tint |
| Border Dark | #27272a | The single dark-mode border color — barely visible… |

### Neutrals & Text

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Charcoal | #404040 | Primary body text on light surfaces and secondary text |
| Near Charcoal | #3f3f3f | Slightly lighter variant for dark-section secondary text |
| Cool Slate | #767d88 | Secondary body text — a distinctly blue-gray cool neutral |
| Mid Slate | #7d848e | Tertiary text, metadata descriptions |
| Muted Gray | #a7a7a7 | De-emphasized content, timestamps |
| Cool Silver | #c9ccd1 | Light borders and dividers |
| Light Silver | #d0d4d4 | The lightest border/divider variant |
| Tailwind Gray | #6b7280 | Standard Tailwind neutral for supplementary text |
| Dark Link | #0c0c0c | Darkest link text — nearly black |
| Footer Gray | #999999 | Footer links and deeply muted content |

### Gradient System

- **None in the interface.** Visual richness comes entirely from photographic content — AI-generated and enhanced imagery provides all the color and gradient the design needs. The interface itself is intentionally colorless.

## 字体

### Font Family

- **Universal**: `abcNormal`, with fallback: `abcNormal Fallback`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display / Hero | abcNormal | 48px (3rem) | 400 | 1.00 (tight) | -1.2px | Maximum size, film-title presence |
| Section Heading | abcNormal | 40px (2.5rem) | 400 | 1.00–1.10 | -1px to 0px | Feature section titles |
| Sub-heading | abcNormal | 36px (2.25rem) | 400 | 1.00 (tight) | -0.9px | Secondary section markers |
| Card Title | abcNormal | 24px (1.5rem) | 400 | 1.00 (tight) | normal | Article and card headings |
| Feature Title | abcNormal | 20px (1.25rem) | 400 | 1.00 (tight) | normal | Small headings |
| Body / Button | abcNormal | 16px (1rem) | 400–600 | 1.30–1.50 | -0.16px to normal | Standard body, nav links |
| Caption / Label | abcNormal | 14px (0.88rem) | 500–600 | 1.25–1.43 | 0.35px (uppercase) | Metadata, section labels |
| Small | abcNormal | 13px (0.81rem) | 400 | 1.30 (tight) | -0.16px to -0.26px | Compact descriptions |
| Micro / Tag | abcNormal | 11px (0.69rem) | 450 | 1.30 (tight) | normal | Uppercase tags, tiny labels |

## 组件

### Buttons

- Text: weight 600 at 14px abcNormal
- Background: likely transparent or dark, with minimal border
- Radius: small (4px) for button-like links
- The button design is extremely restrained — no heavy fills or borders detected
- Interactive elements blend into the editorial flow

### Cards & Containers

- Background: transparent or Dark Surface (`#1a1a1a`)
- Border: `1px solid #27272a` (dark mode) — barely visible containment
- Radius: small (4–8px) for functional elements; 16px for alert-style containers
- Shadow: zero — no shadows on any element
- Cards are primarily photographic — the image IS the card

### Navigation

- Minimal horizontal nav — transparent over hero content
- Logo: Runway wordmark in white/black
- Links: abcNormal at 16px, weight 400–600
- Hover: text shifts to white or higher opacity
- Extremely subtle — designed to not compete with visual content

### Image Treatment

- Full-bleed cinematic photography and video dominate
- AI-generated content shown at large scale as primary visual elements
- Mixed-size image grids creating editorial magazine layouts
- Dark overlays on hero images for text readability
- Product screenshots with subtle rounded corners (8px)

### Distinctive Components

**Cinematic Hero**

- Full-viewport image or video with text overlay
- Headline in 48px abcNormal, white on dark imagery
- The image is always cinematic quality — film-grade composition

**Research Article Cards**

- Photographic thumbnails with article titles
- Mixed-size grid layout (large feature + smaller supporting)
- Clean text overlay or below-image caption style

**Trust Bar**

- Company logos (leading organizations across industries)
- Clean, monochrome treatment
- Horizontal layout with generous spacing

**Mission Statement**

- "We are building AI to simulate the world through imagination, art and aesthetics"
- On a dark background with white text
- The emotional close — artistic and philosophical

## 布局

### Spacing System

- Base unit: 8px
- Scale: 4px, 6px, 8px, 12px, 16px, 20px, 24px, 28px, 32px, 48px, 64px, 78px
- Section vertical spacing: generous (48–78px)
- Component gaps: 16–24px

### Grid & Container

- Max container width: up to 1600px (cinema-wide)
- Hero: full-viewport, edge-to-edge
- Content sections: centered with generous margins
- Image grids: asymmetric, magazine-style mixed sizes
- Footer: full-width dark section

### Whitespace Philosophy

- **Cinema-grade breathing**: Large vertical gaps between sections create a scrolling experience that feels like watching scenes change.
- **Images replace whitespace**: Where other sites use empty space, Runway fills it with photography. The visual content IS the breathing room.
- **Editorial grid asymmetry**: The image grid uses intentionally varied sizes — large hero images paired with smaller supporting images, creating visual rhythm.

### Border Radius Scale

- Sharp (4px): Buttons, small interactive elements
- Subtle (6px): Links, small containers
- Comfortable (8px): Standard containers, image cards
- Generous (16px): Alert-style containers, featured elements

## 阴影与层级

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow, no border | Everything — the dominant state |
| Bordered (Level 1) | `1px solid #27272a` | Alert containers only |
| Dark Section (Level 2) | Dark bg (#000000 / #1a1a1a) with light text | Hero, features, footer |
| Light Section (Level 3) | White/Cool Cloud bg with dark text | Content sections, research |

**Shadow Philosophy**: Runway uses **zero shadows**.

## 规则

### 必须

- Use full-bleed cinematic photography as the primary visual element
- Use abcNormal for all text
- Keep display line-heights at 1.0 with negative letter-spacing for film-title density
- Use the cool-gray neutral palette (#767d88, #7d848e) for secondary text
- Maintain zero shadows
- Use uppercase with letter-spacing for navigational labels (14px, 0.35px spacing)
- Apply small border-radius (4–8px)
- Let visual content (photos, videos) dominate
- Use weight 450 for micro labels
### 禁止

- Don't add decorative colors to the interface
- Don't use heavy borders or shadows
- Don't use pill-shaped radius
- Don't use bold (700+) weight
- Don't compete with the visual content
- Don't use gradient backgrounds in the interface
- Don't use more than one typeface
- Don't use body line-height above 1.50
- Don't reduce image quality

## 响应式

### Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <640px | Single column, stacked images, reduced hero text |
| Tablet | 640–768px | 2-column image grids begin |
| Small Desktop | 768–1024px | Standard layout |
| Desktop | 1024–1280px | Full layout, expanded hero |
| Large Desktop | 1280–1600px | Maximum cinema-width container |

### Touch Targets

- Navigation links at comfortable 16px
- Article cards serve as large touch targets
- Buttons at 14px weight 600 with adequate padding

### Collapsing Strategy

- **Navigation**: Collapses to hamburger on mobile
- **Hero**: Full-bleed maintained, text scales down
- **Image grids**: Multi-column → 2-column → single column
- **Research articles**: Feature-size cards → stacked full-width
- **Trust logos**: Horizontal scroll or reduced grid

### Image Behavior

- Cinematic images scale proportionally
- Full-bleed hero maintained across all sizes
- Image grids reflow to fewer columns
- Video content maintains aspect ratio

## 其他参数

- "Design a research article grid: one large card (50% width) with a cinematic image and 24px title,
