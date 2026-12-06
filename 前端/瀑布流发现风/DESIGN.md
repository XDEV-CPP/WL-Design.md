---
version: alpha
name: Pinterest-design-analysis
description: "瀑布流发现风：浅色界面，画布 #ffffff，主色 #e60023，正文色 #000000，标题字体 Pin Sans，卡片圆角 32px。"

colors:
  primary: "#e60023"
  on-primary: "#ffffff"
  primary-pressed: "#cc001f"
  ink: "#000000"
  ink-soft: "#211922"
  body: "#33332e"
  charcoal: "#262622"
  mute: "#62625b"
  ash: "#91918c"
  stone: "#c8c8c1"
  hairline: "#dadad3"
  hairline-soft: "#e5e5e0"
  on-secondary: "#000000"
  secondary-bg: "#e5e5e0"
  secondary-pressed: "#c8c8c1"
  canvas: "#ffffff"
  surface-soft: "#fbfbf9"
  surface-card: "#f6f6f3"
  surface-elevated: "#ffffff"
  on-dark: "#ffffff"
  on-dark-mute: "rgba(255,255,255,0.7)"
  surface-dark: "#262622"
  focus-outer: "#435ee5"
  focus-inner: "#ffffff"
  accent-pressed-blue: "#617bff"
  accent-purple: "#7e238b"
  accent-purple-deep: "#6845ab"
  success-deep: "#103c25"
  success-pale: "#c7f0da"
  error: "#9e0a0a"
  error-deep: "#cc001f"

typography:
  display-xl:
    fontFamily: Pin Sans
    fontSize: 70px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -1.2px
  display-lg:
    fontFamily: Pin Sans
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.8px
  heading-xl:
    fontFamily: Pin Sans
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -1.2px
  heading-lg:
    fontFamily: Pin Sans
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  heading-md:
    fontFamily: Pin Sans
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-md:
    fontFamily: Pin Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  body-strong:
    fontFamily: Pin Sans
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  body-sm:
    fontFamily: Pin Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  body-sm-strong:
    fontFamily: Pin Sans
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0
  caption-md:
    fontFamily: Pin Sans
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  caption-sm:
    fontFamily: Pin Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  link-md:
    fontFamily: Pin Sans
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  button-md:
    fontFamily: Pin Sans
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0
  button-sm:
    fontFamily: Pin Sans
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0

rounded:
  none: 0px
  sm: 8px
  md: 16px
  lg: 32px
  full: 9999px

spacing:
  xxs: 4px
  xs: 6px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 64px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 6px 14px
    height: 40px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.secondary-bg}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 6px 14px
    height: 40px
  button-secondary-pressed:
    backgroundColor: "{colors.secondary-pressed}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
  button-tertiary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
  button-icon-circular:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 40px
  button-pill-on-image:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 14px
  button-disabled:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ash}"
    rounded: "{rounded.md}"
  search-bar:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 11px 15px
    height: 48px
  search-bar-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 11px 15px
    height: 44px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  pin-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: 0px
  pin-card-large:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 0px
  pin-overlay-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 6px 12px
  filter-chip:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 16px
  filter-chip-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
  category-tile:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.md}"
    padding: 16px
  feature-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-xl}"
    rounded: "{rounded.md}"
    padding: 32px
  feature-card-soft:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-xl}"
    rounded: "{rounded.md}"
    padding: 32px
  modal-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  hero-cta-strip:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-xl}"
    rounded: "{rounded.none}"
    padding: 48px 32px
  primary-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    height: 64px
  footer-section:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.mute}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 32px 24px
  link-inline:
    textColor: "{colors.ink-soft}"
    typography: "{typography.link-md}"
---

# 瀑布流发现风 · Pinterest-design-analysis

**定位**：Single-accent CTA: Pinterest Red carries；Pin Sans proprietary typography across；Two-radius shape system: 16px for

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #e60023 | brand's only highly-saturated color |
| on-primary | #ffffff | primary 上的文字 |
| primary-pressed | #cc001f | pressed state for the primary button |
| ink | #000000 | primary headlines, button text, primary nav links |
| ink-soft | #211922 | inline-link color in body prose |
| body | #33332e | default paragraph text on #ffffff |
| charcoal | #262622 | subtly softer body where pure ink is too heavy |
| mute | #62625b | metadata text, footer links, secondary captions |
| ash | #91918c | disabled button text, placeholder text in inputs |
| stone | #c8c8c1 | least-emphasis utility text, disabled-state borders |
| hairline | #dadad3 | 1px row dividers, footer column rules |
| hairline-soft | #e5e5e0 | lighter inline divider; doubles as the secondary-button… |
| on-secondary | #000000 | secondary 上的文字 |
| secondary-bg | #e5e5e0 | notch deeper than #f6f6f3 |
| secondary-pressed | #c8c8c1 | pressed state for the secondary button |
| canvas | #ffffff | true white |
| surface-soft | #fbfbf9 | faintly cream-tinted off-white used for the page body wash on… |
| surface-card | #f6f6f3 | warm-cream card and pin-tile background |
| surface-elevated | #ffffff |  |
| on-dark | #ffffff | primary text on #262622 |
| on-dark-mute | rgba(255,255,255,0.7) | dark-mute 上的文字 |
| surface-dark | #262622 | warm near-black used in the rare dark CTA strip on… |
| focus-outer | #435ee5 | appears as a 2px outer outline around focused inputs and buttons |
| focus-inner | #ffffff | white inner gap inside the focus-ring stack |
| accent-pressed-blue | #617bff | pressed state for blue informational badges and editorial pin… |
| accent-purple | #7e238b | editorial recommendation badge, in-product "Pinterest Predicts"… |
| accent-purple-deep | #6845ab | paired dark for purple lockups and "Performance+" iconography |
| success-deep | #103c25 | in-product success messaging |
| success-pale | #c7f0da | pale success-pill background |
| error | #9e0a0a | validation messages, destructive confirmation copy |
| error-deep | #cc001f | deepened error background where the regular error tone needs… |

## 字体

字体族：Pin Sans

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 70px | 600 | 1.1 | -1.2px | Marketing hero headline ("Create the life you love on Pinterest") |
| display-lg | 44px | 700 | 1.15 | -0.8px | "Where your content can thrive" creator hero |
| heading-xl | 28px | 700 | 1.2 | -1.2px | Section heading ("Bring your favorite ideas to life", "Pinterest for your brand") |
| heading-lg | 22px | 600 | 1.25 | 0 | Sub-section heading, modal title ("Welcome to Pinterest") |
| heading-md | 18px | 600 | 1.3 | 0 | Card title, in-grid pin label |
| body-md | 16px | 400 | 1.4 | 0 | Body copy, modal body, default paragraph |
| body-strong | 16px | 600 | 1.4 | 0 | Inline emphasis, primary nav link, form label |
| body-sm | 14px | 400 | 1.4 | 0 | Footer copy, in-grid pin metadata, helper text |
| body-sm-strong | 14px | 700 | 1.4 | 0 | Search-result count label, table-header text |
| caption-md | 12px | 500 | 1.5 | 0 | Caption text, link metadata |
| caption-sm | 12px | 400 | 1.4 | 0 | Smallest utility text, copyright |
| link-md | 16px | 600 | 1.4 | 0 | Inline anchor link in body prose |
| button-md | 14px | 700 | 1 | 0 | Standard primary/secondary button label |
| button-sm | 12px | 700 | 1 | 0 | Compact pill chip, in-card button |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 6px / 8px / 12px / 16px / 24px / 32px / 64px

- Base unit: 8px (with finer 4/6/7px steps available for tight inline gaps in pill buttons and chips).
- Universal section rhythm: every page in the set uses 64px (64px) as the vertical gap between major content blocks. Pin grids use 8px (8px) gutters between tiles
- Modal padding: modal-card uses 32px internal padding (32px) on all sides.
- Max width: ~1280px content area at desktop with 24px gutters (~48px at ultrawide).
- Pin masonry grid: auto-fitting column-based layout — 5–6 columns at ultrawide, 4 columns at desktop, 3 at tablet, 2 at mobile-landscape, 1 at mobile. Each tile preserves its natural aspect ratio (square / 2:3 / 3:4 / 4:5 portrait — never landscape because pins are vertically-oriented). Gutters are 8px (8px) horizontal and vertical.
- Home hero feature row: asymmetric 2-column split where text and imagery alternate left/right down the page (text-left + image-right, then image-left + text-right, etc.).
- Footer: 4-column link grid at desktop, collapsing to 2-up at tablet, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Footer, primary nav, page sections — all flat structural surfaces |
| sm | 8px | Rare medium-radius surface (e.g., editorial tooltip) |
| md | 16px | Buttons, inputs, pin cards, feature cards, category tiles — the dominant component radius |
| lg | 32px | Large pin cards, modal cards — used sparingly for "big" content surfaces |
| full | 9999px | Search bar, filter chips, pin overlay pills, icon-circular buttons, avatars |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No border, no shadow | Default for pin cards, feature cards, footer — the dominant treatment |
| 1 — Hairline border | 1px solid `#dadad3` | Inputs, footer column dividers, in-list rows |
| 2 — Modal scrim + soft shadow | Modal sits on a dark scrim over the page content with a soft 16px ambient shadow | Login / signup modal, image preview modal |
| 3 — Pin hover lift | (intentionally undocumented per system policy) | n/a |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #e60023 | #ffffff | 14px | 16px | 6px 14px |  | the universal Pinterest CTA |
| button-primary-pressed | #cc001f | #ffffff | 14px | 16px |  |  | 按下态 |
| button-secondary | #e5e5e0 | #000000 | 14px | 16px | 6px 14px |  | gray-cream alternative |
| button-secondary-pressed | #c8c8c1 | #000000 | 14px | 16px |  |  | 按下态 |
| button-tertiary | transparent | #000000 | 14px | 16px |  |  | ghost link |
| button-icon-circular | #f6f6f3 | #000000 |  | 9999px |  |  | circular icon button |
| button-pill-on-image | #ffffff | #000000 | 14px | 9999px | 8px 14px |  | small overlay pill on photography |
| button-disabled | #f6f6f3 | #91918c |  | 16px |  |  | 禁用态 |
| search-bar | #f6f6f3 | #000000 | 16px | 9999px | 11px 15px |  |  |
| search-bar-focused | #ffffff | #000000 |  | 9999px |  |  | 聚焦态 |
| text-input | #ffffff | #000000 | 16px | 16px | 11px 15px |  | 输入框 |
| text-input-focused | #ffffff | #000000 |  | 16px |  |  | 聚焦态 |
| pin-card | #f6f6f3 | #000000 |  | 16px | 0px |  | the standard masonry pin tile |
| pin-card-large | #f6f6f3 | #000000 |  | 32px | 0px |  | the home-page feature pin |
| pin-overlay-pill | #ffffff | #000000 | 12px | 9999px | 6px 12px |  | anchored chip on pin imagery |
| filter-chip | #f6f6f3 | #000000 | 14px | 9999px | 8px 16px |  |  |
| filter-chip-active | #000000 | #ffffff | 14px | 9999px |  |  |  |
| category-tile | #f6f6f3 | #000000 | 16px | 16px | 16px |  |  |
| feature-card | #ffffff | #000000 | 28px | 16px | 32px |  |  |
| feature-card-soft | #f6f6f3 | #000000 | 28px | 16px | 32px |  |  |
| modal-card | #ffffff | #000000 | 16px | 32px | 32px |  | login/signup overlay |
| hero-cta-strip | #262622 | #ffffff | 28px | 0px | 48px 32px |  | dark CTA strip on `create.pinterest.com` |
| primary-nav | #ffffff | #000000 | 16px | 0px | 64px |  |  |
| footer-section | #ffffff | #62625b | 14px | 0px | 32px 24px |  |  |
| link-inline |  | #211922 | 16px |  |  |  | body-prose anchor link |

## 必须

- Reserve #e60023 (Pinterest Red) for primary CTAs, the active-tab indicator, and the brand…
- Use 16px (16px) on every interactive element and standard card; reserve 32px (32px)…
- Stage every pin image inside a pin-card with no internal padding
- Stack content sections at 64px (64px) rhythm; tighten pin grids to 8px (8px)…
- Use pin-overlay-pill to anchor a search-term tag in the corner of a category-tile pin…
- Build hierarchy from font weight (400 → 600 → 700) and size, not from color tinting
- Apply -1.2px letter-spacing on 70px and 28px

## 禁止

- Don't use sharp-cornered buttons or cards
- Don't introduce drop shadows on cards
- Don't pad pin-card internally
- Don't replace #e60023 with another red
- Don't use #211922 (the body-prose link tint) outside of inline body anchor links
- Don't introduce a third radius value between 16px and 32px

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| ultrawide | 1920px+ | Pin grid expands to 5–6 columns; content max-width holds at ~1280px |
| desktop-large | 1440px | Default — 4-column pin grid, full primary nav |
| desktop | 1280px | Same layout with narrower outer gutters |
| desktop-small | 1024px | Pin grid collapses to 3 columns; sub-nav remains horizontal |
| tablet | 768px | Pin grid collapses to 2 columns; primary nav becomes hamburger drawer; search bar becomes icon-only |
| mobile | 480px | Single-column pin grid; hero `70px` scales 70px → ~44px |
| mobile-narrow | 320px | Hero further scales to ~36px; section padding tightens to 32px |

- Primary nav: desktop horizontal cluster → tablet hamburger drawer at 768px. The red Sign-up CTA stays visible at every breakpoint.
- Search bar: desktop centered (~480px wide) → tablet compressed (~320px) → mobile collapses to a magnifier icon that expands to a full-width overlay on tap.
- Pin masonry grid: 5/6-up → 4-up → 3-up → 2-up → 1-up at 1920, 1024, 768, and 480px. Gutters drop from 8px to 6px on mobile.
- Home feature row: desktop alternating left/right 2-column → tablet vertical stack with text above image → mobile single-column with full-bleed image.
- Modal: desktop centered ~480px-wide card → mobile full-width sheet with rounded 32px top-only and bottom-anchored CTA.
- Section padding: 64px (64px) desktop → 48px tablet → 32px mobile.

## 其他参数

- and metric balance match Pin Sans within ~3% at body sizes.
- the only "elevation" appears on the modal layer where a 16px ambient shadow paired with a 50%-opacity scrim lifts the
- with the photo occupying ~60% of the card and the headline + CTA stacked beneath.
- Hero headline: 70px (70px) at desktop, scaling 56px / 44px / 36px down the breakpoint stack.
