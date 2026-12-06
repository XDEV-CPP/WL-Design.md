---
version: alpha
name: SAP Analysis
description: "业务流程风：浅色界面，画布 #ffffff，主色 #0057d2，正文色 #000000，标题字体 72 Brand Variable，卡片圆角 12px。"

colors:
  primary: "#0057d2"
  primary-deep: "#0040b0"
  on-primary: "#ffffff"
  navy: "#022879"
  sky: "#6bc0ff"
  canvas: "#ffffff"
  chrome: "#f5f6f7"
  band: "#eaecee"
  band-blue: "#ebf8ff"
  band-lavender: "#f7f4ff"
  ink: "#000000"
  ink-lead: "#3c3c3c"
  ink-body: "#223548"
  ink-list: "#354a5f"
  ink-meta: "#475e75"
  ink-nav: "#545454"
  hairline: "#475e75"

typography:
  display:
    fontFamily: 72 Brand Variable
    fontSize: 57px
    fontWeight: 700
    lineHeight: 62.7px
    letterSpacing: 0
  hero-title:
    fontFamily: 72 Brand Variable
    fontSize: 36px
    fontWeight: 500
    lineHeight: 39.6px
    letterSpacing: 0
  section-title:
    fontFamily: 72 Brand Variable
    fontSize: 32px
    fontWeight: 500
    lineHeight: 35.2px
    letterSpacing: 0
  lead:
    fontFamily: 72 Brand Variable
    fontSize: 28px
    fontWeight: 400
    lineHeight: 30.8px
    letterSpacing: 0
  subhead:
    fontFamily: 72 Brand Variable
    fontSize: 20px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: 0
  body-lg:
    fontFamily: 72 Brand Variable
    fontSize: 20px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0
  body:
    fontFamily: 72 Brand Variable
    fontSize: 18px
    fontWeight: 400
    lineHeight: 27px
    letterSpacing: 0
  button:
    fontFamily: 72 Brand Variable
    fontSize: 16px
    fontWeight: 500
    lineHeight: 17.6px
    letterSpacing: 0
  link:
    fontFamily: 72 Brand Variable
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0
  nav-link:
    fontFamily: 72 Brand Variable
    fontSize: 15px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0
  list-item:
    fontFamily: 72 Brand Variable
    fontSize: 15px
    fontWeight: 350
    lineHeight: 21px
    letterSpacing: 0
  caption:
    fontFamily: 72 Brand Variable
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0

rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 12px

spacing:
  xxs: 2px
  xs: 3px
  sm: 8px
  md: 9px
  lg: 10px
  xl: 12px
  xxl: 15px
  wide: 16px
  section: 20px
  giant: 24px
  max: 32px
  huge: 40px
  hero: 48px
  band: 56px
  page: 72px

components:
  nav-bar:
    backgroundColor: "{colors.chrome}"
    textColor: "{colors.ink-nav}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    height: 60

  nav-link:
    backgroundColor: "{colors.chrome}"
    textColor: "{colors.ink-nav}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"

  product-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-nav}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
    height: 32

  product-tab-active:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.subhead}"
    rounded: "{rounded.none}"
    height: 44

  breadcrumb:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-nav}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    height: 17

  hero-band:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: 450

  hero-title:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.hero-title}"
    rounded: "{rounded.none}"
    height: 40

  hero-display:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.none}"
    height: 188

  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 14px
    height: 44

  button-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary-deep}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 9px

  button-floating:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.md}"
    padding: 16px 20px
    height: 58

  section-heading:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.section-title}"
    rounded: "{rounded.none}"
    height: 35

  lead-paragraph:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-lead}"
    typography: "{typography.lead}"
    rounded: "{rounded.none}"

  body-copy:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-body}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"

  feature-title:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.subhead}"
    rounded: "{rounded.none}"
    height: 22

  list-item:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-list}"
    typography: "{typography.list-item}"
    rounded: "{rounded.none}"
    height: 38

  meta-note:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-meta}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"

  text-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.link}"
    rounded: "{rounded.none}"

  media-frame:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.lg}"

  inline-anchor:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"

  band-neutral:
    backgroundColor: "{colors.chrome}"
    textColor: "{colors.ink-body}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"

  band-blue:
    backgroundColor: "{colors.band-blue}"
    textColor: "{colors.ink-body}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"

  band-lavender:
    backgroundColor: "{colors.band-lavender}"
    textColor: "{colors.ink-body}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"

  footer:
    backgroundColor: "{colors.band}"
    textColor: "{colors.ink-nav}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"

  sky-panel:
    backgroundColor: "{colors.sky}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"

  navy-hero:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"

  # ─── Examples (illustrative) ───
  ex-pricing-tier:
    description: "Tier card on the canvas ground with a hairline rule and an 8px corner."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.giant}"
  ex-pricing-tier-featured:
    description: "Promoted tier, polarity-flipped onto the ink fill."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.giant}"
  ex-product-selector:
    description: "What's-included summary card, since the brand sells enterprise software rather than configurable goods."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.giant}"
  ex-cart-drawer:
    description: "Subscription summary with hairline-ruled line items, echoing the services feature grid."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.giant}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row; the active state is marked by the same blue the active product tab uses."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl} {spacing.wide}"
  ex-data-table-cell:
    description: "Table chrome with subhead headers over caption cells and hairline row rules."
    headerBackground: "{colors.canvas}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.xl} {spacing.wide}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in card on the canvas ground with the brand's control chrome inside."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.giant}"
  ex-modal-card:
    description: "Modal dialog surface at the media frame's 12px corner."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.max}"
  ex-empty-state-card:
    description: "Empty-state frame on the canvas ground."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.huge}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast surface close to the primary button's own proportions."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl} {spacing.wide}"
    typography: "{typography.body}"
---

# 业务流程风 · SAP Analysis

**定位**：A two-storey chrome；White canvas broken by four full-width flat；One acting colour: #0057d2 for

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0057d2 | acting colour |
| primary-deep | #0040b0 | solid hero band on interior pages, and the label colour inside… |
| on-primary | #ffffff | label on every blue fill and all type inside the hero band |
| navy | #022879 | anchor of the home page's hero gradient, the one atmospheric… |
| sky | #6bc0ff | light blue panel used inside the services layout |
| canvas | #ffffff | working ground |
| chrome | #f5f6f7 | global navigation bar, and the neutral band used to set a… |
| band | #eaecee | footer ground, and the largest single non-white surface on the… |
| band-blue | #ebf8ff | pale blue strip used to lift a section out of the white run |
| band-lavender | #f7f4ff | softer wash serving the same role on product pages, with a… |
| ink | #000000 | headings at every level |
| ink-lead | #3c3c3c | 28px lead paragraph that follows a display headline |
| ink-body | #223548 | body copy |
| ink-list | #354a5f | list items, set one step lighter than body |
| ink-meta | #475e75 | captions and footnotes, the quietest legible tier |
| ink-nav | #545454 | navigation links, breadcrumbs and tab labels |
| hairline | #475e75 | rule on an outline button |

## 字体

字体族：72 Brand Variable

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display | 57px | 700 | 62.7px | 0 | Home page display headline |
| hero-title | 36px | 500 | 39.6px | 0 | Interior page hero title |
| section-title | 32px | 500 | 35.2px | 0 | Section headings |
| lead | 28px | 400 | 30.8px | 0 | Lead paragraph |
| subhead | 20px | 500 | 22px | 0 | Feature titles, active tab |
| body-lg | 20px | 400 | 30px | 0 | Large body copy |
| body | 18px | 400 | 27px | 0 | Body copy |
| button | 16px | 500 | 17.6px | 0 | Button labels |
| link | 16px | 400 | 24px | 0 | Inline text links |
| nav-link | 15px | 400 | 21px | 0 | Navigation, breadcrumb |
| list-item | 15px | 350 | 21px | 0 | List items |
| caption | 14px | 400 | 21px | 0 | Captions, tab labels, footnotes |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 3px / 8px / 9px / 10px / 12px / 15px / 16px / 20px / 24px / 32px / 40px / 48px / 56px / 72px

- Base unit: 8px, with a fine sub-step at the small end for control padding.
- Tokens: 2px · 3px · 8px · 9px · 10px · 12px · 15px · 16px · 20px · 24px · 32px · 40px · 48px · 56px · 72px
- Controls sit at the tight end: button-primary pads 12px 14px and button-outline 8px 9px. The large steps from 32px upward are reserved for the vertical rhythm between bands.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Every band, the chrome, the tab rail, the footer |
| sm | 4px | Inline anchor surfaces |
| md | 8px | Every button and control |
| lg | 12px | Media frames and illustration surfaces |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Canvas, no border | Content panes, most sections |
| 1 | Flat band — `#f5f6f7`, `#eaecee`, `#ebf8ff` or `#f7f4ff` | Section separation, footer |
| 2 | Solid colour band — `#0040b0` | Interior page hero |
| 3 | Gradient — navy anchored on `#022879`, or the purple-to-blue promo strip | Home hero, event strip |
| 4 | Soft drop shadow | Floating UI cards inside product illustrations |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #f5f6f7 | #545454 | 15px | 0px | 60 |  | The global bar |
| nav-link | #f5f6f7 | #545454 | 15px | 0px |  |  | An item within it |
| product-tab | #ffffff | #545454 | 14px | 0px | 32 |  | An inactive tab in the product rail |
| product-tab-active | #ffffff | #0057d2 | 20px | 0px | 44 |  | The selected tab |
| breadcrumb | #ffffff | #545454 | 15px | 0px | 17 |  | The trail above a product tab rail |
| hero-band | #0040b0 | #ffffff | 18px | 0px | 450 |  | The solid interior hero |
| hero-title | #0040b0 | #ffffff | 36px | 0px | 40 |  | Its headline |
| hero-display | #ffffff | #000000 | 57px | 0px | 188 |  | The home page headline, set on white rather than in a band |
| button-primary | #0057d2 | #ffffff | 16px | 8px | 12px 14px |  | The standard filled action |
| button-outline | #ffffff | #0040b0 | 16px | 8px | 8px 9px |  | Its quiet partner, used beside a filled button in a hero |
| button-floating | #0057d2 | #ffffff | 14px | 8px | 16px 20px |  | The persistent contact affordance pinned to the lower right |
| section-heading | #ffffff | #000000 | 32px | 0px | 35 |  | A section title |
| lead-paragraph | #ffffff | #3c3c3c | 28px | 0px |  |  | The paragraph that follows a display headline |
| body-copy | #ffffff | #223548 | 18px | 0px |  |  | Standard prose |
| feature-title | #ffffff | #000000 | 20px | 0px | 22 |  | The heading inside a feature block |
| list-item | #ffffff | #354a5f | 15px | 0px | 38 |  | An entry in a linked list |
| meta-note | #ffffff | #475e75 | 14px | 0px |  |  | Captions and footnotes |
| text-link | #ffffff | #0057d2 | 16px | 0px |  |  | An inline link |
| media-frame | #ffffff | #000000 | 14px | 12px |  |  | The container around a photograph or illustration |
| inline-anchor | #ffffff | #0057d2 | 14px | 4px |  |  | A small anchored surface within running content |
| band-neutral | #f5f6f7 | #223548 | 18px | 0px |  |  | A section set apart on the chrome grey |
| band-blue | #ebf8ff | #223548 | 18px | 0px |  |  | The pale blue variant |
| band-lavender | #f7f4ff | #223548 | 18px | 0px |  |  | The softest variant, used on product pages |
| footer | #eaecee | #545454 | 15px | 0px |  |  | The link columns and legal strip |
| sky-panel | #6bc0ff | #000000 | 18px | 0px |  |  | A light blue panel inside the services layout |
| navy-hero | #022879 | #ffffff | 18px | 0px |  |  | The home page hero field |
| ex-pricing-tier | #ffffff | #000000 |  | 8px | 24px |  | A tier card on the canvas ground with a `#475e75` rule… |
| ex-pricing-tier-featured | #000000 | #ffffff |  | 8px | 24px |  | The promoted tier, polarity-flipped onto `#000000` with… |
| ex-product-selector | #ffffff |  |  | 8px | 24px |  | A what's-included summary card, since the brand sells enterprise… |
| ex-cart-drawer | #ffffff |  |  | 8px | 24px |  | A subscription summary with `#475e75` rules between line… |
| ex-app-shell-row | #ffffff |  |  | 8px | 12px 16px |  | A sidebar nav row at `8px`, marked active by… |
| ex-data-table-cell |  |  |  |  |  |  | Table chrome with `20px` headers over… |
| ex-auth-form-card | #ffffff |  |  | 8px | 24px |  | A sign-in card on the canvas ground at `8px` with… |
| ex-modal-card | #ffffff |  |  | 12px | 32px |  | A modal surface at `12px`, the media frame's corner, with… |
| ex-empty-state-card | #ffffff |  |  | 12px | 40px |  | An empty-state frame at `12px` with `40px` of room |
| ex-toast | #ffffff |  | 18px | 8px | 12px 16px |  | A toast at `8px` padded `12px 16px`, close… |

## 必须

- Keep #0057d2 for things that act
- Separate sections with a full-width band rather than a border or a shadow
- Run every band square
- Use the weight axis at small sizes
- Set headings in true #000000 black and step body copy down into #223548 slate
- Keep the chrome in #545454 grey so navigation stays visually distinct from content text
- Cap controls at 8px and media at 12px
- Let the product illustrations carry the shadows

## 禁止

- Don't elevate a button or a card
- Don't round a full-width region
- Don't introduce a second accent hue
- Don't set body copy in #545454
- Don't flatten the weight range to 400 and 700
- Don't add letter-spacing
- Don't crop the product illustrations to a uniform ratio
- Don't let a hero band and a content band sit adjacent without a white interval

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Small mobile | < 480px | Single column; tab rail scrolls horizontally; hero type drops to the 36px tier |
| Mobile | 480–767px | Single column; nav collapses to a menu; two-column features stack |
| Tablet | 768–1023px | Two-column features hold; breadcrumb truncates; hero image moves below its text |
| Laptop | 1024–1279px | Full grid; tab rail shows all tabs; hero returns to side-by-side |
| Desktop | 1280–1439px | Centred content column at full width |
| Wide | ≥ 1440px | Gutters absorb the extra width; bands stay full-bleed |

## 其他参数

- A 60px bar in #f5f6f7 sits across the top,
- which is what lets a 44px button hold its label without vertical drift.
- the services page a flat #0040b0 band at 450px,
- button-floating clears 44×44 WCAG-AAA comfortably at 58px,
