---
version: alpha
name: Shopifi-Inspired-design-analysis
description: "商业实用主义：，主色 #000000，正文色 #000000，标题字体 NeueHaasGrotesk Display, Helvetica, Arial, sans-serif，卡片圆角 12px。"

colors:
  primary: "#000000"
  ink: "#000000"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  canvas-night: "#000000"
  canvas-night-elevated: "#0a0a0a"
  canvas-light: "#ffffff"
  canvas-cream: "#fbfbf5"
  surface-elevated-dark: "#1e2c31"
  shade-30: "#d4d4d8"
  shade-40: "#a1a1aa"
  shade-50: "#71717a"
  shade-60: "#52525b"
  shade-70: "#3f3f46"
  hairline-light: "#e4e4e7"
  hairline-dark: "#1e2c31"
  aloe-10: "#c1fbd4"
  pistachio-10: "#d4f9e0"
  link-cool-1: "#9dabad"
  link-cool-2: "#9797a2"
  link-cool-3: "#bdbdca"
  link-mint: "#99b3ad"

typography:
  display-xxl:
    fontFamily: "NeueHaasGrotesk Display, Helvetica, Arial, sans-serif"
    fontSize: 96px
    fontWeight: 330
    lineHeight: 1.0
    letterSpacing: 2.4px
    fontFeature: ss03
  display-xl:
    fontFamily: "NeueHaasGrotesk Display, Helvetica, Arial, sans-serif"
    fontSize: 70px
    fontWeight: 330
    lineHeight: 1.0
    letterSpacing: 0
    fontFeature: ss03
  display-lg:
    fontFamily: "NeueHaasGrotesk Display, Helvetica, Arial, sans-serif"
    fontSize: 55px
    fontWeight: 330
    lineHeight: 1.16
    letterSpacing: 0
    fontFeature: ss03
  display-md:
    fontFamily: "NeueHaasGrotesk Display, Helvetica, Arial, sans-serif"
    fontSize: 48px
    fontWeight: 330
    lineHeight: 1.14
    letterSpacing: 0
    fontFeature: ss03
  heading-xl:
    fontFamily: "NeueHaasGrotesk Display, Helvetica, Arial, sans-serif"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.28
    letterSpacing: 0.42px
    fontFeature: ss03
  heading-lg:
    fontFamily: "NeueHaasGrotesk Display, Helvetica, Arial, sans-serif"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.14
    letterSpacing: 0.36px
    fontFeature: ss03
  heading-md:
    fontFamily: "NeueHaasGrotesk Display, Helvetica, Arial, sans-serif"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.3px
    fontFeature: ss03
  heading-sm:
    fontFamily: "NeueHaasGrotesk Display, Helvetica, Arial, sans-serif"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0.72px
    fontFeature: ss03
  body-lg:
    fontFamily: "Inter Variable, Inter, Helvetica, Arial, sans-serif"
    fontSize: 18px
    fontWeight: 550
    lineHeight: 1.56
    letterSpacing: 0
    fontFeature: ss03
  body-md:
    fontFamily: "Inter Variable, Inter, Helvetica, Arial, sans-serif"
    fontSize: 16px
    fontWeight: 420
    lineHeight: 1.5
    letterSpacing: 0
    fontFeature: ss03
  body-strong:
    fontFamily: "Inter Variable, Inter, Helvetica, Arial, sans-serif"
    fontSize: 16px
    fontWeight: 550
    lineHeight: 1.5
    letterSpacing: 0
    fontFeature: ss03
  caption:
    fontFamily: "Inter Variable, Inter, Helvetica, Arial, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.49
    letterSpacing: 0.28px
    fontFeature: ss03
  micro:
    fontFamily: "Inter Variable, Inter, Helvetica, Arial, sans-serif"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: -0.13px
    fontFeature: ss03
  eyebrow-cap:
    fontFamily: "Inter Variable, Inter, Helvetica, Arial, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.72px
    fontFeature: ss03
  code:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
    fontFeature: ss03

rounded:
  xs: 4px
  sm: 5px
  md: 8px
  lg: 12px
  xl: 20px
  pill: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  huge: 64px

components:
  button-primary-pill:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  button-primary-pill-pressed:
    backgroundColor: "{colors.shade-70}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  button-outline-on-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.pill}"
    padding: 12px 26px
  button-outline-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  button-aloe-pill:
    backgroundColor: "{colors.aloe-10}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  text-input:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 12px
  card-pricing:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-pricing-featured:
    backgroundColor: "{colors.aloe-10}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-feature-cinematic:
    backgroundColor: "{colors.canvas-night-elevated}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-pistachio-band:
    backgroundColor: "{colors.pistachio-10}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-photo-frame:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 0px
  pill-tag-mint:
    backgroundColor: "{colors.aloe-10}"
    textColor: "{colors.ink}"
    typography: "{typography.eyebrow-cap}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  pill-tag-shade:
    backgroundColor: "{colors.shade-30}"
    textColor: "{colors.ink}"
    typography: "{typography.eyebrow-cap}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  nav-bar-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 16px 24px
  nav-bar-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 16px 24px
  link-on-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  footer-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 64px 24px
  footer-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 64px 24px
---

# 商业实用主义 · Shopifi-Inspired-design-analysis

**定位**：Two-canvas system: #000000；Pill-shape is the only button shape across；Thin-weight display typography is the

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 |  |
| ink | #000000 | All text on light canvas |
| on-primary | #ffffff | All text on dark canvas + filled-pill labels |
| on-dark | #ffffff | dark 上的文字 |
| canvas-night | #000000 | Pure black hero, cinematic feature pages, footer |
| canvas-night-elevated | #0a0a0a | Cards on cinematic surfaces, video frames |
| canvas-light | #ffffff | Pricing, signup, comparison tables |
| canvas-cream | #fbfbf5 | Slightly warm off-white used on the pricing-page background… |
| surface-elevated-dark | #1e2c31 | Dark teal-shifted surface used on a small subset of dark cards… |
| shade-30 | #d4d4d8 | Tag / chip background on light, footer hairline on dark |
| shade-40 | #a1a1aa | Tertiary text on light, secondary text on dark |
| shade-50 | #71717a | Secondary text on light |
| shade-60 | #52525b | Tertiary text on light, deep on dark |
| shade-70 | #3f3f46 | Pressed-state of the primary pill button; deep dark surface… |
| hairline-light | #e4e4e7 | 1px borders on light cards, table dividers |
| hairline-dark | #1e2c31 | 1px borders on the rare dark cards that have visible chrome |
| aloe-10 | #c1fbd4 | featured-tier and "growth" accent |
| pistachio-10 | #d4f9e0 | Softer than aloe; used as a wide section band fill on the light… |
| link-cool-1 | #9dabad | Muted footer / tertiary link colors used on dark surfaces to… |
| link-cool-2 | #9797a2 |  |
| link-cool-3 | #bdbdca |  |
| link-mint | #99b3ad |  |

## 字体

字体族：NeueHaasGrotesk Display, Helvetica, Arial, sans-serif、Inter Variable, Inter, Helvetica, Arial, sans-serif、ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 96px | 330 | 1.0 | 2.4px | Cinematic hero headline |
| display-xl | 70px | 330 | 1.0 | 0 | Section opener on cinematic pages |
| display-lg | 55px | 330 | 1.16 | 0 | Pricing-page page title |
| display-md | 48px | 330 | 1.14 | 0 | Sub-section headline on light track |
| heading-xl | 28px | 500 | 1.28 | 0.42px | Card title / pricing tier name |
| heading-lg | 24px | 400 | 1.14 | 0.36px | Compact card title |
| heading-md | 20px | 500 | 1.4 | 0.3px | Section sub-heading |
| heading-sm | 18px | 500 | 1.25 | 0.72px | Eyebrow / mini-section label |
| body-lg | 18px | 550 | 1.56 | 0 | Marketing body lead, large body |
| body-md | 16px | 420 | 1.5 | 0 | Default UI body, pill-button labels |
| body-strong | 16px | 550 | 1.5 | 0 | Emphasized body run |
| caption | 14px | 500 | 1.49 | 0.28px | Helper copy, footnotes |
| micro | 13px | 500 | 1.5 | -0.13px | Pricing fine print |
| eyebrow-cap | 12px | 400 | 1.2 | 0.72px | All-caps eyebrow above large headlines |
| code | 16px | 400 | 1.5 | 0 | Code blocks |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 64px

- Base unit: 8px (with denser sub-units 1, 2, 3, 4 for fine work).
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 64px.
- Section padding: 64px 64–128px on cinematic marketing pages (extreme negative space is the point); collapses to ~48px on transactional pages where density takes priority.
- Card internal padding: 32px on pricing cards; 24px on compact tag rows.
- Cinematic hero pages use a wide max-width container (~1440–1600px) with edge-bleeding photography that escapes the container.
- Pricing collapses through 4-up → 2-up → 1-up tiers based on viewport.
- Body content centers in a ~720–840px reading column on long-form pages.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Inputs, hairline tags |
| sm | 5px | Image containers (small) |
| md | 8px | Form inputs, video frames, smaller cards |
| lg | 12px | Pricing cards, feature cards |
| xl | 20px | Hero photo frames, cinematic card chrome |
| pill | 9999px | All buttons, pill tags, mint chips |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat, no shadow | Default surface |
| 1 | `0 1px 2px rgba(255,255,255,0.05), inset 0 1px 0 rgba(255,255,255,0.04)` | Subtle inset highlight on dark cards (a top-edge sheen) |
| 2 | `0 0 0 1px rgba(255,255,255,0.08), 0 1px 3px rgba(0,0,0,0.3), 0 5px 10px rgba(0,0,0,0.2)` | Dark elevated cards with hairline + drop shadow stack |
| 3 | `0 8px rgba(0,0,0,0.1), 0 4px rgba(0,0,0,0.1), 0 2px rgba(0,0,0,0.1), 0 0 0 1px rgba(0,0,0,0.1)` | Stacked-shadow card on light surfaces; layered tiny shadows produce a soft halo |
| 4 | `0 25px 50px -12px rgba(0,0,0,0.25)` | Modal / floating panel on light |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary-pill | #000000 | #ffffff | 16px | 9999px | 12px 24px |  | the dominant CTA across the system |
| button-primary-pill-pressed | #3f3f46 | #ffffff | 16px | 9999px | 12px 24px |  | 按下态 |
| button-outline-on-dark | #000000 | #ffffff | 16px | 9999px | 12px 26px | 2px solid #ffffff border | the cinematic hero CTA |
| button-outline-on-light | #ffffff | #000000 | 16px | 9999px | 12px 24px | 1px solid #000000 border | the light-track equivalent |
| button-aloe-pill | #c1fbd4 | #000000 | 16px | 9999px | 12px 24px |  | the featured CTA on pricing pages |
| text-input | #ffffff | #000000 | 16px | 8px | 10px 12px | 1px #e4e4e7 border | standard text input on light surfaces |
| card-pricing | #ffffff | #000000 | 16px | 12px | 32px | 1px #e4e4e7 border | the standard tier card on the pricing page |
| card-pricing-featured | #c1fbd4 | #000000 | 16px | 12px | 32px |  | the highlighted pricing tier |
| card-feature-cinematic | #0a0a0a | #ffffff | 18px | 12px | 32px |  | feature card on the cinematic track |
| card-pistachio-band | #d4f9e0 | #000000 | 16px | 12px | 32px |  | wide horizontal band card used to highlight a category of features on… |
| card-photo-frame | #000000 | #ffffff | 16px | 20px | 0px |  | full-bleed photography container on cinematic pages |
| pill-tag-mint | #c1fbd4 | #000000 | 12px | 9999px | 4px 12px |  | small tag on light surfaces, signaling a feature category |
| pill-tag-shade | #d4d4d8 | #000000 | 12px | 9999px | 4px 12px |  | neutral tag on light surfaces |
| nav-bar-light | #ffffff | #000000 | 16px | 4px | 16px 24px |  | top nav on light pages |
| nav-bar-dark | #000000 | #ffffff | 16px | 4px | 16px 24px |  | top nav on cinematic pages |
| link-on-dark | #000000 | #ffffff | 16px | 4px | 0px |  | inline link on cinematic pages |
| footer-dark | #000000 | #ffffff | 14px | 4px | 64px 24px |  | full-page-width footer on the cinematic track |
| footer-light | #ffffff | #000000 | 14px | 4px | 64px 24px |  | equivalent on the transactional track |

## 必须

- Reserve #c1fbd4 and #d4f9e0 for the light track only
- Always use 9999px for buttons; never 8px or 12px
- Render display tiers at weight 330; bumping to 400 or 500 breaks the brand's thin-display signature
- Use full-bleed photography on cinematic pages
- Apply font-feature-settings: "ss03" globally; the stylistic set is the brand's typographic signature
- Pair black canvas with white type and white-stroked outline pills; pair light canvas with black…

## 禁止

- Don't introduce a third canvas color
- Don't add drop shadows on cinematic dark cards beyond the subtle inset top-highlight; the cinematic…
- Don't shrink display tiers below 48px (48px) on hero surfaces; below that they…
- Don't put aloe / pistachio greens behind type
- Don't replace the pill shape with a rounded-rectangle button anywhere

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Wide | ≥ 1440px | Full cinematic hero with edge-bleeding photography; pricing 4-up |
| Desktop | 1024–1440px | Default content max-width; pricing 4-up tightens |
| Tablet | 768–1023px | Pricing 2-up; cinematic hero photography crops |
| Mobile | < 768px | Pricing 1-up; hamburger nav; display-xxl drops to ~56–64px |

- Display sizes scale down through the breakpoint stair: 96 → 70 → 55 → 48 → 36px on mobile.
- Cinematic photography crops aggressively at smaller widths, prioritizing focal subject over edge-bleed.
- Pricing tiers stair-step 4-up → 2-up → 1-up; the featured aloe tier stays visually distinguished at every step.
- Top nav collapses to hamburger below 768px; menu inherits canvas polarity.

## 其他参数

- The cinematic track treats whitespace as the brand's most valuable asset — sections often have 128–192px of vertical
- 10% black) to produce a soft,
- Pill buttons hit ≥ 44×44px on mobile via 12px vertical padding × 16px line-height.
