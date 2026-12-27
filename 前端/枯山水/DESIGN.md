# 枯山水 (Zen Garden)

**Slug**: `zen-garden`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 枯山水, 日式, 禅, 砂纹, 石组, 苔藓, 冥想, 庭园, karesansui

---

## 简介

日本枯山水庭园的数字化诠释，以砂纹、石组、苔藓为灵感，追求极致静谧与冥想感。沙白与苔绿的搭配传递出自然之道的宁静力量。

## 设计理念

枯山水（Karesansui）是日本禅宗庭园的最高表现形式。

核心理念：
- 以砂代水：白砂上的纹路象征水面的涟漪与波纹，无水却见水
- 石组之美：精心放置的石组代表山岳与岛屿，以少胜多
- 苔藓之生：苔绿是时间沉淀的痕迹，是静中有动的生命力
- 冥想之境：整座庭园是一个供人静观、内省的空间
- 借景与留白：将周围自然纳入构图，空间本身即是表达

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#4a5548`
- **次色 (Secondary)**: `#f5f3ee`
- **强调色 (Accent)**:
  - Accent 1: `#8a9a7b`
  - Accent 2: `#c4bba8`
  - Accent 3: `#7a7062`
  - Accent 4: `#799d91`

## ✅ 应该做的 (Do's)

- 使用沙白色背景 bg-[#f5f3ee]
- 苔藓绿作为重点色 text-[#8a9a7b]
- 极致留白，慷慨的垂直间距 py-32
- 纤细自然的边框 border-[#c4bba8]/30
- 衬线字体搭配轻字重 font-serif font-light
- 非常缓慢的过渡动画 transition duration-700

## ❌ 不应该做的 (Don'ts)

- 禁止使用明亮鲜艳的色彩
- 禁止使用厚重边框和粗线条
- 禁止使用快速动画和弹跳效果
- 禁止密集排列元素，留白是核心

## AI 开发规则

```
You are designing in Zen Garden (Karesansui) style.
- Sand-white backgrounds: #f5f3ee, #ede9e1
- Moss-green primary text: #4a5548
- Muted natural accents: moss #8a9a7b, sand #c4bba8, stone #7a7062
- Always use serif fonts with light weight (font-serif font-light)
- Extreme whitespace: py-32, generous gaps between all sections
- Ultra-thin borders: border-[#c4bba8]/30
- Very slow transitions: duration-700 or longer
- No bright colors, no heavy borders, no fast animations
- Think raked sand patterns, carefully placed stones, quiet moss
- Every element should feel like it was placed with meditative intention

Animation & Interaction Rules:
- Meditative Slowness: 交互必须缓慢克制，使用 `duration-700` 到 `duration-1000` 与 `ease-in-out`。
- Zero Displacement: 禁止使用 `translate`、`rotate`，避免任何物理位移动效；焦点应通过显隐与色阶变化表达。
- Ephemeral Fades: 仅使用低对比度的颜色加深、透明度浮现、或极淡阴影淡入淡出，不做弹跳与高对比闪烁。
- Quiet Focus: 文本可默认半透明（如 `text-[#4a5548]/70`），hover/focus 时缓慢趋于清晰，保持冥想式节奏。

绝对禁止：

- 禁止使用明亮鲜艳的色彩
- 禁止使用厚重边框和粗线条
- 禁止使用快速动画和弹跳效果
- 禁止密集排列元素，留白是核心

必须遵守：

- 使用沙白色背景 bg-[#f5f3ee]
- 苔藓绿作为重点色 text-[#8a9a7b]
- 极致留白，慷慨的垂直间距 py-32
- 纤细自然的边框 border-[#c4bba8]/30
- 衬线字体搭配轻字重 font-serif font-light
- 非常缓慢的过渡动画 transition duration-700
```

## 全局 CSS

```css
/* Zen Garden (Karesansui) */
:root {
  --zen-bg: #f5f3ee;
  --zen-surface: #ede9e1;
  --zen-text: #4a5548;
  --zen-muted: #7a7062;
  --zen-moss: #8a9a7b;
  --zen-sand: #c4bba8;
  --zen-stone: #7a7062;
  --zen-border: #c4bba8;
}
@keyframes zen-garden-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes zen-garden-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.zen-garden-card {
  position: relative;
  overflow: hidden;
}

.zen-garden-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(74, 85, 72, 0.05), transparent);
  pointer-events: none;
}

.zen-garden-card:hover::before {
  opacity: 1;
}

.zen-garden-gradient {
  background: linear-gradient(135deg, #4a5548, #8a9a7b);
}

.zen-garden-gradient-text {
  background: linear-gradient(135deg, #4a5548, #8a9a7b);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.zen-garden-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(74, 85, 72, 0.08);
}

.zen-garden-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.zen-garden-animate-in {
  animation: zen-garden-fade-in 0.5s ease-out both;
}

.zen-garden-focus { outline: 2px solid var(--zen-garden-primary, currentColor); outline-offset: 2px; }

/* Responsive utilities */
@media (prefers-reduced-motion: reduce) {
  .zen-garden-animate-in {
    animation: none;
  }
}

@media (min-width: 768px) {
  .zen-garden-card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }
}

/* Print styles */
@media print {
  .zen-garden-gradient,
  .zen-garden-frosted {
    background: none;
    backdrop-filter: none;
  }
}
```

## 组件示例

### 按钮

枯山水按钮，透明底色搭配细底线

```jsx
<button className="
  px-8 py-3
  bg-transparent
  text-[#4a5548]/70 font-serif text-sm tracking-widest
  border border-transparent
  hover:border-[#8a9a7b]/30
  hover:text-[#4a5548]
  hover:bg-[#8a9a7b]/5
  hover:shadow-[0_0_20px_rgba(138,154,123,0.05)]
  focus-visible:outline-none focus-visible:border-[#8a9a7b]/40
  transition-all duration-1000 ease-in-out
">
  Enter Quietude
</button>
```

### 卡片

枯山水卡片，沙白背景搭配苔绿左边框

```jsx
<div className="
  group p-12
  bg-[#f5f3ee]
  border-l border-[#8a9a7b]/30
  hover:border-[#8a9a7b]/50
  transition-colors duration-1000 ease-in-out
">
  <h3 className="text-xl font-serif font-light text-[#4a5548]/60 group-hover:text-[#4a5548] tracking-widest mb-6 transition-colors duration-1000 ease-in-out">
    静 寂
  </h3>
  <p className="text-[#4a5548]/50 font-serif font-light leading-loose group-hover:text-[#4a5548]/80 transition-colors duration-1000 ease-in-out delay-100">
    Listen to the sound of snow falling on moss. The mind becomes clear when the water is still.
  </p>
</div>
```

### 输入框

枯山水输入框，极简底线风格

```jsx
<input
  type="text"
  placeholder="..."
  className="
    w-full px-0 py-2
    bg-transparent
    border-b border-[#c4bba8]/40
    text-[#4a5548] font-serif
    placeholder-[#c4bba8]
    focus:outline-none focus:border-[#8a9a7b]
    transition-colors duration-700
  "
/>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#c4bba8]/30",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-sm",
    "lg": "shadow-sm",
    "none": "shadow-none",
    "hover": "hover:shadow-sm",
    "focus": "focus:ring-1 focus:ring-[#8a9a7b]/20",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-colors duration-700",
    "active": "active:opacity-80"
  },
  "typography": {
    "heading": "font-serif font-light tracking-wide",
    "body": "font-serif font-light",
    "mono": "font-mono font-light",
    "sizes": {
      "hero": "text-3xl md:text-5xl lg:text-6xl",
      "h1": "text-2xl md:text-4xl",
      "h2": "text-xl md:text-2xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-24 md:py-32 lg:py-40",
    "container": "px-8 md:px-16 lg:px-24",
    "card": "p-8 md:p-10",
    "gap": {
      "sm": "gap-6",
      "md": "gap-10",
      "lg": "gap-16"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f5f3ee]",
      "secondary": "bg-[#ede9e1]",
      "accent": [
        "bg-[#8a9a7b]/10",
        "bg-[#c4bba8]/10",
        "bg-[#7a7062]/10"
      ]
    },
    "text": {
      "primary": "text-[#4a5548]",
      "secondary": "text-[#7a7062]",
      "muted": "text-[#c4bba8]"
    },
    "button": {
      "primary": "bg-transparent border-b border-[#4a5548]/25 text-[#4a5548]",
      "secondary": "bg-transparent border-b border-[#c4bba8] text-[#7a7062]",
      "danger": "bg-transparent border-b border-[#7a7062] text-[#7a7062]"
    }
  },
  "forbidden": {
    "classes": [
      "bg-black",
      "bg-gray-900",
      "bg-slate-900",
      "font-black",
      "font-extrabold",
      "font-bold",
      "border-2",
      "border-4",
      "border-[3px]",
      "border-[4px]",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "bg-gradient-to-r",
      "bg-gradient-to-b",
      "text-6xl",
      "text-7xl",
      "text-8xl",
      "animate-bounce",
      "animate-spin",
      "animate-pulse",
      "bg-red-500",
      "bg-blue-500",
      "bg-yellow-500",
      "bg-pink-500"
    ],
    "patterns": [
      "^bg-(?:black|gray-9|slate-9)",
      "^font-(?:black|extrabold|bold)$",
      "^shadow-(?:lg|xl|2xl)$",
      "^bg-gradient",
      "^animate-(?:bounce|spin|pulse)$",
      "^text-(?:[6-9]xl|\\dxl)$",
      "^border-(?:[2-9]|\\[\\d+px\\])$",
      "^bg-(?:red|blue|yellow|pink|orange|purple)-"
    ],
    "reasons": {
      "bg-black": "Zen garden uses natural sand/stone tones, not darkness",
      "font-bold": "Only light and extralight weights convey meditative calm",
      "shadow-lg": "Shadows must be minimal or absent for quiet aesthetic",
      "bg-gradient-to-r": "No gradients; use flat, natural tones only",
      "animate-bounce": "No energetic animations; only very slow transitions allowed",
      "border-2": "Thick borders disrupt the delicate zen garden balance",
      "bg-red-500": "Bright colors violate the muted natural palette"
    }
  },
  "required": {
    "button": [
      "transition-all",
      "duration-200"
    ],
    "card": [
      "bg-[#f5f3ee]",
      "border",
      "border-[#c4bba8]/40",
      "rounded-sm"
    ],
    "input": [
      "bg-transparent",
      "focus:outline-none",
      "focus:border-[#4a5548]"
    ]
  }
}
```

## Component Recipes

```json
{
  "button": {
    "id": "button",
    "name": "Button",
    "nameZh": "按钮",
    "description": "Peaceful button with muted green tones and subtle borders",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "tracking-wide",
        "rounded-sm",
        "transition-all duration-200"
      ]
    },
    "parameters": [
      {
        "id": "size",
        "label": "Size",
        "labelZh": "尺寸",
        "type": "select",
        "options": [
          {
            "value": "sm",
            "label": "Small",
            "labelZh": "小",
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-7 py-3.5 text-lg"
          }
        ],
        "default": "md"
      },
      {
        "id": "fullWidth",
        "label": "Full Width",
        "labelZh": "全宽",
        "type": "boolean",
        "default": false,
        "trueClasses": "w-full"
      }
    ],
    "variants": {
      "primary": {
        "id": "primary",
        "label": "Primary",
        "labelZh": "主要",
        "classes": [
          "bg-[#4a5548] text-[#f5f3ee] border border-[#4a5548]"
        ]
      },
      "ghost": {
        "id": "ghost",
        "label": "Ghost",
        "labelZh": "幽灵",
        "classes": [
          "bg-transparent text-[#4a5548] border border-[#c4bba8]"
        ]
      }
    },
    "slots": [
      {
        "id": "icon",
        "label": "Icon",
        "labelZh": "图标",
        "required": false,
        "type": "icon"
      },
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Click",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#3a4438]"
      ],
      "active": [
        "active:scale-[0.98]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Calm card with warm stone-like borders",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f3ee]",
        "border border-[#c4bba8]/40",
        "rounded-sm",
        "overflow-hidden"
      ]
    },
    "parameters": [
      {
        "id": "padding",
        "label": "Padding",
        "labelZh": "内边距",
        "type": "select",
        "options": [
          {
            "value": "sm",
            "label": "Small",
            "labelZh": "小",
            "classes": "p-3"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-7"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Zen Garden",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "A peaceful stone arrangement",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-md"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Minimalist input with bottom border and natural tones",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-transparent",
        "border-b border-[#c4bba8]",
        "text-[#4a5548]",
        "placeholder:text-[#7a7062]/50",
        "focus:outline-none",
        "transition-all duration-200"
      ]
    },
    "parameters": [
      {
        "id": "size",
        "label": "Size",
        "labelZh": "尺寸",
        "type": "select",
        "options": [
          {
            "value": "sm",
            "label": "Small",
            "labelZh": "小",
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2.5 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3.5 text-lg"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Enter text...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#4a5548]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### SaaS 着陆页

生成 枯山水风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Zen Garden style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 枯山水风格的作品集页面

```
Create a portfolio showcase page using Zen Garden style with project grid, about section, contact form, and consistent visual language.
```

