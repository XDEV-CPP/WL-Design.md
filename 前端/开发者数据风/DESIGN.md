---
version: alpha
name: MongoDB-design-analysis
description: "开发者数据风：浅色界面，画布 #ffffff，主色 #00ed64，正文色 #001e2b，标题字体 Euclid Circular A，卡片圆角 12px。"

colors:
  primary: "#00ed64"
  primary-deep: "#00b545"
  primary-pressed: "#008c34"
  on-primary: "#001e2b"
  brand-green: "#00ed64"
  brand-green-dark: "#00684a"
  brand-green-mid: "#00a35c"
  brand-green-soft: "#c3f0d2"
  brand-teal-deep: "#001e2b"
  brand-teal: "#003d4f"
  brand-teal-mid: "#00684a"
  accent-purple: "#7b3ff2"
  accent-orange: "#fa6e39"
  accent-pink: "#f06bb8"
  accent-blue: "#3d4f9f"
  semantic-warning-bg: "#fff8e0"
  semantic-warning-text: "#946f3f"
  canvas: "#ffffff"
  canvas-dark: "#001e2b"
  surface: "#f9fbfa"
  surface-soft: "#f4f7f6"
  surface-feature: "#e3fcef"
  hairline: "#e1e5e8"
  hairline-soft: "#eceff1"
  hairline-strong: "#c1ccd6"
  hairline-dark: "#1c2d38"
  ink: "#001e2b"
  charcoal: "#1c2d38"
  slate: "#3d4f5b"
  steel: "#5c6c7a"
  stone: "#7c8c9a"
  muted: "#a8b3bc"
  on-dark: "#ffffff"
  on-dark-muted: "#a8b3bc"

typography:
  hero-display:
    fontFamily: Euclid Circular A
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1.10
    letterSpacing: -1.5px
  display-lg:
    fontFamily: Euclid Circular A
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -1px
  heading-1:
    fontFamily: Euclid Circular A
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.5px
  heading-2:
    fontFamily: Euclid Circular A
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: -0.5px
  heading-3:
    fontFamily: Euclid Circular A
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.30
  heading-4:
    fontFamily: Euclid Circular A
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.35
  heading-5:
    fontFamily: Euclid Circular A
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.40
  subtitle:
    fontFamily: Euclid Circular A
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.50
  body-md:
    fontFamily: Euclid Circular A
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  body-md-medium:
    fontFamily: Euclid Circular A
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.55
  body-sm:
    fontFamily: Euclid Circular A
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
  body-sm-medium:
    fontFamily: Euclid Circular A
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
  caption:
    fontFamily: Euclid Circular A
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.40
  caption-bold:
    fontFamily: Euclid Circular A
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.40
  micro:
    fontFamily: Euclid Circular A
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.40
  micro-uppercase:
    fontFamily: Euclid Circular A
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.40
    letterSpacing: 1px
  button-md:
    fontFamily: Euclid Circular A
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.30
  code-md:
    fontFamily: Source Code Pro
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 24px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  xxxl: 40px
  section-sm: 48px
  section: 64px
  section-lg: 96px
  hero: 120px

components:
  button-primary:
    backgroundColor: "{colors.brand-green}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
  button-primary-disabled:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.muted}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
    border: "1px solid {colors.hairline-strong}"
  button-on-dark:
    backgroundColor: "{colors.brand-green}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
  button-secondary-on-dark:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "10px 22px"
    border: "1px solid {colors.hairline-dark}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.brand-green-dark}"
    typography: "{typography.body-sm-medium}"
    padding: "0"
  card-base:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  card-feature:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  card-product-deploy:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  card-feature-dark:
    backgroundColor: "{colors.brand-teal-deep}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-course:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  card-cert:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  pricing-card-featured:
    backgroundColor: "{colors.surface-feature}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "2px solid {colors.brand-green}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    border: "1px solid {colors.hairline-strong}"
    height: 44px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "2px solid {colors.brand-green-dark}"
  search-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.steel}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    height: 44px
    border: "1px solid {colors.hairline-strong}"
  search-pill-large:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.steel}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
    height: 56px
    border: "1px solid {colors.hairline-strong}"
  pill-tab:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm-medium}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.md}"
    border: "1px solid {colors.hairline}"
  pill-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    border: "1px solid {colors.ink}"
  segmented-tab:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.md}"
    border: "0 0 2px transparent solid"
  segmented-tab-active:
    backgroundColor: "transparent"
    textColor: "{colors.brand-green-dark}"
    typography: "{typography.body-sm-medium}"
    border: "0 0 2px {colors.brand-green-dark} solid"
  badge-green:
    backgroundColor: "{colors.brand-green}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  badge-green-soft:
    backgroundColor: "{colors.brand-green-soft}"
    textColor: "{colors.brand-green-dark}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-purple:
    backgroundColor: "{colors.accent-purple}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  badge-orange:
    backgroundColor: "{colors.accent-orange}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  badge-popular:
    backgroundColor: "{colors.brand-teal-deep}"
    textColor: "{colors.brand-green}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  promo-banner:
    backgroundColor: "{colors.brand-teal-deep}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.md}"
  hero-band-dark:
    backgroundColor: "{colors.brand-teal-deep}"
    textColor: "{colors.on-dark}"
    rounded: "0"
    padding: "{spacing.hero}"
  hero-platform-card:
    backgroundColor: "{colors.brand-teal-mid}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxl}"
  cta-banner-dark:
    backgroundColor: "{colors.brand-teal-deep}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: "{spacing.section}"
  code-block:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  code-mockup-card:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  comparison-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    border: "1px solid {colors.hairline}"
  comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    padding: "{spacing.md} {spacing.lg}"
    border: "0 0 1px {colors.hairline-soft} solid"
  service-tile:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  why-card:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  customer-testimonial-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  logo-wall-item:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-md-medium}"
    padding: "{spacing.lg}"
  faq-accordion-item:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    border: "0 0 1px {colors.hairline} solid"
  footer-region:
    backgroundColor: "{colors.brand-teal-deep}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section} {spacing.xxl}"
  footer-link:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark-muted}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xxs} 0"
---

# 开发者数据风 · MongoDB-design-analysis

**定位**：Deep navy/teal hero bands with bright；Stark white pricing/documentation surfaces；Euclid Circular A across every UI surface

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00ed64 |  |
| primary-deep | #00b545 |  |
| primary-pressed | #008c34 | 按下态 |
| on-primary | #001e2b | primary 上的文字 |
| brand-green | #00ed64 | bright pill-CTA color |
| brand-green-dark | #00684a | Inline link color, secondary green |
| brand-green-mid | #00a35c | Mid-spectrum green for atmospheric tints |
| brand-green-soft | #c3f0d2 | Pale-mint background tint for success badges and featured… |
| brand-teal-deep | #001e2b | Deep navy-teal for hero bands, footer |
| brand-teal | #003d4f | Mid-spectrum teal |
| brand-teal-mid | #00684a | Lighter teal for hero platform cards |
| accent-purple | #7b3ff2 | Course tag for "Database & Security" |
| accent-orange | #fa6e39 | Course tag for "Search" |
| accent-pink | #f06bb8 | Course tag variant |
| accent-blue | #3d4f9f | Course tag variant for atlas/cloud topics |
| semantic-warning-bg | #fff8e0 | Pale yellow callout bg |
| semantic-warning-text | #946f3f | Warning state copy color |
| canvas | #ffffff | Page background and primary card surface |
| canvas-dark | #001e2b | Code-block backgrounds, dark mockup canvas |
| surface | #f9fbfa | Subtle section backgrounds, search-pill rest |
| surface-soft | #f4f7f6 | Quieter section divisions |
| surface-feature | #e3fcef | Pale mint background for featured pricing tier |
| hairline | #e1e5e8 | 1px borders and primary dividers |
| hairline-soft | #eceff1 | Quieter dividers |
| hairline-strong | #c1ccd6 | Stronger 1px border for inputs |
| hairline-dark | #1c2d38 | Border on dark surfaces |
| ink | #001e2b | Primary headlines and body text (deep navy-teal) |
| charcoal | #1c2d38 | Body emphasis |
| slate | #3d4f5b | Secondary text |
| steel | #5c6c7a | Tertiary text, captions |
| stone | #7c8c9a | Muted labels |
| muted | #a8b3bc | Disabled, placeholders |
| on-dark | #ffffff | White text on dark surfaces |
| on-dark-muted | #a8b3bc | Reduced-opacity white |

## 字体

字体族：Euclid Circular A、Source Code Pro

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 72px | 500 | 1.1 | -1.5px | Hero ("One data platform") |
| display-lg | 56px | 500 | 1.15 | -1px | Major section openers |
| heading-1 | 48px | 500 | 1.2 | -0.5px | Page-level headlines |
| heading-2 | 36px | 500 | 1.25 | -0.5px | Subsection headlines |
| heading-3 | 28px | 500 | 1.3 |  | Card titles |
| heading-4 | 22px | 500 | 1.35 |  | Feature tile titles |
| heading-5 | 18px | 600 | 1.4 |  | Smaller card titles, FAQ questions |
| subtitle | 18px | 400 | 1.5 |  | Hero subtitle, lead body |
| body-md | 16px | 400 | 1.55 |  | Primary body text |
| body-md-medium | 16px | 500 | 1.55 |  |  |
| body-sm | 14px | 400 | 1.5 |  | Secondary body, table cells |
| body-sm-medium | 14px | 500 | 1.5 |  | Active sidebar, button labels |
| caption | 13px | 400 | 1.4 |  |  |
| caption-bold | 13px | 600 | 1.4 |  | Badge labels |
| micro | 12px | 500 | 1.4 |  |  |
| micro-uppercase | 11px | 600 | 1.4 | 1px | Section eyebrows, course category tags |
| button-md | 14px | 600 | 1.3 |  | Pill button labels |
| code-md | 14px | 400 | 1.55 |  | Code mockups |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px / 96px / 120px

- Base unit: 4px (8px primary increment)
- Tokens: 4px (4px) through 120px (120px)
- Section rhythm: Marketing pages use 96px (96px); pricing tightens to 64px (64px)
- 1280px max-width with 32px gutters
- Pricing: 3-tier card row, dense feature comparison table below
- Learn catalog: 3-up course tile grid, 4-up certification grid
- AI use cases: 2-column hero with atmospheric illustration

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Course category tags |
| sm | 6px | Type badges, code chips |
| md | 8px | Inputs, search-pill, code blocks |
| lg | 12px | Cards, pricing tiers, course tiles |
| xl | 16px | Larger feature panels |
| xxl | 24px | Featured product showcases |
| full | 9999px | All buttons, status badges |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow; `#e1e5e8` border | Default cards, table rows |
| 1 (subtle) | `rgba(0, 30, 43, 0.04) 0px 1px 2px 0px` | Hover-elevated tiles |
| 2 (card) | `rgba(0, 30, 43, 0.08) 0px 4px 12px 0px` | Feature cards |
| 3 (mockup) | `rgba(0, 30, 43, 0.12) 0px 12px 24px -4px` | Code mockup over hero |
| 4 (modal) | `rgba(0, 30, 43, 0.16) 0px 16px 48px -8px` | Modals, dropdowns |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #00ed64 | #001e2b | 14px | 9999px | 10px 22px |  | Bright MongoDB green pill primary CTA, the dominant action |
| button-primary-pressed | #008c34 | #001e2b |  |  |  |  | 按下态 |
| button-primary-disabled | #e1e5e8 | #a8b3bc |  |  |  |  | 禁用态 |
| button-secondary | transparent | #001e2b | 14px | 9999px | 10px 22px |  | Outlined pill for secondary actions |
| button-on-dark | #00ed64 | #001e2b | 14px | 9999px | 10px 22px |  | Bright green pill on dark hero bands |
| button-secondary-on-dark | transparent | #ffffff | 14px | 9999px | 10px 22px |  | Outlined pill on dark backgrounds |
| button-ghost | transparent | #001e2b | 14px | 8px | 8px 12px |  | Quieter rectangular ghost button |
| button-link | transparent | #00684a | 14px |  | 0 |  | Inline green text link |
| card-base | #ffffff |  |  | 12px | 24px |  | Standard content card |
| card-feature | #ffffff |  |  | 12px | 32px |  | Feature card with larger padding |
| card-product-deploy | #ffffff |  |  | 12px | 32px |  | Product deployment card ("MongoDB Atlas / Community") |
| card-feature-dark | #001e2b | #ffffff |  | 12px | 32px |  | Dark teal feature card on hero band |
| card-course | #ffffff |  |  | 12px | 24px |  | MongoDB University course tile |
| card-cert | #ffffff |  |  | 12px | 24px |  | Certification card |
| pricing-card | #ffffff |  |  | 12px | 32px |  | Standard pricing tier card |
| pricing-card-featured | #e3fcef |  |  | 12px | 32px |  | Featured pricing tier (Flex tier, mint background + green border) |
| text-input | #ffffff | #001e2b | 16px | 8px | 12px 16px |  | Standard text field |
| text-input-focused | #ffffff | #001e2b |  |  |  |  | Activated state |
| search-pill | #f9fbfa | #5c6c7a | 16px | 8px | 12px 16px | 44px, border | Standard 44px search bar |
| search-pill-large | #ffffff | #5c6c7a | 16px | 8px | 16px | 56px, border | Large 56px search bar (top of MongoDB University catalog) |
| pill-tab | transparent | #5c6c7a | 14px | 9999px | 8px 16px |  |  |
| pill-tab-active | #001e2b | #ffffff |  | 9999px |  |  |  |
| segmented-tab | transparent | #5c6c7a | 14px |  | 12px 16px |  |  |
| segmented-tab-active | transparent | #00684a | 14px |  |  |  |  |
| badge-green | #00ed64 | #001e2b | 13px | 6px | 2px 8px |  | Bright green badge for new product highlights |
| badge-green-soft | #c3f0d2 | #00684a | 13px | 9999px | 4px 10px |  | Pale-mint pill for success/free indicators |
| badge-purple | #7b3ff2 | #ffffff | 13px | 6px | 2px 8px |  | Purple course category tag |
| badge-orange | #fa6e39 | #ffffff | 13px | 6px | 2px 8px |  | Orange course category tag |
| badge-popular | #001e2b | #00ed64 | 13px | 9999px | 4px 10px |  | "Most Popular" tier indicator (dark teal pill with green text) |
| promo-banner | #001e2b | #ffffff | 14px |  | 12px 16px |  | Dark teal sticky promo strip ABOVE the top nav |
| hero-band-dark | #001e2b | #ffffff |  | 0 | 120px |  | Deep teal hero band with embedded code mockup |
| hero-platform-card | #00684a | #ffffff |  | 16px | 32px |  | Lighter-teal platform showcase card on dark hero |
| cta-banner-dark | #001e2b | #ffffff |  | 12px | 64px |  | Dark CTA banner at the bottom of feature pages |
| code-block | #001e2b | #ffffff | 14px | 8px | 16px |  | Code container |
| code-mockup-card | #001e2b | #ffffff |  | 12px | 20px |  | Embedded code mockup on hero band |
| comparison-table | #ffffff | #001e2b | 14px | 8px |  |  | Pricing feature comparison table |
| comparison-row | #ffffff | #001e2b |  |  | 16px 20px |  | Individual feature row |
| service-tile | #ffffff |  |  | 12px | 24px |  | Tile in "Customize your deployment" 6-up grid |
| why-card | #f9fbfa |  |  | 12px | 24px |  | "Loved by builders" feature card |
| customer-testimonial-card | #ffffff |  |  | 12px | 32px |  | Customer quote card |
| logo-wall-item | transparent | #5c6c7a | 16px |  | 20px |  | Customer logo wordmark cell |
| faq-accordion-item | #ffffff |  |  | 8px | 24px |  | FAQ panel |
| footer-region | #001e2b | #ffffff | 14px |  | 64px 32px |  | Dark teal multi-column footer |
| footer-link | transparent | #a8b3bc | 14px |  | 4px 0 |  | Individual footer link |

## 必须

- Use #00ed64 (bright MongoDB green) for primary CTAs everywhere
- Pair dark-teal hero bands with bright green CTA pills
- Apply 9999px to every button, every status badge
- Apply 12px (12px) to cards consistently
- Use category accent colors (purple, orange, green, teal) ONLY for course tags
- Maintain Euclid Circular A across every UI surface
- Use code mockup cards with terminal-aesthetic content for product showcases

## 禁止

- Don't use the bright green for body text or large surfaces
- Don't introduce additional accent colors beyond the brand green and category-encoding palette
- Don't soften corners on buttons; the pill is a brand signature
- Don't replace deep teal hero bands with white hero bands
- Don't apply heavy shadows on flat documentation cards; reserve elevation for code mockups
- Don't use Source Code Pro for prose

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile (small) | < 480px | Single column. Hero 36px. Pricing 1-up. Course catalog 1-up. |
| Mobile (large) | 480 – 767px | Course tiles 2-up. Hero 48px. |
| Tablet | 768 – 1023px | 2-column feature grids. Hero 56px. |
| Desktop | 1024 – 1279px | 3-tier pricing card row. 3-up course catalog. Hero 64px. |
| Wide Desktop | ≥ 1280px | Full 72px hero presentation. |

- Promo banner stays full-width; truncates at < 480px
- Top nav below 1024px collapses to hamburger
- Hero band: code mockup card moves below text on mobile
- Pricing tiers: 3-column → 2-column tablet → 1-column mobile
- Course catalog: 3-up → 2-up tablet → 1-up mobile
- Hero typography: 72px → 56px → 48px → 36px

## 其他参数

- Customer logos wall: wordmarks at consistent 60–80px height
- recommend 150–200ms ease
