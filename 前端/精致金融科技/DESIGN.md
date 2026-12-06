---
version: alpha
name: Stripi-Inspired-design-analysis
description: "精致金融科技：浅色界面，画布 #ffffff，主色 #533afd，正文色 #0d253d，标题字体 sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif，卡片圆角 12px。"

colors:
  primary: "#533afd"
  primary-deep: "#4434d4"
  primary-press: "#2e2b8c"
  primary-soft: "#665efd"
  primary-bg-subdued-hover: "#b9b9f9"
  brand-dark-900: "#1c1e54"
  ink: "#0d253d"
  ink-secondary: "#273951"
  ink-mute: "#64748d"
  ink-mute-2: "#61718a"
  on-primary: "#ffffff"
  canvas: "#ffffff"
  canvas-soft: "#f6f9fc"
  canvas-cream: "#f5e9d4"
  hairline: "#e3e8ee"
  hairline-input: "#a8c3de"
  ruby: "#ea2261"
  magenta: "#f96bee"
  lemon: "#9b6829"
  shadow-blue: "#003770"

typography:
  display-xxl:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 56px
    fontWeight: 300
    lineHeight: 1.03
    letterSpacing: -1.4px
    fontFeature: ss01
  display-xl:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 48px
    fontWeight: 300
    lineHeight: 1.15
    letterSpacing: -0.96px
    fontFeature: ss01
  display-lg:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 32px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.64px
    fontFeature: ss01
  display-md:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 26px
    fontWeight: 300
    lineHeight: 1.12
    letterSpacing: -0.26px
    fontFeature: ss01
  heading-lg:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 22px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.22px
    fontFeature: ss01
  heading-md:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 20px
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: -0.2px
    fontFeature: ss01
  heading-sm:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 18px
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: 0
    fontFeature: ss01
  body-lg:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: 0
    fontFeature: ss01
  body-md:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 15px
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: 0
    fontFeature: ss01
  body-tabular:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: -0.42px
    fontFeature: tnum
  button-md:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: 0
    fontFeature: ss01
  button-sm:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: 0
    fontFeature: ss01
  caption:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: -0.39px
    fontFeature: tnum
  micro:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 11px
    fontWeight: 300
    lineHeight: 1.4
    letterSpacing: 0
    fontFeature: ss01
  micro-cap:
    fontFamily: "sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif"
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: 0.1px
    fontFeature: ss01

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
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
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  button-primary-pill-pressed:
    backgroundColor: "{colors.primary-press}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  button-on-dark:
    backgroundColor: "{colors.brand-dark-900}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
  text-input-focused:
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
    backgroundColor: "{colors.brand-dark-900}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-cream-band:
    backgroundColor: "{colors.canvas-cream}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  card-dashboard-mockup:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-tabular}"
    rounded: "{rounded.lg}"
    padding: 24px
  pill-tag-soft:
    backgroundColor: "{colors.primary-bg-subdued-hover}"
    textColor: "{colors.primary-deep}"
    typography: "{typography.micro-cap}"
    rounded: "{rounded.pill}"
    padding: 4px 8px
  nav-bar-on-mesh:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 16px 24px
  link-on-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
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

# 精致金融科技 · Stripi-Inspired-design-analysis

**定位**：Gradient-mesh backdrop on every marketing；Single-indigo CTA hierarchy: filled；Sohne thin display tier with negative

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #533afd | brand's signature CTA color |
| primary-deep | #4434d4 | deeper indigo used in gradient mid-stops and as the press-state… |
| primary-press | #2e2b8c | Pressed-state lift of the primary |
| primary-soft | #665efd | lighter indigo used in product-UI accents and chart highlights |
| primary-bg-subdued-hover | #b9b9f9 | Pale indigo fill used as soft tag background |
| brand-dark-900 | #1c1e54 | deep navy used on the featured pricing tier and dashboard chrome |
| ink | #0d253d | Default body text color across the brand |
| ink-secondary | #273951 | Secondary text on white |
| ink-mute | #64748d | Helper text, captions, table labels |
| ink-mute-2 | #61718a | Near-equivalent to ink-mute used in nav |
| on-primary | #ffffff | Text on indigo / dark-navy surfaces |
| canvas | #ffffff | Default page background |
| canvas-soft | #f6f9fc | Cool-tinted off-white used on feature bands beneath the… |
| canvas-cream | #f5e9d4 | Warm cream used as a feature-band fill |
| hairline | #e3e8ee | 1px borders on cards and tables |
| hairline-input | #a8c3de | Slightly cooler hairline used on form inputs |
| ruby | #ea2261 | Gradient accent and chart highlight; never a button |
| magenta | #f96bee | Brighter pink stop in gradient meshes |
| lemon | #9b6829 | Warm sherbet stop in gradient backdrops |
| shadow-blue | #003770 |  |

## 字体

字体族：sohne-var, 'SF Pro Display', system-ui, -apple-system, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 56px | 300 | 1.03 | -1.4px | Hero headline |
| display-xl | 48px | 300 | 1.15 | -0.96px | Section opener |
| display-lg | 32px | 300 | 1.1 | -0.64px | Card title / sub-section |
| display-md | 26px | 300 | 1.12 | -0.26px | Compact card title |
| heading-lg | 22px | 300 | 1.1 | -0.22px | Pricing tier name |
| heading-md | 20px | 300 | 1.4 | -0.2px | Section sub-heading |
| heading-sm | 18px | 300 | 1.4 | 0 | Mini-section label |
| body-lg | 16px | 300 | 1.4 | 0 | Marketing body lead |
| body-md | 15px | 300 | 1.4 | 0 | Default UI body |
| body-tabular | 14px | 300 | 1.4 | -0.42px | Money / numeric tables (uses tnum) |
| button-md | 16px | 400 | 1.0 | 0 | Pill button label |
| button-sm | 14px | 400 | 1.0 | 0 | Compact pill label |
| caption | 13px | 400 | 1.4 | -0.39px | Helper, table labels |
| micro | 11px | 300 | 1.4 | 0 | Fine print |
| micro-cap | 10px | 400 | 1.15 | 0.1px | All-caps eyebrow |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 64px

- Base unit: 8px (with 2 / 4 / 12 sub-tokens for fine work).
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 64px.
- Section padding: 64–96px on marketing surfaces; 32–48px on dashboard / product surfaces.
- Card internal padding: 32px on feature cards; 24px on dashboard mockups.
- Marketing pages center in a ~1200px container with the gradient mesh extending edge-to-edge above.
- Pricing collapses 4-up → 2-up → 1-up at 1024 / 768 breakpoints.
- Dashboard product mockups use their own internal grids (12-col tables, 3-col card grids) rendered as static composites.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Hairline tags, table chrome |
| sm | 6px | Form inputs |
| md | 8px | Compact cards, alerts |
| lg | 12px | Pricing cards, feature cards |
| xl | 16px | Dashboard product mockup chrome |
| pill | 9999px | All buttons, tag pills |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat | Default surface |
| 1 | `box-shadow: rgba(0,55,112,0.08) 0 1px 3px` | Card lift on white |
| 2 | `box-shadow: rgba(0,55,112,0.08) 0 8px 24px, rgba(0,55,112,0.04) 0 2px 6px` | Floating panels, dashboard mockup chrome |
| 3 | Gradient mesh backdrop | The brand's primary depth medium — atmospheric color rather than literal shadow |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary-pill | #533afd | #ffffff | 16px | 9999px | 8px 16px |  | the dominant CTA system-wide |
| button-primary-pill-pressed | #2e2b8c | #ffffff | 16px | 9999px | 8px 16px |  | 按下态 |
| button-secondary | #ffffff | #533afd | 16px | 9999px | 8px 16px | 1px solid #533afd border | outline-style alternative |
| button-on-dark | #1c1e54 | #ffffff | 16px | 9999px | 8px 16px |  | used on dashboard / dark surfaces |
| text-input | #ffffff | #0d253d | 15px | 6px | 8px 12px | 1px #a8c3de border | standard form field |
| text-input-focused | #ffffff | #0d253d | 15px | 6px | 8px 12px |  | 聚焦态 |
| card-feature-light | #ffffff | #0d253d | 15px | 12px | 32px | 1px #e3e8ee border | feature explanation card on white |
| card-pricing | #ffffff | #0d253d | 15px | 12px | 32px | 1px #e3e8ee border | standard pricing tier |
| card-pricing-featured | #1c1e54 | #ffffff | 15px | 12px | 32px |  | the inverted dark featured tier |
| card-cream-band | #f5e9d4 | #0d253d | 15px | 12px | 32px |  | warm interlude card |
| card-dashboard-mockup | #ffffff | #0d253d | 14px | 12px | 24px |  | composited dashboard / product UI screenshot |
| pill-tag-soft | #b9b9f9 | #4434d4 | 10px | 9999px | 4px 8px |  | subdued indigo tag |
| nav-bar-on-mesh | #ffffff | #0d253d | 15px | 4px | 16px 24px |  | top nav floating over the gradient hero |
| link-on-light | #ffffff | #533afd | 15px | 4px | 0px |  | inline links on light surfaces |
| footer-light | #ffffff | #64748d | 13px | 4px | 64px 24px |  | site-wide footer |

## 必须

- Reserve #533afd for filled CTAs and inline link emphasis
- Apply the gradient mesh to every marketing hero; bare-canvas heroes feel off-brand
- Render display tiers at weight 300 with negative letter-spacing
- Use font-feature-settings: "tnum" on every money / numeric cell
- Apply font-feature-settings: "ss01" globally on the body element
- Pair every feature explanation with a composited product UI mockup; the brand's argument is "look…

## 禁止

- Don't bump display weight above 300
- Don't add new accent colors outside the documented gradient stops (cream / orange / lavender /…
- Don't use the indigo #533afd as a body-text color
- Don't shrink button padding below 8px 16px
- Don't render money cells without tnum
- Don't replace the pill shape with rounded-rectangles for buttons

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Wide | ≥ 1440px | Full gradient mesh edge-to-edge; dashboard composite at full scale |
| Desktop | 1024–1440px | Default content max-width; pricing 4-up |
| Tablet | 768–1023px | Pricing 2-up; dashboard composite simplifies to 2 panels |
| Mobile | < 768px | Pricing 1-up; hamburger nav; display drops 56 → 36px |

- Display tiers stair-step 56 → 48 → 32 → 26 → 22px through the breakpoints.
- Gradient mesh re-tiles on mobile to preserve the wash without disappearing.
- Dashboard composites simplify to single-panel mockups on mobile; the multi-layer composition only renders at desktop+.
- Pricing tiers stair-step 4-up → 2-up → 1-up.

## 其他参数

- Pill buttons hit ≥ 40×40px on mobile via padding scaling. On smaller screens,
