---
version: alpha
name: Mistral-AI-design-analysis
description: "欧洲开源风：浅色界面，画布 #ffffff，主色 #fa520f，正文色 #1f1f1f，标题字体 PP Editorial Old，卡片圆角 12px。"

colors:
  primary: "#fa520f"
  primary-deep: "#cc3a05"
  on-primary: "#ffffff"
  sunshine-300: "#ffd06a"
  sunshine-500: "#ffb83e"
  sunshine-700: "#ffa110"
  sunshine-800: "#ff8105"
  sunshine-900: "#ff8a00"
  yellow-saturated: "#ffd900"
  cream: "#fff8e0"
  cream-light: "#fffaeb"
  cream-deeper: "#fff0c2"
  beige-deep: "#e6d5a8"
  block-5: "#ffe295"
  block-6: "#ffd900"
  block-7: "#ff8105"
  ink: "#1f1f1f"
  ink-tint: "#3d3d3d"
  charcoal: "#2c2c2c"
  slate: "#4a4a4a"
  steel: "#6a6a6a"
  stone: "#8a8a8a"
  muted: "#a8a8a8"
  hairline: "#e5e5e5"
  hairline-soft: "#ededed"
  hairline-strong: "#c7c7c7"
  canvas: "#ffffff"
  surface: "#fafafa"
  surface-cream: "#fff8e0"
  surface-cream-soft: "#fffaeb"
  surface-code: "#1c1c1e"
  on-dark: "#ffffff"
  on-dark-muted: "#a8a8a8"
  on-cream: "#1f1f1f"
  footer-cream: "#fff8e0"
  link: "#fa520f"

typography:
  hero-display:
    fontFamily: PP Editorial Old
    fontSize: 84px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -1.5px
  display-lg:
    fontFamily: PP Editorial Old
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1.10
    letterSpacing: -1px
  heading-1:
    fontFamily: PP Editorial Old
    fontSize: 52px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.5px
  heading-2:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.5px
  heading-3:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.25
  heading-4:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.30
  heading-5:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.40
  subtitle:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.50
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  body-md-medium:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.55
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
  body-sm-medium:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
  caption:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.40
  caption-bold:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.40
  micro:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.40
  micro-uppercase:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.40
    letterSpacing: 1px
  button-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.30
  stat-display:
    fontFamily: PP Editorial Old
    fontSize: 56px
    fontWeight: 400
    lineHeight: 1.10
    letterSpacing: -1px
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 20px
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
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 20px"
  button-primary-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
  button-primary-disabled:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.muted}"
  button-cream:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 20px"
    border: "1px solid {colors.beige-deep}"
  button-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 20px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 20px"
    border: "1px solid {colors.hairline-strong}"
  button-on-cream:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 20px"
    border: "1px solid {colors.beige-deep}"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.body-sm-medium}"
    padding: "0"
  card-base:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
  card-feature:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline-soft}"
  card-cream:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.beige-deep}"
  card-cream-soft:
    backgroundColor: "{colors.surface-cream-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-feature-product:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline-soft}"
    shadow: "rgba(0, 0, 0, 0.04) 0px 4px 12px"
  card-photographic:
    backgroundColor: "{colors.surface-code}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: "0"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline-soft}"
  pricing-card-featured:
    backgroundColor: "{colors.cream}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "2px solid {colors.primary}"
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
    border: "2px solid {colors.primary}"
  text-area:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
    border: "1px solid {colors.hairline-strong}"
  contact-form-panel:
    backgroundColor: "{colors.cream}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.beige-deep}"
  pill-tab:
    backgroundColor: "{colors.canvas}"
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
    textColor: "{colors.primary}"
    typography: "{typography.body-sm-medium}"
    border: "0 0 2px {colors.primary} solid"
  badge-orange:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-cream:
    backgroundColor: "{colors.cream-deeper}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  promo-banner:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.md}"
  hero-band-sunset:
    backgroundColor: "{colors.sunshine-700}"
    textColor: "{colors.ink}"
    rounded: "0"
    padding: "{spacing.hero}"
  sunset-stripe-band:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "0"
    padding: "{spacing.lg} 0"
  cta-banner-cream:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "{spacing.section}"
  code-block:
    backgroundColor: "{colors.surface-code}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  code-block-header:
    backgroundColor: "{colors.surface-code}"
    textColor: "{colors.on-dark-muted}"
    typography: "{typography.caption}"
    padding: "{spacing.xs} {spacing.md}"
    border: "0 0 1px rgba(255,255,255,0.08) solid"
  feature-icon-tile:
    backgroundColor: "{colors.cream}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
    border: "1px solid {colors.beige-deep}"
  industry-tile:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline-soft}"
  stat-cell:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.stat-display}"
    padding: "{spacing.lg}"
  customer-testimonial-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline-soft}"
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
    backgroundColor: "{colors.footer-cream}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section} {spacing.xxl}"
  footer-link:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xxs} 0"
  app-store-badge:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
---

# 欧洲开源风 · Mistral-AI-design-analysis

**定位**：Atmospheric mountain-sunset hero photography；Horizontal "sunset stripe" band at every；Cream-yellow surfaces for form panels and

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #fa520f | Primary CTA color, brand orange |
| primary-deep | #cc3a05 | Pressed-state and emphasis variant |
| on-primary | #ffffff | primary 上的文字 |
| sunshine-300 | #ffd06a | Atmospheric light orange-yellow |
| sunshine-500 | #ffb83e | Mid-spectrum sunset orange |
| sunshine-700 | #ffa110 | Saturated mid sunset gradient stop |
| sunshine-800 | #ff8105 | Deep sunset gradient stop |
| sunshine-900 | #ff8a00 | Deepest sunset orange |
| yellow-saturated | #ffd900 | Pure brand yellow used in the sunset stripe gradient |
| cream | #fff8e0 | Warm yellow-cream surface for form panels, feature cards, footer |
| cream-light | #fffaeb |  |
| cream-deeper | #fff0c2 | More-saturated cream for badge/tag chips |
| beige-deep | #e6d5a8 | Cream surface 1px border color |
| block-5 | #ffe295 | Spectrum stops along the sunset gradient (light-yellow →… |
| block-6 | #ffd900 |  |
| block-7 | #ff8105 |  |
| ink | #1f1f1f | Primary headlines and body text |
| ink-tint | #3d3d3d | Slightly softer black for hero overlay text |
| charcoal | #2c2c2c | Body emphasis |
| slate | #4a4a4a | Secondary text |
| steel | #6a6a6a | Tertiary text, captions |
| stone | #8a8a8a | Muted labels |
| muted | #a8a8a8 | Disabled, placeholders |
| hairline | #e5e5e5 | 1px borders |
| hairline-soft | #ededed | Quieter dividers |
| hairline-strong | #c7c7c7 | Stronger 1px border for inputs |
| canvas | #ffffff | Page background and card surface |
| surface | #fafafa | Subtle quieter background |
| surface-cream | #fff8e0 | Cream-yellow tinted surface |
| surface-cream-soft | #fffaeb |  |
| surface-code | #1c1c1e | Dark code-block / IDE mockup surface |
| on-dark | #ffffff | White text on dark surfaces |
| on-dark-muted | #a8a8a8 | Reduced-opacity white |
| on-cream | #1f1f1f | Ink text on cream surfaces |
| footer-cream | #fff8e0 |  |
| link | #fa520f | Inline link color (matches primary orange) |

## 字体

字体族：PP Editorial Old、Inter、JetBrains Mono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 84px | 400 | 1.05 | -1.5px | Hero ("Frontier AI. In your hands.") |
| display-lg | 64px | 400 | 1.1 | -1px | Section openers |
| heading-1 | 52px | 400 | 1.15 | -0.5px | Page headlines ("Get in touch with the team.") |
| heading-2 | 36px | 500 | 1.2 | -0.5px | Subsection headlines |
| heading-3 | 28px | 500 | 1.25 |  | Card titles |
| heading-4 | 22px | 500 | 1.3 |  | Feature tile titles |
| heading-5 | 18px | 500 | 1.4 |  | Smaller card titles |
| subtitle | 18px | 400 | 1.5 |  | Hero subtitle, lead body |
| body-md | 16px | 400 | 1.55 |  | Primary body text |
| body-md-medium | 16px | 500 | 1.55 |  | Body emphasis |
| body-sm | 14px | 400 | 1.5 |  | Secondary body |
| body-sm-medium | 14px | 500 | 1.5 |  | Active sidebar, button labels |
| caption | 13px | 400 | 1.4 |  | Helper text |
| caption-bold | 13px | 600 | 1.4 |  | Badge labels |
| micro | 12px | 500 | 1.4 |  | Footer microcopy |
| micro-uppercase | 11px | 600 | 1.4 | 1px | Section eyebrows |
| button-md | 14px | 500 | 1.3 |  | Button labels |
| stat-display | 56px | 400 | 1.1 | -1px | Stat callouts ("75%") |
| code-md | 14px | 400 | 1.5 |  | Code blocks |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px / 96px / 120px

- Base unit: 4px (8px primary increment)
- Tokens: 4px (4px) · 8px (8px) · 12px (12px) · 16px (16px) · 20px (20px) · 24px (24px) · 32px (32px) · 40px (40px) · 48px (48px) · 64px (64px) · 96px (96px) · 120px (120px)
- Section rhythm: Marketing pages use 96px (96px); content pages tighten to 64px (64px)
- Card internal padding: 24px (24px) for compact cards; 32px (32px) for feature panels and form panels
- Marketing pages use 1280px max-width with 32px gutters
- Hero band uses 2-column split (text left, sunset photography right) on desktop
- Le Studio product page uses 3-up feature grid below the hero
- Contact page uses 1-column layout with cream form panel centered (~520px max-width)
- Services page uses 4-tier card layout with cream feature panel separator strip

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Small chips, micro-controls |
| sm | 6px | Discount badges, compact UI |
| md | 8px | Buttons, inputs, search-pill, code blocks |
| lg | 12px | Cards, modals, panels (the dominant card radius) |
| xl | 16px | Larger feature panels |
| xxl | 20px | Featured emphasis cards |
| full | 9999px | Status badges, pill tabs (used sparingly — most buttons are NOT pills) |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow; `#ededed` border | Default cards, table rows, form inputs |
| 1 (subtle) | `rgba(0, 0, 0, 0.04) 0px 1px 2px 0px` | Hover-elevated tiles |
| 2 (card) | `rgba(0, 0, 0, 0.04) 0px 4px 12px 0px` | Standard feature cards |
| 3 (mockup) | `rgba(0, 0, 0, 0.08) 0px 12px 24px -4px` | IDE mockup, code editor frames |
| 4 (modal) | `rgba(0, 0, 0, 0.12) 0px 16px 48px -8px` | Modals, dropdowns |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #fa520f | #ffffff | 14px | 8px | 10px 20px |  | Saturated-orange primary CTA, the dominant action |
| button-primary-pressed | #cc3a05 | #ffffff |  |  |  |  | 按下态 |
| button-primary-disabled | #e5e5e5 | #a8a8a8 |  |  |  |  | 禁用态 |
| button-cream | #fff8e0 | #1f1f1f | 14px | 8px | 10px 20px |  | Warm cream-yellow secondary action, common on cream-surface sections |
| button-dark | #1f1f1f | #ffffff | 14px | 8px | 10px 20px |  | Dark/black primary CTA on cream surfaces |
| button-secondary | transparent | #1f1f1f | 14px | 8px | 10px 20px |  | Outlined secondary action |
| button-on-cream | #ffffff | #1f1f1f | 14px | 8px | 10px 20px |  | White button on cream-tinted backgrounds |
| button-link | transparent | #fa520f | 14px |  | 0 |  | Inline orange text link |
| card-base | #ffffff |  |  | 12px | 24px |  | Standard content card |
| card-feature | #ffffff |  |  | 12px | 32px |  | White feature card with larger padding |
| card-cream | #fff8e0 | #1f1f1f |  | 12px | 32px |  | Warm cream-yellow feature card (services tiers, perk callouts) |
| card-cream-soft | #fffaeb | #1f1f1f |  | 12px | 32px |  | Lighter cream variant |
| card-feature-product | #ffffff |  |  | 12px | 32px |  | Product showcase card with subtle elevation |
| card-photographic | #1c1c1e | #ffffff |  | 12px | 0 |  | Photographic product card with dark background |
| pricing-card | #ffffff |  |  | 12px | 32px |  | Standard pricing tier card |
| pricing-card-featured | #fff8e0 |  |  | 12px | 32px |  | Featured pricing tier (cream background + orange border) |
| text-input | #ffffff | #1f1f1f | 16px | 8px | 12px 16px |  | Standard text field |
| text-input-focused | #ffffff | #1f1f1f |  |  |  |  | Activated state |
| text-area | #ffffff | #1f1f1f | 16px | 8px | 16px |  | Multi-line text area for contact form |
| contact-form-panel | #fff8e0 |  |  | 12px | 32px |  | Cream-tinted form container on the contact page |
| pill-tab | #ffffff | #6a6a6a | 14px | 9999px | 8px 16px |  |  |
| pill-tab-active | #1f1f1f | #ffffff |  | 9999px |  |  |  |
| segmented-tab | transparent | #6a6a6a | 14px |  | 12px 16px |  |  |
| segmented-tab-active | transparent | #fa520f | 14px |  |  |  |  |
| badge-orange | #fa520f | #ffffff | 13px | 9999px | 4px 10px |  | Saturated orange badge |
| badge-cream | #fff0c2 | #1f1f1f | 13px | 9999px | 4px 10px |  | Cream-tinted tag chip |
| badge-dark | #1f1f1f | #ffffff | 13px | 9999px | 4px 10px |  | Dark/black status badge |
| promo-banner | #1f1f1f | #ffffff | 14px |  | 12px 16px |  | Sticky black promo strip ABOVE the top nav |
| hero-band-sunset | #ffa110 | #1f1f1f |  | 0 | 120px |  | Atmospheric sunset hero band |
| sunset-stripe-band | #fa520f | #ffffff |  | 0 | 20px 0 |  | Horizontal closing band at the foot of every page |
| cta-banner-cream | #fff8e0 | #1f1f1f |  | 12px | 64px |  | Page-bottom CTA band on cream surface |
| code-block | #1c1c1e | #ffffff | 14px | 8px | 16px |  | Syntax-highlighted IDE-style code block (Le Studio page mockup, agent… |
| code-block-header | #1c1c1e | #a8a8a8 | 13px |  | 8px 16px |  | Header bar above the code block |
| feature-icon-tile | #fff8e0 |  |  | 8px | 16px |  | Cream-yellow feature icon callout |
| industry-tile | #ffffff |  |  | 12px | 24px |  | Industry-vertical tile in solutions page grid |
| stat-cell | transparent | #1f1f1f | 56px |  | 20px |  | Stat-row cell ("75% more / 80% better") |
| customer-testimonial-card | #ffffff |  |  | 12px | 32px |  | Customer quote card (used inside Le Studio and Solutions pages) |
| logo-wall-item | transparent | #6a6a6a | 16px |  | 20px |  | Customer logo wordmark cell |
| faq-accordion-item | #ffffff |  |  | 8px | 24px |  | FAQ panel |
| footer-region | #fff8e0 | #1f1f1f | 14px |  | 64px 32px |  | Cream-tinted multi-column footer |
| footer-link | transparent | #fa520f | 14px |  | 4px 0 |  | Individual footer link |
| app-store-badge | #1f1f1f | #ffffff | 13px | 8px | 12px 16px |  | App Store / Google Play download badge |

## 必须

- Reserve #fa520f (saturated orange) for primary CTAs and active states only
- Use the sunset stripe band at the foot of every page
- Pair PP Editorial Old (display) with Inter (UI)
- Apply 8px (8px) to buttons and 12px (12px) to cards consistently
- Use cream-yellow surfaces (#fff8e0) for form panels, feature cards, and footer
- Anchor heroes with photographic mountain-sunset imagery (or its visual equivalent
- Use stat-display token (PP Editorial 56px) for stat callouts to maintain editorial character

## 禁止

- Don't use pill-shaped buttons (9999px)
- Don't introduce additional accent colors beyond the orange/yellow/cream sunset palette
- Don't reduce hero leading below 1.05
- Don't replace PP Editorial Old hero displays with Inter
- Don't apply heavy shadows on flat documentation cards; reserve elevation for IDE mockups
- Don't drop the sunset stripe band from any page bottom

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile (small) | < 480px | Single column. Hero scales to 40px (PP Editorial). Pill nav collapses to hamburger. Pricing tiers stack 1-up. |
| Mobile (large) | 480 – 767px | Feature tiles 2-up. Hero scales to 52px. |
| Tablet | 768 – 1023px | 2-column feature grids. Pill-tab nav returns. Hero 64px. |
| Desktop | 1024 – 1279px | Multi-column layouts. Hero 76px. Stat row at full width. |
| Wide Desktop | ≥ 1280px | Full 84px hero presentation. |

- Promo banner stays full-width; truncates at < 480px
- Top nav below 1024px collapses to hamburger
- Hero band: 2-column hero (text + photography) collapses to stacked at < 1024px
- Pricing tiers: 4-column desktop → 2-column tablet → 1-column mobile
- Stat row: 3-column → stacked at < 768px
- Hero typography: 84px → 64px → 52px → 40px

## 其他参数

- Stat-display token (56px Editorial) for marketing stat callouts ("75% / 80% / 100%")
- Customer logos wall presents wordmarks inline at consistent 60–80px height
- #ffa110 0%,
- recommend 150–200ms ease for hover/focus state transitions
