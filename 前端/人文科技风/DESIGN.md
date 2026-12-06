---
version: alpha
name: Claude-design-analysis
description: "人文科技风：浅色界面，画布 #faf9f5，主色 #cc785c，正文色 #141413，标题字体 Copernicus, Tiempos Headline, serif，卡片圆角 12px。"

colors:
  primary: "#cc785c"
  primary-active: "#a9583e"
  primary-disabled: "#e6dfd8"
  ink: "#141413"
  body: "#3d3d3a"
  body-strong: "#252523"
  muted: "#6c6a64"
  muted-soft: "#8e8b82"
  hairline: "#e6dfd8"
  hairline-soft: "#ebe6df"
  canvas: "#faf9f5"
  surface-soft: "#f5f0e8"
  surface-card: "#efe9de"
  surface-cream-strong: "#e8e0d2"
  surface-dark: "#181715"
  surface-dark-elevated: "#252320"
  surface-dark-soft: "#1f1e1b"
  on-primary: "#ffffff"
  on-dark: "#faf9f5"
  on-dark-soft: "#a09d96"
  accent-teal: "#5db8a6"
  accent-amber: "#e8a55a"
  success: "#5db872"
  warning: "#d4a017"
  error: "#c64545"

typography:
  display-xl:
    fontFamily: "Copernicus, Tiempos Headline, serif"
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -1.5px
  display-lg:
    fontFamily: "Copernicus, Tiempos Headline, serif"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -1px
  display-md:
    fontFamily: "Copernicus, Tiempos Headline, serif"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.5px
  display-sm:
    fontFamily: "Copernicus, Tiempos Headline, serif"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.3px
  title-lg:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0
  title-md:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  body-md:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body-sm:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  caption:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 1.5px
  code:
    fontFamily: "JetBrains Mono, ui-monospace, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
  button:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0
  nav-link:
    fontFamily: "StyreneB, Inter, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 40px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
  button-primary-disabled:
    backgroundColor: "{colors.primary-disabled}"
    textColor: "{colors.muted}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 40px
  button-secondary-on-dark:
    backgroundColor: "{colors.surface-dark-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-text-link:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 36px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: 96px
  hero-illustration-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
  feature-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  product-mockup-card-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  code-window-card:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    padding: 24px
  model-comparison-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-card-featured:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  callout-card-coral:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  connector-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.lg}"
    padding: 20px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 14px
    height: 40px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  cookie-consent-card:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 24px
  category-tab:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.nav-link}"
    padding: 8px 14px
    rounded: "{rounded.md}"
  category-tab-active:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.md}"
  badge-pill:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  badge-coral:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  cta-band-coral:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-sm}"
    rounded: "{rounded.lg}"
    padding: 64px
  cta-band-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-sm}"
    rounded: "{rounded.lg}"
    padding: 64px
  footer:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark-soft}"
    typography: "{typography.body-sm}"
    padding: 64px
---

# 人文科技风 · Claude-design-analysis

**定位**：Warm cream canvas with dark warm-ink text .；Coral primary CTA . Used scarcely on；Slab-serif display headlines via Copernicus

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #cc785c | signature Anthropic warm coral |
| primary-active | #a9583e | press / hover-darker variant |
| primary-disabled | #e6dfd8 | desaturated cream-tinted disabled state |
| ink | #141413 | All headlines and primary text |
| body | #3d3d3a | Default running-text color |
| body-strong | #252523 | Emphasized paragraphs, lead text |
| muted | #6c6a64 | Sub-headings, breadcrumbs, footer-adjacent secondary text |
| muted-soft | #8e8b82 | Captions, fine-print, copyright lines |
| hairline | #e6dfd8 | 1px border tone on cream surfaces |
| hairline-soft | #ebe6df | Barely-visible divider used inside the same band |
| canvas | #faf9f5 | default page floor |
| surface-soft | #f5f0e8 | Section dividers, very-soft band backgrounds |
| surface-card | #efe9de | Feature cards, content cards |
| surface-cream-strong | #e8e0d2 | strongest-cream variant used on selected category tabs and… |
| surface-dark | #181715 | Code editor mockups, model showcase cards, footer |
| surface-dark-elevated | #252320 | Elevated cards inside dark bands (settings panels in mockups) |
| surface-dark-soft | #1f1e1b | Slightly lighter dark, used for code block backgrounds inside… |
| on-primary | #ffffff | Text on coral buttons |
| on-dark | #faf9f5 | Cream-tinted white used on dark surfaces (echoes the canvas… |
| on-dark-soft | #a09d96 | Footer body text, secondary labels in dark mockups |
| accent-teal | #5db8a6 | Used sparingly on secondary product surfaces (terminal status… |
| accent-amber | #e8a55a | small companion warm-tone used on category badges and inline… |
| success | #5db872 | Green status dots, "available" indicators |
| warning | #d4a017 | Warning callouts (rare on marketing surfaces) |
| error | #c64545 | Validation errors |

## 字体

字体族：Copernicus, Tiempos Headline, serif、StyreneB, Inter, sans-serif、JetBrains Mono, ui-monospace, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 64px | 400 | 1.05 | -1.5px | Homepage h1 ("Meet your thinking partner") — Copernicus serif |
| display-lg | 48px | 400 | 1.1 | -1px | Section heads — Copernicus |
| display-md | 36px | 400 | 1.15 | -0.5px | Sub-section heads, model names — Copernicus |
| display-sm | 28px | 400 | 1.2 | -0.3px | Pricing tier names, callout headlines — Copernicus |
| title-lg | 22px | 500 | 1.3 | 0 | Pricing plan size labels — StyreneB |
| title-md | 18px | 500 | 1.4 | 0 | Feature card titles, intro paragraphs |
| title-sm | 16px | 500 | 1.4 | 0 | Connector tile titles, list labels |
| body-md | 16px | 400 | 1.55 | 0 | Default running-text — StyreneB |
| body-sm | 14px | 400 | 1.55 | 0 | Footer body, fine-print |
| caption | 13px | 500 | 1.4 | 0 | Badge labels, captions |
| caption-uppercase | 12px | 500 | 1.4 | 1.5px | Category tags, "NEW" badges |
| code | 14px | 400 | 1.6 | 0 | Code blocks — JetBrains Mono |
| button | 14px | 500 | 1 | 0 | Standard button labels |
| nav-link | 14px | 500 | 1.4 | 0 | Top-nav menu items |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 32px · 48px · 96px.
- Section padding: 96px (96px)
- Card internal padding: 32px (32px) for feature cards, pricing tier cards, model comparison cards; 24px (24px) for code-window cards and connector tiles.
- Callout / CTA bands: 48px (48px) inside coral callout cards; 64px inside the larger dark CTA band.
- Max content width: ~1200px centered.
- Editorial body: Single 12-column grid; hero often uses 6/6 split (h1 left, illustration right).
- Feature card grids: 3-up at desktop, 2-up at tablet, 1-up at mobile.
- Connector tile grids: 4-up or 6-up at desktop, 2-up at tablet, 1-up at mobile.
- Pricing grid: 3-up at desktop (Free / Pro / Team / Enterprise often), 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Reserved for badge accents and tiny dropdowns |
| sm | 6px | Small inline buttons, dropdown items |
| md | 8px | Standard CTA buttons, text inputs, category tabs |
| lg | 12px | Content cards (feature, pricing, code-window, model-comparison) |
| xl | 16px | Hero illustration container, the larger marquee components |
| pill | 9999px | Badge pills, "NEW" tags |
| full | 9999px | Avatar substitutes, icon buttons |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body sections, top nav, hero bands |
| Soft hairline | 1px `#e6dfd8` border | Inputs, sub-nav, occasionally on cards |
| Cream card | `#efe9de` background — no shadow | Feature cards, content cards |
| Dark surface card | `#181715` background — no shadow | Code editor mockups, model showcase cards |
| Subtle drop shadow | Faint shadow at low alpha | Hover-elevated states (the system uses `0 1px 3px rgba(20,20,19,0.08)` rarely) |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #cc785c | #ffffff | 14px | 8px | 12px 20px |  | Background `#cc785c` (#cc785c), text `#ffffff`… |
| button-primary-active | #a9583e | #ffffff |  | 8px |  |  |  |
| button-primary-disabled | #e6dfd8 | #6c6a64 |  | 8px |  |  | 禁用态 |
| button-secondary | #faf9f5 | #141413 | 14px | 8px | 12px 20px |  | Cream button with hairline outline |
| button-secondary-on-dark | #252320 | #faf9f5 | 14px | 8px | 12px 20px |  | Used over `#181715` cards |
| button-text-link | transparent | #141413 | 14px |  |  |  | Inline text button, no background |
| button-icon-circular | #faf9f5 | #141413 |  | 9999px |  |  | Background `#faf9f5`, hairline border, ink-color icon |
| text-link | transparent | #cc785c | 16px |  |  |  | Inline body links in `#cc785c` (the coral) |
| top-nav | #faf9f5 | #141413 | 14px |  | 64px |  | Cream nav bar pinned to the top of every page |
| hero-band | #faf9f5 | #141413 | 64px |  | 96px |  | Cream-canvas hero with a 6-6 grid: h1 + sub-headline + button row on… |
| hero-illustration-card | #faf9f5 | #141413 |  | 16px |  |  | A larger card holding the hero's right-side artifact — sometimes a… |
| feature-card | #efe9de | #141413 | 18px | 12px | 32px |  | Background `#efe9de` (#efe9de — slightly darker cream)… |
| product-mockup-card-dark | #181715 | #faf9f5 | 18px | 12px | 32px |  | Dark navy card showing actual Claude product chrome (chat interface… |
| code-window-card | #181715 | #faf9f5 | 14px | 12px | 24px |  | A specialized dark card showing a code editor with line numbers… |
| model-comparison-card | #faf9f5 | #141413 | 18px | 12px | 32px |  | Used on the homepage's "Which problem are you up against?" section… |
| pricing-tier-card | #faf9f5 | #141413 | 22px | 12px | 32px |  | Background `#faf9f5` with hairline border, rounded… |
| pricing-tier-card-featured | #181715 | #faf9f5 | 22px | 12px | 32px |  | The featured tier (typically "Pro" or "Team") |
| callout-card-coral | #cc785c | #ffffff | 18px | 12px | 32px |  | A full-bleed coral card carrying a major call-to-action |
| connector-tile | #faf9f5 | #141413 | 16px | 12px | 20px |  | Used on the connectors page's integration grid |
| text-input | #faf9f5 | #141413 | 16px | 8px | 10px 14px |  | Background `#faf9f5`, text `#141413`, type… |
| text-input-focused | #faf9f5 | #141413 |  | 8px |  |  | Border thickens or shifts to `#cc785c` (coral) for emphasis |
| cookie-consent-card | #181715 | #faf9f5 | 14px | 12px | 24px |  | Bottom-right floating dark cookie banner |
| category-tab | transparent | #6c6a64 | 14px | 8px | 8px 14px |  |  |
| category-tab-active | #efe9de | #141413 | 14px | 8px |  |  |  |
| badge-pill | #efe9de | #141413 | 13px | 9999px | 4px 12px |  | Small pill label used for category tags |
| badge-coral | #cc785c | #ffffff | 12px | 9999px | 4px 12px |  | Coral-fill badge for "NEW", "BETA", featured highlights |
| cta-band-coral | #cc785c | #ffffff | 28px | 12px | 64px |  | A pre-footer "Try Claude" CTA card |
| cta-band-dark | #181715 | #faf9f5 | 28px | 12px | 64px |  | Alternative pre-footer band on developer-focused pages |
| footer | #181715 | #a09d96 | 14px |  | 64px |  | Dark navy footer that closes every page |

## 必须

- Anchor every page on the cream canvas
- Use Copernicus serif for every display headline
- Reserve #cc785c (coral) for primary CTAs and full-bleed callout-card-coral…
- Use product-mockup-card-dark and code-window-card to show actual Claude…
- Pair feature-card (cream) with product-mockup-card-dark (navy) in…
- Use the Anthropic spike-mark glyph as the brand wordmark prefix
- Apply 96px (96px) between major bands

## 禁止

- Don't use cool grays or pure white for canvas
- Don't bold serif display weight
- Don't use cool blue or saturated cyan as a brand accent
- Don't put coral everywhere
- Don't use Inter for display headlines
- Don't repeat the same surface mode in two consecutive bands
- Don't add hover state styling beyond what the system already encodes

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hamburger nav; hero h1 64→32px; hero-illustration-card stacks below content; feature grids 1-up; connector tiles 2-up; pricing 1-up; footer 4 cols → 1 |
| Tablet | 768–1024px | Top nav stays horizontal but tightens; feature cards 2-up; connector tiles 3-up; pricing 2-up |
| Desktop | 1024–1440px | Full top-nav with all menu items; 3-up feature cards; 4-up or 6-up connector tiles; 3-up pricing tiers |
| Wide | > 1440px | Same as desktop with more outer breathing room; max content width caps at 1200px |

- Top nav collapses to hamburger at < 768px; menu opens as a full-screen cream sheet.
- Hero band's 6-6 grid collapses to single-column on mobile — h1 + sub-head + buttons first, then the illustration / mockup card below.
- Feature grids reduce columns rather than scaling cards down.
- Pricing tier cards collapse 4 → 2 → 1; featured-tier dark surface stays visually distinct at every breakpoint.
- Code-window cards retain code legibility at every breakpoint by allowing horizontal scroll within the card rather than wrapping code lines.

## 其他参数

- Cormorant Garamond at weight 500 with -0.02em letter-spacing is the closest open-source approximation.
- | 9999px | 9999px / 50% | Avatar substitutes, icon buttons |
- Carries a 3px coral-at-15%-alpha outer ring.
- effective tap area >> 44px.
