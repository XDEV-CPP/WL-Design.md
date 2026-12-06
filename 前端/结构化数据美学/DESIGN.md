---
version: alpha
name: Airtable-design-analysis
description: "结构化数据美学：浅色界面，画布 #ffffff，主色 #181d26，正文色 #181d26，标题字体 Haas Groot Disp, Haas, sans-serif，卡片圆角 12px。"

colors:
  primary: "#181d26"
  primary-active: "#0d1218"
  ink: "#181d26"
  body: "#333840"
  muted: "#41454d"
  hairline: "#dddddd"
  border-strong: "#9297a0"
  canvas: "#ffffff"
  surface-soft: "#f8fafc"
  surface-strong: "#e0e2e6"
  surface-dark: "#181d26"
  surface-dark-elevated: "#1d1f25"
  signature-coral: "#aa2d00"
  signature-forest: "#0a2e0e"
  signature-cream: "#f5e9d4"
  signature-peach: "#fcab79"
  signature-mint: "#a8d8c4"
  signature-yellow: "#f4d35e"
  signature-mustard: "#d9a441"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  link: "#1b61c9"
  link-active: "#1a3866"
  info: "#254fad"
  info-border: "#458fff"
  success: "#006400"
  success-border: "#39bf45"
  pricing-ink: "#1d1f25"

typography:
  display-xl:
    fontFamily: "Haas Groot Disp, Haas, sans-serif"
    fontSize: 48px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: 0
  display-lg:
    fontFamily: "Haas Groot Disp, Haas, sans-serif"
    fontSize: 40px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0
  display-md:
    fontFamily: "Haas Groot Disp, Haas, sans-serif"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0
  title-lg:
    fontFamily: "Haas, sans-serif"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0.12px
  title-md:
    fontFamily: "Haas Groot Disp, Haas, sans-serif"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  title-sm:
    fontFamily: "Haas, sans-serif"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  label-md:
    fontFamily: "Haas, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  button:
    fontFamily: "Haas, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  body-md:
    fontFamily: "Haas, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0
  caption:
    fontFamily: "Haas, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0.16px
  legal:
    fontFamily: "Haas, sans-serif"
    fontSize: 13.12px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0
  pricing-display:
    fontFamily: "Inter Display, system-ui, sans-serif"
    fontSize: 44.8px
    fontWeight: 475
    lineHeight: 1.1
    letterSpacing: 0
  pricing-section:
    fontFamily: "Inter Display, system-ui, sans-serif"
    fontSize: 28px
    fontWeight: 475
    lineHeight: 1.2
    letterSpacing: 0
  pricing-card-title:
    fontFamily: "Inter Display, system-ui, sans-serif"
    fontSize: 20px
    fontWeight: 475
    lineHeight: 1.3
    letterSpacing: 0

rounded:
  xs: 2px
  sm: 6px
  md: 10px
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
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.lg}"
    padding: 16px 24px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.lg}"
    padding: 16px 24px
  button-secondary-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.lg}"
    padding: 16px 24px
  button-legal:
    backgroundColor: "{colors.link}"
    textColor: "{colors.on-primary}"
    typography: "{typography.legal}"
    rounded: "{rounded.xs}"
    padding: 12px 10px
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 40px
  button-pricing-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.pricing-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  text-link:
    backgroundColor: transparent
    textColor: "{colors.link}"
    typography: "{typography.body-md}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    height: 64px
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  signature-coral-card:
    backgroundColor: "{colors.signature-coral}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.lg}"
    padding: 48px
  signature-forest-card:
    backgroundColor: "{colors.signature-forest}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-md}"
    rounded: "{rounded.lg}"
    padding: 48px
  hero-card-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-md}"
    rounded: "{rounded.lg}"
    padding: 48px
  feature-card-tabbed:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  cream-callout-card:
    backgroundColor: "{colors.signature-cream}"
    textColor: "{colors.ink}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.md}"
    padding: 24px
  demo-grid-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 16px
  logo-strip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    typography: "{typography.body-md}"
    padding: 32px
  article-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.md}"
    padding: 16px
  topic-filter-rail:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    width: 240px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px 16px
    height: 44px
  text-input-focus:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
  pricing-tier-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.pricing-ink}"
    typography: "{typography.pricing-card-title}"
    rounded: "{rounded.md}"
    padding: 32px
  pricing-tier-card-featured:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.pricing-ink}"
    typography: "{typography.pricing-card-title}"
    rounded: "{rounded.md}"
    padding: 32px
  pricing-comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    padding: 12px
  cta-band-light:
    backgroundColor: "{colors.surface-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    rounded: "{rounded.lg}"
    padding: 48px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    padding: 64px
---

# 结构化数据美学 · Airtable-design-analysis

**定位**：Primary CTA is #181d26 with white；Secondary CTA is a #ffffff button；Hero is white canvas. There is no

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #181d26 | dominant brand color |
| primary-active | #0d1218 | press state on primary buttons |
| ink | #181d26 | h1/h2 display type and primary button text-on-light |
| body | #333840 | default running-text color |
| muted | #41454d | Footer links, breadcrumbs, captions |
| hairline | #dddddd | 1px border tone for input outlines, table dividers… |
| border-strong | #9297a0 | 1px outline color on disabled secondary buttons |
| canvas | #ffffff | default page surface; the floor of every editorial body |
| surface-soft | #f8fafc | Tabbed feature cards and the featured pricing tier |
| surface-strong | #e0e2e6 | light gray "Start building with Airtable" CTA banner near the… |
| surface-dark | #181d26 | dark navy CTA cards used mid-page (for example "The path to 10×… |
| surface-dark-elevated | #1d1f25 | articles-page hero base behind the rainbow-stripe overlay |
| signature-coral | #aa2d00 | largest signature card on the homepage ("Production apps in… |
| signature-forest | #0a2e0e | deep-green signature card used in the homepage demo-grid cluster |
| signature-cream | #f5e9d4 | soft beige surface holding dark type and product UI fragments |
| signature-peach | #fcab79 |  |
| signature-mint | #a8d8c4 |  |
| signature-yellow | #f4d35e |  |
| signature-mustard | #d9a441 | Demo-card surfaces that carry small product UI fragments inside… |
| on-primary | #ffffff | text color on primary buttons and dark surfaces |
| on-dark | #ffffff | dark 上的文字 |
| link | #1b61c9 | Inline body links and anchor text |
| link-active | #1a3866 |  |
| info | #254fad |  |
| info-border | #458fff | Inline info badges and focused-input outline |
| success | #006400 |  |
| success-border | #39bf45 | Confirmation states |
| pricing-ink | #1d1f25 |  |

## 字体

字体族：Haas Groot Disp, Haas, sans-serif、Haas, sans-serif、Inter Display, system-ui, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 48px | 500 | 1.1 | 0 | Articles page h2 — second-tier editorial headline |
| display-lg | 40px | 400 | 1.2 | 0 | Homepage h1 hero |
| display-md | 32px | 400 | 1.2 | 0 | Platform-page h2 — feature-section headlines |
| title-lg | 24px | 400 | 1.35 | 0.12px | Section titles |
| title-md | 20px | 400 | 1.5 | 0 | Sub-section titles in tabbed feature cards |
| title-sm | 18px | 500 | 1.4 | 0 | Article-card titles |
| label-md | 16px | 500 | 1.4 | 0 | Demo-card titles, list labels |
| button | 16px | 500 | 1.4 | 0 | Standard CTA button labels |
| body-md | 14px | 400 | 1.25 | 0 | Body copy, footer links, top-nav items |
| caption | 14px | 500 | 1.35 | 0.16px | Light captions and meta text |
| legal | 13.12px | 600 | 1.2 | 0 | Cookie/legal CTA buttons |
| pricing-display | 44.8px | 475 | 1.1 | 0 | Pricing-page h1 |
| pricing-section | 28px | 475 | 1.2 | 0 | Pricing-page section heads |
| pricing-card-title | 20px | 475 | 1.3 | 0 | Pricing tier card plan name |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 4px (all spacing snaps to 4-multiples).
- Tokens: 4px · 8px · 12px · 16px · 24px · 32px · 48px · 96px.
- Section padding (vertical): 96px (96px) is the universal vertical rhythm constant — every major editorial band on every page uses 96px top + 96px bottom internal padding.
- Card internal padding: 32px (32px) for tabbed feature cards and pricing tier cards; 48px (48px) inside signature coral / forest / dark cards; 24px (24px) for cream callouts and demo-grid cards.
- Gutters: 24px (24px) between cards in 3-up grids; 16px (16px) inside denser logo strips and footer column gutters.
- Max content width: ~1280px centered, with 48px (48px) horizontal breathing room.
- Editorial body: Single 8/12-column at large breakpoints, collapsing to single-column on mobile.
- Demo-card grids: 3 or 4 columns at desktop, 2 at tablet, 1 at mobile. Card sizes are deliberately uneven within the grid to dodge a uniform "spec sheet" feel.
- Logo strip: 6 monochrome partner logos in a single row at desktop; wraps to 3-up on mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | Cookie-consent and legal CTA buttons — system-required surfaces |
| sm | 6px | Text inputs, small inline buttons |
| md | 10px | Secondary content cards, article cards, cream callouts |
| lg | 12px | Primary CTA buttons, signature surface cards, tabbed feature cards |
| pill | 9999px | Pricing-page CTA buttons (sub-system only) |
| full | 9999px | Circular icon buttons, avatar surfaces |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body sections, top nav, footer |
| Soft hairline | 1px `#dddddd` border | Inputs, sub-nav rails, comparison-table dividers, secondary buttons |
| Button rest | Soft drop with subtle blue-tinted glow at low alpha | Primary CTA buttons (the blue tint is a holdover from the link color and reads as a faint accent under the dark button) |
| Button focus | Outer 2px blue ring at higher alpha | Keyboard focus state on primary buttons |
| Card flat | No shadow; relies on color contrast against the surface band | Signature coral / forest / dark cards, cream callouts, demo-grid cards |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #181d26 | #ffffff | 16px | 12px | 16px 24px |  | Background `#181d26` (near-black), text… |
| button-primary-active | #0d1218 | #ffffff |  | 12px |  |  |  |
| button-secondary | #ffffff | #181d26 | 16px | 12px | 16px 24px |  | "Book demo") |
| button-secondary-on-dark | #ffffff | #181d26 | 16px | 12px | 16px 24px |  | Same shape as `button-secondary` but used on signature… |
| button-legal | #1b61c9 | #ffffff | 13.12px | 2px | 12px 10px |  | Cookie-consent and legal-banner CTAs |
| button-icon-circular | #ffffff | #181d26 |  | 9999px |  |  | 40px × 40px circular button with `#ffffff` background… |
| button-pricing-pill | #ffffff | #1d1f25 | 16px | 9999px | 12px 24px |  | Background `#ffffff`, text `#1d1f25`, rounded… |
| text-link | transparent | #1b61c9 | 14px |  |  |  | Inline body links in `#1b61c9` (#1b61c9, the actual link blue) |
| top-nav | #ffffff | #181d26 | 14px |  | 64px |  | A 64px-tall white bar pinned to the top of every page |
| hero-band | #ffffff | #181d26 | 40px |  | 96px |  | The full-page-width white-canvas hero |
| signature-coral-card | #aa2d00 | #ffffff | 32px | 12px | 48px |  | The large full-bleed coral card on the homepage ("Production apps in… |
| signature-forest-card | #0a2e0e | #ffffff | 32px | 12px | 48px |  | A deep green signature card (`#0a2e0e` — #0a2e0e)… |
| hero-card-dark | #181d26 | #ffffff | 32px | 12px | 48px |  | The dark navy mid-page CTA card (e.g |
| feature-card-tabbed | #f8fafc | #181d26 | 24px | 12px | 32px |  | the "Coke / Pelosi / Conde Nast / Time Inc" tabbed feature card on… |
| cream-callout-card | #f5e9d4 | #181d26 | 24px | 10px | 24px |  | Beige callout cards (`#f5e9d4`) |
| demo-grid-card | #ffffff | #181d26 | 16px | 10px | 16px |  | Used in multi-card grids that punctuate every page |
| logo-strip | #ffffff | #41454d | 14px |  | 32px |  | Horizontal monochrome partner-logo row (HBO, Netflix, Amazon, Time… |
| article-card | #ffffff | #181d26 | 18px | 10px | 16px |  | The trending-stories grid on the articles page |
| topic-filter-rail | #ffffff | #333840 | 14px |  |  |  | The left rail on the articles page |
| text-input | #ffffff | #181d26 | 14px | 6px | 12px 16px |  | Background `#ffffff`, text `#181d26`, type… |
| text-input-focus | #ffffff | #181d26 |  | 6px |  |  | Border thickens or recolors to `#458fff` |
| pricing-tier-card | #ffffff | #1d1f25 | 20px | 10px | 32px |  | Background `#ffffff`, text `#1d1f25`, type… |
| pricing-tier-card-featured | #f8fafc | #1d1f25 | 20px | 10px | 32px |  | The featured tier (typically "Team" or "Business") |
| pricing-comparison-row | #ffffff | #333840 | 14px |  | 12px |  | Each row of the long comparison table at the bottom of the pricing… |
| cta-band-light | #e0e2e6 | #181d26 | 32px | 12px | 48px |  | The light gray "Start building with Airtable" CTA strip near the… |
| footer | #ffffff | #333840 | 14px |  | 64px |  | Light surface (`#ffffff`), 6-column link list at desktop… |

## 必须

- Keep button-primary near-black
- Reserve button-primary for one primary action per viewport
- Use button-secondary (white with hairline outline) as the natural pair with…
- Trust whitespace as the hero atmosphere
- Use signature-coral-card, signature-forest-card, and…
- Keep demo-grid-card heights uneven within a grid
- Treat the pricing surface as its own dialect: keep 44.8px…
- Anchor every editorial band with 96px (96px) vertical padding

## 禁止

- Don't make #1b61c9 the primary button color
- Don't add a gradient backdrop to the hero
- Don't bold display-weight type
- Don't use 9999px outside the pricing surface
- Don't repeat the same surface mode in two consecutive bands
- Don't add hover state styling beyond what the system already encodes
- Don't introduce additional accent colors beyond the documented signature card palette

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Single-column body; top nav collapses to hamburger; demo-grid drops to 1-up; signature cards stay full-bleed; logo strip wraps to 2 rows; footer collapses to single-column |
| Tablet | 768–1024px | 2-up demo-grid; top nav stays horizontal but tightens; cream-callout cards stack 2-up; pricing comparison table becomes horizontally scrollable |
| Desktop | 1024–1440px | 3-up demo-grid (and 4-up for tighter content); full top-nav with all menu items visible; pricing tier cards render 4-across |
| Wide | > 1440px | Same as Desktop with more outer breathing room; max content width caps at ~1280px and the page adds outer margin rather than scaling type up |

- Top nav collapses to a hamburger at < 768px; the menu opens as a full-screen sheet rather than a dropdown.
- Card grids reduce columns rather than scaling cards down.
- The feature-card-tabbed re-stacks the tab rail above the content pane on mobile.
- The pricing comparison table converts to horizontally-scrollable swipe at < 1024px; the four plan headers stay visible while body rows scroll.

## 其他参数

- Inter Display (variable) is the closest open-source substitute for both — adjust line-height down by ~5% to match
- | 9999px | 9999px / 50% | Circular icon buttons, avatar surfaces |
