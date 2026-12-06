---
version: alpha
name: ClickHouse-design-analysis
description: "高性能暗黑风：深色界面，画布 #0a0a0a，主色 #faff69，正文色 #ffffff，标题字体 Inter, sans-serif，卡片圆角 12px。"

colors:
  primary: "#faff69"
  primary-active: "#e6eb52"
  primary-disabled: "#3a3a1f"
  ink: "#ffffff"
  body: "#cccccc"
  body-strong: "#e6e6e6"
  muted: "#888888"
  muted-soft: "#5a5a5a"
  hairline: "#2a2a2a"
  hairline-strong: "#3a3a3a"
  canvas: "#0a0a0a"
  surface-soft: "#121212"
  surface-card: "#1a1a1a"
  surface-elevated: "#242424"
  surface-yellow-band: "#faff69"
  on-primary: "#0a0a0a"
  on-dark: "#ffffff"
  on-yellow: "#0a0a0a"
  accent-emerald: "#22c55e"
  accent-rose: "#ef4444"
  accent-blue: "#3b82f6"
  success: "#22c55e"
  warning: "#f59e0b"
  error: "#ef4444"

typography:
  display-xl:
    fontFamily: "Inter, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -2.5px
  display-lg:
    fontFamily: "Inter, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -2px
  display-md:
    fontFamily: "Inter, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -1.5px
  display-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -1px
  title-lg:
    fontFamily: "Inter, sans-serif"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.3px
  title-md:
    fontFamily: "Inter, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  stat-display:
    fontFamily: "Inter, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -1.5px
  body-md:
    fontFamily: "Inter, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  caption:
    fontFamily: "Inter, sans-serif"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "Inter, sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 1.5px
  code:
    fontFamily: "JetBrains Mono, ui-monospace, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  button:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0
  nav-link:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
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
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 40px
  button-text-link:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
  button-icon-circular:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    size: 36px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: 64px
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    padding: 96px
  hero-stat-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.stat-display}"
  feature-card-yellow:
    backgroundColor: "{colors.surface-yellow-band}"
    textColor: "{colors.on-yellow}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  feature-card-dark:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  code-window-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    padding: 24px
  product-mockup-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-tier-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-card-featured:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  stat-callout:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.stat-display}"
  cta-band-yellow:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.lg}"
    padding: 64px
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 14px
    height: 40px
  text-input-focused:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.md}"
  category-tab:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.md}"
    padding: 8px 14px
  category-tab-active:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.md}"
  badge-pill:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  badge-yellow:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  events-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  customer-logo-strip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.body-md}"
    padding: 32px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.body-sm}"
    padding: 64px
---

# 高性能暗黑风 · ClickHouse-design-analysis

**定位**：Near-pure black canvas with white type. The；Electric yellow primary . Used on primary；Inter at weight 700 for display, weight 600

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #faff69 | signature brand color |
| primary-active | #e6eb52 | Press / hover-darker variant |
| primary-disabled | #3a3a1f | Desaturated dark-yellow on dark canvas |
| ink | #ffffff |  |
| body | #cccccc | Default running-text color |
| body-strong | #e6e6e6 | Emphasized paragraphs |
| muted | #888888 | Footer links, captions, breadcrumbs |
| muted-soft | #5a5a5a | Tertiary text |
| hairline | #2a2a2a | 1px borders on cards |
| hairline-strong | #3a3a3a | Heavier divider on input underlines and emphasis |
| canvas | #0a0a0a | default page floor |
| surface-soft | #121212 | Section dividers, very-soft band tints |
| surface-card | #1a1a1a | Feature cards, code windows, product mockups, pricing tier cards |
| surface-elevated | #242424 | Nested cards inside larger dark cards |
| surface-yellow-band | #faff69 | yellow CTA card / band fill |
| on-primary | #0a0a0a | Black text on yellow CTAs and yellow CTA bands |
| on-dark | #ffffff | All headline and primary text |
| on-yellow | #0a0a0a | yellow 上的文字 |
| accent-emerald | #22c55e | Success states, "active" status indicators in product UI |
| accent-rose | #ef4444 | Error states, "down" indicators |
| accent-blue | #3b82f6 | Info states, code-syntax highlighting |
| success | #22c55e |  |
| warning | #f59e0b |  |
| error | #ef4444 |  |

## 字体

字体族：Inter, sans-serif、JetBrains Mono, ui-monospace, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 72px | 700 | 1.05 | -2.5px | Homepage h1 ("The leading database for AI") |
| display-lg | 56px | 700 | 1.1 | -2px | Section heads |
| display-md | 40px | 700 | 1.15 | -1.5px | Sub-section heads, CTA-band heads |
| display-sm | 32px | 700 | 1.2 | -1px | Card titles, pricing tier prices |
| title-lg | 24px | 700 | 1.3 | -0.3px | Pricing plan names, larger feature titles |
| title-md | 18px | 600 | 1.4 | 0 | Card titles, intro paragraphs |
| title-sm | 16px | 600 | 1.4 | 0 | Small card titles, list labels |
| stat-display | 56px | 700 | 1.0 | -1.5px | Stat callouts ("779+", "47k+") — ALWAYS yellow |
| body-md | 16px | 400 | 1.55 | 0 | Default running-text |
| body-sm | 14px | 400 | 1.55 | 0 | Footer body, fine-print |
| caption | 13px | 500 | 1.4 | 0 | Badge labels, captions |
| caption-uppercase | 12px | 600 | 1.4 | 1.5px | Section labels, "NEW" badges |
| code | 14px | 400 | 1.55 | 0 | Code blocks — JetBrains Mono |
| button | 14px | 600 | 1 | 0 | Standard button labels |
| nav-link | 14px | 500 | 1.4 | 0 | Top-nav menu items |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 32px · 48px · 96px.
- Section padding: 96px (96px) between major bands.
- Card internal padding: 32px (32px) for feature cards, pricing tiers; 24px (24px) for code-window cards and event cards.
- Max content width: ~1280px centered.
- Editorial body: Single 12-column grid; hero often uses 7/5 split (h1 left, code mockup right).
- Feature card grids: 3-up at desktop, 2-up at tablet, 1-up at mobile.
- Pricing grid: 3-4 up at desktop, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Reserved for badge accents |
| sm | 6px | Small inline buttons |
| md | 8px | Standard CTA buttons, text inputs |
| lg | 12px | Content cards, code-window cards, pricing tiers |
| pill | 9999px | Badge pills |
| full | 9999px | Avatars, icon buttons |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body sections, top nav, hero |
| Soft hairline | 1px `#2a2a2a` border | Code-window cards, content cards |
| Surface card | `#1a1a1a` background — no shadow | Feature cards, pricing tiers, event cards |
| Yellow band | `#faff69` background — no shadow | Full-bleed yellow CTA cards / bands |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #faff69 | #0a0a0a | 14px | 8px | 12px 20px |  | Background `#faff69` (#faff69), text `#0a0a0a`… |
| button-primary-active | #e6eb52 | #0a0a0a |  | 8px |  |  |  |
| button-primary-disabled | #3a3a1f | #888888 |  | 8px |  |  | 禁用态 |
| button-secondary | #1a1a1a | #ffffff | 14px | 8px | 12px 20px |  | Background `#1a1a1a`, text `#ffffff`, same… |
| button-text-link | transparent | #ffffff | 14px |  |  |  | Inline text button, no background |
| button-icon-circular | #1a1a1a | #ffffff |  | 9999px |  |  | 36 × 36 circular icon button on dark |
| text-link | transparent | #faff69 | 16px |  |  |  | Inline body links in `#faff69` (yellow on dark) |
| top-nav | #0a0a0a | #ffffff | 14px |  | 64px |  | 64px tall, `#0a0a0a` background |
| hero-band | #0a0a0a | #ffffff | 72px |  | 96px |  | Black-canvas hero with 7-5 grid: h1 + sub-headline + button row on… |
| hero-stat-card | #0a0a0a | #faff69 | 56px |  |  |  | Yellow stat-display numbers ("779+", "47k+") inline on the canvas |
| feature-card-yellow | #faff69 | #0a0a0a | 18px | 12px | 32px |  | Full-bleed yellow card ("Built for every modern data challenge") |
| feature-card-dark | #1a1a1a | #ffffff | 18px | 12px | 32px |  | Background `#1a1a1a`, text `#ffffff`, rounded… |
| code-window-card | #1a1a1a | #ffffff | 14px | 12px | 24px |  | Dark card showing a SQL code block |
| product-mockup-card | #1a1a1a | #ffffff | 18px | 12px | 24px |  | Card showing actual ClickHouse product UI (query editor, dashboard… |
| pricing-tier-card | #1a1a1a | #ffffff | 24px | 12px | 32px |  | Background `#1a1a1a`, rounded `12px`, padding… |
| pricing-tier-card-featured | #faff69 | #0a0a0a | 24px | 12px | 32px |  | The featured tier flips to `#faff69` (yellow) |
| stat-callout | transparent | #faff69 | 56px |  |  |  | Inline yellow stat numbers ("779+", "2.8k+", "47k+") |
| cta-band-yellow | #faff69 | #0a0a0a | 40px | 12px | 64px |  | A pre-footer "Deploy your way" CTA band |
| text-input | #1a1a1a | #ffffff | 16px | 8px | 10px 14px |  | Background `#1a1a1a`, text `#ffffff`, rounded… |
| text-input-focused | #1a1a1a | #ffffff |  | 8px |  |  | Border thickens to `#faff69` (yellow) for emphasis |
| category-tab | transparent | #888888 | 14px | 8px | 8px 14px |  |  |
| category-tab-active | #1a1a1a | #ffffff | 14px | 8px |  |  |  |
| badge-pill | #1a1a1a | #ffffff | 13px | 9999px | 4px 12px |  | Background `#1a1a1a`, text `#ffffff`, type… |
| badge-yellow | #faff69 | #0a0a0a | 12px | 9999px | 4px 12px |  | Yellow pill for "NEW", "GET STARTED" emphasis |
| events-card | #1a1a1a | #ffffff | 18px | 12px | 24px |  | Dark card with event title, date in `12px`… |
| customer-logo-strip | #0a0a0a | #888888 | 16px |  | 32px |  | Horizontal monochrome customer-logo strip |
| footer | #0a0a0a | #888888 | 14px |  | 64px |  | Black footer that closes every page |

## 必须

- Anchor every page on the black canvas
- Reserve #faff69 (yellow) for primary CTAs, stat-callout numbers, and full-bleed yellow CTA…
- Use Inter at weight 700 for every display headline, with -1 to -2.5px letter-spacing
- Show actual SQL code blocks inside code-window-card
- Use stat-callout numbers to establish credibility (community size, contributors…
- Anchor every band with 96px (96px) vertical rhythm

## 禁止

- Don't introduce a second brand color
- Don't bold display weight beyond 700 or use weight 500 for headlines
- Don't use yellow for body text or large surface fills outside of intentional yellow cards
- Don't use rounded buttons / pills outside of small badges
- Don't repeat the same surface mode in two consecutive bands
- Don't replace SQL code mockups with abstract illustrations
- Don't add hover state styling beyond what the system already encodes

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hamburger nav; hero h1 72→36px; code-window-card stacks below; feature grids 1-up; pricing 1-up |
| Tablet | 768–1024px | Top nav tightens; feature cards 2-up; pricing 2-up |
| Desktop | 1024–1440px | Full top-nav; 3-up feature cards; 3-4 up pricing tiers |
| Wide | > 1440px | Same as desktop with more breathing room; max content 1280px |

- Top nav collapses to hamburger at < 768px.
- Hero 7-5 grid → single-column on mobile.
- Feature card grids reduce columns rather than scaling.
- Code-window cards retain font-size; horizontal scroll inside the card on mobile.
- Pricing tier cards collapse 4 → 2 → 1; featured tier yellow stays distinct.

## 其他参数

- | 9999px | 9999px / 50% | Avatars, icon buttons |
