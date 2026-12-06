---
version: alpha
name: Expo-design-analysis
description: "移动开发风：浅色界面，画布 #ffffff，主色 #000000，正文色 #171717，标题字体 'Inter', -apple-system, system-ui, sans-serif，卡片圆角 12px。"

colors:
  primary: "#000000"
  primary-active: "#1a1a1a"
  text-link: "#0d74ce"
  text-link-secondary: "#476cff"
  ink: "#171717"
  body: "#60646c"
  body-strong: "#171717"
  muted: "#999999"
  muted-soft: "#cccccc"
  hairline: "#f0f0f3"
  hairline-soft: "#f5f5f7"
  hairline-strong: "#dcdee0"
  canvas: "#ffffff"
  canvas-soft: "#fafafa"
  surface-card: "#ffffff"
  surface-strong: "#f0f0f3"
  surface-dark: "#171717"
  surface-dark-elevated: "#1a1a1a"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-dark-soft: "#b0b4ba"
  gradient-sky-light: "#cfe7ff"
  gradient-sky-mid: "#a8c8e8"
  accent-warning: "#ab6400"
  accent-preview: "#8145b5"
  accent-link-bright: "#47c2ff"
  semantic-error: "#eb8e90"
  semantic-success: "#16a34a"

typography:
  display-mega:
    fontFamily: "'Inter', -apple-system, system-ui, sans-serif"
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -1.92px
  display-xl:
    fontFamily: "'Inter', sans-serif"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -1.44px
  display-lg:
    fontFamily: "'Inter', sans-serif"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -1.08px
  display-md:
    fontFamily: "'Inter', sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.84px
  display-sm:
    fontFamily: "'Inter', sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.5px
  title-md:
    fontFamily: "'Inter', sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "'Inter', sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  body-md:
    fontFamily: "'Inter', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "'Inter', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "'Inter', sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "'Inter', sans-serif"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.88px
    textTransform: uppercase
  code:
    fontFamily: "'JetBrains Mono', 'Fira Code', monospace"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button:
    fontFamily: "'Inter', sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  nav-link:
    fontFamily: "'Inter', sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  none: 0px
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
  base: 16px
  md: 20px
  lg: 24px
  xl: 32px
  xxl: 48px
  section: 96px

components:
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 10px 18px
    height: 40px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 9px 17px
    height: 40px
  button-tertiary-text:
    backgroundColor: transparent
    textColor: "{colors.text-link}"
    typography: "{typography.button}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: 96px
  device-mockup-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 0
  feature-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  feature-card-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  workflow-step-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 20px
  workflow-step-icon:
    backgroundColor: "{colors.surface-strong}"
    rounded: "{rounded.md}"
    size: 32px
  code-block:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    padding: 20px
  ide-mockup-card:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    rounded: "{rounded.lg}"
    padding: 0
  pricing-tier-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-featured:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 12px 16px
    height: 44px
  badge-pill:
    backgroundColor: "{colors.surface-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  ecosystem-tile:
    backgroundColor: "{colors.surface-card}"
    rounded: "{rounded.md}"
    size: 64px
  cta-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: 96px
  testimonial-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  footer-light:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px 48px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
---

# 移动开发风 · Expo-design-analysis

**定位**：Pure white canvas with sky-blue gradient；Single primary CTA: pure black pill at；Text-link blue for inline links only

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 | Primary CTA fill |
| primary-active | #1a1a1a | Press state |
| text-link | #0d74ce | Inline body links inside long-form copy |
| text-link-secondary | #476cff | Inline links inside legal copy footer |
| ink | #171717 | Display, body emphasis |
| body | #60646c | Default running-text |
| body-strong | #171717 | Same as ink |
| muted | #999999 | Sub-titles |
| muted-soft | #cccccc | Disabled text |
| hairline | #f0f0f3 | Default 1px divider |
| hairline-soft | #f5f5f7 | Lighter divider |
| hairline-strong | #dcdee0 | Stronger panel outline |
| canvas | #ffffff | Pure white page floor |
| canvas-soft | #fafafa | Subtle alternating band |
| surface-card | #ffffff | Pure white card |
| surface-strong | #f0f0f3 | Badges, ecosystem tiles, secondary buttons |
| surface-dark | #171717 | Dark feature cards, code blocks, IDE mockups, featured pricing |
| surface-dark-elevated | #1a1a1a | One step lighter inside dark cards |
| on-primary | #ffffff | White text on black CTA |
| on-dark | #ffffff | White text on dark cards |
| on-dark-soft | #b0b4ba | Muted off-white on dark |
| gradient-sky-light | #cfe7ff |  |
| gradient-sky-mid | #a8c8e8 | soft sky-blue gradient wash behind the homepage hero only |
| accent-warning | #ab6400 | Warning text inside docs callouts |
| accent-preview | #8145b5 | "Preview" tag color |
| accent-link-bright | #47c2ff | Used very sparingly inside docs widget links |
| semantic-error | #eb8e90 | Validation errors |
| semantic-success | #16a34a | Confirmation |

## 字体

字体族：'Inter', -apple-system, system-ui, sans-serif、'Inter', sans-serif、'JetBrains Mono', 'Fira Code', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-mega | 64px | 600 | 1.05 | -1.92px | Homepage hero h1 |
| display-xl | 48px | 600 | 1.1 | -1.44px | Subsidiary heroes |
| display-lg | 36px | 600 | 1.15 | -1.08px | Section heads |
| display-md | 28px | 600 | 1.2 | -0.84px | Sub-section heads |
| display-sm | 22px | 600 | 1.25 | -0.5px | Card group titles |
| title-md | 18px | 600 | 1.4 | 0 | Component titles |
| title-sm | 16px | 600 | 1.4 | 0 | List labels |
| body-md | 16px | 400 | 1.5 | 0 | Default body |
| body-sm | 14px | 400 | 1.5 | 0 | Footer body |
| caption | 13px | 400 | 1.4 | 0 | Photo captions |
| caption-uppercase | 11px | 600 | 1.4 | 0.88px | Section labels, badges |
| code | 13px | 400 | 1.5 | 0 | Code blocks — JetBrains Mono |
| button | 14px | 500 | 1.0 | 0 | CTA labels |
| nav-link | 14px | 500 | 1.4 | 0 | Top-nav menu |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 20px · 24px · 32px · 48px · 96px.
- Section padding: 96px.
- Max content width: ~1200px.
- Editorial body: 12-column grid.
- Feature card grids: 2-up at desktop for hero splits, 3-up for benefit grids.
- Ecosystem tile grid: 8-up at desktop.
- Footer: 5-column at desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Reserved |
| xs | 4px | Inline tags |
| sm | 6px | Compact rows |
| md | 8px | CTA buttons, form inputs, ecosystem tiles |
| lg | 12px | Feature cards, code blocks, pricing tiers |
| xl | 16px | Device mockup cards |
| xxl | 24px | Larger atmospheric cards (rare) |
| pill | 9999px | Badges only |
| full | 9999px | Avatar plates (rare) |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat (canvas) | `#ffffff` (#ffffff) | Body bands, footer |
| Card | `#ffffff` (#ffffff) | Content cards |
| Hairline border | 1px `#f0f0f3` | Card outlines |
| Soft drop | `0 4px 12px rgba(0, 0, 0, 0.04)` | Hovered cards (single shadow tier) |
| Atmospheric gradient | Sky-blue radial wash | Hero backdrop only |
| Dark inversion | `#171717` (#171717) | Dark feature cards, code blocks, featured pricing |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| top-nav | #ffffff | #171717 | 14px |  | 64px |  | Background `#ffffff`, text `#171717`, height 64px |
| button-primary | #000000 | #ffffff | 14px | 8px | 10px 18px |  | Background `#000000`, text `#ffffff`, type… |
| button-primary-active | #1a1a1a | #ffffff |  | 8px |  |  | Background `#1a1a1a` |
| button-secondary | #ffffff | #171717 | 14px | 8px | 9px 17px |  | White card with 1px hairline-strong border |
| button-tertiary-text | transparent | #0d74ce | 14px |  |  |  | Background transparent, text `#0d74ce` |
| hero-band | #ffffff | #171717 | 64px |  | 96px |  | Background `#ffffff` with a soft sky-blue gradient wash… |
| device-mockup-card | #ffffff | #171717 |  | 16px |  |  | A layered MacBook + iPhone composite showing real Expo dev surfaces |
| feature-card | #ffffff | #171717 | 18px | 12px | 24px |  | Background `#ffffff`, text `#171717`, type… |
| feature-card-dark | #171717 | #ffffff | 18px | 12px | 24px |  | Background `#171717`, text `#ffffff` |
| workflow-step-card | #ffffff | #60646c | 16px | 12px | 20px |  | Step in the "Get your app on every device" workflow row |
| workflow-step-icon | #f0f0f3 |  |  | 8px |  |  | Background `#f0f0f3`, rounded `8px`, 32px… |
| code-block | #171717 | #ffffff | 13px | 12px | 20px |  | Background `#171717`, text `#ffffff` in… |
| ide-mockup-card | #171717 | #ffffff |  | 12px |  |  | Background `#171717`, rounded `12px` |
| pricing-tier-card | #ffffff | #171717 | 16px | 12px | 32px |  | Background `#ffffff`, rounded `12px`, padding… |
| pricing-tier-featured | #171717 | #ffffff | 16px | 12px | 32px |  | Background `#171717`, text `#ffffff` |
| text-input | #ffffff | #171717 | 16px | 8px | 12px 16px |  | Background `#ffffff`, text `#171717`, rounded… |
| badge-pill | #f0f0f3 | #171717 | 11px | 9999px | 4px 10px |  | Background `#f0f0f3`, text `#171717`, type… |
| ecosystem-tile | #ffffff |  |  | 8px |  |  | Square logo plate for ecosystem partner logos (TypeScript, React… |
| cta-band | #ffffff | #171717 | 36px |  | 96px |  | Background `#ffffff`, centered display headline in… |
| testimonial-card | #ffffff | #60646c | 16px | 12px | 24px |  | Background `#ffffff`, text `#60646c`, rounded… |
| footer-light | #ffffff | #60646c | 14px |  | 64px 48px |  | Background `#ffffff`, text `#60646c` |
| footer-link | transparent | #60646c | 14px |  |  |  | Background transparent, text `#60646c`, type… |

## 必须

- Reserve #000000 (black) for primary CTAs
- Use #0d74ce (blue) for inline body links only
- Set every CTA at 8px (8px)
- Use Inter at weight 600 for display, 400 for body
- Render every code surface in JetBrains Mono
- Pair the hero with the device-mockup composite

## 禁止

- Don't introduce a saturated brand action color
- Don't use blue (#0d74ce) on a CTA
- Don't drop display below weight 600 or above 700
- Don't use full pills on CTAs
- Don't replicate the sky-blue gradient backdrop outside the hero
- Don't extract a CTA color from a third-party widget (cookie consent, OneTrust)

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | Hero h1 64→32px; device mockup → single iPhone screen; feature grid 1-up; nav hamburger. |
| Tablet | 640–1024px | Hero h1 48px; device mockup compresses; feature grid 2-up. |
| Desktop | 1024–1280px | Full hero h1 64px; full MacBook + iPhone composite; feature grid 3-up. |
| Wide | > 1280px | Content caps at 1200px. |

- Top nav switches to hamburger below 768px.
- Device mockup MacBook + iPhone collapses to a single iPhone preview on mobile.
- Feature grid: 3-up → 2-up → 1-up.
- Ecosystem tile grid: 8-up → 4-up → 3-up → 2-up.

## 其他参数

- Focus thickens border to 2px ink.
