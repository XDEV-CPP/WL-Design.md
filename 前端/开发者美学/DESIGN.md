---
version: alpha
name: Vercel-Inspired-design-analysis
description: "开发者美学：浅色界面，画布 #ffffff，主色 #171717，正文色 #171717，标题字体 Geist, Inter, system-ui, -apple-system, sans-serif，卡片圆角 12px。"

colors:
  primary: "#171717"
  on-primary: "#ffffff"
  ink: "#171717"
  body: "#4d4d4d"
  mute: "#888888"
  hairline: "#ebebeb"
  hairline-strong: "#a1a1a1"
  canvas: "#ffffff"
  canvas-soft: "#fafafa"
  canvas-soft-2: "#f5f5f5"
  link: "#0070f3"
  link-deep: "#0761d1"
  link-bg-soft: "#d3e5ff"
  success: "#0070f3"
  error: "#ee0000"
  error-soft: "#f7d4d6"
  error-deep: "#c50000"
  warning: "#f5a623"
  warning-soft: "#ffefcf"
  warning-deep: "#ab570a"
  violet: "#7928ca"
  violet-soft: "#d8ccf1"
  violet-deep: "#4c2889"
  cyan: "#50e3c2"
  cyan-soft: "#aaffec"
  cyan-deep: "#29bc9b"
  highlight-pink: "#ff0080"
  highlight-magenta: "#eb367f"
  gradient-develop-start: "#007cf0"
  gradient-develop-end: "#00dfd8"
  gradient-preview-start: "#7928ca"
  gradient-preview-end: "#ff0080"
  gradient-ship-start: "#ff4d4d"
  gradient-ship-end: "#f9cb28"
  selection-bg: "#171717"
  selection-fg: "#f2f2f2"

typography:
  display-xl:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 48px
    fontWeight: 600
    lineHeight: 48px
    letterSpacing: -2.4px
  display-lg:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -1.28px
  display-md:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.96px
  display-sm:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.6px
  body-lg:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
  body-md-strong:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
  body-sm:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: -0.28px
  body-sm-strong:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: -0.28px
  caption:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  caption-mono:
    fontFamily: Geist Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, monospace
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
  code:
    fontFamily: Geist Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, monospace
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
  button-md:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
  button-lg:
    fontFamily: Geist, Inter, system-ui, -apple-system, sans-serif
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px

rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  pill-sm: 64px
  pill: 100px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 40px
  3xl: 48px
  4xl: 64px
  5xl: 96px
  6xl: 128px
  section: 192px

components:
  nav-bar:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    height: 64px
    padding: "{spacing.sm} {spacing.lg}"
  nav-link:
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.sm}"
  nav-cta-signup:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.xs}"
    height: 28px
  nav-cta-login:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.xs}"
    height: 28px
  nav-cta-ask-ai:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm-strong}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.xs}"
    height: 28px
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.pill}"
    padding: "0px {spacing.sm}"
  button-secondary:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-lg}"
    rounded: "{rounded.pill}"
    padding: "0px {spacing.sm}"
  button-primary-sm:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "0px {spacing.xs}"
  button-secondary-sm:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: "0px {spacing.xs}"
  tab-ghost:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.pill-sm}"
    padding: "0px {spacing.md}"
  icon-button-circular:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.full}"
  card-marketing:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  card-marketing-large:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  card-soft:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  template-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  code-editor-mockup:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  form-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.sm}"
    height: 40px
  form-input-sm:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.sm}"
    height: 32px
  form-input-lg:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "0px {spacing.sm}"
    height: 48px
  badge-secondary:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.body}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: "0px {spacing.xs}"
  pricing-card:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  pricing-card-featured:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  logo-strip:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: "{spacing.lg} {spacing.xl}"
  hero-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-xl}"
    padding: "{spacing.4xl} {spacing.lg}"
  feature-mesh-band:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.5xl} {spacing.lg}"
  showcase-band-light:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    typography: "{typography.display-lg}"
    padding: "{spacing.5xl} {spacing.lg}"
  showcase-band-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.display-lg}"
    padding: "{spacing.5xl} {spacing.lg}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    padding: "{spacing.4xl} {spacing.lg}"
  link-inline:
    textColor: "{colors.link}"
    typography: "{typography.body-md}"
  banner-marketing:
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.body}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.full}"
    padding: "{spacing.xs} {spacing.sm}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default tier card. Mirrors pricing-card chrome on canvas-soft surface with a hairline border."
    backgroundColor: "{colors.canvas-soft}"
    textColor: "{colors.ink}"
    borderColor: "{colors.hairline}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured tier — polarity-flipped to ink primary with white text and white CTA."
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — repurposed for the brand's GPU / inference / Pro feature tiers."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  ex-cart-drawer:
    description: "Subscription summary — line items per add-on (NOT a literal e-commerce cart)."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
    item-divider: "{colors.hairline}"
  ex-app-shell-row:
    description: "Sidebar nav row. Active state uses brand primary as a left-edge indicator bar."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xs} {spacing.sm}"
  ex-data-table-cell:
    description: "Mirrors the brand's table chrome. Header uses caption-mono uppercase mono; body uses body-sm."
    headerBackground: "{colors.canvas-soft}"
    headerTypography: "{typography.caption-mono}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.xs} {spacing.sm}"
    rowBorder: "{colors.hairline}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Mirrors card-marketing-large chrome with form-input primitives inside."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same chrome as card-marketing-large with Level 5 modal shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state illustration frame. Generous padding on canvas-soft."
    backgroundColor: "{colors.canvas-soft}"
    rounded: "{rounded.lg}"
    padding: "{spacing.3xl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — flat-cornered card-marketing chrome with Level 4 shadow."
    backgroundColor: "{colors.canvas}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body-sm}"
---

# 开发者美学 · Vercel-Inspired-design-analysis

**定位**：A single black-ink primary CTA；A multi-stop mesh gradient is the only；Every section eyebrow and small label uses

## 颜色

| token | 值 | 用途 |
| --- | --- | --- |
| primary | #171717 | single primary CTA color |
| on-primary | #ffffff | All text on #171717 surfaces |
| ink | #171717 | Every heading and body paragraph on light surfaces |
| body | #4d4d4d | sub-headings, body captions, nav-link inactive text, footer… |
| mute | #888888 | placeholder text, fine print, low-key labels |
| hairline | #ebebeb | table rows, card borders, input borders |
| hairline-strong | #a1a1a1 | 500-level gray, used as the slightly-stronger divider on light… |
| canvas | #ffffff | pure-white card / dialog / modal surface |
| canvas-soft | #fafafa | default page background |
| canvas-soft-2 | #f5f5f5 | slightly deeper inset surface for "code editor inner… |
| link | #0070f3 | brand's primary link color and the legacy --geist-success… |
| link-deep | #0761d1 | pressed / visited tone for inline links |
| link-bg-soft | #d3e5ff | Soft pastel blue fill for "what's new" pill banners and… |
| success | #0070f3 | brand's legacy success indicator doubles as the primary link… |
| error | #ee0000 | Validation red for destructive actions and form errors |
| error-soft | #f7d4d6 | Soft pastel red for destructive-state backgrounds |
| error-deep | #c50000 | Pressed / deep destructive state |
| warning | #f5a623 | Caution / pending status indicator |
| warning-soft | #ffefcf |  |
| warning-deep | #ab570a | Background + pressed variants |
| violet | #7928ca | deep purple used as the start of the preview-gradient and… |
| violet-soft | #d8ccf1 |  |
| violet-deep | #4c2889 |  |
| cyan | #50e3c2 | signature mint-cyan used in the brand gradient and inside… |
| cyan-soft | #aaffec |  |
| cyan-deep | #29bc9b |  |
| highlight-pink | #ff0080 | brand's highlight magenta, used as the high-saturation stop in… |
| highlight-magenta | #eb367f |  |
| gradient-develop-start | #007cf0 |  |
| gradient-develop-end | #00dfd8 |  |
| gradient-preview-start | #7928ca |  |
| gradient-preview-end | #ff0080 |  |
| gradient-ship-start | #ff4d4d |  |
| gradient-ship-end | #f9cb28 |  |
| selection-bg | #171717 |  |
| selection-fg | #f2f2f2 |  |

## 字体

字体族：Geist, Inter, system-ui, -apple-system, sans-serif、Geist Mono, ui-monospace, SFMono-Regular, Menlo, Monaco, monospace

| token | 字号 | 字重 | 行高 | 字距 | 用途 |
| --- | --- | --- | --- | --- | --- |
| display-xl | 48px | 600 | 48px | -2.4px | Hero headline ("Build and deploy on the AI Cloud."). |
| display-lg | 32px | 600 | 40px | -1.28px | Section headlines ("Your frontend, delivered.", "A compute model for all workloads."). |
| display-md | 24px | 600 | 32px | -0.96px | Card-cluster headlines, pricing-tier names. |
| display-sm | 20px | 600 | 28px | -0.6px | Inline display micro-headings. |
| body-lg | 18px | 400 | 28px | 0px | Lead paragraphs under section headlines. |
| body-md | 16px | 400 | 24px |  | Default body paragraph. |
| body-md-strong | 16px | 500 | 24px |  | Bolded inline body. |
| body-sm | 14px | 400 | 20px | -0.28px | Secondary body, nav-link text, button-md labels. |
| body-sm-strong | 14px | 500 | 20px | -0.28px | Nav CTA labels, table-row emphasis. |
| caption | 12px | 400 | 16px |  | Footer secondary lines, badge labels. |
| caption-mono | 12px | 400 | 16px |  | Section eyebrows and label captions that want a technical voice. |
| code | 13px | 400 | 20px |  | Inline code, terminal mockups, command snippets. |
| button-md | 14px | 500 | 20px |  | Small / nav-scale button labels. |
| button-lg | 16px | 500 | 24px |  | Marketing-scale pill button labels. |

自定义字体不可用时：标题用 Inter / Geist Sans，等宽用 JetBrains Mono。

## 间距与布局

间距阶梯：4px / 8px / 12px / 16px / 24px / 32px / 40px / 48px / 64px / 96px / 128px / 192px

- Base unit: 4 px. The brand's --geist-space token is exactly 4 px and every captured value is a multiple of 4.
- Tokens: 4px 4 px · 8px 8 px · 12px 12 px · 16px 16 px · 24px 24 px · 32px 32 px · 40px 40 px · 48px 48 px · 64px 64 px · 96px 96 px · 128px 128 px · 192px 192 px.
- Section padding: marketing bands use 64px to 96px top/bottom. Hero bands stretch to 192px to give the mesh gradient room to breathe.
- Inline gap: button rows, nav rows, and chip rows use 12px to 16px between siblings. The brand's --geist-gap is exactly 24 px.
- Max width: ~1400 px (--ds-page-width); the legacy --geist-page-width is 1200 px and still appears on some marketing surfaces. Content centres with horizontal gutters of 24px 24 px on desktop, 16px 16 px on mobile.
- Three-feature row: 3-up at desktop, 1-up at mobile (rows like "Web Apps / Composable Commerce / Multi-tenant Platforms").
- Tab pill row: 5-up centred row of tab-ghost pills.
- Template-grid cluster: 5-up at desktop, scaling to 1-up at mobile.
- Pricing tier grid: 3-up at desktop with the middle tier polarity-flipped.
- Logo strip: ~5 logos wide, single row.
- Three-feature row: 3-up → 2-up → 1-up at the breakpoints above; cards keep their 8px 8 px shape across all viewports.
- Pricing card grid: 3-up at desktop, vertical stack at mobile with pricing-card-featured always sitting in the middle.

## 圆角

| token | 值 | 用途 |
| --- | --- | --- |
| none | 0px | Full-bleed hero / footer bands. |
| xs | 4px | Tightest inline pill — the nav-cta-signup 6-px-radius button (mapped to xs/sm). |
| sm | 6px | The brand's --geist-radius token — base UI radius for in-app buttons, form inputs, dropdown menus. |
| md | 8px | The brand's --geist-marketing-radius token — feature cards, template cards. |
| lg | 12px | Slightly larger card chrome (pricing-card variants). |
| xl | 16px | Largest card chrome — when a card hosts a hero image cap. |
| pill-sm | 64px | Tab-ghost pills inside the "AI Apps / Web Apps / Ecommerce / Marketing / Platforms" row. |
| pill | 100px | The marketing CTA pill — button-primary, button-secondary, "Start Deploying" pill. |
| full | 9999px | Icon-button circular containers, nav-link ghost pills. |

## 阴影与层级

| Level | Treatment | Use |
|---|---|---|
| Level 0 — Flat | No shadow, no border. | Full-bleed hero bands and the polarity-flipped dark sections. |
| Level 1 — Inset Hairline | `0 0 0 1px #00000014` inset 1 px border. | Default card chrome — the brand's universal "you can see this card" cue. |
| Level 2 — Subtle Drop | `0px 1px #00000005, 0px 2px #0000000a` plus inset hairline. | Slightly elevated cards (template-grid, marketing-card). |
| Level 3 — Soft Stack | `0px 2px #0000000a, 0px 8px -8px #0000000a` plus inset hairline. | The "medium" elevation — feature-grid cards. |
| Level 4 — Float Stack | `0px 2px #0000000a, 0px 8px 16px -4px #0000000a` plus inset hairline. | "Large" elevation — pricing cards, callout panels. |
| Level 5 — Modal | `0px 1px #00000005, 0px 8px 16px -4px #0000000a, 0px 24px 32px -8px #0000000f` plus inset hairline. | Modal / dialog surfaces and dropdown menus. |

## 组件

| 组件 | 背景 | 文字 | 字体 | 圆角 | 内边距/高度 | 边框 | 用途 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| nav-bar | #ffffff | #171717 | 14px |  | 12px 24px |  | the sticky top nav |
| nav-link |  | #4d4d4d | 14px | 9999px | 8px 12px |  | the centred link row inside `nav-bar` |
| nav-cta-signup | #171717 | #ffffff | 14px | 6px | 0px 8px |  | the small black "Sign Up" button in the nav row |
| nav-cta-login | #ffffff | #171717 | 14px | 6px | 0px 8px |  | the white "Log In" button in the nav |
| nav-cta-ask-ai | #ffffff | #171717 | 14px | 6px | 0px 8px |  | the small "Ask AI" button with a faint border |
| button-primary | #171717 | #ffffff | 16px | 100px | 0px 12px |  | the canonical 100-px-radius black pill, marketing scale |
| button-secondary | #ffffff | #171717 | 16px | 100px | 0px 12px |  | the white pill paired with the black primary inside marketing bands |
| button-primary-sm | #171717 | #ffffff | 14px | 100px | 0px 8px |  | the smaller-scale primary pill used inside nav and pricing-card CTAs |
| button-secondary-sm | #ffffff | #171717 | 14px | 100px | 0px 8px |  | the smaller-scale white pill paired with `button-primary-sm` |
| tab-ghost | #ffffff | #171717 | 14px | 64px | 0px 16px |  | the centred-row tab pill ("AI Apps / Web Apps / Ecommerce / Marketing… |
| icon-button-circular | #ffffff | #171717 |  | 9999px |  |  | the circular icon container (often a "?" or arrow inside) |
| card-marketing | #ffffff | #171717 | 16px | 8px | 24px |  | the canonical marketing feature card (3-up section cards) |
| card-marketing-large | #ffffff | #171717 | 16px | 12px | 32px |  | the larger marketing card used for "compute model" / "AI Gateway"… |
| card-soft | #fafafa | #171717 | 16px | 8px | 24px |  | the soft-tinted card used inside cluster groups (lighter than… |
| template-card | #ffffff | #171717 | 16px | 8px | 16px |  | the deploy-template card in the "Deploy your first app" grid |
| code-editor-mockup | #171717 | #ffffff | 13px | 8px | 24px |  | the dark code-preview surface inside marketing bands |
| form-input | #ffffff | #171717 | 14px | 6px | 0px 12px |  | the canonical text input |
| form-input-sm | #ffffff | #171717 | 14px | 6px | 0px 12px |  | small-height variant (32 px tall) for tight forms |
| form-input-lg | #ffffff | #171717 | 16px | 6px | 0px 12px |  | large-height variant (48 px tall) for hero CTAs |
| badge-secondary | #fafafa | #4d4d4d | 12px | 9999px | 0px 8px |  | the small inline metadata pill ("New", "Beta", "Live") |
| pricing-card | #ffffff | #171717 | 16px | 12px | 32px |  | the default pricing-tier card |
| pricing-card-featured | #171717 | #ffffff | 16px | 12px | 32px |  | the polarity-flipped "Pro" tier card |
| logo-strip | #ffffff | #4d4d4d | 14px |  | 24px 32px |  | the customer-logo wrapping row near the top of the page |
| hero-band | #ffffff | #171717 | 48px |  | 64px 24px |  | the white hero with the mesh gradient backdrop |
| feature-mesh-band | #ffffff | #171717 | 32px |  | 96px 24px |  | the secondary section that hosts a mesh-gradient atmospheric backdrop… |
| showcase-band-light | #fafafa | #171717 | 32px |  | 96px 24px |  | a soft-canvas section ("Deploy your first app in seconds") |
| showcase-band-dark | #171717 | #ffffff | 32px |  | 96px 24px |  | the polarity-flipped dark band ("A compute model for all workloads") |
| footer | #ffffff | #4d4d4d | 14px |  | 64px 24px |  | the bottom 4-column nav |
| link-inline |  | #0070f3 | 16px |  |  |  | body-copy inline links |
| banner-marketing | #fafafa | #4d4d4d | 14px | 9999px | 8px 12px |  | the "Introducing X" announcement pill at the top of pages |
| ex-pricing-tier | #fafafa | #171717 |  | 12px | 32px |  | Re-uses feature-card chrome with brand canvas-soft surface |
| ex-pricing-tier-featured | #171717 | #ffffff |  | 12px | 32px |  | Featured/highlighted tier — polarity-flipped surface (dark fill +… |
| ex-product-selector | #fafafa |  |  | 8px | 24px |  | What's Included summary card — re-purposed for SaaS / B2B verticals… |
| ex-cart-drawer | #ffffff |  |  | 8px | 24px |  | Subscription summary — re-purposed for SaaS / B2B (line items per… |
| ex-app-shell-row | #ffffff |  |  | 6px | 8px 12px |  | Sidebar nav row inside the App Shell example |
| ex-data-table-cell |  |  |  |  |  |  | Default data-table th + td chrome |
| ex-auth-form-card | #fafafa |  |  | 12px | 32px |  | Re-uses feature-card chrome with text-input primitives inside |
| ex-modal-card | #ffffff |  |  | 12px | 32px |  | Modal dialog surface — same chrome as feature-card with elevated… |
| ex-empty-state-card | #fafafa |  |  | 12px | 48px |  | Empty-state illustration frame |
| ex-toast | #ffffff |  | 14px | 8px | 12px 16px |  | Toast notification surface — feature-card shape + medium shadow |

## 必须

- Reserve #171717 for primary CTAs across the page
- Use 100px 100 px for every marketing-scale CTA and 6px 6 px for nav-scale buttons
- Set every headline in {typography.display-*} weight 600, sentence-case, often period-terminated
- Use the brand mesh gradient as atmospheric decoration at hero scale only
- Layer stacked shadows (multiple small offsets with inset hairline) rather than single heavy drops
- Cycle page surfaces in #fafafa → #ffffff → #171717 polarity-flipped…
- Set every code block and technical eyebrow in 13px / 12px

## 禁止

- Don't introduce a sixth accent colour
- Don't render headlines in all-caps
- Don't drop a single heavy drop-shadow on cards
- Don't render the brand gradient at icon scale or in a single-colour reduced form
- Don't promote the geometric sans to weight 700
- Don't pair the marketing 100-px pill CTA shape with the 6-px nav radius on the same screen
- Don't set body paragraphs in the mono face

## 响应式

| 断点 | 宽度 | 变化 |
| --- | --- | --- |
| Mobile | < 600px | Hero stacks; nav collapses to hamburger; 3-up feature grids drop to 1-up; tab pill row enables horizontal scroll. |
| Tablet | 600–959px | 3-up grids drop to 2-up; nav still horizontal. |
| Desktop | 960–1199px | Full 3-up grids; pricing 3-up. |
| Wide | 1200–1399px | Container caps at 1400 px content width. |
| Ultra-wide | ≥ 1400px | Content stays centred at 1400 px; bands stretch edge-to-edge in colour but content holds the max-width. |

## 其他参数

- #fafafa 98% (the page body),
- Subtle stacked-shadow elevation — three offsets layered with 4-12 % black opacity — never a single heavy drop-shadow.
- nav buttons inflate touch area through 8px padding on mobile to meet the 44 × 44 px floor.
