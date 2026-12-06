---
version: alpha
name: Cal.com-design-analysis
description: "调度极简风：浅色界面，画布 #ffffff，主色 #111111，正文色 #111111，标题字体 Cal Sans, Inter, sans-serif，卡片圆角 12px。"

colors:
  primary: "#111111"
  primary-active: "#242424"
  primary-disabled: "#e5e7eb"
  ink: "#111111"
  body: "#374151"
  muted: "#6b7280"
  muted-soft: "#898989"
  hairline: "#e5e7eb"
  hairline-soft: "#f3f4f6"
  canvas: "#ffffff"
  surface-soft: "#f8f9fa"
  surface-card: "#f5f5f5"
  surface-strong: "#e5e7eb"
  surface-dark: "#101010"
  surface-dark-elevated: "#1a1a1a"
  on-primary: "#ffffff"
  on-dark: "#ffffff"
  on-dark-soft: "#a1a1aa"
  brand-accent: "#3b82f6"
  success: "#10b981"
  warning: "#f59e0b"
  error: "#ef4444"
  badge-orange: "#fb923c"
  badge-pink: "#ec4899"
  badge-violet: "#8b5cf6"
  badge-emerald: "#34d399"

typography:
  display-xl:
    fontFamily: "Cal Sans, Inter, sans-serif"
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -2px
  display-lg:
    fontFamily: "Cal Sans, Inter, sans-serif"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -1.5px
  display-md:
    fontFamily: "Cal Sans, Inter, sans-serif"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -1px
  display-sm:
    fontFamily: "Cal Sans, Inter, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.5px
  title-lg:
    fontFamily: "Inter, sans-serif"
    fontSize: 22px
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
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "Inter, sans-serif"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  code:
    fontFamily: "JetBrains Mono, ui-monospace, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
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
    height: 40px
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
    height: 40px
  button-icon-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 36px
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
  nav-pill-group:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.pill}"
    padding: 6px
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: 96px
  hero-app-mockup-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
  feature-card:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.title-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  feature-icon-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.title-sm}"
    rounded: "{rounded.lg}"
    padding: 24px
  product-mockup-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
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
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.title-lg}"
    rounded: "{rounded.lg}"
    padding: 32px
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 10px 14px
    height: 40px
  text-input-focused:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  category-tab:
    backgroundColor: transparent
    textColor: "{colors.muted}"
    typography: "{typography.nav-link}"
    padding: 8px 14px
    rounded: "{rounded.md}"
  category-tab-active:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.md}"
  avatar-circle:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: 36px
  badge-pill:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.pill}"
    padding: 4px 12px
  rating-stars:
    backgroundColor: transparent
    textColor: "{colors.badge-orange}"
    typography: "{typography.caption}"
  cta-band-light:
    backgroundColor: "{colors.surface-card}"
    textColor: "{colors.ink}"
    typography: "{typography.display-sm}"
    rounded: "{rounded.lg}"
    padding: 48px
  footer:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-dark-soft}"
    typography: "{typography.body-sm}"
    padding: 64px
---

# 调度极简风 · Cal.com-design-analysis

**定位**：White canvas with black primary CTA .；Custom Cal Sans display typeface for；Light-gray card surfaces for feature cards

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #111111 | dominant action color |
| primary-active | #242424 |  |
| primary-disabled | #e5e7eb | 禁用态 |
| ink | #111111 | All headlines and primary text |
| body | #374151 | Default running-text color |
| muted | #6b7280 | sub-headings, breadcrumbs, footer body |
| muted-soft | #898989 | Tertiary text |
| hairline | #e5e7eb | 1px border tone on light surfaces |
| hairline-soft | #f3f4f6 | barely-visible divider used between sections that share the… |
| canvas | #ffffff | default page floor |
| surface-soft | #f8f9fa | Nav-pill-group background, very-soft section dividers |
| surface-card | #f5f5f5 | Feature cards, testimonial cards, badge pills, default avatar… |
| surface-strong | #e5e7eb | Hairline border alternative; disabled button background |
| surface-dark | #101010 | footer background |
| surface-dark-elevated | #1a1a1a | Used for nested cards inside the dark footer or featured… |
| on-primary | #ffffff | Text on primary buttons and dark footer |
| on-dark | #ffffff | dark 上的文字 |
| on-dark-soft | #a1a1aa | Footer body text |
| brand-accent | #3b82f6 | Used sparely on inline links and on a small badge / "Customer… |
| success | #10b981 | Confirmation states, success badges in product UI |
| warning | #f59e0b | Warning callouts |
| error | #ef4444 | Validation errors |
| badge-orange | #fb923c |  |
| badge-pink | #ec4899 |  |
| badge-violet | #8b5cf6 |  |
| badge-emerald | #34d399 |  |

## 字体

字体族：Cal Sans, Inter, sans-serif、Inter, sans-serif、JetBrains Mono, ui-monospace, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 64px | 600 | 1.05 | -2px | Homepage h1 ("The better way to schedule your meetings") — Cal Sans |
| display-lg | 48px | 600 | 1.1 | -1.5px | Section heads ("Your all-purpose scheduling app") — Cal Sans |
| display-md | 36px | 600 | 1.15 | -1px | Sub-section heads, card titles — Cal Sans |
| display-sm | 28px | 600 | 1.2 | -0.5px | CTA-band heads, pricing tier prices — Cal Sans |
| title-lg | 22px | 600 | 1.3 | -0.3px | Pricing plan names — Inter |
| title-md | 18px | 600 | 1.4 | 0 | Feature card titles, intro paragraphs |
| title-sm | 16px | 600 | 1.4 | 0 | Small card titles, list labels |
| body-md | 16px | 400 | 1.5 | 0 | Default running-text |
| body-sm | 14px | 400 | 1.5 | 0 | Footer body, fine-print |
| caption | 13px | 500 | 1.4 | 0 | Badge labels, captions |
| code | 14px | 400 | 1.5 | 0 | Code snippets, API examples — JetBrains Mono |
| button | 14px | 600 | 1 | 0 | Standard button labels |
| nav-link | 14px | 500 | 1.4 | 0 | Top-nav menu items |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 48px / 96px

- Base unit: 4px.
- Tokens: 4px · 8px · 12px · 16px · 24px · 32px · 48px · 96px.
- Section padding: 96px (96px)
- Card internal padding: 32px (32px) for feature cards and pricing tier cards; 24px (24px) for testimonial and product-mockup cards.
- Gutters: 24px (24px) between cards in 3-up grids; 16px (16px) inside footer columns.
- Max content width: ~1200px centered on marketing pages.
- Editorial body: Single 12-column grid; hero band often uses 7/5 split (h1 left, app mockup card right).
- Feature card grids: 3-up at desktop, 2-up at tablet, 1-up at mobile.
- Pricing grid: 4-up at desktop, 2-up at tablet, 1-up at mobile.
- Footer: 4-column link list at desktop, wrapping to 2-up at tablet, 1-up at mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| xs | 4px | Almost no use — reserved for badge accents |
| sm | 6px | Small inline buttons, dropdown items |
| md | 8px | Standard CTA buttons, text inputs, category tabs |
| lg | 12px | Content cards (feature cards, testimonial cards, pricing tier cards) |
| xl | 16px | Hero app-mockup card (a slightly larger radius for the marquee component) |
| pill | 9999px | Nav-pill-group, badge pills |
| full | 9999px | Avatars, icon buttons |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body sections, top nav, hero bands |
| Soft hairline | 1px `#e5e7eb` border | Inputs, table dividers, occasionally on cards |
| Card surface | `#f5f5f5` background — no shadow | Feature cards, testimonials |
| Subtle drop shadow | Faint shadow at low alpha | Pricing tier cards, hover-elevated states (the system uses `0 1px 2px rgba(0,0,0,0.05)` and `0 4px 12px rgba(0,0,0,0.08)`) |
| Featured tier | `#101010` background, no shadow needed | The featured pricing tier inverts to dark surface — color contrast does the elevation work |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #111111 | #ffffff | 14px | 8px | 12px 20px |  | Background `#111111` (#111111), text `#ffffff`… |
| button-primary-active | #242424 | #ffffff |  | 8px |  |  |  |
| button-primary-disabled | #e5e7eb | #6b7280 |  | 8px |  |  | 禁用态 |
| button-secondary | #ffffff | #111111 | 14px | 8px | 12px 20px |  | White button with hairline outline |
| button-icon-circular | #ffffff | #111111 |  | 9999px |  |  | Background `#ffffff`, hairline border, ink-color icon |
| button-text-link | transparent | #111111 | 14px |  |  |  | Inline text button, no background |
| text-link | transparent | #111111 | 16px |  |  |  | Inline body links in `#111111` (the brand keeps inline links… |
| top-nav | #ffffff | #111111 | 14px |  | 64px |  | White nav bar pinned to the top of every page |
| nav-pill-group | #f8f9fa | #111111 | 14px | 9999px | 6px |  | A small pill-radius wrapper around 2-3 sub-nav segments (e.g., the… |
| hero-band | #ffffff | #111111 | 64px |  | 96px |  | White-canvas hero with a 7-5 grid: h1 + sub-headline + button row on… |
| hero-app-mockup-card | #ffffff | #111111 |  | 16px |  |  | A larger product-UI mockup card showing the actual Cal.com booking… |
| feature-card | #f5f5f5 | #111111 | 18px | 12px | 32px |  | Used in 3-up feature grids ("With us, appointment scheduling is easy") |
| feature-icon-card | #ffffff | #111111 | 16px | 12px | 24px |  | A simpler card variant used in 4-up feature grids on lower-density… |
| product-mockup-card | #ffffff | #111111 |  | 12px | 24px |  | A card showing actual Cal.com product UI fragments (workflow editor… |
| testimonial-card | #f5f5f5 | #111111 | 16px | 12px | 24px |  | Background `#f5f5f5`, rounded `12px`, padding… |
| pricing-tier-card | #ffffff | #111111 | 22px | 12px | 32px |  | Background `#ffffff`, rounded `12px`, padding… |
| pricing-tier-card-featured | #101010 | #ffffff | 22px | 12px | 32px |  | The featured tier (typically "Teams") |
| text-input | #ffffff | #111111 | 16px | 8px | 10px 14px |  | Background `#ffffff`, text `#111111`, type… |
| text-input-focused | #ffffff | #111111 |  | 8px |  |  | Border thickens or shifts to `#111111` for emphasis |
| category-tab | transparent | #6b7280 | 14px | 8px | 8px 14px |  |  |
| category-tab-active | #ffffff | #111111 | 14px | 8px |  |  |  |
| avatar-circle | #f5f5f5 | #111111 |  | 9999px |  |  | 36px diameter, rounded `9999px` |
| badge-pill | #f5f5f5 | #111111 | 13px | 9999px | 4px 12px |  | Small pill label used for category tags ("Product", "Article", "New")… |
| rating-stars | transparent | #fb923c | 13px |  |  |  | Inline star rating in `#fb923c` (#fb923c) |
| cta-band-light | #f5f5f5 | #111111 | 28px | 12px | 48px |  | A pre-footer "Smarter, simpler scheduling" CTA card |
| footer | #101010 | #a1a1aa | 14px |  | 64px |  | Dark navy footer that closes every page |

## 必须

- Reserve #111111 for primary CTAs and h1/h2 type
- Use Cal Sans for every display headline
- Apply negative letter-spacing on display sizes (-0.5 to -2px)
- Use feature-card (light gray) and product-mockup-card (white with chrome)…
- Embed real product UI fragments inside marketing cards
- Keep avatar circles at 36px, perfect circles, sometimes with pastel fills
- Use nav-pill-group for grouped sub-nav segments
- End every page with the dark footer

## 禁止

- Don't use accent colors (#3b82f6, badge pastels) on primary CTAs
- Don't bold display weight beyond 600
- Don't use rounded radius beyond 16px (16px) on cards
- Don't put dark surface cards anywhere except the footer and the featured pricing tier
- Don't repeat the same surface mode in two consecutive bands
- Don't add hover state styling beyond what the system already encodes

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 768px | Hamburger nav; hero h1 64→32px; hero-app-mockup-card stacks below content; feature grids 1-up; pricing 1-up; footer 4 cols → 1 |
| Tablet | 768–1024px | Top nav stays horizontal but tightens; nav-pill-group wraps; feature cards 2-up; pricing 2-up |
| Desktop | 1024–1440px | Full top-nav with all menu items; 3-up feature cards; 4-up pricing tiers |
| Wide | > 1440px | Same as desktop with more outer breathing room; max content width caps at 1200px |

- Top nav collapses to hamburger at < 768px; menu opens as a full-screen sheet.
- Hero band's 7-5 grid collapses to single-column on mobile — h1 + sub-head + buttons first, then the app-mockup card below.
- Feature grids reduce columns rather than scaling cards down.
- Pricing tier cards collapse 4 → 2 → 1; featured-tier dark surface stays visually distinct at every breakpoint.
- Nav-pill-group wraps to multi-row on tablet if the segments don't fit horizontally.
- Avatar + testimonial card layouts stay grid-aligned at every breakpoint.

## 其他参数

- If Cal Sans is unavailable, Inter at weight 600 with -0.04em letter-spacing is a usable approximation.
- | 9999px | 9999px / 50% | Avatars, icon buttons |
- effective tap area meets 44px+ with the surrounding pill.
