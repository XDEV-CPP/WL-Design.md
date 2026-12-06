---
version: alpha
name: ElevenLabs-design-analysis
description: "声音可视化风：浅色界面，画布 #f5f5f5，主色 #292524，正文色 #0c0a09，标题字体 'Waldenburg', 'Times New Roman', serif，卡片圆角 12px。"

colors:
  primary: "#292524"
  primary-active: "#0c0a09"
  ink: "#0c0a09"
  body: "#4e4e4e"
  body-strong: "#292524"
  muted: "#777169"
  muted-soft: "#a8a29e"
  hairline: "#e7e5e4"
  hairline-soft: "#f0efed"
  hairline-strong: "#d6d3d1"
  canvas: "#f5f5f5"
  canvas-soft: "#fafafa"
  canvas-deep: "#0c0a09"
  surface-card: "#ffffff"
  surface-strong: "#f0efed"
  surface-dark: "#0c0a09"
  surface-dark-elevated: "#1c1917"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-dark-soft: "#a8a29e"
  gradient-mint: "#a7e5d3"
  gradient-peach: "#f4c5a8"
  gradient-lavender: "#c8b8e0"
  gradient-sky: "#a8c8e8"
  gradient-rose: "#e8b8c4"
  semantic-error: "#dc2626"
  semantic-success: "#16a34a"

typography:
  display-mega:
    fontFamily: "'Waldenburg', 'Times New Roman', serif"
    fontSize: 64px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -1.92px
  display-xl:
    fontFamily: "'Waldenburg', serif"
    fontSize: 48px
    fontWeight: 300
    lineHeight: 1.08
    letterSpacing: -0.96px
  display-lg:
    fontFamily: "'Waldenburg', serif"
    fontSize: 36px
    fontWeight: 300
    lineHeight: 1.17
    letterSpacing: -0.36px
  display-md:
    fontFamily: "'Waldenburg', serif"
    fontSize: 32px
    fontWeight: 300
    lineHeight: 1.13
    letterSpacing: -0.32px
  display-sm:
    fontFamily: "'Waldenburg', serif"
    fontSize: 24px
    fontWeight: 300
    lineHeight: 1.2
    letterSpacing: 0
  title-md:
    fontFamily: "'Inter', sans-serif"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0
  title-sm:
    fontFamily: "'Inter', sans-serif"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.44
    letterSpacing: 0.18px
  body-md:
    fontFamily: "'Inter', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.16px
  body-strong:
    fontFamily: "'Inter', sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.16px
  body-sm:
    fontFamily: "'Inter', sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.47
    letterSpacing: 0.15px
  caption:
    fontFamily: "'Inter', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "'Inter', sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.96px
    textTransform: uppercase
  button:
    fontFamily: "'Inter', sans-serif"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  nav-link:
    fontFamily: "'Inter', sans-serif"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 24px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  base: 16px
  md: 20px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px

components:
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 10px 20px
    height: 40px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.pill}"
  button-outline:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 9px 19px
    height: 40px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: 96px
  gradient-orb-card:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xxl}"
    padding: 32px
  feature-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 24px
  product-card-stack:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 0
  voice-row:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 12px 0
  voice-icon-circular:
    backgroundColor: "{colors.surface-strong}"
    rounded: "{rounded.full}"
    size: 32px
  pricing-tier-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  pricing-tier-featured:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 12px 16px
    height: 44px
  badge-pill:
    backgroundColor: "{colors.surface-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  cta-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  testimonial-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  audio-waveform-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 24px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px 48px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
---

# 声音可视化风 · ElevenLabs-design-analysis

**定位**：Off-white canvas, warm near-black ink. No；Single primary action: ink pill at；Display runs Waldenburg Light at weight 300

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #292524 | warm near-black pill |
| primary-active | #0c0a09 | Press state |
| ink | #0c0a09 | Display, primary text |
| body | #4e4e4e | Default running-text |
| body-strong | #292524 | Same as primary |
| muted | #777169 | Sub-titles |
| muted-soft | #a8a29e | Disabled text |
| hairline | #e7e5e4 | Default 1px divider |
| hairline-soft | #f0efed | Lighter divider |
| hairline-strong | #d6d3d1 | Stronger panel outline |
| canvas | #f5f5f5 | Off-white page floor |
| canvas-soft | #fafafa | Lighter band for subtle alternating sections |
| canvas-deep | #0c0a09 | used for the rare dark-mode hero (Agents page) |
| surface-card | #ffffff | Pure white card |
| surface-strong | #f0efed | Badges, voice-icon plates |
| surface-dark | #0c0a09 | Dark hero/CTA band canvas |
| surface-dark-elevated | #1c1917 | Cards on dark canvas |
| on-primary | #ffffff | White text on ink pill |
| on-dark | #ffffff | White text on dark hero |
| on-dark-soft | #a8a29e | Muted off-white on dark |
| gradient-mint | #a7e5d3 | Mint green orb |
| gradient-peach | #f4c5a8 | Peach orb |
| gradient-lavender | #c8b8e0 | Lavender orb |
| gradient-sky | #a8c8e8 | Sky-blue orb |
| gradient-rose | #e8b8c4 | Rose orb |
| semantic-error | #dc2626 | Validation errors |
| semantic-success | #16a34a | Confirmation |

## 字体

字体族：'Waldenburg', 'Times New Roman', serif、'Waldenburg', serif、'Inter', sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-mega | 64px | 300 | 1.05 | -1.92px | Homepage hero h1 |
| display-xl | 48px | 300 | 1.08 | -0.96px | Subsidiary heroes |
| display-lg | 36px | 300 | 1.17 | -0.36px | Section heads |
| display-md | 32px | 300 | 1.13 | -0.32px | Sub-section heads |
| display-sm | 24px | 300 | 1.2 | 0 | Card group titles |
| title-md | 20px | 500 | 1.35 | 0 | Component titles — Inter |
| title-sm | 18px | 500 | 1.44 | 0.18px | List labels |
| body-md | 16px | 400 | 1.5 | 0.16px | Default body — Inter |
| body-strong | 16px | 500 | 1.5 | 0.16px | Emphasized body |
| body-sm | 15px | 400 | 1.47 | 0.15px | Footer body |
| caption | 14px | 400 | 1.5 | 0 | Photo captions |
| caption-uppercase | 12px | 600 | 1.4 | 0.96px | Section labels, badges |
| button | 15px | 500 | 1.0 | 0 | CTA pill |
| nav-link | 15px | 500 | 1.4 | 0 | Top-nav menu |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 20px · 24px · 32px · 48px · 96px.
- Section padding: 96px.
- Max content width: ~1200px.
- Editorial body: 12-column grid.
- Feature card grids: 2-up at desktop for hero splits, 3-up for benefit grids.
- Footer: 5-column at desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Reserved |
| xs | 4px | Inline tags |
| sm | 6px | Compact rows |
| md | 8px | Form inputs |
| lg | 12px | Compact cards |
| xl | 16px | Feature cards, pricing tiers |
| xxl | 24px | Gradient orb cards (extra-soft) |
| pill | 9999px | All CTA buttons, badges |
| full | 9999px | Voice icon circles, avatars |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat (canvas) | `#f5f5f5` (#f5f5f5) | Body bands, footer |
| Card | `#ffffff` (#ffffff) | Content cards |
| Hairline border | 1px `#e7e5e4` | Card outlines |
| Soft drop | `0 4px 16px rgba(0, 0, 0, 0.04)` | Hovered cards (single shadow tier) |
| Gradient orb | Radial gradient with one of `{colors.gradient-*}` | Atmospheric depth — never a card surface |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| top-nav | #f5f5f5 | #0c0a09 | 15px |  | 64px |  | Background `#f5f5f5`, text `#0c0a09`, height 64px |
| button-primary | #292524 | #ffffff | 15px | 9999px | 10px 20px |  | Background `#292524`, text `#ffffff`, type… |
| button-primary-active | #0c0a09 | #ffffff |  | 9999px |  |  | Background `#0c0a09` |
| button-outline | transparent | #0c0a09 | 15px | 9999px | 9px 19px |  | Transparent pill with 1px ink border |
| button-tertiary-text | transparent | #0c0a09 | 15px |  |  |  | Inline ink text link |
| hero-band | #f5f5f5 | #0c0a09 | 64px |  | 96px |  | Background `#f5f5f5`, full-width display headline in… |
| gradient-orb-card | #fafafa | #0c0a09 |  | 24px | 32px |  | A large card with a soft radial-gradient orb behind centered display… |
| feature-card | #ffffff | #0c0a09 | 20px | 16px | 24px |  | Background `#ffffff`, text `#0c0a09`, rounded… |
| product-card-stack | #ffffff | #0c0a09 | 16px | 16px |  |  | Background `#ffffff`, rounded `16px`, no… |
| voice-row | transparent | #0c0a09 | 16px |  | 12px 0 |  | Background transparent, 1px hairline divider |
| voice-icon-circular | #f0efed |  |  | 9999px |  |  | Background `#f0efed`, rounded `9999px`, 32px… |
| pricing-tier-card | #ffffff | #0c0a09 | 16px | 16px | 32px |  | Background `#ffffff`, rounded `16px`, padding… |
| pricing-tier-featured | #0c0a09 | #ffffff | 16px | 16px | 32px |  | Background `#0c0a09`, text `#ffffff` |
| text-input | #ffffff | #0c0a09 | 16px | 8px | 12px 16px |  | Background `#ffffff`, text `#0c0a09`, rounded… |
| badge-pill | #f0efed | #0c0a09 | 12px | 9999px | 4px 10px |  | Background `#f0efed`, text `#0c0a09`, type… |
| cta-band | #f5f5f5 | #0c0a09 | 36px |  | 96px |  | Background `#f5f5f5`, centered display headline in… |
| testimonial-card | #ffffff | #4e4e4e | 16px | 16px | 32px |  | Background `#ffffff`, text `#4e4e4e`, rounded… |
| audio-waveform-card | #ffffff | #0c0a09 |  | 16px | 24px |  | Background `#ffffff`, rounded `16px`, padding… |
| footer | #f5f5f5 | #4e4e4e | 15px |  | 64px 48px |  | Background `#f5f5f5`, text `#4e4e4e` |
| footer-link | transparent | #4e4e4e | 15px |  |  |  | Background transparent, text `#4e4e4e`, type… |

## 必须

- Reserve #292524 (ink pill) for primary CTAs
- Use Waldenburg Light at weight 300 for every display headline
- Use Inter at +0.15-0.18px tracking for body
- Use atmospheric gradient orbs (mint/peach/lavender/sky/rose) as decoration only
- Use the pill shape for every CTA and badge

## 禁止

- Don't introduce a saturated brand action color
- Don't bold display copy
- Don't use gradient orbs as button fills, text colors, or component backgrounds
- Don't use sharp 0px (0px) on CTAs
- Don't drop body Inter to weight 300 to match Waldenburg
- Don't extract a CTA color from a third-party widget (cookie consent, OneTrust)

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | Hero h1 64→32px; feature cards 1-up; nav hamburger; gradient orbs shrink. |
| Tablet | 640–1024px | Hero h1 48px; feature cards 2-up. |
| Desktop | 1024–1280px | Full hero h1 64px; feature cards 3-up. |
| Wide | > 1280px | Content caps at 1200px. |

- Top nav switches to hamburger below 768px.
- Feature grid: 3-up → 2-up → 1-up.
- Gradient orbs reduce diameter at every breakpoint but never disappear.

## 其他参数

- On focus, border thickens to 2px ink.
