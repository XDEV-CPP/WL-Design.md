---
version: alpha
name: xAI-Inspired-design-analysis
description: "极简神秘主义：深色界面，画布 #0a0a0a，主色 #ffffff，正文色 #ffffff，标题字体 universalSans, Inter, system-ui, -apple-system, sans-serif。"

colors:
  primary: "#ffffff"
  on-primary: "#0a0a0a"
  ink: "#ffffff"
  ink-hover: "#fafaf7"
  body: "#dadbdf"
  body-mid: "#7d8187"
  mute: "#7d8187"
  hairline: "#212327"
  canvas: "#0a0a0a"
  canvas-soft: "#1a1c20"
  canvas-card: "#191919"
  canvas-mid: "#363a3f"
  accent-sunset: "#ff7a17"
  accent-sunset-soft: "#ffc285"
  accent-dusk: "#7c3aed"
  accent-twilight: "#c4b5fd"
  accent-breeze: "#a0c3ec"
  accent-midnight: "#0d1726"

typography:
  display-xl:
    fontFamily: universalSans, Inter, system-ui, -apple-system, sans-serif
    fontSize: 96px
    fontWeight: 400
    lineHeight: 96px
    letterSpacing: -2.4px
  display-lg:
    fontFamily: universalSans, Inter, system-ui, sans-serif
    fontSize: 72px
    fontWeight: 400
    lineHeight: 72px
    letterSpacing: -1.8px
  display-md:
    fontFamily: universalSans, Inter, system-ui, sans-serif
    fontSize: 48px
    fontWeight: 400
    lineHeight: 48px
    letterSpacing: -1.2px
  display-sm:
    fontFamily: universalSans, Inter, system-ui, sans-serif
    fontSize: 32px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: -0.6px
  display-xs:
    fontFamily: universalSans, Inter, system-ui, sans-serif
    fontSize: 20px
    fontWeight: 400
    lineHeight: 28px
  body-lg:
    fontFamily: universalSans, Inter, system-ui, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
  body-md:
    fontFamily: universalSans, Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-sm:
    fontFamily: universalSans, Inter, system-ui, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  caption-mono:
    fontFamily: GeistMono, ui-monospace, SFMono-Regular, Menlo, Monaco, monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 1.4px
  caption-mono-sm:
    fontFamily: GeistMono, ui-monospace, SFMono-Regular, Menlo, monospace
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 1.2px
  button-md:
    fontFamily: universalSans, Inter, system-ui, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px

rounded:
  none: 0px
  sm: 8px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
  3xl: 48px
  4xl: 64px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: "{spacing.md} {spacing.xl}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    borderColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.xs} {spacing.md}"
  button-outline-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm} {spacing.lg}"
  button-outline-sm:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "{spacing.xs} {spacing.md}"
  text-input:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  card-content:
    backgroundColor: "{colors.canvas-card}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  card-feature-product:
    backgroundColor: "{colors.canvas-card}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: "{spacing.4xl} {spacing.xl}"
  content-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    padding: "{spacing.4xl} {spacing.xl}"
  eyebrow-mono:
    textColor: "{colors.ink}"
    typography: "{typography.caption-mono}"
  divider-hairline:
    borderColor: "{colors.hairline}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.caption-mono}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.sm}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 极简神秘主义 · xAI-Inspired-design-analysis

**定位**：A single near-black canvas with white；Universal Sans weight 400 for display；Every button is a 9999px outline

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ffffff | used as button outline, button-primary fill, all display text |
| on-primary | #0a0a0a | primary 上的文字 |
| ink | #ffffff | Default text on canvas |
| ink-hover | #fafaf7 | Slightly off-white used for hover states (filtered out per… |
| body | #dadbdf | Secondary body text |
| body-mid | #7d8187 | Mid-emphasis body and mute text |
| mute | #7d8187 |  |
| hairline | #212327 | 1 px solid dividers on dark surfaces |
| canvas | #0a0a0a | default near-black page background |
| canvas-soft | #1a1c20 | slightly lighter dark fill used for hovered nav items and… |
| canvas-card | #191919 | charcoal card fill used inside product-feature cards |
| canvas-mid | #363a3f | mid-dark used for nested surfaces and code mockup backgrounds |
| accent-sunset | #ff7a17 | warm orange used inside product illustrations and accent moments |
| accent-sunset-soft | #ffc285 | lighter variant of the sunset accent |
| accent-dusk | #7c3aed | Deep purple used inside product illustrations |
| accent-twilight | #c4b5fd | illustrative accent |
| accent-breeze | #a0c3ec | illustrative accent |
| accent-midnight | #0d1726 | Deep blue-black for illustrative backgrounds |

## 字体

字体族：universalSans, Inter, system-ui, -apple-system, sans-serif、universalSans, Inter, system-ui, sans-serif、GeistMono, ui-monospace, SFMono-Regular, Menlo, Monaco, monospace、GeistMono, ui-monospace, SFMono-Regular, Menlo, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 96px | 400 | 96px | -2.4px | Maximum hero scale. |
| display-lg | 72px | 400 | 72px | -1.8px | Sub-hero displays. |
| display-md | 48px | 400 | 48px | -1.2px | Section headlines. |
| display-sm | 32px | 400 | 36px | -0.6px | Card-cluster headings. |
| display-xs | 20px | 400 | 28px |  | Inline displays. |
| body-lg | 18px | 400 | 28px |  | Lead paragraphs. |
| body-md | 16px | 400 | 24px |  | Default body. |
| body-sm | 14px | 400 | 20px |  | Secondary body. |
| caption-mono | 14px | 400 | 20px | 1.4px | Section eyebrow (GeistMono uppercase). |
| caption-mono-sm | 12px | 400 | 16px | 1.2px | Small mono labels. |
| button-md | 14px | 400 | 20px |  | Button label. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px

- Base unit: 4 px.
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 24px 24 px · 32px 32 px · 48px 48 px · 64px 64 px.
- Section padding: hero / content bands at 64px 64 px on desktop.
- Card interior padding: 24px 24 px.
- Marketing content centres at ~1200 px.
- Product / announcement card grid: 2-up at desktop, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed bands. |
| sm | 8px | Card chrome (the brand's --radius value). |
| pill | 9999px | Every button — the brand's universal interactive shape. |
| full | 9999px | Circular icon containers. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Default. |
| Level 1 — Hairline | 1 px solid `#212327` border. | Card chrome, button outlines (with translucent white). |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #0a0a0a | #ffffff | 14px |  | 12px 24px |  | the sticky top nav |
| nav-link |  | #ffffff | 14px |  |  |  | link items inside nav |
| button-primary | #ffffff | #0a0a0a | 14px | 9999px | 4px 12px |  | the rare white-filled pill (used on a single Sign Up CTA) |
| button-outline-on-dark | #0a0a0a | #ffffff | 14px | 9999px | 8px 16px |  | the canonical white-outline pill, used for every non-primary CTA |
| button-outline-sm | #0a0a0a | #ffffff | 14px | 9999px | 4px 12px |  | the smaller outline pill used in card-cluster CTAs |
| text-input | #1a1c20 | #ffffff | 16px | 8px | 12px 16px |  | the standard text input on dark |
| card-content | #191919 | #ffffff | 16px | 8px | 24px |  | the default content card |
| card-feature-product | #191919 | #ffffff | 16px | 8px | 24px |  | the product-feature card (Grok / Voice / API) |
| hero-band | #0a0a0a | #ffffff | 96px |  | 64px 24px |  | the dark hero with massive display headline |
| content-band | #0a0a0a | #ffffff | 48px |  | 64px 24px |  | the standard content section |
| eyebrow-mono |  | #ffffff | 14px |  |  |  | the uppercase tracked GeistMono label above every section headline |
| divider-hairline |  |  |  |  |  |  | the 1 px line between section bands |
| footer | #0a0a0a | #dadbdf | 14px |  | 48px 24px |  | the footer band |
| ex-pricing-tier | #1a1c20 | #ffffff |  | 8px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #ffffff | #0a0a0a |  | 8px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #1a1c20 |  |  | 8px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #0a0a0a |  |  | 8px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #0a0a0a |  |  | 8px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #1a1c20 |  |  | 8px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #0a0a0a |  |  | 8px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #1a1c20 |  |  | 8px | 48px |  | Empty-state illustration frame |
| ex-toast | #0a0a0a |  | 14px | 8px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #0a0a0a as the only page surface
- Set hero headlines in 96px Universal Sans weight 400 with -2.4 px tracking
- Use 9999px 9999 px on every interactive element
- Pair Universal Sans (sentence-case) with GeistMono UPPERCASE (eyebrows, labels, metric counters)
- Use white-translucent borders for outline buttons

## 禁止

- Don't introduce a light-mode counterpart
- Don't bold display headlines
- Don't use filled buttons broadly
- Don't drop a drop-shadow on cards
- Don't substitute Universal Sans with a generic geometric sans without adjusting letter-spacing

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hero scales 96 → 48 px; grids 1-up; hamburger nav. |
| Desktop | ≥ 768px | Full hero + 2-up grids. |

## 其他参数

- Display + body — *Inter* weight 400 with -0.04em to -0.02em letter-spacing at display sizes comes closest.
- Buttons render ~32 – 40 px tall (8 vertical padding + 20 line). Mobile inflates touch area to meet WCAG 44 × 44 px.
