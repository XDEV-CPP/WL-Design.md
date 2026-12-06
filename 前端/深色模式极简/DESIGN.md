---
version: alpha
name: Linear-design-analysis
description: "深色模式极简：深色界面，画布 #010102，主色 #5e6ad2，正文色 #f7f8f8，标题字体 Linear Display，卡片圆角 12px。"

colors:
  primary: "#5e6ad2"
  on-primary: "#ffffff"
  primary-hover: "#828fff"
  primary-focus: "#5e69d1"
  ink: "#f7f8f8"
  ink-muted: "#d0d6e0"
  ink-subtle: "#8a8f98"
  ink-tertiary: "#62666d"
  canvas: "#010102"
  surface-1: "#0f1011"
  surface-2: "#141516"
  surface-3: "#18191a"
  surface-4: "#191a1b"
  hairline: "#23252a"
  hairline-strong: "#34343a"
  hairline-tertiary: "#3e3e44"
  inverse-canvas: "#ffffff"
  inverse-surface-1: "#f5f6f6"
  inverse-surface-2: "#f6f7f7"
  inverse-ink: "#000000"
  brand-secure: "#7a7fad"
  semantic-success: "#27a644"
  semantic-overlay: "#000000"

typography:
  display-xl:
    fontFamily: Linear Display
    fontSize: 80px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -3.0px
  display-lg:
    fontFamily: Linear Display
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.10
    letterSpacing: -1.8px
  display-md:
    fontFamily: Linear Display
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -1.0px
  headline:
    fontFamily: Linear Display
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.20
    letterSpacing: -0.6px
  card-title:
    fontFamily: Linear Display
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: -0.4px
  subhead:
    fontFamily: Linear Display
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.40
    letterSpacing: -0.2px
  body-lg:
    fontFamily: Linear Text
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: -0.1px
  body:
    fontFamily: Linear Text
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: -0.05px
  body-sm:
    fontFamily: Linear Text
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0
  caption:
    fontFamily: Linear Text
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.40
    letterSpacing: 0
  button:
    fontFamily: Linear Text
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.20
    letterSpacing: 0
  eyebrow:
    fontFamily: Linear Text
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.30
    letterSpacing: 0.4px
  mono:
    fontFamily: Linear Mono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.50
    letterSpacing: 0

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
    rounded: "{rounded.md}"
    padding: 8px 14px
  button-primary-pressed:
    backgroundColor: "{colors.primary-focus}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 14px
  button-tertiary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 14px
  button-inverse:
    backgroundColor: "{colors.inverse-canvas}"
    textColor: "{colors.inverse-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 8px 14px
  pricing-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-card-featured:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  feature-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: 24px
  product-screenshot-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xl}"
    padding: 24px
  testimonial-card:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  customer-logo-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-subtle}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 16px
  text-input:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 8px 12px
  text-input-focused:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 8px 12px
  pricing-tab-default:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-subtle}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 6px 14px
  pricing-tab-selected:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 6px 14px
  cta-banner:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.headline}"
    rounded: "{rounded.lg}"
    padding: 48px
  changelog-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xs}"
    padding: 24px 0
  status-badge:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 2px 8px
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.xs}"
    height: 56px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink-subtle}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 64px 32px
---

# 深色模式极简 · Linear-design-analysis

**定位**：Dark-canvas marketing system；Lavender-blue brand accent；Four-step surface ladder carries hierarchy

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #5e6ad2 | primary CTA, brand mark, link emphasis |
| on-primary | #ffffff | primary 上的文字 |
| primary-hover | #828fff | hovered state of the primary CTA |
| primary-focus | #5e69d1 | focused inputs, focused buttons |
| ink | #f7f8f8 | All headlines and emphasized body type |
| ink-muted | #d0d6e0 | meta info on hero panels |
| ink-subtle | #8a8f98 | deselected pricing tabs, footer columns |
| ink-tertiary | #62666d | disabled, footnotes |
| canvas | #010102 | Default page background |
| surface-1 | #0f1011 | feature cards, pricing cards, product screenshot panels |
| surface-2 | #141516 | featured pricing card, hovered cards |
| surface-3 | #18191a | line-tertiary backgrounds, sub-nav |
| surface-4 | #191a1b | bg-level-3, deepest lifted surface |
| hairline | #23252a | 1px borders on cards and dividers |
| hairline-strong | #34343a | input focus rings |
| hairline-tertiary | #3e3e44 | Tertiary borders for nested surfaces |
| inverse-canvas | #ffffff | surface of the inverse pill CTA on a small set of section… |
| inverse-surface-1 | #f5f6f6 | One step above inverse canvas |
| inverse-surface-2 | #f6f7f7 | Two steps above inverse canvas |
| inverse-ink | #000000 | 反色区域 |
| brand-secure | #7a7fad | used in "Linear Security" surfaces |
| semantic-success | #27a644 | Status pills, success indicators |
| semantic-overlay | #000000 | Pure black overlay scrim for modals |

## 字体

字体族：Linear Display、Linear Text、Linear Mono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 80px | 600 | 1.05 | -3.0px | Largest hero headline |
| display-lg | 56px | 600 | 1.1 | -1.8px | Section opener headlines |
| display-md | 40px | 600 | 1.15 | -1.0px | Sub-section headlines |
| headline | 28px | 600 | 1.2 | -0.6px | Pricing tier titles, CTA banner heading |
| card-title | 22px | 500 | 1.25 | -0.4px | Feature card title |
| subhead | 20px | 400 | 1.4 | -0.2px | Lead body, intro paragraphs |
| body-lg | 18px | 400 | 1.5 | -0.1px | Hero subhead, lead paragraphs |
| body | 16px | 400 | 1.5 | -0.05px | Default body |
| body-sm | 14px | 400 | 1.5 | 0 | Card body, footer columns |
| caption | 12px | 400 | 1.4 | 0 | Captions, meta, status |
| button | 14px | 500 | 1.2 | 0 | All button labels |
| eyebrow | 13px | 500 | 1.3 | 0.4px | Section eyebrow (slight positive tracking) |
| mono | 13px | 400 | 1.5 | 0 | Linear Mono for code in product screenshots |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Card interior padding: 24px on feature/pricing cards; 32px on testimonial cards; 48px on CTA banners.
- Pill button padding: 8px vertical · 14px horizontal
- Form input padding: 8px vertical · 12px horizontal.
- Max content width sits around 1280px.
- Card grids are 3-up at desktop, 2-up at tablet, 1-up at mobile.
- Pricing tier grid is 3-up; comparison strip below shows checkmarks per tier.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Small chips, status badges |
| sm | 6px | Inline tags |
| md | 8px | All buttons, form inputs |
| lg | 12px | Pricing cards, feature cards, testimonial cards |
| xl | 16px | Product screenshot panels |
| xxl | 24px | Oversized CTA banners (rare) |
| pill | 9999px | Pricing tab toggles, status pills |
| full | 9999px | Avatar circles |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 (flat) | No shadow, no border | Default for body type, hero text, footer |
| 1 (charcoal lift) | `#0f1011` background on canvas, 1px `#23252a` | Default cards, product panels |
| 2 (surface-2 lift) | `#141516` background, 1px `#34343a` | Featured pricing card, hovered cards |
| 3 (surface-3 lift) | `#18191a` background | Sub-nav, dropdown menus |
| 4 (focus ring) | 2px `#5e69d1` outline at 50% opacity | Focused input, focused button |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #5e6ad2 | #ffffff | 14px | 8px | 8px 14px |  | The default primary CTA across all pages |
| button-primary-pressed | #5e69d1 | #ffffff | 14px | 8px |  |  | 按下态 |
| button-primary-hover | #828fff | #ffffff | 14px | 8px |  |  | 悬停态 |
| button-secondary | #0f1011 | #f7f8f8 | 14px | 8px | 8px 14px | 1px #23252a border | Used for secondary CTAs ("Sign in", "Read changelog") |
| button-tertiary | #010102 | #f7f8f8 | 14px | 8px | 8px 14px |  | Plain text button |
| button-inverse | #ffffff | #000000 | 14px | 8px | 8px 14px |  | White-on-dark inverse CTA |
| pricing-card | #0f1011 | #f7f8f8 | 16px | 12px | 24px | 1px #23252a border | Each tier on `/pricing` |
| pricing-card-featured | #141516 | #f7f8f8 | 16px | 12px | 24px |  | Recommended tier — surface lift to surface-2 |
| feature-card | #0f1011 | #f7f8f8 | 16px | 12px | 24px |  | Generic feature highlight tile |
| product-screenshot-card | #0f1011 | #f7f8f8 | 16px | 16px | 24px |  | The dominant card type — frames a high-fidelity Linear app UI… |
| testimonial-card | #0f1011 | #f7f8f8 | 18px | 12px | 32px |  | Customer quote with avatar + name + role |
| customer-logo-tile | #010102 | #8a8f98 | 12px | 4px | 16px |  | Small tile in the customer marquee |
| text-input | #0f1011 | #f7f8f8 | 16px | 8px | 8px 12px |  | 输入框 |
| text-input-focused | #0f1011 | #f7f8f8 | 16px | 8px | 8px 12px |  | 聚焦态 |
| pricing-tab-default | #010102 | #8a8f98 | 14px | 9999px | 6px 14px |  | 默认态 |
| pricing-tab-selected | #141516 | #f7f8f8 | 14px | 9999px | 6px 14px |  | 选中态 |
| cta-banner | #0f1011 | #f7f8f8 | 28px | 12px | 48px |  | Closing CTA panel near page bottom |
| changelog-row | #010102 | #f7f8f8 | 16px | 4px | 24px 0 |  | Each row in `/build` (changelog page) listing version, date, and… |
| status-badge | #141516 | #d0d6e0 | 12px | 9999px | 2px 8px |  | Small status pill |
| top-nav | #010102 | #f7f8f8 | 14px | 4px | 56px |  | Sticky dark bar with the Linear wordmark left, primary nav links… |
| footer | #010102 | #8a8f98 | 12px | 4px | 64px 32px |  | Dense link grid on `#010102` with the Linear wordmark left |

## 必须

- Reserve #010102 as the system's anchor surface
- Use #5e6ad2 lavender ONLY for: brand mark, primary CTA, focus ring, link emphasis
- Use the four-step surface ladder for hierarchy
- Pair display weight 600 with body weight 400
- Apply negative letter-spacing aggressively on display
- Use product UI screenshots as the protagonist of every section
- Compose CTAs as 8px corners

## 禁止

- Don't ship a light-mode marketing page
- Don't use lavender as a section background or card fill
- Don't introduce a second chromatic accent (orange, pink, green for marketing)
- Don't add atmospheric gradients or spotlight cards
- Don't pill-round CTAs
- Don't use #000000 true black as the canvas
- Don't combine multiple bright accents in product screenshot mockups

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop-XL | 1440px | Default desktop layout |
| Desktop | 1280px | Card grid 3-up maintained |
| Tablet | 1024px | Card grid 3-up → 2-up |
| Mobile-Lg | 768px | Pricing comparison becomes accordion; nav hamburger |
| Mobile | 480px | Single-column; display-xl scales 80px → ~36px |

- Top nav: links collapse to hamburger below 768px.
- Card grids: 3-up → 2-up at 1024px → 1-up below 768px.
- Pricing comparison: per-tier accordion below 768px.
- Display type: 80px scales toward 40px on mobile.

## 其他参数

- Aggressive negative tracking on display (-3.0px at 80px ≈ 4% of size).
- touch viewports grow to ≥44px.
