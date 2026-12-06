---
version: alpha
name: Together-AI-Inspired-design-analysis
description: "分布式计算风：浅色界面，画布 #ffffff，主色 #000000，正文色 #000000，标题字体 The Future, Inter, Helvetica Neue, Arial, sans-serif，卡片圆角 8px。"

colors:
  primary: "#000000"
  on-primary: "#ffffff"
  ink: "#000000"
  body: "#959494"
  hairline: "#959494"
  canvas: "#ffffff"
  canvas-dark: "#010120"
  surface-dark-soft: "#313641"
  on-dark: "#ffffff"
  accent-orange: "#fc4c02"
  accent-magenta: "#ef2cc1"
  accent-periwinkle: "#bdbbff"
  accent-mint: "#c8f6f9"

typography:
  display-xxl:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 64px
    fontWeight: 500
    lineHeight: 70.4px
    letterSpacing: -1.92px
  display-xl:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 40px
    fontWeight: 500
    lineHeight: 48px
    letterSpacing: -0.8px
  display-lg:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 28px
    fontWeight: 500
    lineHeight: 32.2px
    letterSpacing: -0.42px
  display-md:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 22px
    fontWeight: 500
    lineHeight: 25.3px
    letterSpacing: -0.22px
  body-lg:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 23.4px
    letterSpacing: -0.18px
  body-lg-strong:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 18px
    fontWeight: 500
    lineHeight: 23.4px
    letterSpacing: -0.18px
  body-md:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 20.8px
    letterSpacing: -0.16px
  body-md-strong:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 20.8px
    letterSpacing: -0.16px
  caption:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 19.6px
  caption-strong:
    fontFamily: The Future, Inter, Helvetica Neue, Arial, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 19.6px
  mono-caps-button:
    fontFamily: PP Neue Montreal Mono, ui-monospace, SF Mono, Menlo, monospace
    fontSize: 16px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.08px
  mono-caps-eyebrow:
    fontFamily: PP Neue Montreal Mono, ui-monospace, SF Mono, Menlo, monospace
    fontSize: 11px
    fontWeight: 500
    lineHeight: 11px
    letterSpacing: 0.55px
  mono-caps-label:
    fontFamily: PP Neue Montreal Mono, ui-monospace, SF Mono, Menlo, monospace
    fontSize: 11px
    fontWeight: 500
    lineHeight: 15.4px
    letterSpacing: 0.055px
  mono-caption:
    fontFamily: PP Neue Montreal Mono, ui-monospace, SF Mono, Menlo, monospace
    fontSize: 10px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0.05px

rounded:
  none: 0px
  xs: 3.25px
  sm: 4px
  md: 8px
  full: 9999px

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  3xl: 32px
  4xl: 44px
  5xl: 48px
  6xl: 55.2px
  section: 80px

components:
  nav-bar:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    padding: "{spacing.lg} {spacing.3xl}"
  nav-link:
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.mono-caps-button}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.2xl}"
  button-secondary-mint:
    backgroundColor: "{colors.accent-mint}"
    textColor: "{colors.ink}"
    typography: "{typography.mono-caps-button}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.2xl}"
  button-secondary-white:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.mono-caps-button}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.2xl}"
  button-ghost-on-dark:
    backgroundColor: "{colors.surface-dark-soft}"
    textColor: "{colors.on-dark}"
    typography: "{typography.mono-caps-button}"
    rounded: "{rounded.sm}"
  button-outline:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "rgba(0, 0, 0, 0.08)"
    typography: "{typography.mono-caps-button}"
    rounded: "{rounded.xs}"
  button-icon-circular:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "rgba(0, 0, 0, 0.08)"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
  badge-neutral:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "rgba(0, 0, 0, 0.08)"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xxs} {spacing.sm}"
  badge-subtle-on-dark:
    backgroundColor: "{colors.surface-dark-soft}"
    textColor: "{colors.on-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xxs} {spacing.sm}"
  hero-band-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xxl}"
    padding: "{spacing.section} {spacing.3xl}"
  research-band-dark:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.display-xl}"
    padding: "{spacing.section} {spacing.3xl}"
  feature-tab-pill:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md-strong}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.2xl}"
  pricing-sub-tab:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.xs}"
    padding: "{spacing.sm} {spacing.lg}"
  stats-card-tinted:
    backgroundColor: "{colors.accent-mint}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    rounded: "{rounded.sm}"
    padding: "{spacing.3xl}"
  research-card:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    borderColor: "rgba(255, 255, 255, 0.12)"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xl}"
  testimonial-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xl}"
  article-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xl}"
  code-editor-mockup:
    backgroundColor: "{colors.canvas-dark}"
    textColor: "{colors.on-dark}"
    typography: "{typography.mono-caption}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xl}"
  data-table-row:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "rgba(0, 0, 0, 0.08)"
    typography: "{typography.body-md}"
    padding: "{spacing.md} {spacing.lg}"
  data-table-header:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.mono-caps-eyebrow}"
    padding: "{spacing.md} {spacing.lg}"
  toggle-pill-group:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.mono-caps-button}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    padding: "{spacing.section} {spacing.3xl}"
  footer-wordmark-banner:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.display-xxl}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Mirrors article-card chrome on canvas-soft surface with a hairline border."
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "rgba(0, 0, 0, 0.08)"
    rounded: "{rounded.sm}"
    padding: "{spacing.3xl}"
  ex-pricing-tier-featured:
    description: "Featured tier — polarity-flipped to canvas-dark with white text."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.3xl}"
  ex-product-selector:
    description: "What's Included summary card — repurposed for the brand's GPU / inference packaging tiers."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xl}"
  ex-cart-drawer:
    description: "Subscription summary — line items per add-on (NOT a literal e-commerce cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.2xl}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row. Active state uses brand primary as a left-edge indicator bar."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
  ex-data-table-cell:
    description: "Mirrors the brand's pricing-page table. Header uses mono-caps-eyebrow uppercase; body uses body-md."
    headerBackground: "{colors.hairline}"
    headerTypography: "{typography.mono-caps-eyebrow}"
    bodyTypography: "{typography.body-md}"
    cellPadding: "{spacing.md} {spacing.lg}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Mirrors article-card chrome with text-input primitives inside."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.3xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as article-card; relies on tinted scrim instead of card shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.3xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame. Generous padding on canvas-soft surface."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.5xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — flat-cornered article-card chrome with a soft brand-tinted drop shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md} {spacing.lg}"
    typography: "{typography.body-md}"
---

# 分布式计算风 · Together-AI-Inspired-design-analysis

**定位**：A single black #000000 CTA pill；A three-color brand gradient is the entire；All-caps mono eyebrows and button labels in

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #000000 | single primary CTA color |
| on-primary | #ffffff | primary 上的文字 |
| ink | #000000 | Every heading and body paragraph on light surfaces |
| body | #959494 | captions, table cell secondary values, footer link text |
| hairline | #959494 | used for data-table header rows, toggle-pill rails, and 1 px… |
| canvas | #ffffff | default product / pricing / docs background |
| canvas-dark | #010120 | brand's dark hero surface; appears on hero-band-dark and… |
| surface-dark-soft | #313641 | 1 px dividers and badge backgrounds on #010120… |
| on-dark | #ffffff | All text on #010120 surfaces |
| accent-orange | #fc4c02 | One leg of the three-color brand gradient |
| accent-magenta | #ef2cc1 | second leg of the gradient |
| accent-periwinkle | #bdbbff | third leg of the gradient; also used as a soft fill for some… |
| accent-mint | #c8f6f9 | used for hero secondary-CTA pills and stats-card-tinted tiles |

## 字体

字体族：The Future, Inter, Helvetica Neue, Arial, sans-serif、PP Neue Montreal Mono, ui-monospace, SF Mono, Menlo, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xxl | 64px | 500 | 70.4px | -1.92px | Hero headline ("Build what's next on the AI Native Cloud"). |
| display-xl | 40px | 500 | 48px | -0.8px | Section headlines ("The Together AI Platform", "Start building on Together AI"). |
| display-lg | 28px | 500 | 32.2px | -0.42px | Sub-section headlines and stat-tile big numbers. |
| display-md | 22px | 500 | 25.3px | -0.22px | Card titles, research-card headings. |
| body-lg | 18px | 400 | 23.4px | -0.18px | Lead paragraphs under section headlines. |
| body-lg-strong | 18px | 500 | 23.4px | -0.18px | Emphasis runs inside lead paragraphs. |
| body-md | 16px | 400 | 20.8px | -0.16px | Default body paragraph. |
| body-md-strong | 16px | 500 | 20.8px | -0.16px | Bolded inline body. |
| caption | 14px | 400 | 19.6px |  | Fine print, footer secondary text. |
| caption-strong | 14px | 500 | 19.6px |  | Bolded captions. |
| mono-caps-button | 16px | 500 | 16px | 0.08px | Primary button labels — uppercase, mono. |
| mono-caps-eyebrow | 11px | 500 | 11px | 0.55px | Section eyebrows, table-header cell labels. |
| mono-caps-label | 11px | 500 | 15.4px | 0.055px | Inline tag labels inside text contexts. |
| mono-caption | 10px | 400 | 14px | 0.05px | Mono fine print (inside code editor mockup). |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：2px / 4px / 8px / 12px / 16px / 20px / 24px / 32px / 44px / 48px / 55.2px / 80px

- Base unit: 4 px. Almost every captured value is a multiple of 4, with two exceptions (7.2 px, 55.2 px) that are gap-multiplier derivatives, not layout decisions.
- Tokens: 2px 2 px · 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 20px 20 px · 24px 24 px · 32px 32 px · 44px 44 px · 48px 48 px · 55.2px 55.2 px · 80px 80 px.
- Section padding: marketing bands use 80px 80 px top/bottom on desktop. The hero and the "research" dark band keep the 80 px rhythm; pricing tables tighten to 48px to keep dense data legible.
- Card interior padding: research cards and testimonial cards sit at 24px 24 px interior; the stat-card tiles use 32px 32 px to give the big number breathing room.
- Inline gap: button + nav rows use 12px 12 px between siblings; chip groups use 8px 8 px.
- Max width: ~1280 px desktop container; nothing rendered above that. Content centres with horizontal gutters of 32px 32 px on desktop, 16px 16 px on mobile.
- Research / testimonial grids: 3-up at desktop, 1-up at mobile.
- Stats tile grid: 3-up at desktop, 1-up at mobile.
- Article-card grid: 2-up at desktop, 1-up at mobile.
- Hero: 50 / 50 split (headline left, ribbon graphic right) at desktop; stacked at mobile with graphic above.
- Hero: at desktop, headline left + gradient ribbon right (50 / 50). At mobile, headline stacks above a smaller-scale ribbon — never below.
- Research band: 4-up grid at desktop drops to 2-up at tablet, 1-up at mobile. Card chrome stays identical.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Hero / research full-bleed bands; the footer wordmark banner. |
| xs | 3.25px | The pricing page's slightly tighter sub-tab and outline button. |
| sm | 4px | The brand's canonical radius — buttons, badges, cards, data-table rows, stat tiles. |
| md | 8px | Feature-tab pills inside the "Full-stack cloud" section, larger pricing-tab containers. |
| full | 9999px | The floating chat-launcher orb (button-icon-circular). The only fully-pill shape in the system. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Most cards on light surfaces lean on hairline borders, not shadow. |
| Level 1 — Hairline | 1 px solid `#959494` on `#ffffff` cards. | Testimonial cards, article cards, data-table rows. |
| Level 2 — Hairline on Dark | 1 px solid `#313641` on `#010120` cards. | Research-band cards, on-dark badges. |
| Level 3 — Soft Drop | `rgba(1, 1, 32, 0.1) 0px 4px 10px 0px` — a barely-perceptible shadow tinted with the brand's dark-navy. | Floating elements (the chat-launcher orb, sticky-bottom nav row when one appears). |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #010120 | #ffffff | 16px |  | 16px 32px |  | the sticky top nav |
| nav-link |  | #ffffff | 16px |  |  |  | the centred link row inside `nav-bar` |
| button-primary | #000000 | #ffffff | 16px | 4px | 4px 24px |  | the black pill that carries every primary CTA |
| button-secondary-mint | #c8f6f9 | #000000 | 16px | 4px | 4px 24px |  | the hero secondary CTA pill |
| button-secondary-white | #ffffff | #000000 | 16px | 4px | 4px 24px |  | the white pill paired with `button-secondary-mint` inside the hero |
| button-ghost-on-dark | #313641 | #ffffff | 16px | 4px |  |  | the translucent button used on dark hero / research surfaces |
| button-outline | #ffffff | #000000 | 16px | 3.25px |  |  | the white-on-white outline button used inside pricing pages and… |
| button-icon-circular | #000000 | #ffffff |  | 9999px |  |  | the floating chat-launcher orb in the bottom-right of every page |
| text-input | #ffffff | #000000 | 16px | 4px |  |  | the form input on the startup-accelerator application form |
| badge-neutral | #ffffff | #000000 | 16px | 4px | 2px 8px |  | the inline tag pill on light surfaces |
| badge-subtle-on-dark | #313641 | #ffffff | 16px | 4px | 2px 8px |  | the inline tag pill on dark hero / research surfaces |
| hero-band-dark | #010120 | #ffffff | 64px |  | 80px 32px |  | the dark navy hero that opens every product / marketing page |
| research-band-dark | #010120 | #ffffff | 40px |  | 80px 32px |  | the dark navy band that hosts the "Grounded in cutting-edge research"… |
| feature-tab-pill | #ffffff | #000000 | 16px | 4px | 12px 24px |  | the tab pill row inside the "Full-stack cloud" section |
| pricing-sub-tab | #ffffff | #000000 | 16px | 3.25px | 8px 16px |  | the secondary tab row inside the pricing-page model table (TEXT /… |
| stats-card-tinted | #c8f6f9 | #000000 | 40px | 4px | 32px |  | the pastel-tinted stat tile (mint, peach, periwinkle) on the white… |
| research-card | #010120 | #ffffff | 16px | 4px | 24px |  | the 4-up grid card on the dark "Grounded in cutting-edge research"… |
| testimonial-card | #ffffff | #000000 | 16px | 4px | 24px |  | the 3-up "AI natives build on Together AI" card |
| article-card | #ffffff | #000000 | 22px | 4px | 24px |  | the 2-up "What's new at Together AI" article card |
| code-editor-mockup | #010120 | #ffffff | 10px | 4px | 24px |  | the dark code-preview surface inside the product band |
| data-table-row | #ffffff | #000000 | 16px |  | 12px 16px |  | the model row inside the pricing serverless-inference table |
| data-table-header | #ffffff | #959494 | 11px |  | 12px 16px |  | the table header row |
| toggle-pill-group | #ffffff | #000000 | 16px | 4px | 4px |  | the "Standard Pricing / Wholesale Pricing" segmented control above… |
| footer | #ffffff | #000000 | 16px |  | 80px 32px |  | the bottom 4-column nav |
| footer-wordmark-banner | #ffffff | #959494 | 64px |  |  |  | the massive `together.ai` wordmark at the bottom of every page |
| ex-pricing-tier | #ffffff | #000000 |  | 4px | 32px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #000000 | #ffffff |  | 4px | 32px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #ffffff |  |  | 4px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 4px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 4px | 12px 16px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #ffffff |  |  | 4px | 32px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 4px | 32px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #ffffff |  |  | 4px | 48px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 16px | 4px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #000000 for every primary CTA
- Set every section eyebrow and button label in 16px /…
- Pair the brand gradient (#fc4c02 → #ef2cc1 →…
- Cycle page surfaces in the #010120 → #ffffff → #010120 rhythm…
- Use 4px 4 px as the canonical card / button radius across the system; reserve…
- Render the giant together.ai wordmark banner at the bottom of every long page in…

## 禁止

- Don't introduce a fifth accent colour
- Don't set body paragraphs in the mono face
- Don't centre-align body paragraphs under a left-aligned display headline
- Don't drop a soft drop-shadow on light-surface cards
- Don't reduce the brand gradient to a single-colour fill, reorder its stops, or add a fourth stop
- Don't switch the primary button shape to a full pill 9999px
- Don't set headlines in the all-caps mono

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 479px | Hero stacks; nav collapses to hamburger; all multi-col grids drop to 1-up. |
| Mobile-Large | 479–767px | Same as Mobile; some tables enable horizontal scroll. |
| Tablet | 768–991px | Article grid moves to 2-up; testimonial grid stays 3-up only if container > 900 px, otherwise 1-up. |
| Desktop | 992–1279px | Full 3-up research grid, 2-up article grid, hero 50/50 split. |
| Desktop-Large | ≥ 1280px | Container caps at 1280 px; bands stay edge-to-edge in colour while content centres. |

## 其他参数

- Pre-blended from the brand's translucent-black 40 % body color.
- tighten letter-spacing by ~0.6 % at display sizes to land on the brand's compressed feel.
