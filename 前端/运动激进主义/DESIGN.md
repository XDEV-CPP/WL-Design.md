---
version: alpha
name: BMW-M-design-analysis
description: "运动激进主义：深色界面，画布 #000000，主色 #ffffff，正文色 #ffffff，标题字体 BMWTypeNextLatin, sans-serif，卡片圆角 6px。"

colors:
  primary: "#ffffff"
  ink: "#ffffff"
  body: "#bbbbbb"
  body-strong: "#e6e6e6"
  muted: "#7e7e7e"
  hairline: "#3c3c3c"
  hairline-strong: "#262626"
  canvas: "#000000"
  surface-card: "#1a1a1a"
  surface-elevated: "#262626"
  surface-soft: "#0d0d0d"
  on-primary: "#000000"
  on-dark: "#ffffff"
  m-blue-light: "#0066b1"
  m-blue-dark: "#1c69d4"
  m-red: "#e22718"
  bmw-blue: "#1c69d4"
  electric-blue: "#0653b6"
  carbon-gray: "#2b2b2b"
  warning: "#f4b400"
  success: "#0fa336"

typography:
  display-xl:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0
  display-lg:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: 0
  display-md:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: 0
  display-sm:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: 0
  title-lg:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  title-md:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label-uppercase:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 1.5px
  body-md:
    fontFamily: "BMWTypeNextLatin Light, BMWTypeNextLatin, sans-serif"
    fontSize: 16px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "BMWTypeNextLatin Light, sans-serif"
    fontSize: 14px
    fontWeight: 300
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.5px
  button:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 1.5px
  nav-link:
    fontFamily: "BMWTypeNextLatin, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.5px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 40px
  xxl: 64px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 16px 32px
    height: 48px
  button-primary-outline:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 16px 32px
    height: 48px
  button-on-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 16px 32px
  button-icon:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    size: 48px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.label-uppercase}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: 64px
  hero-photo-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    padding: 96px
  m-stripe-divider:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    height: 4px
  feature-photo-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  model-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.none}"
    padding: 24px
  magazine-article-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  spec-cell:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 24px
  cookie-consent-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 24px
  category-tab:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.label-uppercase}"
    padding: 12px 0
  category-tab-active:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.label-uppercase}"
    padding: 12px 0
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 12px 16px
    height: 48px
  chatbot-launcher:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  cta-band-photo:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    padding: 80px
  motorsport-photo-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
  carousel-arrow:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    size: 48px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px
---

# 运动激进主义 · BMW-M-design-analysis

**定位**：Near-pure black canvas with white type. The；Display headlines in UPPERCASE BMW Type；M tricolor used as 4px brand-stripe

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ffffff | system's primary type and CTA color |
| ink | #ffffff |  |
| body | #bbbbbb | Default running-text color (slightly cooler than pure white) |
| body-strong | #e6e6e6 | Emphasized body / lead paragraph |
| muted | #7e7e7e | Footer links, breadcrumbs, captions |
| hairline | #3c3c3c | 1px divider tone on dark surfaces |
| hairline-strong | #262626 | Same hex as #262626 |
| canvas | #000000 | default page floor across every marketing surface |
| surface-card | #1a1a1a | Cards, secondary buttons, icon-button backgrounds |
| surface-elevated | #262626 | One step lighter, used for nested cards inside dark bands |
| surface-soft | #0d0d0d | barely-different-from-black used for spec table cells and… |
| on-primary | #000000 | primary 上的文字 |
| on-dark | #ffffff | All headline and primary text on dark canvas |
| m-blue-light | #0066b1 | first stop in the M tricolor stripe |
| m-blue-dark | #1c69d4 | middle stop |
| m-red | #e22718 | third stop |
| bmw-blue | #1c69d4 |  |
| electric-blue | #0653b6 | separate electric-vehicle accent used on M xDrive electric… |
| carbon-gray | #2b2b2b | Carbon-fiber-inspired surface tone used on technical-spec cards |
| warning | #f4b400 | Used very sparingly on technical-warning callouts |
| success | #0fa336 | Order-confirmation states (rare on marketing surfaces) |

## 字体

字体族：BMWTypeNextLatin, sans-serif、BMWTypeNextLatin Light, BMWTypeNextLatin, sans-serif、BMWTypeNextLatin Light, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 80px | 700 | 1 | 0 | Hero h1 ("THE ULTIMATE", "MORE BMW M.") |
| display-lg | 56px | 700 | 1.05 | 0 | Section heads ("MORE FROM BMW M MAGAZINE.") |
| display-md | 40px | 700 | 1.1 | 0 | Sub-section heads, model names |
| display-sm | 32px | 700 | 1.15 | 0 | CTA-band heads, category page titles |
| title-lg | 24px | 700 | 1.3 | 0 | Card titles in 3-up grids |
| title-md | 20px | 400 | 1.4 | 0 | Card sub-titles, lead paragraphs |
| title-sm | 18px | 400 | 1.4 | 0 | Spec callouts, intro paragraphs |
| label-uppercase | 14px | 700 | 1.3 | 1.5px | Category tabs, "VIEW MORE" inline labels |
| body-md | 16px | 300 | 1.5 | 0 | Default body — BMW Type Next Latin Light |
| body-sm | 14px | 300 | 1.5 | 0 | Footer body, cookie consent, fine print |
| caption | 12px | 400 | 1.4 | 0.5px | Photo captions, image-credit lines |
| button | 14px | 700 | 1 | 1.5px | All button labels — uppercase, letterspaced |
| nav-link | 14px | 400 | 1.4 | 0.5px | Top-nav menu items |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 40px / 64px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 40px · 64px · 96px.
- Section padding (vertical): 96px (96px) between major editorial bands.
- Hero photo bands: 64px (64px) internal vertical padding around the hero h1 + sub-headline pair.
- Card internal padding: 24px (24px) for content and model cards; 40px (40px) for spec-cell tables.
- Gutters: 24px (24px) between cards in 3-up grids; 16px (16px) inside footer columns.
- Max content width: ~1440px centered on marketing pages
- Editorial body: Single 12-column grid; photo bands bleed full-bleed (no max-width).
- Card grids: 3-up at desktop, 2-up at tablet, 1-up at mobile.
- Footer: 4-column link list at desktop, 2-up at tablet, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | All buttons, cards, photo containers, spec cells, inputs — the dominant radius |
| xs | 2px | Almost no use — reserved for legal CTAs |
| sm | 4px | Small toggle pills on configurator surfaces |
| md | 6px | Rare — small dropdown menu items |
| full | 9999px | Circular icon buttons, carousel arrows, chatbot launcher |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body sections, top nav, footer, photo bands |
| Soft hairline | 1px `#3c3c3c` border | Section dividers, card outlines, table rows |
| Card surface | `#1a1a1a` background over canvas — no shadow | Feature photo cards, magazine cards, chatbot launcher |
| Photographic depth | Full-bleed photography with edge-to-edge crop | Hero bands, motorsport features — depth via subject matter, not chrome |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 | #ffffff | 14px | 0px | 16px 32px |  | Background `#000000` (or transparent over photography), text… |
| button-primary-outline | transparent | #ffffff | 14px | 0px | 16px 32px |  | Same shape as primary but with transparent background and white… |
| button-on-light | #000000 | #ffffff | 14px | 0px | 16px 32px |  | Used on rare light-surface contexts (configurator, account dialogs) |
| button-icon | #1a1a1a | #ffffff |  | 9999px |  |  | Circular icon buttons (carousel controls, share, favorite) |
| text-link | transparent | #ffffff | 14px |  |  |  | Inline uppercase letterspaced links ("VIEW ALL MODELS", "READ MORE") |
| top-nav | #000000 | #ffffff | 14px |  | 64px |  | Black nav bar pinned to the top of every page |
| hero-photo-band | #000000 | #ffffff | 80px |  | 96px |  | Full-width black band with full-bleed automotive photography filling… |
| m-stripe-divider | transparent | #ffffff |  |  | 4px |  | The 4px horizontal stripe carrying the M tricolor… |
| feature-photo-card | #1a1a1a | #ffffff | 20px | 0px | 24px |  | Used in 3-up grids for "MORE FROM BMW M MAGAZINE" and similar… |
| model-card | #000000 | #ffffff | 24px | 0px | 24px |  | Used in the "MORE NEW M MODELS" 3-up grid |
| magazine-article-card | #000000 | #ffffff | 20px | 0px | 24px |  | A more text-forward card variant used on the magazine overview page |
| spec-cell | #0d0d0d | #ffffff | 16px | 0px | 24px |  | Technical specification cells used on model-detail pages (engine… |
| cookie-consent-card | #000000 | #ffffff | 14px | 0px | 24px |  | A right-side cookie-banner card visible on the homepage |
| category-tab | transparent | #bbbbbb | 14px |  | 12px 0 |  |  |
| category-tab-active | transparent | #ffffff | 14px |  | 12px 0 |  |  |
| text-input | #1a1a1a | #ffffff | 16px | 0px | 12px 16px |  | Standard text input on dark surfaces |
| chatbot-launcher | #1a1a1a | #ffffff | 20px | 0px | 24px |  | A right-side card-style entry point ("BMW M CHATBOT") on the homepage |
| cta-band-photo | #000000 | #ffffff | 40px |  | 80px |  | A pre-footer "Drive an M" CTA band carrying full-bleed photography of… |
| motorsport-photo-card | #000000 | #ffffff | 20px | 0px |  |  | Edge-to-edge photo cards used in the racing-team / motorsport sections |
| carousel-arrow | #1a1a1a | #ffffff |  | 9999px |  |  | Specific 48 × 48 circular arrow used in photo carousels |
| footer | #000000 | #bbbbbb | 14px |  | 64px |  | Black footer that closes every page |

## 必须

- Anchor every page with full-bleed automotive photography
- Use UPPERCASE display headlines in 80px or 56px
- Pair heavy display (700) with light body (300)
- Reserve the M tricolor stripe for brand-identity moments
- Use 0px (0px) by default
- Letter-space all-caps labels at 1.5px
- Use 96px (96px) between major editorial bands for grid-aligned vertical rhythm

## 禁止

- Don't introduce a brand color outside the M tricolor (#0066b1 / #1c69d4…
- Don't bold body type
- Don't use rounded buttons
- Don't put gradient backdrops behind hero type
- Don't repeat the same surface mode in two consecutive bands
- Don't use the M stripe as a button fill
- Don't bold uppercase tracking under 1.5px on button labels

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hamburger nav; hero h1 scales 80→48px; demo grid 1-up; photo cards stack full-width; footer 4 cols → 1 |
| Tablet | 768–1024px | Top nav stays horizontal but tightens; 2-up card grids; spec tables 2-up |
| Desktop | 1024–1440px | Full top-nav; 3-up card grids; spec tables 4-up |
| Wide | > 1440px | Same as desktop with more breathing room; max content 1440px |

- Top nav collapses to a hamburger sheet at < 768px; the menu opens as a full-screen black overlay with the M tricolor stripe at the top.
- Photography stays full-bleed at every breakpoint — never collapses to a margin'd container.
- Card grids reduce columns rather than scaling cards down; photography retains its native aspect ratio.
- Spec tables collapse from 4-up to 2-up to 1-up; spec values stay at 32px regardless of column count.
- The M-stripe divider stays at 4px height across all breakpoints.

## 其他参数

- | 9999px | 9999px / 50% | Circular icon buttons, carousel arrows, chatbot launcher |
- effective tap area meets 44px with surrounding spacing.
