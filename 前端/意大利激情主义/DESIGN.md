---
version: alpha
name: Ferrari-design-analysis
description: "意大利激情主义：深色界面，画布 #181818，主色 #da291c，正文色 #ffffff，标题字体 'FerrariSans', -apple-system, system-ui, sans-serif，卡片圆角 8px。"

colors:
  primary: "#da291c"
  primary-active: "#b01e0a"
  primary-hover: "#9d2211"
  ink: "#ffffff"
  body: "#969696"
  body-strong: "#ffffff"
  body-on-light: "#181818"
  muted: "#666666"
  muted-soft: "#8f8f8f"
  hairline: "#303030"
  hairline-on-light: "#d2d2d2"
  hairline-soft: "#ebebeb"
  canvas: "#181818"
  canvas-elevated: "#303030"
  canvas-light: "#ffffff"
  surface-card: "#303030"
  surface-soft-light: "#f7f7f7"
  surface-strong-light: "#ebebeb"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-light: "#181818"
  accent-yellow-hypersail: "#fff200"
  accent-yellow: "#f6e500"
  semantic-info: "#4c98b9"
  semantic-success: "#03904a"
  semantic-warning: "#f13a2c"

typography:
  display-mega:
    fontFamily: "'FerrariSans', -apple-system, system-ui, sans-serif"
    fontSize: 80px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -1.6px
  display-xl:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -1.12px
  display-lg:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.36px
  display-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 26px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0.195px
  title-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  title-sm:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.08px
  body-md:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 1.1px
    textTransform: uppercase
  button:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 1.4px
    textTransform: uppercase
  nav-link:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.65px
    textTransform: uppercase
  number-display:
    fontFamily: "'FerrariSans', sans-serif"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -1.6px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px

spacing:
  xxxs: 4px
  xxs: 8px
  xs: 16px
  sm: 24px
  md: 32px
  lg: 48px
  xl: 64px
  xxl: 96px
  super: 128px

components:
  top-nav-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  top-nav-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.nav-link}"
    height: 64px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 14px 32px
    height: 48px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
  button-outline-on-dark:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 13px 31px
    height: 48px
  button-outline-on-light:
    backgroundColor: transparent
    textColor: "{colors.body-on-light}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 13px 31px
    height: 48px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
  hero-band-cinema:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: 0
  hero-band-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.display-xl}"
    padding: 96px
  feature-card-photo:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 0
  feature-card-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 32px
  livery-band:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  preowned-listing-card:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px
  spec-cell:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.number-display}"
    padding: 24px 0
  race-position-cell:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.number-display}"
  race-calendar-row:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 16px 0
  driver-card:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  text-input-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px 16px
    height: 48px
  text-input-on-light:
    backgroundColor: "{colors.canvas-light}"
    textColor: "{colors.body-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 14px 16px
    height: 48px
  badge-pill:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.full}"
    padding: 4px 12px
  cta-band-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  newsletter-input-band:
    backgroundColor: "{colors.canvas-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 32px
  footer-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px 48px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
---

# 意大利激情主义 · Ferrari-design-analysis

**定位**：Single accent: #da291c for primary；Near-black canvas；Single sans family: FerrariSans across

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #da291c | iconic Ferrari racing red |
| primary-active | #b01e0a | Press state |
| primary-hover | #9d2211 | Documented for completeness; per the no-hover policy this is… |
| ink | #ffffff | Display, body emphasis on dark |
| body | #969696 | Default running-text on dark |
| body-strong | #ffffff | Same as ink |
| body-on-light | #181818 | Default text on light bands |
| muted | #666666 | Sub-titles, captions on dark |
| muted-soft | #8f8f8f | Disabled link text |
| hairline | #303030 | 1px divider on dark |
| hairline-on-light | #d2d2d2 | 1px divider on light bands |
| hairline-soft | #ebebeb | Lighter divider |
| canvas | #181818 | Near-black page floor |
| canvas-elevated | #303030 | Cards and panels on dark canvas |
| canvas-light | #ffffff | White editorial bands (preowned listings, pricing) |
| surface-card | #303030 | driver cards, livery photo plates |
| surface-soft-light | #f7f7f7 | Light editorial alternating band |
| surface-strong-light | #ebebeb | Light-canvas dividers, badges |
| on-primary | #ffffff | White text on Rosso Corsa |
| on-dark | #ffffff | dark 上的文字 |
| on-light | #181818 | light 上的文字 |
| accent-yellow-hypersail | #fff200 |  |
| accent-yellow | #f6e500 | Sub-brand accents reserved for the Hypersail sailing program… |
| semantic-info | #4c98b9 | Info badges, callout backgrounds |
| semantic-success | #03904a | Confirmation |
| semantic-warning | #f13a2c | Validation warnings |

## 字体

字体族：'FerrariSans', -apple-system, system-ui, sans-serif、'FerrariSans', sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-mega | 80px | 500 | 1.05 | -1.6px | Homepage hero h1 |
| display-xl | 56px | 500 | 1.1 | -1.12px | Subsidiary heroes |
| display-lg | 36px | 500 | 1.2 | -0.36px | Section heads, livery band |
| display-md | 26px | 500 | 1.5 | 0.195px | Sub-section heads |
| title-md | 18px | 700 | 1.2 | 0 | Component titles |
| title-sm | 16px | 500 | 1.4 | 0.08px | List labels |
| body-md | 14px | 400 | 1.5 | 0 | Default body |
| body-sm | 13px | 400 | 1.5 | 0 | Footer body |
| caption | 12px | 400 | 1.4 | 0 | Photo captions |
| caption-uppercase | 11px | 600 | 1.4 | 1.1px | Section labels, badges |
| button | 14px | 700 | 1.0 | 1.4px | CTA pill labels |
| nav-link | 13px | 600 | 1.4 | 0.65px | Top-nav menu items |
| number-display | 80px | 700 | 1.0 | -1.6px | Race position highlights, spec values |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 16px / 24px / 32px / 48px / 64px / 96px / 128px

- Base unit: 4px.
- Tokens: 4px · 8px · 16px · 24px · 32px · 48px · 64px · 96px · 128px.
- Section padding: 96px (96px) for major bands; 128px (128px) reserved for hero band depth.
- Max content width: ~1280px on editorial bands. Hero photography goes full-bleed.
- Editorial body: 12-column grid.
- Feature card grids: 2-up at desktop for hero splits, 3-up for benefit grids, 4-up for preowned listing tiles.
- Footer: 5-column at desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Every CTA, card, band — dominant radius |
| xs | 2px | Tight badges (rare) |
| sm | 4px | Form inputs |
| md | 6px | Compact cards (rare) |
| lg | 8px | Mobile-only collapse cards |
| xl | 12px | Modal/dialog corners (rare) |
| full | 9999px | Avatar plates, badge pills |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat (canvas) | `#181818` (#181818) | Body bands, footer |
| Card | `#303030` (#303030) | Driver cards, livery plates |
| Light band | `#ffffff` (#ffffff) | Preowned listings, pricing |
| Hairline border | 1px `#303030` or `#d2d2d2` | Card outlines, dividers |
| Soft drop | `0 4px 8px rgba(0,0,0,0.1)` | Hovered cards (single shadow tier) |
| Photographic | Full-bleed cinema imagery | Hero band, livery photographs |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| top-nav-on-dark | #181818 | #ffffff | 13px |  | 64px |  | Default top nav on dark hero pages |
| top-nav-on-light | #ffffff | #181818 | 13px |  | 64px |  | White-canvas variant for editorial light bands |
| button-primary | #da291c | #ffffff | 14px | 0px | 14px 32px |  | Background `#da291c`, text `#ffffff`, type… |
| button-primary-active | #b01e0a | #ffffff |  | 0px |  |  | Background `#b01e0a` |
| button-outline-on-dark | transparent | #ffffff | 14px | 0px | 13px 31px |  | Transparent with 1px white border |
| button-outline-on-light | transparent | #181818 | 14px | 0px | 13px 31px |  | Transparent with 1px ink border on light bands |
| button-tertiary-text | transparent | #ffffff | 14px |  |  |  | Inline text link, uppercase tracking |
| hero-band-cinema | #181818 | #ffffff | 80px |  |  |  | Full-bleed cinematic photograph |
| hero-band-light | #ffffff | #181818 | 56px |  | 96px |  | White-canvas variant for editorial bands |
| feature-card-photo | #181818 | #ffffff | 18px | 0px |  |  | Background `#181818`, text `#ffffff`, rounded… |
| feature-card-light | #ffffff | #181818 | 18px | 0px | 32px |  | Background `#ffffff`, text `#181818`… |
| livery-band | #da291c | #ffffff | 36px |  | 96px |  | A full-width Rosso Corsa accent band |
| preowned-listing-card | #ffffff | #181818 | 14px | 0px | 24px |  | Used in the preowned Ferrari listing grid |
| spec-cell | transparent | #ffffff | 80px |  | 24px 0 |  | Transparent background, value in `80px` (80px… |
| race-position-cell | transparent | #da291c | 80px |  |  |  | Same number-display geometry but text in `#da291c` Rosso… |
| race-calendar-row | transparent | #ffffff | 14px |  | 16px 0 |  | Hairline-divided row in the F1 race calendar |
| driver-card | #303030 | #ffffff | 18px | 0px | 24px |  | Background `#303030`, text `#ffffff`, rounded… |
| text-input-on-dark | #181818 | #ffffff | 14px | 4px | 14px 16px |  | Background `#181818`, text `#ffffff`, rounded… |
| text-input-on-light | #ffffff | #181818 | 14px | 4px | 14px 16px |  | White-canvas variant |
| badge-pill | #303030 | #ffffff | 11px | 9999px | 4px 12px |  | Background `#303030`, text `#ffffff`, type… |
| cta-band-dark | #181818 | #ffffff | 36px |  | 96px |  | Background `#181818`, centered display headline in… |
| newsletter-input-band | #303030 | #ffffff | 14px | 4px | 32px |  | Background `#303030`, padding 32px, rounded… |
| footer-dark | #181818 | #969696 | 13px |  | 64px 48px |  | Background `#181818`, text `#969696` |
| footer-link | transparent | #969696 | 13px |  |  |  | Background transparent, text `#969696`, type… |

## 必须

- Reserve #da291c (Rosso Corsa) for primary CTAs, the Cavallino mark, and F1 race-position…
- Set every CTA at 0px (0px sharp corners)
- Render CTA labels in uppercase with 1.4px tracking via 14px
- Pair every hero with a full-bleed cinematic photograph
- Use the explicit 8px spacing ladder (xxxs through super) rather than ad-hoc px values
- Keep display weight at 500

## 禁止

- Don't introduce a saturated brand color other than Rosso Corsa
- Don't use rounded or pill CTAs
- Don't bold display copy
- Don't use Hypersail yellow outside the Hypersail sailing program context
- Don't use pure black canvas
- Don't add drop shadow tiers
- Don't extract a CTA color from a third-party widget (cookie consent, OneTrust)

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | Hero photograph crops vertically; hero h1 80→32px; feature card grid 1-up; nav hamburger; preowned listing 1-up. |
| Tablet | 640–1024px | Hero h1 56px; feature card grid 2-up; preowned listing 2-up. |
| Desktop | 1024–1280px | Full hero h1 80px; feature card grid 3-up; preowned listing 4-up. |
| Wide | > 1280px | Editorial body content caps at 1280px; hero photography continues full-bleed. |

- Top nav switches to hamburger below 768px.
- Hero photograph reframes per breakpoint via art direction — desktop carries wide cinematic; mobile crops tighter or shifts to vertical.
- Feature card grid: 4-up → 3-up → 2-up → 1-up.
- F1 driver cards: 2-up at desktop, 1-up at mobile.

## 其他参数

- Open-source substitute: Inter at weight 500 with letter-spacing -1%, or Söhne for closer humanist proportions.
- #da291c 64%)): The Rosso Corsa gradient used inside accent bands and CTA hover states.
