---
version: alpha
name: IBM-design-analysis
description: "企业智慧风：浅色界面，画布 #ffffff，主色 #0f62fe，正文色 #161616，标题字体 IBM Plex Sans，卡片圆角 8px。"

colors:
  primary: "#0f62fe"
  on-primary: "#ffffff"
  ink: "#161616"
  ink-muted: "#525252"
  ink-subtle: "#8c8c8c"
  canvas: "#ffffff"
  surface-1: "#f4f4f4"
  surface-2: "#e0e0e0"
  inverse-canvas: "#161616"
  inverse-surface-1: "#262626"
  inverse-ink: "#ffffff"
  inverse-ink-muted: "#c6c6c6"
  hairline: "#e0e0e0"
  hairline-strong: "#161616"
  blue-60: "#0043ce"
  blue-80: "#002d9c"
  blue-hover: "#0050e6"
  semantic-success: "#24a148"
  semantic-warning: "#f1c21b"
  semantic-error: "#da1e28"
  semantic-info: "#0f62fe"

typography:
  display-xl:
    fontFamily: IBM Plex Sans
    fontSize: 76px
    fontWeight: 300
    lineHeight: 1.17
    letterSpacing: -0.5px
  display-lg:
    fontFamily: IBM Plex Sans
    fontSize: 60px
    fontWeight: 300
    lineHeight: 1.17
    letterSpacing: -0.4px
  display-md:
    fontFamily: IBM Plex Sans
    fontSize: 42px
    fontWeight: 300
    lineHeight: 1.20
    letterSpacing: 0
  headline:
    fontFamily: IBM Plex Sans
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0
  card-title:
    fontFamily: IBM Plex Sans
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: 0
  subhead:
    fontFamily: IBM Plex Sans
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.40
    letterSpacing: 0
  body-lg:
    fontFamily: IBM Plex Sans
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0
  body:
    fontFamily: IBM Plex Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0.16px
  body-sm:
    fontFamily: IBM Plex Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.29
    letterSpacing: 0.16px
  body-emphasis:
    fontFamily: IBM Plex Sans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.29
    letterSpacing: 0.16px
  caption:
    fontFamily: IBM Plex Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: 0.32px
  button:
    fontFamily: IBM Plex Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.29
    letterSpacing: 0.16px
  eyebrow:
    fontFamily: IBM Plex Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.29
    letterSpacing: 0.16px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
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
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  button-primary-pressed:
    backgroundColor: "{colors.blue-80}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
  button-secondary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  button-tertiary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  button-ghost:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  button-danger:
    backgroundColor: "{colors.semantic-error}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 12px 16px
  feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 24px
  feature-card-elevated:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 24px
  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 32px
  hero-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    rounded: "{rounded.none}"
    padding: 48px
  cta-banner:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.headline}"
    rounded: "{rounded.none}"
    padding: 48px
  text-input:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 11px 16px
  text-input-focused:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 11px 16px
  text-input-error:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 11px 16px
  newsletter-input:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 11px 16px
  product-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 16px 20px
  product-tab-selected:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-emphasis}"
    rounded: "{rounded.none}"
    padding: 16px 20px
  resource-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 16px
  customer-logo-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
    padding: 24px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    height: 48px
  utility-bar:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
    height: 32px
  footer:
    backgroundColor: "{colors.inverse-canvas}"
    textColor: "{colors.inverse-ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 32px
---

# 企业智慧风 · IBM-design-analysis

**定位**：Carbon Design System；Light-weight display type: Plex Sans at；One accent color: #0f62fe IBM Blue

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0f62fe | single brand accent |
| on-primary | #ffffff | primary 上的文字 |
| ink | #161616 | All headlines and emphasized body type |
| ink-muted | #525252 | meta, sub-headlines, footer body |
| ink-subtle | #8c8c8c | disabled, helper text, captions |
| canvas | #ffffff | Default page background |
| surface-1 | #f4f4f4 | input fields, alternate-row stripes, subtle section bands |
| surface-2 | #e0e0e0 | disabled fields, hairline-as-fill for separators |
| inverse-canvas | #161616 | footer surface |
| inverse-surface-1 | #262626 | footer column dividers, hovered footer items |
| inverse-ink | #ffffff | footer headings |
| inverse-ink-muted | #c6c6c6 | footer body |
| hairline | #e0e0e0 | 1px borders on cards, inputs, dividers |
| hairline-strong | #161616 | 1px charcoal underline on focused inputs (Carbon's signature… |
| blue-60 | #0043ce | Hovered link state |
| blue-80 | #002d9c | Pressed primary button |
| blue-hover | #0050e6 | Hover state for primary buttons |
| semantic-success | #24a148 | Carbon green-50 |
| semantic-warning | #f1c21b | Carbon yellow-30 |
| semantic-error | #da1e28 | error states; danger button background |
| semantic-info | #0f62fe | informational badges |

## 字体

字体族：IBM Plex Sans

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 76px | 300 | 1.17 | -0.5px | Largest hero headline |
| display-lg | 60px | 300 | 1.17 | -0.4px | Section opener headlines |
| display-md | 42px | 300 | 1.2 | 0 | Sub-section headlines, hero card title |
| headline | 32px | 400 | 1.25 | 0 | Card collection heading, FAQ category |
| card-title | 24px | 400 | 1.33 | 0 | Feature card title |
| subhead | 20px | 400 | 1.4 | 0 | Lead body next to display headlines |
| body-lg | 18px | 400 | 1.5 | 0 | Hero subhead, lead paragraphs |
| body | 16px | 400 | 1.5 | 0.16px | Default body |
| body-sm | 14px | 400 | 1.29 | 0.16px | Card body, footer columns |
| body-emphasis | 14px | 600 | 1.29 | 0.16px | Selected tab label, emphasized body line |
| caption | 12px | 400 | 1.33 | 0.32px | Captions, meta, utility bar |
| button | 14px | 400 | 1.29 | 0.16px | All button labels |
| eyebrow | 14px | 400 | 1.29 | 0.16px | Section eyebrows (Carbon avoids strong eyebrows; uses sentence case 14px) |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 4px (Carbon's signature 4-pixel grid).
- Card interior padding: 24px on feature cards; 32px on product cards; 48px on hero cards and CTA banners.
- Button padding: 12px vertical · 16px horizontal — Carbon spec.
- Form input padding: 11px vertical · 16px horizontal.
- Carbon's 16-column grid at desktop, scaling to 8 / 4 columns at tablet / mobile.
- Max content width sits around 1584px (Carbon's max-grid breakpoint).
- Card grids are 4-up at desktop, 2-up at tablet, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Default — every button, card, input, container |
| xs | 2px | Small badges (rare exception) |
| sm | 4px | Avatar circles squared, dropdown menus |
| md | 6px | (Used rarely; documented for completeness) |
| lg | 8px | (Used rarely; documented for completeness) |
| pill | 9999px | Status pills, badges in product UI (rare on marketing) |
| full | 9999px |  |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow, no border | Default for body type, hero text, footer body |
| 1 (hairline) | 1px `#e0e0e0` border on canvas | Feature cards, inputs, list items |
| 2 (surface lift) | `#f4f4f4` background on canvas | Alternate-row banners, hovered cards |
| 3 (focus ring) | 2px `#0f62fe` outline + 1px `#161616` underline | Focused input, focused button |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0f62fe | #ffffff | 14px | 0px | 12px 16px |  | The default primary across all pages |
| button-primary-pressed | #002d9c | #ffffff | 14px | 0px |  |  | 按下态 |
| button-secondary | #161616 | #ffffff | 14px | 0px | 12px 16px |  | Charcoal solid button — Carbon's "secondary" treatment |
| button-tertiary | #ffffff | #0f62fe | 14px | 0px | 12px 16px | 16px. (Border | White button with blue 1px border + blue text |
| button-ghost | #ffffff | #0f62fe | 14px | 0px | 12px 16px |  | Plain text + chevron, no background until hover |
| button-danger | #da1e28 | #ffffff | 14px | 0px | 12px 16px |  | Carbon's destructive variant |
| feature-card | #ffffff | #161616 | 16px | 0px | 24px |  | Default feature highlight tile on the home and product pages |
| feature-card-elevated | #f4f4f4 | #161616 | 16px | 0px | 24px |  | Same shape on `#f4f4f4` ground — used for "Recommended"… |
| product-card | #ffffff | #161616 | 16px | 0px | 32px |  | Larger product showcase tile |
| hero-card | #ffffff | #161616 | 42px | 0px | 48px |  | Hero composition card with light-weight title, body, and CTA |
| cta-banner | #0f62fe | #ffffff | 32px | 0px | 48px |  | Full-width blue CTA panel near the bottom of the page |
| text-input | #f4f4f4 | #161616 | 16px | 0px | 11px 16px |  | 输入框 |
| text-input-focused | #f4f4f4 | #161616 | 16px | 0px | 11px 16px |  | 聚焦态 |
| text-input-error | #f4f4f4 | #161616 | 16px | 0px | 11px 16px |  |  |
| newsletter-input | #f4f4f4 | #161616 | 16px | 0px | 11px 16px |  | The "Stay connected" newsletter capture on the home page |
| product-tab | #ffffff | #525252 | 14px | 0px | 16px 20px |  |  |
| product-tab-selected | #ffffff | #161616 | 14px | 0px | 16px 20px |  | 选中态 |
| resource-tile | #ffffff | #161616 | 14px | 0px | 16px |  | Smaller article / case-study tile |
| customer-logo-tile | #ffffff | #525252 | 12px | 0px | 24px | 1px hairline border | Single tile in the customer marquee on the home page (Ferrari… |
| top-nav | #ffffff | #161616 | 14px | 0px | 48px |  | Sticky white bar with the IBM logomark left, nav categories center… |
| utility-bar | #f4f4f4 | #525252 | 12px | 0px | 32px |  | Slim gray ribbon above the top nav with location switch, contact… |
| footer | #161616 | #c6c6c6 | 14px | 0px | 64px 32px |  | Charcoal footer (`#161616`) with the IBM wordmark… |

## 必须

- Use 0px on every CTA, card, input, and container
- Pair Plex Sans weight 300 for display sizes (42px+) with weight 400 for body
- Reserve #0f62fe IBM Blue for primary CTAs, links, focused-input underlines, and CTA banner
- Apply letter-spacing: 0.16px to body sizes
- Use surface change (canvas → surface-1) and 1px hairlines for card hierarchy
- Stick to sentence case for eyebrows and section labels
- Invert to #161616 only at the footer; the rest of the page stays light

## 禁止

- Don't round corners on buttons, cards, or inputs
- Don't bold display headlines
- Don't add atmospheric depth (gradient backdrops, drop shadows, atmospheric overlays) outside the…
- Don't introduce a second brand color
- Don't replace IBM Plex Sans with Inter or Helvetica without preserving the letter-spacing: 0.16px…
- Don't use pill-shaped buttons
- Don't write all-caps tracked eyebrows

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Max | 1584px | Carbon max grid; gutters expand |
| Desktop-XL | 1312px | Default desktop layout |
| Desktop | 1056px | Card grid 4-up maintained |
| Tablet | 672px | Card grid 4-up → 2-up; nav becomes hamburger |
| Mobile | 320px | Single-column; display-xl scales 76px → ~32px |

- Top nav: links collapse to a hamburger overlay below 672px. Logomark and search icon stay on the bar.
- Utility bar: hides below 672px to reclaim vertical space.
- Card grid: 4-up → 2-up at 1056px → 1-up below 672px.
- Display type: 76px scales toward 42px on mobile while preserving the weight-300 treatment.
- Footer: 6-column link grid → 3-column at tablet → 1-column at mobile.

## 其他参数

- White canvas + light gray (#f4f4f4) + charcoal (#161616) cover 95% of surfaces.
- Top-nav links grow from 36px to 48px tap height on touch.
