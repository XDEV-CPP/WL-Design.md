---
version: 1.0
name: "海洋神秘主义"
description: "海洋神秘主义：深色界面，画布 #7132f5，正文色 #686b82，组件圆角 12px。"
colors:
  kraken-purple: "#7132f5"
  purple-dark: "#5741d8"
  purple-deep: "#5b1ecf"
  near-black: "#101114"
  cool-gray: "#686b82"
  silver-blue: "#9497a9"
  white: "#ffffff"
  border-gray: "#dedee5"
  green: "#149e61"
  green-dark: "#026b3f"
---

# 海洋神秘主义

**定位**：Kraken Purple as primary brand with darker variants；Kraken-Brand + Kraken-Product dual font system；Near-black text with cool blue-gray neutral scale

## 颜色

### Primary

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Kraken Purple | #7132f5 | Primary CTA, brand accent, links |
| Purple Dark | #5741d8 | Button borders, outlined variants |
| Purple Deep | #5b1ecf | Deepest purple |
| Near Black | #101114 | Primary text |

### Neutral

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Cool Gray | #686b82 | Primary neutral, borders at 24% opacity |
| Silver Blue | #9497a9 | Secondary text, muted elements |
| White | #ffffff | Primary surface |
| Border Gray | #dedee5 | Divider borders |

### Semantic

| 名称 | 值 | 用途 |
| --- | --- | --- |
| Green | #149e61 | Success/positive at 16% opacity for badges |
| Green Dark | #026b3f | Badge text |

## 字体

### Font Families

- **Display**: `Kraken-Brand`, fallbacks: `IBM Plex Sans, Helvetica, Arial`
- **UI / Body**: `Kraken-Product`, fallbacks: `Helvetica Neue, Helvetica, Arial`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing |
|------|------|------|--------|-------------|----------------|
| Display Hero | Kraken-Brand | 48px | 700 | 1.17 | -1px |
| Section Heading | Kraken-Brand | 36px | 700 | 1.22 | -0.5px |
| Sub-heading | Kraken-Brand | 28px | 700 | 1.29 | -0.5px |
| Feature Title | Kraken-Product | 22px | 600 | 1.20 | normal |
| Body | Kraken-Product | 16px | 400 | 1.38 | normal |
| Body Medium | Kraken-Product | 16px | 500 | 1.38 | normal |
| Button | Kraken-Product | 16px | 500–600 | 1.38 | normal |
| Caption | Kraken-Product | 14px | 400–700 | 1.43–1.71 | normal |
| Small | Kraken-Product | 12px | 400–500 | 1.33 | normal |
| Micro | Kraken-Product | 7px | 500 | 1.00 | uppercase |

## 组件

### Buttons

**Primary Purple**

- Background: `#7132f5`
- Text: `#ffffff`
- Padding: 13px 16px
- Radius: 12px

**Purple Outlined**

- Background: `#ffffff`
- Text: `#5741d8`
- Border: `1px solid #5741d8`
- Radius: 12px

**Purple Subtle**

- Background: `rgba(133,91,251,0.16)`
- Text: `#7132f5`
- Padding: 8px
- Radius: 12px

**White Button**

- Background: `#ffffff`
- Text: `#101114`
- Radius: 10px
- Shadow: `rgba(0,0,0,0.03) 0px 4px 24px`

**Secondary Gray**

- Background: `rgba(148,151,169,0.08)`
- Text: `#101114`
- Radius: 12px

### Badges

- Success: `rgba(20,158,97,0.16)` bg, `#026b3f` text, 6px radius
- Neutral: `rgba(104,107,130,0.12)` bg, `#484b5e` text, 8px radius

## 布局

### Spacing: 1px, 2px, 3px, 4px, 5px, 6px, 8px, 10px, 12px, 13px, 15px, 16px, 20px, 24px, 25px

### Border Radius: 3px, 6px, 8px, 10px, 12px, 16px, 9999px, 50%

## 阴影与层级

- Subtle: `rgba(0,0,0,0.03) 0px 4px 24px`
- Micro: `rgba(16,24,40,0.04) 0px 1px 4px`

## 规则

### 必须

- Use Kraken Purple (#7132f5) for CTAs and links
- Apply 12px radius on all buttons
- Use Kraken-Brand for headings, Kraken-Product for body
### 禁止

- Don't use pill buttons
- Don't use other purples outside the defined scale

## 响应式

Breakpoints: 375px, 425px, 640px, 768px, 1024px, 1280px, 1536px
