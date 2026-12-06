---
version: alpha
name: Resend-design-analysis
description: "邮件开发风：深色界面，画布 #000000，主色 #fcfdff，正文色 #fcfdff，标题字体 Domaine Display，卡片圆角 12px。"

colors:
  primary: "#fcfdff"
  primary-on: "#000000"
  ink: "#fcfdff"
  body: "rgba(252,253,255,0.86)"
  charcoal: "rgba(252,253,255,0.7)"
  mute: "#a1a4a5"
  ash: "#888e90"
  stone: "#464a4d"
  on-light: "#000000"
  on-light-mute: "rgba(0,0,51,0.7)"
  canvas: "#000000"
  surface-card: "#0a0a0c"
  surface-elevated: "#101012"
  surface-deep: "#06060a"
  hairline: "rgba(255,255,255,0.06)"
  hairline-strong: "rgba(255,255,255,0.14)"
  divider-soft: "rgba(255,255,255,0.04)"
  accent-orange: "#ff801f"
  accent-orange-glow: "rgba(255,89,0,0.22)"
  accent-yellow: "#ffc53d"
  accent-blue: "#3b9eff"
  accent-blue-glow: "rgba(0,117,255,0.34)"
  accent-green: "#11ff99"
  accent-green-glow: "rgba(34,255,153,0.18)"
  accent-red: "#ff2047"
  accent-red-glow: "rgba(255,32,71,0.34)"
  link: "#3b9eff"
  surface-light: "#f1f7fe"

typography:
  display-xxl:
    fontFamily: Domaine Display
    fontSize: 96px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -0.96px
    fontFeature: "ss01, ss04, ss11"
  display-xl:
    fontFamily: Domaine Display
    fontSize: 76.8px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -0.768px
    fontFeature: "ss01, ss04, ss11"
  display-lg:
    fontFamily: ABC Favorit
    fontSize: 56px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -2.8px
    fontFeature: "ss01, ss04, ss11"
  heading-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: -0.4px
  heading-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.3px
  subtitle:
    fontFamily: ABC Favorit
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.3
    fontFeature: "ss01, ss04, ss11"
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: ABC Favorit
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.8px
    fontFeature: "ss01, ss04, ss11"
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
  button-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
  button-sm:
    fontFamily: ABC Favorit
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.43
    letterSpacing: 0.35px
    fontFeature: "ss01, ss03, ss04"
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
  caption-emph:
    fontFamily: Helvetica
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.0
  code-md:
    fontFamily: Geist Mono
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.6

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  xxxl: 48px
  section: 96px
  band: 128px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-on}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 36px
  button-primary-pressed:
    backgroundColor: "{colors.surface-light}"
    textColor: "{colors.primary-on}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
  button-ghost:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 8px 16px
    height: 36px
  button-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 7px 15px
    height: 36px
  text-input:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    padding: 10px 14px
    height: 40px
  hero-stripe:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xxl}"
    rounded: "{rounded.none}"
    padding: 96px 32px
  feature-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  feature-card-bordered:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-featured:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  code-window:
    backgroundColor: "{colors.surface-deep}"
    textColor: "{colors.body}"
    typography: "{typography.code-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  code-tab:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.charcoal}"
    typography: "{typography.code-md}"
    rounded: "{rounded.sm}"
    padding: 6px 12px
  email-mockup:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 0
  badge-pill:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.body}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 4px 10px
  status-dot:
    backgroundColor: "{colors.accent-green}"
    rounded: "{rounded.full}"
    size: 8px
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.none}"
    height: 64px
  sub-nav-pill:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.body}"
    typography: "{typography.button-sm}"
    rounded: "{rounded.full}"
    padding: 6px 14px
  contributor-avatar:
    backgroundColor: "{colors.surface-card}"
    rounded: "{rounded.full}"
    size: 32px
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.charcoal}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 32px
---

# 邮件开发风 · Resend-design-analysis

**定位**：Pure black canvas on every public page；A serif-led type system: Domaine Display at；Six accent glow colours used only as

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #fcfdff | brand's de facto accent |
| primary-on | #000000 | label colour on top of #fcfdff surfaces |
| ink | #fcfdff | primary text colour on the dark canvas |
| body | rgba(252,253,255,0.86) |  |
| charcoal | rgba(252,253,255,0.7) |  |
| mute | #a1a4a5 | supporting text and inactive labels |
| ash | #888e90 | tertiary text, footer copy |
| stone | #464a4d | disabled foreground |
| on-light | #000000 | label colour inside the rare email-mockup white cards |
| on-light-mute | rgba(0,0,51,0.7) | light-mute 上的文字 |
| canvas | #000000 | default page background |
| surface-card | #0a0a0c | standard inset card surface, just lighter than canvas to… |
| surface-elevated | #101012 | second elevation step used on featured pricing tiers and ghost… |
| surface-deep | #06060a | code window background |
| hairline | rgba(255,255,255,0.06) |  |
| hairline-strong | rgba(255,255,255,0.14) |  |
| divider-soft | rgba(255,255,255,0.04) |  |
| accent-orange | #ff801f |  |
| accent-orange-glow | rgba(255,89,0,0.22) |  |
| accent-yellow | #ffc53d | used in inline highlight strokes and "first-class developer… |
| accent-blue | #3b9eff |  |
| accent-blue-glow | rgba(0,117,255,0.34) |  |
| accent-green | #11ff99 |  |
| accent-green-glow | rgba(34,255,153,0.18) |  |
| accent-red | #ff2047 |  |
| accent-red-glow | rgba(255,32,71,0.34) |  |
| link | #3b9eff | inline link colour |
| surface-light | #f1f7fe | subtle blue-tinted off-white used as the active/pressed state… |

## 字体

字体族：Domaine Display、ABC Favorit、Inter、Helvetica、Geist Mono

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 96px | 400 | 1.0 | -0.96px | Home hero ("Email for developers"). One per page. |
| display-xl | 76.8px | 400 | 1.0 | -0.768px | Section openers ("Email reimagined", "Available today"). |
| display-lg | 56px | 400 | 1.2 | -2.8px | ABC Favorit display sub-titles. |
| heading-md | 24px | 500 | 1.5 | -0.4px | Card titles, section sub-titles. |
| heading-sm | 20px | 500 | 1.3 | -0.3px | List headers. |
| subtitle | 20px | 400 | 1.3 |  | Hero subtitles. |
| body-lg | 18px | 400 | 1.5 |  | Marketing prose. |
| body-md | 16px | 400 | 1.5 | -0.8px | ABC Favorit body. |
| body-sm | 14px | 400 | 1.43 |  | Captions, metadata. |
| button-md | 14px | 500 | 1.43 |  | Default button label. |
| button-sm | 14px | 500 | 1.43 | 0.35px | Pill labels, inline links. |
| caption | 12px | 400 | 1.5 |  | Footer disclosure, copyright. |
| caption-emph | 14px | 600 | 1.0 |  | Emphatic small caption — Helvetica fallback. |
| code-md | 13px | 400 | 1.6 |  | Code blocks, inline code. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px / 128px

- Base unit: 4px, with the working scale on multiples of 4 / 8 / 16.
- Tokens: 2px · 4px · 8px · 12px · 16px · 24px · 32px · 48px · 96px · 128px.
- Section padding: 96px (96px) vertical between bands; 128px (128px) on the hero stripe and closing footer transition.
- Card internal padding: 32px (32px) on feature-card, pricing-tier, and code-window.
- Max content width ≈ 1200px on body sections.
- Feature grid: 3 columns at desktop, 2 at tablet, 1 at mobile.
- Pricing: 3-tier grid centred at desktop; centre tier promotes to pricing-tier-featured (one-step-elevated surface).
- Code-story splits: a 2-up split — narrative copy left, code-window right — collapsing to stacked at < 1024px.
- Email mockup band: a single white card (640px max width) centred in the dark canvas with generous vertical padding to read like a print magazine inset.
- Whitespace is editorial and generous — full-bleed sections breathe at 96–128px so Domaine Display headlines have room to register at scale.
- Inside cards, padding stays at 32px so feature copy and code wells have a consistent rhythm with the outer grid.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Hero stripe, full-bleed bands, footer. |
| xs | 4px | Inline tags inside code wells. |
| sm | 6px | Code tabs, mid-size chips. |
| md | 8px | Buttons, form inputs. |
| lg | 12px | Feature cards, pricing tiers, code wells, email mockups. |
| xl | 16px | Larger feature panels. |
| full | 9999px | Pills, status dots, contributor avatars. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — flat | No shadow, no border | Default canvas, full-bleed bands. |
| 1 — surface card | `#0a0a0c` (`#0a0a0c`) + 1px `rgba(255,255,255,0.14)` | Feature cards, pricing tiers, form inputs. |
| 2 — elevated | `#101012` (`#101012`) + 1px `rgba(255,255,255,0.14)` | Featured pricing tier, ghost button. |
| 3 — code well | `#06060a` (`#06060a`) + 1px `rgba(255,255,255,0.14)` | Code window, terminal shells. |
| 4 — atmospheric glow | Low-opacity radial gradient (`{colors.accent-*-glow}`) anchored at section top | Section openers ("Integrate this weekend", "Email reimagined"). |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #fcfdff | #000000 | 14px | 8px | 8px 16px |  | white CTA |
| button-primary-pressed | #f1f7fe | #000000 | 14px | 8px |  |  | 按下态 |
| button-ghost | #101012 | #fcfdff | 14px | 8px | 8px 16px |  | translucent CTA |
| button-outline | #000000 | #fcfdff | 14px | 8px | 7px 15px |  | outlined CTA |
| text-input | #0a0a0c | #fcfdff | 14px | 8px | 10px 14px |  | default input |
| hero-stripe | #000000 | #fcfdff | 96px | 0px | 96px 32px |  | full-bleed hero |
| feature-card | #0a0a0c | #fcfdff | 16px | 12px | 32px |  | feature highlight card |
| feature-card-bordered | #0a0a0c | #fcfdff | 16px | 12px | 32px |  | outlined feature card |
| pricing-tier | #0a0a0c | #fcfdff | 16px | 12px | 32px |  | pricing tier card |
| pricing-tier-featured | #101012 | #fcfdff | 16px | 12px | 32px |  | recommended tier |
| code-window | #06060a | rgba(252,253,255,0.86) | 13px | 12px | 24px |  | code well |
| code-tab | #0a0a0c | rgba(252,253,255,0.7) | 13px | 6px | 6px 12px |  | code language tab |
| email-mockup | #0a0a0c | #fcfdff | 16px | 12px |  |  | email-card inset |
| badge-pill | #101012 | rgba(252,253,255,0.86) | 12px | 9999px | 4px 10px |  | neutral pill |
| status-dot | #11ff99 |  |  | 9999px |  |  | status indicator |
| nav-bar | #000000 | rgba(252,253,255,0.86) | 14px | 0px | 64px |  | top nav (desktop) |
| sub-nav-pill | #101012 | rgba(252,253,255,0.86) | 14px | 9999px | 6px 14px |  | pill-style sub-nav |
| contributor-avatar | #0a0a0c |  |  | 9999px |  |  | testimonial avatar |
| footer | #000000 | rgba(252,253,255,0.7) | 14px | 0px | 64px 32px |  | global footer |

## 必须

- Use #000000 (true black) as the default page background
- Reserve button-primary (white pill) as the only solid bright surface
- Set hero headlines in Domaine Display at 76–96px with lineHeight: 1.0 and ss01 / ss04 / ss11…
- Use ABC Favorit for marketing body, Inter for UI labels, Geist Mono for code
- Build elevation from translucent-white hairlines, not drop shadows
- Use {colors.accent-*-glow} tokens as low-opacity radial atmospheric washes
- Set buttons and inputs to 8px (8px); cards and code wells to 12px (12px); pills…
- Use the white email-mockup inset sparingly

## 禁止

- Don't use a near-black canvas
- Don't apply solid colour to atmospheric accent tokens
- Don't add drop shadows to feature cards or code wells
- Don't bump body weight to 600 for emphasis
- Don't render code outside code-window
- Don't loosen Domaine Display lineHeight past 1.0
- Don't introduce a secondary brand accent
- Don't bring photography front-and-centre

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Desktop XL | ≥ 1440px | Full max-width 1200 body, 3-up feature grid, side-by-side code-story splits. |
| Desktop | 1280–1439px | Container shrinks; xl side padding. |
| Tablet Large | 1024–1279px | Feature grid stays 3-up, code-story remains 2-up. |
| Tablet | 768–1023px | Feature grid 2-up, code-story stacks (narrative on top), pricing stacks vertically. |
| Mobile Large | 426–767px | Feature grid 1-up; nav collapses to hamburger; hero `96px` clamps to 56px. |
| Mobile | ≤ 425px | All grids 1-up, hero clamps to 44px, section padding `96px` collapses to 64px. |

- Top-level nav collapses to hamburger at < 1024px; the wordmark and button-primary stay anchored.
- Hero 96px clamps: 96px → 76px → 56px → 44px across the breakpoint ladder.
- Pricing 3-up stacks vertically at < 1024px with the featured tier remaining centre-stacked.
- Code-story splits switch from side-by-side to stacked at < 1024px, code well always second.
- Atmospheric glows scale with section width but maintain the same opacity — they fade naturally at small viewports.

## 其他参数

- 6% borders, 14% strong borders, 4% dividers — over a deep #06060a
- Inter Tight) typically default to looser tracking — apply -0.5% letter-spacing on body sizes to compensate.
- falling off to canvas black within ~600px vertical distance.
