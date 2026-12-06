---
version: alpha
name: Replicate-design-analysis
description: "开源模型市场风：浅色界面，画布 #f9f7f3，主色 #ea2804，正文色 #202020，标题字体 rb-freigeist-neue，卡片圆角 16px。"

colors:
  primary: "#ea2804"
  primary-deep: "#c01f00"
  on-primary: "#ffffff"
  ink: "#202020"
  body: "#3a3a3a"
  charcoal: "#575757"
  mute: "#646464"
  ash: "#8d8d8d"
  stone: "#bbbbbb"
  on-dark: "#fcfcfc"
  on-dark-mute: "rgba(252,252,252,0.72)"
  canvas: "#f9f7f3"
  surface-bone: "#f3f0e8"
  surface-card: "#ffffff"
  surface-dark: "#202020"
  surface-deep: "#000000"
  hairline: "rgba(32,32,32,0.12)"
  hairline-strong: "#202020"
  divider-dark: "rgba(255,255,255,0.2)"
  hero-warm: "#ea2804"
  hero-glow: "#ff6a3d"
  hero-pink: "#f4a8a0"
  badge-success: "#2b9a66"
  link: "#ea2804"
  ring-focus: "rgba(59,130,246,0.5)"
  github-dark: "#24292e"

typography:
  display-xxl:
    fontFamily: rb-freigeist-neue
    fontSize: 128px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -3px
  display-xl:
    fontFamily: rb-freigeist-neue
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -1.8px
  display-lg:
    fontFamily: rb-freigeist-neue
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -1px
  display-md:
    fontFamily: rb-freigeist-neue
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.5px
  heading-lg:
    fontFamily: basier-square
    fontSize: 38.4px
    fontWeight: 600
    lineHeight: 0.83
    letterSpacing: -0.5px
  heading-md:
    fontFamily: basier-square
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: -0.35px
  heading-sm:
    fontFamily: basier-square
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: -0.3px
  subtitle:
    fontFamily: rb-freigeist-neue
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.56
    letterSpacing: 0
  body-lg:
    fontFamily: basier-square
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
    letterSpacing: 0
  body-md:
    fontFamily: basier-square
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: basier-square
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  button-md:
    fontFamily: basier-square
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.0
    letterSpacing: 0
  button-sm:
    fontFamily: basier-square
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.0
    letterSpacing: 0
  caption:
    fontFamily: basier-square
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: 0
  caption-tight:
    fontFamily: basier-square
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.43
    letterSpacing: -0.35px
  code-md:
    fontFamily: jetbrains-mono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  code-sm:
    fontFamily: jetbrains-mono
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 10px
  lg: 16px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  xxxl: 48px
  section: 96px
  band: 160px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 12px 24px
    height: 44px
  button-primary-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
  button-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 12px 24px
    height: 44px
  button-outline:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 11px 23px
    height: 44px
  button-ghost:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 16px
    height: 36px
  button-icon:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 36px
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 12px 20px
    height: 44px
  hero-band:
    backgroundColor: "{colors.hero-warm}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    rounded: "{rounded.none}"
    padding: 96px 32px
  model-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px
  collection-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.md}"
    padding: 24px
  pricing-tier:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-featured:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  code-block:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code-md}"
    rounded: "{rounded.md}"
    padding: 24px
  code-tab:
    backgroundColor: "{colors.surface-deep}"
    textColor: "{colors.on-dark-mute}"
    typography: "{typography.code-sm}"
    rounded: "{rounded.xs}"
    padding: 6px 12px
  badge-status:
    backgroundColor: "{colors.badge-success}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  badge-tag:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    height: 60px
  sub-nav-pill:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 6px 14px
  contributor-avatar:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 40px
  footer:
    backgroundColor: "{colors.surface-deep}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 32px
---

# 开源模型市场风 · Replicate-design-analysis

**定位**：A warm cream canvas replaces the typical；Hot orange is reserved for the primary CTA；Display headlines run massive

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ea2804 | brand accent |
| primary-deep | #c01f00 | used on button-primary-pressed |
| on-primary | #ffffff | label colour on top of #ea2804 surfaces |
| ink | #202020 | primary text colour |
| body | #3a3a3a | long-form body copy where ink would feel too heavy at 18px+… |
| charcoal | #575757 | captions, metadata, secondary nav |
| mute | #646464 | supporting text and inactive labels |
| ash | #8d8d8d | tertiary text, placeholder copy |
| stone | #bbbbbb | disabled foreground, neutral icon outlines |
| on-dark | #fcfcfc | primary text on #202020 and #000000 |
| on-dark-mute | rgba(252,252,252,0.72) | dark-mute 上的文字 |
| canvas | #f9f7f3 | default page background |
| surface-bone | #f3f0e8 | half-step deeper cream used for inset card groups and feature… |
| surface-card | #ffffff | pure white for individual model cards, search inputs, and… |
| surface-dark | #202020 | code wells, featured pricing tier, and the "how it works"… |
| surface-deep | #000000 | footer canvas and the inset code-tab strip inside… |
| hairline | rgba(32,32,32,0.12) |  |
| hairline-strong | #202020 | button outlines, focused inputs, and structural separators |
| divider-dark | rgba(255,255,255,0.2) |  |
| hero-warm | #ea2804 |  |
| hero-glow | #ff6a3d | lighter orange that appears in the radial atmospheric mesh… |
| hero-pink | #f4a8a0 | warm pink wash that softens the bottom edge of the hero band… |
| badge-success | #2b9a66 | inline success badges and "running" status pills on model cards |
| link | #ea2804 | same as primary orange, intentionally pulling links into the… |
| ring-focus | rgba(59,130,246,0.5) | 聚焦态 |
| github-dark | #24292e | GitHub-branded button surface (kept off-brand-on-purpose to… |

## 字体

字体族：rb-freigeist-neue、basier-square、jetbrains-mono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 128px | 700 | 1.0 | -3px | The single hero "Run AI" / "Imagine what you can build" headline. One per page. |
| display-xl | 72px | 700 | 1.0 | -1.8px | Section openers ("How it works", "Scale on Replicate"). |
| display-lg | 48px | 700 | 1.0 | -1px | Sub-section titles, pricing tier names. |
| display-md | 30px | 600 | 1.2 | -0.5px | Feature card titles. |
| heading-lg | 38.4px | 600 | 0.83 | -0.5px | Tightly-stacked basier-square headlines, used in pricing and enterprise hero. |
| heading-md | 24px | 600 | 1.33 | -0.35px | Card titles, model detail headers. |
| heading-sm | 20px | 600 | 1.4 | -0.3px | List section headers. |
| subtitle | 18px | 600 | 1.56 | 0 | Lead paragraphs in display sections. |
| body-lg | 18px | 400 | 1.56 | 0 | Marketing prose. |
| body-md | 16px | 400 | 1.5 | 0 | Default body. |
| body-sm | 14px | 400 | 1.43 | 0 | Captions, metadata. |
| button-md | 16px | 600 | 1.0 | 0 | Default button label. |
| button-sm | 14px | 600 | 1.0 | 0 | Compact button label, sub-nav pills. |
| caption | 12px | 400 | 1.33 | 0 | Footer disclosure, copyright. |
| caption-tight | 14px | 600 | 1.43 | -0.35px | Emphatic small caption used in pricing tier rows. |
| code-md | 14px | 400 | 1.43 | 0 | Code blocks and inline code. |
| code-sm | 11px | 400 | 1.5 | 0 | Code-tab labels and small inline tokens. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px / 160px

- Base unit: 4px, with the working scale on multiples of 4 / 8 / 16.
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 48px · 96px · 160px.
- Section padding: 96px (96px) vertical between full-width bands; 160px (160px) when a band needs extra editorial breathing room (the hero, the closing "Imagine what you can build" stripe).
- Card internal padding: 16px (16px) on model-card, 32px (32px) on pricing-tier.
- Max content width ≈ 1280px on body sections, 1440px on hero bands which run full-bleed.
- Model grid on collections: 4 columns at desktop, 3 at tablet large, 2 at tablet, 1 at mobile.
- Pricing: 3-tier grid centred at desktop, stacking vertically below 1024px; the centre tier flips to pricing-tier-featured (dark inversion) as the recommended option.
- Code-story sections: a 2-up split — narrative copy left, code well right — collapsing to stacked at < 1024px.
- Whitespace on cream is generous and editorial — sections breathe at 96px and key bands open at 160px so the typography can scale up without feeling cramped.
- Inside cards, the system tightens to 16–32px so model thumbnails, statuses, and metadata sit in a compact list-of-cards rhythm.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Hero bands, full-bleed sections, footer. |
| xs | 4px | Code tabs, inline tags inside code wells. |
| sm | 6px | Mid-radius callouts, small inset chips. |
| md | 10px | Model cards, collection tiles, code wells. |
| lg | 16px | Pricing tiers, larger feature cards. |
| full | 9999px | Buttons, inputs, badges, avatars, pills. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — flat | No shadow, no border | Default cream canvas, full-bleed bands. |
| 1 — outline | 1px solid `rgba(32,32,32,0.12)` or `#202020` | Model cards, pricing tiers, collection tiles. |
| 2 — bone inset | Surface colour shift to `#f3f0e8` inside a `#f9f7f3` band | Feature group containers, "How it works" walkthrough. |
| 3 — dark inversion | Card swaps to `#202020` against cream | Code wells, featured pricing tier, "Scale on Replicate" hero card. |
| 4 — soft drop | `0 8px 24px rgba(32,32,32,0.08)` | Hover-anchored model thumbnails (visual only — not interaction-state-documented). |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ea2804 | #ffffff | 16px | 9999px | 12px 24px |  | orange CTA |
| button-primary-pressed | #c01f00 | #ffffff | 16px | 9999px |  |  | 按下态 |
| button-dark | #202020 | #fcfcfc | 16px | 9999px | 12px 24px |  | dark CTA |
| button-outline | #ffffff | #202020 | 16px | 9999px | 11px 23px |  | outlined CTA |
| button-ghost | #f9f7f3 | #202020 | 16px | 9999px | 8px 16px | 无边框 | inline button |
| button-icon | #ffffff | #202020 |  | 9999px |  |  | icon button |
| text-input | #ffffff | #202020 | 16px | 9999px | 12px 20px |  | default input |
| hero-band | #ea2804 | #fcfcfc | 72px | 0px | 96px 32px |  | full-bleed hero |
| model-card | #ffffff | #202020 | 16px | 10px | 16px |  | model listing card |
| collection-tile | #f9f7f3 | #202020 | 24px | 10px | 24px |  | collection-of-models tile |
| pricing-tier | #ffffff | #202020 | 16px | 16px | 32px |  | pricing tier card |
| pricing-tier-featured | #202020 | #fcfcfc | 16px | 16px | 32px |  | featured pricing tier |
| code-block | #202020 | #fcfcfc | 14px | 10px | 24px |  | code well |
| code-tab | #000000 | rgba(252,252,252,0.72) | 11px | 4px | 6px 12px |  | code tab chip |
| badge-status | #2b9a66 | #fcfcfc | 12px | 9999px | 4px 10px |  | model status badge |
| badge-tag | #f9f7f3 | #202020 | 12px | 9999px | 4px 10px |  | neutral tag |
| nav-bar | #f9f7f3 | #202020 | 14px | 0px | 60px |  | top nav (desktop) |
| sub-nav-pill | #ffffff | #202020 | 14px | 9999px | 6px 14px |  | sub-nav chip |
| contributor-avatar | #ffffff | #202020 |  | 9999px |  |  | community contributor |
| footer | #000000 | #fcfcfc | 14px | 0px | 64px 32px |  | global footer |

## 必须

- Use #f9f7f3 (cream) as the default page background
- Reserve #ea2804 for the primary CTA, the home hero band, and inline links
- Set every interactive element to 9999px
- Step content cards up to 10px (10px) or 16px (16px)
- Open hero bands with 128px (128px) and 72px (72px) at…
- Use rb-freigeist-neue for all display, basier-square for UI/body, jetbrains-mono for code
- Render code in code-block with a #202020 background
- Pair photography with 10px corners and full-bleed crop inside cards

## 禁止

- Don't replace cream with pure white at the page level
- Don't introduce a secondary brand colour
- Don't loosen display lineHeight past 1.0
- Don't bump body weight to 500 for emphasis
- Don't apply 9999px to content cards
- Don't put code in a light grey box
- Don't use orange on body text or large surfaces
- Don't add drop shadows on cream surfaces

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop XL | ≥ 1440px | Full max-width 1280 body, hero band runs full-bleed, 4-up model grid. |
| Desktop | 1280–1439px | Container shrinks; padding `24px` (24px) sides. |
| Tablet Large | 1024–1279px | Model grid 3-up, code-story splits remain 2-up. |
| Tablet | 768–1023px | Model grid 2-up, code-story stacks (narrative on top, code below), pricing stacks vertically. |
| Mobile Large | 426–767px | Model grid 1-up at 480px+, nav collapses to hamburger, hero `128px` clamps to 64px. |
| Mobile | ≤ 425px | All grids 1-up, hero clamps to 48px, section padding `96px` collapses to 64px. |

- Top-level nav collapses to hamburger at < 1024px; the wordmark and button-primary stay anchored.
- Hero 128px clamps: 128px → 96px → 64px → 48px across the breakpoint ladder.
- Pricing 3-up grid stacks vertically at < 1024px with the featured tier remaining centre-stacked.
- Code-story splits switch from side-by-side to stacked at < 1024px, code well always second.
- Sub-nav pills convert from a wrap row to a horizontal scroll-rail at < 768px.

## 其他参数

- clamp display lineHeight to 1.0 explicitly and apply a -3% letter-spacing on display-xxl / display-xl to match the
