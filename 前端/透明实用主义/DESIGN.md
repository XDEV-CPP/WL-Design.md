---
version: alpha
name: Wise-Inspired-design-analysis
description: "透明实用主义：浅色界面，画布 #ffffff，主色 #9fe870，正文色 #0e0f0c，标题字体 Wise Sans, Inter, system-ui, -apple-system, sans-serif，卡片圆角 16px。"

colors:
  primary: "#9fe870"
  on-primary: "#0e0f0c"
  primary-active: "#cdffad"
  primary-neutral: "#c5edab"
  primary-pale: "#e2f6d5"
  ink: "#0e0f0c"
  ink-deep: "#163300"
  body: "#454745"
  mute: "#868685"
  canvas: "#ffffff"
  canvas-soft: "#e8ebe6"
  positive: "#2ead4b"
  positive-deep: "#054d28"
  warning: "#ffd11a"
  warning-deep: "#b86700"
  warning-content: "#4a3b1c"
  negative: "#d03238"
  negative-deep: "#a72027"
  negative-darkest: "#a7000d"
  negative-bg: "#320707"
  accent-orange: "#ffc091"
  accent-cyan: "#38c8ff"

typography:
  display-mega:
    fontFamily: Wise Sans, Inter, system-ui, -apple-system, sans-serif
    fontSize: 126px
    fontWeight: 900
    lineHeight: 107.1px
  display-xxl:
    fontFamily: Wise Sans, Inter, system-ui, sans-serif
    fontSize: 96px
    fontWeight: 900
    lineHeight: 81.6px
  display-xl:
    fontFamily: Wise Sans, Inter, system-ui, sans-serif
    fontSize: 64px
    fontWeight: 900
    lineHeight: 54.4px
  display-lg:
    fontFamily: Wise Sans, Inter, system-ui, sans-serif
    fontSize: 47px
    fontWeight: 400
    lineHeight: 70.5px
    letterSpacing: -0.108px
  display-md:
    fontFamily: Wise Sans, Inter, system-ui, sans-serif
    fontSize: 40px
    fontWeight: 900
    lineHeight: 34px
  display-sm:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38.4px
    letterSpacing: -0.96px
  display-xs:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 24px
    fontWeight: 600
    lineHeight: 31.2px
    letterSpacing: -0.48px
  body-lg:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 20px
    fontWeight: 400
    lineHeight: 30px
  body-md:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-md-strong:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
  body-sm:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-sm-strong:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
  caption:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  button-md:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px

rounded:
  none: 0px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    padding: "{spacing.md} {spacing.xl}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md} {spacing.xl}"
  button-secondary:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md} {spacing.xl}"
  button-tertiary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md} {spacing.xl}"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.lg}"
  card-content:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  card-feature-sage:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  card-feature-green:
    backgroundColor: "{colors.primary-pale}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  card-feature-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  hero-band:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: "{spacing.3xl} {spacing.xl}"
  hero-band-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.primary}"
    typography: "{typography.display-mega}"
    padding: "{spacing.3xl} {spacing.xl}"
  content-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    padding: "{spacing.3xl} {spacing.xl}"
  currency-converter-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  badge-positive:
    backgroundColor: "{colors.primary-pale}"
    textColor: "{colors.positive-deep}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.pill}"
    padding: "{spacing.xs} {spacing.md}"
  badge-negative:
    backgroundColor: "{colors.negative-bg}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.pill}"
    padding: "{spacing.xs} {spacing.md}"
  footer:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.canvas-soft}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.mute}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
    item-divider: "{colors.canvas-soft}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.canvas-soft}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.xl}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 透明实用主义 · Wise-Inspired-design-analysis

**定位**：A single lime-green CTA accent；Two-face display typography；24px 24 px is the canonical card

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #9fe870 | brand's universal CTA color |
| on-primary | #0e0f0c | primary 上的文字 |
| primary-active | #cdffad | lighter green for active state |
| primary-neutral | #c5edab | mid-saturation green used as a neutral active fill |
| primary-pale | #e2f6d5 | lightest green for soft surface tints / badge backgrounds |
| ink | #0e0f0c | brand's default text and headings color |
| ink-deep | #163300 | deep forest-green ink used on positive-state surfaces |
| body | #454745 | Secondary body text |
| mute | #868685 | captions, placeholder, fine print |
| canvas | #ffffff | Pure white for card interiors |
| canvas-soft | #e8ebe6 | sage-tinted page background |
| positive | #2ead4b | Success indicator |
| positive-deep | #054d28 | Pressed positive state |
| warning | #ffd11a | Caution indicator |
| warning-deep | #b86700 | Pressed warning |
| warning-content | #4a3b1c | Text on warning surfaces |
| negative | #d03238 | Destructive / error red |
| negative-deep | #a72027 | Pressed destructive |
| negative-darkest | #a7000d | Highest-emphasis destructive text |
| negative-bg | #320707 | Dark maroon for destructive callout backgrounds |
| accent-orange | #ffc091 | Bright peach used inside illustrative content / pricing cards |
| accent-cyan | #38c8ff | Bright sky-blue used as a tertiary illustration accent |

## 字体

字体族：Wise Sans, Inter, system-ui, -apple-system, sans-serif、Wise Sans, Inter, system-ui, sans-serif、Inter, system-ui, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-mega | 126px | 900 | 107.1px |  | Hero stencil at maximum scale. |
| display-xxl | 96px | 900 | 81.6px |  | Sub-hero scale. |
| display-xl | 64px | 900 | 54.4px |  | Standard hero headline. |
| display-lg | 47px | 400 | 70.5px | -0.108px | Lighter sub-display. |
| display-md | 40px | 900 | 34px |  | Section / card headlines. |
| display-sm | 32px | 600 | 38.4px | -0.96px | Inter-rendered section headings. |
| display-xs | 24px | 600 | 31.2px | -0.48px | Sub-section displays. |
| body-lg | 20px | 400 | 30px |  | Lead paragraphs. |
| body-md | 16px | 400 | 24px |  | Default body. |
| body-md-strong | 16px | 600 | 24px |  | Bold inline body. |
| body-sm | 14px | 400 | 20px |  | Secondary body. |
| body-sm-strong | 14px | 600 | 20px |  | Bold caption / nav-link. |
| caption | 12px | 400 | 16px |  | Fine print. |
| button-md | 16px | 600 | 24px |  | Button label. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px

- Base unit: 4 px.
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 24px 24 px · 32px 32 px · 48px 48 px.
- Section padding: bands use 48px 48 px top/bottom on desktop.
- Card interior: cards at 24px 24 px.
- Marketing container centres at ~1200 px.
- Feature grids: 2-up / 3-up at desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed bands. |
| sm | 8px | Inline pills, small badges. |
| md | 12px | Form inputs, smaller chrome. |
| lg | 16px | Mid-size cards. |
| xl | 24px | The brand's canonical button + card radius. |
| pill | 9999px | Status pills and full-radius accents. |
| full | 9999px | Circular icon containers. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Default. |
| Level 1 — Hairline on Dark | 1 px solid `#0e0f0c` border. | Tertiary outline buttons, form inputs. |
| Level 2 — Soft Card | Implicit Level 0 white card sitting on sage canvas — the surface contrast IS the elevation. | Cards on the sage hero band. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #0e0f0c | 14px |  | 12px 24px |  | the sticky top nav |
| nav-link |  | #0e0f0c | 14px |  |  |  | link items inside nav |
| button-primary | #9fe870 | #0e0f0c | 16px | 24px | 12px 24px |  | the lime-green CTA pill |
| button-secondary | #e8ebe6 | #0e0f0c | 16px | 24px | 12px 24px |  | the sage-tinted secondary |
| button-tertiary | #ffffff | #0e0f0c | 16px | 24px | 12px 24px |  | the white outline tertiary |
| button-icon-circular | #ffffff | #0e0f0c |  | 9999px | 8px |  | the circular icon button |
| text-input | #ffffff | #0e0f0c | 16px | 12px | 12px 16px |  | the canonical text input |
| card-content | #ffffff | #0e0f0c | 16px | 24px | 24px | 无边框 | the default white card |
| card-feature-sage | #e8ebe6 | #0e0f0c | 16px | 24px | 24px |  | the sage-tinted feature card |
| card-feature-green | #e2f6d5 | #0e0f0c | 16px | 24px | 24px |  | the soft-green feature card |
| card-feature-dark | #0e0f0c | #9fe870 | 16px | 24px | 24px |  | the polarity-flipped dark card with green text |
| hero-band | #e8ebe6 | #0e0f0c | 126px |  | 48px 24px |  | the sage-canvas hero band |
| hero-band-dark | #0e0f0c | #9fe870 | 126px |  | 48px 24px |  | the polarity-flipped dark hero |
| content-band | #ffffff | #0e0f0c | 40px |  | 48px 24px |  | the white content band that follows hero |
| currency-converter-card | #ffffff | #0e0f0c | 16px | 24px | 24px |  | the brand's signature interactive widget |
| badge-positive | #e2f6d5 | #054d28 | 14px | 9999px | 4px 12px |  | the positive status pill |
| badge-negative | #320707 | #0e0f0c | 14px | 9999px | 4px 12px |  | the negative status pill |
| footer | #0e0f0c | #e8ebe6 | 14px |  | 48px 24px |  | the dark footer band |
| ex-pricing-tier | #e8ebe6 | #0e0f0c |  | 24px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #0e0f0c | #0e0f0c |  | 24px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #e8ebe6 |  |  | 24px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 24px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 8px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #e8ebe6 |  |  | 24px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 24px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #e8ebe6 |  |  | 24px | 48px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 14px | 24px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #9fe870 Wise green for every primary CTA
- Set hero headlines in 126px / 64px Wise Sans weight 900
- Use 24px 24 px for buttons and cards
- Cycle page surfaces in #e8ebe6 sage canvas → #ffffff white cards
- Use the full semantic palette (positive / warning / negative) for in-product status

## 禁止

- Don't introduce a second brand accent
- Don't render the hero in weight 700 or lighter
- Don't render CTAs as sharp rectangles
- Don't pair the green CTA with a green background
- Don't replace Wise Sans with a generic geometric sans for hero typography

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hero stacks; converter card full-width below headline; grids 1-up. |
| Tablet | 768–1023px | Grids 2-up. |
| Desktop | ≥ 1024px | Hero split; full grids. |
