---
version: alpha
name: Supabaze-Inspired-design-analysis
description: "开源技术风：浅色界面，画布 #ffffff，主色 #3ecf8e，正文色 #171717，标题字体 Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif，卡片圆角 12px。"

colors:
  primary: "#3ecf8e"
  primary-deep: "#24b47e"
  primary-soft: "#4ade80"
  ink: "#171717"
  ink-secondary: "#212121"
  ink-mute: "#707070"
  ink-mute-2: "#9a9a9a"
  ink-faint: "#b2b2b2"
  on-primary: "#171717"
  on-dark: "#ffffff"
  canvas: "#ffffff"
  canvas-soft: "#fafafa"
  canvas-night: "#1c1c1c"
  canvas-night-soft: "#202020"
  hairline: "#dfdfdf"
  hairline-strong: "#c7c7c7"
  hairline-cool: "#ededed"
  hairline-cool-2: "#efefef"
  hairline-cool-3: "#d4d4d4"
  accent-purple: "#6b01c2"
  accent-violet: "#644fc1"
  accent-purple-soft: "#eddbf9"
  accent-yellow: "#ffdb13"
  accent-tomato: "#ff2201"
  accent-pink: "#c7007e"
  accent-indigo: "#054cff"
  accent-crimson: "#e2005a"

typography:
  display-xxl:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 64px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -1.92px
  display-xl:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -1.44px
  display-lg:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.72px
  display-md:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.42px
  heading-lg:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0
  heading-md:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  body-lg:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body-md:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button-md:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  caption:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0
  micro:
    fontFamily: "Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0
  code:
    fontFamily: "ui-monospace, Menlo, Monaco, Consolas, 'Liberation Mono', monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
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
  button-primary-green:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
  button-primary-green-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
  button-secondary-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
  button-on-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 8px 16px
  button-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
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
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-feature-dark:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  code-block:
    backgroundColor: "{colors.canvas-night}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code}"
    rounded: "{rounded.sm}"
    padding: 16px
  pill-tag-green:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.micro}"
    rounded: "{rounded.full}"
    padding: 2px 8px
  pill-tag-soft:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.micro}"
    rounded: "{rounded.full}"
    padding: 2px 8px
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

# 开源技术风 · Supabaze-Inspired-design-analysis

**定位**：Single emerald primary as the only；White canvas marketing track with greyscale；Custom humanist sans display tier at weight

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #3ecf8e | signature CTA color |
| primary-deep | #24b47e | Pressed-state lift of the primary |
| primary-soft | #4ade80 | Lighter emerald used in chart accents and product UI |
| ink | #171717 | Default body text |
| ink-secondary | #212121 | Slightly cooler near-black for body emphasis |
| ink-mute | #707070 | Secondary text and helper copy |
| ink-mute-2 | #9a9a9a | Tertiary text |
| ink-faint | #b2b2b2 | Disabled / placeholder text |
| on-primary | #171717 | Text on the emerald primary fill |
| on-dark | #ffffff | Text on canvas-night surfaces |
| canvas | #ffffff | Default page background |
| canvas-soft | #fafafa | Barely-tinted off-white for alternating section bands |
| canvas-night | #1c1c1c | Deep near-black used in code blocks, dashboard mockups… |
| canvas-night-soft | #202020 | Slightly lifted dark for nested chrome |
| hairline | #dfdfdf | 1px borders on cards and tables |
| hairline-strong | #c7c7c7 | Slightly darker border for emphasis |
| hairline-cool | #ededed |  |
| hairline-cool-2 | #efefef |  |
| hairline-cool-3 | #d4d4d4 |  |
| accent-purple | #6b01c2 | Rare accent used in integration logos and chart points; never a… |
| accent-violet | #644fc1 | Secondary accent in the same role as accent purple |
| accent-purple-soft | #eddbf9 |  |
| accent-yellow | #ffdb13 | Chart accent / status indicator only |
| accent-tomato | #ff2201 |  |
| accent-pink | #c7007e |  |
| accent-indigo | #054cff |  |
| accent-crimson | #e2005a |  |

## 字体

字体族：Circular, 'Helvetica Neue', Helvetica, Arial, sans-serif、ui-monospace, Menlo, Monaco, Consolas, 'Liberation Mono', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 64px | 500 | 1.1 | -1.92px | Hero headline |
| display-xl | 48px | 500 | 1.1 | -1.44px | Section opener |
| display-lg | 36px | 500 | 1.15 | -0.72px | Sub-section / pricing tier |
| display-md | 28px | 500 | 1.2 | -0.42px | Card title |
| heading-lg | 22px | 500 | 1.2 | 0 | Compact heading |
| heading-md | 18px | 500 | 1.4 | 0 | Section sub-heading |
| body-lg | 18px | 400 | 1.55 | 0 | Marketing body lead |
| body-md | 16px | 400 | 1.5 | 0 | Default UI body |
| button-md | 14px | 500 | 1.0 | 0 | Button label |
| caption | 13px | 400 | 1.45 | 0 | Helper, footnote |
| micro | 12px | 400 | 1.45 | 0 | Pill label, fine print |
| code | 14px | 400 | 1.5 | 0 | Code block content |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 64px

- Base unit: 8px (with 2 / 4 / 12 sub-tokens for fine work).
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 64px.
- Section padding: 64–96px on marketing surfaces.
- Card internal padding: 32px on feature/pricing cards.
- Marketing pages center in a ~1280px container with no edge-bleed; the brand keeps content inside the box.
- Pricing collapses 4-up → 2-up → 1-up at 1024 / 768 breakpoints.
- Product UI mockups stack 2-up or render as overlapping panes inside the same container.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Form inputs, hairline tags |
| sm | 6px | Buttons (the brand's signature button radius), code blocks |
| md | 8px | Compact cards, alerts |
| lg | 12px | Pricing cards, feature cards, product mockups |
| xl | 16px | Modal dialogs, large container chrome |
| full | 9999px | Pill tags, avatars |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat, 1px hairline | Default cards |
| 1 | `box-shadow: 0 1px 3px rgba(0,0,0,0.06)` | Subtle card lift |
| 2 | `box-shadow: 0 8px 24px rgba(0,0,0,0.08)` | Floating composited UI mockups |
| 3 | `box-shadow: 0 16px 48px rgba(0,0,0,0.12)` | Modal overlays, deep elevation |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary-green | #3ecf8e | #171717 | 14px | 6px | 8px 16px |  | the signature CTA |
| button-primary-green-pressed | #24b47e | #171717 | 14px | 6px | 8px 16px |  | 按下态 |
| button-secondary-outline | #ffffff | #171717 | 14px | 6px | 8px 16px | 1px solid #c7c7c7… | outline alternative on white |
| button-on-dark | #1c1c1c | #ffffff | 14px | 6px | 8px 16px |  | used on dark surfaces / code-block CTAs |
| button-link | #ffffff | #171717 | 14px | 4px | 0px |  | text-only inline button |
| text-input | #ffffff | #171717 | 16px | 6px | 8px 12px | 1px #dfdfdf border | standard form input |
| card-feature-light | #ffffff | #171717 | 16px | 12px | 32px | 1px #dfdfdf border | feature card on white |
| card-pricing | #ffffff | #171717 | 16px | 12px | 32px | 1px #dfdfdf border | standard pricing tier |
| card-pricing-featured | #1c1c1c | #ffffff | 16px | 12px | 32px |  | inverted dark featured tier |
| card-feature-dark | #1c1c1c | #ffffff | 16px | 12px | 32px |  | feature card with deep dark fill |
| code-block | #1c1c1c | #ffffff | 14px | 6px | 16px |  | code snippet container |
| pill-tag-green | #3ecf8e | #171717 | 12px | 9999px | 2px 8px |  | small green pill used for "new" or featured indicators |
| pill-tag-soft | #fafafa | #171717 | 12px | 9999px | 2px 8px |  | neutral pill on light surfaces |
| nav-bar-light | #ffffff | #171717 | 16px | 4px | 16px 24px |  | top nav across the site |
| link-on-light | #ffffff | #171717 | 16px | 4px | 0px |  | inline links in body copy |
| footer-light | #ffffff | #707070 | 13px | 4px | 64px 24px |  | site-wide footer |

## 必须

- Reserve #3ecf8e emerald for filled CTAs and the wordmark accent
- Render display tiers at weight 500 with negative letter-spacing
- Use 6px for buttons
- Composite product UI mockups inside 12px containers with subtle Level 2 shadows
- Use near-black #171717 on the emerald button (not white)
- Apply system mono for every code block

## 禁止

- Don't introduce additional accent colors as system colors
- Don't bump display weight above 500
- Don't use pill-shaped buttons; the brand's button radius is square-ish 6px
- Don't use white text on the emerald button
- Don't add atmospheric gradients to hero bands

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Wide | ≥ 1440px | Full container width; product mockups at full scale |
| Desktop | 1024–1440px | Default content max-width; pricing 4-up |
| Tablet | 768–1023px | Pricing 2-up; mockups simplify to single panel |
| Mobile | < 768px | Pricing 1-up; hamburger nav; display drops 64 → 36px |

- Display tiers stair-step 64 → 48 → 36 → 28 → 22px.
- Product UI mockups simplify to a single primary panel on mobile.
- Pricing tiers stair-step 4-up → 2-up → 1-up; dark featured tier always distinguished.
