---
version: alpha
name: Zapier-Inspired-design-analysis
description: "自动化连接风：浅色界面，画布 #fffefb，主色 #ff4f00，正文色 #201515，标题字体 Degular Display, Inter, system-ui, -apple-system, sans-serif，卡片圆角 12px。"

colors:
  primary: "#ff4f00"
  on-primary: "#fffefb"
  ink: "#201515"
  ink-soft: "#2f2a26"
  ink-mid: "#36342e"
  body: "#605d52"
  body-mid: "#939084"
  mute: "#c5c0b1"
  canvas: "#fffefb"
  canvas-soft: "#f8f4f0"

typography:
  display-xl:
    fontFamily: Degular Display, Inter, system-ui, -apple-system, sans-serif
    fontSize: 56px
    fontWeight: 500
    lineHeight: 56px
  display-lg:
    fontFamily: Degular Display, Inter, system-ui, sans-serif
    fontSize: 48px
    fontWeight: 500
    lineHeight: 48px
  display-md:
    fontFamily: Degular Display, Inter, system-ui, sans-serif
    fontSize: 32px
    fontWeight: 500
    lineHeight: 36px
    letterSpacing: 1px
  display-sub-lg:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 48px
    fontWeight: 500
    lineHeight: 49.92px
  display-sub-md:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 32px
    fontWeight: 400
    lineHeight: 40px
  display-sub-sm:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.6px
  display-xs:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 20px
    fontWeight: 700
    lineHeight: 25px
    letterSpacing: -0.5px
  body-lg:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 20px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: -0.2px
  body-md:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 27px
  body-md-strong:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 18px
    fontWeight: 600
    lineHeight: 27px
  body-sm:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-sm-strong:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
  caption:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
  eyebrow-uppercase:
    fontFamily: Degular Display, Inter, system-ui, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 1px
  button-md:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 18px
    fontWeight: 600
    lineHeight: 27px
  button-sm:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 14.4px
    fontWeight: 700
    lineHeight: 14.4px
    letterSpacing: 0.144px

rounded:
  none: 0px
  sm: 6px
  md: 12px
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
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.xl}"
  button-secondary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.xl}"
  button-tertiary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md} {spacing.xl}"
  button-text:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.lg}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  card-content:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  card-feature-cream:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  card-feature-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  pricing-card-featured:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: "{spacing.4xl} {spacing.xl}"
  hero-band-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-xl}"
    padding: "{spacing.4xl} {spacing.xl}"
  content-band-cream:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.4xl} {spacing.xl}"
  content-band-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.4xl} {spacing.xl}"
  eyebrow-uppercase:
    textColor: "{colors.ink}"
    typography: "{typography.eyebrow-uppercase}"
  badge-pill:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.pill}"
    padding: "{spacing.xs} {spacing.md}"
  footer:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.canvas-soft}"
    typography: "{typography.body-sm}"
    padding: "{spacing.3xl} {spacing.xl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.mute}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    item-divider: "{colors.mute}"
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
    rowBorder: "{colors.mute}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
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

# 自动化连接风 · Zapier-Inspired-design-analysis

**定位**：A single primary CTA color #ff4f00；Warm-cream canvas #fffefb；Deep coffee ink #201515

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ff4f00 | single brand accent |
| on-primary | #fffefb | primary 上的文字 |
| ink | #201515 | every heading and primary text |
| ink-soft | #2f2a26 | Near-black with brown warmth |
| ink-mid | #36342e | Mid-emphasis text |
| body | #605d52 | Default body text color |
| body-mid | #939084 | Secondary body / metadata |
| mute | #c5c0b1 | Lowest-priority text |
| canvas | #fffefb | Warm off-white page background |
| canvas-soft | #f8f4f0 | Cream-tinted soft surface for cards / inset regions |

## 字体

字体族：Degular Display, Inter, system-ui, -apple-system, sans-serif、Degular Display, Inter, system-ui, sans-serif、Inter, system-ui, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 56px | 500 | 56px |  | Hero headline (Degular Display). |
| display-lg | 48px | 500 | 48px |  | Sub-hero displays (Degular Display). |
| display-md | 32px | 500 | 36px | 1px | Section displays (Degular Display, positive tracking). |
| display-sub-lg | 48px | 500 | 49.92px |  | Inter-rendered sub-display. |
| display-sub-md | 32px | 400 | 40px |  | Inter sub-display. |
| display-sub-sm | 24px | 600 | 30px | -0.6px | Card titles (Inter, semibold). |
| display-xs | 20px | 700 | 25px | -0.5px | Inline display micro-headings. |
| body-lg | 20px | 400 | 30px | -0.2px | Lead paragraphs. |
| body-md | 18px | 400 | 27px |  | Default body. |
| body-md-strong | 18px | 600 | 27px |  | Bolded inline body. |
| body-sm | 16px | 400 | 24px |  | Secondary body. |
| body-sm-strong | 16px | 600 | 24px |  | Bold caption. |
| caption | 14px | 400 | 21px |  | Fine print. |
| eyebrow-uppercase | 14px | 500 | 14px | 1px | UPPERCASE eyebrow (Degular Display, positive tracking). |
| button-md | 18px | 600 | 27px |  | Primary button label. |
| button-sm | 14.4px | 700 | 14.4px | 0.144px | Small button label. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px / 64px

- Base unit: 4 px.
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 24px 24 px · 32px 32 px · 48px 48 px · 64px 64 px.
- Section padding: bands use 64px 64 px top/bottom.
- Card interior: cards at 24px 24 px.
- Marketing container ~1280 px wide; centred with gutters.
- Pricing tier grid: 3 / 4-up at desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed bands. |
| sm | 6px | Inline pills, form inputs. |
| md | 12px | The brand's canonical button + card radius. |
| pill | 9999px | Status pills, badges. |
| full | 9999px | Circular icon containers. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Default for hero. |
| Level 1 — Hairline | 1 px solid `#201515` border. | Pricing-tier card chrome, outline buttons. |
| Level 2 — Soft Card | `#f8f4f0` cream fill against `#fffefb` page. | Default content cards — surface contrast carries elevation. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #fffefb | #201515 | 16px |  | 12px 24px |  | the sticky top nav |
| nav-link |  | #201515 | 16px |  |  |  | link items inside nav |
| button-primary | #ff4f00 | #fffefb | 18px | 12px | 12px 24px |  | the orange CTA |
| button-secondary | #201515 | #fffefb | 18px | 12px | 12px 24px |  | the dark coffee-ink CTA |
| button-tertiary | #fffefb | #201515 | 18px | 12px | 12px 24px |  | the outline CTA |
| button-text | #fffefb | #201515 | 14.4px | 12px | 8px 16px |  | text-only CTA used inside cards / nav |
| text-input | #fffefb | #201515 | 18px | 6px | 12px 16px |  | the canonical text input |
| card-content | #f8f4f0 | #201515 | 18px | 12px | 24px |  | the default cream content card |
| card-feature-cream | #f8f4f0 | #201515 | 18px | 12px | 24px |  | the cream feature card |
| card-feature-dark | #201515 | #fffefb | 18px | 12px | 24px |  | the polarity-flipped dark coffee card |
| pricing-card | #fffefb | #201515 | 18px | 12px | 24px |  | the default pricing tier card |
| pricing-card-featured | #201515 | #fffefb | 18px | 12px | 24px |  | the polarity-flipped featured pricing tier |
| hero-band | #fffefb | #201515 | 56px |  | 64px 24px |  | the cream hero band |
| hero-band-dark | #201515 | #fffefb | 56px |  | 64px 24px |  | the polarity-flipped dark coffee hero |
| content-band-cream | #f8f4f0 | #201515 | 48px |  | 64px 24px |  | the cream content band that follows hero |
| content-band-light | #fffefb | #201515 | 48px |  | 64px 24px |  | the white content band |
| eyebrow-uppercase |  | #201515 | 14px |  |  |  | the small UPPERCASE Degular eyebrow above section headlines |
| badge-pill | #f8f4f0 | #201515 | 16px | 9999px | 4px 12px |  | the inline pill for metadata / tag |
| footer | #201515 | #f8f4f0 | 16px |  | 48px 24px |  | the dark coffee footer |
| ex-pricing-tier | #f8f4f0 | #201515 |  | 12px | 24px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #201515 | #fffefb |  | 12px | 24px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #f8f4f0 |  |  | 12px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #fffefb |  |  | 12px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #fffefb |  |  | 6px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #f8f4f0 |  |  | 12px | 24px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #fffefb |  |  | 12px | 24px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #f8f4f0 |  |  | 12px | 48px |  | Empty-state illustration frame |
| ex-toast | #fffefb |  | 16px | 12px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #ff4f00 Zapier orange for every primary CTA
- Keep canvas WARM
- Set hero headlines in 56px Degular Display weight 500
- Pair Degular Display (hero, eyebrow) with Inter (everything else)
- Use 12px 12 px for buttons + cards
- Pair orange CTA with ink-dark text on cream backgrounds

## 禁止

- Don't replace cream canvas with pure white
- Don't use pure black ink
- Don't render CTAs as pills
- Don't introduce a second chromatic accent
- Don't substitute Degular Display with a cool geometric sans (e.g., generic Helvetica)

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hero stacks; grids 1-up; hamburger nav. |
| Tablet | 768–1023px | 2-up grids. |
| Desktop | ≥ 1024px | Full grids; hero split. |
