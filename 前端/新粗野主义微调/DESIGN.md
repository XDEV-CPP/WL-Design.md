---
version: alpha
name: Notion-design-analysis
description: "新粗野主义微调：浅色界面，画布 #ffffff，主色 #5645d4，正文色 #1a1a1a，标题字体 Notion Sans，卡片圆角 12px。"

colors:
  primary: "#5645d4"
  primary-pressed: "#4534b3"
  primary-deep: "#3a2a99"
  on-primary: "#ffffff"
  brand-navy: "#0a1530"
  brand-navy-deep: "#070f24"
  brand-navy-mid: "#1a2a52"
  link-blue: "#0075de"
  link-blue-pressed: "#005bab"
  brand-orange: "#dd5b00"
  brand-orange-deep: "#793400"
  brand-pink: "#ff64c8"
  brand-pink-deep: "#a02e6d"
  brand-purple: "#7b3ff2"
  brand-purple-300: "#d6b6f6"
  brand-purple-800: "#391c57"
  brand-teal: "#2a9d99"
  brand-green: "#1aae39"
  brand-yellow: "#f5d75e"
  brand-brown: "#523410"
  card-tint-peach: "#ffe8d4"
  card-tint-rose: "#fde0ec"
  card-tint-mint: "#d9f3e1"
  card-tint-lavender: "#e6e0f5"
  card-tint-sky: "#dcecfa"
  card-tint-yellow: "#fef7d6"
  card-tint-yellow-bold: "#f9e79f"
  card-tint-cream: "#f8f5e8"
  card-tint-gray: "#f0eeec"
  canvas: "#ffffff"
  surface: "#f6f5f4"
  surface-soft: "#fafaf9"
  hairline: "#e5e3df"
  hairline-soft: "#ede9e4"
  hairline-strong: "#c8c4be"
  ink-deep: "#000000"
  ink: "#1a1a1a"
  charcoal: "#37352f"
  slate: "#5d5b54"
  steel: "#787671"
  stone: "#a4a097"
  muted: "#bbb8b1"
  on-dark: "#ffffff"
  on-dark-muted: "#a4a097"
  semantic-success: "#1aae39"
  semantic-warning: "#dd5b00"
  semantic-error: "#e03131"

typography:
  hero-display:
    fontFamily: Notion Sans
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -2px
  display-lg:
    fontFamily: Notion Sans
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.10
    letterSpacing: -1px
  heading-1:
    fontFamily: Notion Sans
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.5px
  heading-2:
    fontFamily: Notion Sans
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.20
    letterSpacing: -0.5px
  heading-3:
    fontFamily: Notion Sans
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
  heading-4:
    fontFamily: Notion Sans
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.30
  heading-5:
    fontFamily: Notion Sans
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.40
  subtitle:
    fontFamily: Notion Sans
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.50
  body-md:
    fontFamily: Notion Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  body-md-medium:
    fontFamily: Notion Sans
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.55
  body-sm:
    fontFamily: Notion Sans
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
  body-sm-medium:
    fontFamily: Notion Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.50
  caption:
    fontFamily: Notion Sans
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.40
  caption-bold:
    fontFamily: Notion Sans
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.40
  micro:
    fontFamily: Notion Sans
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.40
  micro-uppercase:
    fontFamily: Notion Sans
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.40
    letterSpacing: 1px
  button-md:
    fontFamily: Notion Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.30

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 20px
  xxxl: 24px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  xxxl: 40px
  section-sm: 48px
  section: 64px
  section-lg: 96px
  hero: 120px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 18px"
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
  button-primary-disabled:
    backgroundColor: "{colors.hairline}"
    textColor: "{colors.muted}"
  button-dark:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 18px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 18px"
    border: "1px solid {colors.hairline-strong}"
  button-on-dark:
    backgroundColor: "{colors.on-dark}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 18px"
  button-secondary-on-dark:
    backgroundColor: "transparent"
    textColor: "{colors.on-dark}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: "10px 18px"
    border: "1px solid {colors.on-dark-muted}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: "8px 12px"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.link-blue}"
    typography: "{typography.body-sm-medium}"
    padding: "0"
  card-base:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  card-feature:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  card-feature-yellow-bold:
    backgroundColor: "{colors.card-tint-yellow-bold}"
    textColor: "{colors.charcoal}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-feature-peach:
    backgroundColor: "{colors.card-tint-peach}"
    textColor: "{colors.charcoal}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-feature-rose:
    backgroundColor: "{colors.card-tint-rose}"
    textColor: "{colors.charcoal}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-feature-mint:
    backgroundColor: "{colors.card-tint-mint}"
    textColor: "{colors.charcoal}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-feature-sky:
    backgroundColor: "{colors.card-tint-sky}"
    textColor: "{colors.charcoal}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-feature-lavender:
    backgroundColor: "{colors.card-tint-lavender}"
    textColor: "{colors.charcoal}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-feature-yellow:
    backgroundColor: "{colors.card-tint-yellow}"
    textColor: "{colors.charcoal}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-feature-cream:
    backgroundColor: "{colors.card-tint-cream}"
    textColor: "{colors.charcoal}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
  card-agent-tile:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  card-template:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
    border: "1px solid {colors.hairline}"
  card-startup-perk:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    border: "1px solid {colors.hairline}"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  pricing-card-featured:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "2px solid {colors.primary}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    border: "1px solid {colors.hairline-strong}"
    height: 44px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    border: "2px solid {colors.primary}"
  search-pill:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.steel}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    height: 44px
    border: "1px solid {colors.hairline}"
  pill-tab:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm-medium}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.md}"
    border: "1px solid {colors.hairline}"
  pill-tab-active:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.full}"
    border: "1px solid {colors.ink-deep}"
  segmented-tab:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.md}"
    border: "0 0 2px transparent solid"
  segmented-tab-active:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
    border: "0 0 2px {colors.ink} solid"
  badge-purple:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-pink:
    backgroundColor: "{colors.brand-pink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-orange:
    backgroundColor: "{colors.brand-orange}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  badge-tag-purple:
    backgroundColor: "{colors.card-tint-lavender}"
    textColor: "{colors.brand-purple-800}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  badge-tag-orange:
    backgroundColor: "{colors.card-tint-peach}"
    textColor: "{colors.brand-orange-deep}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  badge-tag-green:
    backgroundColor: "{colors.card-tint-mint}"
    textColor: "{colors.brand-green}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  badge-popular:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  promo-banner:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-medium}"
    padding: "{spacing.sm} {spacing.md}"
  hero-band-dark:
    backgroundColor: "{colors.brand-navy}"
    textColor: "{colors.on-dark}"
    rounded: "0"
    padding: "{spacing.hero}"
  workspace-mockup-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "0"
    border: "1px solid {colors.hairline}"
    shadow: "rgba(15, 15, 15, 0.2) 0px 24px 48px -8px"
  cta-banner-light:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "{spacing.section}"
  comparison-table:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    border: "1px solid {colors.hairline}"
  comparison-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    padding: "{spacing.md} {spacing.lg}"
    border: "0 0 1px {colors.hairline-soft} solid"
  testimonial-card:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    border: "1px solid {colors.hairline}"
  logo-wall-item:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-md-medium}"
    padding: "{spacing.lg}"
  faq-accordion-item:
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
    border: "0 0 1px {colors.hairline} solid"
  stat-row:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "{spacing.section-sm}"
  footer-region:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.charcoal}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section} {spacing.xxl}"
    border: "1px solid {colors.hairline}"
  footer-link:
    backgroundColor: "transparent"
    textColor: "{colors.steel}"
    typography: "{typography.body-sm}"
    padding: "{spacing.xxs} 0"
---

# 新粗野主义微调 · Notion-design-analysis

**定位**：Deep navy hero band with scattered；Signature purple pill primary CTA；Real Notion workspace UI mockup card

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #5645d4 | unmistakable "Get Notion free" pill button |
| primary-pressed | #4534b3 | Pressed-state variant |
| primary-deep | #3a2a99 | Deeper variant for emphasis |
| on-primary | #ffffff | primary 上的文字 |
| brand-navy | #0a1530 | Hero band background |
| brand-navy-deep | #070f24 | Deeper navy for promo banner |
| brand-navy-mid | #1a2a52 | Mid-spectrum navy |
| link-blue | #0075de | Inline text link blue (NOT primary CTA) |
| link-blue-pressed | #005bab | Pressed-state link blue |
| brand-orange | #dd5b00 | Orange accent |
| brand-orange-deep | #793400 | Deeper orange-rust |
| brand-pink | #ff64c8 | Pink accent |
| brand-pink-deep | #a02e6d | Deeper pink |
| brand-purple | #7b3ff2 | Purple accent variant |
| brand-purple-300 | #d6b6f6 | Light purple |
| brand-purple-800 | #391c57 | Deep purple for tag text |
| brand-teal | #2a9d99 | Teal accent |
| brand-green | #1aae39 | Bright green |
| brand-yellow | #f5d75e | Soft yellow |
| brand-brown | #523410 | Brand brown for "earthy" tints |
| card-tint-peach | #ffe8d4 | Pale peach |
| card-tint-rose | #fde0ec | Pale rose-pink |
| card-tint-mint | #d9f3e1 | Pale mint-green |
| card-tint-lavender | #e6e0f5 | Pale lavender |
| card-tint-sky | #dcecfa | Pale sky-blue |
| card-tint-yellow | #fef7d6 | Pale yellow |
| card-tint-yellow-bold | #f9e79f | Bold yellow for high-emphasis feature banners ("Ask your… |
| card-tint-cream | #f8f5e8 | Cream tint |
| card-tint-gray | #f0eeec | Neutral surface |
| canvas | #ffffff | Page background and primary card surface |
| surface | #f6f5f4 | Subtle section backgrounds, search-pill rest, featured pricing… |
| surface-soft | #fafaf9 | Quieter section divisions |
| hairline | #e5e3df | 1px borders and primary dividers |
| hairline-soft | #ede9e4 | Quieter dividers |
| hairline-strong | #c8c4be | Stronger 1px border for inputs |
| ink-deep | #000000 | Pure black for emphasis |
| ink | #1a1a1a | Primary headlines and body text |
| charcoal | #37352f | Body emphasis (Notion's signature warm-charcoal) |
| slate | #5d5b54 | Secondary text |
| steel | #787671 | Tertiary, footer links |
| stone | #a4a097 | Muted labels |
| muted | #bbb8b1 | Disabled, placeholders |
| on-dark | #ffffff | White text on dark surfaces |
| on-dark-muted | #a4a097 | Reduced-opacity white |
| semantic-success | #1aae39 | Confirmation green |
| semantic-warning | #dd5b00 | Mid-priority alerts (orange) |
| semantic-error | #e03131 | Validation errors (red) |

## 字体

字体族：Notion Sans

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| hero-display | 80px | 600 | 1.05 | -2px | Hero ("Meet the night shift") |
| display-lg | 56px | 600 | 1.1 | -1px | Section openers |
| heading-1 | 48px | 600 | 1.15 | -0.5px | Page-level headlines ("Try for free") |
| heading-2 | 36px | 600 | 1.2 | -0.5px | Subsection headlines ("Keep work moving 24/7") |
| heading-3 | 28px | 600 | 1.25 |  | Card titles |
| heading-4 | 22px | 600 | 1.3 |  | Feature tile titles |
| heading-5 | 18px | 600 | 1.4 |  | FAQ questions |
| subtitle | 18px | 400 | 1.5 |  | Hero subtitle |
| body-md | 16px | 400 | 1.55 |  | Primary body text |
| body-md-medium | 16px | 500 | 1.55 |  | Body emphasis |
| body-sm | 14px | 400 | 1.5 |  | Secondary body |
| body-sm-medium | 14px | 500 | 1.5 |  | Active sidebar, button labels |
| caption | 13px | 400 | 1.4 |  |  |
| caption-bold | 13px | 600 | 1.4 |  | Badge labels |
| micro | 12px | 500 | 1.4 |  |  |
| micro-uppercase | 11px | 600 | 1.4 | 1px |  |
| button-md | 14px | 500 | 1.3 |  | Button labels |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 40px / 48px / 64px / 96px / 120px

- Base unit: 4px (8px primary increment)
- Tokens: 4px (4px) through 120px (120px)
- Section rhythm: Marketing pages use 96px (96px); pricing tightens to 64px (64px)
- 1280px max-width with 32px gutters
- Pricing: 4-tier card row at desktop with dense comparison table

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Tag chips |
| sm | 6px | Type badges |
| md | 8px | Buttons, inputs, search-pill |
| lg | 12px | Cards, pricing tiers, agent tiles, workspace mockup |
| xl | 16px | Larger feature panels |
| xxl | 20px | Featured product showcases |
| xxxl | 24px | Larger feature cards |
| full | 9999px | Status badges, pill tabs (NOT regular buttons) |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow; `#e5e3df` border | Default cards, table rows |
| 1 (subtle) | `rgba(15, 15, 15, 0.04) 0px 1px 2px 0px` | Hover-elevated tiles |
| 2 (card) | `rgba(15, 15, 15, 0.08) 0px 4px 12px 0px` | Feature cards |
| 3 (mockup) | `rgba(15, 15, 15, 0.20) 0px 24px 48px -8px` | Hero workspace mockup card |
| 4 (modal) | `rgba(15, 15, 15, 0.16) 0px 16px 48px -8px` | Modals, dropdowns |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #5645d4 | #ffffff | 14px | 8px | 10px 18px |  | Signature purple rectangular primary CTA, the dominant action |
| button-primary-pressed | #4534b3 | #ffffff |  |  |  |  | 按下态 |
| button-primary-disabled | #e5e3df | #bbb8b1 |  |  |  |  | 禁用态 |
| button-dark | #000000 | #ffffff | 14px | 8px | 10px 18px |  | Black rectangular CTA on light backgrounds |
| button-secondary | transparent | #1a1a1a | 14px | 8px | 10px 18px |  | Outlined rectangular for secondary actions ("Request a demo") |
| button-on-dark | #ffffff | #1a1a1a | 14px | 8px | 10px 18px |  | White button on dark hero bands |
| button-secondary-on-dark | transparent | #ffffff | 14px | 8px | 10px 18px |  | Outlined button on dark |
| button-ghost | transparent | #1a1a1a | 14px | 6px | 8px 12px |  | Quieter ghost button |
| button-link | transparent | #0075de | 14px |  | 0 |  | Inline blue text link (NOT primary purple) |
| card-base | #ffffff |  |  | 12px | 24px |  | Standard content card |
| card-feature | #ffffff |  |  | 12px | 32px |  | Feature card with larger padding |
| card-feature-yellow-bold | #f9e79f | #37352f |  | 12px | 32px |  | Bold yellow feature banner for high-emphasis content ("Ask your… |
| card-feature-peach | #ffe8d4 | #37352f |  | 12px | 32px |  |  |
| card-feature-rose | #fde0ec | #37352f |  | 12px | 32px |  |  |
| card-feature-mint | #d9f3e1 | #37352f |  | 12px | 32px |  |  |
| card-feature-sky | #dcecfa | #37352f |  | 12px | 32px |  |  |
| card-feature-lavender | #e6e0f5 | #37352f |  | 12px | 32px |  |  |
| card-feature-yellow | #fef7d6 | #37352f |  | 12px | 32px |  |  |
| card-feature-cream | #f8f5e8 | #37352f |  | 12px | 32px |  |  |
| card-agent-tile | #ffffff |  |  | 12px | 24px |  | Agent assistant tile |
| card-template | #ffffff |  |  | 12px | 20px |  | Template thumbnail card |
| card-startup-perk | #ffffff |  |  | 12px | 24px |  | Startup-program perk grid item |
| pricing-card | #ffffff |  |  | 12px | 32px |  | Standard pricing tier card |
| pricing-card-featured | #f6f5f4 |  |  | 12px | 32px |  | Featured pricing tier (Plus or Business — purple-bordered) |
| text-input | #ffffff | #1a1a1a | 16px | 8px | 12px 16px |  | Standard text field |
| text-input-focused | #ffffff | #1a1a1a |  |  |  |  | Activated state |
| search-pill | #f6f5f4 | #787671 | 16px | 8px | 12px 16px | 44px, border | Search bar |
| pill-tab | transparent | #787671 | 14px | 9999px | 8px 16px |  |  |
| pill-tab-active | #000000 | #ffffff |  | 9999px |  |  |  |
| segmented-tab | transparent | #787671 | 14px |  | 12px 16px |  |  |
| segmented-tab-active | transparent | #1a1a1a | 14px |  |  |  |  |
| badge-purple | #5645d4 | #ffffff | 13px | 9999px | 4px 10px |  | Purple status badge (matches primary CTA) |
| badge-pink | #ff64c8 | #ffffff | 13px | 9999px | 4px 10px |  | Pink accent badge |
| badge-orange | #dd5b00 | #ffffff | 13px | 9999px | 4px 10px |  | Orange accent badge |
| badge-tag-purple | #e6e0f5 | #391c57 | 13px | 6px | 2px 8px |  | Soft-purple feature tag chip |
| badge-tag-orange | #ffe8d4 | #793400 | 13px | 6px | 2px 8px |  | Soft-orange feature tag |
| badge-tag-green | #d9f3e1 | #1aae39 | 13px | 6px | 2px 8px |  | Soft-mint feature tag |
| badge-popular | #5645d4 | #ffffff | 13px | 9999px | 4px 10px |  | "Most Popular" tier indicator |
| promo-banner | #f6f5f4 | #1a1a1a | 14px |  | 12px 16px |  | Light surface promo strip ABOVE the top nav |
| hero-band-dark | #0a1530 | #ffffff |  | 0 | 120px |  | Deep navy hero band with embedded workspace mockup and decorative… |
| workspace-mockup-card | #ffffff |  |  | 12px | 0 |  | Embedded Notion workspace UI mockup on hero band ("Ramp HQ" kanban… |
| cta-banner-light | #f6f5f4 | #1a1a1a |  | 12px | 64px |  | Light surface CTA banner |
| comparison-table | #ffffff | #1a1a1a | 14px | 8px |  |  | Pricing feature comparison table |
| comparison-row | #ffffff | #1a1a1a |  |  | 16px 20px |  | Individual feature row |
| testimonial-card | #ffffff |  |  | 12px | 32px |  | Customer testimonial card |
| logo-wall-item | transparent | #787671 | 16px |  | 20px |  | Customer logo wordmark cell |
| faq-accordion-item | #ffffff |  |  | 8px | 24px |  | FAQ panel |
| stat-row | #f6f5f4 | #1a1a1a |  | 12px | 48px |  | Stats strip with bar chart visualization ("More productivity |
| footer-region | #ffffff | #37352f | 14px |  | 64px 32px |  | Multi-column light footer |
| footer-link | transparent | #787671 | 14px |  | 4px 0 |  | Individual footer link |

## 必须

- Use #5645d4 (purple) as the dominant CTA across all surfaces
- Pair deep navy hero bands (#0a1530) with the purple button + decorative sticky-note dots
- Use pastel feature card tints (peach, rose, mint, lavender, sky, yellow) generously
- Use #f9e79f for high-emphasis "Ask the assistant"-style banner cards
- Apply 8px (8px) to buttons consistently
- Apply 12px (12px) to all card families
- Maintain Notion-Sans across every UI surface
- Use the workspace mockup card on hero bands to show actual product UI

## 禁止

- Don't use the purple for body text or large background surfaces
- Don't use pill-shaped buttons; Notion's geometry is rectangular-sober
- Don't mix link-blue (#0075de) with primary-purple (#5645d4)
- Don't apply heavy shadows on flat documentation cards
- Don't replace Notion-Sans with a generic Inter

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile (small) | < 480px | Single column. Hero 36px. Pricing 1-up. |
| Mobile (large) | 480 – 767px | Feature cards 2-up. Hero 48px. |
| Tablet | 768 – 1023px | 2-column feature grids. Hero 56px. |
| Desktop | 1024 – 1279px | 4-tier pricing card row. Hero 72px. |
| Wide Desktop | ≥ 1280px | Full 80px hero presentation. |

- Promo banner stays full-width; truncates at < 480px
- Top nav below 1024px collapses to hamburger
- Hero band: workspace mockup card moves below text/buttons on mobile
- Pricing tiers: 4-column → 2-column tablet → 1-column mobile
- Feature cards: 3-up desktop → 2-up tablet → 1-up mobile
- Hero typography: 80px → 56px → 48px → 36px

## 其他参数

- recommend 150–200ms ease
