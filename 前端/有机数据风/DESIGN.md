---
version: alpha
name: Clay-design-analysis
description: "有机数据风：浅色界面，画布 #fffaf0，主色 #0a0a0a，正文色 #0a0a0a，标题字体 Plain Black, Inter, sans-serif，卡片圆角 16px。"

colors:
  primary: "#0a0a0a"
  primary-active: "#1f1f1f"
  primary-disabled: "#e5e5e5"
  ink: "#0a0a0a"
  body: "#3a3a3a"
  body-strong: "#1a1a1a"
  muted: "#6a6a6a"
  muted-soft: "#9a9a9a"
  hairline: "#e5e5e5"
  hairline-soft: "#f0f0f0"
  canvas: "#fffaf0"
  surface-soft: "#faf5e8"
  surface-card: "#f5f0e0"
  surface-strong: "#ebe6d6"
  surface-dark: "#0a1a1a"
  surface-dark-elevated: "#1a2a2a"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-dark-soft: "#a0a0a0"
  brand-pink: "#ff4d8b"
  brand-teal: "#1a3a3a"
  brand-lavender: "#b8a4ed"
  brand-peach: "#ffb084"
  brand-ochre: "#e8b94a"
  brand-mint: "#a4d4c5"
  brand-coral: "#ff6b5a"
  success: "#22c55e"
  warning: "#f59e0b"
  error: "#ef4444"

typography:
  display-xl:
    fontFamily: "Plain Black, Inter, sans-serif"
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -2.5px
  display-lg:
    fontFamily: "Plain Black, Inter, sans-serif"
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -2px
  display-md:
    fontFamily: "Plain Black, Inter, sans-serif"
    fontSize: 40px
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: -1px
  display-sm:
    fontFamily: "Plain Black, Inter, sans-serif"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.5px
  title-lg:
    fontFamily: "Inter, sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.3px
  title-md:
    fontFamily: "Inter, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  title-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0
  body-md:
    fontFamily: "Inter, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  body-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0
  caption:
    fontFamily: "Inter, sans-serif"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  caption-uppercase:
    fontFamily: "Inter, sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 1.5px
  button:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0
  nav-link:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0

rounded:
  xs: 6px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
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
    padding: 12px 20px
    height: 44px
  button-primary-active:
    backgroundColor: "{colors.primary-active}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
  button-primary-disabled:
    backgroundColor: "{colors.primary-disabled}"
    textColor: "{colors.muted}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 44px
  button-on-color:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    padding: 12px 20px
    height: 44px
  button-text-link:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.button}"
  text-link:
    backgroundColor: transparent
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
  top-nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    height: 64px
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: 96px
  hero-illustration-card:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
  feature-card-pink:
    backgroundColor: "{colors.brand-pink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  feature-card-teal:
    backgroundColor: "{colors.brand-teal}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  feature-card-lavender:
    backgroundColor: "{colors.brand-lavender}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  feature-card-peach:
    backgroundColor: "{colors.brand-peach}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  feature-card-ochre:
    backgroundColor: "{colors.brand-ochre}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  feature-card-cream:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.xl}"
    padding: 32px
  product-mockup-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  testimonial-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  pricing-tier-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  pricing-tier-card-featured:
    backgroundColor: "{colors.brand-teal}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 12px 16px
    height: 44px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  category-tab:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  category-tab-active:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.pill}"
  badge-pill:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  expert-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  cta-band-illustrated:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    rounded: "{rounded.xl}"
    padding: 80px
  footer:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: 80px
---

# 有机数据风 · Clay-design-analysis

**定位**：Cream-tinted white canvas . The warmth；Dark navy/black primary CTAs . Buttons；6-color saturated feature card palette:

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #0a0a0a | All primary CTAs, h1/h2 ink type |
| primary-active | #1f1f1f |  |
| primary-disabled | #e5e5e5 | 禁用态 |
| ink | #0a0a0a | Headlines and primary text |
| body | #3a3a3a | Default running-text |
| body-strong | #1a1a1a | Emphasized body, lead paragraphs |
| muted | #6a6a6a | Sub-headings, breadcrumbs, footer body |
| muted-soft | #9a9a9a | Captions, fine-print |
| hairline | #e5e5e5 | 1px borders on cards and inputs |
| hairline-soft | #f0f0f0 |  |
| canvas | #fffaf0 | default page floor |
| surface-soft | #faf5e8 | Footer and CTA-band background |
| surface-card | #f5f0e0 | Cream feature cards, testimonial cards |
| surface-strong | #ebe6d6 | Stronger cream for emphasized bands |
| surface-dark | #0a1a1a | Dark teal-tinted near-black for occasional dark cards (rare) |
| surface-dark-elevated | #1a2a2a | Elevated dark cards |
| on-primary | #ffffff | Text on primary buttons + dark feature cards (teal) |
| on-dark | #ffffff | dark 上的文字 |
| on-dark-soft | #a0a0a0 | dark-soft 上的文字 |
| brand-pink | #ff4d8b | Hot-pink feature card surface |
| brand-teal | #1a3a3a | Deep teal-green feature card |
| brand-lavender | #b8a4ed | Soft lavender feature card |
| brand-peach | #ffb084 | Warm peach feature card |
| brand-ochre | #e8b94a | Mustard / ochre feature card and illustration accents |
| brand-mint | #a4d4c5 | Mint accent on illustrations and small badges |
| brand-coral | #ff6b5a | Coral accent for highlights |
| success | #22c55e | Success states |
| warning | #f59e0b | Warning callouts |
| error | #ef4444 | Validation errors |

## 字体

字体族：Plain Black, Inter, sans-serif、Inter, sans-serif

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 72px | 500 | 1 | -2.5px | Homepage h1 ("Go to market with unique data") — Plain Black |
| display-lg | 56px | 500 | 1.05 | -2px | Section heads — Plain Black |
| display-md | 40px | 500 | 1.1 | -1px | Sub-section heads, product names |
| display-sm | 32px | 500 | 1.15 | -0.5px | CTA-band heads, feature card titles |
| title-lg | 24px | 600 | 1.3 | -0.3px | Pricing plan names, larger feature titles |
| title-md | 18px | 600 | 1.4 | 0 | Card titles, intro paragraphs |
| title-sm | 16px | 600 | 1.4 | 0 | Small card titles, list labels |
| body-md | 16px | 400 | 1.55 | 0 | Default running-text |
| body-sm | 14px | 400 | 1.55 | 0 | Footer body, fine-print |
| caption | 13px | 500 | 1.4 | 0 | Badge labels, captions |
| caption-uppercase | 12px | 600 | 1.4 | 1.5px | Section labels, "FEATURED" badges |
| button | 14px | 600 | 1 | 0 | Standard button labels |
| nav-link | 14px | 500 | 1.4 | 0 | Top-nav menu items |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 32px · 48px · 96px.
- Section padding: 96px (96px) between major editorial bands.
- Card internal padding: 32px (32px) for feature cards and pricing tiers; 24px (24px) for testimonial and product mockup cards.
- Max content width: ~1280px centered.
- Editorial body: Single 12-column grid; hero often uses 7/5 split (h1 left, illustration right).
- Feature card grids: 3-up at desktop, 2-up at tablet, 1-up at mobile.
- Pricing grid: 3-4 up at desktop, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 6px | Small badges, dropdown items |
| sm | 8px | Small buttons, hairline-border accent |
| md | 12px | Standard CTA buttons, text inputs |
| lg | 16px | Content cards, testimonial cards, pricing tiers |
| xl | 24px | Feature cards (the saturated brand-color cards) |
| pill | 9999px | Category tabs, badge pills |
| full | 9999px | Avatars, icon buttons |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body sections, top nav, hero |
| Soft hairline | 1px `#e5e5e5` border | Inputs, small content cards |
| Saturated card | Brand pink/teal/lavender/peach/ochre fill — no shadow | Feature cards |
| Cream card | `#f5f0e0` background — no shadow | Testimonial, secondary cards |
| Subtle drop shadow | Faint shadow at low alpha | Hover-elevated states (rare) |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #0a0a0a | #ffffff | 14px | 12px | 12px 20px |  | Background `#0a0a0a` (near-black), text… |
| button-primary-active | #1f1f1f | #ffffff |  | 12px |  |  |  |
| button-primary-disabled | #e5e5e5 | #6a6a6a |  | 12px |  |  | 禁用态 |
| button-secondary | #fffaf0 | #0a0a0a | 14px | 12px | 12px 20px |  | Cream button with hairline outline |
| button-on-color | #fffaf0 | #0a0a0a | 14px | 12px | 12px 20px |  | White button used over saturated brand-color feature cards |
| button-text-link | transparent | #0a0a0a | 14px |  |  |  | Inline text button, no background |
| text-link | transparent | #0a0a0a | 16px |  |  |  | Inline body links in `#0a0a0a` with underline |
| top-nav | #fffaf0 | #0a0a0a | 14px |  | 64px |  | 64px tall, `#fffaf0` background |
| hero-band | #fffaf0 | #0a0a0a | 72px |  | 96px |  | Cream-canvas hero with 7-5 grid: h1 + sub-headline + button row on… |
| hero-illustration-card | #faf5e8 | #0a0a0a |  | 24px |  |  | Right-side artifact holding 3D claymation illustration (mountains… |
| feature-card-pink | #ff4d8b | #ffffff | 18px | 24px | 32px |  |  |
| feature-card-teal | #1a3a3a | #ffffff | 18px | 24px | 32px |  |  |
| feature-card-lavender | #b8a4ed | #0a0a0a | 18px | 24px | 32px |  |  |
| feature-card-peach | #ffb084 | #0a0a0a | 18px | 24px | 32px |  |  |
| feature-card-ochre | #e8b94a | #0a0a0a | 18px | 24px | 32px |  |  |
| feature-card-cream | #f5f0e0 | #0a0a0a | 18px | 24px | 32px |  | Lower-key feature card variant on `#f5f0e0` |
| product-mockup-card | #fffaf0 | #0a0a0a | 18px | 16px | 24px |  | Card showing actual Clay product UI (Claygent agent runs, sequencer… |
| testimonial-card | #f5f0e0 | #0a0a0a | 16px | 16px | 24px |  | Background `#f5f0e0` (cream), rounded `16px`… |
| pricing-tier-card | #fffaf0 | #0a0a0a | 24px | 16px | 32px |  | Background `#fffaf0` with hairline, rounded `16px`… |
| pricing-tier-card-featured | #1a3a3a | #ffffff | 24px | 16px | 32px |  | The featured tier flips to `#1a3a3a` (deep teal-green) |
| text-input | #fffaf0 | #0a0a0a | 16px | 12px | 12px 16px |  | Background `#fffaf0`, text `#0a0a0a`, type… |
| text-input-focused | #fffaf0 | #0a0a0a |  | 12px |  |  | Border thickens to ink for emphasis |
| category-tab | transparent | #6a6a6a | 14px | 9999px | 8px 16px |  |  |
| category-tab-active | #f5f0e0 | #0a0a0a | 14px | 9999px |  |  |  |
| badge-pill | #f5f0e0 | #0a0a0a | 13px | 9999px | 4px 12px |  | Small cream-fill pill labels in `13px` (13px / 500)… |
| expert-card | #fffaf0 | #0a0a0a | 18px | 16px | 24px |  | Background `#fffaf0` with hairline, rounded `16px`… |
| cta-band-illustrated | #faf5e8 | #0a0a0a | 40px | 24px | 80px |  | Pre-footer "Turn your growth ideas into reality today" band |
| footer | #faf5e8 | #3a3a3a | 14px |  | 80px |  | Cream-tinted footer (NOT dark navy unlike most SaaS sites) |

## 必须

- Anchor every page on the cream canvas (#fffaf0
- Use 3D claymation illustrations as hero artifacts
- Cycle saturated feature cards across the page
- Use Plain Black at weight 500 with negative letter-spacing on every display headline
- Show product UI fragments inside saturated feature cards
- Use cream footer (NOT dark)
- Anchor every band with 96px (96px) vertical rhythm

## 禁止

- Don't use cool grays for canvas
- Don't use a 7th brand-color card
- Don't bold display weight beyond 500
- Don't repeat the same brand-color card twice in a row
- Don't replace claymation illustrations with flat vector art
- Don't use a dark footer
- Don't add hover state styling beyond what the system already encodes

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hamburger nav; hero h1 72→36px; hero-illustration-card stacks below; feature grids 1-up; pricing 1-up |
| Tablet | 768–1024px | Top nav tightens; feature cards 2-up; pricing 2-up |
| Desktop | 1024–1440px | Full top-nav; 3-up feature cards; 3-up pricing tiers |
| Wide | > 1440px | Same as desktop with more breathing room; max content 1280px |

- Top nav collapses to hamburger at < 768px.
- Hero 7-5 grid → single-column on mobile.
- Feature card grids reduce columns rather than scaling.
- Saturated feature cards retain their colored fill at every breakpoint.
- Pricing tier cards collapse 4 → 2 → 1.

## 其他参数

- If Plain Black is unavailable, Inter at weight 500 with -0.05em letter-spacing is a usable approximation.
- | 9999px | 9999px / 50% | Avatars, icon buttons |
