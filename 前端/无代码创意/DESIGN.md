---
version: alpha
name: Webflow-Inspired-design-analysis
description: "无代码创意：浅色界面，画布 #ffffff，主色 #080808，正文色 #080808，标题字体 WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif，卡片圆角 8px。"

colors:
  primary: "#080808"
  on-primary: "#ffffff"
  ink: "#080808"
  ink-strong: "#222222"
  body: "#363636"
  body-mid: "#5a5a5a"
  mute: "#898989"
  mute-soft: "#ababab"
  hairline: "#d8d8d8"
  canvas: "#ffffff"
  accent-purple: "#7a3dff"
  accent-pink: "#ed52cb"
  accent-blue: "#3b89ff"
  accent-blue-deep: "#006acc"
  accent-blue-info: "#146ef5"
  accent-orange: "#ff6b00"
  accent-green: "#00d722"
  accent-yellow: "#ffae13"
  accent-red: "#ee1d36"

typography:
  display-xxl:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif
    fontSize: 80px
    fontWeight: 600
    lineHeight: 83.2px
    letterSpacing: -0.8px
  display-xl:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 56px
    fontWeight: 600
    lineHeight: 58.24px
  display-lg:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 44.8px
    fontWeight: 600
    lineHeight: 46.6px
  display-md:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 32px
    fontWeight: 500
    lineHeight: 41.6px
  display-sm:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 24px
    fontWeight: 500
    lineHeight: 31.2px
  display-xs:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 20px
    fontWeight: 500
    lineHeight: 28px
  eyebrow-uppercase:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 15px
    fontWeight: 500
    lineHeight: 19.5px
    letterSpacing: 1.5px
  eyebrow-uppercase-sm:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 12px
    fontWeight: 500
    lineHeight: 12px
    letterSpacing: 0.6px
  body-lg:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 28.8px
    fontWeight: 400
    lineHeight: 46.08px
    letterSpacing: -0.288px
  body-md:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 25.6px
    letterSpacing: -0.16px
  body-md-strong:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 25.6px
    letterSpacing: -0.16px
  body-sm:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22.4px
  body-sm-strong:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 22.4px
  caption:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 12.8px
    fontWeight: 550
    lineHeight: 15.36px
  caption-mono:
    fontFamily: WFVisualSans-Mono, Inconsolata, ui-monospace, SFMono-Regular, Menlo, monospace
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
  button-md:
    fontFamily: WF Visual Sans Variable, Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 25.6px
    letterSpacing: -0.16px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 8px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    padding: "{spacing.lg} {spacing.3xl}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.xl}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.xl}"
  button-text-arrow:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    padding: "{spacing.xl} 0"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  badge-info:
    backgroundColor: "{colors.accent-blue-info}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  badge-info-soft:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.accent-blue-info}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  card-feature-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  card-pricing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  hero-band-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.3xl} {spacing.3xl}"
  content-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.3xl} {spacing.3xl}"
  category-card-purple:
    backgroundColor: "{colors.accent-purple}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  category-card-blue:
    backgroundColor: "{colors.accent-blue}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  category-card-orange:
    backgroundColor: "{colors.accent-orange}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  category-card-green:
    backgroundColor: "{colors.accent-green}"
    textColor: "{colors.primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  category-card-pink:
    backgroundColor: "{colors.accent-pink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body-mid}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.3xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 无代码创意 · Webflow-Inspired-design-analysis

**定位**：A two-colour conversion hierarchy；The brand's signature is its five-stop；Hero typography at 80 px weight 600 with

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #080808 | brand's primary conversion colour |
| on-primary | #ffffff | primary 上的文字 |
| ink | #080808 | Default text and headings |
| ink-strong | #222222 | Near-black emphasis |
| body | #363636 | Default body paragraph color |
| body-mid | #5a5a5a | footer lines, captions |
| mute | #898989 | Lower-priority text |
| mute-soft | #ababab | placeholder text, fine print |
| hairline | #d8d8d8 | input borders, card chrome, divider lines |
| canvas | #ffffff | default page background |
| accent-purple | #7a3dff | One of the five chromatic category accents |
| accent-pink | #ed52cb | Magenta accent |
| accent-blue | #3b89ff | used for SEO / analytics product surfaces |
| accent-blue-deep | #006acc | deeper blue used for emphasis links |
| accent-blue-info | #146ef5 | badge-info blue |
| accent-orange | #ff6b00 | Used for hosting / infrastructure product surfaces |
| accent-green | #00d722 | Used for ecommerce / status-success surfaces |
| accent-yellow | #ffae13 | Used for warning / collaboration product surfaces |
| accent-red | #ee1d36 | Used for error / destructive states |

## 字体

字体族：WF Visual Sans Variable, Inter, system-ui, -apple-system, sans-serif、WF Visual Sans Variable, Inter, system-ui, sans-serif、WFVisualSans-Mono, Inconsolata, ui-monospace, SFMono-Regular, Menlo, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 80px | 600 | 83.2px | -0.8px | Hero headline. |
| display-xl | 56px | 600 | 58.24px |  | Sub-hero displays. |
| display-lg | 44.8px | 600 | 46.6px |  | Section headlines. |
| display-md | 32px | 500 | 41.6px |  | Card-cluster headlines. |
| display-sm | 24px | 500 | 31.2px |  | Sub-section displays. |
| display-xs | 20px | 500 | 28px |  | Inline display micro-headings. |
| eyebrow-uppercase | 15px | 500 | 19.5px | 1.5px | UPPERCASE eyebrow tags above sections. |
| eyebrow-uppercase-sm | 12px | 500 | 12px | 0.6px | Small uppercase metadata. |
| body-lg | 28.8px | 400 | 46.08px | -0.288px | Lead paragraphs. |
| body-md | 16px | 400 | 25.6px | -0.16px | Default body. |
| body-md-strong | 16px | 500 | 25.6px | -0.16px | Bolded inline body. |
| body-sm | 14px | 400 | 22.4px |  | Secondary body. |
| body-sm-strong | 14px | 500 | 22.4px |  | Bold caption / nav-link. |
| caption | 12.8px | 550 | 15.36px |  | Badge labels (the brand's signature 550 weight). |
| caption-mono | 12px | 400 | 18px |  | Mono code captions. |
| button-md | 16px | 500 | 25.6px | -0.16px | Button labels. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 20px / 24px / 32px

- Base unit: 4 px (with frequent 0.4 / 0.8 sub-multiples for fine padding).
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 20px 20 px · 24px 24 px · 32px 32 px.
- Section padding: hero / content bands use 32px 32 px gutters with generous vertical spacing.
- Card interior padding: feature and pricing cards sit at 32px 32 px.
- Marketing container is wide (effectively edge-to-edge with 32px gutters).
- Category card grid: 2 / 3-up at desktop with mixed sizing (some larger feature cards span 2 columns).
- Pricing tier grid: 3-up at desktop, 1-up at mobile.
- Category card grid: 2 / 3 / 4-up at desktop, drops to 1-up at mobile.
- Pricing tier: 3 / 4-up at desktop, 1-up at mobile.
- Product screenshots: 16:9 inside 8px card chrome.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed bands. |
| xs | 2px | Tight inline pills. |
| sm | 4px | The brand's canonical button + badge + small-element radius. |
| md | 8px | Card chrome and feature / category cards. |
| full | 9999px | Circular icon containers only. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Default bands. |
| Level 1 — Hairline | 1 px solid `#d8d8d8` border on `#ffffff`. | Default card chrome and input borders. |
| Level 2 — Layered Drop | Multi-stop layered shadow with subtle warm offsets — `0 84px 24px rgba(0,0,0,0), 0 54px 22px rgba(0,0,0,0.01), 0 30px 18px rgba(0,0,0,0.04), 0 13px rgba(0,0,0,0.08), 0 3px 7px rgba(0,0,0,0.09)`. | Featured cards needing visible lift. |
| Level 3 — Layered Drop Strong | Deeper version of Level 2 with `0.12` final offset opacity. | Pricing / modal-level emphasis. |
| Level 4 — Heavy Modal | Extremely heavy multi-stop — `0 24px rgba(0,0,0,0.26), 0 6px 13px rgba(0,0,0,0.29)` final stops. | Modal / dialog surfaces. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #080808 | 14px |  | 16px 32px |  | the sticky top nav |
| nav-link |  | #080808 | 14px |  |  |  | link items inside `nav-bar` |
| button-primary | #080808 | #ffffff | 16px | 4px | 12px 20px |  | the canonical near-black CTA |
| button-secondary | #ffffff | #080808 | 16px | 4px | 12px 20px |  | the white outline CTA |
| button-text-arrow | #ffffff | #080808 | 16px |  | 20px 0 | 无边框 | the underlined text-link CTA with arrow used in long-form sections |
| button-icon-circular | #ffffff | #080808 |  | 9999px | 8px |  | the circular icon button for carousel controls |
| text-input | #ffffff | #080808 | 16px | 4px | 12px 16px |  | the canonical text input |
| badge-info | #146ef5 | #ffffff | 12.8px | 4px | 4px 8px |  |  |
| badge-info-soft | #ffffff | #146ef5 | 12.8px | 4px | 4px 8px |  |  |
| card-feature | #ffffff | #080808 | 16px | 8px | 32px |  | the canonical feature card on canvas |
| card-feature-dark | #080808 | #ffffff | 16px | 8px | 32px |  | the polarity-flipped feature card on near-black |
| card-pricing | #ffffff | #080808 | 16px | 8px | 32px |  | the pricing-tier card |
| hero-band | #ffffff | #080808 | 80px |  | 32px |  | the white hero band |
| hero-band-dark | #080808 | #ffffff | 80px |  | 32px |  | the polarity-flipped near-black hero band (used on some campaign… |
| content-band | #ffffff | #080808 | 44.8px |  | 32px |  | the standard content band on canvas |
| category-card-purple | #7a3dff | #ffffff | 32px | 8px | 32px |  | full-fill purple category card |
| category-card-blue | #3b89ff | #ffffff | 32px | 8px | 32px |  | full-fill blue category card |
| category-card-orange | #ff6b00 | #ffffff | 32px | 8px | 32px |  | full-fill orange category card |
| category-card-green | #00d722 | #080808 | 32px | 8px | 32px |  | full-fill green category card (uses ink text for legibility against… |
| category-card-pink | #ed52cb | #ffffff | 32px | 8px | 32px |  | full-fill pink category card |
| footer | #ffffff | #5a5a5a | 14px |  | 32px |  | the footer band |
| ex-pricing-tier | #ffffff | #080808 |  | 8px | 32px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #080808 | #ffffff |  | 8px | 32px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #ffffff |  |  | 8px | 32px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 8px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 4px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #ffffff |  |  | 8px | 32px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 8px | 32px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #ffffff |  |  | 8px | 32px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 14px | 8px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #080808 for every primary CTA, every heading, and every wordmark
- Use the five chromatic accents (purple / pink / blue / orange / green) as full-fill category cards…
- Set hero headlines in 80px weight 600 with -0.8 px tracking
- Pair the proprietary WF Visual Sans family across every typographic role
- Use 4px 4 px for buttons, 8px 8 px for cards
- Use layered multi-stop drop-shadows on featured cards

## 禁止

- Don't promote button-medium weight to 700+
- Don't use chromatic accents as button backgrounds
- Don't render CTAs as pills
- Don't introduce a sixth accent colour

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 479px | Hero stacks; all grids 1-up. |
| Mobile-Large | 479–767px | Same as Mobile. |
| Tablet | 768–991px | 2-up grids. |
| Desktop | ≥ 992px | Full multi-up grids. |

## 其他参数

- Buttons render at ~44 px (12 px vertical padding + 25.6 px line-height).
