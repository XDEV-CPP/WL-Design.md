---
version: alpha
name: BMW-design-analysis
description: "德式精密主义：浅色界面，画布 #ffffff，主色 #1c69d4，正文色 #262626，标题字体 'BMW Type Next Latin', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif，卡片圆角 12px。"

colors:
  primary: "#1c69d4"
  primary-active: "#0653b6"
  primary-disabled: "#d6d6d6"
  ink: "#262626"
  body: "#3c3c3c"
  body-strong: "#1a1a1a"
  muted: "#6b6b6b"
  muted-soft: "#9a9a9a"
  hairline: "#e6e6e6"
  hairline-strong: "#cccccc"
  canvas: "#ffffff"
  surface-soft: "#f7f7f7"
  surface-card: "#fafafa"
  surface-strong: "#ebebeb"
  surface-dark: "#1a2129"
  surface-dark-elevated: "#262e38"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-dark-soft: "#bbbbbb"
  m-blue-light: "#0066b1"
  m-blue-dark: "#1c69d4"
  m-red: "#e22718"
  success: "#22c55e"
  warning: "#f59e0b"
  error: "#dc2626"

typography:
  display-xl:
    fontFamily: "'BMW Type Next Latin', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: 0
  display-lg:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: 0
  display-md:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: 0
  display-sm:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0
  title-lg:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  title-md:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0
  body-md:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 16px
    fontWeight: 300
    lineHeight: 1.55
    letterSpacing: 0
  body-sm:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 14px
    fontWeight: 300
    lineHeight: 1.55
    letterSpacing: 0
  caption:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.5px
  label-uppercase:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 1.5px
    textTransform: uppercase
  button:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0.5px
  nav-link:
    fontFamily: "'BMW Type Next Latin', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.3px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 80px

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
    rounded: "{rounded.none}"
    padding: 14px 32px
    height: 48px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
  button-primary-disabled:
    backgroundColor: "{colors.primary-disabled}"
    textColor: "{colors.muted}"
    rounded: "{rounded.none}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 13px 31px
    height: 48px
  button-secondary-on-dark:
    backgroundColor: transparent
    textColor: "{colors.on-dark}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 13px 31px
  button-text-link:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.label-uppercase}"
  text-link:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
  hero-band-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    padding: 80px
  hero-photo-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 80px
  model-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  model-card-photo:
    backgroundColor: "{colors.surface-card}"
    rounded: "{rounded.none}"
  feature-photo-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.none}"
    padding: 24px
  spec-cell:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.display-sm}"
    rounded: "{rounded.none}"
    padding: 24px
  inventory-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.none}"
    padding: 16px
  filter-chip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
    padding: 8px 14px
  filter-chip-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.none}"
  configurator-option-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 16px 24px
  configurator-option-tile-selected:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: 15px 23px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 14px 16px
    height: 48px
  cookie-consent-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 24px
  category-tab:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.label-uppercase}"
    rounded: "{rounded.none}"
  category-tab-active:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.label-uppercase}"
    rounded: "{rounded.none}"
  m-stripe-divider:
    backgroundColor: transparent
    rounded: "{rounded.none}"
  cta-band-photo:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    padding: 80px
  footer:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px
---

# 德式精密主义 · BMW-design-analysis

**定位**：Light #ffffff is the base surface；BMW corporate blue acts as the single；BMW Type Next Latin: weight 700 display

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #1c69d4 | single brand action color |
| primary-active | #0653b6 |  |
| primary-disabled | #d6d6d6 | 禁用态 |
| ink | #262626 | All display and primary text |
| body | #3c3c3c | Default running text |
| body-strong | #1a1a1a | Emphasized paragraphs and lead text |
| muted | #6b6b6b | Footer links, breadcrumbs, captions |
| muted-soft | #9a9a9a | Disabled text, fine-print legal |
| hairline | #e6e6e6 | input outline, configurator card outline, table separator |
| hairline-strong | #cccccc | disabled secondary buttons, emphasized table border |
| canvas | #ffffff | default page surface |
| surface-soft | #f7f7f7 | Soft grey for the footer and sub-navigation bands |
| surface-card | #fafafa | light plate behind a model card's photo block |
| surface-strong | #ebebeb | slightly heavier grey used as a section divider |
| surface-dark | #1a2129 | Dark navy for hero bands and large dark CTAs |
| surface-dark-elevated | #262e38 | One step lighter, used for nested cards on top of the dark hero |
| on-primary | #ffffff | White text on a blue button |
| on-dark | #ffffff | White text on a dark hero band |
| on-dark-soft | #bbbbbb | slightly muted white for secondary text on dark bands |
| m-blue-light | #0066b1 |  |
| m-blue-dark | #1c69d4 |  |
| m-red | #e22718 | appears on the corporate site only on M-model pages and the "M"… |
| success | #22c55e | Confirmation messages and "available" indicators |
| warning | #f59e0b | Warning callouts |
| error | #dc2626 | Validation errors |

## 字体

字体族：'BMW Type Next Latin', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif、'BMW Type Next Latin', sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 64px | 700 | 1.05 | 0 | Hero h1 ("iX3", model name) |
| display-lg | 48px | 700 | 1.1 | 0 | Section heads |
| display-md | 32px | 700 | 1.15 | 0 | Sub-section heads |
| display-sm | 24px | 700 | 1.25 | 0 | CTA-band headlines |
| title-lg | 20px | 700 | 1.3 | 0 | Card group titles |
| title-md | 18px | 700 | 1.4 | 0 | Model card title, intro paragraphs |
| title-sm | 16px | 700 | 1.4 | 0 | Inventory card title, list label |
| body-md | 16px | 300 | 1.55 | 0 | Default body — BMW Type Next Latin Light |
| body-sm | 14px | 300 | 1.55 | 0 | Footer body, fine-print |
| caption | 12px | 400 | 1.4 | 0.5px | Photo captions, meta |
| label-uppercase | 13px | 700 | 1.3 | 1.5px | "LEARN MORE" inline links, category tabs |
| button | 14px | 700 | 1.0 | 0.5px | Standard CTA button label |
| nav-link | 14px | 400 | 1.4 | 0.3px | Top-nav menu items |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 80px

- Base unit: 8px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 32px · 48px · 80px.
- Section padding: 80px (80px) for every major editorial band.
- Card internal padding: 24px (24px) for model and feature cards.
- Max content width: ~1440px center-aligned.
- Editorial body: A single 12-column grid.
- Model card grids: 4-up or 5-up at desktop, 2-up at tablet, 1-up on mobile.
- Configurator inventory grids: 3-up filter row + 4-up vehicle cards, dense layout.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Every button, card, input, configurator chip — the dominant radius |
| xs | 2px | Very small badges, very rare |
| sm | 4px | Small inline button (rare) |
| md | 8px | Mobile-only collapse cards (rare) |
| lg | 12px | Very rare — modal/dialog corners |
| pill | 9999px | Filter chips in some contexts (rare) |
| full | 9999px | Avatar, circular icon button |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body, top nav, footer, hero bands |
| Soft hairline | 1px `#e6e6e6` border | Configurator option tile, table divider |
| Card surface | `#fafafa` background — no shadow | Model card photo plate |
| Photographic | Edge-to-edge photography | Hero band, model renders |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| top-nav | #ffffff | #262626 | 14px |  | 64px |  | A white sticky nav bar pinned to the top of the page |
| button-primary | #1c69d4 | #ffffff | 14px | 0px | 14px 32px |  | Background `#1c69d4` (BMW Blue #1c69d4), text… |
| button-primary-active | #0653b6 | #ffffff |  | 0px |  |  |  |
| button-primary-disabled | #d6d6d6 | #6b6b6b |  | 0px |  |  | 禁用态 |
| button-secondary | #ffffff | #262626 | 14px | 0px | 13px 31px |  | A white button with a hairline outline |
| button-secondary-on-dark | transparent | #ffffff | 14px | 0px | 13px 31px |  | Background transparent, text `#ffffff`, 1px… |
| button-text-link | transparent | #262626 | 13px |  |  |  | An inline UPPERCASE letter-spaced link |
| text-link | transparent | #262626 | 16px |  |  |  | An inline link inside body copy |
| hero-band-dark | #1a2129 | #ffffff | 64px |  | 80px |  | Background `#1a2129`, text `#ffffff`, vertical… |
| hero-photo-band | #ffffff | #262626 | 48px |  | 80px |  | A light-canvas model showcase band |
| model-card | #ffffff | #262626 | 18px | 0px | 24px |  | Used in 4-up or 5-up model card grids on the homepage ("BMW iX3"… |
| model-card-photo | #fafafa |  |  | 0px |  |  | Background `#fafafa` (#fafafa — soft grey), rounded… |
| feature-photo-card | #ffffff | #262626 | 18px | 0px | 24px |  | Background `#ffffff`, padding `24px` |
| spec-cell | transparent | #262626 | 24px | 0px | 24px |  | A technical spec cell (model detail page) |
| inventory-card | #ffffff | #262626 | 16px | 0px | 16px |  | One card per vehicle on the dealer inventory page |
| filter-chip | #ffffff | #262626 | 12px | 0px | 8px 14px |  |  |
| filter-chip-active | #262626 | #ffffff |  | 0px |  |  |  |
| configurator-option-tile | #ffffff | #262626 | 16px | 0px | 16px 24px |  |  |
| configurator-option-tile-selected | #ffffff | #262626 |  | 0px | 15px 23px |  | 选中态 |
| text-input | #ffffff | #262626 | 16px | 0px | 14px 16px |  | Background `#ffffff`, text `#262626`, type… |
| cookie-consent-card | #ffffff | #3c3c3c | 14px | 0px | 24px |  | Background `#ffffff`, 1px hairline, padding `24px`… |
| category-tab | transparent | #6b6b6b | 13px | 0px |  |  |  |
| category-tab-active | transparent | #262626 | 13px | 0px |  |  |  |
| m-stripe-divider | transparent |  |  | 0px |  |  | A 4px-tall horizontal tricolor stripe (`#0066b1` →… |
| cta-band-photo | #1a2129 | #ffffff | 32px |  | 80px |  | A pre-footer "Discover the New iX3"-style band |
| footer | #f7f7f7 | #3c3c3c | 14px |  | 64px |  | Background `#f7f7f7` (#f7f7f7 — not pure white — soft… |

## 必须

- Sit every page on #ffffff (pure white); reserve #1a2129 for hero bands only
- Pair primary CTAs with #1c69d4 (BMW Blue) + #ffffff white text +…
- Set display headlines in BMW Type Next Latin 700 and body in Light 300
- Use UPPERCASE letter-spaced links like "LEARN MORE" as inline CTAs
- Place the model card photo on #fafafa with the title beneath
- Hold section rhythm at 80px (80px)
- Reserve the M tricolor stripe for M-model contexts and motorsport dividers

## 禁止

- Don't add a brand color other than blue
- Don't use pill or rounded buttons
- Don't drop display weight to 500
- Don't bold body type
- Don't add drop shadows to cards
- Don't repeat the same surface mode across two consecutive bands
- Don't use the M tricolor stripe as a CTA fill
- Don't mix languages in a single page

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hamburger nav; hero h1 64→40px; model card grid 1-up; configurator filter chips 2-up; footer 4 col → 1 col |
| Tablet | 768–1024px | Top nav narrows, secondary menu hides under "More"; model card 2-up; inventory 2-up |
| Desktop | 1024–1440px | Full top-nav; 4-up or 5-up model card grid; inventory 3-up; full configurator UI |
| Wide | > 1440px | Same as desktop, content fixed at 1440px; gutters absorb the rest |

- The top nav collapses to a hamburger below 768px; the menu opens as a full-screen sheet.
- The hero band's internal layout drops to a single column.
- Model card grid 4-up/5-up → 2-up → 1-up.
- The configurator filter chip row scrolls horizontally on mobile.
- The M tricolor stripe stays at 4px height across every breakpoint.

## 其他参数

- Leave letter-spacing at 0.0em.
- Section rhythm is 80px (not M's 96px).
- | 9999px | 9999px / 50% | Avatar, circular icon button |
- Category tabs run with 12px vertical padding, giving an effective tap area > 44px.
