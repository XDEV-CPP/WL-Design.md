---
version: alpha
name: Framer-design-analysis
description: "创意表现主义：深色界面，画布 #090909，主色 #ffffff，正文色 #ffffff，标题字体 GT Walsheim Framer Medium，卡片圆角 15px。"

colors:
  primary: "#ffffff"
  on-primary: "#000000"
  accent-blue: "#0099ff"
  ink: "#ffffff"
  ink-muted: "#999999"
  canvas: "#090909"
  surface-1: "#141414"
  surface-2: "#1c1c1c"
  hairline: "#262626"
  hairline-soft: "#1a1a1a"
  inverse-canvas: "#ffffff"
  inverse-ink: "#000000"
  gradient-magenta: "#d44df0"
  gradient-violet: "#6a4cf5"
  gradient-orange: "#ff7a3d"
  gradient-coral: "#ff5577"
  semantic-success: "#22c55e"

typography:
  display-xxl:
    fontFamily: GT Walsheim Framer Medium
    fontSize: 110px
    fontWeight: 500
    lineHeight: 0.85
    letterSpacing: -5.5px
  display-xl:
    fontFamily: GT Walsheim Medium
    fontSize: 85px
    fontWeight: 500
    lineHeight: 0.95
    letterSpacing: -4.25px
    fontFeature: ss02
  display-lg:
    fontFamily: GT Walsheim Medium
    fontSize: 62px
    fontWeight: 500
    lineHeight: 1.00
    letterSpacing: -3.1px
    fontFeature: ss02
  display-md:
    fontFamily: GT Walsheim Medium
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.13
    letterSpacing: -1.0px
  headline:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.20
    letterSpacing: -0.8px
    fontFeature: cv05
  subhead:
    fontFamily: Inter Variable
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.30
    letterSpacing: -0.01px
    fontFeature: cv11
  body-lg:
    fontFamily: Inter Variable
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.30
    letterSpacing: -0.18px
    fontFeature: cv11
  body:
    fontFamily: Inter Variable
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.30
    letterSpacing: -0.15px
    fontFeature: cv11
  body-sm:
    fontFamily: Inter Variable
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.40
    letterSpacing: -0.14px
    fontFeature: cv11
  caption:
    fontFamily: Inter Variable
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: -0.13px
    fontFeature: cv11
  micro:
    fontFamily: Inter Variable
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.20
    letterSpacing: -0.12px
    fontFeature: cv11
  button:
    fontFamily: Inter Variable
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: -0.14px
    fontFeature: cv11

rounded:
  xs: 4px
  sm: 6px
  md: 10px
  lg: 15px
  xl: 20px
  xxl: 30px
  pill: 100px
  full: 9999px

spacing:
  hair: 1px
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 15px
  lg: 20px
  xl: 30px
  xxl: 40px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 10px 15px
  button-primary-pressed:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
  button-secondary:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 10px 15px
  button-translucent:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.xxl}"
    padding: 8px 14px
  button-icon-circular:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    size: 40px
  pricing-tab-default:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 8px 14px
  pricing-tab-selected:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 8px 14px
  text-input:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 10px 14px
  text-input-focused:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 10px 14px
  pricing-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xl}"
    padding: 24px
  pricing-card-featured:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xl}"
    padding: 24px
  template-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 12px
  gradient-spotlight-card:
    backgroundColor: "{colors.gradient-violet}"
    textColor: "{colors.ink}"
    typography: "{typography.subhead}"
    rounded: "{rounded.xl}"
    padding: 32px
  gradient-spotlight-card-magenta:
    backgroundColor: "{colors.gradient-magenta}"
    textColor: "{colors.ink}"
    typography: "{typography.subhead}"
    rounded: "{rounded.xl}"
    padding: 32px
  gradient-spotlight-card-orange:
    backgroundColor: "{colors.gradient-orange}"
    textColor: "{colors.ink}"
    typography: "{typography.subhead}"
    rounded: "{rounded.xl}"
    padding: 32px
  product-mockup-tile:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xl}"
    padding: 16px
  feature-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
  comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    height: 56px
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 24px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 64px 32px
---

# 创意表现主义 · Framer-design-analysis

**定位**：Black-canvas marketing system:；Massive negative letter-spacing on display；White pill is the only primary CTA shape

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #ffffff | brand primary surface |
| on-primary | #000000 | primary 上的文字 |
| accent-blue | #0099ff | single chromatic accent |
| ink | #ffffff | All headline and emphasized body type |
| ink-muted | #999999 | gray () used for meta info, footer columns, comparison-row… |
| canvas | #090909 | Default page background |
| surface-1 | #141414 | pricing cards, secondary buttons, mockup tiles |
| surface-2 | #1c1c1c | featured pricing card, hero pill backdrop, selected pricing tab |
| hairline | #262626 | 1px borders on input groups, comparison-table dividers |
| hairline-soft | #1a1a1a | between FAQ rows and footer column rules |
| inverse-canvas | #ffffff | used as the surface of light-on-dark pill CTAs and a small set… |
| inverse-ink | #000000 | 反色区域 |
| gradient-magenta | #d44df0 | Spotlight card variant |
| gradient-violet | #6a4cf5 | Spotlight card variant |
| gradient-orange | #ff7a3d | Spotlight card variant |
| gradient-coral | #ff5577 | Spotlight card variant |
| semantic-success | #22c55e | Pricing comparison-table checkmarks |

## 字体

字体族：GT Walsheim Framer Medium、GT Walsheim Medium、Inter、Inter Variable

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 110px | 500 | 0.85 | -5.5px | Largest hero headline (home, AI page) |
| display-xl | 85px | 500 | 0.95 | -4.25px | Section opener headlines |
| display-lg | 62px | 500 | 1.0 | -3.1px | Sub-section openers |
| display-md | 32px | 500 | 1.13 | -1.0px | Card titles, smaller display |
| headline | 22px | 700 | 1.2 | -0.8px | Pricing tier headlines, FAQ category titles |
| subhead | 24px | 400 | 1.3 | -0.01px | Lead body next to display headlines |
| body-lg | 18px | 400 | 1.3 | -0.18px | Hero subhead, lead paragraphs |
| body | 15px | 400 | 1.3 | -0.15px | Default body, card descriptions |
| body-sm | 14px | 500 | 1.4 | -0.14px | Pricing comparison rows, dense data |
| caption | 13px | 500 | 1.2 | -0.13px | Eyebrows, footer columns, meta |
| micro | 12px | 400 | 1.2 | -0.12px | Disclaimer, footnote |
| button | 14px | 500 | 1.0 | -0.14px | Pill buttons |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1px / 4px / 8px / 12px / 15px / 20px / 30px / 40px / 96px

- Base unit: 5px (Framer uses non-standard 5/10/15/20/30 increments rather than the more common 4/8/16/24).
- Card interior padding: 20px on pricing cards; 30px on gradient spotlight cards.
- Pill button padding: 10px vertical · 15px horizontal
- Section padding (vertical): roughly 96px on home; tighter (~64px) on pricing comparison.
- Max content width sits around the 1199px breakpoint, with side gutters that scale toward 30px on desktop.
- Card grids on the home gallery use 2-up at desktop, collapsing to 1-up below 810px.
- Pricing tier grid is 4-up across the documented breakpoints; comparison table beneath it uses fixed-width left column with horizontally scrolling tier columns at narrow widths.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Small chip / utility radius |
| sm | 6px | Inline tag, badge |
| md | 10px | Form input, list item |
| lg | 15px | Template card thumbnails |
| xl | 20px | Pricing cards, mockup tiles |
| xxl | 30px | Gradient spotlight cards, oversized panels |
| pill | 100px | All primary text CTAs |
| full | 9999px | Circular icon buttons, avatar circles |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow, no border | Default for canvas-mounted display type, FAQ rows, footer |
| 1 (charcoal) | `#141414` lift on canvas | Pricing cards, mockup tiles, secondary buttons |
| 2 (light-edge) | `rgba(255,255,255,0.10)` 0.5px top edge + `rgba(0,0,0,0.25)` 0px 10px 30px drop | Floating product cards, modal cards |
| 3 (selected) | `rgba(0,153,255,0.15)` 0px 1px ring | Focused inputs, selected option |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ffffff | #000000 | 14px | 100px | 10px 15px |  | The primary CTA across home, pricing, AI, and gallery pages |
| button-primary-pressed | #ffffff | #000000 | 14px | 100px |  |  | 按下态 |
| button-secondary | #141414 | #ffffff | 14px | 100px | 10px 15px |  | Used for secondary navigation actions ("Sign in", "Talk to sales")… |
| button-translucent | #1c1c1c | #ffffff | 14px | 30px | 8px 14px |  | Translucent / lifted secondary used on top of busy backgrounds… |
| button-icon-circular | #141414 | #ffffff | 14px | 9999px |  |  | 40px circle for inline icon actions (carousel arrows, social links) |
| pricing-tab-default | #090909 | #999999 | 14px | 100px | 8px 14px |  | 默认态 |
| pricing-tab-selected | #1c1c1c | #ffffff | 14px | 100px | 8px 14px |  | 选中态 |
| text-input | #141414 | #ffffff | 15px | 10px | 10px 14px |  | 输入框 |
| text-input-focused | #141414 | #ffffff | 15px | 10px | 10px 14px |  | 聚焦态 |
| pricing-card | #141414 | #ffffff | 15px | 20px | 24px |  | Each tier on `/pricing` |
| pricing-card-featured | #1c1c1c | #ffffff | 15px | 20px | 24px |  | The Pro tier (visually emphasized) |
| template-card | #141414 | #ffffff | 14px | 15px | 12px |  | Thumbnail tile in the home "Built with Framer" gallery and… |
| gradient-spotlight-card | #6a4cf5 | #ffffff | 24px | 20px | 32px |  | violet ground (most common) |
| gradient-spotlight-card-magenta | #d44df0 | #ffffff | 24px | 20px | 32px |  | magenta-pink ground |
| gradient-spotlight-card-orange | #ff7a3d | #ffffff | 24px | 20px | 32px |  | sunset-orange wash |
| product-mockup-tile | #141414 | #ffffff | 14px | 20px | 16px |  | Larger tile that frames a live product UI mock (Framer canvas… |
| feature-row | #090909 | #ffffff | 15px | 4px |  |  |  |
| comparison-row | #090909 | #999999 | 14px | 4px |  |  |  |
| top-nav | #090909 | #ffffff | 14px | 4px | 56px |  | Sticky bar on `#090909` with the Framer wordmark left… |
| faq-row | #090909 | #ffffff | 15px | 10px | 24px |  | Each accordion line in the pricing-page FAQ |
| footer | #090909 | #999999 | 13px | 4px | 64px 32px |  | Dense link grid on `#090909` with the Framer wordmark left… |

## 必须

- Reserve #ffffff (white) and #090909 (near-black) as the system's two anchor…
- Push display-size letter-spacing aggressively negative
- Use #0099ff only for hyperlinks, focus rings, and selected indicators
- Drop one or two gradient-spotlight-card variants into a card grid; they are the brand's atmosphere…
- Compose every CTA as a pill (100px); secondary actions live as charcoal pills, never as…
- Keep body type Inter Variable with character variants cv01, cv05, cv09, cv11, ss03, ss07 enabled
- Use surface lift (canvas → surface-1 → surface-2) to mark hierarchy on dark, not opacity changes on…

## 禁止

- Don't ship a light-mode marketing page
- Don't introduce mid-tone gray text outside #999999
- Don't use #0099ff as a brand fill (e.g., a blue CTA pill)
- Don't square off CTAs
- Don't reduce the negative letter-spacing on display sizes "for accessibility"
- Don't apply gradient backgrounds to whole sections
- Don't combine more than one chromatic accent

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop | 1199px | Default desktop layout |
| Tablet | 810px | Card grids collapse 4-up → 2-up; nav becomes hamburger |
| Mobile-Lg | 809px | Pricing comparison table becomes per-tier accordion |
| Mobile-XS | 98px | Smallest documented breakpoint — single-column everything |

- Nav: horizontal nav with a centered link group + right-anchored pill pair collapses to a hamburger overlay below 810px. The button-primary stays visible on the bar.
- Card grids: the gallery and template-card grids go 2-up on desktop → 1-up on mobile. Gradient spotlight cards retain 30px corners at every viewport — they don't bleed.
- Pricing comparison table: collapses into per-tier accordions below 810px to avoid horizontal scroll.
- Display type: 110px scales down toward 62px on tablet and 32px on mobile, preserving the percentage-negative letter-spacing.

## 其他参数

- Display-xxl pulls -5.5px (5% of size)
- a thick near-black 2px outline (used as the active-element marker on sub-nav),
- button-secondary) maintain a minimum 44px tap height across all viewports — combine 14px
