---
version: alpha
name: Intercom-design-analysis
description: "柔和企业风：浅色界面，画布 #f5f1ec，主色 #111111，正文色 #111111，标题字体 Saans，卡片圆角 12px。"

colors:
  primary: "#111111"
  on-primary: "#ffffff"
  ink: "#111111"
  ink-muted: "#626260"
  ink-subtle: "#7b7b78"
  ink-tertiary: "#9c9fa5"
  canvas: "#f5f1ec"
  surface-1: "#ffffff"
  surface-2: "#ebe7e1"
  inverse-canvas: "#000000"
  inverse-surface-1: "#313130"
  inverse-ink: "#ffffff"
  inverse-ink-muted: "#9c9fa5"
  hairline: "#d3cec6"
  hairline-soft: "#ebe7e1"
  fin-orange: "#ff5600"
  report-orange: "#fe4c02"
  report-blue: "#65b5ff"
  report-green: "#0bdf50"
  report-pink: "#ff2067"
  report-lime: "#b3e01c"
  report-cyan: "#03b2cb"
  brand-blue: "#0007cb"
  semantic-error: "#c41c1c"
  semantic-success: "#0bdf50"

typography:
  display-xl:
    fontFamily: Saans
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -2.0px
  display-lg:
    fontFamily: Saans
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.10
    letterSpacing: -1.4px
  display-md:
    fontFamily: Saans
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.8px
  headline:
    fontFamily: Saans
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.5px
  card-title:
    fontFamily: Saans
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: -0.3px
  subhead:
    fontFamily: Saans
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.40
    letterSpacing: -0.2px
  body-lg:
    fontFamily: Saans
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: -0.1px
  body:
    fontFamily: Saans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0
  body-sm:
    fontFamily: Saans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0
  caption:
    fontFamily: Saans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.40
    letterSpacing: 0
  button:
    fontFamily: Saans
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: 0
  eyebrow:
    fontFamily: Saans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.30
    letterSpacing: 0
  mono:
    fontFamily: SaansMono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 24px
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
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  button-primary-pressed:
    backgroundColor: "{colors.inverse-canvas}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  button-tertiary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  button-fin:
    backgroundColor: "{colors.fin-orange}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  pricing-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-card-featured:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  feature-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  product-mockup-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xl}"
    padding: 24px
  testimonial-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  customer-logo-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 16px
  text-input:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 10px 14px
  text-input-focused:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 10px 14px
  pricing-tab-default:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  pricing-tab-selected:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 24px
  cta-banner:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.headline}"
    rounded: "{rounded.lg}"
    padding: 48px
  startup-discount-card:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 32px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    height: 56px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 64px 32px
---

# 柔和企业风 · Intercom-design-analysis

**定位**：Cream canvas is the brand's defining surface；Product-screenshot-led page rhythm: every；Saans proprietary sans-serif carries the

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #111111 |  |
| on-primary | #ffffff | Text on charcoal CTAs; canvas of floating cards |
| ink | #111111 | system primary surface |
| ink-muted | #626260 | meta info, deselected pricing tabs |
| ink-subtle | #7b7b78 | footer columns, helper text |
| ink-tertiary | #9c9fa5 | disabled, footnotes |
| canvas | #f5f1ec | Default page background |
| surface-1 | #ffffff | used for floating cards (pricing, feature, product-mockup) |
| surface-2 | #ebe7e1 | startup-discount banner, alt-row stripes |
| inverse-canvas | #000000 | Pure black |
| inverse-surface-1 | #313130 | hovered footer items in dark contexts |
| inverse-ink | #ffffff | White on black |
| inverse-ink-muted | #9c9fa5 | Light gray on black |
| hairline | #d3cec6 | 1px borders on cards |
| hairline-soft | #ebe7e1 | Even softer dividers between FAQ rows and footer columns |
| fin-orange | #ff5600 | AI-product accent |
| report-orange | #fe4c02 | slightly different orange used inside the report / analytics… |
| report-blue | #65b5ff | Analytics chart blue |
| report-green | #0bdf50 |  |
| report-pink | #ff2067 | Analytics chart pink |
| report-lime | #b3e01c | Analytics chart lime |
| report-cyan | #03b2cb | Phone country selector accent |
| brand-blue | #0007cb | Saturated brand blue () |
| semantic-error | #c41c1c | Form validation, destructive states |
| semantic-success | #0bdf50 | Positive states (also #0bdf50) |

## 字体

字体族：Saans、SaansMono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 72px | 500 | 1.05 | -2.0px | Largest hero headline |
| display-lg | 56px | 500 | 1.1 | -1.4px | Section opener headlines |
| display-md | 40px | 500 | 1.15 | -0.8px | Sub-section headlines |
| headline | 28px | 500 | 1.2 | -0.5px | Pricing tier titles, CTA banner |
| card-title | 22px | 500 | 1.25 | -0.3px | Card title, feature card |
| subhead | 20px | 400 | 1.4 | -0.2px | Lead body, intro paragraphs |
| body-lg | 18px | 400 | 1.5 | -0.1px | Hero subhead, lead paragraphs |
| body | 16px | 400 | 1.5 | 0 | Default body |
| body-sm | 14px | 400 | 1.5 | 0 | Card body, footer |
| caption | 12px | 400 | 1.4 | 0 | Captions, meta |
| button | 15px | 500 | 1.2 | 0 | Pill / square button labels |
| eyebrow | 14px | 500 | 1.3 | 0 | Section eyebrow (sentence case) |
| mono | 13px | 400 | 1.5 | 0 | SaansMono for code in mockups |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 8px.
- Card interior padding: 24px on pricing/feature cards; 32px on testimonial/discount cards; 48px on CTA banners.
- Pill button padding: 10px vertical · 18px horizontal.
- Max content width sits around 1280px.
- Card grids are 3-up at desktop, 2-up at tablet, 1-up at mobile.
- Pricing tier grid is 3-up; comparison strip below shows checkmarks per tier.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Small chips, badges |
| sm | 6px | Inline tags |
| md | 8px | All buttons, form inputs |
| lg | 12px | Pricing cards, feature cards, FAQ rows |
| xl | 16px | Product mockup cards |
| xxl | 24px | Oversized CTA banners |
| pill | 9999px | Tab toggles |
| full | 9999px | Avatar circles |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow, no border | Default for body type, hero text, footer |
| 1 (lift on cream) | `#ffffff` white background on `#f5f1ec` cream | Pricing cards, feature cards, product mockups |
| 2 (hairline lift) | `#ffffff` + 1px `#d3cec6` border | Floating tiles with extra definition |
| 3 (deep accent) | `#000000` true black | Quote / testimonial callout strip |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #111111 | #ffffff | 15px | 8px | 10px 18px |  | The default primary CTA across all pages |
| button-primary-pressed | #000000 | #ffffff | 15px | 8px |  |  | 按下态 |
| button-secondary | #ffffff | #111111 | 15px | 8px | 10px 18px | 1px #d3cec6 border | Used for secondary CTAs |
| button-tertiary | #f5f1ec | #111111 | 15px | 8px | 10px 18px |  | Plain text button |
| button-fin | #ff5600 | #ffffff | 15px | 8px | 10px 18px |  | Fin Orange CTA — reserved for Fin AI product CTAs |
| pricing-card | #ffffff | #111111 | 16px | 12px | 24px |  | Each tier on `/pricing` |
| pricing-card-featured | #111111 | #ffffff | 16px | 12px | 24px |  | Featured / recommended tier — inverts to charcoal |
| feature-card | #ffffff | #111111 | 16px | 12px | 24px |  | Generic feature highlight |
| product-mockup-card | #ffffff | #111111 | 16px | 16px | 24px |  | The dominant card type — frames a high-fidelity product UI screenshot |
| testimonial-card | #ffffff | #111111 | 18px | 12px | 32px |  | Customer quote with avatar + name + company |
| customer-logo-tile | #f5f1ec | #626260 | 12px | 4px | 16px |  | Small tile in the customer marquee |
| text-input | #ffffff | #111111 | 16px | 8px | 10px 14px |  | 输入框 |
| text-input-focused | #ffffff | #111111 | 16px | 8px | 10px 14px |  | 聚焦态 |
| pricing-tab-default | #f5f1ec | #626260 | 15px | 9999px | 8px 16px |  | 默认态 |
| pricing-tab-selected | #ffffff | #111111 | 15px | 9999px | 8px 16px |  | 选中态 |
| faq-row | #f5f1ec | #111111 | 16px | 8px | 24px |  | Expandable accordion row in the pricing FAQ |
| cta-banner | #ffffff | #111111 | 28px | 12px | 48px |  | Closing CTA panel near page bottom |
| startup-discount-card | #ebe7e1 | #111111 | 16px | 12px | 32px |  | The "Startups get 90% off" tinted card |
| top-nav | #f5f1ec | #111111 | 14px | 4px | 56px |  | Sticky cream bar with the Intercom wordmark left, nav links centered… |
| footer | #f5f1ec | #626260 | 12px | 4px | 64px 32px |  | Dense link grid on `#f5f1ec` cream with the Intercom wordmark… |

## 必须

- Reserve #f5f1ec cream as the system's anchor surface
- Lift cards from cream onto white (#ffffff) for hierarchy
- Use button-fin Fin Orange ONLY on Fin AI product CTAs and Fin badges
- Pair Saans display at weight 500 with body at 400
- Use product UI screenshots as the protagonist of every section
- Use 12px for cards and 16px for product mockup tiles
- Apply negative tracking proportionally to display sizes

## 禁止

- Don't use pure white as the canvas
- Don't use Fin Orange as a section background or as a generic primary CTA
- Don't add drop shadows to floating cards
- Don't introduce a second display family
- Don't pill-round CTAs
- Don't write all-caps tracked eyebrows
- Don't promote the report palette colors to brand-level surfaces
- Don't combine charcoal CTAs and Fin Orange CTAs in the same viewport

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop-XL | 1440px | Default desktop layout |
| Desktop | 1280px | Card grid 3-up maintained |
| Tablet | 1024px | Card grid 3-up → 2-up |
| Mobile-Lg | 768px | Pricing comparison becomes accordion; nav hamburger |
| Mobile | 480px | Single-column; display-xl scales 72px → ~32px |

- Top nav: links collapse to hamburger below 768px; primary CTA stays visible.
- Card grids: 3-up → 2-up at 1024px → 1-up below 768px.
- Pricing comparison: collapses into per-tier accordion below 768px.
- Display type: 72px scales toward 40px on mobile.

## 其他参数

- 2.0px at 72px (≈3% of size), down to 0 on body.
- Form inputs hold ≥44px tap target on touch.
