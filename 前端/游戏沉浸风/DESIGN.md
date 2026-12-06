---
version: alpha
name: PlayStation-design-analysis
description: "游戏沉浸风：，主色 #0070d1，正文色 #000000，标题字体 PlayStation SST，卡片圆角 16px。"

colors:
  primary: "#0070d1"
  primary-pressed: "#0064b7"
  primary-active: "#004d8d"
  on-primary: "#ffffff"
  link-light: "#0064b7"
  link-dark: "#53b1ff"
  commerce: "#d53b00"
  commerce-pressed: "#aa2f00"
  commerce-link-base: "#d63d00"
  on-commerce: "#ffffff"
  ink: "#000000"
  ink-deep: "#121314"
  ink-elevated: "#181818"
  charcoal: "#1f2024"
  body-light: "rgba(0,0,0,0.6)"
  mute-light: "#6b6b6b"
  ash-light: "#cccccc"
  body-dark: "rgba(255,255,255,0.7)"
  mute-dark: "rgba(229,229,229,0.55)"
  ash-dark: "rgba(229,229,229,0.2)"
  canvas-light: "#ffffff"
  surface-soft: "#f3f3f3"
  surface-card: "#f5f7fa"
  surface-filter: "rgba(245,247,250,0.3)"
  canvas-dark: "#000000"
  surface-dark-elevated: "#121314"
  surface-dark-card: "#181818"
  hairline-light: "#f3f3f3"
  hairline-dark: "rgba(229,229,229,0.2)"
  on-dark: "#ffffff"
  on-dark-mute: "#cccccc"
  warning: "#c81b3a"
  ps-plus-gold-start: "#ffce21"
  ps-plus-gold-mid: "#f5a623"
  ps-plus-gold-end: "#ee8e00"
  marathon-yellow: "#deff20"

typography:
  display-xl:
    fontFamily: PlayStation SST
    fontSize: 54px
    fontWeight: 300
    lineHeight: 1.25
    letterSpacing: -0.1px
  display-lg:
    fontFamily: PlayStation SST
    fontSize: 44px
    fontWeight: 300
    lineHeight: 1.25
    letterSpacing: 0.1px
  display-md:
    fontFamily: PlayStation SST
    fontSize: 35px
    fontWeight: 300
    lineHeight: 1.25
    letterSpacing: 0
  heading-xl:
    fontFamily: PlayStation SST
    fontSize: 28px
    fontWeight: 300
    lineHeight: 1.25
    letterSpacing: 0.1px
  heading-lg:
    fontFamily: PlayStation SST
    fontSize: 22px
    fontWeight: 300
    lineHeight: 1.25
    letterSpacing: 0.1px
  heading-md:
    fontFamily: PlayStation SST
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0
  body-md:
    fontFamily: PlayStation SST
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.1px
  body-strong:
    fontFamily: PlayStation SST
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0.4px
  body-sm:
    fontFamily: PlayStation SST
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption-md:
    fontFamily: PlayStation SST
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption-sm:
    fontFamily: PlayStation SST
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  link-md:
    fontFamily: PlayStation SST
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button-lg:
    fontFamily: PlayStation SST
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0.45px
  button-md:
    fontFamily: PlayStation SST
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0.324px

rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 16px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 48px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
  button-commerce:
    backgroundColor: "{colors.commerce}"
    textColor: "{colors.on-commerce}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 48px
  button-commerce-pressed:
    backgroundColor: "{colors.commerce-pressed}"
    textColor: "{colors.on-commerce}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
  button-secondary-light:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 48px
  button-secondary-dark:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.full}"
    padding: 12px 28px
    height: 48px
  button-disabled:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ash-light}"
    rounded: "{rounded.full}"
  text-input:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px 16px
    height: 48px
  text-input-focused:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
  filter-pill:
    backgroundColor: "{colors.surface-filter}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 16px
  filter-pill-active:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
  product-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  product-card-dark:
    backgroundColor: "{colors.surface-dark-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  game-tile:
    backgroundColor: "{colors.surface-dark-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 0px
  feature-card:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 32px
  hero-band-blue:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.none}"
    padding: 96px 48px
  hero-band-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    rounded: "{rounded.none}"
    padding: 96px 48px
  hero-band-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    rounded: "{rounded.none}"
    padding: 96px 48px
  ps-plus-banner:
    backgroundColor: "{colors.surface-dark-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-xl}"
    rounded: "{rounded.md}"
    padding: 48px 32px
  carousel-paddle:
    backgroundColor: "rgba(255,255,255,0.16)"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    size: 48px
  pagination-dot:
    backgroundColor: "{colors.ash-dark}"
    rounded: "{rounded.full}"
    size: 8px
  pagination-dot-active:
    backgroundColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    size: 8px
  badge-info:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  primary-nav:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    height: 48px
  sub-nav:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.none}"
    height: 40px
  footer-section:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.none}"
    padding: 48px 32px
  support-search-bar:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 12px 24px
    height: 56px
  support-row:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 16px 0px
  link-inline:
    textColor: "{colors.link-light}"
    typography: "{typography.link-md}"
---

# 游戏沉浸风 · PlayStation-design-analysis

**定位**：Three-canvas chapter system:；PlayStation Blue is the universal primary；Commerce orange is the secondary CTA

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0070d1 | brand's universal primary |
| primary-pressed | #0064b7 | also doubles as the inline link color on light surfaces |
| primary-active | #004d8d | deeply-pressed state for the primary button |
| on-primary | #ffffff | primary 上的文字 |
| link-light | #0064b7 | inline body-prose anchor link on light canvas |
| link-dark | #53b1ff | inline body-prose anchor link on dark canvas |
| commerce | #d53b00 | secondary CTA reserved for store/buy/pre-order actions |
| commerce-pressed | #aa2f00 | pressed state for commerce buttons |
| commerce-link-base | #d63d00 |  |
| on-commerce | #ffffff | commerce 上的文字 |
| ink | #000000 | primary text on #ffffff |
| ink-deep | #121314 | warmer near-black for in-card titles on dark surfaces and… |
| ink-elevated | #181818 | lightest of the dark-canvas inks, used for elevated card… |
| charcoal | #1f2024 |  |
| body-light | rgba(0,0,0,0.6) |  |
| mute-light | #6b6b6b | metadata text and footer link captions on light canvas |
| ash-light | #cccccc | disabled-state text and lowest-emphasis utility on light… |
| body-dark | rgba(255,255,255,0.7) |  |
| mute-dark | rgba(229,229,229,0.55) |  |
| ash-dark | rgba(229,229,229,0.2) |  |
| canvas-light | #ffffff | true white console-showcase band, support page body, news strip… |
| surface-soft | #f3f3f3 | hairline-soft band fill on light pages, divider rule on light… |
| surface-card | #f5f7fa | cool-blue-tinted product card and tier-card background on light… |
| surface-filter | rgba(245,247,250,0.3) |  |
| canvas-dark | #000000 | pure black hero band, primary nav background, footer base |
| surface-dark-elevated | #121314 | inset dark panels, PS Plus tier banner background, "ON… |
| surface-dark-card | #181818 | game tile fill, dark product card background |
| hairline-light | #f3f3f3 | 1px divider rule on light pages |
| hairline-dark | rgba(229,229,229,0.2) |  |
| on-dark | #ffffff | headlines, button text on dark hero bands |
| on-dark-mute | #cccccc | secondary text and disabled state on dark surfaces |
| warning | #c81b3a | validation errors and destructive confirmation copy |
| ps-plus-gold-start | #ffce21 |  |
| ps-plus-gold-mid | #f5a623 |  |
| ps-plus-gold-end | #ee8e00 |  |
| marathon-yellow | #deff20 | single high-saturation game-page accent extracted from… |

## 字体

字体族：PlayStation SST

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 54px | 300 | 1.25 | -0.1px | Hero headline ("Discover all PS5 consoles and accessories") |
| display-lg | 44px | 300 | 1.25 | 0.1px | Section headline ("Great PS4 & PS5 games out now or coming soon") |
| display-md | 35px | 300 | 1.25 | 0 | Mid-section headline, game-page sub-hero |
| heading-xl | 28px | 300 | 1.25 | 0.1px | "30 Years of PlayStation" callout, in-band sub-heading |
| heading-lg | 22px | 300 | 1.25 | 0.1px | News card title, support category title |
| heading-md | 18px | 600 | 1 | 0 | Card label, navigation menu heading, in-product strong title |
| body-md | 18px | 400 | 1.5 | 0.1px | Body copy, paragraph text, support article body |
| body-strong | 18px | 500 | 1.25 | 0.4px | Inline emphasis, primary nav link, button label (large) |
| body-sm | 16px | 400 | 1.5 | 0 | Card description, secondary body |
| caption-md | 14px | 400 | 1.5 | 0 | Footer link, metadata, sub-nav text |
| caption-sm | 12px | 500 | 1.5 | 0 | Smallest utility text, badge label |
| link-md | 18px | 400 | 1.5 | 0 | Inline body-prose anchor link |
| button-lg | 18px | 700 | 1.25 | 0.45px | Primary CTA pill |
| button-md | 14px | 700 | 1.25 | 0.324px | Compact pill, filter chip, secondary CTA |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 8px (with finer 4/12px steps for tight inline gaps).
- Universal section rhythm: every page in the set uses 96px (96px) as the vertical gap between major content blocks. Card grids use 24px (24px) gutters; in-card padding sits at 24px to 32px depending on density.
- Hero band padding: 96px vertical / 48px horizontal
- Max width: ~1280px content area for body text on desktop with 24px gutters that expand to ~48px at ultrawide. Hero bands and game-tile rails go full-bleed with no max-width constraint on imagery.
- Game tile carousel: 4-up at desktop with horizontal scroll on the same row, collapsing to 3-up at 1024px and 2-up at 768px. Each tile uses 16:9 cover art at 8px.
- Console showcase grid: desktop 5-column thumbnail strip below the main hero render, collapsing to 3-up + horizontal scroll at tablet.
- Support page: desktop 2-column 30/70 split (sidebar nav + article body), collapsing to single-column with the sidebar promoted to a top accordion at mobile.
- News strip: 3-up card grid at desktop, 2-up at tablet, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Hero bands, primary nav, footer, sub-nav, support article body — every full-bleed structural surface |
| sm | 4px | Text inputs, support search field utilities |
| md | 8px | Game tiles, product cards, feature cards, PS Plus banner |
| lg | 16px | Rare large container with extra-soft corners (e.g., dialog cards) |
| full | 9999px | Every CTA pill (primary / commerce / secondary), filter chips, pagination dots, carousel paddles |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No border, no shadow | Default for hero bands, footer, full-bleed sections — the dominant treatment |
| 1 — Hairline divider | 1px solid `#f3f3f3` or `rgba(229,229,229,0.2)` | Card borders, support row dividers, footer column rules |
| 2 — Soft active shadow | `0 4px 12px rgba(0,0,0,0.16)` | Active/pressed CTAs, lifted product card |
| 3 — Section gradient | Soft top-to-bottom darkening from `#121314` to `#000000` | "ON PLAYSTATION" band — only place a gradient appears on chrome |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0070d1 | #ffffff | 18px | 9999px | 12px 28px |  | the universal PlayStation CTA |
| button-primary-pressed | #0064b7 | #ffffff | 18px | 9999px |  |  | 按下态 |
| button-commerce | #d53b00 | #ffffff | 18px | 9999px | 12px 28px |  | orange store CTA |
| button-commerce-pressed | #aa2f00 | #ffffff | 18px | 9999px |  |  | 按下态 |
| button-secondary-light | transparent | #000000 | 18px | 9999px | 12px 28px | 1px solid #cccccc border | outline variant on light canvas |
| button-secondary-dark | transparent | #ffffff | 18px | 9999px | 12px 28px |  | outline variant on dark canvas |
| button-disabled | #f3f3f3 | #cccccc |  | 9999px |  |  | 禁用态 |
| text-input | #ffffff | #000000 | 18px | 4px | 12px 16px |  | 输入框 |
| text-input-focused | #ffffff | #000000 |  | 4px |  |  | 聚焦态 |
| filter-pill | rgba(245,247,250,0.3) | #000000 | 14px | 9999px | 8px 16px |  |  |
| filter-pill-active | #ffffff | #000000 | 14px | 9999px |  |  |  |
| product-card | #f5f7fa | #000000 | 18px | 8px | 24px |  | light-canvas product/feature card |
| product-card-dark | #181818 | #ffffff | 18px | 8px | 24px |  | dark-canvas product card |
| game-tile | #121314 | #ffffff | 16px | 8px | 0px |  | game/console thumbnail tile |
| feature-card | #ffffff | #000000 | 18px | 8px | 32px |  | light-canvas marketing card |
| hero-band-blue | #0070d1 | #ffffff | 35px | 0px | 96px 48px |  | the PlayStation Blue full-bleed band |
| hero-band-dark | #000000 | #ffffff | 54px | 0px | 96px 48px |  | full-bleed dark hero |
| hero-band-light | #ffffff | #000000 | 54px | 0px | 96px 48px |  | full-bleed white hero |
| ps-plus-banner | #121314 | #ffffff | 28px | 8px | 48px 32px |  | PlayStation Plus tier callout |
| carousel-paddle | rgba(255,255,255,0.16) | #ffffff |  | 9999px |  |  | circular carousel control |
| pagination-dot | rgba(229,229,229,0.2) |  |  | 9999px |  |  |  |
| pagination-dot-active | #ffffff |  |  | 9999px |  |  |  |
| badge-info | #0070d1 | #ffffff | 12px | 9999px | 4px 10px |  | small info tag |
| primary-nav | #000000 | #ffffff | 18px | 0px | 48px |  |  |
| sub-nav | #000000 | #ffffff | 14px | 0px | 40px |  | secondary nav strip |
| footer-section | #0070d1 | #ffffff | 14px | 0px | 48px 32px |  |  |
| support-search-bar | #ffffff | #000000 | 18px | 9999px | 12px 24px |  | the support-page signature search field |
| support-row | #ffffff | #000000 | 18px | 0px | 16px 0px |  | support article-list row |
| link-inline |  | #0064b7 | 18px |  |  |  | body-prose anchor link |

## 必须

- Reserve #0070d1 (PlayStation Blue) for primary CTAs and the footer surface only
- Reserve #d53b00 (orange) for store/buy/pre-order CTAs only
- Use PlayStation SST at weight 300 for display headings (54 / 44 / 35 / 28 / 22)
- Stack content sections at 96px (96px) rhythm with the next band's surface color taking…
- Use 9999px (9999px) on every CTA pill and 8px (8px) on every product card
- Pair full-bleed game key art and console renders inside dark or light bands; let imagery occupy…
- Use ps-plus-banner with the gold gradient exclusively for the PlayStation Plus tier…

## 禁止

- Don't introduce drop shadows on resting cards
- Don't replace #0070d1 with another shade of blue
- Don't use #d53b00 (orange) on marketing/hero CTAs
- Don't introduce a sans-serif body font, italic, or monospace style
- Don't soften pill geometry
- Don't use the gold PS Plus gradient on anything that isn't the PS Plus banner
- Don't put a gradient on chrome

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| ultrawide | 1920px+ | Hero band stays at content max-width 1280px; outer gutters grow to ~80px |
| desktop-large | 1440px | Default desktop — 4-up game tile carousel, full primary nav |
| desktop | 1280px | Same layout with narrower outer gutters |
| desktop-small | 1024px | Game tile rail collapses to 3-up; sub-nav remains horizontal |
| tablet | 768px | Game tiles → 2-up; primary nav becomes hamburger drawer |
| mobile | 480px | Single-column everything; hero `54px` scales 54px → ~32px |
| mobile-narrow | 320px | Section padding tightens to 32px; hero further scales to ~28px |

- Primary nav: desktop horizontal cluster → tablet hamburger drawer at 768px. The right-cluster icons (search, cart, account) stay visible at every breakpoint.
- Sub-nav: desktop horizontal anchor row → tablet horizontal scroll → mobile select dropdown.
- Game tile carousel: 4-up → 3-up → 2-up at 1024 and 768px; carousel paddles stay visible at every desktop breakpoint, hide on mobile in favor of touch-swipe.
- Hero bands: stay full-bleed at every breakpoint; only the internal content column reflows from 2-column (text-left + image-right) to single-column (text above image).
- Console showcase: desktop 5-up thumbnail strip → tablet 3-up + horizontal scroll → mobile 1-up with paddle.
- Support page: desktop 30/70 split (sidebar + body) → tablet sidebar promoted to top accordion → mobile fully collapsed accordion.

## 其他参数

- and PS Plus tier illustrations occupy 60-90% of each section — imagery does the storytelling
- content is left-aligned in a tight column with the imagery breathing in the right 60-70% of the band. Paragraph text is
- Focused: 2px solid #0070d1 border, no halo (relies on the border weight increase as the focus signal).
- Section padding: 96px (96px) desktop → 64px tablet → 48px mobile.
