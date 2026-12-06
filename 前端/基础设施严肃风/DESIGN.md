---
version: alpha
name: HashiCorp-design-analysis
description: "基础设施严肃风：深色界面，画布 #000000，主色 #000000，正文色 #ffffff，标题字体 hashicorpSans，卡片圆角 12px。"

colors:
  primary: "#000000"
  on-primary: "#ffffff"
  accent-blue: "#2b89ff"
  ink: "#ffffff"
  ink-muted: "#b2b6bd"
  ink-subtle: "#656a76"
  canvas: "#000000"
  surface-1: "#15181e"
  surface-2: "#1f232b"
  surface-3: "#3b3d45"
  hairline: "#3b3d45"
  hairline-soft: "#252830"
  inverse-canvas: "#ffffff"
  inverse-ink: "#000000"
  product-terraform: "#7b42bc"
  product-terraform-bright: "#911ced"
  product-vault: "#ffcf25"
  product-consul: "#e62b1e"
  product-waypoint: "#14c6cb"
  product-waypoint-deep: "#12b6bb"
  product-vagrant: "#1868f2"
  product-nomad: "#00ca8e"
  product-boundary: "#f24c53"
  amber-100: "#fbeabf"
  amber-200: "#bb5a00"
  blue-7: "#101a59"
  semantic-success: "#00ca8e"
  semantic-warning: "#ffcf25"
  semantic-error: "#e62b1e"
  semantic-visited: "#a737ff"

typography:
  display-xl:
    fontFamily: hashicorpSans
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.17
    letterSpacing: -2.5px
  display-lg:
    fontFamily: hashicorpSans
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.18
    letterSpacing: -1.6px
  display-md:
    fontFamily: hashicorpSans
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.19
    letterSpacing: -1.0px
  headline:
    fontFamily: hashicorpSans
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.21
    letterSpacing: -0.6px
  card-title:
    fontFamily: hashicorpSans
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.18
    letterSpacing: -0.4px
  subhead:
    fontFamily: hashicorpSans
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: -0.2px
  body-lg:
    fontFamily: hashicorpSans
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.69
    letterSpacing: 0
  body:
    fontFamily: hashicorpSans
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.50
    letterSpacing: 0
  body-sm:
    fontFamily: hashicorpSans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.71
    letterSpacing: 0
  caption:
    fontFamily: hashicorpSans
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.38
    letterSpacing: 0.2px
  button:
    fontFamily: hashicorpSans
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.29
    letterSpacing: 0
  eyebrow:
    fontFamily: hashicorpSans
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.23
    letterSpacing: 0.6px

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 24px
  pill: 9999px
  full: 9999px

spacing:
  hair: 1px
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
    backgroundColor: "{colors.inverse-canvas}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  button-primary-pressed:
    backgroundColor: "{colors.inverse-canvas}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  button-tertiary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  button-product-terraform:
    backgroundColor: "{colors.product-terraform}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  button-product-vault:
    backgroundColor: "{colors.product-vault}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  button-product-waypoint:
    backgroundColor: "{colors.product-waypoint}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
  product-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  product-card-terraform:
    backgroundColor: "{colors.product-terraform}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  product-card-vault:
    backgroundColor: "{colors.product-vault}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  product-card-waypoint:
    backgroundColor: "{colors.product-waypoint}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  feature-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-card-featured:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 32px
  resource-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: 16px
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
  product-pill:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    height: 64px
  comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
  cta-banner:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.subhead}"
    rounded: "{rounded.xxl}"
    padding: 48px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 64px 32px
---

# 基础设施严肃风 · HashiCorp-design-analysis

**定位**：Black-canvas marketing system:；Per-product color identity: Terraform；Display headlines run hashicorpSans 600/700

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 | system primary surface |
| on-primary | #ffffff | Inverse text on black; canvas of button-primary |
| accent-blue | #2b89ff | Hyperlinks across the marketing surface |
| ink | #ffffff | All headline and emphasized body type |
| ink-muted | #b2b6bd | meta info, footer columns |
| ink-subtle | #656a76 | form helper text, timestamps, footnotes |
| canvas | #000000 | Default page background |
| surface-1 | #15181e | feature cards, pricing cards, resource tiles |
| surface-2 | #1f232b | featured pricing card, secondary buttons, hovered product chrome |
| surface-3 | #3b3d45 | small chips, badges, sub-nav backgrounds |
| hairline | #3b3d45 | 1px borders on cards and dividers |
| hairline-soft | #252830 | comparison-table rows |
| inverse-canvas | #ffffff | used as the surface of button-primary only |
| inverse-ink | #000000 | 反色区域 |
| product-terraform | #7b42bc | Terraform sections, terraform CTAs, the violet 3D cube on the… |
| product-terraform-bright | #911ced | link emphasis on Terraform pages |
| product-vault | #ffcf25 | Vault sections and CTAs |
| product-consul | #e62b1e | Consul sections |
| product-waypoint | #14c6cb | Waypoint sections, deep variant #12b6bb… |
| product-waypoint-deep | #12b6bb |  |
| product-vagrant | #1868f2 | Vagrant sections |
| product-nomad | #00ca8e | Nomad sections |
| product-boundary | #f24c53 | Boundary sections |
| amber-100 | #fbeabf | Soft warm highlight |
| amber-200 | #bb5a00 | Saturated amber for caution badges |
| blue-7 | #101a59 | Deep navy used in unified-core gradients |
| semantic-success | #00ca8e | Positive states (also reused as Nomad green) |
| semantic-warning | #ffcf25 | Warning states (also Vault yellow) |
| semantic-error | #e62b1e | Error states (also Consul red) |
| semantic-visited | #a737ff | Visited-link state |

## 字体

字体族：hashicorpSans

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 80px | 700 | 1.17 | -2.5px | Largest hero headline |
| display-lg | 56px | 700 | 1.18 | -1.6px | Section opener headlines |
| display-md | 40px | 600 | 1.19 | -1.0px | Sub-section headlines |
| headline | 28px | 600 | 1.21 | -0.6px | Pricing tier titles, CTA banner heading |
| card-title | 22px | 600 | 1.18 | -0.4px | Feature card title |
| subhead | 20px | 600 | 1.35 | -0.2px | Long-form intro paragraphs |
| body-lg | 18px | 500 | 1.69 | 0 | Hero subhead, lead body |
| body | 16px | 500 | 1.5 | 0 | Default body |
| body-sm | 14px | 500 | 1.71 | 0 | Card body, footer columns |
| caption | 13px | 500 | 1.38 | 0.2px | Meta, comparison cell labels |
| button | 14px | 600 | 1.29 | 0 | Pill / square CTA buttons |
| eyebrow | 12px | 600 | 1.23 | 0.6px | Uppercase section eyebrows |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1px / 4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 8px (the primary increments are 4 / 8 / 12 / 16 / 24 / 32 / 48).
- Card interior padding: 24px on product cards; 32px on pricing cards; 48px on CTA banners.
- Button padding: 10px vertical · 18px horizontal on button-primary.
- Universal rhythm constant: 96px (96px) vertical gap between major sections.
- Max content width sits around 1280px with side gutters scaling from 48px on desktop down to 24px on mobile.
- Product card grids are 3-up on desktop, 2-up at tablet, 1-up on mobile.
- Pricing tier grid is 3-up across desktop; comparison table beneath uses fixed-width left column.
- Resource directory (PDF library) uses 4-up dense thumbnail grid.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Small chips / badges |
| sm | 6px | Inline tag |
| md | 8px | All CTA buttons, form inputs, list items |
| lg | 12px | Feature cards, product cards, pricing cards |
| xl | 16px | Large illustrative tiles |
| xxl | 24px | CTA banner panels |
| pill | 9999px | Eyebrow-style product pills (small chips) |
| full | 9999px | Avatar circles (rare on marketing) |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow, no border | Canvas-mounted display type, hero, footer |
| 1 (charcoal lift) | `#15181e` background + 1px `rgba(178,182,189,0.1)` border | Default cards, resource tiles, pricing cards |
| 2 (surface-2 lift) | `#1f232b` background + 1px `#3b3d45` border | Featured pricing card, hovered cards, sub-nav |
| 3 (product chromatic) | Per-product accent color background — Terraform purple, Vault yellow, Waypoint cyan | Product showcase cards |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #ffffff | #000000 | 14px | 8px | 10px 18px |  | Used as primary CTA on all pages |
| button-primary-pressed | #ffffff | #000000 | 14px | 8px |  |  | 按下态 |
| button-secondary | #1f232b | #ffffff | 14px | 8px | 10px 18px |  | Secondary CTA, "Read docs" / "Talk to sales" |
| button-tertiary | #000000 | #ffffff | 14px | 8px | 10px 18px |  | Bare ghost button on canvas with text-only treatment |
| button-product-terraform | #7b42bc | #ffffff | 14px | 8px | 10px 18px |  | Terraform-tinted CTA on Terraform pages |
| button-product-vault | #ffcf25 | #000000 | 14px | 8px | 10px 18px |  | Vault-yellow CTA |
| button-product-waypoint | #14c6cb | #000000 | 14px | 8px | 10px 18px |  | Waypoint-cyan CTA |
| product-card | #15181e | #ffffff | 16px | 12px | 24px |  | Default product showcase card — surface-1 charcoal |
| product-card-terraform | #7b42bc | #ffffff | 16px | 12px | 24px |  | Product card with Terraform purple ground (used as identity surface… |
| product-card-vault | #ffcf25 | #000000 | 16px | 12px | 24px |  | Vault-yellow ground |
| product-card-waypoint | #14c6cb | #000000 | 16px | 12px | 24px |  | Waypoint-cyan ground |
| feature-card | #15181e | #ffffff | 16px | 12px | 24px |  | Generic feature highlight on surface-1 |
| pricing-card | #15181e | #ffffff | 16px | 12px | 32px |  | Pricing tier on `/en/pricing` |
| pricing-card-featured | #1f232b | #ffffff | 16px | 12px | 32px |  | Recommended tier (visually emphasized via surface lift) |
| resource-card | #15181e | #ffffff | 14px | 12px | 16px |  | PDF / whitepaper / guide tile in the resources directory |
| text-input | #15181e | #ffffff | 16px | 8px | 10px 14px |  | 输入框 |
| text-input-focused | #15181e | #ffffff | 16px | 8px | 10px 14px |  | 聚焦态 |
| product-pill | #15181e | #b2b6bd | 13px | 9999px | 4px 10px |  | Small product-name chip used above hero headlines and on resource… |
| top-nav | #000000 | #ffffff | 14px | 4px | 64px |  | Sticky black bar with HashiCorp logomark left, primary nav links… |
| comparison-row | #000000 | #b2b6bd | 14px | 4px |  |  | Single row inside the pricing comparison table |
| cta-banner | #15181e | #ffffff | 20px | 24px | 48px |  | Large rounded panel used at the bottom of long-form pages with a… |
| footer | #000000 | #b2b6bd | 13px | 4px | 64px 32px |  | Dense link grid on `#000000` with the wordmark at left and… |

## 必须

- Reserve #000000 (black) and #15181e (charcoal) as the system's two anchor…
- When introducing a section about a specific HashiCorp product, use that product's…
- Use 8px on CTA buttons; HashiCorp's brand reads as engineered, not consumer
- Pair tight display line-heights (1.17–1.21) with relaxed body line-heights (1.50–1.71)
- Use the eyebrow typography (12px, uppercase, 0.6px tracking) above every meaningful…
- Use surface lift (canvas → surface-1 → surface-2) to express hierarchy on dark
- Reserve product-chromatic cards for product identity; keep generic feature cards on…

## 禁止

- Don't ship a light-mode marketing page
- Don't introduce mid-tone gray text outside the documented ink / ink-muted / ink-subtle set
- Don't square off CTA corners
- Don't use a product accent color for a CTA on a page that isn't about that product
- Don't combine multiple product accents in the same viewport
- Don't add drop shadows on dark; surface lift carries elevation
- Don't replace hashicorpSans with a display-only sans for headlines and a different family for body

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop-XL | 1440px | Default desktop layout |
| Desktop | 1280px | Pricing 3-up grid maintained |
| Tablet | 1024px | Product card grid 3-up → 2-up |
| Mobile-Lg | 768px | Pricing comparison becomes per-tier accordion; nav becomes hamburger |
| Mobile | 480px | Single-column everything; display-xl scales 80px → ~36px |

- Nav: horizontal nav with right-anchored CTAs collapses to a hamburger overlay below 768px. The primary CTA stays visible on the bar.
- Product card grid: 3-up → 2-up at 1024px → 1-up below 768px.
- Pricing comparison table: collapses into per-tier accordions below 768px to avoid horizontal scroll.
- Display type: 80px scales toward 40px on mobile while preserving the negative-tracking percentage.

## 其他参数

- Hierarchy is carried by weight (500 body / 600 emphasis / 700 display) and by a deliberate line-height contrast (tight
- Don't square off CTA corners — use 8px, not 0px.
- Form inputs hold ≥44px tap target on touch viewports.
