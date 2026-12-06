---
version: alpha
name: Spacex-Inspired-design-analysis
description: "航天工业风：，主色 #000000，正文色 #000000，标题字体 D-DIN-Bold, Arial Narrow, Arial, Verdana, sans-serif，卡片圆角 16px。"

colors:
  primary: "#000000"
  ink: "#000000"
  on-primary: "#ffffff"
  on-primary-mute: "#f0f0fa"
  canvas-night: "#000000"
  canvas-night-soft: "#0a0a0a"
  canvas-light: "#ffffff"
  canvas-cool: "#f0f0fa"
  hairline-on-dark: "#3a3a3f"
  hairline-on-light: "#e0e0e8"
  link-on-dark: "#ffffff"
  link-blue-fallback: "#0000ee"
  ink-mute: "#5a5a5f"

typography:
  display-xxl:
    fontFamily: "D-DIN-Bold, Arial Narrow, Arial, Verdana, sans-serif"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: 1.6px
  display-xl:
    fontFamily: "D-DIN-Bold, Arial Narrow, Arial, Verdana, sans-serif"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 1.2px
  display-lg:
    fontFamily: "D-DIN-Bold, Arial Narrow, Arial, Verdana, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0.96px
  body-lg:
    fontFamily: "D-DIN, Arial, Verdana, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0.32px
  body-md:
    fontFamily: "D-DIN, Arial, Verdana, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.32px
  button-cap:
    fontFamily: "D-DIN, Arial, Verdana, sans-serif"
    fontSize: 13.008px
    fontWeight: 700
    lineHeight: 0.94
    letterSpacing: 1.17px
  micro-cap:
    fontFamily: "D-DIN, Arial, Verdana, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 2.0
    letterSpacing: 0.96px
  caption:
    fontFamily: "D-DIN, Arial, Verdana, sans-serif"
    fontSize: 13.008px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 8px
  md: 16px
  pill: 32px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 18px
  xl: 24px
  xxl: 32px
  huge: 48px

components:
  button-ghost-on-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.pill}"
    padding: 18px 24px
  button-ghost-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.pill}"
    padding: 18px 24px
  button-filled-cool:
    backgroundColor: "{colors.canvas-cool}"
    textColor: "{colors.ink}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.pill}"
    padding: 18px 24px
  text-input:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 12px 16px
  card-photo-band:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  card-shop-product:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 16px
  nav-bar-overlay:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.xs}"
    padding: 24px 32px
  link-on-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.link-on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  link-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  footer-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 32px 24px
---

# 航天工业风 · Spacex-Inspired-design-analysis

**定位**：Single canvas: pure #000000；Display tier in uppercase D-DIN-Bold with；Full-bleed photography or autoplaying video

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 |  |
| ink | #000000 | Default text on light surfaces (shop site) |
| on-primary | #ffffff | Default text on dark canvas; the dominant text color across the… |
| on-primary-mute | #f0f0fa | Slightly cooled-white used for secondary text on dark surfaces |
| canvas-night | #000000 | Default marketing canvas |
| canvas-night-soft | #0a0a0a | Barely-lifted near-black for content sections that need a… |
| canvas-light | #ffffff | shop site's product surface |
| canvas-cool | #f0f0fa | pale cool-blue-white used as the secondary surface on the shop… |
| hairline-on-dark | #3a3a3f | 1px borders on dark surface chrome |
| hairline-on-light | #e0e0e8 | Borders on shop-site cards |
| link-on-dark | #ffffff | Underlined inline link on dark canvas |
| link-blue-fallback | #0000ee | browser default that appears in unstyled fallback contexts |
| ink-mute | #5a5a5f | Secondary text on light surfaces |

## 字体

字体族：D-DIN-Bold, Arial Narrow, Arial, Verdana, sans-serif、D-DIN, Arial, Verdana, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 80px | 700 | 0.95 | 1.6px | Hero headline (uppercase) |
| display-xl | 60px | 700 | 1.2 | 1.2px | Section opener (uppercase) |
| display-lg | 48px | 700 | 1.25 | 0.96px | Sub-section heading (uppercase) |
| body-lg | 16px | 400 | 1.7 | 0.32px | Marketing body lead |
| body-md | 16px | 400 | 1.5 | 0.32px | Default UI body |
| button-cap | 13.008px | 700 | 0.94 | 1.17px | All-caps button label |
| micro-cap | 12px | 400 | 2.0 | 0.96px | All-caps eyebrow / nav item |
| caption | 13.008px | 400 | 1.5 | 0 | Helper / footer text |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 18px / 24px / 32px / 48px

- Base unit: 8px (with denser sub-units 4 / 12 / 16 / 18 / 24).
- Tokens: 4px · 8px · 12px · 16px · 18px · 24px · 32px · 48px.
- Section padding: full-viewport bands on marketing — no internal padding above/below; the photograph IS the section. On the shop site, sections use 48–64px vertical padding.
- Shop product grid: 4-up at desktop, 2-up at tablet, 1-up at mobile.
- Type sits inside an inner ~1200px reading column centered horizontally over the full-bleed photograph.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Form inputs (shop site) |
| sm | 8px | Shop product card chrome, video frames |
| md | 16px | Larger surface chrome |
| pill | 32px | Ghost outlined pill CTAs (the brand's signature button shape) |
| full | 9999px | Circular play-button overlays on video frames |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat | Default — and the only level on marketing surfaces |
| 1 | Photographic — full-bleed image or video | The primary depth medium; photographs do all the lifting |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-ghost-on-dark | #000000 | #ffffff | 13.008px | 32px | 18px 24px | 1px solid #ffffff border | the universal CTA on marketing surfaces |
| button-ghost-on-light | #ffffff | #000000 | 13.008px | 32px | 18px 24px | 1px solid #000000 border | the same button on shop / light pages |
| button-filled-cool | #f0f0fa | #000000 | 13.008px | 32px | 18px 24px |  | fill variant on shop product cards |
| text-input | #ffffff | #000000 | 16px | 4px | 12px 16px | 1px #e0e0e8 border | form input on the shop site |
| card-photo-band | #000000 | #ffffff | 16px | 4px | 0px |  | full-bleed photographic band on marketing pages |
| card-shop-product | #ffffff | #000000 | 16px | 8px | 16px | 1px #e0e0e8 border | product card on the shop site |
| nav-bar-overlay | #000000 | #ffffff | 13.008px | 4px | 24px 32px |  | top nav across the marketing site |
| link-on-dark | #000000 | #ffffff | 16px | 4px | 0px |  | inline links on dark canvas |
| link-on-light | #ffffff | #000000 | 16px | 4px | 0px |  | inline links on light canvas |
| footer-dark | #000000 | #ffffff | 13.008px | 4px | 32px 24px |  | site-wide footer |

## 必须

- Use full-bleed photography or autoplaying video as the dominant decorative element on every…
- Render display tiers in uppercase D-DIN-Bold with positive 0.96–1.6px letter-spacing
- Use a single {button-ghost-on-dark} per band
- Pair every photograph with type that respects the imagery
- Keep nav overlay-style (transparent, white-on-image) on marketing pages

## 禁止

- Don't introduce brand accent colors
- Don't use drop shadows or gradient overlays on dark canvas
- Don't render display tiers in sentence-case or title-case
- Don't put filled buttons on marketing surfaces
- Don't use serif or humanist sans alternatives

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Wide | ≥ 1500px | Full hero photograph; max-content type column at 1200px |
| Desktop | 1280–1499px | Default desktop layout |
| Laptop | 961–1279px | Type column tightens; photo crops adjust |
| Tablet | 768–960px | Display drops 80 → 60px; nav compresses |
| Mobile | 600–767px | Display drops to 48px; ghost button retains pill shape |
| Small Mobile | < 600px | Display drops to 40px; nav becomes hamburger |

- Display sizes stair-step 80 → 60 → 48 → 40px through the breakpoints.
- Photography re-crops to focal subject on smaller widths (rocket centered, Mars landscape centered).
- Top nav collapses to hamburger below 768px; menu retains the dark overlay treatment.
- Shop product grid stair-steps 4-up → 2-up → 1-up.

## 其他参数

- Logo wordmark on the left at ~147×19px, nav items horizontal in caps, padding 24px 32px (24px 32px).
- Ghost pill buttons hit ≥ 50×50px due to the 18px vertical padding × 13px line-height.
- Form fields stay at the 44px minimum height.
