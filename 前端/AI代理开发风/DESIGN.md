---
version: alpha
name: Voltagent-Inspired-design-analysis
description: "AI代理开发风：深色界面，画布 #101010，主色 #00d992，正文色 #f2f2f2，标题字体 Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif，卡片圆角 8px。"

colors:
  primary: "#00d992"
  primary-soft: "#2fd6a1"
  primary-deep: "#10b981"
  on-primary: "#101010"
  ink: "#f2f2f2"
  ink-strong: "#ffffff"
  body: "#bdbdbd"
  mute: "#8b949e"
  hairline: "#3d3a39"
  hairline-soft: "#b8b3b0"
  canvas: "#101010"
  canvas-soft: "#1a1a1a"
  canvas-text-soft: "#f5f6f7"

typography:
  display-xl:
    fontFamily: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif
    fontSize: 60px
    fontWeight: 400
    lineHeight: 60px
    letterSpacing: -0.65px
  display-lg:
    fontFamily: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif
    fontSize: 36px
    fontWeight: 400
    lineHeight: 40px
    letterSpacing: -0.9px
  display-md:
    fontFamily: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.6px
  display-sm:
    fontFamily: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
  eyebrow-mono:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 2.52px
  eyebrow-uppercase:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 18px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0.45px
  body-lg:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
  body-md:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
  body-md-strong:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
  body-sm:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
  body-sm-strong:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 600
    lineHeight: 23px
  caption:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  caption-strong:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
  code:
    fontFamily: SFMono-Regular, Menlo, Monaco, Consolas, Liberation Mono, monospace
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
  code-strong:
    fontFamily: SFMono-Regular, Menlo, Monaco, Consolas, monospace
    fontSize: 13px
    fontWeight: 550
    lineHeight: 16px
  button-md:
    fontFamily: Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px
  4xl: 40px
  5xl: 48px
  6xl: 64px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    padding: "{spacing.md} {spacing.3xl}"
  nav-link:
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  button-outline-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  button-ghost-green:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary-soft}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  button-pill-tag:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.pill}"
    padding: "{spacing.xs} {spacing.md}"
  text-input:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  card-feature:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  card-feature-emphasized:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  code-mockup:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  code-inline-chip:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.canvas-text-soft}"
    typography: "{typography.code}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xxs} {spacing.sm}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: "{spacing.5xl} {spacing.3xl}"
  content-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.5xl} {spacing.3xl}"
  green-divider-band:
    backgroundColor: "{colors.canvas}"
    borderColor: "{colors.primary}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: "{spacing.4xl} {spacing.3xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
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
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.2xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.md}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# AI代理开发风 · Voltagent-Inspired-design-analysis

**定位**：A single electric-green accent；Dark canvas is the only page surface；Hairline-bordered feature cards are the

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00d992 | single brand accent |
| primary-soft | #2fd6a1 | slightly more muted green used inside button-ghost variants and… |
| primary-deep | #10b981 | darker green used for inline link colour in body copy |
| on-primary | #101010 | primary 上的文字 |
| ink | #f2f2f2 | Default text colour on the dark canvas |
| ink-strong | #ffffff | Pure-white text for hero headlines and high-emphasis copy |
| body | #bdbdbd | Secondary text |
| mute | #8b949e | captions, fine print, footer secondary lines |
| hairline | #3d3a39 | feature cards, buttons, dividers between rows |
| hairline-soft | #b8b3b0 | lighter divider tint used in rare on-light secondary contexts |
| canvas | #101010 | default near-black page background |
| canvas-soft | #1a1a1a | slightly lighter dark fill used inside code blocks and form… |
| canvas-text-soft | #f5f6f7 | Used inside code mockups to keep code colour just slightly… |

## 字体

字体族：Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif、Inter, system-ui, -apple-system, sans-serif、SFMono-Regular, Menlo, Monaco, Consolas, Liberation Mono, monospace、SFMono-Regular, Menlo, Monaco, Consolas, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 60px | 400 | 60px | -0.65px | Hero headline ("AI Agent Engineering Platform"). |
| display-lg | 36px | 400 | 40px | -0.9px | Section headlines. |
| display-md | 24px | 700 | 32px | -0.6px | Sub-section / card-title displays. |
| display-sm | 20px | 600 | 28px |  | Card titles in dense grids. |
| eyebrow-mono | 14px | 600 | 20px | 2.52px | UPPERCASE eyebrow tags ("EVERYTHING YOU NEED"). |
| eyebrow-uppercase | 18px | 600 | 28px | 0.45px | Larger uppercase eyebrows above hero subsections. |
| body-lg | 18px | 400 | 28px |  | Lead paragraphs. |
| body-md | 16px | 400 | 26px |  | Default body paragraph. |
| body-md-strong | 16px | 600 | 24px |  | Bolded inline body. |
| body-sm | 14px | 400 | 20px |  | Secondary body. |
| body-sm-strong | 14px | 600 | 23px |  | Bold caption / pill-tag labels. |
| caption | 12px | 400 | 16px |  | Fine print. |
| caption-strong | 12px | 500 | 16px |  | Bold caption. |
| code | 13px | 400 | 18px |  | Code blocks, inline command snippets. |
| code-strong | 13px | 550 | 16px |  | Emphasised inline code (the SF Mono "almost-bold" weight). |
| button-md | 16px | 600 | 24px |  | Button labels. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px

- Base unit: 4 px; small 5 / 6.4 px values appear inside code-mockup line-height compensation.
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 20px 20 px · 24px 24 px · 32px 32 px · 40px 40 px · 48px 48 px · 64px 64 px.
- Section padding: hero + content bands use 48px 48 px top/bottom.
- Card interior padding: feature cards sit at 24px 24 px.
- Marketing container centres at roughly 1200 – 1400 px; content stays edge-to-edge in colour with horizontal gutters of 32px on desktop.
- Feature-card grids: 2-up to 3-up at desktop, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed bands. |
| xs | 4px | Smallest inline pills, code inline chips. |
| sm | 6px | Default button and input radius. |
| md | 8px | Card chrome, code-block chrome. |
| pill | 9999px | Inline status tags ("Live", "Beta"). |
| full | 9999px | Circular icon containers. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Full-bleed bands. |
| Level 1 — Hairline | 1 px solid `#3d3a39` border on `#101010`. | Default for every feature card and button. |
| Level 2 — Inset Glow | `0 0 15px rgba(92, 88, 85, 0.2)` subtle outer glow. | Hovering / featured cards. |
| Level 3 — Modal Stack | `0 20px 60px rgba(0,0,0,0.7), 0 0 0 1px rgba(148,163,184,0.1) inset` heavy drop + inset ring. | Modal / dialog surfaces in-product. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #101010 | #f2f2f2 | 14px |  | 12px 32px |  | the sticky top nav on dark |
| nav-link |  | #bdbdbd | 14px |  |  |  | link items in nav |
| button-primary | #00d992 | #101010 | 16px | 6px | 12px 16px |  | the electric-green CTA |
| button-outline-on-dark | #101010 | #f2f2f2 | 16px | 6px | 12px 16px |  | the hairline-on-dark secondary button |
| button-ghost-green | #101010 | #2fd6a1 | 16px | 6px | 12px 16px | 无边框 | text-only with green label, for tertiary actions |
| button-pill-tag | #101010 | #f2f2f2 | 14px | 9999px | 4px 12px |  | the inline pill for category tags / status labels |
| text-input | #1a1a1a | #f2f2f2 | 14px | 6px | 12px 16px |  | the standard text input on dark |
| card-feature | #101010 | #f2f2f2 | 16px | 8px | 24px |  | the default feature card |
| card-feature-emphasized | #101010 | #f2f2f2 | 16px | 8px | 20px |  | the same card with a 3 px hairline border for emphasis |
| code-mockup | #101010 | #f2f2f2 | 13px | 8px | 20px |  | the dark code-editor card with copy-to-clipboard affordance |
| code-inline-chip | #1a1a1a | #f5f6f7 | 13px | 6px | 2px 8px |  | the inline command snippet pill |
| hero-band | #101010 | #f2f2f2 | 60px |  | 48px 32px |  | the dark hero band with the 60-px Inter headline |
| content-band | #101010 | #f2f2f2 | 36px |  | 48px 32px |  | the standard content band hosting feature grids |
| green-divider-band | #101010 |  |  |  |  |  | a thin green-glow band that occasionally separates major sections |
| footer | #101010 | #bdbdbd | 14px |  | 40px 32px |  | the dark footer band |
| ex-pricing-tier | #1a1a1a | #f2f2f2 |  | 8px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #f2f2f2 | #101010 |  | 8px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #1a1a1a |  |  | 8px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #101010 |  |  | 8px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #101010 |  |  | 6px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #1a1a1a |  |  | 8px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #101010 |  |  | 8px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #1a1a1a |  |  | 8px | 32px |  | Empty-state illustration frame |
| ex-toast | #101010 |  | 14px | 8px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #00d992 for every primary CTA, the lightning logo glyph, and live-status…
- Use the dark #101010 as the only page surface
- Build cards with 1 px #3d3a39 borders, not shadows
- Pair Inter (sentence-case) with SF Mono (inline code, command snippets)
- Use 6px 6 px for buttons, 8px 8 px for cards, 9999px 9999 px only for…

## 禁止

- Don't introduce a light-mode counterpart
- Don't use the primary green as a body-text fill
- Don't drop a soft drop-shadow on cards
- Don't render the hero headline in heavy weight (700+)
- Don't replace Inter or SF Mono with a different family

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hero 60→32 px; cards 1-up; nav hamburger. |
| Tablet | 768–1023px | Cards 2-up; nav stays horizontal. |
| Desktop | ≥ 1024px | Full 3-up card grids. |

## 其他参数

- Buttons render at ~44 px tall (12 px vertical padding + 24 px line-height).
