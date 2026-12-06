---
version: alpha
name: Nintendo.com (2001) Analysis
description: "童趣娱乐主义：，画布 '#7a8aba'           # Periwinkle metallic — primary interface body，主色 '#e60012'          # Nintendo Red — racetrack logo, alert，正文色 '#21242e'              # primary text on light，标题字体 Arial，卡片圆角 10px。"

colors:
  primary: "#e60012"          # Nintendo Red — racetrack logo, alert
  signal: "#f68d1f"           # Signal Orange — forward cues, submit, "Play It On"
  amber: "#ecab37"            # Amber — utility buttons, info-box tabs, badges
  nav-gold: "#e48600"         # Nav Gold — top-nav menu links
  canvas: "#7a8aba"           # Periwinkle metallic — primary interface body
  canvas-soft: "#9fbee7"      # Pale Sky — secondary-nav strip, light inset panels
  sky: "#9fbee7"              # Pale Sky alias
  lavender: "#acace7"         # Pale Lavender — home hero field
  ice: "#c0d5e6"              # Pale Ice — news hero field
  periwinkle: "#8ba1d4"       # Light Periwinkle — raised mid panels
  chrome-indigo: "#3d4f97"    # Chrome Indigo — beveled borders, tab edges
  muted-indigo: "#60619c"     # Muted Indigo — inactive tabs, secondary chrome
  platinum: "#dedede"         # Platinum Gray — list-row / inset content surface
  surface: "#ffffff"          # White — content cards, list-row highlight
  carbon: "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink
  hairline: "#5a5f8c"         # blended bevel divider
  ink: "#21242e"              # primary text on light
  ink-soft: "#3d4f97"         # secondary text / chrome labels
  on-primary: "#ffffff"       # text on dark/red/orange chrome
  systems-teal: "#206479"     # Systems hero circuit-board cyan
  games-red: "#a7282b"        # Games F-1 racing hero
  error: "#e60012"            # validation / destructive (shares brand red)

typography:
  nav-link:
    fontFamily: Arial
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 0.5px
  ui-label:
    fontFamily: Arial
    fontSize: 11px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: 0.5px
  display:
    fontFamily: Arial Black
    fontSize: 44px
    fontWeight: 900
    lineHeight: 1
    letterSpacing: 0
  hero-tagline:
    fontFamily: Arial
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  body:
    fontFamily: Arial
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  link:
    fontFamily: Arial
    fontSize: 12px
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0
  micro:
    fontFamily: Arial
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px
  lg: 10px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 48px

components:
  nav-bar:
    backgroundColor: "{colors.carbon}"
    textColor: "{colors.nav-gold}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    padding: "{spacing.sm}"
    height: 28px
  subnav-strip:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.none}"
    padding: "{spacing.xs}"
  logo-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.display}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs}"
  button-primary:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.carbon}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.xs}"
    padding: "{spacing.md}"
  button-primary-pressed:
    backgroundColor: "{colors.nav-gold}"
    textColor: "{colors.carbon}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.xs}"
    padding: "{spacing.md}"
  button-submit:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.xs}"
    padding: "{spacing.lg}"
  button-secondary:
    backgroundColor: "{colors.carbon}"
    textColor: "{colors.on-primary}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.none}"
    padding: "{spacing.md}"
  button-icon-arrow:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    size: 22px
  button-arrow-chip:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.xs}"
    padding: "{spacing.xs}"
    size: 18px
  search-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
    padding: "{spacing.xs}"
    height: 20px
  text-input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
    padding: "{spacing.xs}"
    height: 20px
  select-dropdown:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
    padding: "{spacing.xs}"
    height: 24px
  field-label:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.link}"
    rounded: "{rounded.none}"
    padding: "{spacing.xxs}"
  form-panel:
    backgroundColor: "{colors.platinum}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  dotted-divider:
    backgroundColor: "{colors.muted-indigo}"
    textColor: "{colors.muted-indigo}"
    rounded: "{rounded.none}"
    height: 1px
  hero-panel:
    backgroundColor: "{colors.lavender}"
    textColor: "{colors.surface}"
    typography: "{typography.display}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  section-label-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.none}"
    padding: "{spacing.sm}"
  news-row:
    backgroundColor: "{colors.platinum}"
    textColor: "{colors.ink-soft}"
    typography: "{typography.link}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  featured-tile:
    backgroundColor: "{colors.carbon}"
    textColor: "{colors.on-primary}"
    typography: "{typography.micro}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xxs}"
  poll-panel:
    backgroundColor: "{colors.periwinkle}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  radio-option:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.full}"
    size: 12px
  info-box:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  promo-card:
    backgroundColor: "{colors.lavender}"
    textColor: "{colors.ink}"
    typography: "{typography.display}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  system-tile:
    backgroundColor: "{colors.periwinkle}"
    textColor: "{colors.ink}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  link-row-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  calendar-widget:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.micro}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  left-rail-tab:
    backgroundColor: "{colors.carbon}"
    textColor: "{colors.canvas-soft}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.none}"
    padding: "{spacing.xs}"
  footer-bar:
    backgroundColor: "{colors.carbon}"
    textColor: "{colors.canvas-soft}"
    typography: "{typography.micro}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
  esrb-badge:
    backgroundColor: "{colors.amber}"
    textColor: "{colors.carbon}"
    typography: "{typography.micro}"
    rounded: "{rounded.xs}"
    padding: "{spacing.xxs}"
  esrb-rating-square:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.carbon}"
    typography: "{typography.ui-label}"
    rounded: "{rounded.xs}"
    size: 20px
  mascot-bubble:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.carbon}"
    typography: "{typography.micro}"
    rounded: "{rounded.lg}"
    padding: "{spacing.sm}"

  # ─── Examples (illustrative) — kit-mirror demonstration surfaces ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome with brand canvas-soft surface."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — polarity-flipped surface (dark fill + light text in light mode, light fill + dark text in dark mode)."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand primary as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono-caps eyebrow typography; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.ui-label}"
    bodyTypography: "{typography.body}"
    cellPadding: "{spacing.xs} {spacing.sm}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses feature-card chrome with text-input primitives inside."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.md}"
  ex-empty-state-card:
    description: "Empty-state illustration frame."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    captionTypography: "{typography.body}"
  ex-toast:
    description: "Toast notification surface — feature-card shape + medium shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body}"
---

# 童趣娱乐主义 · Nintendo.com (2001) Analysis

**定位**：Every UI region is a beveled metal plate in；Chamfered panel geometry on the largest；A carbon-navy command layer with

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | "#e60012" # Nintendo Red — racetrack logo, alert | racetrack logo wordmark and the brand's anchor hue |
| signal | #f68d1f" # Signal Orange — forward cues, submit, "Play It On | "go forward" color |
| amber | "#ecab37" # Amber — utility buttons, info-box tabs, badges | Utility energy |
| nav-gold | "#e48600" # Nav Gold — top-nav menu links | deeper orange-gold reserved exclusively for the primary… |
| canvas | "#7a8aba" # Periwinkle metallic — primary interface body | primary interface body |
| canvas-soft | "#9fbee7" # Pale Sky — secondary-nav strip, light inset panels |  |
| sky | "#9fbee7" # Pale Sky alias | secondary-nav strip and light inset panel fills |
| lavender | "#acace7" # Pale Lavender — home hero field | home hero field and side promo cards |
| ice | "#c0d5e6" # Pale Ice — news hero field | News hero panel field |
| periwinkle | "#8ba1d4" # Light Periwinkle — raised mid panels | Raised mid panels (poll panel, system tiles) |
| chrome-indigo | "#3d4f97" # Chrome Indigo — beveled borders, tab edges | beveled border / shadow line under every plate, and the leading… |
| muted-indigo | "#60619c" # Muted Indigo — inactive tabs, secondary chrome | Inactive tabs and recessed chrome |
| platinum | "#dedede" # Platinum Gray — list-row / inset content surface | list-row and inset content surface |
| surface | "#ffffff" # White — content cards, list-row highlight | Content cards, form fields, the logo pill, and list-row… |
| carbon | "#21242e" # Carbon Navy — nav bar, dark buttons, footer, ink |  |
| hairline | "#5a5f8c" # blended bevel divider |  |
| ink | "#21242e" # primary text on light | Primary text on light chrome, and the fill of the dark command… |
| ink-soft | "#3d4f97" # secondary text / chrome labels | Secondary text and small-caps chrome labels |
| on-primary | "#ffffff" # text on dark/red/orange chrome | Text on carbon, red, and orange chrome |
| systems-teal | "#206479" # Systems hero circuit-board cyan | Page-accent tint |
| games-red | "#a7282b" # Games F-1 racing hero | Page-accent tint |
| error | "#e60012" # validation / destructive (shares brand red) | Validation and destructive states reuse the brand red |

## 字体

字体族：Arial、Arial Black

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| nav-link | 13px | 700 | 1 | 0.5px | Primary nav menu words, uppercase |
| ui-label | 11px | 700 | 1.1 | 0.5px | Section header labels, panel titles, button text — uppercase |
| display | 44px | 900 | 1 | 0 | Hero box-art wordmarks (white, heavy outline + hard drop shadow) |
| hero-tagline | 15px | 700 | 1.3 | 0 | Hero supporting line ("Gorgeous graphics, great sound…") |
| body | 12px | 400 | 1.4 | 0 | Descriptions, poll text, info-box copy |
| link | 12px | 700 | 1.4 | 0 | News headline links, "Read More" |
| micro | 10px | 400 | 1.3 | 0 | Footer copyright, calendar cells, fine print |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px

- Base unit: 8px (8px)
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 48px
- Panels carry 12px interior padding (12px); larger content modules use 16px (16px). Inter-module gaps run 16–24px. The layout is deliberately dense
- Fixed-width canvas ~780–830px wide (a desktop-era fixed table layout, centered). No fluid scaling
- Dual nav bars: a carbon primary bar (logo + 5 section words + Code Bank / Game Finder utility chips) stacked over a periwinkle secondary strip (Parents, Customer Service, Corporate, Global, Privacy, Store, Contact).
- Body: a full-width hero panel, then a two-column split — a ~two-thirds content column of stacked panels (Official News list, Featured Sites 2×2 grid, etc.) beside a ~one-third right action rail (Login / Subscribe / Newsletter / Help buttons, an info box, a side promo card).

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | The default — nav bar, footer, most chrome plates (sharp / chamfered, not rounded) |
| xs | 2px | Utility buttons, form fields, badges |
| sm | 4px | Small panels, featured tiles, list rows |
| md | 6px | Content panels, hero panel |
| lg | 10px | Outer section panels, mascot bubble |
| full | 9999px | Logo racetrack pill, radio dots, circle-arrow badges |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Inset | Recessed into canvas; darker `"#3d4f97"    # Chrome Indigo — beveled borders, tab edges` top edge, lighter bottom edge | List rows, form fields, the canvas body itself |
| 1 — Plate | Flush panel; lighter top highlight, `"#3d4f97"    # Chrome Indigo — beveled borders, tab edges` shadow line beneath | Content panels, system tiles, info box |
| 2 — Raised chip | Beveled button with bright top edge + hard bottom shadow | Utility chips, Go/Submit buttons, nav tabs |
| 3 — Command slab | `"#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink` near-black with halftone texture, sits "above" the chrome | Top nav bar, right-rail buttons, footer |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | "#e48600"         # Nav Gold — top-nav menu links | 13px | 0px | 8px |  | Primary top navigation |
| subnav-strip | "#9fbee7"      # Pale Sky — secondary-nav strip, light inset panels | "#21242e"              # primary text on light | 11px | 0px | 4px |  | Secondary navigation |
| logo-pill | "#ffffff"          # White — content cards, list-row highlight | "#e60012"          # Nintendo Red — racetrack logo, alert | 44px | 9999px | 4px |  | Nintendo racetrack logo |
| button-primary | "#ecab37"            # Amber — utility buttons, info-box tabs, badges | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | 11px | 2px | 12px |  | Amber utility / Go chip |
| button-primary-pressed | "#e48600"         # Nav Gold — top-nav menu links | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | 11px | 2px | 12px |  | 按下态 |
| button-submit | #f68d1f"           # Signal Orange — forward cues, submit, "Play It On | "#ffffff"       # text on dark/red/orange chrome | 11px | 2px | 16px |  | Forward / Submit |
| button-secondary | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | "#ffffff"       # text on dark/red/orange chrome | 11px | 0px | 12px |  | Right-rail action button |
| button-icon-arrow | #f68d1f"           # Signal Orange — forward cues, submit, "Play It On | "#ffffff"       # text on dark/red/orange chrome |  | 9999px |  |  | Round forward arrow |
| button-arrow-chip | #f68d1f"           # Signal Orange — forward cues, submit, "Play It On | "#ffffff"       # text on dark/red/orange chrome |  | 2px | 4px |  | Headline chevron chip |
| search-field | "#ffffff"          # White — content cards, list-row highlight | "#21242e"              # primary text on light | 12px | 2px | 4px | 1px "#5a5f8c"         # blended bevel divider border | Masthead search input |
| text-input | "#ffffff"          # White — content cards, list-row highlight | "#21242e"              # primary text on light | 12px | 2px | 4px | 1px border | Generic text field |
| select-dropdown | "#ffffff"          # White — content cards, list-row highlight | "#21242e"              # primary text on light | 12px | 2px | 4px | 1px "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink border | Native select ("Click to choose") |
| field-label | "#ffffff"          # White — content cards, list-row highlight | "#21242e"              # primary text on light | 12px | 0px | 2px |  | Inline form label |
| form-panel | "#dedede"         # Platinum Gray — list-row / inset content surface | "#21242e"              # primary text on light | 12px | 6px | 16px |  | Form container (Login / Register) |
| dotted-divider | "#60619c"     # Muted Indigo — inactive tabs, secondary chrome | "#60619c"     # Muted Indigo — inactive tabs, secondary chrome |  | 0px | 1px |  | Dotted hairline rule |
| hero-panel | "#acace7"         # Pale Lavender — home hero field | "#ffffff"          # White — content cards, list-row highlight | 44px | 6px | 16px |  | Photographic hero plate |
| section-label-bar | "#7a8aba"           # Periwinkle metallic — primary interface body | "#21242e"              # primary text on light | 11px | 0px | 8px |  | Panel header |
| news-row | "#dedede"         # Platinum Gray — list-row / inset content surface | "#3d4f97"         # secondary text / chrome labels | 12px | 4px | 8px |  | Headline list row |
| featured-tile | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | "#ffffff"       # text on dark/red/orange chrome | 10px | 4px | 2px |  | Featured-site thumbnail |
| poll-panel | "#8ba1d4"       # Light Periwinkle — raised mid panels | "#21242e"              # primary text on light | 12px | 6px | 12px |  | Player's Poll module |
| radio-option | "#ffffff"          # White — content cards, list-row highlight | "#21242e"              # primary text on light | 12px | 9999px |  |  | Poll radio button |
| info-box | "#ffffff"          # White — content cards, list-row highlight | "#21242e"              # primary text on light | 12px | 4px | 12px |  | "What Is" explainer card |
| promo-card | "#acace7"         # Pale Lavender — home hero field | "#21242e"              # primary text on light | 44px | 4px | 12px |  | Side product promo |
| system-tile | "#8ba1d4"       # Light Periwinkle — raised mid panels | "#21242e"              # primary text on light | 11px | 4px | 8px |  | Hardware grid tile (Systems page) |
| link-row-card | "#ffffff"          # White — content cards, list-row highlight | "#21242e"              # primary text on light | 12px | 4px | 8px |  | Utility link card (Systems page) |
| calendar-widget | "#ffffff"          # White — content cards, list-row highlight | "#21242e"              # primary text on light | 10px | 4px | 8px |  | Month calendar (News page) |
| left-rail-tab | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | "#9fbee7"      # Pale Sky — secondary-nav strip, light inset panels | 11px | 0px | 4px |  | Rotated section tabs |
| footer-bar | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | "#9fbee7"      # Pale Sky — secondary-nav strip, light inset panels | 10px | 0px | 16px |  | Page footer |
| esrb-badge | "#ecab37"            # Amber — utility buttons, info-box tabs, badges | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | 10px | 2px | 2px |  | ESRB Privacy-Certified mark |
| esrb-rating-square | "#ffffff"          # White — content cards, list-row highlight | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | 11px | 2px |  |  | Game content-rating square |
| mascot-bubble | "#ffffff"          # White — content cards, list-row highlight | "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink | 10px | 10px | 8px |  | Mario welcome speech bubble |
| ex-pricing-tier | "#9fbee7"      # Pale Sky — secondary-nav strip, light inset panels | "#21242e"              # primary text on light |  | 10px | 12px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | "#21242e"              # primary text on light | "#ffffff"       # text on dark/red/orange chrome |  | 10px | 12px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | "#ffffff"          # White — content cards, list-row highlight |  |  | 10px | 12px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | "#ffffff"          # White — content cards, list-row highlight |  |  | 10px | 12px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | "#7a8aba"           # Periwinkle metallic — primary interface body |  |  | 4px | 8px 12px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | "#ffffff"          # White — content cards, list-row highlight |  |  | 10px | 12px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | "#ffffff"          # White — content cards, list-row highlight |  |  | 10px | 12px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | "#9fbee7"      # Pale Sky — secondary-nav strip, light inset panels |  |  | 10px | 24px |  | Empty-state illustration frame |
| ex-toast | "#ffffff"          # White — content cards, list-row highlight |  | 12px | 6px | 8px 12px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Build every region as a beveled plate: a "#7a8aba"           # Periwinkle metallic — primary interface body body with a brighter top edge and a…
- Reserve warm color for wayfinding only
- Keep structural labels uppercase Arial Bold with 0.5px tracking (11px)
- Render hero wordmarks as outlined + drop-shadowed 44px over full-bleed photographic…
- Use "#21242e"           # Carbon Navy — nav bar, dark buttons, footer, ink with halftone texture for the command layer (nav, right rail, footer) to…
- Let panels butt together with thin bevel seams; density is the intended texture
- Default corners to sharp/chamfered (0px); spend roundness only on the logo pill, radio…

## 禁止

- Don't soften every corner
- Don't introduce a soft blurred drop-shadow elevation language; depth here is hard bevels and…
- Don't let #f68d1f"           # Signal Orange — forward cues, submit, "Play It On and "#ecab37"            # Amber — utility buttons, info-box tabs, badges bleed into decorative use
- Don't add accent colors outside the page-tint heroes ("#206479"     # Systems hero circuit-board cyan, "#a7282b"        # Games F-1 racing hero)…
- Don't widen body copy or whitespace into an airy modern layout; the packed, fixed-canvas density is…
- Don't flatten the dual-nav structure (gold primary words over the pale secondary strip) into one bar
- Don't render hero or system wordmarks as flat text; without the outline + shadow they lose the…

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop (only) | ~780–830px fixed | The native, sole target — a fixed-width application-style layout |
| Narrow window | < 780px | Horizontal scroll (no reflow); the table layout does not collapse |

## 其他参数

- with the corners of the largest panels physically chamfered (cut at 45°) rather than rounded,
- below ~720px,
- featured-site and game tiles are fixed-pixel thumbnails (~95×60px) in a tight grid.
