---
version: alpha
name: Ollama-design-analysis
description: "本地部署极简：浅色界面，画布 #ffffff，主色 #000000，正文色 #000000，标题字体 SF Pro Rounded，卡片圆角 12px。"

colors:
  primary: "#000000"
  on-primary: "#ffffff"
  ink: "#000000"
  ink-deep: "#090909"
  charcoal: "#525252"
  body: "#737373"
  mute: "#a3a3a3"
  canvas: "#ffffff"
  surface-soft: "#fafafa"
  surface-card: "#ffffff"
  hairline: "#e5e5e5"
  hairline-strong: "#d4d4d4"
  on-dark: "#ffffff"
  on-dark-mute: "rgba(255,255,255,0.7)"
  surface-dark: "#171717"
  focus-ring: "rgba(59,130,246,0.5)"
  link: "#000000"
  link-mute: "#737373"
  terminal-red: "#ff5f56"
  terminal-yellow: "#ffbd2e"
  terminal-green: "#27c93f"

typography:
  display-xl:
    fontFamily: SF Pro Rounded
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.11
    letterSpacing: 0
  display-lg:
    fontFamily: SF Pro Rounded
    fontSize: 30px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0
  heading-lg:
    fontFamily: SF Pro Rounded
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: 0
  heading-md:
    fontFamily: ui-sans-serif
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  heading-sm:
    fontFamily: ui-sans-serif
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.56
    letterSpacing: 0
  body-md:
    fontFamily: ui-sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-strong:
    fontFamily: ui-sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: ui-sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  body-sm-strong:
    fontFamily: ui-sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0
  caption-sm:
    fontFamily: ui-sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: 0
  code-md:
    fontFamily: ui-monospace
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  code-sm:
    fontFamily: ui-monospace
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0
  button-md:
    fontFamily: ui-sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0

rounded:
  none: 0px
  sm: 6px
  md: 8px
  lg: 12px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section: 88px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 20px
    height: 36px
  button-primary-active:
    backgroundColor: "{colors.ink-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 20px
    height: 36px
  button-pill-on-dark:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.full}"
    padding: 8px 20px
  button-disabled:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.mute}"
    rounded: "{rounded.full}"
  search-pill:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: 8px 16px
    height: 36px
  search-pill-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: 8px 16px
    height: 40px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
  install-snippet:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.code-md}"
    rounded: "{rounded.full}"
    padding: 12px 20px
    height: 48px
  command-tag:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.code-sm}"
    rounded: "{rounded.full}"
    padding: 6px 12px
  terminal-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.code-sm}"
    rounded: "{rounded.lg}"
    padding: 16px
  terminal-traffic-lights:
    rounded: "{rounded.full}"
    size: 12px
  pricing-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-card-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  feature-bullet:
    textColor: "{colors.charcoal}"
    typography: "{typography.body-sm}"
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 16px 0px
  link-inline:
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
  link-mute:
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
  primary-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.none}"
    height: 56px
  footer-section:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.caption-sm}"
    rounded: "{rounded.none}"
    padding: 32px 24px
  cta-strip-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.heading-lg}"
    rounded: "{rounded.lg}"
    padding: 24px 32px
---

# 本地部署极简 · Ollama-design-analysis

**定位**：Paper-white #ffffff end-to-end with；Center-aligned hero with；Pill geometry everywhere: every button and

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 | brand |
| on-primary | #ffffff | primary 上的文字 |
| ink | #000000 | all headlines, primary nav links, button text on light… |
| ink-deep | #090909 | pressed-state black for the primary pill |
| charcoal | #525252 | list-item text and disabled-state secondary copy |
| body | #737373 | default body color for paragraph copy, FAQ answers, footer link… |
| mute | #a3a3a3 | caption text, command-line "comment" gray inside terminal… |
| canvas | #ffffff | page itself |
| surface-soft | #fafafa | install-snippet pill background, search pill, secondary chip… |
| surface-card | #ffffff |  |
| hairline | #e5e5e5 | 1px card border, divider line above footer, divider between FAQ… |
| hairline-strong | #d4d4d4 | rare slightly stronger divider where extra separation is needed… |
| on-dark | #ffffff | primary text on #171717 |
| on-dark-mute | rgba(255,255,255,0.7) | dark-mute 上的文字 |
| surface-dark | #171717 | dark "Max" pricing card and dark CTA strips |
| focus-ring | rgba(59,130,246,0.5) |  |
| link | #000000 |  |
| link-mute | #737373 |  |
| terminal-red | #ff5f56 | close-window dot |
| terminal-yellow | #ffbd2e | minimize dot |
| terminal-green | #27c93f | zoom dot |

## 字体

字体族：SF Pro Rounded、ui-sans-serif、ui-monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 36px | 500 | 1.11 | 0 | Hero headline ("The easiest way to build with open models") |
| display-lg | 30px | 500 | 1.2 | 0 | Major section headlines ("Pricing", "Frequently asked questions") |
| heading-lg | 24px | 600 | 1.33 | 0 | Section subheading inside body ("Automate your work", "Start local. Scale cloud.") |
| heading-md | 20px | 500 | 1.4 | 0 | Pricing tier name ("Free", "Pro", "Max"), card title |
| heading-sm | 18px | 500 | 1.56 | 0 | FAQ question label, in-card subtitle |
| body-md | 16px | 400 | 1.5 | 0 | Default body, FAQ answers, paragraph copy |
| body-strong | 16px | 500 | 1.5 | 0 | Inline emphasis, primary-nav link |
| body-sm | 14px | 400 | 1.43 | 0 | Feature bullet ("Access larger models on data-center-grade hardware"), footer link |
| body-sm-strong | 14px | 500 | 1.43 | 0 | Button label, pricing-card eyebrow ("Solve harder tasks, faster") |
| caption-sm | 12px | 400 | 1.33 | 0 | Footer copyright row, smallest meta text |
| code-md | 16px | 400 | 1.5 | 0 | Install-snippet curl line, in-terminal command |
| code-sm | 14px | 400 | 1.43 | 0 | Terminal output line, inline <code> chips |
| button-md | 14px | 500 | 1 | 0 | Every button label across the system |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 88px

- Base unit: 8px (with finer 2/4/6px steps available for tight inline gaps)
- Universal section rhythm: every page uses 88px (88px) as the vertical gap between major content blocks (hero → automate → start local/scale cloud → your data stays yours → get-started footer call). This is the single largest spacing token in the system and it is used liberally.
- Card internal padding: pricing cards sit at 32px (32px) all around; FAQ rows use 16px (16px) vertical with no horizontal padding.
- Max width: ~720px content column on the home page (the whole page is laid out as a single narrow reading column with optional 2-column splits inside specific sections).
- Pricing grid: 3-up cards at desktop with a max content width of ~960px; collapses to 1-up below 768px.
- Automate-your-work split: desktop 50/50 left-text/right-terminal-mockup; mobile stacks vertical with the terminal below the text.
- FAQ: single-column stacked rows, full-width within the 720px content column.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Nav, footer, FAQ row dividers — flat structural lines |
| sm | 6px | Inline code chips, command tags |
| md | 8px | Rare medium-radius surfaces (e.g., dropdown panels) |
| lg | 12px | Pricing cards, terminal mockup card |
| full | 9999px | Every button, every pill input, install-snippet pill, search pill, traffic-light dots |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No border, no shadow | Hero, automate-your-work, your-data-stays-yours, footer — the dominant treatment across the page |
| 1 — Hairline border | 1px solid `#e5e5e5` | Pricing cards, FAQ row dividers, terminal mockup card |
| 2 — Inverted dark | `#171717` fill | Dark "Max" pricing card and dark CTA strip — the system's only "elevated" surfaces use color, not shadow |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #000000 | #ffffff | 14px | 9999px | 8px 20px |  | the universal Ollama CTA |
| button-primary-active | #090909 | #ffffff | 14px | 9999px |  |  |  |
| button-secondary | #ffffff | #000000 | 14px | 9999px | 8px 20px |  | outline alternative on light canvas |
| button-pill-on-dark | #ffffff | #000000 | 14px | 9999px | 8px 20px |  | white pill on dark surface |
| button-disabled | #fafafa | #a3a3a3 |  | 9999px |  |  | 禁用态 |
| search-pill | #fafafa | #000000 | 14px | 9999px | 8px 16px |  |  |
| search-pill-focused | #ffffff | #000000 |  | 9999px |  |  | 聚焦态 |
| text-input | #ffffff | #000000 | 16px | 9999px | 8px 16px |  | 输入框 |
| text-input-focused | #ffffff | #000000 |  | 9999px |  |  | 聚焦态 |
| install-snippet | #fafafa | #000000 | 16px | 9999px | 12px 20px |  | the signature install pill |
| command-tag | #fafafa | #000000 | 14px | 9999px | 6px 12px |  | small inline command chip |
| terminal-card | #ffffff | #000000 | 14px | 12px | 16px |  | the home page's only "product preview" |
| terminal-traffic-lights |  |  |  | 9999px |  |  |  |
| pricing-card | #ffffff | #000000 | 16px | 12px | 32px |  | Free / Pro tiers |
| pricing-card-dark | #171717 | #ffffff | 16px | 12px | 32px |  | Max tier (inverted) |
| feature-bullet |  | #525252 | 14px |  |  | 无边框 | pricing card list item |
| faq-row | #ffffff | #000000 | 16px | 0px | 16px 0px | 1px bottom border | `/pricing` FAQ entry |
| link-inline |  | #000000 | 16px |  |  |  | body-prose anchor link |
| link-mute |  | #737373 | 14px |  |  |  | secondary anchor in long-form prose |
| primary-nav | #ffffff | #000000 | 14px | 0px | 56px |  |  |
| footer-section | #ffffff | #737373 | 12px | 0px | 32px 24px |  |  |
| cta-strip-dark | #171717 | #ffffff | 24px | 12px | 24px 32px |  | rare dark CTA band |

## 必须

- Treat the page like a Markdown document: single reading column, plenty of 88px air…
- Use button-primary (black pill) for every primary action
- Default to 9999px for any interactive element
- Use 36px SF Pro Rounded for the hero headline and 16px system…
- Reserve pricing-card-dark (the inverted dark surface) for exactly one "look here"…
- Render install commands and CLI examples inside install-snippet or…
- Keep the llama mascot the only illustration in the system

## 禁止

- Don't introduce gradients, drop shadows, or atmospheric backgrounds
- Don't add brand colors
- Don't soften pills or sharpen cards
- Don't lift cards with shadows
- Don't replace ui-sans-serif with a branded display body face
- Don't fill long-form pages with marketing chrome

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| desktop-large | 1280px+ | Default desktop — 720px content column, 3-up pricing grid |
| desktop | 1024px | Same layout; nav remains horizontal |
| tablet | 850px | Pricing collapses from 3-up to 2-up + 1; nav search pill compresses |
| tablet-narrow | 768px | Pricing collapses to 1-up stacked; primary nav becomes hamburger |
| mobile | 640px | Hero headline drops from `36px` (36px) to ~28px; install-snippet wraps; section padding tightens |

- Primary nav: desktop horizontal → tablet-narrow hamburger drawer at 768px. The black "Download" CTA stays visible at all widths; it never collapses into the menu.
- Search pill: desktop fixed width ~360px → tablet compressed to ~240px → mobile collapses to icon-only with a full-width overlay on tap.
- Pricing grid: 3-up → 2+1 → 1-up stacked at 850, 768, and below. The dark "Max" card stays in its inverted treatment at every breakpoint.
- Automate-your-work split: desktop 50/50 → tablet stacks vertical with text above terminal mockup.
- Hero headline: 36px (36px) at desktop, scaling to ~28px at mobile with line-height holding at ~1.15.
- Section spacing: 88px (88px) desktop → 64px tablet → 48px mobile.

## 其他参数

- ~80–120px on the hero,
- giving an effective tappable area of ~36×80px which exceeds the 44×44px AAA threshold via the inline padding.
- The only image asset is the llama mascot (raster PNG at multiple resolutions: 16/32/48/64/180/192/512px).
