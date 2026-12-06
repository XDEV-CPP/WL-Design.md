---
version: alpha
name: Cursor-design-analysis
description: "AI增强极简：浅色界面，画布 #f7f7f4，主色 #f54e00，正文色 #26251e，标题字体 'CursorGothic', system-ui, 'Helvetica Neue', Helvetica, Arial, sans-serif，卡片圆角 12px。"

colors:
  primary: "#f54e00"
  primary-active: "#d04200"
  ink: "#26251e"
  body: "#5a5852"
  body-strong: "#26251e"
  muted: "#807d72"
  muted-soft: "#a09c92"
  hairline: "#e6e5e0"
  hairline-soft: "#efeee8"
  hairline-strong: "#cfcdc4"
  canvas: "#f7f7f4"
  canvas-soft: "#fafaf7"
  surface-card: "#ffffff"
  surface-strong: "#e6e5e0"
  on-primary: "#ffffff"
  timeline-thinking: "#dfa88f"
  timeline-grep: "#9fc9a2"
  timeline-read: "#9fbbe0"
  timeline-edit: "#c0a8dd"
  timeline-done: "#c08532"
  semantic-error: "#cf2d56"
  semantic-success: "#1f8a65"

typography:
  display-mega:
    fontFamily: "'CursorGothic', system-ui, 'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -2.16px
  display-lg:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.72px
  display-md:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: -0.325px
  display-sm:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: -0.11px
  title-md:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  body-md:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-tracked:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.08px
  body-sm:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "'CursorGothic', sans-serif"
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
    fontFamily: "'CursorGothic', sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  nav-link:
    fontFamily: "'CursorGothic', sans-serif"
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
  section: 80px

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
    textColor: "{colors.ink}"
    typography: "{typography.button}"
  button-download:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.canvas}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 44px
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-mega}"
    padding: 80px
  ide-mockup-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 0
  ide-pane:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.body}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: 16px
  feature-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  comparison-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  timeline-pill-thinking:
    backgroundColor: "{colors.timeline-thinking}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  timeline-pill-grep:
    backgroundColor: "{colors.timeline-grep}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  timeline-pill-read:
    backgroundColor: "{colors.timeline-read}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  timeline-pill-edit:
    backgroundColor: "{colors.timeline-edit}"
    textColor: "{colors.ink}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  timeline-pill-done:
    backgroundColor: "{colors.timeline-done}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-uppercase}"
    rounded: "{rounded.pill}"
    padding: 4px 10px
  code-block:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    padding: 20px
  pricing-tier-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-featured:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.canvas}"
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
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 64px 48px
  footer-link:
    backgroundColor: transparent
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
---

# AI增强极简 · Cursor-design-analysis

**定位**：Warm cream canvas, not white. Ink is warm；Single CTA color: #f54e00 . Used；Display weight stays at 400

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #f54e00 | Primary CTA pills, wordmark, hero accent |
| primary-active | #d04200 | Press state |
| ink | #26251e | Display, body emphasis |
| body | #5a5852 | Default running-text |
| body-strong | #26251e | Same as ink |
| muted | #807d72 | Sub-titles |
| muted-soft | #a09c92 | Disabled text |
| hairline | #e6e5e0 | 1px divider |
| hairline-soft | #efeee8 | Lighter divider |
| hairline-strong | #cfcdc4 | Stronger panel outline |
| canvas | #f7f7f4 | Warm cream page floor |
| canvas-soft | #fafaf7 | IDE-pane background inside mockups |
| surface-card | #ffffff | Pure white card surface |
| surface-strong | #e6e5e0 | Badges, tag pills |
| on-primary | #ffffff | White text on Cursor Orange |
| timeline-thinking | #dfa88f | Peach |
| timeline-grep | #9fc9a2 | Mint |
| timeline-read | #9fbbe0 | Pastel blue |
| timeline-edit | #c0a8dd | Lavender |
| timeline-done | #c08532 | Warm gold |
| semantic-error | #cf2d56 | Validation errors |
| semantic-success | #1f8a65 | Confirmation indicators |

## 字体

字体族：'CursorGothic', system-ui, 'Helvetica Neue', Helvetica, Arial, sans-serif、'CursorGothic', sans-serif、'JetBrains Mono', 'Fira Code', monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-mega | 72px | 400 | 1.1 | -2.16px | Homepage hero h1 |
| display-lg | 36px | 400 | 1.2 | -0.72px | Section heads |
| display-md | 26px | 400 | 1.25 | -0.325px | Sub-section heads |
| display-sm | 22px | 400 | 1.3 | -0.11px | Card group titles |
| title-md | 18px | 600 | 1.4 | 0 | Component titles |
| title-sm | 16px | 600 | 1.4 | 0 | List labels |
| body-md | 16px | 400 | 1.5 | 0 | Default body |
| body-tracked | 16px | 400 | 1.5 | 0.08px | Tracked editorial body |
| body-sm | 14px | 400 | 1.5 | 0 | Footer body |
| caption | 13px | 400 | 1.4 | 0 | Photo captions |
| caption-uppercase | 11px | 600 | 1.4 | 0.88px | Section labels, timeline pill labels |
| code | 13px | 400 | 1.5 | 0 | Code blocks — JetBrains Mono |
| button | 14px | 500 | 1.0 | 0 | CTA pill labels |
| nav-link | 14px | 500 | 1.4 | 0 | Top-nav menu |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 48px / 80px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 20px · 24px · 32px · 48px · 80px.
- Section padding: 80px.
- Max content width: ~1200px.
- Editorial body: 12-column grid.
- Feature card grids: 2-up at desktop for splits, 3-up for benefits.
- Footer: 5-column at desktop.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Reserved |
| xs | 4px | Inline tags |
| sm | 6px | Compact rows |
| md | 8px | CTA buttons, form inputs |
| lg | 12px | Cards, IDE panes |
| xl | 16px | Larger feature cards (rare) |
| pill | 9999px | Timeline pills, badges |
| full | 9999px | Avatars (rare) |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat (canvas) | `#f7f7f4` (#f7f7f4) | Body bands, footer |
| Card | `#ffffff` (#ffffff) | Content cards |
| Hairline border | 1px `#e6e5e0` | Card outlines, dividers |
| IDE pane | `#fafaf7` (#fafaf7) | Inside IDE mockup cards |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| top-nav | #f7f7f4 | #26251e | 14px |  | 64px |  | Background `#f7f7f4`, text `#26251e`, height 64px |
| button-primary | #f54e00 | #ffffff | 14px | 8px | 10px 18px |  | The signature Cursor Orange CTA |
| button-primary-active | #d04200 | #ffffff |  | 8px |  |  | Background `#d04200` |
| button-secondary | #ffffff | #26251e | 14px | 8px | 9px 17px |  | White card pill on cream canvas |
| button-tertiary-text | transparent | #26251e | 14px |  |  |  | Inline ink text link |
| button-download | #26251e | #f7f7f4 | 14px | 8px | 12px 20px |  | Background `#26251e`, text `#f7f7f4`, padding 12px ×… |
| hero-band | #f7f7f4 | #26251e | 72px |  | 80px |  | Background `#f7f7f4`, full-width display headline in… |
| ide-mockup-card | #ffffff | #26251e |  | 12px |  |  | A white card containing a multi-pane IDE mockup (sidebar + main… |
| ide-pane | #fafaf7 | #5a5852 | 13px | 8px | 16px |  | Individual IDE pane inside the mockup |
| feature-card | #ffffff | #26251e | 18px | 12px | 24px |  | Background `#ffffff`, text `#26251e`, type… |
| comparison-card | #ffffff | #26251e | 16px | 12px | 24px |  | Side-by-side "Cursor vs other tools" card |
| timeline-pill-thinking | #dfa88f | #26251e | 11px | 9999px | 4px 10px |  | Background `#dfa88f`, text `#26251e`, type… |
| timeline-pill-grep | #9fc9a2 | #26251e | 11px | 9999px | 4px 10px |  | Same shape, background `#9fc9a2` |
| timeline-pill-read | #9fbbe0 | #26251e | 11px | 9999px | 4px 10px |  | Background `#9fbbe0` |
| timeline-pill-edit | #c0a8dd | #26251e | 11px | 9999px | 4px 10px |  | Background `#c0a8dd` |
| timeline-pill-done | #c08532 | #ffffff | 11px | 9999px | 4px 10px |  | Background `#c08532`, text `#ffffff` white |
| code-block | #ffffff | #26251e | 13px | 12px | 20px |  | Background `#ffffff`, text `#26251e` in… |
| pricing-tier-card | #ffffff | #26251e | 16px | 12px | 32px |  | Background `#ffffff`, rounded `12px`, padding… |
| pricing-tier-featured | #26251e | #f7f7f4 | 16px | 12px | 32px |  | Background `#26251e`, text `#f7f7f4` |
| text-input | #ffffff | #26251e | 16px | 8px | 12px 16px |  | Background `#ffffff`, text `#26251e`, rounded… |
| badge-pill | #e6e5e0 | #26251e | 11px | 9999px | 4px 10px |  | Background `#e6e5e0`, text `#26251e`, type… |
| cta-band | #f7f7f4 | #26251e | 36px |  | 96px |  | Pre-footer "Try Cursor now" band |
| testimonial-card | #ffffff | #5a5852 | 16px | 12px | 24px |  | Background `#ffffff`, text `#5a5852`, rounded… |
| footer | #f7f7f4 | #5a5852 | 14px |  | 64px 48px |  | Background `#f7f7f4`, text `#5a5852` |
| footer-link | transparent | #5a5852 | 14px |  |  |  | Background transparent, text `#5a5852`, type… |

## 必须

- Reserve #f54e00 (Cursor Orange) for primary CTAs and brand wordmark
- Keep display weight at 400
- Use the cream #f7f7f4 page floor
- Render every code surface (inline, blocks, IDE panes) in JetBrains Mono
- Use timeline pastels only inside in-product agent visualizations

## 禁止

- Don't introduce a secondary brand action color
- Don't drop display to bold weights (700+)
- Don't add drop shadows
- Don't use timeline pastels on non-timeline UI
- Don't extract a CTA color from a third-party widget (cookie consent, OneTrust)

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 640px | Hero h1 72→32px; IDE mockup collapses to single pane preview; feature grid 1-up; nav hamburger. |
| Tablet | 640–1024px | Hero h1 56px; IDE mockup compresses; feature grid 2-up. |
| Desktop | 1024–1280px | Full hero h1 72px; full multi-pane IDE mockup; feature grid 3-up. |
| Wide | > 1280px | Content caps at 1200px. |

- Top nav switches to hamburger below 768px.
- IDE mockup multi-pane collapses to a single primary pane preview on mobile.
- Feature grid: 3-up → 2-up → 1-up.

## 其他参数

- Open-source substitute: Inter at weight 400 with letter-spacing -1.5%.
