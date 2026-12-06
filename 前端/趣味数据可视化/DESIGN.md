---
version: alpha
name: PostHog-design-analysis
description: "趣味数据可视化：浅色界面，画布 #eeefe9，主色 #f7a501，正文色 #23251d，标题字体 IBM Plex Sans Variable，卡片圆角 8px。"

colors:
  primary: "#f7a501"
  primary-pressed: "#dd9001"
  primary-active: "#b17816"
  on-primary: "#23251d"
  ink: "#23251d"
  body: "#4d4f46"
  charcoal: "#33342d"
  mute: "#6c6e63"
  ash: "#9b9c92"
  stone: "#b6b7af"
  hairline: "#bfc1b7"
  hairline-soft: "#dcdfd2"
  on-dark: "#ffffff"
  canvas: "#eeefe9"
  surface-soft: "#e5e7e0"
  surface-card: "#ffffff"
  surface-doc: "#fcfcfa"
  surface-dark: "#23251d"
  link-blue: "#1d4ed8"
  link-teal: "#1078a3"
  accent-blue: "#2c84e0"
  accent-blue-soft: "#dceaf6"
  accent-red: "#cd4239"
  accent-red-soft: "#f7d6d3"
  accent-green: "#2c8c66"
  accent-green-soft: "#d9eddf"
  accent-purple: "#7c44a6"
  accent-purple-soft: "#e7d8ee"
  focus-ring: "rgba(59,130,246,0.5)"

typography:
  display-xl:
    fontFamily: IBM Plex Sans Variable
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  display-lg:
    fontFamily: IBM Plex Sans Variable
    fontSize: 24px
    fontWeight: 800
    lineHeight: 1.33
    letterSpacing: -0.6px
  heading-lg:
    fontFamily: IBM Plex Sans Variable
    fontSize: 21px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: -0.5px
  heading-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0
  heading-sm:
    fontFamily: IBM Plex Sans Variable
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
    textTransform: uppercase
  heading-sm-mixed:
    fontFamily: IBM Plex Sans Variable
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.56
    letterSpacing: 0
  body-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-strong:
    fontFamily: IBM Plex Sans Variable
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: IBM Plex Sans Variable
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.71
    letterSpacing: 0
  body-sm-strong:
    fontFamily: IBM Plex Sans Variable
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.71
    letterSpacing: 0
  body-xs:
    fontFamily: IBM Plex Sans Variable
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0
  caption-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.71
    letterSpacing: 0
  caption-sm:
    fontFamily: IBM Plex Sans Variable
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  caption-xs:
    fontFamily: IBM Plex Sans Variable
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: 0
    textTransform: uppercase
  utility-xs:
    fontFamily: IBM Plex Sans Variable
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.33
    letterSpacing: 0
    textTransform: uppercase
  link-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button-md:
    fontFamily: IBM Plex Sans Variable
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  button-sm:
    fontFamily: IBM Plex Sans Variable
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0
  code-sm:
    fontFamily: ui-monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  code-xs:
    fontFamily: Source Code Pro
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 40px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 40px
  button-tertiary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
  button-disabled:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ash}"
    rounded: "{rounded.md}"
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 36px
  text-input-focused:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  search-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 12px
    height: 36px
  product-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  doc-card:
    backgroundColor: "{colors.surface-doc}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  feature-tile:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-sm-mixed}"
    rounded: "{rounded.md}"
    padding: 20px
  pricing-tier-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 32px
  hedgehog-mascot-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 24px
  product-tab:
    backgroundColor: "transparent"
    textColor: "{colors.body}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.md}"
    padding: 8px 12px
  product-tab-active:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.md}"
  pill-tab:
    backgroundColor: "transparent"
    textColor: "{colors.body}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 6px 14px
  pill-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
  badge-uppercase:
    backgroundColor: "transparent"
    textColor: "{colors.body}"
    typography: "{typography.utility-xs}"
    rounded: "{rounded.none}"
  badge-promo:
    backgroundColor: "{colors.accent-blue-soft}"
    textColor: "{colors.link-blue}"
    typography: "{typography.caption-xs}"
    rounded: "{rounded.full}"
    padding: 2px 8px
  banner-tip-blue:
    backgroundColor: "{colors.accent-blue-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  banner-tip-green:
    backgroundColor: "{colors.accent-green-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  banner-tip-red:
    backgroundColor: "{colors.accent-red-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  banner-tip-purple:
    backgroundColor: "{colors.accent-purple-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  code-block:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code-sm}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  inline-code:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.code-xs}"
    rounded: "{rounded.xs}"
    padding: 2px 6px
  primary-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    height: 56px
  sub-nav-strip:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-xs}"
    rounded: "{rounded.none}"
    height: 40px
  doc-sidebar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-xs}"
    rounded: "{rounded.none}"
    width: 240px
  footer-section:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-xs}"
    rounded: "{rounded.none}"
    padding: 32px 24px
  link-inline:
    textColor: "{colors.link-teal}"
    typography: "{typography.link-md}"
---

# 趣味数据可视化 · PostHog-design-analysis

**定位**：Warm cream canvas end-to-end with no；Single yellow-orange CTA pill with deep；IBM Plex Sans Variable across every text

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #f7a501 | universal primary CTA |
| primary-pressed | #dd9001 | pressed state for the primary pill |
| primary-active | #b17816 | deeply-pressed yellow + the system's gold-toned border accent… |
| on-primary | #23251d | primary 上的文字 |
| ink | #23251d | headlines, button text on light, primary nav links |
| body | #4d4f46 | default paragraph text, doc article body, inline link color… |
| charcoal | #33342d | emphasized body text where body is too soft |
| mute | #6c6e63 | metadata, footer link text, in-list secondary annotations |
| ash | #9b9c92 | disabled-state text and lowest-emphasis utility |
| stone | #b6b7af | least-emphasis caption text and disabled icon color |
| hairline | #bfc1b7 | 1px card border, table rule, footer column dividers |
| hairline-soft | #dcdfd2 | in-card row divider, soft inset rule |
| on-dark | #ffffff | primary text on #23251d code blocks |
| canvas | #eeefe9 | warm cream page background |
| surface-soft | #e5e7e0 | button-secondary fill, sub-nav strip background, inline-code… |
| surface-card | #ffffff | true white card and tile background sitting on top of the cream… |
| surface-doc | #fcfcfa | faintly cream-warm white used inside doc article body cards |
| surface-dark | #23251d | deep olive-charcoal used inverted as code-block background |
| link-blue | #1d4ed8 | inline anchor link inside body prose |
| link-teal | #1078a3 | doc-article inline link variant, paired with body text |
| accent-blue | #2c84e0 |  |
| accent-blue-soft | #dceaf6 | "💡 Tip / Info" callout banner inside docs |
| accent-red | #cd4239 |  |
| accent-red-soft | #f7d6d3 | "⚠️ Warning / Caution" callout banner |
| accent-green | #2c8c66 |  |
| accent-green-soft | #d9eddf | "✅ Success / Positive" callout banner |
| accent-purple | #7c44a6 |  |
| accent-purple-soft | #e7d8ee | "📘 Note / Reference" callout banner |
| focus-ring | rgba(59,130,246,0.5) |  |

## 字体

字体族：IBM Plex Sans Variable、ui-monospace、Source Code Pro

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 36px | 700 | 1.5 | 0 | Hero headline ("The new way to build products") |
| display-lg | 24px | 800 | 1.33 | -0.6px | Section headline, pricing tier name |
| heading-lg | 21px | 700 | 1.4 | -0.5px | Sub-section heading, doc-article H2 |
| heading-md | 20px | 700 | 1.4 | 0 | Card group title, in-grid heading |
| heading-sm | 18px | 700 | 1.5 | 0 | Section eyebrow ("UNDERSTAND PRODUCT USAGE") |
| heading-sm-mixed | 18px | 600 | 1.56 | 0 | Card title in mixed-case (no uppercase transform) |
| body-md | 16px | 400 | 1.5 | 0 | Body copy, default paragraph |
| body-strong | 16px | 600 | 1.5 | 0 | Inline emphasis, primary nav link, in-card label |
| body-sm | 15px | 400 | 1.71 | 0 | Doc article body, marketing card description |
| body-sm-strong | 15px | 600 | 1.71 | 0 | Sub-section emphasis inside doc article |
| body-xs | 14px | 500 | 1.43 | 0 | Doc sidebar item, metadata, in-list caption |
| caption-md | 14px | 700 | 1.71 | 0 | Card eyebrow, link cluster header |
| caption-sm | 13px | 500 | 1.5 | 0 | Compact metadata caption |
| caption-xs | 12px | 600 | 1.33 | 0 | Inline badge label |
| utility-xs | 12px | 700 | 1.33 | 0 | Section-eyebrow utility text, footer category header |
| link-md | 16px | 400 | 1.5 | 0 | Inline body anchor link |
| button-md | 14px | 700 | 1.5 | 0 | Standard primary/secondary button label |
| button-sm | 13px | 500 | 1 | 0 | Pill chip / compact CTA |
| code-sm | 14px | 400 | 1.43 | 0 | Code block content |
| code-xs | 14px | 500 | 1.43 | 0 | Inline code chip |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 80px

- Base unit: 8px (with finer 2/4/6px steps for tight inline gaps in callout banners and pill buttons).
- Universal section rhythm: every page in the set uses 80px (80px) as the vertical gap between major content blocks. Card grids use 16px (16px) gutters; card internal padding sits at 24px (24px) for product cards and 32px (32px) for pricing tier cards.
- Max width: ~1280px content area at desktop with 24px gutters (~48px at ultrawide). Doc article body sits at ~720px max width with the 240px sidebar pushing the article column right of center.
- Marketing card grid: 4-up at desktop, 3-up at 1024px, 2-up at 768px, 1-up at 480px. Cards preserve a fixed 1:1 or 4:3 ratio.
- Pricing tier grid: 3-up at desktop with a left rail of plan info, collapsing to 2-up + 1 at tablet and 1-up at mobile.
- Doc layout: desktop 240px sticky left sidebar + ~720px article body + (optional) 200px right TOC rail = ~1160px content width.
- Footer: 6-column horizontal link grid at desktop, 3-up at tablet, 2-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Sub-nav strip, footer, doc sidebar, primary nav — flat structural surfaces |
| xs | 2px | Inline <code> chips, micro-rule highlights |
| sm | 4px | Inline buttons, form inputs, micro chips |
| md | 6px | Marketing cards, pricing cards, doc cards, code blocks, every standard CTA |
| lg | 8px | Tab top corners (6px 0 0 on active tab) and rare large containers |
| full | 9999px | Pill chips and pill-style CTAs ("Get started — free" sticky CTA in nav) |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No border, no shadow | Default for canvas-on-canvas blocks, hero text, body sections |
| 1 — Hairline border | 1px solid `#bfc1b7` | Marketing cards, pricing tier cards, doc sidebar items, footer column rules |
| 2 — Hairline soft | 1px solid `#dcdfd2` | In-card row divider between adjacent rows |
| 3 — Inverted dark code block | `#23251d` fill | Code samples inside doc cards — the system's only "elevated" surface uses color, not shadow |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #f7a501 | #23251d | 14px | 6px | 8px 16px |  | the universal PostHog CTA |
| button-primary-pressed | #dd9001 | #23251d | 14px | 6px |  |  | 按下态 |
| button-secondary | #e5e7e0 | #23251d | 14px | 6px | 8px 16px |  | soft alternative on cream canvas |
| button-tertiary | transparent | #23251d | 14px | 6px | 8px 12px |  | ghost text button |
| button-disabled | #e5e7e0 | #9b9c92 |  | 6px |  |  | 禁用态 |
| text-input | #ffffff | #23251d | 16px | 6px | 8px 12px |  | 输入框 |
| text-input-focused | #ffffff | #23251d |  | 6px |  |  | 聚焦态 |
| search-input | #ffffff | #23251d | 16px | 6px | 8px 12px |  | utility search field (doc sidebar, "Ask PostHog AI") |
| product-card | #ffffff | #23251d | 16px | 6px | 24px |  | marketing tile / feature card |
| doc-card | #fcfcfa | #23251d | 16px | 6px | 24px |  | doc article body card |
| feature-tile | #ffffff | #23251d | 18px | 6px | 20px |  | small marketing feature tile |
| pricing-tier-card | #ffffff | #23251d | 16px | 6px | 32px |  | pricing plan card |
| hedgehog-mascot-card | #ffffff | #23251d | 16px | 6px | 24px |  | feature card with margin-anchored hedgehog |
| product-tab | transparent | #4d4f46 | 16px | 6px | 8px 12px |  |  |
| product-tab-active | #ffffff | #23251d | 16px | 6px |  |  |  |
| pill-tab | transparent | #4d4f46 | 13px | 9999px | 6px 14px |  |  |
| pill-tab-active | #23251d | #ffffff | 13px | 9999px |  |  |  |
| badge-uppercase | transparent | #4d4f46 | 12px | 0px |  |  | text-only utility label |
| badge-promo | #dceaf6 | #1d4ed8 | 12px | 9999px | 2px 8px |  | small inline pill chip |
| banner-tip-blue | #dceaf6 | #23251d | 16px | 6px | 16px 20px |  |  |
| banner-tip-green | #d9eddf | #23251d | 16px | 6px | 16px 20px |  |  |
| banner-tip-red | #f7d6d3 | #23251d | 16px | 6px | 16px 20px |  |  |
| banner-tip-purple | #e7d8ee | #23251d | 16px | 6px | 16px 20px |  |  |
| code-block | #23251d | #ffffff | 14px | 6px | 16px 20px |  | dark code sample inside doc card |
| inline-code | #e5e7e0 | #23251d | 14px | 2px | 2px 6px |  | small inline `<code>` chip |
| primary-nav | #eeefe9 | #23251d | 16px | 0px | 56px |  |  |
| sub-nav-strip | #e5e7e0 | #4d4f46 | 14px | 0px | 40px |  | secondary nav bar (under primary) |
| doc-sidebar | #eeefe9 | #4d4f46 | 14px | 0px |  |  | sticky doc-page left sidebar |
| footer-section | #eeefe9 | #4d4f46 | 14px | 0px | 32px 24px |  |  |
| link-inline |  | #1078a3 | 16px |  |  |  | body-prose anchor link |

## 必须

- Use #eeefe9 (cream
- Reserve #f7a501 (yellow-orange) for the primary CTA pill only
- Render the brand wordmark with the hedgehog illustration alongside it, not as a stand-alone wordmark
- Use IBM Plex Sans Variable across every text role
- Stack content sections at 80px (80px) rhythm with no decorative dividers between them…
- Use banner-tip-blue / -green / -red / -purple only inside doc article body for…
- Pair every code sample with the dark code-block surface; inline <code> chips use…
- Anchor a hedgehog mascot illustration in feature tile margins on home and workflows pages

## 禁止

- Don't introduce drop shadows on cards
- Don't add a second saturated chromatic CTA
- Don't replace the cream canvas with pure white or full-bleed dark hero bands
- Don't use the four-color callout banner pastels (#dceaf6, -green, -red, -purple)…
- Don't substitute the hedgehog illustration with a generic icon set
- Don't use uppercase transform outside of 18px, 12px, and…
- Don't pad cards with 32px+ on all sides except for pricing-tier-card

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| ultrawide | 1920px+ | Content max-width holds at 1280px; outer gutters grow to ~80px |
| desktop-large | 1440px | Default — 4-up feature tile grid, 240px sticky doc sidebar visible |
| desktop | 1280px | Same layout with narrower outer gutters |
| desktop-small | 1024px | 4-up tiles collapse to 3-up; doc sidebar remains visible |
| tablet | 768px | 3-up tiles collapse to 2-up; doc sidebar collapses into a top accordion; primary nav becomes hamburger |
| mobile | 480px | Single-column everything; hero `36px` scales 36px → ~28px |
| mobile-narrow | 320px | Section padding tightens to 32px |

- Primary nav: desktop horizontal cluster → tablet hamburger drawer at 768px. The yellow "Get started — free" CTA stays visible at every breakpoint.
- Sub-nav strip: desktop horizontal anchor row → tablet horizontal scroll → mobile select dropdown.
- Marketing card grid: 4-up → 3-up → 2-up → 1-up at 1024, 768, and 480px; gutters drop from 16px to 12px on mobile.
- Pricing grid: 3-up → 2+1 → 1-up stacked at tablet and below.
- Doc layout: desktop 240px sidebar + 720px article → tablet sidebar collapses to a top accordion → mobile fully collapsed accordion.
- Footer: 6-up link columns → 3-up at tablet → 2-up at mobile.

## 其他参数

- pill-tab is ~32–36px height with 14px padding extending to ~44px tappable via inline padding. Doc-sidebar
- Section padding: 80px (80px) desktop → 64px tablet → 48px mobile.
- max-width: 100%.
