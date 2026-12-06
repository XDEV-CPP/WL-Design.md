---
version: alpha
name: Wired-Inspired-design-analysis
description: "未来科技编辑风：浅色界面，画布 #ffffff，主色 #000000，正文色 #000000，标题字体 WiredDisplay, 'Times New Roman', Georgia, serif。"

colors:
  primary: "#000000"
  on-primary: "#ffffff"
  ink: "#000000"
  ink-soft: "#1a1a1a"
  body: "#757575"
  hairline: "#e0e0e0"
  canvas: "#ffffff"
  canvas-soft: "#f5f5f5"
  link: "#057dbc"

typography:
  display-hero:
    fontFamily: WiredDisplay, "Times New Roman", Georgia, serif
    fontSize: 64px
    fontWeight: 400
    lineHeight: 59.52px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: WiredDisplay, "Times New Roman", Georgia, serif
    fontSize: 48px
    fontWeight: 400
    lineHeight: 50.4px
    letterSpacing: -0.4px
  display-md:
    fontFamily: WiredDisplay, "Times New Roman", Georgia, serif
    fontSize: 32px
    fontWeight: 400
    lineHeight: 35.2px
    letterSpacing: -0.3px
  display-sm:
    fontFamily: WiredDisplay, "Times New Roman", Georgia, serif
    fontSize: 26px
    fontWeight: 400
    lineHeight: 28.08px
  display-xs:
    fontFamily: Apercu, "Helvetica Neue", Helvetica, Arial, sans-serif
    fontSize: 20px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: -0.28px
  body-serif-lg:
    fontFamily: BreveText, Georgia, "Times New Roman", serif
    fontSize: 19px
    fontWeight: 400
    lineHeight: 27.93px
    letterSpacing: 0.108px
  body-serif-md:
    fontFamily: BreveText, Georgia, "Times New Roman", serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0.09px
  body-md:
    fontFamily: Apercu, "Helvetica Neue", Helvetica, Arial, sans-serif
    fontSize: 17px
    fontWeight: 400
    lineHeight: 20px
  body-md-strong:
    fontFamily: Apercu, "Helvetica Neue", Helvetica, Arial, sans-serif
    fontSize: 17px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: -0.144px
  body-sm:
    fontFamily: Apercu, "Helvetica Neue", Helvetica, Arial, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.4px
  body-sm-strong:
    fontFamily: Apercu, "Helvetica Neue", Helvetica, Arial, sans-serif
    fontSize: 14px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.4px
  byline:
    fontFamily: BreveText, Georgia, "Times New Roman", serif
    fontSize: 12.73px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0.108px
  caption:
    fontFamily: Apercu, "Helvetica Neue", Helvetica, Arial, sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  button-md:
    fontFamily: Apercu, "Helvetica Neue", Helvetica, Arial, sans-serif
    fontSize: 16px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.3px

rounded:
  none: 0px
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
  4xl: 48px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    padding: "{spacing.md} {spacing.xl}"
  nav-link:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.md} {spacing.xl}"
  button-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.md} {spacing.xl}"
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: "{spacing.md} {spacing.lg}"
  story-card-large:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    padding: "{spacing.lg}"
  story-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xs}"
    padding: "{spacing.md}"
  story-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md-strong}"
    padding: "{spacing.lg} 0"
  category-eyebrow:
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
  byline-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.byline}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-hero}"
    padding: "{spacing.4xl} {spacing.xl}"
  masthead-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    padding: "{spacing.md} {spacing.xl}"
  hairline-divider:
    borderColor: "{colors.hairline}"
  footer:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    padding: "{spacing.4xl} {spacing.xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.none}"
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
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.none}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.none}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-sm}"
---

# 未来科技编辑风 · Wired-Inspired-design-analysis

**定位**：A strict black-and-white duet with no；Three-face typographic system；Square buttons

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 | brand's only "accent." Used for wordmark, headlines, CTAs… |
| on-primary | #ffffff | primary 上的文字 |
| ink | #000000 | Every headline, every body paragraph in BreveText |
| ink-soft | #1a1a1a | near-black variant used for caption-strong / footer link… |
| body | #757575 | Secondary metadata |
| hairline | #e0e0e0 | 1 px dividers between story rows |
| canvas | #ffffff | default page background |
| canvas-soft | #f5f5f5 | Rare tint used for the comment-section background and… |
| link | #057dbc | inline body-link blue |

## 字体

字体族：WiredDisplay, "Times New Roman", Georgia, serif、Apercu, "Helvetica Neue", Helvetica, Arial, sans-serif、BreveText, Georgia, "Times New Roman", serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-hero | 64px | 400 | 59.52px | -0.5px | Cover-story headline. |
| display-lg | 48px | 400 | 50.4px | -0.4px | Major section / feature headlines. |
| display-md | 32px | 400 | 35.2px | -0.3px | Story-card large variant. |
| display-sm | 26px | 400 | 28.08px |  | Sub-display headings inside long-form articles. |
| display-xs | 20px | 700 | 24px | -0.28px | Sans (Apercu) display micro-headings for category callouts. |
| body-serif-lg | 19px | 400 | 27.93px | 0.108px | Lead paragraph of an article (BreveText). |
| body-serif-md | 16px | 400 | 24px | 0.09px | Default article body (BreveText). |
| body-md | 17px | 400 | 20px |  | Sans body (Apercu) for nav / metadata. |
| body-md-strong | 17px | 700 | 22px | -0.144px | Bold sans body. |
| body-sm | 14px | 400 | 18px | 0.4px | Secondary sans body. |
| body-sm-strong | 14px | 700 | 18px | 0.4px | Bold caption / nav-link. |
| byline | 12.73px | 700 | 28px | 0.108px | Article byline (BreveText). |
| caption | 12px | 400 | 16px |  | Fine print, image captions. |
| button-md | 16px | 700 | 20px | 0.3px | Button label. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 20px / 24px / 32px / 48px

- Base unit: 4 px.
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 20px 20 px · 24px 24 px · 32px 32 px · 48px 48 px.
- Section padding: hero / story grid use 48px 48 px top/bottom on desktop.
- Story row padding: 16px 16 px vertical between bylined story rows.
- Marketing content uses a wide container (~1400 px max).
- Cover-story grid: 1 large hero + 2-up secondary stories + vertical stack.
- Magazine grid: hero stays full-width; 2-up secondary drops to 1-up at mobile.
- Cover images: full-bleed 16:9 hero / 4:3 secondary.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Every interactive shape — buttons, inputs, cards. The brand's signature square geometry. |
| full | 9999px | Circular icon containers only (social-share, account avatar). |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Default — almost every surface lives at this level. |
| Level 1 — Hairline | 1 px solid `#e0e0e0` border. | Story-row dividers, input borders. |
| Level 2 — Heavy Black Border | 2 px solid `#000000` border. | Subscribe CTA on certain campaign moments. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #000000 | 14px |  | 12px 20px |  | the top nav, light by default |
| nav-link |  | #000000 | 14px |  |  |  | link items inside nav |
| button-primary | #000000 | #ffffff | 16px | 0px | 12px 20px |  | the square black CTA |
| button-outline | #ffffff | #000000 | 16px | 0px | 12px 20px |  | the white outline CTA |
| button-icon-circular | #ffffff | #000000 |  | 9999px | 8px |  | the circular share-icon button |
| text-input | #ffffff | #000000 | 17px | 0px | 12px 16px |  | the standard text input |
| story-card-large | #ffffff | #000000 | 32px |  | 16px | 无边框 | the cover-story card with `32px` headline |
| story-card | #ffffff | #000000 | 20px |  | 12px |  | the secondary story card |
| story-row | #ffffff | #000000 | 17px |  | 16px 0 |  | the bylined story list row |
| category-eyebrow |  | #000000 | 14px |  |  |  | the small uppercase category label above story headlines |
| byline-row | #ffffff | #757575 | 12.73px |  |  |  | the article byline strip |
| hero-band | #ffffff | #000000 | 64px |  | 48px 20px |  | the white hero band hosting the cover-story |
| masthead-band | #ffffff | #000000 | 17px |  | 12px 20px |  | the thin top band with the wordmark |
| hairline-divider |  |  |  |  |  |  | the 1 px line between story rows |
| footer | #000000 | #ffffff | 14px |  | 48px 20px |  | the black footer band |
| ex-pricing-tier | #f5f5f5 | #000000 |  | 0px | 16px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #000000 | #ffffff |  | 0px | 16px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #f5f5f5 |  |  | 0px | 16px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 0px | 16px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 0px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #f5f5f5 |  |  | 0px | 16px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 0px | 16px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #f5f5f5 |  |  | 0px | 32px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 14px | 0px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #000000 black for the wordmark, every CTA, and the footer fill
- Set hero headlines in 64px (WiredDisplay 64 px weight 400)
- Use 0px 0 px on every button and form input
- Pair WiredDisplay (serif display) with BreveText (serif body) and Apercu (sans labels)
- Render story rows with #e0e0e0 1 px dividers

## 禁止

- Don't introduce a chromatic brand accent
- Don't round button corners
- Don't drop a soft drop-shadow on cards
- Don't substitute the proprietary serif faces with a generic sans for display
- Don't promote display weight beyond 400

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Cover hero 64→40 px; all grids 1-up; hamburger nav. |
| Tablet | 768–1023px | 2-up secondary story grid. |
| Desktop | ≥ 1024px | Full magazine grid. |

## 其他参数

- | 64px | 64px | 400 | 59.5px | -0.5px | Cover-story headline.
- Button-primary renders ~44 px tall (12 vertical padding + 20 line).
