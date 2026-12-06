---
version: alpha
name: Mercury Analysis
description: "初创企业金融风：浅色界面，画布 #fbfcfd，主色 #5266eb，正文色 #28253b，标题字体 arcadiaDisplay，卡片圆角 16px。"

colors:
  primary: "#5266eb"
  on-primary: "#ffffff"
  periwinkle: "#9cb4e8"
  canvas: "#fbfcfd"
  surface: "#ffffff"
  surface-tint: "#fbfbff"
  lavender: "#edecfb"
  night: "#171721"
  night-raised: "#1e1e2a"
  ink: "#28253b"
  ink-secondary: "#554e7b"
  on-dark: "#ededf3"
  fog: "#c3c3cc"
  slate: "#70707d"

typography:
  display:
    fontFamily: arcadiaDisplay
    fontSize: 52px
    fontWeight: 480
    lineHeight: 1.1
    letterSpacing: 0
  stat:
    fontFamily: arcadiaDisplay
    fontSize: 60px
    fontWeight: 480
    lineHeight: 1.1
    letterSpacing: 0
  heading-1:
    fontFamily: arcadiaDisplay
    fontSize: 42px
    fontWeight: 480
    lineHeight: 1.15
    letterSpacing: 0.42px
  heading-2:
    fontFamily: arcadiaDisplay
    fontSize: 28px
    fontWeight: 480
    lineHeight: 1.2
    letterSpacing: 0.42px
  lead:
    fontFamily: arcadiaDisplay
    fontSize: 24px
    fontWeight: 480
    lineHeight: 1.2
    letterSpacing: 0.48px
  body-lg:
    fontFamily: arcadia
    fontSize: 18px
    fontWeight: 360
    lineHeight: 1.35
    letterSpacing: 0
  body:
    fontFamily: arcadia
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  ui:
    fontFamily: arcadia
    fontSize: 16px
    fontWeight: 420
    lineHeight: 1
    letterSpacing: 0
  ui-sm:
    fontFamily: arcadia
    fontSize: 14px
    fontWeight: 420
    lineHeight: 1
    letterSpacing: 0.07px
  eyebrow:
    fontFamily: arcadia
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.28px
  legal:
    fontFamily: arcadia
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.24px

rounded:
  none: 0px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 32px
  pill: 40px
  full: 9999px

spacing:
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  huge: 40px
  section: 80px
  section-lg: 128px

components:
  # ─── Brand-native components (extracted) ───
  nav-bar:
    backgroundColor: "{colors.night}"
    textColor: "{colors.on-dark}"
    typography: "{typography.ui}"
    rounded: "{rounded.none}"
    padding: "16px 32px"
    height: 72px

  nav-link:
    textColor: "{colors.on-dark}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui}"
    rounded: "{rounded.xl}"
    padding: "0px 20px"
    height: 40px

  button-glass-dark:
    backgroundColor: "rgba(175, 178, 206, 0.2)"
    textColor: "{colors.on-dark}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-tint-dark:
    backgroundColor: "rgba(156, 180, 232, 0.2)"
    textColor: "{colors.on-dark}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-tint-light:
    backgroundColor: "rgba(82, 102, 235, 0.1)"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-outline-light:
    backgroundColor: "rgba(112, 115, 147, 0.1)"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.pill}"
    padding: "0px 20px"
    height: 40px

  button-small:
    backgroundColor: "rgba(82, 102, 235, 0.1)"
    textColor: "{colors.ink}"
    typography: "{typography.ui-sm}"
    rounded: "{rounded.pill}"
    padding: "0px 16px"
    height: 32px

  button-icon-round:
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"

  text-input:
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.xl}"
    padding: "0px 0px 0px 20px"
    height: 46px

  email-capture:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"

  feature-card-dark:
    backgroundColor: "{colors.night-raised}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"

  feature-card-light:
    backgroundColor: "{colors.lavender}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-2}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"

  pricing-card:
    backgroundColor: "{colors.surface-tint}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-2}"
    rounded: "{rounded.md}"

  pricing-tier-column:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"

  toggle-switch:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink-secondary}"
    typography: "{typography.ui}"
    rounded: "{rounded.full}"

  accordion-row:
    textColor: "{colors.ink}"
    typography: "{typography.ui-sm}"
    rounded: "{rounded.none}"
    padding: "10px 0px"

  eyebrow-label:
    textColor: "{colors.ink-secondary}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.none}"

  stat-block:
    textColor: "{colors.on-dark}"
    typography: "{typography.stat}"
    rounded: "{rounded.none}"

  quote-block:
    textColor: "{colors.ink}"
    typography: "{typography.lead}"
    rounded: "{rounded.none}"

  logo-strip:
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"

  site-footer:
    backgroundColor: "{colors.night}"
    textColor: "{colors.on-dark}"
    typography: "{typography.legal}"
    rounded: "{rounded.none}"

  # ─── Examples (illustrative, kit-mirror) ───

  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.fog}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    item-divider: "{colors.fog}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.surface}"
    headerTypography: "{typography.eyebrow}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.fog}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.huge}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body}"
---

# 初创企业金融风 · Mercury Analysis

**定位**：Two native surface worlds: a dark homepage；A single saturated action colour；Secondary actions as translucent capsules

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #5266eb | "Open account" pills, the annual-pricing toggle, the brand… |
| on-primary | #ffffff | labels on indigo |
| periwinkle | #9cb4e8 | used at 20% opacity as the fill of the "Contact sales" pill on… |
| canvas | #fbfcfd | light page background for the product and pricing pages |
| surface | #ffffff | tier columns inside the pricing card, and the email-capture… |
| surface-tint | #fbfbff | pricing comparison card wrapper, a whisper cooler than white |
| lavender | #edecfb | feature and product cards on light pages |
| night | #171721 | nav bar, homepage canvas, and footer on every page |
| night-raised | #1e1e2a | feature and spotlight cards on the dark homepage |
| ink | #28253b | headlines and body on light pages |
| ink-secondary | #554e7b | descriptions, captions and eyebrows on light pages |
| on-dark | #ededf3 | headlines and primary text on night surfaces |
| fog | #c3c3cc | secondary text on night surfaces, nav eyebrows, and 1px rules… |
| slate | #70707d | 1px dividers between list rows on the dark homepage |

## 字体

字体族：arcadiaDisplay、arcadia

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 52px | 480 | 1.1 | 0 | Hero headlines |
| stat | 60px | 480 | 1.1 | 0 | Large stat numerals ("300K+") |
| heading-1 | 42px | 480 | 1.15 | 0.42px | Section headlines |
| heading-2 | 28px | 480 | 1.2 | 0.42px | Card titles, plan names |
| lead | 24px | 480 | 1.2 | 0.48px | Lead statements, pull quotes |
| body-lg | 18px | 360 | 1.35 | 0 | Card descriptions, intro copy |
| body | 16px | 400 | 1.4 | 0 | Default body copy |
| ui | 16px | 420 | 1 | 0 | Buttons, nav, inputs |
| ui-sm | 14px | 420 | 1 | 0.07px | Small pills, accordion labels |
| eyebrow | 14px | 500 | 1 | 0.28px | Uppercase eyebrows ("COMPARE PLANS") |
| legal | 12px | 400 | 1.4 | 0.24px | Disclaimers, footer fine print |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：8px / 12px / 16px / 20px / 24px / 32px / 40px / 80px / 128px

- Base unit: 8px.
- Tokens: 8px · 12px · 16px · 20px · 24px · 32px · 40px · 80px · 128px.
- Cards pad 32px and pills pad 20px horizontally. Sections are separated by 80px to 128px of vertical space on every page.
- Content is centered in a column of roughly 1100–1200px. Headlines are narrower (~600px) and centered.
- Feature cards run in 2- and 3-up grids. The pricing card is a 3-column comparison table about 900px wide.
- Card grids reflow 3 → 2 → 1 columns.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Nav, footer, table columns |
| xs | 4px | Small tags, checkboxes |
| sm | 8px | Images, small controls, selects |
| md | 12px | Feature cards, pricing card, regions |
| lg | 16px | Larger panels and media frames |
| xl | 32px | Primary "Open account" pill, input left edge |
| pill | 40px | Secondary and nav pills |
| full | 9999px | Round icon buttons, toggles, email capture |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No shadow; separated by fill colour | Canvas, cards, pills |
| 1 — Soft stack | Very faint layered shadow (≈2–9% ink) | Pricing card and product mockups on light pages |
| 2 — Glow | Photography and luminous illustrations on `#171721` | Homepage hero and feature art |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #171721 | #ededf3 | 16px | 0px | 16px 32px |  |  |
| nav-link |  | #ededf3 | 16px | 40px | 0px 20px |  |  |
| button-primary | #5266eb | #ffffff | 16px | 32px | 0px 20px |  |  |
| button-glass-dark | rgba(175, 178, 206, 0.2) | #ededf3 | 16px | 40px | 0px 20px |  |  |
| button-tint-dark | rgba(156, 180, 232, 0.2) | #ededf3 | 16px | 40px | 0px 20px |  |  |
| button-tint-light | rgba(82, 102, 235, 0.1) | #28253b | 16px | 40px | 0px 20px |  |  |
| button-outline-light | rgba(112, 115, 147, 0.1) | #28253b | 16px | 40px | 0px 20px |  |  |
| button-small | rgba(82, 102, 235, 0.1) | #28253b | 14px | 40px | 0px 16px |  |  |
| button-icon-round |  | #ededf3 |  | 9999px |  |  |  |
| text-input |  | #28253b | 16px | 32px | 0px 20px |  | 输入框 |
| email-capture | #ffffff | #28253b | 16px | 9999px |  |  |  |
| feature-card-dark | #1e1e2a | #ededf3 | 28px | 12px | 32px |  |  |
| feature-card-light | #edecfb | #28253b | 28px | 12px | 32px |  |  |
| pricing-card | #fbfbff | #28253b | 28px | 12px |  |  |  |
| pricing-tier-column | #ffffff | #28253b | 16px | 0px |  |  |  |
| toggle-switch | #5266eb | #554e7b | 16px | 9999px |  |  |  |
| accordion-row |  | #28253b | 14px | 0px | 10px 0px |  |  |
| eyebrow-label |  | #554e7b | 14px | 0px |  |  |  |
| stat-block |  | #ededf3 | 60px | 0px |  |  |  |
| quote-block |  | #28253b | 24px | 0px |  |  |  |
| logo-strip |  | #ededf3 |  | 0px |  |  |  |
| site-footer | #171721 | #ededf3 | 12px | 0px |  |  |  |
| ex-pricing-tier | #ffffff | #28253b |  | 12px | 32px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #28253b | #ffffff |  | 12px | 32px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #ffffff |  |  | 12px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 12px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #fbfcfd |  |  | 8px | 8px 12px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #ffffff |  |  | 12px | 32px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 12px | 32px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #ffffff |  |  | 12px | 40px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 16px | 12px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Use #5266eb for the single most important action on a view, usually "Open account"
- Make secondary actions translucent pills (40px): lavender-grey or periwinkle on dark…
- Frame light pages with the #171721 nav and footer
- Keep type light: 18px at 360, UI at 420, headlines at 480
- Separate cards from the canvas with fill (#edecfb, #1e1e2a) rather than…
- Center section headlines and give sections 80px or more of vertical space

## 禁止

- Don't use more than one solid #5266eb button in a group
- Don't set text in heavy bold weights
- Don't use hard outlined buttons or square corners on actions
- Don't put light-world ink (#28253b) on night surfaces or #ededf3 on the light canvas
- Don't add strong drop shadows
- Don't introduce status greens or oranges into the chrome

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop | ≥ 1200px | Full nav with dropdown pills; 3-up grids; split sections side by side |
| Laptop | 1024–1199px | Narrower container; headlines scale down fluidly |
| Tablet | 768–1023px | Grids go 2-up; split sections stack |
| Mobile | < 768px | Nav collapses to a menu; single-column cards; the pricing table becomes stacked tiers |

## 其他参数

- Keep the light weights, and add about 0.01em of tracking at display sizes to match arcadiaDisplay's open fit.
- On touch devices, pad hit areas to 44px.
- with a 1px border at 36%) holding an #ededf3 label.
- `button-outline-light`：button-outline-light: a grey-violet pill at 10% opacity with a 1px border at 22% and an
