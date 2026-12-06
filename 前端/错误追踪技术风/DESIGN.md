---
version: alpha
name: Sentri-Inspired-design-analysis
description: "错误追踪技术风：，主色 #150f23，正文色 #1f1633，标题字体 Sentri Display, Rubik, system-ui, sans-serif，卡片圆角 10px。"

colors:
  primary: "#150f23"
  ink-deep: "#1f1633"
  on-primary: "#ffffff"
  accent-lime: "#c2ef4e"
  accent-pink: "#fa7faa"
  accent-violet: "#6a5fc1"
  accent-violet-deep: "#422082"
  accent-violet-mid: "#79628c"
  surface-canvas-dark: "#1f1633"
  surface-canvas-light: "#ffffff"
  surface-night: "#150f23"
  surface-press-light: "#f0f0f0"
  surface-press-stronger: "#efefef"
  hairline-violet: "#362d59"
  hairline-cool: "#cfcfdb"
  hairline-cloud: "#e5e7eb"
  ink: "#1f1633"
  ink-press: "#1a1a1a"
  on-dark-muted: "#bdb8c0"
  on-dark-faint: "#3f3849"
  ring-focus: "#9dc1f5"

typography:
  display-hero:
    fontFamily: "Sentri Display, Rubik, system-ui, sans-serif"
    fontSize: 88px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0
  display-large:
    fontFamily: "Sentri Display, Rubik, system-ui, sans-serif"
    fontSize: 60px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: 0
  heading-xl:
    fontFamily: "Rubik, -apple-system, system-ui, Segoe UI, Helvetica, Arial, sans-serif"
    fontSize: 30px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0
  heading-lg:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 27px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0
  heading-md:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0
  heading-sm:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  body-lg:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 2.0
    letterSpacing: 0
  body-strong:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0
  body-md:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  eyebrow:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  button-cap:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.14
    letterSpacing: 0.2px
  button-cap-light:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.29
    letterSpacing: 0.2px
  caption:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  micro-cap:
    fontFamily: "Rubik, -apple-system, system-ui, sans-serif"
    fontSize: 10px
    fontWeight: 600
    lineHeight: 1.8
    letterSpacing: 0.25px
  code:
    fontFamily: "Monaco, Menlo, Ubuntu Mono, monospace"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  code-strong:
    fontFamily: "Monaco, Menlo, Ubuntu Mono, monospace"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0

rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 10px
  xl: 12px
  xxl: 18px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 96px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  button-primary-pressed:
    backgroundColor: "{colors.surface-press-stronger}"
    textColor: "{colors.ink-press}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  button-inverted:
    backgroundColor: "{colors.on-primary}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  button-inverted-pressed:
    backgroundColor: "{colors.surface-press-light}"
    textColor: "{colors.ink-press}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  button-ghost-on-dark:
    backgroundColor: "{colors.on-dark-faint}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.xl}"
    padding: 8px
  button-violet-token:
    backgroundColor: "{colors.accent-violet-mid}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-cap-light}"
    rounded: "{rounded.xl}"
    padding: 8px 16px
  button-disabled:
    backgroundColor: "{colors.hairline-cloud}"
    textColor: "{colors.on-dark-muted}"
    typography: "{typography.button-cap}"
    rounded: "{rounded.md}"
    padding: 12px 16px
  pill-neutral-dark:
    backgroundColor: "{colors.surface-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 4px 8px
  chip-lime-keyword:
    backgroundColor: "{colors.accent-lime}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.display-hero}"
    rounded: "{rounded.xs}"
    padding: 0 12px
  text-input:
    backgroundColor: "{colors.surface-canvas-light}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
  text-input-focused:
    backgroundColor: "{colors.surface-canvas-light}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
  select-violet:
    backgroundColor: "{colors.accent-violet-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
  card-pricing:
    backgroundColor: "{colors.surface-canvas-light}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  card-pricing-featured:
    backgroundColor: "{colors.surface-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  card-feature-dark:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.xxl}"
    padding: 32px
  card-spotlight-violet:
    backgroundColor: "{colors.accent-violet-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-lg}"
    rounded: "{rounded.xxl}"
    padding: 32px
  code-block:
    backgroundColor: "{colors.surface-night}"
    textColor: "{colors.on-primary}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: 16px
  link-on-dark:
    backgroundColor: "{colors.surface-canvas-dark}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  link-on-light:
    backgroundColor: "{colors.surface-canvas-light}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 0px
  nav-bar-light:
    backgroundColor: "{colors.surface-canvas-light}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: 16px 24px
  footer-light:
    backgroundColor: "{colors.surface-canvas-light}"
    textColor: "{colors.ink-deep}"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 32px 24px
---

# 错误追踪技术风 · Sentri-Inspired-design-analysis

**定位**：Two-polarity canvas system: deep violet；Lime keyword highlight treated as a；Sticker illustration system: floating

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #150f23 | system's primary action color and the deepest surface tone |
| ink-deep | #1f1633 | Slightly lifted from primary, this is the marketing hero canvas… |
| on-primary | #ffffff | All text on dark canvas, all CTA labels on filled dark buttons |
| accent-lime | #c2ef4e | signature highlight color |
| accent-pink | #fa7faa | Secondary punctuation color used for sticker outlines, chart… |
| accent-violet | #6a5fc1 | Inline link color when emphasis is needed beyond underline |
| accent-violet-deep | #422082 | select-dropdown fill on contact forms; also used on spotlight… |
| accent-violet-mid | #79628c | Tag-chip fill and faint accent on dark surfaces |
| surface-canvas-dark | #1f1633 | Hero, product, and feature-page background |
| surface-canvas-light | #ffffff | Pricing, contact, and dense-reference page background |
| surface-night | #150f23 | Cards on dark canvas, code blocks, and the "featured" pricing… |
| surface-press-light | #f0f0f0 |  |
| surface-press-stronger | #efefef | pressed/active fill of inverted buttons on dark surfaces |
| hairline-violet | #362d59 | 1px borders on dark cards |
| hairline-cool | #cfcfdb | 1px borders on text inputs and form fields |
| hairline-cloud | #e5e7eb | Pricing-table dividers and pricing-card borders on light canvas |
| ink | #1f1633 | Body text on light canvas; identical hex to the dark canvas… |
| ink-press | #1a1a1a | Reserved for the pressed/active state of inverted buttons |
| on-dark-muted | #bdb8c0 | dark-muted 上的文字 |
| on-dark-faint | #3f3849 | dark-faint 上的文字 |
| ring-focus | #9dc1f5 | 聚焦态 |

## 字体

字体族：Sentri Display, Rubik, system-ui, sans-serif、Rubik, -apple-system, system-ui, Segoe UI, Helvetica, Arial, sans-serif、Rubik, -apple-system, system-ui, sans-serif、Monaco, Menlo, Ubuntu Mono, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-hero | 88px | 700 | 1.2 | 0 | Marketing hero headline (single line of attention) |
| display-large | 60px | 500 | 1.1 | 0 | Section openers on dark surfaces |
| heading-xl | 30px | 500 | 1.2 | 0 | Page titles on light surfaces (e.g., "Pricing plans for dev teams of all sizes") |
| heading-lg | 27px | 500 | 1.25 | 0 | Sub-section headings, large card titles |
| heading-md | 24px | 500 | 1.25 | 0 | Card titles, in-page section headings |
| heading-sm | 20px | 600 | 1.25 | 0 | Compact card title, list-group title |
| body-lg | 16px | 400 | 2.0 | 0 | Marketing-paragraph body — the airy, two-line-leading variant used in hero subtext |
| body-strong | 16px | 600 | 1.5 | 0 | Emphasized body run, lead sentence |
| body-md | 16px | 500 | 1.5 | 0 | Default UI body, table cells, form labels |
| eyebrow | 15px | 500 | 1.4 | 0 | Section eyebrow above large headings, all-caps |
| button-cap | 14px | 700 | 1.14 | 0.2px | Filled button labels (uppercase) |
| button-cap-light | 14px | 500 | 1.29 | 0.2px | Ghost / outline button labels (uppercase) |
| caption | 14px | 400 | 1.43 | 0 | Footer text, fine print, helper copy |
| micro-cap | 10px | 600 | 1.8 | 0.25px | Status labels, badge text, micro-eyebrow |
| code | 16px | 400 | 1.5 | 0 | Code block content |
| code-strong | 16px | 700 | 1.5 | 0 | Highlighted code keyword |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 96px

- Base unit: 8px
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 96px
- Section padding: 96px between major page bands on desktop, collapsing to 32px–48px on mobile.
- Card internal padding: 32px on pricing cards and large feature cards; 16px on compact tag/badge groups.
- Form field padding: 8px vertical, 12px horizontal
- Marketing pages use a wide centered container with generous outer gutters; max width sits around 1152px (one of the extracted breakpoints), with content inside flexing across 12 conceptual columns.
- Pricing splits into a 4-tier card row at desktop, collapsing to 2-up at mid widths and 1-up on mobile.
- The contact form uses a 2-column field layout (first/last name side-by-side) inside a single light-canvas panel.
- Breakpoints stair-step at 1440 → 1152 → 992 → 768 → 640 → 576

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Badges, status pills, lime keyword highlight chips |
| sm | 6px | Text inputs, search boxes |
| md | 8px | Primary and inverted buttons, code blocks, select dropdowns |
| lg | 10px | Generic divs, container blocks |
| xl | 12px | Pricing cards, feature cards, navigation pill chrome |
| xxl | 18px | Image containers, large hero illustrations |
| full | 9999px | Avatars, circular icon buttons |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat on canvas, no shadow | Default surface, dark or light |
| 1 | `box-shadow: rgba(0,0,0,0.08) 0 2px 8px 0` | Inverted buttons on dark canvas (light fill lifting off dark surface) |
| 2 | `box-shadow: rgba(0,0,0,0.1) 0 10px 15px -3px, rgba(0,0,0,0.1) 0 4px 6px -4px` | Floating cards on light canvas, modals |
| 3 | `box-shadow: rgb(21,15,35) 0 0 8px 6px` | Glow halo around primary CTA on dark hero — the dark color itself becomes the shadow, creating a vignette of canvas around the button |
| 4 | `box-shadow: rgba(0,0,0,0.18) 0 0.5rem 1.5rem` | Pressed inverted button on dark canvas |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #150f23 | #ffffff | 14px | 8px | 12px 16px |  | the dominant CTA across light surfaces |
| button-primary-pressed | #efefef | #1a1a1a | 14px | 8px | 12px 16px |  | 按下态 |
| button-inverted | #ffffff | #1f1633 | 14px | 8px | 12px 16px |  | the dominant CTA on dark canvas; visually identical hierarchy… |
| button-inverted-pressed | #f0f0f0 | #1a1a1a | 14px | 8px | 12px 16px |  | 按下态 |
| button-ghost-on-dark | #3f3849 | #ffffff | 14px | 12px | 8px |  | secondary CTA on dark canvas (e.g., "Get Demo" beside "Get Started") |
| button-violet-token | #79628c | #ffffff | 14px | 12px | 8px 16px | 1px hairline border | pill-shaped tag/category button used inline in product navs |
| button-disabled | #e5e7eb | #bdb8c0 | 14px | 8px | 12px 16px |  | 禁用态 |
| pill-neutral-dark | #150f23 | #ffffff | 14px | 4px | 4px 8px |  | small status / category pill on dark surfaces |
| chip-lime-keyword | #c2ef4e | #1f1633 | 88px | 4px | 0 12px |  | the signature inline highlight wrapping single words inside the hero… |
| text-input | #ffffff | #1f1633 | 16px | 6px | 8px 12px | 1px #cfcfdb border | the contact-form first/last/email/etc |
| text-input-focused | #ffffff | #1f1633 | 16px | 6px | 8px 12px |  | 聚焦态 |
| select-violet | #422082 | #ffffff | 16px | 8px | 8px 16px |  | the dropdown variant used inside dark contact panels |
| card-pricing | #ffffff | #1f1633 | 16px | 12px | 32px | 1px #e5e7eb border | the standard tier card on the pricing page |
| card-pricing-featured | #150f23 | #ffffff | 16px | 12px | 32px |  | the dark inverted "featured" tier (Sentri uses the Business tier as… |
| card-feature-dark | #1f1633 | #ffffff | 16px | 18px | 32px |  | large feature-band card on dark surfaces, used to anchor product… |
| card-spotlight-violet | #422082 | #ffffff | 16px | 18px | 32px |  | accent feature card with deeper violet fill, used for "Sentry-only"… |
| code-block | #150f23 | #ffffff | 16px | 8px | 16px |  | code/install snippets |
| link-on-dark | #1f1633 | #ffffff | 16px | 4px | 0px |  | inline links in body copy on dark surfaces |
| link-on-light | #ffffff | #1f1633 | 16px | 4px | 0px |  | inline links in body copy on light surfaces |
| nav-bar-light | #ffffff | #1f1633 | 16px | 4px | 16px 24px |  | the standard top nav across light pages (pricing, contact, docs) |
| footer-light | #ffffff | #1f1633 | 14px | 4px | 32px 24px |  | site-wide footer on the light-canvas template (pricing, contact, docs) |

## 必须

- Reserve #c2ef4e for keyword-highlight chips inside display headlines and the footer…
- Pair every button-primary with 14px in uppercase with 0.2px tracking
- Treat the dark canvas (#1f1633) and light canvas…
- Use sticker mascots to break section boundaries
- Use card-pricing-featured (dark inverted tier) instead of an accent-bordered light tier for the…
- Default body line-height to 1.5 on functional UI surfaces and 2.0 on marketing surfaces

## 禁止

- Don't introduce additional accent colors beyond #c2ef4e and #fa7faa
- Don't apply drop shadows to cards on dark canvas
- Don't use 88px (88px) for anything except the marketing hero
- Don't put body text in #c2ef4e
- Don't soften the #150f23 button to a brand-violet
- Don't put illustrated mascots inside cards or constrained containers

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| 4K / Wide | ≥ 1440px | Full 4-tier pricing row, hero illustration sits beside headline at full scale |
| Desktop | 1152–1440px | Default content max-width sits at 1152px, all 4-tier patterns hold |
| Laptop | 992–1151px | Pricing collapses to 2-up rows, nav remains horizontal |
| Tablet | 768–991px | 2-column feature grids collapse to 1-up; nav still horizontal but compresses |
| Mobile Large | 640–767px | Hamburger nav appears; hero display drops from 88px to ~56px |
| Mobile | 576–639px | Single-column everything; section padding collapses from 96px to 32–48px |
| Small Mobile | 1–575px | Compact mode; sticker mascots drop in size or hide entirely to preserve content priority |

- Hero display headline drops from 88px → 60px → 48px across the breakpoint stair; the lime keyword chip preserves padding and corner radius at every step.
- Pricing tiers stair-step from 4-up → 2-up → 1-up. The featured dark tier always remains visually distinguished — it never loses its inversion at any breakpoint.
- Sticker mascots are progressively de-emphasized: at desktop they overlap section boundaries; at tablet they shift to inline within section padding; at small mobile most are hidden via display: none to keep the content scan-able.
- Top nav collapses to a hamburger below 768px; the dropdown menu uses the same canvas polarity as the page (dark on hero, light on pricing).
- Code blocks preserve 16px Monaco at every breakpoint — they never scale down — but switch to horizontal scroll on overflow rather than wrap.

## 其他参数

- often overlapping section boundaries by 30–40% of their height,
- Primary buttons hit a minimum 44×44px on mobile (12px vertical padding × 16px font + line-height = ~44px).
- Sticker mascots scale by 50–70% at mobile breakpoints, preserving their personality but ceding screen space to content.
