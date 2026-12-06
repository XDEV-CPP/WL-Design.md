---
version: alpha
name: Revolut-design-analysis
description: "新银行活力风：，主色 #494fdf，正文色 #191c1f，标题字体 Aeonik Pro，卡片圆角 20px。"

colors:
  primary: "#494fdf"
  primary-bright: "#4f55f1"
  primary-deep: "#3a40c4"
  on-primary: "#ffffff"
  ink: "#191c1f"
  body: "#1f2226"
  charcoal: "#3a3d40"
  mute: "#505a63"
  ash: "#5c5e60"
  stone: "#8d969e"
  faint: "#c9c9cd"
  on-dark: "#ffffff"
  on-dark-mute: "rgba(255,255,255,0.72)"
  canvas-light: "#ffffff"
  canvas-dark: "#000000"
  surface-soft: "#f4f4f4"
  surface-card: "#ffffff"
  surface-deep: "#0a0a0a"
  surface-elevated: "#16181a"
  hairline-light: "#e2e2e7"
  hairline-dark: "rgba(255,255,255,0.12)"
  hairline-strong: "#191c1f"
  divider-soft: "rgba(255,255,255,0.06)"
  accent-teal: "#00a87e"
  accent-blue-link: "#376cd5"
  accent-light-blue: "#007bc2"
  accent-light-green: "#428619"
  accent-green-text: "#006400"
  accent-yellow: "#b09000"
  accent-warning: "#ec7e00"
  accent-pink: "#e61e49"
  accent-danger: "#e23b4a"
  accent-deep-red: "#8b0000"
  accent-brown: "#936d62"
  link: "#376cd5"

typography:
  display-xxl:
    fontFamily: Aeonik Pro
    fontSize: 136px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: -2.72px
  display-xl:
    fontFamily: Aeonik Pro
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: -0.8px
  display-lg:
    fontFamily: Aeonik Pro
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.21
    letterSpacing: -0.48px
  display-md:
    fontFamily: Aeonik Pro
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.4px
  heading-lg:
    fontFamily: Aeonik Pro
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.19
    letterSpacing: -0.32px
  heading-md:
    fontFamily: Aeonik Pro
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.33
    letterSpacing: 0
  heading-sm:
    fontFamily: Aeonik Pro
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
    letterSpacing: -0.09px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.24px
  body-md-bold:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0.16px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  button-lg:
    fontFamily: Aeonik Pro
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
  button-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0.24px
  button-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.43
  caption:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
  link-emph:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0.24px

rounded:
  none: 0px
  sm: 8px
  md: 12px
  lg: 20px
  xl: 28px
  full: 9999px

spacing:
  xxs: 4px
  xs: 6px
  sm: 8px
  md: 14px
  lg: 16px
  xl: 24px
  xxl: 32px
  xxxl: 48px
  block: 80px
  section: 88px
  band: 120px

components:
  button-primary:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.canvas-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 14px 28px
    height: 48px
  button-primary-pressed:
    backgroundColor: "{colors.faint}"
    textColor: "{colors.canvas-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
  button-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 14px 28px
    height: 48px
  button-soft:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 14px 28px
    height: 48px
  button-outline-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 13px 27px
    height: 48px
  button-outline-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 13px 27px
    height: 48px
  button-pill-sm:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 8px 16px
    height: 36px
  text-input:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 14px 16px
    height: 56px
  hero-band-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xxl}"
    rounded: "{rounded.none}"
    padding: 88px 24px
  hero-band-photo:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    rounded: "{rounded.none}"
    padding: 0
  feature-card-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  feature-card-dark:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  plan-card:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  plan-card-featured:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  product-mockup:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.xl}"
    padding: 48px
  download-tile:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 56px
  badge-tag:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 4px 12px
  badge-feature:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 4px 12px
  nav-bar:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
    height: 64px
  sub-nav-pill:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 8px 16px
  footer:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark-mute}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 80px 24px
---

# 新银行活力风 · Revolut-design-analysis

**定位**：Two-mode canvas system；Display typography is Aeonik Pro 500 at；The actual primary CTA is

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #494fdf | brand accent |
| primary-bright | #4f55f1 | one-step-up bright variant used in inline link colour and… |
| primary-deep | #3a40c4 | active/pressed state of cobalt elements |
| on-primary | #ffffff | label colour on top of #494fdf surfaces |
| ink | #191c1f | primary text colour |
| body | #1f2226 | long-form body where #191c1f would feel slightly too sharp |
| charcoal | #3a3d40 | captions, secondary nav |
| mute | #505a63 | supporting text |
| ash | #5c5e60 | tertiary text, footer copy |
| stone | #8d969e | metadata, subtle captions |
| faint | #c9c9cd | disabled foreground, hairline replacements |
| on-dark | #ffffff | primary text on #000000 |
| on-dark-mute | rgba(255,255,255,0.72) | dark-mute 上的文字 |
| canvas-light | #ffffff | white catalogue mode for FAQ, download tiles, comparison tables |
| canvas-dark | #000000 | storytelling canvas |
| surface-soft | #f4f4f4 | subtle off-white used on download tiles, soft buttons, and… |
| surface-card | #ffffff | pure white card surface, used for feature cards in white-canvas… |
| surface-deep | #0a0a0a | one-step-up dark surface for inset cards inside black-canvas… |
| surface-elevated | #16181a | planning-section card background |
| hairline-light | #e2e2e7 | 1px dividers inside white bands |
| hairline-dark | rgba(255,255,255,0.12) |  |
| hairline-strong | #191c1f | structural full-strength dividers and the outline of light cards |
| divider-soft | rgba(255,255,255,0.06) |  |
| accent-teal | #00a87e | used in product mockup illustrations |
| accent-blue-link | #376cd5 | default inline link colour on white surfaces |
| accent-light-blue | #007bc2 | inline link colour in dark photo headers |
| accent-light-green | #428619 | success / positive product callouts |
| accent-green-text | #006400 | inline success text |
| accent-yellow | #b09000 | caution / pending state in product mockups |
| accent-warning | #ec7e00 | full-saturation orange used in warning illustrations |
| accent-pink | #e61e49 | used inside product photography and category iconography |
| accent-danger | #e23b4a | destructive / error state |
| accent-deep-red | #8b0000 | inline error text |
| accent-brown | #936d62 | single warm-neutral used in metals tier card chrome |
| link | #376cd5 | default inline link colour |

## 字体

字体族：Aeonik Pro、Inter

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 136px | 500 | 1.0 | -2.72px | The flagship hero ("Banking & Beyond"). One per page. |
| display-xl | 80px | 500 | 1.0 | -0.8px | Section openers ("Join the 70+ million using Revolut"). |
| display-lg | 48px | 500 | 1.21 | -0.48px | Sub-section titles. |
| display-md | 40px | 500 | 1.2 | -0.4px | Feature card titles. |
| heading-lg | 32px | 500 | 1.19 | -0.32px | Plan card titles. |
| heading-md | 24px | 500 | 1.33 | 0 | Section sub-titles. |
| heading-sm | 20px | 500 | 1.4 | 0 | List headers, prominent labels. |
| body-lg | 18px | 400 | 1.56 | -0.09px | Marketing prose. |
| body-md | 16px | 400 | 1.5 | 0.24px | Default body. |
| body-md-bold | 16px | 600 | 1.5 | 0.16px | Emphatic body. |
| body-sm | 14px | 400 | 1.43 |  | Captions, metadata. |
| button-lg | 20px | 500 | 1.4 |  | Hero CTAs (Aeonik Pro). |
| button-md | 16px | 600 | 1.5 | 0.24px | Default button label. |
| button-sm | 14px | 600 | 1.43 |  | Pill chips, sub-nav. |
| caption | 13px | 400 | 1.4 |  | Footer disclosure, regulatory text. |
| link-emph | 16px | 700 | 1.5 | 0.24px | Emphatic inline link in dark mode. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 6px / 8px / 14px / 16px / 24px / 32px / 48px / 80px / 88px / 120px

- Base unit: 4px, with the working scale on multiples of 4 / 8 / 16.
- Tokens: 4px · 6px · 8px · 14px · 16px · 24px · 32px · 48px · 80px · 88px · 120px.
- Section padding: 88px (88px) vertical between bands; 120px (120px) on the hero band and the closing planning section.
- Card internal padding: 32px (32px) on feature-card-light, plan-card, feature-card-dark.
- Max content width ≈ 1200px on body sections; hero bands run full-bleed.
- Plan grid: 4-up plan cards on the home page, stacking 2-up at tablet and 1-up at small mobile.
- Feature grid: 3-up at desktop, 2-up at tablet, 1-up at mobile.
- Whitespace is generous and editorial — sections breathe at 88–120px so display headlines have room to register at 80–136px without feeling cramped.
- Inside cards, padding stays at 32px so feature copy and plan tiers have a consistent rhythm.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Hero bands, full-bleed sections, footer. |
| sm | 8px | Inline tags, small chips. |
| md | 12px | Form inputs, download tiles. |
| lg | 20px | Feature cards, plan cards. |
| xl | 28px | Product mockup containers. |
| full | 9999px | Buttons, pills, badges, tabs. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — flat | No shadow, no border | Default canvas bands (light or dark), full-bleed hero. |
| 1 — surface card | `#ffffff` (white) on `#f4f4f4` band | Feature cards inside light bands. |
| 2 — surface elevated dark | `#16181a` (`#16181a`) on `#000000` | Plan cards inside the planning section. |
| 3 — featured surface | `#494fdf` on `#000000` | Featured plan card (cobalt violet inversion). |
| 4 — product mockup | Full-bleed photo asset | Hero phone / card / terminal mockup bands. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ffffff | #000000 | 16px | 9999px | 14px 28px |  | white CTA on dark |
| button-primary-pressed | #c9c9cd | #000000 | 16px | 9999px |  |  | 按下态 |
| button-dark | #000000 | #ffffff | 16px | 9999px | 14px 28px |  | dark CTA on light |
| button-soft | #f4f4f4 | #191c1f | 16px | 9999px | 14px 28px |  | soft surface CTA |
| button-outline-light | #ffffff | #191c1f | 16px | 9999px | 13px 27px |  | outlined CTA on light |
| button-outline-dark | #000000 | #ffffff | 16px | 9999px | 13px 27px |  | outlined CTA on dark |
| button-pill-sm | #f4f4f4 | #191c1f | 14px | 9999px | 8px 16px |  | small pill chip |
| text-input | #ffffff | #191c1f | 16px | 12px | 14px 16px |  | default input |
| hero-band-dark | #000000 | #ffffff | 136px | 0px | 88px 24px |  | full-bleed dark hero |
| hero-band-photo | #000000 | #ffffff | 80px | 0px |  |  | photo-led hero |
| feature-card-light | #ffffff | #191c1f | 16px | 20px | 32px |  | feature card on white |
| feature-card-dark | #16181a | #ffffff | 16px | 20px | 32px |  | feature card on dark |
| plan-card | #16181a | #ffffff | 16px | 20px | 32px |  | subscription plan card |
| plan-card-featured | #494fdf | #ffffff | 16px | 20px | 32px |  | featured plan card |
| product-mockup | #000000 | #ffffff |  | 28px | 48px |  | full-bleed product asset |
| download-tile | #f4f4f4 | #191c1f | 14px | 12px | 12px 20px |  | app store download tile |
| badge-tag | #f4f4f4 | #191c1f | 13px | 9999px | 4px 12px |  | neutral tag |
| badge-feature | #494fdf | #ffffff | 13px | 9999px | 4px 12px |  | feature highlight badge |
| nav-bar | #000000 | #ffffff | 16px | 0px | 64px |  | top nav (desktop) |
| sub-nav-pill | #16181a | #ffffff | 14px | 9999px | 8px 16px |  | sub-nav chip |
| footer | #000000 | rgba(255,255,255,0.72) | 14px | 0px | 80px 24px |  | global footer |

## 必须

- Switch full bands between #000000 (storytelling) and #ffffff (catalogue)
- Use button-primary (white pill on dark) as the primary CTA on every dark hero band
- Reserve #494fdf for the featured plan card and the brand wordmark
- Set hero headlines in Aeonik Pro 500 at 80–136px with lineHeight: 1.0 and large negative…
- Use Inter for body, button labels, captions
- Apply 9999px to every button and pill; 20px (20px) to feature and plan cards…
- Show product mockups full-bleed inside dark sections
- Use the wide accent palette (#00a87e, #e61e49…

## 禁止

- Don't use accent colours (#00a87e, #e61e49, etc.) as button surfaces
- Don't use a near-black canvas
- Don't pair white text with cobalt violet inside body content
- Don't add drop shadows on cards
- Don't introduce a secondary brand colour
- Don't loosen Aeonik Pro lineHeight past 1.0 on display sizes
- Don't bump body Inter to weight 500
- Don't pair #000000 with another dark surface beyond #16181a

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop XL | ≥ 1440px | 4-up plan grid, full-bleed product mockup bands, max content 1200. |
| Desktop | 1280–1439px | Container shrinks; xl side padding. |
| Tablet Large | 1024–1279px | Plan grid 4-up; feature grid 3-up. |
| Tablet | 768–1023px | Plan grid 2-up; feature grid 2-up. |
| Mobile Large | 426–767px | Plan grid 1-up; feature grid 1-up; nav collapses to hamburger; hero `display-xxl` clamps to 64px. |
| Mobile | ≤ 425px | All grids 1-up; hero clamps to 48px; section padding `88px` collapses to 64px. |

- Top-level nav collapses to hamburger at < 1024px; the wordmark and button-primary stay anchored.
- Hero 136px clamps: 136px → 80px → 64px → 48px across the breakpoint ladder.
- Plan grid steps from 4-up to 2-up at < 1024px to 1-up at < 768px.
- Product mockup bands maintain full-bleed at every breakpoint; the asset crops inward rather than letterboxing.
- Sub-nav pills convert from a wrap row to a horizontal scroll-rail at < 768px.

## 其他参数

- Apply -1% letter-spacing on display sizes to match the original tightness.
- All buttons ship at minimum 48px tall — comfortably exceeds WCAG AAA (44px).
