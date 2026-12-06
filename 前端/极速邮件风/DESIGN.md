---
version: alpha
name: Superhumon-Inspired-design-analysis
description: "极速邮件风：浅色界面，画布 #ffffff，主色 #1b1938，正文色 #292827，标题字体 'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif，卡片圆角 12px。"

colors:
  primary: "#1b1938"
  primary-deep: "#0e0c1f"
  on-primary: "#ffffff"
  ink: "#292827"
  ink-mute: "#73706d"
  ink-faint: "#9a9794"
  canvas: "#ffffff"
  canvas-soft: "#fafaf8"
  surface-violet-soft: "#c9b4fa"
  surface-teal-deep: "#0e3030"
  surface-teal-mid: "#155555"
  hairline: "#e8e4dd"
  hairline-dark: "#3f3a52"
  on-dark-mute: "#bcbac9"
  on-dark-faint: "#5a5772"

typography:
  display-xxl:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 64px
    fontWeight: 540
    lineHeight: 0.96
    letterSpacing: 0
  display-xl:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 48px
    fontWeight: 460
    lineHeight: 0.96
    letterSpacing: -1.32px
  display-lg:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 28px
    fontWeight: 540
    lineHeight: 1.14
    letterSpacing: -0.63px
  display-md:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 22px
    fontWeight: 460
    lineHeight: 1.1
    letterSpacing: -0.315px
  heading-lg:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 20px
    fontWeight: 460
    lineHeight: 1.2
    letterSpacing: -0.4px
  body-lg:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 18px
    fontWeight: 540
    lineHeight: 1.5
    letterSpacing: -0.135px
  body-md:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 16px
    fontWeight: 460
    lineHeight: 1.5
    letterSpacing: 0
  body-strong:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 18.72px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  button-md:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0
  button-cap:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.0
    letterSpacing: 0
  caption:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 14px
    fontWeight: 460
    lineHeight: 1.4
    letterSpacing: 0
  micro:
    fontFamily: "'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif"
    fontSize: 12px
    fontWeight: 540
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px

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
  button-primary-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-primary-dark-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-on-dark-pill:
    backgroundColor: "{colors.surface-violet-soft}"
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 12px 20px
  button-secondary-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  button-on-teal:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.surface-teal-deep}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 10px 12px
  card-feature-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-pricing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-pricing-featured:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-teal-band:
    backgroundColor: "{colors.surface-teal-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.lg}"
    padding: 64px
  card-feature-row:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  pill-tab-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.full}"
    padding: 8px 16px
  nav-bar-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 16px 24px
  nav-bar-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 16px 24px
  link-on-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  footer-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-mute}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 64px 24px
---

# 极速邮件风 · Superhumon-Inspired-design-analysis

**定位**：Three-canvas system: indigo navy for hero；Half-bleed portrait subject in the hero；Single CTA per band; the marketing pages

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1b1938 | brand's primary surface and CTA color |
| primary-deep | #0e0c1f | Pressed-state lift / deeper navy used in hero gradient stops |
| on-primary | #ffffff | Text on dark navy / teal surfaces |
| ink | #292827 | Default body text |
| ink-mute | #73706d | Secondary text, captions |
| ink-faint | #9a9794 | Tertiary / disabled text |
| canvas | #ffffff | Default body background |
| canvas-soft | #fafaf8 | Barely-warm off-white for alternating feature-row bands |
| surface-violet-soft | #c9b4fa | hero pill-button fill |
| surface-teal-deep | #0e3030 | signature closing-CTA band color |
| surface-teal-mid | #155555 | Slightly lifted teal for nested chrome inside the band |
| hairline | #e8e4dd | 1px borders, slightly warm grey |
| hairline-dark | #3f3a52 | 1px borders on dark surfaces |
| on-dark-mute | #bcbac9 | Secondary text on dark |
| on-dark-faint | #5a5772 | Tertiary text on dark |

## 字体

字体族：'Super Sans VF', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 64px | 540 | 0.96 | 0 | Hero headline |
| display-xl | 48px | 460 | 0.96 | -1.32px | Section opener on light surfaces |
| display-lg | 28px | 540 | 1.14 | -0.63px | Sub-section / feature title |
| display-md | 22px | 460 | 1.1 | -0.315px | Card title |
| heading-lg | 20px | 460 | 1.2 | -0.4px | Compact card title |
| body-lg | 18px | 540 | 1.5 | -0.135px | Marketing body lead |
| body-md | 16px | 460 | 1.5 | 0 | Default UI body |
| body-strong | 18.72px | 700 | 1.5 | 0 | Emphasized body |
| button-md | 16px | 700 | 1.0 | 0 | Rounded-rectangle button label |
| button-cap | 14px | 600 | 1.0 | 0 | Compact button label |
| caption | 14px | 460 | 1.4 | 0 | Helper, footnote |
| micro | 12px | 540 | 1.4 | 0 | Pill label, fine print |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 64px

- Base unit: 8px (with 2 / 4 / 12 sub-tokens for fine work).
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 64px.
- Section padding: 64–96px on most sections; closing teal band uses 96–128px for editorial weight.
- Card internal padding: 32px on pricing cards; 24px on alternating feature rows.
- Hero spans full viewport width with the violet-sky backdrop edge-to-edge; content centers in a ~960px column.
- Body content centers in ~960–1100px.
- Pricing collapses 3-up → 2-up → 1-up at 1024 / 768 breakpoints.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Hairline tags |
| sm | 6px | Form inputs |
| md | 8px | Buttons (the brand's signature button shape — rounded rectangle, never pill) |
| lg | 12px | Pricing cards, feature cards |
| xl | 16px | Modal dialogs, large feature cards |
| full | 9999px | Pill tabs in feature row, hero CTA |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat | Default surface |
| 1 | `box-shadow: 0 1px 3px rgba(0,0,0,0.08)` | Subtle card lift |
| 2 | `box-shadow: 0 8px 24px rgba(0,0,0,0.12)` | Floating panels, modals |
| 3 | Atmospheric backdrop (violet-sky over indigo) | The hero's depth medium |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary-dark | #1b1938 | #ffffff | 16px | 8px | 12px 20px |  | the dominant rounded-rectangle CTA on white surfaces |
| button-primary-dark-pressed | #0e0c1f | #ffffff | 16px | 8px | 12px 20px |  | 按下态 |
| button-on-dark-pill | #c9b4fa | #1b1938 | 16px | 9999px | 12px 20px |  | the hero CTA in pale violet pill shape |
| button-secondary-outline | #ffffff | #292827 | 16px | 8px | 12px 20px | 1px solid #3f3a52 border | outline alternative on white |
| button-on-teal | #ffffff | #0e3030 | 16px | 8px | 12px 20px |  | CTA inside the closing teal band |
| text-input | #ffffff | #292827 | 16px | 6px | 10px 12px | 1px #e8e4dd border | standard form input |
| card-feature-light | #ffffff | #292827 | 16px | 12px | 32px | 1px #e8e4dd border | feature card on white |
| card-pricing | #ffffff | #292827 | 16px | 12px | 32px | 1px #e8e4dd border | standard pricing tier card |
| card-pricing-featured | #1b1938 | #ffffff | 16px | 12px | 32px |  | inverted indigo featured tier |
| card-teal-band | #0e3030 | #ffffff | 18px | 12px | 64px |  | the closing CTA band on every page |
| card-feature-row | #fafaf8 | #292827 | 16px | 8px | 24px |  | alternating feature-row card on the body |
| pill-tab-light | #ffffff | #292827 | 14px | 9999px | 8px 16px |  | feature-row tab selector |
| nav-bar-dark | #1b1938 | #ffffff | 16px | 4px | 16px 24px |  | top nav over the indigo hero |
| nav-bar-light | #ffffff | #292827 | 16px | 4px | 16px 24px |  | top nav on body / pricing pages |
| link-on-light | #ffffff | #292827 | 16px | 4px | 0px |  | inline links on body |
| footer-light | #ffffff | #73706d | 14px | 4px | 64px 24px |  | site-wide footer |

## 必须

- Pair every hero with the violet-sky atmospheric backdrop and a half-bleed portrait subject when…
- Render display tiers at sub-default weights (460 / 540)
- Use rounded-rectangle CTAs at 8px radius everywhere except the hero (where pill-shaped is the rule)
- Close every marketing page with a deep-teal CTA band
- Use warm dark grey #292827 for body text
- Apply tight 0.96 line-height on display sizes; the editorial compression is the brand

## 禁止

- Don't use pill-shaped buttons in the body of the page; the pill is hero-only
- Don't bump display weight above 540 unless using body-strong (700) for emphasized inline body
- Don't render body text in pure black
- Don't omit the closing teal band
- Don't introduce additional accent colors beyond indigo, violet-soft, teal, and the off-warm-greys

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Wide | ≥ 1440px | Half-bleed portrait at full scale; teal band 128px tall |
| Desktop | 1024–1440px | Default content max-width; pricing 3-up |
| Tablet | 768–1023px | Pricing 2-up; portrait crops tighter |
| Mobile | < 768px | Pricing 1-up; hamburger nav; display drops 64 → 36px |

- Display tiers stair-step 64 → 48 → 36 → 28 → 22px.
- Half-bleed portrait crops to head-and-shoulders on mobile; atmospheric backdrop simplifies.
- Pricing tiers stair-step 3-up → 2-up → 1-up.
- Top nav collapses to hamburger below 768px.
- Closing teal band reduces vertical padding from 128 → 64px on mobile.

## 其他参数

- Buttons hit ≥ 44×44px on mobile via 12px vertical padding × 16px line-height.
