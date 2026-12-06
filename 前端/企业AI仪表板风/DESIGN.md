---
version: alpha
name: Cohere-design-analysis
description: "企业AI仪表板风：浅色界面，画布 #ffffff，主色 #17171c，正文色 #212121，标题字体 CohereText，卡片圆角 22px。"

colors:
  primary: "#17171c"
  cohere-black: "#000000"
  ink: "#212121"
  deep-green: "#003c33"
  dark-navy: "#071829"
  canvas: "#ffffff"
  soft-stone: "#eeece7"
  pale-green: "#edfce9"
  pale-blue: "#f1f5ff"
  hairline: "#d9d9dd"
  border-light: "#e5e7eb"
  card-border: "#f2f2f2"
  muted: "#93939f"
  slate: "#75758a"
  body-muted: "#616161"
  action-blue: "#1863dc"
  focus-blue: "#4c6ee6"
  coral: "#ff7759"
  coral-soft: "#ffad9b"
  form-focus: "#9b60aa"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  error: "#b30000"

typography:
  hero-display:
    fontFamily: CohereText
    fontSize: 96px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -1.92px
  product-display:
    fontFamily: CohereText
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -1.44px
  section-display:
    fontFamily: Unica77 Cohere Web
    fontSize: 60px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -1.2px
  section-heading:
    fontFamily: Unica77 Cohere Web
    fontSize: 48px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.48px
  card-heading:
    fontFamily: Unica77 Cohere Web
    fontSize: 32px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.32px
  feature-heading:
    fontFamily: Unica77 Cohere Web
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0
  body-large:
    fontFamily: Unica77 Cohere Web
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  body:
    fontFamily: Unica77 Cohere Web
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: Unica77 Cohere Web
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.71
    letterSpacing: 0
  caption:
    fontFamily: Unica77 Cohere Web
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  mono-label:
    fontFamily: CohereMono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.28px
  micro:
    fontFamily: Unica77 Cohere Web
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 22px
  xl: 30px
  pill: 32px
  full: 9999px

spacing:
  xxs: 2px
  xs: 6px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 24px
  button-secondary:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
    padding: 8px 0
  button-pill-outline:
    backgroundColor: transparent
    textColor: "{colors.primary}"
    typography: "{typography.button}"
    rounded: "{rounded.xl}"
    padding: 6px 12px
  announcement-bar:
    backgroundColor: "{colors.cohere-black}"
    textColor: "{colors.on-dark}"
    typography: "{typography.micro}"
    height: 36px
  hero-photo-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
  agent-console-card:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.sm}"
    padding: 24px
  trust-logo-strip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
  capability-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
    padding: 24px
  dark-feature-band:
    backgroundColor: "{colors.deep-green}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: 80px
  product-card:
    backgroundColor: "{colors.soft-stone}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: 32px
  blog-filter-chip:
    backgroundColor: transparent
    textColor: "{colors.coral}"
    typography: "{typography.card-heading}"
    rounded: "{rounded.sm}"
    padding: 8px 14px
  research-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-large}"
  contact-form-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 32px
  footer-newsletter:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-dark}"
    typography: "{typography.micro}"
---

# 企业AI仪表板风 · Cohere-design-analysis

**定位**：Monumental display headlines with very；White editorial canvases interrupted by；Rounded media cards and product cards

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #17171c |  |
| cohere-black | #000000 |  |
| ink | #212121 |  |
| deep-green | #003c33 |  |
| dark-navy | #071829 |  |
| canvas | #ffffff |  |
| soft-stone | #eeece7 |  |
| pale-green | #edfce9 |  |
| pale-blue | #f1f5ff |  |
| hairline | #d9d9dd |  |
| border-light | #e5e7eb |  |
| card-border | #f2f2f2 |  |
| muted | #93939f |  |
| slate | #75758a |  |
| body-muted | #616161 |  |
| action-blue | #1863dc |  |
| focus-blue | #4c6ee6 |  |
| coral | #ff7759 |  |
| coral-soft | #ffad9b |  |
| form-focus | #9b60aa | 聚焦态 |
| on-primary | #ffffff | primary 上的文字 |
| on-dark | #ffffff | dark 上的文字 |
| error | #b30000 |  |

## 字体

字体族：CohereText、Unica77 Cohere Web、CohereMono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 96px | 400 | 1 | -1.92px |  |
| product-display | 72px | 400 | 1 | -1.44px |  |
| section-display | 60px | 400 | 1 | -1.2px |  |
| section-heading | 48px | 400 | 1.2 | -0.48px |  |
| card-heading | 32px | 400 | 1.2 | -0.32px |  |
| feature-heading | 24px | 400 | 1.3 | 0 |  |
| body-large | 18px | 400 | 1.4 | 0 |  |
| body | 16px | 400 | 1.5 | 0 |  |
| button | 14px | 500 | 1.71 | 0 |  |
| caption | 14px | 400 | 1.4 | 0 |  |
| mono-label | 14px | 400 | 1.4 | 0.28px |  |
| micro | 12px | 400 | 1.4 | 0 |  |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 6px / 8px / 12px / 16px / 24px / 32px / 80px

- Feature sections commonly use 3-column cards on desktop.
- Product pages alternate centered hero blocks, trust-logo strips, large single-feature bands, and 2- or 3-column card grids.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px |  |
| sm | 8px |  |
| md | 16px |  |
| lg | 22px |  |
| xl | 30px |  |
| pill | 32px |  |
| full | 9999px |  |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, white or dark field | Hero copy, research lists, editorial surfaces |
| Bordered | 1px `#d9d9dd`, `#e5e7eb`, or dark translucent rules | Research rows, forms, pale cards, footer inputs |
| Media Lift | Rounded image or video over contrasting section color | Hero photo cards, product videos, CTA imagery |
| Dark Product Field | Deep green or navy full-width band | Command, North, financial services, security sections |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #17171c | #ffffff | 14px | 32px | 12px 24px |  |  |
| button-secondary | transparent | #212121 | 16px | 4px | 8px 0 |  |  |
| button-pill-outline | transparent | #17171c | 14px | 30px | 6px 12px |  |  |
| announcement-bar | #000000 | #ffffff | 12px |  | 36px |  |  |
| hero-photo-card | #ffffff |  |  | 22px |  |  |  |
| agent-console-card | #17171c | #ffffff |  | 8px | 24px |  |  |
| trust-logo-strip | #ffffff | #212121 | 14px |  |  |  |  |
| capability-card | #ffffff | #212121 | 16px | 4px | 24px |  |  |
| dark-feature-band | #003c33 | #ffffff |  | 22px | 80px |  |  |
| product-card | #eeece7 | #212121 |  | 8px | 32px |  |  |
| blog-filter-chip | transparent | #ff7759 | 32px | 8px | 8px 14px |  |  |
| research-table | #ffffff | #212121 | 18px |  |  |  |  |
| contact-form-card | #ffffff | #212121 |  | 22px | 32px |  |  |
| footer-newsletter | #17171c | #ffffff | 12px |  |  |  |  |

## 必须

- Use white canvas as the default surface; introduce dark green or navy as full-width product bands
- Keep primary CTAs pill-shaped and near-black on light surfaces
- Use 22px radius on major media cards and placeholders
- Use coral for editorial taxonomy and small warm accents, not as the main CTA system
- Use monochrome trust logos with wide spacing
- Use thin-line geometric illustrations for research and capability icons
- Let photography and product mockups carry color, while the UI shell stays restrained

## 禁止

- Do not turn coral or blue into broad decorative surface colors
- Do not add heavy drop shadows to cards
- Do not make every section card-based; Cohere often uses unframed rows, rules, and open space
- Do not use rounded cards below 8px for major media
- Do not replace the display/body type split with one generic sans-serif voice
- Do not render undocumented interaction variants in documentation or previews
- Do not use saturated gradients as normal UI backgrounds; keep gradients media-led

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Small Mobile | <425px | Single-column cards, compact nav, reduced hero headline scale |
| Mobile | 425-640px | Hero media stacks, card grids become one column, form rows stack |
| Large Mobile | 640-768px | Wider one-column layouts with larger media cards |
| Tablet | 768-1024px | Two-column cards begin, nav spacing tightens |
| Desktop | 1024-1440px | Full nav, 3-column card grids, split hero compositions |
| Large Desktop | 1440-2560px | Wide containers and large empty vertical intervals |

- Nav collapses from full horizontal links to a compact mobile menu.
- Hero media moves from split cards to stacked cards.
- Product and capability grids collapse from 3 columns to 2 and then 1.
- Form fields collapse from paired rows to a single column.
- Research rows preserve their rule-separated structure but stack metadata below titles on smaller widths.

## 其他参数

- 10px,
