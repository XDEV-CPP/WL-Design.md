---
version: alpha
name: HP-design-analysis
description: "创新打印风：浅色界面，画布 #ffffff，主色 #024ad8，正文色 #1a1a1a，标题字体 Forma DJR Micro，卡片圆角 8px。"

colors:
  primary: "#024ad8"
  primary-bright: "#296ef9"
  primary-deep: "#0e3191"
  primary-soft: "#c9e0fc"
  on-primary: "#ffffff"
  ink: "#1a1a1a"
  ink-deep: "#000000"
  ink-soft: "#292929"
  on-ink: "#ffffff"
  canvas: "#ffffff"
  paper: "#ffffff"
  cloud: "#f7f7f7"
  fog: "#e8e8e8"
  steel: "#c2c2c2"
  graphite: "#636363"
  charcoal: "#3d3d3d"
  hairline: "#e8e8e8"
  hairline-strong: "#c2c2c2"
  link: "#024ad8"
  link-pressed: "#0e3191"
  bloom-coral: "#ff5050"
  bloom-rose: "#f9d4d2"
  bloom-deep: "#b3262b"
  bloom-wine: "#5a1313"
  storm-mist: "#8ebdce"
  storm-sea: "#7fadbe"
  storm-deep: "#356373"
  error: "#b3262b"

typography:
  display-xxl:
    fontFamily: Forma DJR Micro
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  display-xl:
    fontFamily: Forma DJR Micro
    fontSize: 56px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  display-lg:
    fontFamily: Forma DJR Micro
    fontSize: 44px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  display-md:
    fontFamily: Forma DJR Micro
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  display-sm:
    fontFamily: Forma DJR Micro
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.17
    letterSpacing: 0
  display-xs:
    fontFamily: Forma DJR Micro
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0
  body-lg:
    fontFamily: Forma DJR Micro
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: 0
  body-md:
    fontFamily: Forma DJR Micro
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.38
    letterSpacing: 0
  body-emphasis:
    fontFamily: Forma DJR Micro
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.38
    letterSpacing: 0
  caption-md:
    fontFamily: Forma DJR Micro
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption-sm:
    fontFamily: Forma DJR Micro
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.33
    letterSpacing: 0
  caption-bold:
    fontFamily: Forma DJR Micro
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: 0
  link-md:
    fontFamily: Forma DJR Micro
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.38
    letterSpacing: 0
  button-md:
    fontFamily: Forma DJR Micro
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.7px
    textTransform: uppercase
  button-sm:
    fontFamily: Forma DJR Micro
    fontSize: 12.6px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: 0.126px
  price-md:
    fontFamily: Forma DJR Micro
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.17
    letterSpacing: 0

rounded:
  none: 0px
  xs: 2px
  sm: 3px
  md: 4px
  lg: 8px
  xl: 16px
  pill: 9999px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  section: 80px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 12px 24px
    height: 44px
  button-primary-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
  button-primary-disabled:
    backgroundColor: "{colors.steel}"
    textColor: "{colors.on-primary}"
  button-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 12px 24px
    height: 44px
  button-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 12px 24px
    height: 44px
  button-outline-ink:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.md}"
    padding: 12px 24px
    height: 44px
  button-text-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.primary}"
    typography: "{typography.link-md}"
    padding: 4px 0
  badge-pill-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 6px 12px
  badge-pill-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 6px 12px
  badge-sale-coral:
    backgroundColor: "{colors.bloom-coral}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-bold}"
    rounded: "{rounded.sm}"
    padding: 4px 8px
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
  text-input-search:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 12px 16px
    height: 40px
  card-product:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 24px
  card-product-feature:
    backgroundColor: "{colors.cloud}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 32px
  card-pricing-tier:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 24px
  card-pricing-tier-featured:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 24px
  card-customer-story:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 16px
  card-article-tile:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 16px
  card-category-icon:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-emphasis}"
    rounded: "{rounded.lg}"
    padding: 16px
  promo-strip-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xl}"
    padding: 48px
  hero-promo-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 32px
  utility-strip:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.caption-md}"
    height: 36px
    padding: 0 24px
  nav-bar-top:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    height: 64px
    padding: 0 32px
  nav-link:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: 8px 16px
  category-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-emphasis}"
    rounded: "{rounded.pill}"
    padding: 8px 20px
  category-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.pill}"
  faq-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-emphasis}"
    rounded: "{rounded.lg}"
    padding: 20px 24px
  chevron-decoration:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.none}"
  help-band-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    padding: 64px 32px
  footer-dark:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    padding: 64px 32px
---

# 创新打印风 · HP-design-analysis

**定位**：Pure white canvas with deep ink running；HP Electric Blue is the lone CTA fill and；Bespoke Forma DJR Micro across every surface

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #024ad8 | primary CTA fill, link color, chevron-decoration fill, active… |
| primary-bright | #296ef9 | slightly lighter variant used inside dark slabs… |
| primary-deep | #0e3191 | pressed state for the primary CTA and the visited-link color |
| primary-soft | #c9e0fc | pale-blue surface used inside customer-story cards and… |
| on-primary | #ffffff | primary 上的文字 |
| ink | #1a1a1a | headlines, body, button labels, navigation |
| ink-deep | #000000 | pure black used for the wordmark and 1px hairline strokes… |
| ink-soft | #292929 | alternate near-black used inside dark-navy slabs as a subtle… |
| on-ink | #ffffff | pure white used for headline and body text on every dark-navy… |
| canvas | #ffffff | universal page background |
| paper | #ffffff | card surfaces |
| cloud | #f7f7f7 | lightest gray section band, used for alternating-row… |
| fog | #e8e8e8 | slightly darker gray surface band, used for FAQ outer panels… |
| steel | #c2c2c2 | hairline border used on outlined elements with stronger… |
| graphite | #636363 | smaller-print color, used for legal lines and timestamp metadata |
| charcoal | #3d3d3d | muted body color on white surfaces |
| hairline | #e8e8e8 |  |
| hairline-strong | #c2c2c2 |  |
| link | #024ad8 |  |
| link-pressed | #0e3191 | 按下态 |
| bloom-coral | #ff5050 | "Get 25% off" sale-tag chip + soft pink lifestyle accent on the… |
| bloom-rose | #f9d4d2 |  |
| bloom-deep | #b3262b |  |
| bloom-wine | #5a1313 | error and discount-emphasis colors |
| storm-mist | #8ebdce | teal-storm tones reserved for the printer-plan illustration… |
| storm-sea | #7fadbe |  |
| storm-deep | #356373 | used as a neutral status accent (e.g., printer-plan tier… |
| error | #b3262b |  |

## 字体

字体族：Forma DJR Micro

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 72px | 500 | 1.0 | 0 | Hero headline (homepage, laptop hub) |
| display-xl | 56px | 500 | 1.0 | 0 | Section headlines on landing pages |
| display-lg | 44px | 500 | 1.0 | 0 | Sub-section headlines on shop pages |
| display-md | 32px | 500 | 1.0 | 0 | Promo strip headlines, FAQ section headers |
| display-sm | 24px | 500 | 1.17 | 0 | Card titles, pricing-tier names |
| display-xs | 20px | 500 | 1.0 | 0 | Inline list headers, accordion labels |
| body-lg | 18px | 400 | 1.33 | 0 | Lead paragraphs |
| body-md | 16px | 400 | 1.38 | 0 | Default body |
| body-emphasis | 16px | 500 | 1.38 | 0 | Bolded run-in copy |
| caption-md | 14px | 400 | 1.5 | 0 | Specs, metadata, captions |
| caption-sm | 12px | 400 | 1.33 | 0 | Footnotes, legal lines |
| caption-bold | 14px | 700 | 1.3 | 0 | Sale tags, in-card highlights |
| link-md | 16px | 500 | 1.38 | 0 | Inline link emphasis |
| button-md | 14px | 600 | 1.4 | 0.7px | Primary/secondary button labels (uppercase) |
| button-sm | 12.6px | 700 | 1.0 | 0.126px | Compact button labels in tight cells |
| price-md | 24px | 500 | 1.17 | 0 | Tier and product price stamps |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 20px / 24px / 32px / 80px

- Base unit: 8px. Smaller half-step at 4px. The scale is gentle — most card padding lands at 16px or 24px; section gap at 80px.
- Section padding: 80px (80px) vertical between major bands on desktop; collapses to ~48px on mobile.
- Card internal padding: 24px (24px) for product cards; 32px (32px) for promo strips and feature cards; 16px (16px) for compact article tiles.
- Gutter: 24px (24px) between grid columns at desktop; 16px (16px) on tablet/mobile.
- Desktop max-width: 1366px content container with full-bleed-on-canvas section backgrounds.
- Product family grid: 4 columns at >1200px, 3 at 1024–1199px, 2 at 768–1023px, 1 below 768px.
- Pricing tiers: 4 columns at >1024px, 2x2 grid at 768–1023px, single-column accordion below 768px.
- Footer: 5-column link grid at >1024px, collapsing to 2-column then accordion on mobile.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Hero chevron decorations, full-bleed photo heroes, marquee strips |
| xs | 2px | Secondary chip backgrounds, sale-tag pills |
| sm | 3px | Default secondary CTA radius (small touch zones) |
| md | 4px | Primary buttons, secondary buttons, text inputs |
| lg | 8px | Badge pills, category-icon cards, FAQ row containers |
| xl | 16px | Product cards, pricing tiers, customer-story tiles, photo frames |
| pill | 9999px | Category sub-nav tabs, search-pill input, filter chips |
| full | 9999px |  |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | No border, no shadow. | Section bands (white, cloud, fog), full-bleed photo heroes |
| 1 — Hairline | 1px solid `#e8e8e8` (`#e8e8e8`) border, no shadow. | Outlined buttons, comparison-table cells, FAQ accordion outers |
| 2 — Soft Lift | `0 2px 8px rgba(26, 26, 26, 0.08)`. | Product cards, pricing-tier columns, customer-story tiles |
| 3 — Floating Modal | `0 8px 24px rgba(26, 26, 26, 0.12)`. | Add-to-cart drawer, mobile-nav sheet, image zoom modal |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| button-primary | #024ad8 | #ffffff | 14px | 4px | 12px 24px |  | the lone HP Electric Blue CTA |
| button-primary-pressed | #0e3191 | #ffffff |  |  |  |  | 按下态 |
| button-primary-disabled | #c2c2c2 | #ffffff |  |  |  |  | 禁用态 |
| button-ink | #1a1a1a | #ffffff | 14px | 4px | 12px 24px |  | black filled CTA |
| button-outline | #ffffff | #024ad8 | 14px | 4px | 12px 24px | 1px #024ad8 border | blue-text outlined CTA |
| button-outline-ink | #ffffff | #1a1a1a | 14px | 4px | 12px 24px | 1px #1a1a1a border | black-text outlined CTA |
| button-text-link | #ffffff | #024ad8 | 16px |  | 4px 0 |  | inline blue link with underline |
| badge-pill-ink | #1a1a1a | #ffffff | 16px | 8px | 6px 12px |  | filled tag pill |
| badge-pill-outline | #ffffff | #1a1a1a | 16px | 8px | 6px 12px | 1px #1a1a1a border | outlined tag pill |
| badge-sale-coral | #ff5050 | #ffffff | 14px | 3px | 4px 8px |  | the sale price-stamp |
| text-input | #ffffff | #1a1a1a | 16px | 4px | 12px 16px |  | 输入框 |
| text-input-focused | #ffffff | #1a1a1a |  |  |  |  | 聚焦态 |
| text-input-search | #ffffff | #1a1a1a | 16px | 4px | 12px 16px | 1px #c2c2c2 border | pill search in the top nav |
| card-product | #ffffff | #1a1a1a |  | 16px | 24px |  | the workhorse product tile |
| card-product-feature | #f7f7f7 | #1a1a1a |  | 16px | 32px |  | full-row feature card with photo + copy |
| card-pricing-tier | #ffffff | #1a1a1a |  | 16px | 24px |  |  |
| card-pricing-tier-featured | #ffffff | #1a1a1a |  | 16px | 24px |  | 强调/推荐态 |
| card-customer-story | #ffffff | #1a1a1a |  | 16px | 16px |  | the three-up testimonial tile |
| card-article-tile | #ffffff | #1a1a1a |  | 16px | 16px |  | the four-up "Latest from HP" tile |
| card-category-icon | #ffffff | #1a1a1a | 16px | 8px | 16px |  | the small icon-and-label card in the homepage "Our Products" row |
| promo-strip-dark | #1a1a1a | #ffffff | 16px | 16px | 48px |  | the inline dark navy promo block |
| hero-promo-card | #ffffff | #1a1a1a |  | 16px | 32px |  | the homepage hero card with chevron decorations |
| utility-strip | #1a1a1a | #ffffff | 14px |  | 0 24px |  | the top-of-page utility bar |
| nav-bar-top | #ffffff | #1a1a1a | 16px |  | 0 32px | 1px #e8e8e8 bottom border | desktop top nav (sits below utility strip) |
| nav-link | #ffffff | #1a1a1a | 16px |  | 8px 16px |  |  |
| category-tab | #ffffff | #1a1a1a | 16px | 9999px | 8px 20px |  |  |
| category-tab-active | #1a1a1a | #ffffff |  | 9999px |  |  |  |
| faq-row | #ffffff | #1a1a1a | 16px | 8px | 20px 24px |  | the accordion row on the printer-plan FAQ |
| chevron-decoration | #024ad8 | #ffffff |  | 0px |  |  | the geometric blue slash motif |
| help-band-dark | #1a1a1a | #ffffff | 16px |  | 64px 32px |  | the closing "How can we help?" prelude band |
| footer-dark | #1a1a1a | #ffffff | 16px |  | 64px 32px |  |  |

## 必须

- Reserve #024ad8 for the primary CTA, link color, and chevron-decoration motif
- Set every headline in Forma DJR Micro at weight 500 with line-height 1.0
- Use 16px (16px) for cards and photo frames; 4px (4px) for buttons and inputs
- Pair white #ffffff body bands with #f7f7f7 alternating bands; let the gray…
- Close every page rhythm with a dark-navy #1a1a1a slab
- Set button labels in uppercase with 14px (0.7px tracking)
- Use Soft Lift shadow exclusively for product cards and pricing tiers
- Frame product photography inside 16px containers; never use full-bleed circular masks

## 禁止

- Don't introduce secondary saturated colors outside #024ad8 family + the bloom-coral…
- Don't apply heavy material shadows
- Don't round buttons above 4px (4px); a soft 8px+ button reads as a different brand
- Don't run Forma DJR Micro below 12px
- Don't use the chevron decoration as inline noise; it is a hero-only architectural element tied to…
- Don't drop ink text opacity to create hierarchy
- Don't replace the HP wordmark with a generic sans lockup; the wordmark is a custom mark with its…

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 480px | Single-column stack; hamburger nav; section padding drops to ~48px; hero serif scales to ~36px |
| Mobile-Large | 480–767px | Same column count; hero scales to ~44px; pricing tiers stack vertically |
| Tablet | 768–1023px | 2-column product grid; pricing 2x2; nav still full text labels |
| Desktop | 1024–1279px | 3-column product grid; 4-column pricing; full nav |
| Desktop-Large | ≥ 1280px | 4-column product grid; 1366px content max-width with full-bleed bands |

- Utility strip: stays visible on every breakpoint; dropdowns collapse into a single "Account" icon below 768px
- Top nav: middle category list collapses into a hamburger drawer below 1024px; the right-side Search + Sign-in + Cart stay visible
- Hero: stays single-column at every breakpoint; chevron decorations shrink to ~60% size on tablet and disappear entirely on mobile
- Product family grid: 4 → 3 → 2 → 1 column as breakpoints shrink; cards keep 16px corners at every size
- Pricing comparison table: 4-column grid on desktop collapses to 2x2 on tablet, then stacks into individual accordion-style cards on mobile
- Footer: 5-column link grid → 2-column tablet → single-column accordion on mobile; HP wordmark stays flush left

## 其他参数

- Geometric blue chevrons (#024ad8 rectangles cut at 45°) frame hero photography and reinforce the wordmark
- Button labels lift to weight 600/700 with positive 0.5–1.1px letter-spacing and uppercase transform — the only place
- bump font-size by ~3% to compensate
- padded so the laptop is shown at ~70% of the frame.
- Layout: photo on the left (50% width), copy on the right with section eyebrow + title + body + CTA pair
- Renders as a sharp parallelogram cut at ~60° angle, sized to the height of the hero card it flanks
- Don't run Forma DJR Micro below 12px — small caption at 11px is the floor
