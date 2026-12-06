---
version: alpha
name: 1win Analysis
description: "深色电竞风：深色界面，画布 #141415，主色 #00b24b，正文色 #f0f2f5，标题字体 Inter，卡片圆角 10px。"

colors:
  primary: "#00b24b"
  secondary: "#0075ff"
  on-primary: "#ffffff"
  canvas: "#141415"
  surface: "#2e3035"
  hairline: "#2d2f33"
  ink: "#f0f2f5"
  muted: "#9aa1b1"
  faint: "#53575f"
  black: "#000000"

typography:
  display:
    fontFamily: Inter
    fontSize: 33px
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: 0
  heading:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: 0
  title:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  ui:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 10px
  xl: 12px
  card: 16px
  full: 999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  xxl: 24px
  xxxl: 32px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "8px 12px"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "8px 12px"
  button-tertiary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xl}"
    padding: "8px 12px"
  button-ghost:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "0px 8px"
  pill-badge:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: "0px 4px"
  pill-outline:
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.full}"
    padding: "0px 8px"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    padding: "8px 16px"
  sidebar-rail:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    padding: "8px"
  game-tile:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
  hero-banner:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "24px"
  promo-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "16px"
  feature-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "16px"
  feature-card-elevated:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "16px"
  bet-odds-button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
  betslip-panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "16px"
  text-input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "8px 12px"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.muted}"
    padding: "24px"

  # ─── Examples (illustrative) — kit-mirror surfaces ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.surface}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.xxl}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body}"
---

# 深色电竞风 · 1win Analysis

**定位**：Near-black #141415 foundation with；Two-signal action system: green；Inter at heavy weights only

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #00b24b | "Registration" CTA, primary confirms, betslip place-bet, and… |
| secondary | #0075ff | "Log In", text links, the "Show more" pill, active tabs… |
| on-primary | #ffffff | White text/icons on the green and blue fills |
| canvas | #141415 | page background and the fill of the nav and sidebar-rail |
| surface | #2e3035 | Cards, game tiles, promo cards, betslip panels, utility… |
| hairline | #2d2f33 | faint 1px divider/card border, a translucent cool-grey edge… |
| ink | #f0f2f5 | Primary text, the wordmark, and headings |
| muted | #9aa1b1 | Secondary labels, inactive nav glyphs, footer text |
| faint | #53575f | Tertiary/placeholder text and disabled labels |
| black | #000000 | Maximum-contrast text used on the brightest accent fills and… |

## 字体

字体族：Inter

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 33px | 800 | 1.1 | 0 | Hero / page headlines (bonus figures, "Promotions") |
| heading | 20px | 800 | 1.2 | 0 | Section + card titles |
| title | 16px | 600 | 1.3 | 0 | Game titles, row headers, outlined pills |
| body | 14px | 600 | 1.4 | 0 | Default body, button labels |
| ui | 13px | 600 | 1.3 | 0 | Inline UI text, odds, metadata |
| caption | 12px | 600 | 1.3 | 0 | Badges, chips, micro-labels |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 20px / 24px / 32px

- Base unit: 8px.
- Controls run tight — 8px×12px (8×12px) is the recurring button padding; cards and panels use 16px–24px (16–24px) interiors.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Small chips, inner elements |
| sm | 6px | Compact cards, small media |
| md | 8px | Inputs, odds buttons, medium elements |
| lg | 10px | Primary / secondary / ghost buttons |
| xl | 12px | Utility buttons |
| card | 16px | Game tiles, promo cards, hero banners, panels |
| full | 999px | Pills, badges, avatars, circular controls |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | `#141415` flat | Page background, nav, sidebar rail |
| 1 | `#2e3035` + `#2d2f33` border | Cards, tiles, promo cards, betslip, buttons, inputs |
| Floating | `#2e3035` + soft `rgba(0,0,0,0.4)` shadow | Modals, dropdowns, the docked betslip lifted above content |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #00b24b | #ffffff | 14px | 10px | 8px 12px |  | the green "Registration" / primary-confirm CTA, the… |
| button-secondary | #0075ff | #ffffff | 14px | 10px | 8px 12px |  | the blue "Log In" / secondary action and the "Show more" pill |
| button-tertiary | #2e3035 | #f0f2f5 | 14px | 12px | 8px 12px |  | the dark-grey utility button ("More events", "Read more") |
| button-ghost | #2e3035 | #f0f2f5 | 14px | 10px | 0px 8px |  | a low-emphasis grey control on dense rows |
| pill-badge | #0075ff | #ffffff | 12px | 999px | 0px 4px |  | the solid blue status/count badge |
| pill-outline |  | #f0f2f5 | 16px | 999px | 0px 8px | 8px, with a #2d2f33 border | the bordered filter/category pill |
| top-nav | #141415 | #f0f2f5 |  |  | 8px 16px |  | the sticky header carrying the 1win wordmark, search, balance, and… |
| sidebar-rail | #141415 | #9aa1b1 |  |  | 8px |  | the fixed left icon rail (Casino, Sports, categories) |
| game-tile | #2e3035 |  |  | 16px |  |  | the core discovery unit: a full-bleed game thumbnail |
| hero-banner | #2e3035 | #f0f2f5 |  | 16px | 24px |  | the top welcome-bonus / promo banner |
| promo-card | #2e3035 | #f0f2f5 |  | 16px | 16px |  | a promotions-page card (full-bleed photo + title + chips) |
| feature-card | #2e3035 | #f0f2f5 |  | 16px | 16px |  | generic dark content card |
| feature-card-elevated | #2e3035 | #f0f2f5 |  | 16px | 16px |  | a feature card lifted above the page (floating shadow), base for… |
| bet-odds-button | #2e3035 | #f0f2f5 | 13px | 8px | 8px 12px |  | the odds chip in sportsbook match rows |
| betslip-panel | #2e3035 | #f0f2f5 |  | 16px | 16px |  | the docked sportsbook betslip / wheel-of-fortune panel |
| text-input | #2e3035 | #f0f2f5 | 14px | 8px | 8px 12px |  | search and betslip amount fields |
| footer | #141415 | #9aa1b1 |  |  | 24px |  | the page footer (support, information, categories columns) |
| ex-pricing-tier | #2e3035 | #f0f2f5 |  | 16px | 16px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #f0f2f5 | #ffffff |  | 16px | 16px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #2e3035 |  |  | 16px | 16px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #2e3035 |  |  | 16px | 16px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #141415 |  |  | 6px | 8px 12px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #2e3035 |  |  | 16px | 16px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #2e3035 |  |  | 16px | 16px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #2e3035 |  |  | 16px | 24px |  | Empty-state illustration frame |
| ex-toast | #2e3035 |  | 14px | 16px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #00b24b (green) for primary actions
- Build depth with the surface ladder (#141415 → #2e3035) plus a faint…
- Set every label in Inter 600+ (14px / 12px); use the 800 weight for…
- Let game and promo artwork supply the color
- Use 10px–12px on buttons, 16px (16px) on tiles/cards/panels, and…
- Pair accent fills with #ffffff (white) text for legibility

## 禁止

- Don't promote game-tile or bonus-banner gradient colors (the purples, reds, violets, ambers) into…
- Don't add a third structural accent; the system is green + blue only
- Don't use pure-regular weights
- Don't pad game tiles
- Don't rely on drop shadows for elevation; the surface brightness step is the elevation language

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Left rail collapses to a bottom/hamburger nav; rails shorten; betslip becomes a bottom sheet |
| Tablet | 768–1023px | Condensed rail; fewer tiles per rail; 2-up promo grid retained |
| Laptop | 1024–1439px | Full rail + multi-tile rails |
| Desktop | ≥ 1440px (up to 1920px) | Widest rails + persistent betslip panel |

## 其他参数

- Aim for 44×44px minimum on the dense rails.
