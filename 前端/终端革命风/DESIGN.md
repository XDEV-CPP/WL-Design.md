---
version: alpha
name: Warp-Inspired-design-analysis
description: "终端革命风：深色界面，画布 #2b2622，主色 #f7f5f0，正文色 #f7f5f0，标题字体 Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif，卡片圆角 6px。"

colors:
  primary: "#f7f5f0"
  on-primary: "#2b2622"
  ink: "#f7f5f0"
  body: "#c9c0ad"
  body-strong: "#dad2c1"
  mute: "#aea69c"
  canvas: "#2b2622"
  canvas-soft: "#383330"
  hairline: "#3f3a36"

typography:
  display-xl:
    fontFamily: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif
    fontSize: 64px
    fontWeight: 400
    lineHeight: 70.4px
    letterSpacing: -1.6px
  display-lg:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 48px
    fontWeight: 400
    lineHeight: 52.8px
    letterSpacing: -1.2px
  display-md:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 32px
    fontWeight: 500
    lineHeight: 40px
    letterSpacing: -0.8px
  display-sm:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 24px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: -0.4px
  display-serif:
    fontFamily: Instrument Serif, Georgia, "Times New Roman", serif
    fontSize: 48px
    fontWeight: 400
    lineHeight: 52px
    letterSpacing: -0.5px
  body-lg:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
  body-md:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-md-strong:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
  body-sm:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-sm-strong:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
  caption:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  code:
    fontFamily: DM Mono, ui-monospace, SFMono-Regular, Menlo, monospace
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
  code-md:
    fontFamily: DM Mono, ui-monospace, SFMono-Regular, Menlo, monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  button-md:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px

rounded:
  none: 0px
  xxs: 1px
  xs: 2px
  sm: 3px
  md: 4px
  lg: 6px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 10px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
  4xl: 64px
  5xl: 96px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    padding: "{spacing.md} {spacing.xl}"
  nav-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.md}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.lg}"
  button-secondary-ghost:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.lg}"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  text-input:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  card-content:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  card-mockup:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  download-tile:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md-strong}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  press-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    padding: "{spacing.lg} 0"
  job-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md-strong}"
    padding: "{spacing.lg} 0"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: "{spacing.5xl} {spacing.xl}"
  content-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    padding: "{spacing.5xl} {spacing.xl}"
  partner-logo-tile:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  testimonial-card:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.2xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body-sm}"
---

# 终端革命风 · Warp-Inspired-design-analysis

**定位**：A single primary "color"；Warm dark canvas is the only page surface.；Extremely tight button radii

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #f7f5f0 | brand's "primary" is a warm off-white |
| on-primary | #2b2622 | primary 上的文字 |
| ink | #f7f5f0 | Default text on canvas |
| body | #c9c0ad | captions, supporting copy, press-coverage rows |
| body-strong | #dad2c1 | Mid-emphasis body text |
| mute | #aea69c | Lowest-priority text |
| canvas | #2b2622 | warm dark page background |
| canvas-soft | #383330 | lighter warm-dark fill used for cards, mockup chrome, and… |
| hairline | #3f3a36 | 1 px solid divider on dark surfaces |

## 字体

字体族：Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif、Inter, system-ui, -apple-system, sans-serif、Instrument Serif, Georgia, "Times New Roman", serif、DM Mono, ui-monospace, SFMono-Regular, Menlo, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 64px | 400 | 70.4px | -1.6px | Hero headline ("Warp is the agentic development environment"). |
| display-lg | 48px | 400 | 52.8px | -1.2px | Section headlines. |
| display-md | 32px | 500 | 40px | -0.8px | Sub-section displays. |
| display-sm | 24px | 500 | 32px | -0.4px | Card titles and lead emphasis. |
| display-serif | 48px | 400 | 52px | -0.5px | Instrument Serif italic editorial moments. |
| body-lg | 18px | 400 | 28px |  | Lead paragraphs. |
| body-md | 16px | 400 | 24px |  | Default body. |
| body-md-strong | 16px | 500 | 24px |  | Bold inline body. |
| body-sm | 14px | 400 | 20px |  | Secondary body. |
| body-sm-strong | 14px | 500 | 20px |  | Nav link / button labels. |
| caption | 12px | 400 | 16px |  | Captions, fine print. |
| code | 13px | 400 | 18px |  | Terminal mockup body. |
| code-md | 14px | 400 | 20px |  | Inline command snippets. |
| button-md | 14px | 500 | 20px |  | Button labels. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 10px / 16px / 24px / 32px / 48px / 64px / 96px

- Base unit: 4 px (with occasional 10 px and 6 px values for button padding).
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 10px 10 px · 16px 16 px · 24px 24 px · 32px 32 px · 48px 48 px · 64px 64 px · 96px 96 px.
- Section padding: hero / content bands use 96px 96 px on desktop.
- Card interior: cards sit at 24px 24 px.
- Marketing content centres at roughly 1200 px width.
- Hero: 2-column at desktop (split between two terminal screenshots), stacks at mobile.
- Partner logos: 5-up wrapping flex row.
- Download tiles: 3-up at desktop (Mac / Linux / Windows), 1-up at mobile.
- Terminal mockups: rendered as dark cards with the actual terminal UI inside (warm canvas + colored syntax). Aspect ratio ~3:2.
- Testimonial portraits: 1:1 square crop inside 4px card chrome.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed bands. |
| xxs | 1px | Tightest in-text indicator. |
| xs | 2px | Inline very-small chips. |
| sm | 3px | Default button radius — extremely tight. |
| md | 4px | Card chrome (the brand's --radius base). |
| lg | 6px | Slightly larger cards. |
| pill | 9999px | Icon containers, status pills. |
| full | 9999px |  |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Default for hero band. |
| Level 1 — Hairline | 1 px solid `#3f3a36` border on `#383330`. | Default card chrome. |
| Level 2 — Inset Card | Canvas-soft fill against canvas background with 1 px hairline. | Mockup cards, download tiles, testimonial cards. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #2b2622 | #f7f5f0 | 14px |  | 10px 24px |  | the sticky top nav |
| nav-link | #2b2622 | #f7f5f0 | 14px | 3px | 4px 10px |  | link items in nav |
| button-primary | #f7f5f0 | #2b2622 | 14px | 3px | 8px 16px |  | the off-white CTA on dark canvas |
| button-secondary-ghost | #2b2622 | #f7f5f0 | 14px | 3px | 8px 16px | 无边框 | the ghost-style secondary used for nav and tertiary actions |
| button-icon-circular | #2b2622 | #f7f5f0 |  | 9999px | 4px |  | the circular icon container |
| text-input | #383330 | #f7f5f0 | 14px | 3px | 8px 10px |  | the dark-canvas text input |
| card-content | #383330 | #f7f5f0 | 16px | 4px | 24px |  | the default content card on canvas-soft |
| card-mockup | #383330 | #f7f5f0 | 13px | 4px | 16px |  | the terminal-screenshot mockup card |
| download-tile | #383330 | #f7f5f0 | 16px | 4px | 24px |  | the Mac / Linux / Windows download tile |
| press-row | #2b2622 | #c9c0ad | 16px |  | 16px 0 |  | the press-coverage list item |
| job-row | #2b2622 | #f7f5f0 | 16px |  | 16px 0 |  | the "Join our team" list item (single row per open role) |
| hero-band | #2b2622 | #f7f5f0 | 64px |  | 96px 24px |  | the dark hero band hosting the 64-px Inter headline |
| content-band | #2b2622 | #f7f5f0 | 32px |  | 96px 24px |  | the standard content band |
| partner-logo-tile | #383330 | #f7f5f0 | 16px | 4px | 16px |  | the canvas-soft tile hosting a partner logo |
| testimonial-card | #383330 | #f7f5f0 | 16px | 4px | 24px |  | the single quote-style card with a portrait |
| footer | #2b2622 | #c9c0ad | 14px |  | 48px 24px |  | the footer band |
| ex-pricing-tier | #383330 | #f7f5f0 |  | 6px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #f7f5f0 | #2b2622 |  | 6px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #383330 |  |  | 6px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #2b2622 |  |  | 6px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #2b2622 |  |  | 3px | 8px 10px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #383330 |  |  | 6px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #2b2622 |  |  | 6px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #383330 |  |  | 6px | 32px |  | Empty-state illustration frame |
| ex-toast | #2b2622 |  | 14px | 4px | 8px 10px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #f7f5f0 off-white for primary CTA pills and default text
- Use tight 3px 3 px or 4px 4 px button radii
- Set hero headlines in Inter weight 400 with -1.6 px tracking
- Pair Inter (sentence-case) with DM Mono (code blocks, terminal mockups)
- Keep the warm-dark canvas tone

## 禁止

- Don't introduce a chromatic brand accent
- Don't render the hero headline in heavy weight (700+)
- Don't use generous pill CTAs
- Don't replace the warm dark canvas with neutral gray or pure black
- Don't drop a soft drop-shadow on cards

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hero stacks; 1-up grids; nav hamburger. |
| Tablet | 768–1023px | 2-up grids. |
| Desktop | ≥ 1024px | Full hero split; 3-up download tiles. |

## 其他参数

- Resolved from oklch(22.0% 0.004 84.6).
- Resolved from oklch(71.5% 0.008 84.6).
- Buttons render at ~36 px tall (8 px vertical padding + 20 px line-height). Mobile inflates touch area through
