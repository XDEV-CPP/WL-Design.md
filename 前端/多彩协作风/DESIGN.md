---
version: alpha
name: Slacc-Inspired-design-analysis
description: "多彩协作风：浅色界面，画布 #ffffff，主色 #4a154b，正文色 #1d1d1d，标题字体 Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif，卡片圆角 12px。"

colors:
  primary: "#4a154b"
  primary-deep: "#481a54"
  primary-press: "#611f69"
  primary-tint: "#592466"
  on-primary: "#ffffff"
  ink: "#1d1d1d"
  ink-mute: "#696969"
  link-blue: "#1264a3"
  link-hover: "#3860be"
  canvas: "#ffffff"
  canvas-cream: "#f4ede4"
  canvas-lavender: "#f9f0ff"
  surface-elev: "#ffffff"
  surface-aubergine: "#4a154b"
  hairline: "#e6e6e6"
  hairline-strong: "#000000"
  semantic-error: "#cc4117"
  semantic-success: "#007a5a"
  on-aubergine-mute: "#d9bdde"

typography:
  display-xxl:
    fontFamily: "Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.768px
  display-xl:
    fontFamily: "Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 58px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.464px
  display-lg:
    fontFamily: "Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 50px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.6px
  display-md:
    fontFamily: "Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: -0.256px
  heading-lg:
    fontFamily: "Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.33
    letterSpacing: -0.096px
  heading-md:
    fontFamily: "Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  heading-sm:
    fontFamily: "Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.56
    letterSpacing: -0.0216px
  body-lg:
    fontFamily: "Salesforce-Sans, system-ui, -apple-system, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: -0.0216px
  body-md:
    fontFamily: "Salesforce-Sans, system-ui, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body-strong:
    fontFamily: "Salesforce-Sans, system-ui, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0.16px
  button-lg:
    fontFamily: "Salesforce-Sans, system-ui, -apple-system, sans-serif"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0
  button-md:
    fontFamily: "Salesforce-Sans, system-ui, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.38
    letterSpacing: 0.2px
  button-cap:
    fontFamily: "Salesforce-Sans, system-ui, -apple-system, sans-serif"
    fontSize: 14.4px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0.144px
  caption:
    fontFamily: "Salesforce-Sans, system-ui, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0.1px
  micro-cap:
    fontFamily: "Salesforce-Sans, system-ui, -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0.96px

rounded:
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 48px
  pill: 90px

spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  xxl: 24px
  huge: 28px

components:
  button-primary-pill:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 14px 28px
  button-primary-pill-pressed:
    backgroundColor: "{colors.primary-press}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 14px 28px
  button-secondary-pill:
    backgroundColor: "{colors.canvas-lavender}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 10px 30px
  button-outline-aubergine:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 14px 28px
  button-outline-on-aubergine:
    backgroundColor: "{colors.surface-aubergine}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 14px 28px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 10px 12px
  pill-cap-shade:
    backgroundColor: "{colors.canvas-cream}"
    textColor: "{colors.ink}"
    typography: "{typography.micro-cap}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  card-pricing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  card-pricing-featured:
    backgroundColor: "{colors.surface-aubergine}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  card-feature-cream:
    backgroundColor: "{colors.canvas-cream}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  card-aubergine-band:
    backgroundColor: "{colors.surface-aubergine}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.xl}"
    padding: 48px
  card-stat:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.display-lg}"
    rounded: "{rounded.xl}"
    padding: 32px
  nav-bar-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 16px 24px
  link-on-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.link-blue}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  link-on-aubergine:
    backgroundColor: "{colors.surface-aubergine}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  footer-aubergine:
    backgroundColor: "{colors.surface-aubergine}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 32px 24px
---

# 多彩协作风 · Slacc-Inspired-design-analysis

**定位**：Single aubergine primary reused across；Cream-lavender hero canvas with diffused；Pill buttons at 90px with

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #4a154b | brand's primary surface and CTA color |
| primary-deep | #481a54 | near-identical sibling of #4a154b extracted from a… |
| primary-press | #611f69 | Pressed-state lift of the primary, slightly lighter and warmer |
| primary-tint | #592466 | Border accent on aubergine-on-aubergine surfaces |
| on-primary | #ffffff | Text on aubergine surfaces and filled CTAs |
| ink | #1d1d1d | Primary body text on light surfaces |
| ink-mute | #696969 | Secondary text, captions, helper copy |
| link-blue | #1264a3 | Inline link color |
| link-hover | #3860be | more saturated blue used on link hover state |
| canvas | #ffffff | Default content surface |
| canvas-cream | #f4ede4 | Warm off-white used on hero gradients and feature bands |
| canvas-lavender | #f9f0ff | Pale lavender tint used as the secondary-button surface and as… |
| surface-elev | #ffffff |  |
| surface-aubergine | #4a154b | primary aubergine reused as a surface |
| hairline | #e6e6e6 | 1px borders on cards and table dividers |
| hairline-strong | #000000 |  |
| semantic-error | #cc4117 | Form error and destructive-action color |
| semantic-success | #007a5a | Inline success indicators |
| on-aubergine-mute | #d9bdde | Secondary text on aubergine surfaces |

## 字体

字体族：Salesforce-Avant-Garde, system-ui, -apple-system, BlinkMacSystemFont, sans-serif、Salesforce-Sans, system-ui, -apple-system, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 64px | 700 | 1.12 | -0.768px | Marketing hero headline |
| display-xl | 58px | 600 | 1.25 | -0.464px | Section openers |
| display-lg | 50px | 700 | 1.12 | -0.6px | Statistics callouts |
| display-md | 32px | 700 | 1.25 | -0.256px | Card / feature titles |
| heading-lg | 24px | 700 | 1.33 | -0.096px | Pricing tier names |
| heading-md | 22px | 600 | 1.4 | 0 | Sub-section heading |
| heading-sm | 18px | 600 | 1.56 | -0.0216px | Compact card title |
| body-lg | 18px | 400 | 1.55 | -0.0216px | Marketing body lead |
| body-md | 16px | 400 | 1.55 | 0 | Default UI body |
| body-strong | 16px | 700 | 1.5 | 0.16px | Emphasized body |
| button-lg | 18px | 700 | 1.0 | 0 | Hero pill button label |
| button-md | 16px | 700 | 1.38 | 0.2px | Standard pill button label |
| button-cap | 14.4px | 700 | 1.0 | 0.144px | Compact pill label |
| caption | 14px | 400 | 1.43 | 0.1px | Helper, footnote |
| micro-cap | 12px | 700 | 1.0 | 0.96px | All-caps eyebrow |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 28px

- Base unit: 8px (with 4 / 12 / 16 / 20 / 24 / 28 sub-tokens for fine vertical rhythm).
- Tokens: 4px · 8px · 12px · 16px · 20px · 24px · 28px.
- Section padding: 64–96px on marketing surfaces; tightens to 48px on transactional pages.
- Card internal padding: 32px on pricing cards; 48px on aubergine band cards.
- Marketing pages center in a ~1240px container with edge-bleeding pastel-mesh gradients escaping the container.
- Pricing collapses 4-up → 2-up → 1-up at 992 / 768 breakpoints.
- Statistics row: 3-column grid with massive 50px aubergine display numerals.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | Hairline tags, status pills (rare) |
| sm | 4px | Form inputs |
| md | 8px | Compact card chrome, video frames |
| lg | 12px | Mid-size cards, secondary surface |
| xl | 16px | Pricing cards, feature cards |
| xxl | 48px | Stat badge backdrops |
| pill | 90px | All buttons |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat | Default surface |
| 1 | `box-shadow: rgba(0,0,0,0.1) 0 5px 20px 0` | Floating buttons on hero |
| 2 | `box-shadow: rgba(0,0,0,0.1) 0 0 32px 0` | Product UI mockup composites |
| 3 | `box-shadow: rgba(0,0,0,0.2) 0 1px 10px 0` | Toast / notification chrome |
| 4 | `box-shadow: rgb(97,31,105) 0 0 0 1px inset` | Aubergine inset border (button focus, special chrome) |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary-pill | #4a154b | #ffffff | 16px | 90px | 14px 28px |  | the dominant CTA system-wide |
| button-primary-pill-pressed | #611f69 | #ffffff | 16px | 90px | 14px 28px |  | 按下态 |
| button-secondary-pill | #f9f0ff | #1d1d1d | 16px | 90px | 10px 30px |  | the soft lavender alternative |
| button-outline-aubergine | #ffffff | #4a154b | 16px | 90px | 14px 28px | 2px solid #4a154b border | outline variant on white surfaces |
| button-outline-on-aubergine | #4a154b | #ffffff | 16px | 90px | 14px 28px | 2px solid #ffffff border | outline on aubergine canvas |
| text-input | #ffffff | #1d1d1d | 16px | 4px | 10px 12px | 1px #e6e6e6 border | standard form field |
| pill-cap-shade | #f4ede4 | #1d1d1d | 12px | 90px | 4px 12px |  | small all-caps pill used as eyebrow above pricing-tier titles |
| card-pricing | #ffffff | #1d1d1d | 16px | 16px | 32px | 1px #e6e6e6 border | standard pricing tier card |
| card-pricing-featured | #4a154b | #ffffff | 16px | 16px | 32px |  | the inverted aubergine featured tier |
| card-feature-cream | #f4ede4 | #1d1d1d | 16px | 16px | 32px |  | feature explanation card on the cream track |
| card-aubergine-band | #4a154b | #ffffff | 18px | 16px | 48px |  | large horizontal band card with aubergine fill, often containing the… |
| card-stat | #ffffff | #4a154b | 50px | 16px | 32px |  | statistics callout card |
| nav-bar-light | #ffffff | #1d1d1d | 16px | 2px | 16px 24px |  | top nav across all marketing pages |
| link-on-light | #ffffff | #1264a3 | 16px | 2px | 0px |  | inline links in body copy on light surfaces |
| link-on-aubergine | #4a154b | #ffffff | 16px | 2px | 0px |  | links inside aubergine surfaces |
| footer-aubergine | #4a154b | #ffffff | 14px | 2px | 32px 24px |  | site-wide footer |

## 必须

- Reserve #4a154b aubergine for filled CTAs, the featured pricing tier, and the closing…
- Use 90px (90px) for every button across the system
- Pair display tiers with negative letter-spacing (-0.768px at 64px); the proprietary face needs the…
- Compose hero bands with pastel-mesh gradient backdrop + floating product UI mockup; the gradient is…
- Use #1264a3 for inline links

## 禁止

- Don't add a third accent color to the system
- Don't shrink button padding below 14px 28px
- Don't render display tiers at default tracking (0)
- Don't put product UI screenshots inside cards
- Don't use aubergine for body text
- Don't replace the pill shape with a square button anywhere

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Wide | ≥ 1440px | Full-bleed pastel-mesh hero; pricing 4-up |
| Desktop | 1024–1440px | Default content max-width; pricing 4-up |
| Tablet | 768–1023px | Pricing 2-up; product UI mockups crop to focal panel |
| Mobile | < 768px | Pricing 1-up; hamburger nav; display-xxl drops 64 → 40px |

- Display tiers stair-step 64 → 50 → 32 → 28 → 24 across breakpoints.
- Pastel-mesh gradients re-tile on mobile to prevent the wash from disappearing entirely.
- Floating product UI mockups crop to the most actionable inner panel on mobile.
- Pricing tiers stair-step 4 → 2 → 1; aubergine featured tier stays distinguished.
- Top nav collapses to hamburger below 768px; menu inherits canvas color.

## 其他参数

- Statistics cards rendered in massive aubergine display type (90% / 43 / 87%) on white — quantitative emphasis through
- The band height is generous (~480–600px on desktop) and reads as the page's signature.
- Form fields stay at the 44px minimum height.
