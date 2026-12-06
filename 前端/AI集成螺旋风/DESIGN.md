---
version: alpha
name: Composio-design-analysis
description: "AI集成螺旋风：深色界面，画布 #0f0f0f，主色 #0007cd，正文色 #ffffff，标题字体 'abcDiatype', ui-sans-serif, system-ui, sans-serif，卡片圆角 12px。"

colors:
  primary: "#0007cd"
  primary-active: "#0005a3"
  primary-glow: "#1a26ff"
  ink: "#ffffff"
  body: "#a8a8a8"
  body-strong: "#ffffff"
  muted: "#888888"
  muted-soft: "#666666"
  hairline: "#222222"
  hairline-soft: "#1a1a1a"
  hairline-strong: "#333333"
  canvas: "#0f0f0f"
  canvas-deep: "#000000"
  surface-card: "#181818"
  surface-card-elevated: "#222222"
  surface-strong: "#2a2a2a"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  accent-cyan: "#00d4ff"
  accent-violet: "#7b3aed"
  semantic-error: "#ff4d4d"
  semantic-success: "#33d17a"

typography:
  display-mega:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -2.16px
  display-xl:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -1.68px
  display-lg:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 44px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -1.32px
  display-md:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.96px
  display-sm:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: -0.5px
  title-md:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  body-md:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.88px
    textTransform: uppercase
  code:
    fontFamily: "'JetBrains Mono', 'Fira Code', monospace"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  nav-link:
    fontFamily: "'abcDiatype', ui-sans-serif, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  none: 0px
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
  base: 16px
  md: 20px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px

components:
  top-nav-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body-strong}"
    typography: "{typography.nav-link}"
    height: 64px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
    height: 40px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
  button-secondary-dark:
    backgroundColor: "{colors.surface-card-elevated}"
    textColor: "{colors.body-strong}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
    height: 40px
  button-outline:
    backgroundColor: transparent
    textColor: "{colors.body-strong}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 9px 17px
    height: 40px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.button}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body-strong}"
    typography: "{typography.display-mega}"
    padding: 96px
  terminal-mockup-grid:
    backgroundColor: "{colors.canvas-deep}"
    textColor: "{colors.body-strong}"
    typography: "{typography.code}"
    rounded: "{rounded.xl}"
    padding: 32px
  terminal-pane:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    padding: 20px
  feature-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 28px
  toolkit-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body-strong}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.lg}"
    padding: 20px
  toolkit-icon:
    backgroundColor: "{colors.surface-card-elevated}"
    rounded: "{rounded.md}"
    size: 40px
  spotlight-glow-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body-strong}"
    typography: "{typography.display-md}"
    rounded: "{rounded.xl}"
    padding: 48px
  code-block:
    backgroundColor: "{colors.canvas-deep}"
    textColor: "{colors.body}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    padding: 20px
  badge-pill:
    backgroundColor: "{colors.surface-card-elevated}"
    textColor: "{colors.body-strong}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body-strong}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 12px 16px
    height: 44px
  search-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body-strong}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
    height: 40px
  cta-band-spotlight:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body-strong}"
    typography: "{typography.display-lg}"
    padding: 96px
  testimonial-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  footer-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px 48px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
---

# AI集成螺旋风 · Composio-design-analysis

**定位**：Single accent: #0007cd for primary；Single sans family: abcDiatype carries；Dark monolithic canvas: #0f0f0f

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0007cd | Primary CTAs, wordmark, spotlight glow center |
| primary-active | #0005a3 | Press state |
| primary-glow | #1a26ff | Brighter blue used inside radial atmospheric glows |
| ink | #ffffff | Display headlines |
| body | #a8a8a8 | Default running-text |
| body-strong | #ffffff | Same as ink |
| muted | #888888 | Sub-titles, breadcrumbs |
| muted-soft | #666666 | Disabled text |
| hairline | #222222 | Default 1px divider |
| hairline-soft | #1a1a1a | Lighter divider |
| hairline-strong | #333333 | Stronger panel outline |
| canvas | #0f0f0f | Page floor |
| canvas-deep | #000000 | Pure black for terminal mockup grids and code blocks |
| surface-card | #181818 | Default content card |
| surface-card-elevated | #222222 | Terminal panes, secondary buttons |
| surface-strong | #2a2a2a | Dropdown menus |
| on-primary | #ffffff | White text on blue CTAs |
| on-dark | #ffffff | dark 上的文字 |
| accent-cyan | #00d4ff | Sparingly on data-flow visualizations |
| accent-violet | #7b3aed | Inside specific product illustrations only |
| semantic-error | #ff4d4d | Validation errors |
| semantic-success | #33d17a | "Online", "active" indicators |

## 字体

字体族：'abcDiatype', ui-sans-serif, system-ui, sans-serif、'JetBrains Mono', 'Fira Code', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-mega | 72px | 500 | 1.05 | -2.16px | Homepage hero h1 |
| display-xl | 56px | 500 | 1.05 | -1.68px | Subsidiary heroes |
| display-lg | 44px | 500 | 1.1 | -1.32px | Section heads |
| display-md | 32px | 500 | 1.15 | -0.96px | Sub-section heads |
| display-sm | 24px | 500 | 1.25 | -0.5px | Card group titles |
| title-md | 18px | 600 | 1.4 | 0 | Component titles |
| title-sm | 16px | 600 | 1.4 | 0 | Toolkit card titles |
| body-md | 16px | 400 | 1.5 | 0 | Default body |
| body-sm | 14px | 400 | 1.5 | 0 | Footer body |
| caption | 13px | 400 | 1.4 | 0 | Photo captions |
| caption-uppercase | 11px | 600 | 1.4 | 0.88px | Section labels, badge pills |
| code | 13px | 400 | 1.5 | 0 | Code blocks — JetBrains Mono |
| button | 14px | 500 | 1.0 | 0 | CTA pill labels |
| nav-link | 14px | 500 | 1.4 | 0 | Top-nav menu |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 20px · 24px · 32px · 48px · 96px.
- Section padding: 96px (96px) for major bands.
- Max content width: ~1200px.
- Editorial body: 12-column grid.
- Terminal mockup grid: 2×2 equal-size panes.
- Toolkit grid: 4-up at desktop, 2-up tablet, 1-up mobile.
- Footer: 5-column at desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Reserved |
| xs | 4px | Inline tags |
| sm | 6px | Compact rows |
| md | 8px | CTA buttons, form inputs |
| lg | 12px | Toolkit cards, code blocks, terminal panes |
| xl | 16px | Feature cards, terminal mockup grids |
| pill | 9999px | Section-label badges |
| full | 9999px | Avatar plates (rare) |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat (canvas) | `#0f0f0f` (#0f0f0f) | Body bands, footer |
| Recessed | `#000000` (#000000) | Terminal mockup grid background, code blocks |
| Card | `#181818` (#181818) | Default content cards |
| Card elevated | `#222222` (#222222) | Terminal panes, secondary buttons |
| Atmospheric glow | Radial gradient using `#1a26ff` | Hero spotlight backdrop |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| top-nav-dark | #0f0f0f | #ffffff | 14px |  | 64px |  | Background `#0f0f0f`, text `#ffffff`, height 64px |
| button-primary | #0007cd | #ffffff | 14px | 8px | 10px 18px |  | The signature Composio Blue CTA |
| button-primary-active | #0005a3 | #ffffff |  | 8px |  |  | Background `#0005a3` |
| button-secondary-dark | #222222 | #ffffff | 14px | 8px | 10px 18px |  | Background `#222222`, text… |
| button-outline | transparent | #ffffff | 14px | 8px | 9px 17px |  | Transparent with 1px hairline-strong border |
| button-tertiary-text | transparent | #a8a8a8 | 14px |  |  |  | Inline text link |
| hero-band | #0f0f0f | #ffffff | 72px |  | 96px |  | Background `#0f0f0f`, full-width display headline in… |
| terminal-mockup-grid | #000000 | #ffffff | 13px | 16px | 32px |  | The brand's strongest visual signature |
| terminal-pane | #181818 | #a8a8a8 | 13px | 12px | 20px |  | Individual code/output panel inside the mockup grid |
| feature-card | #181818 | #a8a8a8 | 18px | 16px | 28px |  | Background `#181818`, text `#a8a8a8`, type… |
| toolkit-card | #181818 | #ffffff | 16px | 12px | 20px |  | 4-up toolkit grid (Slack, GitHub, Stripe, Notion, Linear, etc.) |
| toolkit-icon | #222222 |  |  | 8px |  |  | Background `#222222`, rounded `8px`… |
| spotlight-glow-card | #181818 | #ffffff | 32px | 16px | 48px |  | Large feature card with centered display headline and a radial blue… |
| code-block | #000000 | #a8a8a8 | 13px | 12px | 20px |  | Background `#000000`, text `#a8a8a8` in… |
| badge-pill | #222222 | #ffffff | 11px | 9999px | 4px 10px |  | Background `#222222`, text… |
| text-input | #181818 | #ffffff | 16px | 8px | 12px 16px |  | Background `#181818`, text `#ffffff`… |
| search-input | #181818 | #ffffff | 16px | 8px | 10px 16px |  | Same surface and radius, smaller padding, 40px height |
| cta-band-spotlight | #0f0f0f | #ffffff | 44px |  | 96px |  | Background `#0f0f0f` with centered radial spotlight glow |
| testimonial-card | #181818 | #a8a8a8 | 16px | 12px | 24px |  | Background `#181818`, text `#a8a8a8`, rounded… |
| footer-dark | #0f0f0f | #a8a8a8 | 14px |  | 64px 48px |  | Background `#0f0f0f`, text `#a8a8a8` |
| footer-link | transparent | #a8a8a8 | 14px |  |  |  | Background transparent, text `#a8a8a8`, type… |

## 必须

- Reserve #0007cd for primary CTAs, wordmark, and spotlight glows
- Use 8px (8px) for every CTA
- Use brightness-step ladder for elevation; avoid drop shadows
- Pair every hero with a centered radial blue spotlight glow
- Render code, CLI commands in JetBrains Mono via 13px
- Use the 2×2 terminal-mockup grid as the homepage hero anchor

## 禁止

- Don't introduce a secondary brand color
- Don't use full pills on CTAs
- Don't drop display weight to 400
- Don't add drop shadow tiers
- Don't use canvas-deep (#000000) outside terminal/code surfaces
- Don't extract a CTA color from a third-party widget (cookie consent, OneTrust)

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | Hero h1 72→36px; terminal mockup grid collapses to single pane; toolkit grid 1-up; nav hamburger. |
| Tablet | 640–1024px | Hero h1 56px; terminal mockup grid stays 2×2; toolkit grid 2-up. |
| Desktop | 1024–1280px | Full hero h1 72px; full 2×2 terminal mockup; toolkit grid 4-up. |
| Wide | > 1280px | Content caps at 1200px. |

- Top nav switches to hamburger below 768px.
- Terminal mockup 2×2 grid collapses to a single pane on mobile.
- Toolkit grid: 4-up → 2-up → 1-up.
- Hero spotlight glow stays at every breakpoint.

## 其他参数

- Open-source substitute: Inter at weight 500 with letter-spacing -1.5%.
