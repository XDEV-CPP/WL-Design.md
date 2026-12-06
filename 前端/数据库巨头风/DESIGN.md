---
version: alpha
name: Oracle Analysis
description: "数据库巨头风：浅色界面，画布 #ffffff，主色 #312d2a，正文色 #161513，标题字体 Georgia，卡片圆角 12px。"

colors:
  primary: "#312d2a"
  primary-pressed: "#47423e"
  on-primary: "#ffffff"
  brand-mark: "#c74634"
  ink: "#161513"
  ink-deep: "#211e1c"
  canvas: "#ffffff"
  canvas-soft: "#fbf9f8"
  canvas-tint: "#f5f4f2"
  canvas-warm: "#f1efed"
  hairline: "#e4e1dd"
  divider: "#e9e7e4"
  field-border: "#d4cfca"
  link: "#006b8f"
  accent-gold: "#f0cc71"
  accent-gold-soft: "#f7e0a1"
  band-teal: "#d6e5e5"
  band-forest: "#33553c"
  focus: "#227e9e"
  error: "#d63b25"
  disabled-ink: "#aea8a2"

typography:
  display-serif-xl:
    fontFamily: Georgia
    fontSize: 56px
    fontWeight: 400
    lineHeight: 67.2px
    letterSpacing: 0
  display-serif-lg:
    fontFamily: Georgia
    fontSize: 40px
    fontWeight: 400
    lineHeight: 48px
    letterSpacing: 0
  display-serif-md:
    fontFamily: Georgia
    fontSize: 36px
    fontWeight: 400
    lineHeight: 43.2px
    letterSpacing: 0
  display-sans-lg:
    fontFamily: Oracle Sans
    fontSize: 40px
    fontWeight: 300
    lineHeight: 52px
    letterSpacing: 0
  display-sans-md:
    fontFamily: Oracle Sans
    fontSize: 32px
    fontWeight: 300
    lineHeight: 44px
    letterSpacing: 0
  heading-xl:
    fontFamily: Oracle Sans
    fontSize: 28px
    fontWeight: 800
    lineHeight: 33.6px
    letterSpacing: 0
  heading-lg:
    fontFamily: Oracle Sans
    fontSize: 24px
    fontWeight: 800
    lineHeight: 28.8px
    letterSpacing: 0
  heading-md:
    fontFamily: Oracle Sans
    fontSize: 20px
    fontWeight: 800
    lineHeight: 24px
    letterSpacing: 0
  heading-sm:
    fontFamily: Oracle Sans
    fontSize: 18px
    fontWeight: 800
    lineHeight: 21.6px
    letterSpacing: 0
  heading-card:
    fontFamily: Oracle Sans
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0
  lead:
    fontFamily: Oracle Sans
    fontSize: 24px
    fontWeight: 400
    lineHeight: 33.6px
    letterSpacing: 0
  body:
    fontFamily: Oracle Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 22.4px
    letterSpacing: 0
  body-loose:
    fontFamily: Oracle Sans
    fontSize: 16px
    fontWeight: 350
    lineHeight: 24px
    letterSpacing: 0
  body-strong:
    fontFamily: Oracle Sans
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22.4px
    letterSpacing: 0
  label:
    fontFamily: Oracle Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 16.8px
    letterSpacing: 0
  label-strong:
    fontFamily: Oracle Sans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0
  caption:
    fontFamily: Oracle Sans
    fontSize: 12px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 15px
  full: 9999px

spacing:
  xs: 10px
  sm: 12px
  md: 16px
  lg: 18px
  xl: 20px
  xxl: 24px
  xxxl: 32px
  section: 48px
  gutter: 72px

components:
  masthead:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: 85px
  logo-wordmark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.brand-mark}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.none}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    borderColor: "{colors.field-border}"
    rounded: "{rounded.sm}"
    padding: 12px 18px
  product-subnav:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: 64px
  product-subnav-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    height: 64px
  subnav-active-bar:
    backgroundColor: "{colors.accent-gold-soft}"
    rounded: "{rounded.none}"
    height: 5px
    width: 67px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-primary-disabled:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.disabled-ink}"
    typography: "{typography.label}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-secondary:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    borderColor: "{colors.ink}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-tertiary:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-primary-inverse:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  button-secondary-inverse:
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    borderColor: "{colors.on-primary}"
    rounded: "{rounded.xs}"
    padding: 10px 16px
  hero-band:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.display-serif-md}"
    rounded: "{rounded.none}"
    padding: 48px
  hero-eyebrow-rule:
    backgroundColor: "{colors.accent-gold}"
    rounded: "{rounded.none}"
    width: 40px
    height: 4px
  section-band-white:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-soft:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-tint:
    backgroundColor: "{colors.canvas-tint}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-warm:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-teal:
    backgroundColor: "{colors.band-teal}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  section-band-forest:
    backgroundColor: "{colors.band-forest}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: 48px
  content-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-loose}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xxxl}"
  stat-panel:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.body-loose}"
    rounded: "{rounded.xl}"
    padding: "{spacing.xl}"
  product-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  product-card-warm:
    backgroundColor: "{colors.canvas-warm}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  nav-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.label-strong}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  media-frame:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
  play-button-circular:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    size: 40px
  channel-column:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.heading-lg}"
    borderColor: "{colors.divider}"
    rounded: "{rounded.none}"
    padding: "{spacing.xxl}"
  link-inline:
    textColor: "{colors.link}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"
    height: 105px
  footer-link:
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.none}"

  # ─── Examples (illustrative) — kit-mirror demonstration surfaces ───
  ex-pricing-tier:
    description: "Default pricing tier card. Product-card chrome with a hairline border, since the system separates same-rung surfaces with a rule rather than a shadow."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-pricing-tier-featured:
    description: "Featured tier — polarity-flipped to the action charcoal with white text, the same inversion the dark bands perform."
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-product-selector:
    description: "What's-included summary card, one rung up the neutral ladder. Rows borrow the navigation-tile chrome."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-cart-drawer:
    description: "Subscription summary. Line items are separated by the same warm rule the contact page uses between columns."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
    item-divider: "{colors.divider}"
  ex-app-shell-row:
    description: "Sidebar nav row at the product-card radius. Active state is marked by the action charcoal, the system's only emphasis fill."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Data-table header and body chrome. The header sits one rung up the ladder and rows are divided by a hairline."
    headerBackground: "{colors.canvas-tint}"
    headerTypography: "{typography.caption}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in card. Product-card chrome with the masthead search field's input treatment inside."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-modal-card:
    description: "Modal dialog surface — product-card chrome with a hairline border and no shadow, because the system has none."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.xxl}"
  ex-empty-state-card:
    description: "Empty-state frame one rung up the ladder, padded to the section rhythm."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.section}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification — the product-card radius on a white surface, bounded by a hairline instead of an elevation."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.xl}"
    typography: "{typography.body}"
---

# 数据库巨头风 · Oracle Analysis

**定位**：A six-rung warm neutral ladder；#c74634 reserved for the；Every action in one warm charcoal

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #312d2a | fill behind every primary action on the site |
| primary-pressed | #47423e | active state of that button |
| on-primary | #ffffff | label on a filled action, and the text colour on every inverted… |
| brand-mark | #c74634 | wordmark, and only the wordmark |
| ink | #161513 | every heading and every line of body copy |
| ink-deep | #211e1c | dark end of the ladder, used as a full-width band behind the… |
| canvas | #ffffff | masthead, the footer, content cards, and the brightest section… |
| canvas-soft | #fbf9f8 | most common product-page section fill |
| canvas-tint | #f5f4f2 | next step, used for supporting sections and the contact hero |
| canvas-warm | #f1efed | warmest and most-used tint, carrying the corporate index page… |
| hairline | #e4e1dd | tile and disabled-control border, and the last neutral rung… |
| divider | #e9e7e4 | 2px vertical rule that separates the contact page's channel… |
| field-border | #d4cfca | 1px border around the masthead search field, one clear step… |
| link | #006b8f | inline links in body copy and channel columns |
| accent-gold | #f0cc71 | 40 × 4px bar sitting under the hero headline on every product… |
| accent-gold-soft | #f7e0a1 | paler gold, 5px tall, marking the selected item in the dark… |
| band-teal | #d6e5e5 | pale teal strip, roughly 120 to 160px tall, used to break a run… |
| band-forest | #33553c | deep green band carrying white text and a multi-column link… |
| focus | #227e9e | focus indicator, declared once and applied identically on light… |
| error | #d63b25 | validation messaging and error field text |
| disabled-ink | #aea8a2 | label on a disabled control, paired with a #fbf9f8… |

## 字体

字体族：Georgia、Oracle Sans

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-serif-xl | 56px | 400 | 67.2px | 0 | Product hero headline, Georgia |
| display-serif-lg | 40px | 400 | 48px | 0 | Major section headline, Georgia |
| display-serif-md | 36px | 400 | 43.2px | 0 | Product page headline and section headline, Georgia |
| display-sans-lg | 40px | 300 | 52px | 0 | Corporate index section headline, Oracle Sans Light |
| display-sans-md | 32px | 300 | 44px | 0 | Corporate index page headline, Oracle Sans Light |
| heading-xl | 28px | 800 | 33.6px | 0 | Product section heading |
| heading-lg | 24px | 800 | 28.8px | 0 | Section and channel-column heading |
| heading-md | 20px | 800 | 24px | 0 | Sub-section heading |
| heading-sm | 18px | 800 | 21.6px | 0 | Card heading |
| heading-card | 24px | 600 | 32px | 0 | Corporate index card heading |
| lead | 24px | 400 | 33.6px | 0 | Standfirst paragraph under a hero |
| body | 16px | 400 | 22.4px | 0 | Product page running copy and links |
| body-loose | 16px | 350 | 24px | 0 | Corporate index running copy, at the declared base weight |
| body-strong | 16px | 700 | 22.4px | 0 | Emphasised list item and inline lead-in |
| label | 14px | 500 | 16.8px | 0 | Button label |
| label-strong | 14px | 600 | 20px | 0 | Navigation tile label |
| caption | 12px | 400 | 20px | 0 | Footer links and fine print |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：10px / 12px / 16px / 18px / 20px / 24px / 32px / 48px / 72px

- Base unit: 8px, though the working steps are finer at the small end and jump hard at the large end.
- Tokens: 10px · 12px · 16px · 18px · 20px · 24px · 32px · 48px · 72px
- 48px is the universal rhythm constant. Every full-width section on every page is padded 48px 0, which is what gives the band stack its regularity.
- Button padding is a fixed 10px 16px everywhere, and headings carry an 18px bottom margin.
- Outer container: 1744px maximum, with a 72px side gutter.
- Context container: 1600px maximum for content that sits inside a band.
- Minimum container: 272px, which is the floor the layout collapses toward on the narrowest phones.
- Grid gap: 32px between columns, used by the corporate index tile row, the channel columns and the product card grids.
- Masthead: 85px tall, full width, white. Product sub-navigation: 64px, full width, sticky. Footer: 105px, full width, white.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Every band, section, masthead, sub-navigation and footer |
| xs | 4px | Every button, and every anchor styled as a button |
| sm | 6px | The masthead search field and small column items |
| md | 8px | Product page cards and media frames |
| lg | 12px | Corporate index navigation tiles |
| xl | 15px | Corporate index content cards and their inner stat panels |
| full | 9999px | The circular video play control |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat fill on the neutral ladder | Every band, section, nav and footer — the default |
| 1 | One rung up or down the ladder | Cards on a tinted band, the dark sub-navigation strip |
| 2 | 1px `#e4e1dd` border | Navigation tiles and disabled controls |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| masthead | #ffffff | #161513 | 16px | 0px | 85px |  |  |
| logo-wordmark | #ffffff | #c74634 | 24px | 0px |  |  |  |
| text-input | #ffffff | #161513 | 16px | 6px | 12px 18px |  | 输入框 |
| product-subnav | #211e1c | #ffffff | 16px | 0px | 64px |  |  |
| product-subnav-light | #ffffff | #161513 | 16px | 0px | 64px |  |  |
| subnav-active-bar | #f7e0a1 |  |  | 0px | 5px |  |  |
| button-primary | #312d2a | #ffffff | 14px | 4px | 10px 16px |  |  |
| button-primary-pressed | #47423e | #ffffff | 14px | 4px | 10px 16px |  | 按下态 |
| button-primary-disabled | #fbf9f8 | #aea8a2 | 14px | 4px | 10px 16px |  | 禁用态 |
| button-secondary |  | #161513 | 14px | 4px | 10px 16px |  |  |
| button-tertiary |  | #161513 | 14px | 4px | 10px 16px |  |  |
| button-primary-inverse | #ffffff | #161513 | 14px | 4px | 10px 16px |  |  |
| button-secondary-inverse |  | #ffffff | 14px | 4px | 10px 16px |  |  |
| hero-band | #f1efed | #161513 | 36px | 0px | 48px |  |  |
| hero-eyebrow-rule | #f0cc71 |  |  | 0px | 4px |  |  |
| section-band-white | #ffffff | #161513 | 16px | 0px | 48px |  |  |
| section-band-soft | #fbf9f8 | #161513 | 16px | 0px | 48px |  |  |
| section-band-tint | #f5f4f2 | #161513 | 16px | 0px | 48px |  |  |
| section-band-warm | #f1efed | #161513 | 16px | 0px | 48px |  |  |
| section-band-teal | #d6e5e5 | #161513 | 16px | 0px | 48px |  |  |
| section-band-forest | #33553c | #ffffff | 16px | 0px | 48px |  |  |
| content-card | #ffffff | #161513 | 16px | 15px | 32px |  |  |
| stat-panel | #f1efed | #161513 | 16px | 15px | 20px |  |  |
| product-card | #ffffff | #161513 | 16px | 8px | 24px |  |  |
| product-card-warm | #f1efed | #161513 | 16px | 8px | 24px |  |  |
| nav-tile | #ffffff | #161513 | 14px | 12px | 16px |  |  |
| media-frame | #ffffff |  |  | 8px |  |  |  |
| play-button-circular | #161513 | #ffffff |  | 9999px |  |  |  |
| channel-column | #ffffff | #161513 | 24px | 0px | 24px |  |  |
| link-inline |  | #006b8f | 16px | 0px |  |  |  |
| footer | #ffffff | #161513 | 12px | 0px | 105px |  |  |
| footer-link |  | #161513 | 12px | 0px |  |  |  |
| ex-pricing-tier | #ffffff | #161513 |  | 8px | 24px | 1px #e4e1dd border | default tier card |
| ex-pricing-tier-featured | #312d2a | #ffffff |  | 8px | 24px |  | the highlighted tier |
| ex-product-selector | #fbf9f8 | #161513 |  | 8px | 24px |  | what's-included summary card |
| ex-cart-drawer | #ffffff | #161513 |  | 8px | 24px |  | subscription summary |
| ex-app-shell-row | #ffffff | #161513 | 16px | 8px | 12px 16px |  | sidebar nav row |
| ex-data-table-cell |  |  |  |  |  |  | table header and body chrome |
| ex-auth-form-card | #ffffff | #161513 |  | 8px | 24px | 1px #e4e1dd border | sign-in card |
| ex-modal-card | #ffffff | #161513 |  | 8px | 24px | 1px #e4e1dd border | modal dialog surface |
| ex-empty-state-card | #fbf9f8 | #161513 |  | 8px | 48px |  | empty-state frame |
| ex-toast | #ffffff | #161513 | 16px | 8px | 12px 20px | 1px #e4e1dd border | toast notification surface |

## 必须

- Build page structure from the neutral ladder
- Keep #c74634 on the wordmark and nowhere else
- Run every action through #312d2a at 4px with 10px 16px padding, whatever the…
- Flip polarity rather than changing colour when an action lands on a dark band
- Hold 48px at 48px on every full-width band; the uniform rhythm is what makes the small…
- Let weight carry hierarchy
- Keep letter-spacing at zero on every role, at every size
- Deploy chromatic colour only at whole-band scale, as section-band-teal or…

## 禁止

- Don't add shadows
- Don't use pure black
- Don't round a band, a section, a masthead or a footer
- Don't mix the two card radii
- Don't set a headline in Oracle Sans on a product page or in Georgia on the corporate index
- Don't underline link-inline; #006b8f alone carries the affordance
- Don't add a fourth or fifth tint between the ladder rungs
- Don't give hero-eyebrow-rule a second colour or a second instance per page; one 40 ×…

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Small mobile | ≤ 450px | Single column throughout; masthead collapses to hamburger, wordmark and icons; tile row stacks |
| Mobile | 451–600px | The system's heaviest breakpoint — sub-navigation becomes a scrolling strip, card grids go 1-up, hero type drops to its floor |
| Tablet | 601–770px | The second heaviest — grids go 2-up, the search field collapses to an icon, channel columns stack and lose their dividers |
| Laptop | 771–974px | 2-up and 3-up grids, side gutters tighten from 72px toward the container minimum |
| Desktop | 975–1344px | Full multi-column grids, sub-navigation shows all items inline |
| Wide | 1345–1744px | Content reaches the 1600px context cap; bands continue full-bleed |
| Ultra-wide | ≥ 1744px | Outer container caps; surplus width is absorbed by the band fills on either side |

## 其他参数

- around 390px tall.
- button-primary stands 37px tall at its 10px vertical padding and 14px label,
- A borderless tonal variant whose fill is an 8% wash of #161513 over whatever surface it sits on,
