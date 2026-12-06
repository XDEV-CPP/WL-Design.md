---
version: alpha
name: Jobright Analysis
description: "招聘科技风：浅色界面，画布 #ffffff，主色 #00f0a0，正文色 #000000，标题字体 Titillium Web，卡片圆角 24px。"

colors:
  primary: "#00f0a0"
  on-primary: "#000000"
  ink: "#000000"
  on-dark: "#ffffff"
  canvas: "#ffffff"
  canvas-mint: "#ecffe0"
  muted: "#86909c"
  hairline: "#e5e7eb"
  surface-soft: "#f2f4f5"

typography:
  display:
    fontFamily: Titillium Web
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -1px
  heading-1:
    fontFamily: Titillium Web
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.5px
  heading-2:
    fontFamily: Titillium Web
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: 0
  heading-3:
    fontFamily: Titillium Web
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  heading-4:
    fontFamily: Titillium Web
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 300
    lineHeight: 1.6
    letterSpacing: 0
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0
  nav-link:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  caption:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  none: 0px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 28px
  pill-nav: 18px
  pill: 36px
  card: 40px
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
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    padding: "{spacing.md}"
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    padding: "{spacing.sm} {spacing.section}"
  button-primary-sm:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.pill-nav}"
    padding: "{spacing.xxs} {spacing.md}"
  button-green:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    borderColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm} {spacing.xxl}"
  button-dark-square:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.sm} {spacing.md}"
  hero:
    backgroundColor: "{colors.canvas-mint}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    padding: "{spacing.section}"
  video-card:
    backgroundColor: "{colors.canvas}"
    borderColor: "{colors.ink}"
    rounded: "{rounded.md}"
  stat-item:
    backgroundColor: "{colors.canvas-mint}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-3}"
  job-ticker:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    padding: "{spacing.md}"
  feature-band:
    backgroundColor: "{colors.canvas-mint}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-2}"
    padding: "{spacing.section}"
  feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  score-ring:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.heading-4}"
    rounded: "{rounded.full}"
    size: 64px
  testimonial-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  testimonial-band-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-4}"
    padding: "{spacing.section}"
  faq-item:
    backgroundColor: "{colors.canvas-mint}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  cta-band:
    backgroundColor: "{colors.canvas-mint}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-2}"
    padding: "{spacing.section}"
  job-search-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.md}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses caption eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body-sm}"
---

# 招聘科技风 · Jobright Analysis

**定位**：A single electric accent: spring-mint；Pale-mint section bands carry the page；Dual pill-button system: black pills for

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00f0a0 | brand's one electric accent |
| on-primary | #000000 | black label used on top of the mint-green button, where… |
| ink | #000000 | headings, body text, and the fill of every black pill button… |
| on-dark | #ffffff | text set on the black ticker and testimonial bands |
| canvas | #ffffff | default page and card background |
| canvas-mint | #ecffe0 | pale spring-mint band that carries the hero, feature blocks… |
| muted | #86909c | secondary text, captions, and footer links |
| hairline | #e5e7eb | 1px card and divider borders |
| surface-soft | #f2f4f5 | light gray utility fill for inset panels and inputs |

## 字体

字体族：Titillium Web、Inter

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 80px | 700 | 1.05 | -1px | Largest hero / section headline (Titillium Web) |
| heading-1 | 60px | 700 | 1.1 | -0.5px | Primary section headings (Titillium Web) |
| heading-2 | 48px | 700 | 1.15 | 0 | Feature-band headings (Titillium Web) |
| heading-3 | 38px | 700 | 1.2 | 0 | Stat numbers, sub-headings (Titillium Web) |
| heading-4 | 32px | 600 | 1.25 | 0 | Card titles, quotes (Titillium Web) |
| body-lg | 18px | 300 | 1.6 | 0 | Lead paragraphs (Inter light) |
| body-md | 16px | 500 | 1.6 | 0 | Default body copy (Inter) |
| body-sm | 14px | 500 | 1.5 | 0 | Dense body, ticker, footer (Inter) |
| button | 16px | 600 | 1 | 0 | Button labels (Inter) |
| nav-link | 14px | 600 | 1.4 | 0 | Top-nav links (Inter) |
| caption | 13px | 500 | 1.4 | 0 | Fine print, metadata (Inter) |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 8px.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px |  |
| sm | 12px | Square dark button, small chips, inputs |
| md | 16px | Cards, tab lists, video card |
| lg | 24px | Testimonial and content cards |
| xl | 28px |  |
| pill-nav | 18px | Compact nav pill button |
| pill | 36px | Signature mint-green pill button |
| card | 40px | Product-mockup feature cards (asymmetric 0/40/40 corner) |
| full | 9999px | Avatars, score rings, footer search bar |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | 1px `#e5e7eb` border or none | Bands, list rows, inputs |
| 1 — Hairline | `rgba(0,0,0,0.5)` 0px 0.5px inset | Bordered chips and outlined controls |
| 2 — Soft float | whisper-soft drop shadow | Product-mockup cards floating over mint bands |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #000000 | 14px |  | 16px |  | top navigation (desktop) |
| button-primary | #000000 | #ffffff | 16px | 28px | 12px 96px |  | the large black pill CTA ("Try For Free", "Find My Matches", "Start… |
| button-primary-sm | #000000 | #ffffff | 14px | 18px | 4px 16px |  | the compact black nav pill ("Join Now") |
| button-green | #00f0a0 | #000000 | 16px | 36px | 12px 48px | 1px black border | the signature mint-green pill ("Try For Free" on the closing CTA) |
| button-dark-square | #000000 | #ffffff | 16px | 12px | 12px 16px |  | a squarer black utility button |
| text-input | #ffffff | #000000 | 16px | 0px | 12px 16px | 1px #e5e7eb border | search and form fields |
| hero | #ecffe0 | #000000 | 80px |  | 96px |  | the pale-mint hero band |
| video-card | #ffffff |  |  | 16px |  | 1px #000000 border | the rounded hero video frame |
| stat-item | #ecffe0 | #000000 | 38px |  |  |  | a trust statistic (2,000,000 users, 80%, No.1 Choice) |
| job-ticker | #000000 | #ffffff | 14px |  | 16px |  | the scrolling black job-listing marquee |
| feature-band | #ecffe0 | #000000 | 48px |  | 96px |  | an AI-feature section on the mint wash |
| feature-card | #ffffff | #000000 | 16px | 40px | 24px |  | the white product-mockup card demoing an AI feature |
| score-ring | #ffffff | #00f0a0 | 32px | 9999px |  |  | the circular AI-match score indicator |
| testimonial-card | #ffffff | #000000 | 16px | 24px | 24px | 1px #e5e7eb border | a user-love quote card |
| testimonial-band-dark | #000000 | #ffffff | 32px |  | 96px |  | the featured black testimonial band |
| faq-item | #ecffe0 | #000000 | 16px | 16px | 16px |  | a question accordion row |
| cta-band | #ecffe0 | #000000 | 48px |  | 96px |  | the closing "Let Jobright Take You to..." band |
| job-search-bar | #ffffff | #000000 | 14px | 9999px | 8px 16px | 1px #e5e7eb border | the footer job-search control row |
| footer | #ffffff | #86909c | 14px |  | 96px |  | the site footer |
| ex-pricing-tier | #ffffff | #000000 |  | 24px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #000000 | #000000 |  | 24px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #ffffff |  |  | 24px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 24px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 12px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #ffffff |  |  | 24px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 24px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #ffffff |  |  | 24px | 32px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 14px | 24px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #00f0a0 for the logo, links, the signature green pill, and highlights
- Carry section rhythm on the pale-mint band (#ecffe0), alternating with white and…
- Use black pills (24px) for primary CTAs and the mint-green pill (36px) for the…
- Pair heavy Titillium Web headlines (80px) with light Inter body…
- Float product-mockup cards (40px) on soft shadows over the mint bands to demo AI features
- Keep buttons pill-shaped and high-contrast

## 禁止

- Don't introduce the product-UI tag/score palette (Ant-style pastels) as brand chrome
- Don't fill a primary CTA with #00f0a0 green as the default
- Don't set body copy in Titillium Web or headlines in Inter
- Don't put heavy shadows on cards
- Don't cool or blue-shift the mint bands
- Don't square off the pills or the mockup cards

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 576px | Single column; nav → hamburger; feature rows stack; pills go full-width |
| Tablet | 576–991px | Two-column feature rows collapse toward stacked; testimonials drop to 1–2 up |
| Laptop | 992–1199px | Multi-column grids intact; tightened gutters |
| Desktop | ≥ 1200px | Full layout; centered ~1200px column; full-bleed bands |

## 其他参数

- Content is centered in a ~1200px container (the dominant breakpoint in a wide 1600→575px ladder).
- The top nav collapses to a hamburger under 768px, keeping the black CTA pill.
