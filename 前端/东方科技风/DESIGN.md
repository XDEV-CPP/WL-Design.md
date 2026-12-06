---
version: alpha
name: MiniMax-design-analysis
description: "东方科技风：浅色界面，画布 #ffffff，主色 #0a0a0a，正文色 #0a0a0a，标题字体 DM Sans，卡片圆角 12px。"

colors:
  primary: "#0a0a0a"
  on-primary: "#ffffff"
  primary-soft: "#181e25"
  brand-coral: "#ff5530"
  brand-magenta: "#ea5ec1"
  brand-blue: "#1456f0"
  brand-blue-mid: "#3b82f6"
  brand-blue-deep: "#1d4ed8"
  brand-blue-700: "#17437d"
  brand-cyan: "#3daeff"
  brand-blue-200: "#bfdbfe"
  brand-purple: "#a855f7"
  canvas: "#ffffff"
  surface: "#f7f8fa"
  surface-soft: "#f2f3f5"
  hairline: "#e5e7eb"
  hairline-soft: "#eaecf0"
  ink: "#0a0a0a"
  ink-strong: "#000000"
  charcoal: "#222222"
  slate: "#45515e"
  steel: "#5f5f5f"
  stone: "#8e8e93"
  muted: "#a8aab2"
  success-bg: "#e8ffea"
  success-text: "#1ba673"
  on-dark: "#ffffff"
  footer-bg: "#0a0a0a"

typography:
  hero-display:
    fontFamily: DM Sans
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1.10
    letterSpacing: -2px
  display-lg:
    fontFamily: DM Sans
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.10
    letterSpacing: -1.5px
  heading-lg:
    fontFamily: DM Sans
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.20
    letterSpacing: -1px
  heading-md:
    fontFamily: DM Sans
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.5px
  heading-sm:
    fontFamily: DM Sans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.30
  card-title:
    fontFamily: DM Sans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.40
  subtitle:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.50
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.50
  body-md-bold:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.50
  body-sm:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
  body-sm-medium:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
  caption:
    fontFamily: DM Sans
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.70
  caption-bold:
    fontFamily: DM Sans
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.50
  micro:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.50
  button-md:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.40

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 20px
  xxxl: 24px
  hero: 32px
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
  section-lg: 80px
  hero: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "11px 24px"
  button-primary-pressed:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.on-primary}"
  button-primary-disabled:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.muted}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "11px 24px"
    border: "1px solid {colors.ink}"
  button-tertiary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: "11px 24px"
    border: "1px solid {colors.hairline}"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
    padding: "8px 0"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 36px
    border: "1px solid {colors.hairline}"
  product-card-coral:
    backgroundColor: "{colors.brand-coral}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.hero}"
    padding: "{spacing.xxl}"
  product-card-magenta:
    backgroundColor: "{colors.brand-magenta}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.hero}"
    padding: "{spacing.xxl}"
  product-card-blue:
    backgroundColor: "{colors.brand-blue}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.hero}"
    padding: "{spacing.xxl}"
  product-card-purple:
    backgroundColor: "{colors.brand-purple}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.hero}"
    padding: "{spacing.xxl}"
  product-card-photo:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.hero}"
    padding: "{spacing.xxl}"
  card-base:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  card-feature:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxl}"
  card-recommendation:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    border: "1px solid {colors.hairline}"
  promo-cta-card:
    backgroundColor: "{colors.brand-coral}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.hero}"
    padding: "{spacing.section}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    border: "1px solid {colors.hairline}"
    height: 40px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "2px solid {colors.brand-blue-deep}"
  text-input-error:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "1px solid #d45656"
  search-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: "{spacing.xs} {spacing.md}"
    height: 36px
    border: "1px solid {colors.hairline}"
  segmented-tab:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.button-md}"
    rounded: "0"
    padding: "{spacing.md} {spacing.lg}"
    border: "0 0 2px transparent solid"
  segmented-tab-active:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    border: "0 0 2px {colors.ink} solid"
  pill-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm-medium}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.md}"
    border: "1px solid {colors.hairline}"
  pill-tab-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    border: "1px solid {colors.primary}"
  badge-success:
    backgroundColor: "{colors.success-bg}"
    textColor: "{colors.success-text}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-new:
    backgroundColor: "{colors.brand-coral}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-beta:
    backgroundColor: "{colors.brand-blue-200}"
    textColor: "{colors.brand-blue-deep}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-code:
    backgroundColor: "{colors.brand-blue-200}"
    textColor: "{colors.brand-blue-deep}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 6px"
  promo-banner:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.lg}"
  data-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    border: "1px solid {colors.hairline}"
  data-table-header:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.steel}"
    typography: "{typography.caption-bold}"
    padding: "{spacing.sm} {spacing.md}"
  data-table-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: "{spacing.md}"
    border: "0 0 1px {colors.hairline-soft} solid"
  sidebar-nav-item:
    backgroundColor: "transparent"
    textColor: "{colors.charcoal}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.md}"
  sidebar-nav-item-active:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
  doc-toc-item:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xs} 0"
  ai-product-tile:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  footer-region:
    backgroundColor: "{colors.footer-bg}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section} {spacing.xxl}"
  footer-link:
    backgroundColor: "transparent"
    textColor: "{colors.muted}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xxs} 0"
  hero-band-marketing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.hero-display}"
    rounded: "{rounded.lg}"
    padding: "{spacing.hero}"
  product-matrix-grid:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.hero}"
    padding: "{spacing.xxl}"
  ai-product-matrix:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.xxxl}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  docs-prose-block:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.charcoal}"
    typography: "{typography.body-md}"
    padding: "{spacing.xxl}"
  models-comparison-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    border: "1px solid {colors.hairline}"
  testimonial-stat-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-lg}"
    padding: "{spacing.xl}"
---

# 东方科技风 · MiniMax-design-analysis

**定位**：Stark monochrome palette；Distinct product-color encoding: each model；DM Sans across the entire system; Inter as

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0a0a0a |  |
| on-primary | #ffffff | primary 上的文字 |
| primary-soft | #181e25 |  |
| brand-coral | #ff5530 | Signature high-impact accent |
| brand-magenta | #ea5ec1 | Secondary product-card identity (Music 2.6); used for… |
| brand-blue | #1456f0 | Hailuo video product identity; primary blue accent across the… |
| brand-blue-mid | #3b82f6 |  |
| brand-blue-deep | #1d4ed8 | Form-control activation, link emphasis |
| brand-blue-700 | #17437d | Documentation tag and reference text color |
| brand-cyan | #3daeff | Atmospheric blue for product gradients and decorative wash |
| brand-blue-200 | #bfdbfe | Code badges, info-tag backgrounds |
| brand-purple | #a855f7 | Speech 2.8 and minor purple-product identity; gradient mate for… |
| canvas | #ffffff | Primary page background and card surface |
| surface | #f7f8fa | Subtle section backgrounds, search-pill rest, sidebar-nav… |
| surface-soft | #f2f3f5 | Quieter section divisions |
| hairline | #e5e7eb | 1px input border and primary divider |
| hairline-soft | #eaecf0 | Quieter table-row divider and secondary section break |
| ink | #0a0a0a | Primary headline and CTA text |
| ink-strong | #000000 | Pure black used in promo banners and hero displays for maximum… |
| charcoal | #222222 | Body text on light surfaces |
| slate | #45515e | Secondary text, metadata |
| steel | #5f5f5f | Tertiary text, table headers, sidebar inactive items |
| stone | #8e8e93 | Muted captions and tab inactive labels |
| muted | #a8aab2 | Footer link text and de-emphasized labels |
| success-bg | #e8ffea | Pale-green wash for success badges and confirmations |
| success-text | #1ba673 | Deep-green ink for success badge labels |
| on-dark | #ffffff | dark 上的文字 |
| footer-bg | #0a0a0a |  |

## 字体

字体族：DM Sans

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 80px | 600 | 1.1 | -2px | Homepage hero ("MiniMax Music 2.6") |
| display-lg | 56px | 600 | 1.1 | -1.5px | Section openers, major page heroes |
| heading-lg | 40px | 600 | 1.2 | -1px | Sub-page headlines ("Token Plan", "Models Overview") |
| heading-md | 32px | 600 | 1.25 | -0.5px | Subsection headers ("Full-Stack Model Matrix") |
| heading-sm | 24px | 600 | 1.3 |  | Card titles, feature headers |
| card-title | 20px | 600 | 1.4 |  | Product-card titles, feature-tile headers |
| subtitle | 18px | 500 | 1.5 |  | Section subtitles, lead body |
| body-md | 16px | 400 | 1.5 |  | Primary body text |
| body-md-bold | 16px | 700 | 1.5 |  | Body emphasis |
| body-sm | 14px | 400 | 1.5 |  | Secondary body, table cells, navigation |
| body-sm-medium | 14px | 500 | 1.5 |  | Active sidebar nav, button labels |
| caption | 13px | 400 | 1.7 |  | Documentation captions, fine print |
| caption-bold | 13px | 600 | 1.5 |  | Badge labels, table-header text |
| micro | 12px | 400 | 1.5 |  | Footer microcopy, chip labels |
| button-md | 14px | 600 | 1.4 |  | Pill button labels |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px / 80px / 96px

- Base unit: 4px (8px primary increment).
- Tokens: 4px (4px) · 8px (8px) · 12px (12px) · 16px (16px) · 20px (20px) · 24px (24px) · 32px (32px) · 40px (40px) · 48px (48px) · 64px (64px) · 80px (80px) · 96px (96px).
- Section rhythm: Marketing pages separate at 96px (96px) above-fold, then 80px (80px) below; documentation tightens to 64px (64px); table rows compress to 16px (16px).
- Card internal padding: Vibrant product cards use 32px (32px); documentation cards use 20px–24px (20–24px); promo strips expand to 64px (64px).
- Marketing pages use a 1280px max-width with 32px gutters.
- Homepage product matrix renders as a 4-column row of 32px-rounded gradient cards, each ~280–320px wide.
- AI Product Matrix below uses a 4-column grid with 16px-rounded white cards.
- Documentation surfaces use a 3-column layout: left sidebar nav (~220px), center prose body (~720px max-width), right TOC (~180px). Sidebar persists on desktop; collapses to drawer below 1024px.
- Token Plan / pricing pages use 2-column tabs above a 3-column tier card grid.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Code chips, micro-controls |
| sm | 6px | Compact controls, table cells |
| md | 8px | Inputs, secondary buttons, search pill |
| lg | 12px | Documentation cards, recommendation tiles |
| xl | 16px | Standard feature cards, AI product tiles |
| xxl | 20px | Larger feature panels |
| xxxl | 24px | AI product tile feature variants |
| hero | 32px | Vibrant gradient product cards, promo CTA strip |
| full | 9999px | All buttons, all pill tabs, badges |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow; `#e5e7eb` border | Default cards, table rows, form inputs |
| 1 (subtle) | `rgba(0, 0, 0, 0.04) 0px 1px 2px 0px` | Card-recommendation, hover-elevated tiles |
| 2 (card) | `rgba(0, 0, 0, 0.08) 0px 4px 6px 0px` | Standard feature cards, dropdowns |
| 3 (atmospheric) | `rgba(0, 0, 0, 0.08) 0px 22px 0px` | Diffuse glow on featured product cards |
| 4 (modal) | `rgba(36, 36, 36, 0.08) 0px 12px 16px -4px` | Modals, confirmation dialogs, sticky panels |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0a0a0a | #ffffff | 14px | 9999px | 11px 24px |  | Black pill primary CTA, the dominant action across all surfaces |
| button-primary-pressed | #222222 | #ffffff |  |  |  |  | 按下态 |
| button-primary-disabled | #e5e7eb | #a8aab2 |  |  |  |  | 禁用态 |
| button-secondary | transparent | #0a0a0a | 14px | 9999px | 11px 24px |  | Outlined pill secondary action, paired with primary in dual-CTA hero… |
| button-tertiary | #ffffff | #0a0a0a | 14px | 9999px | 11px 24px |  | White-fill quieter pill, used for tertiary nav and informational CTAs |
| button-link | transparent | #0a0a0a | 14px |  | 8px 0 |  | Inline text link styled as a subtle button |
| button-icon-circular | #ffffff | #0a0a0a |  | 9999px |  |  | 36×36px circular utility button (carousel arrows, share, copy) |
| product-card-coral | #ff5530 | #ffffff |  | 32px | 32px |  | M2.7 / Token Plan signature card |
| product-card-magenta | #ea5ec1 | #ffffff |  | 32px | 32px |  | Music 2.6 product showcase |
| product-card-blue | #1456f0 | #ffffff |  | 32px | 32px |  | Hailuo Video product showcase |
| product-card-purple | #a855f7 | #ffffff |  | 32px | 32px |  | Speech 2.8 / variant product showcase |
| product-card-photo | #0a0a0a | #ffffff |  | 32px | 32px |  | Dark portrait product card (homepage S2 placement, video-emotion… |
| card-base | #ffffff |  |  | 16px | 24px |  | Standard documentation/feature card |
| card-feature | #f7f8fa |  |  | 16px | 32px |  | Quieter feature panel on light gray |
| card-recommendation | #ffffff |  |  | 12px | 20px |  | "Recommended Reading" tile in documentation footer |
| promo-cta-card | #ff5530 | #ffffff |  | 32px | 64px |  | Bright orange "Refunds of 10%..." promo strip with embedded CTA pill |
| text-input | #ffffff | #0a0a0a | 16px | 8px | 12px 16px |  | Standard text field |
| text-input-focused | #ffffff | #0a0a0a |  |  |  |  | Activated state |
| text-input-error | #ffffff | #0a0a0a |  |  |  |  | Validation error state |
| search-pill | #f7f8fa | #5f5f5f | 14px | 8px | 8px 16px | 36px, border | Documentation top-bar search field |
| segmented-tab | transparent | #5f5f5f | 14px | 0 | 16px 20px |  |  |
| segmented-tab-active | transparent | #0a0a0a | 14px |  |  |  |  |
| pill-tab | #ffffff | #5f5f5f | 14px | 9999px | 8px 16px |  |  |
| pill-tab-active | #0a0a0a | #ffffff |  | 9999px |  |  |  |
| badge-success | #e8ffea | #1ba673 | 13px | 9999px | 4px 10px |  | Pale-green confirmation badge ("Available", "Active") |
| badge-new | #ff5530 | #ffffff | 13px | 9999px | 4px 10px |  | Coral "NEW" / "Live" pill for fresh releases |
| badge-beta | #bfdbfe | #1d4ed8 | 13px | 9999px | 4px 10px |  | Pale-blue "BETA" / informational pill |
| badge-code | #bfdbfe | #1d4ed8 | 13px | 6px | 2px 6px |  | Inline code-style chip ("Code", "API") |
| promo-banner | #0a0a0a | #ffffff | 14px |  | 12px 20px |  | Sticky black promotional strip ABOVE the top nav ("Invite & Earn —… |
| data-table | #ffffff | #0a0a0a | 14px | 8px |  |  | Documentation models comparison table |
| data-table-header | #f7f8fa | #5f5f5f | 13px |  | 12px 16px |  | Top header row of the data table |
| data-table-row | #ffffff | #0a0a0a | 14px |  | 16px |  | Body rows |
| sidebar-nav-item | transparent | #222222 | 14px | 6px | 8px 16px |  |  |
| sidebar-nav-item-active | #f7f8fa | #0a0a0a | 14px |  |  |  |  |
| doc-toc-item | transparent | #5f5f5f | 14px |  | 8px 0 |  | Right-rail table-of-contents links |
| ai-product-tile | #ffffff |  |  | 24px | 24px |  | White card in the AI Product Matrix grid (Agent, Hailuo Video… |
| footer-region | #0a0a0a | #ffffff | 14px |  | 64px 32px |  | Dense black-canvas multi-column footer |
| footer-link | transparent | #a8aab2 | 14px |  | 4px 0 |  | Individual link entry inside the footer column |
| hero-band-marketing | #ffffff | #0a0a0a | 80px | 12px | 96px |  | Centered hero with massive 80px display + dual-CTA pair |
| product-matrix-grid | #ffffff |  |  | 32px | 32px |  | 4-column horizontal scroll of vibrant gradient product cards… |
| ai-product-matrix | #ffffff |  |  | 24px | 24px |  | 4-column grid of white product tiles below the vibrant matrix (Agent… |
| docs-prose-block | #ffffff | #222222 | 16px |  | 32px |  | Documentation main content area |
| models-comparison-table | #ffffff | #0a0a0a | 14px | 8px |  |  | Documentation table comparing model sizes and features |
| testimonial-stat-row | #ffffff | #0a0a0a | 40px |  | 24px |  | Stats strip ("214,000+ Enterprise Clients & Developers", "0+… |

## 必须

- Use #0a0a0a (black) as the dominant CTA
- Reserve product brand colors (#ff5530, #ea5ec1, #1456f0…
- Pair 32px (32px) gradient cards with 16px (16px) white cards in the same viewport
- Apply 9999px to every button, every pill tab, every badge
- Use 80px (80px) with -2px letter-spacing for hero displays
- Treat each model/product line as a distinct color identity

## 禁止

- Don't use brand-coral or brand-magenta on body text or large surfaces
- Don't soften corners on buttons (anything less than 9999px); the pill is a brand signature
- Don't introduce a second display typeface; DM Sans handles every role
- Don't reduce hero leading below 1.10
- Don't apply heavy shadows on white cards; flat-with-borders is the documentation default
- Don't put gradient backgrounds on standard buttons; gradients are reserved for product-card…

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile (small) | < 480px | Single column. Hero drops to 40px. Pill nav collapses to hamburger. Product matrix horizontal-scroll. Footer 1-column accordion. |
| Mobile (large) | 480 – 767px | Same as small but AI product matrix renders 2-up. |
| Tablet | 768 – 1023px | 2-column AI product matrix. Pill-tab nav returns. Documentation sidebar collapses to drawer. |
| Desktop | 1024 – 1279px | Full 4-column product matrix; 3-column docs grid (sidebar / body / TOC). |
| Wide Desktop | ≥ 1280px | Wider hero gutters, larger product photography, fixed 220px sidebar. |

- Promo banner stays full-width; collapses to single line at < 480px with truncation.
- Top nav below 1024px collapses to hamburger; horizontal links move into drawer.
- Documentation grid: 3-column desktop → sidebar-drawer at < 1024px → single-column with collapsible sidebar at < 768px.
- Product matrix: 4-column desktop → horizontal-scroll at < 1024px (carousel-style with snap points).
- AI Product Matrix: 4-column → 2-column at tablet → 1-column at mobile.
- Hero typography: 80px (80px) → 56px at < 1024px → 40px at < 768px → 32px at < 480px.

## 其他参数

- Brand-tinted shadows (rgba(44, 30, 116, 0.16) 0px 15px) appear under purple-themed cards for subtle ambient lift.
- Below the wordmark: thin tagline in 14px 80% white opacity.
- Card heights are uniform (~360–400px)
- Top: 100px-tall illustration zone (often line-art icon or 3D mark).
- Pill buttons render at 38–40px effective height — bumps to 44px on mobile via padding override.
- recommend 150–200ms ease for hover/focus state transitions.
