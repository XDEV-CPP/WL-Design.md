---
version: alpha
name: Bugatti-design-analysis
description: "奢华极简主义：深色界面，画布 #000000，主色 #ffffff，正文色 #ffffff，标题字体 Bugatti Display, sans-serif。"

colors:
  primary: "#ffffff"
  ink: "#ffffff"
  body: "#cccccc"
  body-strong: "#e6e6e6"
  muted: "#999999"
  muted-soft: "#666666"
  hairline: "#262626"
  hairline-strong: "#3a3a3a"
  canvas: "#000000"
  surface-soft: "#0d0d0d"
  surface-card: "#141414"
  surface-elevated: "#1f1f1f"
  on-primary: "#000000"
  on-dark: "#ffffff"
  on-photo: "#ffffff"
  link: "#c3d9f3"
  warning: "#d4a017"
  success: "#5fa657"

typography:
  display-xl:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 64px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 4px
  display-lg:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: 3px
  display-md:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 2px
  display-sm:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 1.5px
  wordmark:
    fontFamily: "Bugatti Display, serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 6px
  title-md:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 1px
  title-sm:
    fontFamily: "Bugatti Display, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 1.5px
  caption-uppercase:
    fontFamily: "Bugatti Monospace, ui-monospace, monospace"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 2px
  body-md:
    fontFamily: "Bugatti Text Regular, serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Bugatti Text Regular, serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: "Bugatti Monospace, ui-monospace, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 2.5px
  nav-link:
    fontFamily: "Bugatti Monospace, ui-monospace, monospace"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 2px

rounded:
  none: 0px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 40px
  xxl: 64px
  section: 120px

components:
  button-primary:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 14px 32px
    height: 44px
  button-icon:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    size: 40px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.link}"
    typography: "{typography.button}"
  top-nav:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.nav-link}"
    height: 56px
  wordmark-display:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.wordmark}"
  hero-photo-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    padding: 96px
  caption-overlay:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-uppercase}"
  career-callout-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 16px
    width: 320px
  model-photo-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    rounded: "{rounded.none}"
  newsroom-article-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  career-listing-row:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    padding: 24px 0
  text-input:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 12px 0
    height: 44px
  spec-cell:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    padding: 24px 0
  date-pill:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.caption-uppercase}"
  category-tag:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.caption-uppercase}"
  cta-band-photo:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    padding: 80px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.body-sm}"
    padding: 64px
---

# 奢华极简主义 · Bugatti-design-analysis

**定位**：Pure black canvas with white type. The；Three custom Bugatti typefaces: Display；All display headlines are UPPERCASE with

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ffffff | single brand color |
| ink | #ffffff |  |
| body | #cccccc | Default running-text color (slightly cooler than pure white) |
| body-strong | #e6e6e6 | Emphasized body / lead paragraph |
| muted | #999999 | Footer links, dates, captions, secondary metadata |
| muted-soft | #666666 | second-tier muted for very-secondary text (legal disclaimer… |
| hairline | #262626 | 1px divider tone |
| hairline-strong | #3a3a3a | heavier divider used on the underside of input fields (input… |
| canvas | #000000 | default page floor across every surface |
| surface-soft | #0d0d0d | barely-different-from-black tone used for spec table rows and… |
| surface-card | #141414 | Cards (career callout, newsroom article container, occasional… |
| surface-elevated | #1f1f1f | One step further from black, used for nested cards on rare… |
| on-primary | #000000 | primary 上的文字 |
| on-dark | #ffffff | All headline and primary text on dark canvas |
| on-photo | #ffffff | photo 上的文字 |
| link | #c3d9f3 | desaturated ice-blue used on inline anchor links and rarely on… |
| warning | #d4a017 | Reserved for technical-warning callouts (specifications, recall… |
| success | #5fa657 | Order confirmation states (rare on marketing pages) |

## 字体

字体族：Bugatti Display, sans-serif、Bugatti Display, serif、Bugatti Monospace, ui-monospace, monospace、Bugatti Text Regular, serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 64px | 400 | 1.1 | 4px | Hero h1 ("THE BUGATTI F.K.P. HOMMAGE", "TOURBILLON") — Bugatti Display, uppercase, wide-tracked |
| display-lg | 48px | 400 | 1.15 | 3px | Section heads — Bugatti Display, uppercase |
| display-md | 32px | 400 | 1.2 | 2px | Sub-section heads, model names — Bugatti Display |
| display-sm | 24px | 400 | 1.3 | 1.5px | Card titles — Bugatti Display |
| wordmark | 14px | 400 | 1 | 6px | The "BUGATTI" brand wordmark in the top nav — Bugatti Display, the widest tracking in the system |
| title-md | 20px | 400 | 1.3 | 1px | Career listing titles, intro paragraphs — Bugatti Display |
| title-sm | 16px | 400 | 1.3 | 1.5px | Mid-tier headlines, callout cards |
| caption-uppercase | 11px | 400 | 1.4 | 2px | Photo captions, metadata, "EXPLORE OUR OPPORTUNITIES" — Bugatti Monospace, uppercase |
| body-md | 16px | 400 | 1.5 | 0 | Default body — Bugatti Text Regular (a serif face), sentence case, no tracking |
| body-sm | 14px | 400 | 1.5 | 0 | Footer body, fine-print legal — Bugatti Text Regular |
| button | 14px | 400 | 1 | 2.5px | All button labels — Bugatti Monospace, uppercase, 2.5px tracking |
| nav-link | 12px | 400 | 1.4 | 2px | Top-nav menu items ("MENU", "STORE") — Bugatti Monospace |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 40px / 64px / 120px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 40px · 64px · 120px.
- Section padding: 120px (120px)
- Card internal padding: 24px (24px) for newsroom and content cards; 16px (16px) for the career callout card; 64px (64px) inside hero photo bands.
- Gutters: 40px (40px) between cards in 2-up grids
- Max content width: ~1280px centered. Hero photo bands bleed full-width with no max.
- Editorial body: Single 12-column grid; photo bands are full-bleed.
- Newsroom layout: 2-up article grid at desktop, 1-up at tablet+mobile.
- Career listings: Single column with 80px row spacing.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | All cards, photo containers, inputs, spec cells — the dominant radius |
| pill | 9999px | All buttons (the only rounded element in the system) |
| full | 9999px | Circular icon buttons, avatar surfaces |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body, top nav, footer, photo bands |
| Soft hairline | 1px `#262626` border | Section dividers, table rows |
| Card surface | `#141414` background — no shadow | Career callout, newsroom article container |
| Photographic depth | Full-bleed photography with edge-to-edge crop | Hero bands, model showcases — depth via subject + lens, not chrome |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | transparent | #ffffff | 14px | 9999px | 14px 32px |  | Background **transparent**, text `#ffffff` (white), 1px… |
| button-icon | transparent | #ffffff |  | 9999px |  |  | Circular icon buttons (carousel arrows, share, language switcher) |
| text-link | transparent | #c3d9f3 | 14px |  |  |  | Inline body links in `#c3d9f3` (#c3d9f3, the only… |
| top-nav | transparent | #ffffff | 12px |  | 56px |  | A 56px-tall transparent nav bar overlaid on the hero photo at the top… |
| wordmark-display | transparent | #ffffff | 14px |  |  |  | Bugatti Display at 14px, weight 400, 6px letter-spacing |
| hero-photo-band | #000000 | #ffffff | 64px |  | 96px |  | Full-width black band with full-bleed automotive photography |
| caption-overlay | transparent | #ffffff | 11px |  |  |  | Photo-overlay caption (e.g., "HONORING THE OEYRON AND ITS VISIONARY… |
| career-callout-card | #141414 | #ffffff | 14px | 0px | 16px |  | A small right-aligned card that floats over the hero photo on the… |
| model-photo-card | #000000 | #ffffff | 32px | 0px |  |  | Used in model showcases (Tourbillon page, model lineup grid) |
| newsroom-article-card | #000000 | #ffffff | 20px | 0px | 24px |  | Used on the newsroom page (newsroom.bugatti.com) |
| career-listing-row | transparent | #ffffff | 20px |  | 24px 0 |  | Each row of the careers page job listing |
| text-input | transparent | #ffffff | 16px | 0px | 12px 0 |  | Standard text input on dark canvas |
| spec-cell | transparent | #ffffff | 20px |  | 24px 0 |  | Vehicle technical-spec display on model-detail pages (Tourbillon… |
| date-pill | transparent | #999999 | 11px |  |  |  |  |
| category-tag | transparent | #999999 | 11px |  |  |  |  |
| cta-band-photo | #000000 | #ffffff | 32px |  | 80px |  | A pre-footer "Discover Bugatti" band with full-bleed photography of a… |
| footer | #000000 | #999999 | 14px |  | 64px |  | Black footer that closes every page |

## 必须

- Anchor every page with full-bleed automotive photography
- Keep all display headlines in UPPERCASE Bugatti Display with 2-4px letter-spacing
- Use Bugatti Display for headlines, Bugatti Text Regular (serif!) for body, Bugatti Monospace for…
- Keep button-primary transparent with a 1px white outline
- Use weight 400 everywhere
- Use 120px (120px) between major editorial bands
- Reserve #c3d9f3 for inline anchor links only

## 禁止

- Don't introduce any accent color outside #c3d9f3
- Don't bold any type
- Don't fill primary buttons
- Don't compress whitespace between sections
- Don't use rounded corners outside buttons
- Don't tighten letter-spacing on display headlines
- Don't use Bugatti Display in a button (use Bugatti Monospace) or Bugatti Monospace in a paragraph…

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hamburger nav; hero h1 64→32px; career callout card hides; photo bands stay full-bleed; footer 4 cols → 1 |
| Tablet | 768–1024px | Top nav stays minimal (MENU + wordmark + STORE); 2-up newsroom grid; career rows full-width |
| Desktop | 1024–1440px | Full minimal top-nav; 2-up newsroom grid; spec tables 4-up |
| Wide | > 1440px | Same as desktop with more breathing room; max content 1280px |

- Top nav stays minimal at all breakpoints (MENU label + wordmark + STORE label). On mobile the labels hide behind a hamburger but the wordmark stays centered.
- Hero photography stays full-bleed at every breakpoint. Photo crops adjust — wider crops at desktop, vertical crops on mobile.
- The career callout card on the homepage hides at < 768px (it's a desktop-only floating element).
- 2-up newsroom grid collapses to 1-up at < 768px.
- Spec cells reflow from 4-up to 2-up to 1-up; values stay at the same display size regardless of column count.

## 其他参数

- Bugatti Display → Saira Condensed (variable, weight 400) at +0.05em letter-spacing
- | 9999px | 9999px / 50% | Circular icon buttons, avatar surfaces |
- Vertical padding 96px-200px depending on photo height.
