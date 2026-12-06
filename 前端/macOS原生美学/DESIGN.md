---
version: alpha
name: Raycast-design-analysis
description: "macOS原生美学：深色界面，画布 #07080a，主色 #ffffff，正文色 #f4f4f6，标题字体 Inter，卡片圆角 10px。"

colors:
  primary: "#ffffff"
  primary-pressed: "#e8e8e8"
  on-primary: "#000000"
  ink: "#f4f4f6"
  body: "#cdcdcd"
  charcoal: "#d3d3d4"
  mute: "#9c9c9d"
  ash: "#6a6b6c"
  stone: "#434345"
  on-dark: "#ffffff"
  on-dark-mute: "rgba(255,255,255,0.72)"
  canvas: "#07080a"
  surface: "#0d0d0d"
  surface-elevated: "#101111"
  surface-card: "#121212"
  button-fg: "#18191a"
  hairline: "#242728"
  hairline-soft: "rgba(255,255,255,0.08)"
  hairline-strong: "rgba(255,255,255,0.16)"
  accent-blue: "#57c1ff"
  accent-blue-soft: "rgba(87,193,255,0.15)"
  accent-red: "#ff6161"
  accent-red-soft: "rgba(255,97,97,0.15)"
  accent-green: "#59d499"
  accent-green-soft: "rgba(89,212,153,0.15)"
  accent-yellow: "#ffc533"
  accent-yellow-soft: "rgba(255,197,51,0.15)"
  hero-stripe-start: "#ff5757"
  hero-stripe-end: "#a1131a"
  key-bg-start: "#121212"
  key-bg-end: "#0d0d0d"

typography:
  display-xl:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  display-lg:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.17
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  heading-xl:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  heading-lg:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  heading-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  heading-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-strong:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0
    fontFeature: '"calt", "kern", "liga", "ss03"'
  body-sm-strong:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  caption-md:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.1px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  caption-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.4px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  link-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.3px
    fontFeature: '"calt", "kern", "liga", "ss03"'
  button-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0.2px
    fontFeature: '"calt", "kern", "liga", "ss03"'

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 10px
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
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 36px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 36px
  button-tertiary:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 36px
  button-disabled:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.ash}"
    rounded: "{rounded.md}"
  install-button:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 6px 14px
  text-input:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 36px
  text-input-focused:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.md}"
  store-search-bar:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 16px
    height: 44px
  command-palette-row:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 6px 10px
  command-palette-row-active:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
  pill-tab:
    backgroundColor: "transparent"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  pill-tab-active:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
  badge-pro:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark-mute}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.xs}"
    padding: 2px 6px
  badge-info-soft:
    backgroundColor: "{colors.accent-blue-soft}"
    textColor: "{colors.accent-blue}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.xs}"
    padding: 2px 8px
  keycap:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.xs}"
    padding: 1px 6px
    height: 20px
  command-palette-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 0px
  feature-card-dark:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  feature-card-elevated:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  store-extension-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px
  pricing-tier-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-tier-card-featured:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  hero-stripe-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    rounded: "{rounded.none}"
    padding: 96px 48px
  app-icon-tile:
    backgroundColor: "{colors.surface-card}"
    rounded: "{rounded.md}"
    size: 48px
  app-icon-tile-large:
    backgroundColor: "{colors.surface-card}"
    rounded: "{rounded.md}"
    size: 64px
  primary-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.none}"
    height: 56px
  footer-section:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 48px
  link-inline:
    textColor: "{colors.on-dark}"
    typography: "{typography.link-md}"
---

# macOS原生美学 · Raycast-design-analysis

**定位**：Single dark surface mode with a 4-step；White CTA pill is the universal primary；Inter typography with

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ffffff | universal primary CTA pill background |
| primary-pressed | #e8e8e8 | pressed-state for the primary pill |
| on-primary | #000000 | pure black text on the white CTA |
| ink | #f4f4f6 | primary headlines on dark canvas |
| body | #cdcdcd | default paragraph text and inline-link color |
| charcoal | #d3d3d4 | subtly brighter body where ink reads too soft |
| mute | #9c9c9d | metadata, footer link text, secondary captions |
| ash | #6a6b6c | disabled-state text, lowest-emphasis utility |
| stone | #434345 | least-emphasis caption text and disabled icon color |
| on-dark | #ffffff | interactive-state primary text (button label, focused tab) |
| on-dark-mute | rgba(255,255,255,0.72) | dark-mute 上的文字 |
| canvas | #07080a | pure-near-black page background |
| surface | #0d0d0d | card and elevated panel background |
| surface-elevated | #101111 | button-tertiary fill, text-input fill, store-search-bar fill… |
| surface-card | #121212 | app-icon-tile background, keycap fill, command-palette row hover |
| button-fg | #18191a | rare deep-card variant used inside featured pricing tier card… |
| hairline | #242728 | universal 1px card border |
| hairline-soft | rgba(255,255,255,0.08) |  |
| hairline-strong | rgba(255,255,255,0.16) |  |
| accent-blue | #57c1ff |  |
| accent-blue-soft | rgba(87,193,255,0.15) |  |
| accent-red | #ff6161 |  |
| accent-red-soft | rgba(255,97,97,0.15) |  |
| accent-green | #59d499 |  |
| accent-green-soft | rgba(89,212,153,0.15) |  |
| accent-yellow | #ffc533 |  |
| accent-yellow-soft | rgba(255,197,51,0.15) |  |
| hero-stripe-start | #ff5757 |  |
| hero-stripe-end | #a1131a |  |
| key-bg-start | #121212 |  |
| key-bg-end | #0d0d0d |  |

## 字体

字体族：Inter

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 64px | 600 | 1.1 | 0 | Hero "Built for the perfect tools" / "The new way to..." headline (with liga: 0, ss02, ss08) |
| display-lg | 56px | 500 | 1.17 | 0.2px | Section headline ("Explore", "Pricing", store hero "Store") |
| heading-xl | 24px | 500 | 1.6 | 0.2px | Sub-section heading, pricing-tier name |
| heading-lg | 22px | 500 | 1.15 | 0 | Mid-section feature heading |
| heading-md | 20px | 500 | 1.4 | 0.2px | Card group title, in-card heading |
| heading-sm | 18px | 500 | 1.4 | 0.2px | Small heading, extension card title |
| body-lg | 18px | 400 | 1.6 | 0 | Pricing tier description, hero subtitle |
| body-md | 16px | 400 | 1.6 | 0 | Default body, paragraph text |
| body-strong | 16px | 500 | 1.4 | 0.2px | Inline emphasis, primary nav link |
| body-sm | 14px | 400 | 1.6 | 0 | Card description, secondary copy |
| body-sm-strong | 14px | 500 | 1.6 | 0.2px | In-card label, table-header text |
| caption-md | 13px | 400 | 1.4 | 0.1px | Caption, metadata |
| caption-sm | 12px | 400 | 1.5 | 0.4px | Smallest utility text, badge label |
| link-md | 16px | 500 | 1.4 | 0.3px | Inline body anchor link |
| button-md | 14px | 500 | 1.6 | 0.2px | Standard button label |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 96px

- Base unit: 8px (with 2/4/12px steps for tight inline gaps).
- Universal section rhythm: every page in the set uses 96px (96px) as the vertical gap between major content blocks. Card grids use 16px (16px) gutters; in-card padding sits at 24px (24px) for feature cards and 16px (16px) for store extension cards.
- Max width: ~1240px content area at desktop with 24px gutters (~48px at ultrawide). Hero command-palette mockups run wider (~1080px) with the page background extending to full bleed.
- Store extension grid: 2-up at desktop with rows of 2 cards stacked, collapsing to 1-up at mobile. Each card is a horizontal layout with a large square app icon at the left and copy + Install button at the right.
- Pricing tier grid: 3-up at desktop (Free / Pro / Pro+Advanced AI), collapsing to 1-up stacked at mobile.
- Featured extension card grid: 3-up at desktop in the "Featured" row at the top of the store page.
- Comparison table: full-width on the pricing page below the tier cards — 5-column table (Free / Pro / Advanced AI / Custom for Teams / Enterprise) with feature rows.
- Footer: 6-column horizontal link grid at desktop, collapsing to 2-up at tablet and 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Hero band, primary nav, footer, full-bleed structural surfaces |
| xs | 4px | Keycap glyphs, badge-pro chips, small inline tags |
| sm | 6px | Command-palette row, inline buttons, micro chips |
| md | 8px | Standard buttons, text inputs, store search bar, app-icon tiles, store extension card |
| lg | 10px | Feature card, command-palette mockup card, pricing tier card |
| xl | 16px | Large hero command-palette mockup container, oversized feature panel |
| full | 9999px | Pill-tab chips, avatar circles |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No border, no shadow | Default for canvas-on-canvas blocks, hero text, footer body |
| 1 — Hairline border | 1px solid `#242728` (#242728) | Every card on `#0d0d0d`, store extension card, pricing tier card |
| 2 — Hairline strong | 1px solid `rgba(255,255,255,0.16)` | Stronger inline divider, table-row separator on the comparison table |
| 3 — Surface ladder elevation | `#07080a` → `#0d0d0d` → `#101111` → `#121212` | Multi-step background-color ladder used to create elevation without shadows |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ffffff | #000000 | 14px | 8px | 8px 16px |  | the universal Raycast CTA |
| button-primary-pressed | #e8e8e8 | #000000 | 14px | 8px |  |  | 按下态 |
| button-secondary | transparent | #ffffff | 14px | 8px | 8px 16px |  | transparent text button |
| button-tertiary | #101111 | #ffffff | 14px | 8px | 8px 16px |  | soft surface button |
| button-disabled | #101111 | #6a6b6c |  | 8px |  |  | 禁用态 |
| install-button | transparent | #ffffff | 14px | 8px | 6px 14px | 1px solid rgba(255,255,255,0.16)… | the store-page install pill |
| text-input | #101111 | #ffffff | 16px | 8px | 8px 12px |  | 输入框 |
| text-input-focused | #101111 | #ffffff |  | 8px |  |  | 聚焦态 |
| store-search-bar | #101111 | #ffffff | 16px | 8px | 10px 16px |  | the store-page search field |
| command-palette-row | transparent | #ffffff | 16px | 6px | 6px 10px |  |  |
| command-palette-row-active | #121212 | #ffffff | 16px | 6px |  |  |  |
| pill-tab | transparent | #cdcdcd | 14px | 9999px | 4px 10px |  |  |
| pill-tab-active | #101111 | #ffffff | 14px | 9999px |  |  |  |
| badge-pro | #101111 | rgba(255,255,255,0.72) | 12px | 4px | 2px 6px |  | small Pro/Plan label |
| badge-info-soft | rgba(87,193,255,0.15) | #57c1ff | 12px | 4px | 2px 8px |  | translucent info chip |
| keycap | #121212 | #cdcdcd | 13px | 4px | 1px 6px |  | keyboard shortcut glyph |
| command-palette-card | #0d0d0d | #ffffff | 16px | 10px | 0px |  | the home-page hero command-palette mockup |
| feature-card-dark | #0d0d0d | #ffffff | 16px | 10px | 24px |  | standard product feature card |
| feature-card-elevated | #101111 | #ffffff | 16px | 10px | 24px |  | slightly-elevated variant |
| store-extension-card | #0d0d0d | #ffffff | 16px | 8px | 16px |  | store-page extension card |
| pricing-tier-card | #0d0d0d | #ffffff | 16px | 10px | 24px |  | pricing plan card (default tier) |
| pricing-tier-card-featured | #101111 | #ffffff | 16px | 10px | 24px |  | middle "Pro" featured tier |
| hero-stripe-band | #07080a | #ffffff | 64px | 0px | 96px 48px |  | home-page hero with red stripe gradient |
| app-icon-tile | #121212 |  |  | 8px |  |  | small 48px square app icon |
| app-icon-tile-large | #121212 |  |  | 8px |  |  | 64px feature variant |
| primary-nav | #07080a | #ffffff | 14px | 0px | 56px |  |  |
| footer-section | #07080a | #cdcdcd | 14px | 0px | 64px 48px |  |  |
| link-inline |  | #ffffff | 16px |  |  |  | body-prose anchor link |

## 必须

- Render the entire site in one continuous dark mode
- Use #ffffff (white pill) for every primary CTA
- Build elevation from the surface-color ladder (#07080a → #0d0d0d →…
- Enable font-feature-settings: "calt", "kern", "liga", "ss03" on the body element
- Anchor a command-palette-card mockup as the hero's load-bearing visual
- Use keycap glyphs inline to indicate keyboard shortcuts
- Reserve #ff5757 → #a1131a red gradient for the hero band…
- Use saturated category accents (#ffc533, #ff6161, #59d499…

## 禁止

- Don't introduce a light mode
- Don't add drop shadows on cards
- Don't replace #ffffff (white) with a tinted accent for the primary CTA
- Don't use the saturated accent colors (#ffc533, #ff6161…
- Don't repeat the hero stripe gradient outside the top hero band
- Don't use Inter without the ss03 feature flag enabled
- Don't pad cards with 32px+ on all sides

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| ultrawide | 1920px+ | Content max-width holds at 1240px; outer gutters grow to ~80px |
| desktop-large | 1440px | Default — 3-up pricing grid, 2-up store extension grid |
| desktop | 1280px | Same with narrower outer gutters |
| desktop-small | 1024px | 3-up pricing collapses to 2+1; primary nav remains horizontal |
| tablet | 768px | Pricing → 1-up stacked; primary nav becomes hamburger drawer |
| mobile | 480px | Single-column everything; hero `64px` scales 64px → ~36px |
| mobile-narrow | 320px | Section padding tightens to 48px |

- Primary nav: desktop horizontal cluster → tablet hamburger drawer at 768px. The white "Download" CTA stays visible at every breakpoint.
- Hero command-palette mockup: desktop full-fidelity 2-column with copy at left + mockup at right → tablet stacks vertical with mockup below copy → mobile mockup scales down to ~80% width.
- Store extension grid: 2-up → 1-up at tablet.
- Pricing tier grid: 3-up → 2+1 at desktop-small → 1-up stacked at tablet.
- Comparison table: desktop full 5-column → tablet horizontal scroll → mobile vertical card stack with one tier per card.
- Footer: 6-up link columns → 3-up at tablet → 2-up at mobile-landscape → 1-up at mobile.

## 其他参数

- with command-palette mockup imagery occupying the right 50–60% of the band on home-page feature rows.
- pill-tab is ~24–28px height with 10px padding extending to 36–40px tappable via inline padding (above AA
