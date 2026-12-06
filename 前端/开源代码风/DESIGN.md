---
version: alpha
name: OpenCode-design-analysis
description: "开源代码风：浅色界面，画布 #fdfcfc，主色 #201d1d，正文色 #201d1d，标题字体 Berkeley Mono。"

colors:
  primary: "#201d1d"
  on-primary: "#fdfcfc"
  ink: "#201d1d"
  ink-deep: "#0f0000"
  charcoal: "#302c2c"
  body: "#424245"
  mute: "#646262"
  stone: "#6e6e73"
  ash: "#9a9898"
  canvas: "#fdfcfc"
  surface-soft: "#f8f7f7"
  surface-card: "#f1eeee"
  surface-dark: "#201d1d"
  surface-dark-elevated: "#302c2c"
  hairline: "rgba(15,0,0,0.12)"
  hairline-strong: "#646262"
  on-dark: "#fdfcfc"
  on-dark-mute: "#9a9898"
  accent: "#007aff"
  accent-hover: "#0056b3"
  accent-active: "#004085"
  warning: "#ff9f0a"
  warning-hover: "#cc7f08"
  warning-active: "#995f06"
  danger: "#ff3b30"
  danger-hover: "#d70015"
  danger-active: "#a50011"
  success: "#30d158"

typography:
  display-xl:
    fontFamily: Berkeley Mono
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  heading-md:
    fontFamily: Berkeley Mono
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.5
    letterSpacing: 0
  body-md:
    fontFamily: Berkeley Mono
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-strong:
    fontFamily: Berkeley Mono
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  body-tight:
    fontFamily: Berkeley Mono
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0
  link-md:
    fontFamily: Berkeley Mono
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  button-md:
    fontFamily: Berkeley Mono
    fontSize: 16px
    fontWeight: 500
    lineHeight: 2
    letterSpacing: 0
  caption-md:
    fontFamily: Berkeley Mono
    fontSize: 14px
    fontWeight: 400
    lineHeight: 2
    letterSpacing: 0

rounded:
  none: 0px
  sm: 4px
  full: 9999px

spacing:
  xxs: 1px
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
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 4px 20px
    height: 36px
  button-primary-active:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.sm}"
    padding: 4px 20px
  button-tab:
    backgroundColor: "transparent"
    textColor: "{colors.mute}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
    padding: 8px 16px
  button-tab-active:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.none}"
  button-disabled:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ash}"
    rounded: "{rounded.sm}"
  badge-news:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.sm}"
    padding: 2px 8px
  text-input:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
    height: 40px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
  textarea:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px
  install-snippet:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 12px 16px
  hero-tui-mockup:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 64px 32px
  tui-prompt-row:
    backgroundColor: "{colors.surface-dark-elevated}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 8px 12px
  list-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 8px 0px
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 12px 0px
  testimonial-row:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: 16px 20px
  chart-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.none}"
    padding: 16px
  primary-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-strong}"
    rounded: "{rounded.none}"
    height: 56px
  footer-section:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.caption-md}"
    rounded: "{rounded.none}"
    padding: 32px 0px
  link-inline:
    textColor: "{colors.ink}"
    typography: "{typography.link-md}"
  badge-section-label:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.none}"
---

# 开源代码风 · OpenCode-design-analysis

**定位**：100% Berkeley Mono typography across every；Warm cream #fdfcfc as the only body；Single dark surface reserved exclusively

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #201d1d | brand's only "color." Headlines, body text, primary CTA fill… |
| on-primary | #fdfcfc | primary 上的文字 |
| ink | #201d1d | headlines, body text, primary nav links, button text on light… |
| ink-deep | #0f0000 | pressed-state for the primary CTA |
| charcoal | #302c2c | subtly softer body where pure ink is too heavy |
| body | #424245 | default paragraph text and FAQ answers |
| mute | #646262 | tab labels (default state), metadata, footer link text, in-list… |
| stone | #6e6e73 | least-emphasis utility text, breadcrumb separators |
| ash | #9a9898 | disabled text and secondary annotation in dark TUI mockup, also… |
| canvas | #fdfcfc | brand's signature warm white |
| surface-soft | #f8f7f7 | text-input default background, testimonial row fill… |
| surface-card | #f1eeee | install-snippet pill, disabled button fill, slightly-elevated… |
| surface-dark | #201d1d | hero TUI mockup background and the dark CTA pill on the home… |
| surface-dark-elevated | #302c2c | prompt-row inside the hero TUI mockup, one notch lighter than… |
| hairline | rgba(15,0,0,0.12) |  |
| hairline-strong | #646262 | tab strip's bottom rule and stronger inline divider |
| on-dark | #fdfcfc | dark 上的文字 |
| on-dark-mute | #9a9898 | dark-mute 上的文字 |
| accent | #007aff | primary informational signal, in-product link color, TUI… |
| accent-hover | #0056b3 | pressed informational link |
| accent-active | #004085 | deeply-pressed informational state |
| warning | #ff9f0a | caution callouts |
| warning-hover | #cc7f08 | pressed caution |
| warning-active | #995f06 | deeply-pressed caution |
| danger | #ff3b30 | destructive confirmation, error state |
| danger-hover | #d70015 | pressed destructive |
| danger-active | #a50011 | deeply-pressed destructive |
| success | #30d158 | positive confirmation, in-TUI success indicator |

## 字体

字体族：Berkeley Mono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 38px | 700 | 1.5 | 0 | Hero headline ("The open source AI coding agent") |
| heading-md | 16px | 700 | 1.5 | 0 | Section label ("What is OpenCode?", "FAQ", "Built for privacy first") |
| body-md | 16px | 400 | 1.5 | 0 | Body copy, paragraph text, list-row text, install-snippet code |
| body-strong | 16px | 500 | 1.5 | 0 | Inline emphasis, primary nav link, tab-label active |
| body-tight | 16px | 500 | 1 | 0 | Compact label rendered without breathing room |
| link-md | 16px | 400 | 1.5 | 0 | Inline anchor link in body prose |
| button-md | 16px | 500 | 2 | 0 | Every button label across the system |
| caption-md | 14px | 400 | 2 | 0 | Footer link text, badge label, copyright row, chart caption |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：1px / 4px / 8px / 12px / 16px / 24px / 32px / 96px

- Base unit: 8px (with finer 1/2/4px steps available for tight inline gaps).
- Universal section rhythm: every page in the set uses 96px (96px) as the vertical gap between major content blocks. This is the largest spacing token in the system and is the dominant layout cue across the home, /zen, and /enterprise pages.
- Section internal padding: content rows inside a section sit at 16px (16px) vertical with no horizontal padding
- Max width: ~960px content column for body sections; the dark hero TUI mockup is full-bleed within an outer ~1100px content frame.
- Two-column split: /enterprise pairs a left text block (~360px wide) with a right-aligned form column (~480px wide). The home page is single-column reading.
- Footer: 5-up horizontal link row (GitHub / Docs / Changelog / Discord / X) at desktop, collapsing to 2-up at tablet and 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Sections, hero TUI mockup, primary nav, footer, list rows — every container that isn't a button |
| sm | 4px | Every interactive element — primary CTA, secondary CTA, text inputs, install snippet, badges, prompt rows |
| full | 9999px | Avatar circles in testimonials |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No border, no shadow | Default for body sections, list rows, hero text block, footer |
| 1 — Hairline rule | 1px solid `rgba(15,0,0,0.12)` (translucent warm tint) | Section dividers, between major content blocks |
| 2 — Hairline strong | 1px solid `#646262` | Tab strip bottom rule, in-list emphasized divider |
| 3 — Inverted dark | `#201d1d` fill | Hero TUI mockup, dark CTA pill — the system's only "elevated" surface uses color, not shadow |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #201d1d | #fdfcfc | 16px | 4px | 4px 20px |  | the universal OpenCode CTA |
| button-primary-active | #0f0000 | #fdfcfc | 16px | 4px |  |  |  |
| button-secondary | #fdfcfc | #201d1d | 16px | 4px | 4px 20px | 1px solid #646262… | outlined alternative |
| button-tab | transparent | #646262 | 16px | 0px | 8px 16px |  |  |
| button-tab-active | transparent | #201d1d | 16px | 0px |  |  |  |
| button-disabled | #f1eeee | #9a9898 |  | 4px |  |  | 禁用态 |
| badge-news | #201d1d | #fdfcfc | 14px | 4px | 2px 8px |  | small dark chip in the news/announcement strip |
| text-input | #f8f7f7 | #201d1d | 16px | 4px | 8px 12px |  | 输入框 |
| text-input-focused | #fdfcfc | #201d1d |  | 4px |  |  | 聚焦态 |
| textarea | #f8f7f7 | #201d1d | 16px | 4px | 12px |  |  |
| install-snippet | #f1eeee | #201d1d | 16px | 4px | 12px 16px |  | the home page's signature install code block |
| hero-tui-mockup | #201d1d | #fdfcfc | 16px | 0px | 64px 32px |  | the home page's signature TUI preview |
| tui-prompt-row | #302c2c | #fdfcfc | 16px | 4px | 8px 12px |  | the inset command line inside the TUI mockup |
| list-row | #fdfcfc | #424245 | 16px | 0px | 8px 0px |  | feature/benefit row with ASCII bracket bullet |
| faq-row | #fdfcfc | #201d1d | 16px | 0px | 12px 0px |  | FAQ entry with bracket toggle |
| testimonial-row | #f8f7f7 | #424245 | 16px | 4px | 16px 20px |  | `/zen` peer-quote row |
| chart-tile | #fdfcfc | #424245 | 14px | 0px | 16px |  | the stat-block sparse-line chart |
| primary-nav | #fdfcfc | #201d1d | 16px | 0px | 56px |  |  |
| footer-section | #fdfcfc | #424245 | 14px | 0px | 32px 0px |  |  |
| link-inline |  | #201d1d | 16px |  |  |  | body-prose anchor link |
| badge-section-label | transparent | #201d1d | 16px | 0px |  |  | bracketed section header |

## 必须

- Render every text role in Berkeley Mono
- Keep #fdfcfc as the only body background
- Use ASCII bracket markers ([+], [-], [x], +, −) as bullets, toggles, and section glyphs
- Anchor the dark hero-tui-mockup exactly once per landing page as the hero centerpiece
- Reserve #007aff (Apple Blue) and the rest of the semantic ramp for in-TUI states; marketing…
- Use 4px (4px) on every interactive element and 0px (0px) on every container
- Stack content sections at 96px (96px) rhythm with only 1px rgba(15,0,0,0.12) rules…

## 禁止

- Don't introduce a sans-serif body font, a display face, or an italic style
- Don't add drop shadows, gradients, or atmospheric backgrounds
- Don't replace the ASCII bracket markers with SVG icons
- Don't use the semantic accent ramp (#007aff, #ff9f0a, #ff3b30…
- Don't pad cards with 24px+ internal padding
- Don't render the OpenCode wordmark as a vector logo
- Don't fill the hero TUI mockup with photography or illustration

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| desktop-large | 1280px+ | Default — 960px content column, 5-up footer link grid |
| desktop | 1024px | Same layout; nav remains horizontal |
| tablet | 850px | Footer collapses to 2-up grid; `/enterprise` two-column form stacks |
| tablet-narrow | 768px | Primary nav becomes hamburger drawer; Download CTA stays visible |
| mobile | 640px | Single-column everything; hero display drops 38px → ~28px; section padding tightens |

- Primary nav: desktop horizontal cluster → tablet-narrow hamburger drawer at 768px. The dark "Download" CTA stays visible at all widths.
- Hero TUI mockup: maintains its full-bleed dark surface at every breakpoint; the ASCII wordmark scales proportionally and the keybinding-hint row may wrap to two lines on narrow screens.
- Install snippet + tab strip: desktop fixed-width pill → mobile full-width pill with horizontal scroll on the tab strip if labels overflow.
- Footer: 5-up horizontal link grid → 2-up at tablet → 1-up at mobile (each link becomes a full-width row).
- /enterprise two-column layout: desktop 50/50 → tablet stacks to single-column with the form below the text block.
- Section padding: 96px (96px) desktop → 64px tablet → 48px mobile.

## 其他参数

- Open-source substitutes that approximate its metrics within ~3% at body sizes:
