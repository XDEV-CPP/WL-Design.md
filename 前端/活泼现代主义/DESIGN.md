---
version: alpha
name: Figma-design-analysis
description: "活泼现代主义：浅色界面，画布 #ffffff，主色 #000000，正文色 #000000，标题字体 figmaSans，卡片圆角 24px。"

colors:
  primary: "#000000"
  on-primary: "#ffffff"
  ink: "#000000"
  canvas: "#ffffff"
  inverse-canvas: "#000000"
  inverse-ink: "#ffffff"
  on-inverse-soft: "#ffffff"
  hairline: "#e6e6e6"
  hairline-soft: "#f1f1f1"
  surface-soft: "#f7f7f5"
  block-lime: "#dceeb1"
  block-lilac: "#c5b0f4"
  block-cream: "#f4ecd6"
  block-pink: "#efd4d4"
  block-mint: "#c8e6cd"
  block-coral: "#f3c9b6"
  block-navy: "#1f1d3d"
  accent-magenta: "#ff3d8b"
  semantic-success: "#1ea64a"
  overlay-scrim: "#000000"

typography:
  display-xl:
    fontFamily: figmaSans
    fontSize: 86px
    fontWeight: 340
    lineHeight: 1.00
    letterSpacing: -1.72px
    fontFeature: kern
  display-lg:
    fontFamily: figmaSans
    fontSize: 64px
    fontWeight: 340
    lineHeight: 1.10
    letterSpacing: -0.96px
    fontFeature: kern
  headline:
    fontFamily: figmaSans
    fontSize: 26px
    fontWeight: 540
    lineHeight: 1.35
    letterSpacing: -0.26px
    fontFeature: kern
  subhead:
    fontFamily: figmaSans
    fontSize: 26px
    fontWeight: 340
    lineHeight: 1.35
    letterSpacing: -0.26px
    fontFeature: kern
  card-title:
    fontFamily: figmaSans
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.45
    letterSpacing: 0
    fontFeature: kern
  body-lg:
    fontFamily: figmaSans
    fontSize: 20px
    fontWeight: 330
    lineHeight: 1.40
    letterSpacing: -0.14px
    fontFeature: kern
  body:
    fontFamily: figmaSans
    fontSize: 18px
    fontWeight: 320
    lineHeight: 1.45
    letterSpacing: -0.26px
    fontFeature: kern
  body-sm:
    fontFamily: figmaSans
    fontSize: 16px
    fontWeight: 330
    lineHeight: 1.45
    letterSpacing: -0.14px
    fontFeature: kern
  link:
    fontFamily: figmaSans
    fontSize: 20px
    fontWeight: 480
    lineHeight: 1.40
    letterSpacing: -0.10px
    fontFeature: kern
  button:
    fontFamily: figmaSans
    fontSize: 20px
    fontWeight: 480
    lineHeight: 1.40
    letterSpacing: -0.10px
    fontFeature: kern
  eyebrow:
    fontFamily: figmaMono
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.30
    letterSpacing: 0.54px
    fontFeature: kern
  caption:
    fontFamily: figmaMono
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.00
    letterSpacing: 0.60px
    fontFeature: kern

rounded:
  xs: 2px
  sm: 6px
  md: 8px
  lg: 24px
  xl: 32px
  pill: 50px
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
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 10px 20px
  button-primary-pressed:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 8px 18px 10px
  button-tertiary-text:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.link}"
    rounded: "{rounded.full}"
    padding: 8px 12px
  button-icon-circular:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    size: 40px
  button-icon-circular-inverse:
    backgroundColor: "{colors.on-inverse-soft}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    size: 40px
  button-magenta-promo:
    backgroundColor: "{colors.accent-magenta}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 10px 18px
  pricing-tab-default:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 8px 18px
  pricing-tab-selected:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 8px 18px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 12px 14px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 12px 14px
  pricing-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-card-feature-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
  color-block-section:
    backgroundColor: "{colors.block-lime}"
    textColor: "{colors.ink}"
    typography: "{typography.subhead}"
    rounded: "{rounded.lg}"
    padding: 48px
  color-block-section-lilac:
    backgroundColor: "{colors.block-lilac}"
    textColor: "{colors.ink}"
    typography: "{typography.subhead}"
    rounded: "{rounded.lg}"
    padding: 48px
  color-block-section-navy:
    backgroundColor: "{colors.block-navy}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.subhead}"
    rounded: "{rounded.lg}"
    padding: 48px
  promo-banner-lilac:
    backgroundColor: "{colors.block-lilac}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 16px 24px
  template-card:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 16px
  feature-illustration-tile:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.eyebrow}"
    rounded: "{rounded.md}"
    padding: 24px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    height: 56px
  marquee-strip:
    backgroundColor: "{colors.inverse-canvas}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    height: 36px
  comparison-checkmark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.semantic-success}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    size: 16px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 64px 32px
---

# 活泼现代主义 · Figma-design-analysis

**定位**：Monochrome system core: #000000；Oversized pastel color-block sections；Pill is the only button shape

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 | system primary |
| on-primary | #ffffff | Inverse text on black surfaces; also the canvas color used as… |
| ink | #000000 | All headline, body, and caption type on light surfaces |
| canvas | #ffffff | Default page background and the body of every white card |
| inverse-canvas | #000000 | Footer, marquee strip, and a subset of "ship products"-style… |
| inverse-ink | #ffffff | Type on inverse-canvas surfaces (footer, marquee strip, navy… |
| on-inverse-soft | #ffffff | White used at ~16% opacity for circular icon-button surfaces… |
| hairline | #e6e6e6 | 1px borders on form inputs, pricing cards, and table dividers |
| hairline-soft | #f1f1f1 | comparison-table row separators and footer column rules |
| surface-soft | #f7f7f5 | Off-white tile background used for icon buttons, template… |
| block-lime | #dceeb1 | signature systems / FAQ / contact-form color block |
| block-lilac | #c5b0f4 | Hero block on /design/; also the inline Release Notes promo… |
| block-cream | #f4ecd6 | Soft warm background |
| block-pink | #efd4d4 | FigJam pastel section |
| block-mint | #c8e6cd | FigJam pastel section |
| block-coral | #f3c9b6 | "Ship products" coral story block on home |
| block-navy | #1f1d3d | only place dark surfaces appear above the footer |
| accent-magenta | #ff3d8b | single saturated CTA pink reserved for promotional inline… |
| semantic-success | #1ea64a | Comparison-table checkmarks on pricing |
| overlay-scrim | #000000 | Black used at ~60% opacity behind modal / video-overlay… |

## 字体

字体族：figmaSans、figmaMono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 86px | 340 | 1.0 | -1.72px | Hero headlines (home, FigJam) |
| display-lg | 64px | 340 | 1.1 | -0.96px | Section opener headlines |
| headline | 26px | 540 | 1.35 | -0.26px | Story-block titles inside color blocks |
| subhead | 26px | 340 | 1.35 | -0.26px | Long-form intro paragraphs that sit at near-headline scale |
| card-title | 24px | 700 | 1.45 | 0 | Pricing-tier titles, feature card titles |
| body-lg | 20px | 330 | 1.4 | -0.14px | Lead body copy on hero, contact form labels |
| body | 18px | 320 | 1.45 | -0.26px | Default body |
| body-sm | 16px | 330 | 1.45 | -0.14px | Card body, footer link list |
| link | 20px | 480 | 1.4 | -0.10px | Inline link emphasis |
| button | 20px | 480 | 1.4 | -0.10px | All pill buttons, primary and secondary |
| eyebrow | 18px | 400 | 1.3 | 0.54px | figmaMono uppercase section eyebrows |
| caption | 12px | 400 | 1.0 | 0.60px | figmaMono uppercase captions, footer column heads |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1px / 4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 8px.
- Section interior padding: 48px (48px) on color-block sections.
- Card interior padding: 24px (24px) on pricing cards and template tiles.
- Form input padding: 12px vertical · 14px horizontal.
- Button padding: 8px vertical · 24px horizontal for pill buttons (the asymmetric 8px 18px 10px extracted on button-secondary nudges the type optically inside the pill).
- Universal rhythm constant: 96px (96px)
- Max content width sits around 1280px (one of the explicit breakpoints), with side gutters that scale from 48px on desktop down to 24px on mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 2px | Anchor / link decoration corners |
| sm | 6px | Small chips, sub-nav tabs |
| md | 8px | Form inputs, list items, image frames |
| lg | 24px | Pricing cards, color-block sections, large image containers |
| xl | 32px | Hero feature panels, oversized callouts |
| pill | 50px | All text CTAs (primary, secondary, tab toggles) |
| full | 9999px | Circular icon buttons, comparison-table checkmark glyphs |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow, no border | Default for color-block sections, inverse-canvas footer, hero |
| 1 (hairline) | 1px `#e6e6e6` border on `#ffffff` | Pricing cards, form inputs, comparison table cells |
| 2 (soft elevation) | Subtle drop shadow approx 0 4px 16px rgba(0,0,0,0.06) | Floating template tiles, dropdown menus |
| 3 (modal) | Stronger shadow + `#000000` behind | Video / image lightbox overlays |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 | #ffffff | 20px | 50px | 10px 20px |  | The black "Get started for free" pill that appears in the top nav… |
| button-primary-pressed | #000000 | #ffffff | 20px | 50px |  |  | 按下态 |
| button-secondary | #ffffff | #000000 | 20px | 50px | 8px 18px 10px | 无边框 | Used for tertiary navigation actions ("Contact sales") and as the… |
| button-tertiary-text | #ffffff | #000000 | 20px | 9999px | 8px 12px |  | Plain text link styled as a button hit target inside top nav and… |
| button-icon-circular | #f7f7f5 | #000000 | 20px | 9999px |  |  | 40px circular icon button used for carousel controls, social links… |
| button-icon-circular-inverse | #ffffff | #ffffff | 20px | 9999px |  |  | Same shape, used on inverse-canvas / dark color blocks |
| button-magenta-promo | #ff3d8b | #ffffff | 20px | 50px | 10px 18px |  | Saturated pink pill used only inside promotional surfaces such as the… |
| pricing-tab-default | #ffffff | #000000 | 20px | 50px | 8px 18px |  | 默认态 |
| pricing-tab-selected | #000000 | #ffffff | 20px | 50px | 8px 18px |  | 选中态 |
| text-input | #ffffff | #000000 | 18px | 8px | 12px 14px |  | 输入框 |
| text-input-focused | #ffffff | #000000 | 18px | 8px | 12px 14px |  | 聚焦态 |
| pricing-card | #ffffff | #000000 | 18px | 24px | 24px |  | Each tier on `/pricing/` |
| pricing-card-feature-row | #ffffff | #000000 | 16px | 2px |  |  | Single row inside the comparison table |
| color-block-section | #dceeb1 | #000000 | 26px | 24px | 48px |  | lime ground for "systems" stories (home), pricing FAQ, and the… |
| color-block-section-lilac | #c5b0f4 | #000000 | 26px | 24px | 48px |  | lavender ground for `/design/` hero and FigJam highlight sections |
| color-block-section-navy | #1f1d3d | #ffffff | 26px | 24px | 48px |  | deep indigo ground for the home "Ship products" story block |
| promo-banner-lilac | #c5b0f4 | #000000 | 16px | 8px | 16px 24px |  | The Release Notes / "Save your spot" inline banner that floats above… |
| template-card | #f7f7f5 | #000000 | 16px | 8px | 16px |  | Thumbnail tile in the home "Explore what people are making" grid and… |
| feature-illustration-tile | #f7f7f5 | #000000 | 18px | 8px | 24px |  | Larger composition tile that holds a product UI mock or pastel… |
| top-nav | #ffffff | #000000 | 16px | 2px | 56px |  | Sticky white bar with logo, primary nav links, sign-in link, and the… |
| marquee-strip | #000000 | #ffffff | 16px | 2px | 36px |  | Thin black ribbon directly under the nav that scrolls through… |
| comparison-checkmark | #ffffff | #1ea64a | 16px | 9999px |  |  | Green check used in the pricing comparison matrix |
| footer | #ffffff | #000000 | 12px | 2px | 64px 32px |  | Dense link grid on white canvas with the wordmark "Figma" set in… |

## 必须

- Reserve #000000 for genuine primary CTAs and selected states (e.g., pricing-tab-selected)
- When introducing a story section, choose one color block from the {colors.block-*} family and let…
- Keep type in figmaSans at variable weights
- Use figmaMono only for eyebrows and captions, always uppercase, with the documented positive…
- Compose every CTA as a pill (50px) and every icon button as a circle (9999px)
- Allow the page to return to white canvas between every two color blocks so each block reads as…
- Pair button-primary and button-secondary whenever a section needs both a primary action and a sales…

## 禁止

- Don't introduce mid-gray text
- Don't add drop shadows to color-block sections
- Don't introduce new accent colors outside the documented {colors.block-*} palette and…
- Don't combine more than one color block visible inside a single viewport
- Don't square off CTAs
- Don't put figmaMono in body copy
- Don't replace the pricing-tab-selected black fill with a colored tab; the brand pattern is…

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| 4k | 1920px | Max content width holds at 1280px; gutters expand |
| Desktop-XL | 1440px | Default desktop layout |
| Desktop | 1400px | Comparison table column widths normalize |
| Desktop-S | 1280px | Pricing 4-up tier grid maintained |
| Tablet | 960px | Pricing collapses 4-up → 2-up; nav becomes hamburger |
| Mobile-L | 768px | Color-block sections become full-bleed (no rounded corners on edges) |
| Mobile | 560px | Display-xl reduces from 86px to ~48px; pill CTAs go full-width |
| Mobile-XS | 559px | Two-column footer collapses to single column |

- Nav: desktop horizontal nav with two right-anchored pills collapses to a hamburger overlay below 960px. The two pills (Contact sales, Get started for free) stay visible on the bar above 560px and stack in the overlay below.
- Pricing tier grid: 4-up → 2-up at 960px → 1-up below 768px. The pill toggle stays horizontal and scrolls horizontally if needed below 560px.
- Color-block sections: above 768px the section keeps 48px of canvas around it so the rounded corners read; below 768px the corners are removed and the block bleeds to viewport edge for a poster effect.
- Comparison table: below 960px the matrix collapses into per-tier accordions to avoid horizontal scroll.

## 其他参数

- button-secondary) maintain a minimum 44px tap height across all viewports — achieved by combining 20px
