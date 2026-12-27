# 哥特萝莉风 (Gothic Lolita)

**Slug**: `gothic-lolita`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 哥特, 萝莉塔, 维多利亚, 蕾丝, 暗黑优雅, 玫瑰, 十字架, expressive, bold, vibrant

---

## 简介

维多利亚蕾丝、黑色缎带、十字架与玫瑰的暗黑优雅，融合哥特式建筑装饰与洛丽塔精致细节的暗色浪漫美学。

## 设计理念

Gothic Lolita（哥特萝莉）是一种融合维多利亚时代与哥特美学的视觉风格，起源于日本街头时尚。

核心理念：
- 暗黑优雅：黑色为主调，搭配深紫和血红点缀
- 精致细节：蕾丝花边、缎带蝴蝶结、十字架装饰
- 维多利亚风情：繁复的衬线字体、对称的装饰花纹
- 浪漫黑暗：玫瑰、烛台、哥特式拱门等元素

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#4a1a4a`
- **次色 (Secondary)**: `#8b1a2a`
- **强调色 (Accent)**:
  - Accent 1: `#e5e5e5`
  - Accent 2: `#1a1a1a`
  - Accent 3: `#6b2d5b`
  - Accent 4: `#e5e5e5`

## ✅ 应该做的 (Do's)

- 使用黑色深色为主背景
- 搭配深紫 #4a1a4a 和血红 #8b1a2a 点缀
- 使用装饰性衬线字体
- 添加蕾丝花边、缎带等装饰元素
- 使用哥特式对称花纹或十字架图案
- 保持精致典雅的整体氛围

## ❌ 不应该做的 (Don'ts)

- 禁止使用明亮鲜艳的颜色
- 禁止使用可爱卡通风格元素
- 禁止使用现代极简设计
- 禁止使用过于圆润的形状

## AI 开发规则

```
你是一个 Gothic Lolita 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用明亮鲜艳的颜色
- 禁止使用可爱卡通风格元素
- 禁止使用现代极简设计
- 禁止使用过于圆润的形状

## 必须遵守

- 使用黑色深色为主背景
- 搭配深紫 #4a1a4a 和血红 #8b1a2a 点缀
- 使用装饰性衬线字体
- 添加蕾丝花边、缎带等装饰元素
- 使用哥特式对称花纹或十字架图案
- 保持精致典雅的整体氛围

## 配色

主色调：
- 黑色: #0a0a0a
- 深紫: #4a1a4a
- 血红: #8b1a2a
- 银白: #e5e5e5

## 特殊元素

- 蕾丝花边图案
- 十字架装饰
- 玫瑰图案
- 对称装饰花纹
- 哥特式拱门

## Animation & Interaction Rules

- Velvet Depth: hover 以深紫/血红阴影的缓慢扩散为主，体现丝绒质感，避免轻浮弹跳。
- Lace Elegance: 交互时长建议 duration-500 到 700，使用 ease-in-out 保持精致与克制。
- Corset Press: active 使用轻微收束（scale-[0.98]）和内阴影加强，模拟束腰式阻尼反馈。
- Silver Whisper: 边框与文字可在 hover 中缓慢浮现银白微光，增强暗黑华丽层次。

## Layout & Spacing
- Section padding: py-16 md:py-24
- Card padding: p-6 md:p-8
- Gap between cards: gap-6 md:gap-8
- Max content width: max-w-6xl mx-auto

## Responsive Design
- Mobile-first approach with Tailwind breakpoints
- Stack elements vertically on mobile (flex-col), row on desktop (md:flex-row)
- Reduce font sizes on mobile: text-3xl md:text-5xl for headings
- Touch-friendly targets: min 44px for interactive elements

## Self-Check Verification
After generating code, verify:
1. All interactive elements have hover/focus/active states
2. Color contrast meets WCAG 2.1 AA (4.5:1 for text)
3. Layout is responsive across breakpoints
4. Typography hierarchy is clear (h1 > h2 > h3 > body)
5. Spacing is consistent using the defined scale
6. All animations respect prefers-reduced-motion
```

## 全局 CSS

```css
/* Gothic Lolita 全局样式 */

:root {
  --gl-black: #0a0a0a;
  --gl-purple: #4a1a4a;
  --gl-red: #8b1a2a;
  --gl-silver: #e5e5e5;
}

/* 蕾丝花边装饰 */
.gl-lace-border {
  border-image: repeating-linear-gradient(
    90deg,
    var(--gl-purple) 0px,
    var(--gl-purple) 4px,
    transparent 4px,
    transparent 8px
  ) 1;
}

/* 哥特十字架装饰 */
.gl-cross::before {
  content: "+";
  font-size: 1.2em;
  color: var(--gl-red);
  margin-right: 0.5em;
}

/* 玫瑰阴影 */
.gl-rose-shadow {
  box-shadow:
    0 4px 16px rgba(139, 26, 42, 0.3),
    inset 0 1px 0 rgba(229, 229, 229, 0.1);
}

/* 暗色渐变 */
.gl-dark-gradient {
  background: linear-gradient(
    to bottom,
    #0a0a0a 0%,
    #1a0a1a 50%,
    #0a0a0a 100%
  );
}
@keyframes gothic-lolita-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes gothic-lolita-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.gothic-lolita-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(74, 26, 74, 0.08);
}

.gothic-lolita-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.gothic-lolita-animate-in {
  animation: gothic-lolita-fade-in 0.5s ease-out both;
}

.gothic-lolita-focus { outline: 2px solid var(--gothic-lolita-primary, currentColor); outline-offset: 2px; }

/* Responsive utilities */
@media (prefers-reduced-motion: reduce) {
  .gothic-lolita-animate-in {
    animation: none;
  }
}

@media (min-width: 768px) {
  .gothic-lolita-card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }
}

/* Print styles */
@media print {
  .gothic-lolita-gradient,
  .gothic-lolita-frosted {
    background: none;
    backdrop-filter: none;
  }
}
```

## 组件示例

### 按钮

哥特萝莉风格按钮

```jsx
<button className="
  px-8 py-4
  bg-[#0a0a0a]
  border border-[#4a1a4a]
  text-[#e5e5e5] font-serif tracking-[0.2em]
  shadow-[inset_0_0_10px_rgba(74,26,74,0.3)]
  hover:bg-[#1a0a1a]
  hover:border-[#8b1a2a]
  hover:text-white
  hover:shadow-[0_8px_24px_rgba(139,26,42,0.35),inset_0_0_12px_rgba(139,26,42,0.2)]
  active:scale-[0.98]
  active:shadow-[inset_0_0_24px_rgba(0,0,0,0.8)]
  transition-all duration-500 ease-in-out
">
  Unlock Secret
</button>
```

### 卡片

哥特萝莉风格卡片

```jsx
<div className="
  group
  p-8
  bg-gradient-to-b from-[#1a0a1a] to-[#0a0a0a]
  border border-[#4a1a4a]/50
  shadow-[0_4px_16px_rgba(74,26,74,0.35)]
  hover:border-[#8b1a2a]/70
  hover:shadow-[0_10px_30px_rgba(139,26,42,0.25)]
  transition-all duration-700 ease-in-out
  relative overflow-hidden
">
  <div className="absolute top-4 left-4 w-6 h-6 border-l border-t border-[#e5e5e5]/20 transition-colors duration-500 group-hover:border-[#e5e5e5]/60" />
  <div className="absolute top-4 right-4 w-6 h-6 border-r border-t border-[#e5e5e5]/20 transition-colors duration-500 group-hover:border-[#e5e5e5]/60" />

  <div className="mb-6 flex justify-center opacity-40 group-hover:opacity-100 transition-opacity duration-500">
    <div className="h-6 w-px bg-[#e5e5e5]/70 relative">
      <div className="absolute left-[-8px] top-1/2 h-px w-4 -translate-y-1/2 bg-[#e5e5e5]/70" />
    </div>
  </div>

  <h3 className="text-2xl font-serif text-[#e5e5e5] mb-3 tracking-widest text-center group-hover:drop-shadow-[0_0_8px_rgba(229,229,229,0.25)] transition-all duration-500">
    Dark Elegance
  </h3>
  <p className="text-[#e5e5e5]/60 font-serif text-center group-hover:text-[#e5e5e5]/85 transition-colors duration-500">
    A whisper of lace and shadow, wrapped in velvet moonlight.
  </p>
</div>
```

### 输入框

哥特萝莉风格输入框

```jsx
<input
  type="text"
  placeholder="Enter text..."
  className="
    w-full px-6 py-4
    bg-[#0a0a0a]/80
    border border-[#4a1a4a]/50
    text-[#e5e5e5] placeholder-[#4a1a4a]/60
    font-serif
    focus:border-[#8b1a2a]
    focus:shadow-[0_0_12px_rgba(139,26,42,0.4)]
    focus:outline-none
    transition-all
  "
/>
```

### Hero 区块

哥特萝莉风格 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-gradient-to-b from-[#0a0a0a] via-[#1a0a1a] to-[#0a0a0a]
  relative overflow-hidden
">
  {/* Ornate border frame */}
  <div className="absolute inset-4 border border-[#4a1a4a]/30" />
  <div className="absolute inset-8 border border-[#8b1a2a]/20" />

  <div className="relative z-10 text-center px-6">
    <div className="w-16 h-0.5 bg-[#8b1a2a] mx-auto mb-6" />
    <h1 className="text-5xl md:text-7xl font-serif text-[#e5e5e5] mb-4 tracking-wider">
      Gothic Lolita
    </h1>
    <p className="text-lg text-[#e5e5e5]/60 font-serif mb-8">
      Dark elegance, Victorian grace
    </p>
    <div className="w-16 h-0.5 bg-[#8b1a2a] mx-auto" />
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#4a1a4a]/50",
    "radius": "rounded-sm",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_2px_6px_rgba(74,26,74,0.3)] md:shadow-[0_2px_8px_rgba(74,26,74,0.3)]",
    "md": "shadow-[0_4px_12px_rgba(74,26,74,0.4)] md:shadow-[0_4px_16px_rgba(74,26,74,0.4)]",
    "lg": "shadow-[0_8px_20px_rgba(139,26,42,0.4)] md:shadow-[0_8px_28px_rgba(139,26,42,0.4)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_8px_24px_rgba(139,26,42,0.5)]",
    "focus": "focus:shadow-[0_0_12px_rgba(139,26,42,0.4)]",
    "colored": {
      "purple": "shadow-[0_4px_16px_rgba(74,26,74,0.5)]",
      "red": "shadow-[0_4px_16px_rgba(139,26,42,0.5)]",
      "silver": "shadow-[0_4px_16px_rgba(229,229,229,0.15)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-[1.02]"
  },
  "typography": {
    "heading": "font-serif tracking-wide",
    "body": "font-serif",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl lg:text-7xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-20 lg:py-28",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-5 md:p-8",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#0a0a0a]",
      "secondary": "bg-[#1a0a1a]",
      "accent": [
        "bg-[#4a1a4a]",
        "bg-[#8b1a2a]",
        "bg-[#6b2d5b]"
      ]
    },
    "text": {
      "primary": "text-[#e5e5e5]",
      "secondary": "text-[#e5e5e5]/70",
      "muted": "text-[#4a1a4a]/70"
    },
    "button": {
      "primary": "bg-[#4a1a4a] text-[#e5e5e5] border border-[#8b1a2a]/60",
      "secondary": "bg-[#0a0a0a] text-[#e5e5e5] border border-[#4a1a4a]/60",
      "danger": "bg-[#8b1a2a] text-[#e5e5e5]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-full",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "bg-white",
      "bg-gray-50",
      "bg-gray-100",
      "text-black",
      "bg-pink-",
      "bg-yellow-",
      "bg-green-",
      "bg-blue-",
      "text-pink-",
      "text-yellow-",
      "text-green-",
      "shadow-[0_0_",
      "neon"
    ],
    "patterns": [
      "^rounded-(?:full|xl|2xl|3xl)$",
      "^bg-(?:white|gray-[1-3]|pink-|yellow-|green-|blue-)",
      "^text-(?:black|pink-|yellow-|green-)"
    ],
    "reasons": {
      "rounded-full": "Gothic Lolita uses sharp corners (rounded-sm) for a Victorian architectural feel",
      "bg-white": "Gothic Lolita uses dark backgrounds with deep purple and red accents",
      "text-black": "Gothic Lolita uses silver-white text on dark backgrounds",
      "bg-pink-": "Gothic Lolita uses muted blood-red, not bright pink"
    }
  },
  "required": {
    "button": [
      "rounded-sm",
      "border",
      "font-serif",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "rounded-sm",
      "bg-[#0a0a0a]/90",
      "border",
      "border-[#4a1a4a]/50",
      "shadow-[0_4px_16px_rgba(74,26,74,0.4)]"
    ],
    "input": [
      "rounded-sm",
      "border",
      "border-[#4a1a4a]/50",
      "bg-[#0a0a0a]/80",
      "text-[#e5e5e5]",
      "font-serif",
      "focus:shadow-[0_0_12px_rgba(139,26,42,0.4)]",
      "focus:outline-none"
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
    "description": "Dark Victorian button with lace-inspired borders, ornate serif text and elegant hover effects",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "tracking-wide",
        "rounded-sm",
        "border",
        "transition-all duration-300 ease-in-out"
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
            "classes": "px-4 py-2 md:px-6 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-3 md:px-8 md:py-4 text-base md:text-lg"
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
          "bg-[#4a1a4a] text-[#e5e5e5]",
          "border-[#8b1a2a]/60",
          "shadow-[0_2px_8px_rgba(75,26,75,0.5)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#0a0a0a] text-[#e5e5e5]",
          "border-[#4a1a4a]/60",
          "shadow-[0_2px_8px_rgba(10,10,10,0.5)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#8b1a2a]",
          "border-[#8b1a2a]/50",
          "shadow-[0_1px_4px_rgba(139,26,42,0.3)]"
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
        "default": "Click Me",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_4px_16px_rgba(139,26,42,0.5)]",
        "hover:border-[#8b1a2a]"
      ],
      "active": [
        "active:scale-95"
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
    "description": "Dark Victorian card with ornate lace-like borders and deep purple accents",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#0a0a0a]/90",
        "rounded-sm",
        "border border-[#4a1a4a]/50",
        "shadow-[0_4px_16px_rgba(74,26,74,0.4)]",
        "transition-all duration-300 ease-in-out"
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
            "classes": "p-3 md:p-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-10"
          }
        ],
        "default": "md"
      },
      {
        "id": "interactive",
        "label": "Interactive",
        "labelZh": "可交互",
        "type": "boolean",
        "default": true,
        "trueClasses": "hover:-translate-y-1 cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "rose": {
        "id": "rose",
        "label": "Rose",
        "labelZh": "玫瑰",
        "classes": [
          "border-[#8b1a2a]/50",
          "shadow-[0_4px_16px_rgba(139,26,42,0.3)]"
        ]
      },
      "silver": {
        "id": "silver",
        "label": "Silver",
        "labelZh": "银白",
        "classes": [
          "border-[#e5e5e5]/30",
          "shadow-[0_4px_16px_rgba(229,229,229,0.15)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Card Title",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Card content goes here",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_8px_24px_rgba(139,26,42,0.4)]",
        "hover:border-[#8b1a2a]/60"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark elegant input with ornate border styling and Victorian aesthetic",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-sm",
        "border border-[#4a1a4a]/50",
        "bg-[#0a0a0a]/80",
        "text-[#e5e5e5]",
        "placeholder:text-[#4a1a4a]/60",
        "font-serif",
        "focus:outline-none",
        "transition-all duration-300 ease-in-out"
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
            "classes": "px-2 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-2 md:px-4 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-3 md:px-5 md:py-4 text-base md:text-lg"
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
      },
      "rose": {
        "id": "rose",
        "label": "Rose",
        "labelZh": "玫瑰",
        "classes": [
          "border-[#8b1a2a]/50",
          "text-[#e5e5e5]",
          "placeholder:text-[#8b1a2a]/40"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Type here...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#8b1a2a]",
        "focus:shadow-[0_0_12px_rgba(139,26,42,0.4)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "lacePanel": {
    "id": "lacePanel",
    "name": "Lace Panel",
    "nameZh": "蕾丝面板",
    "description": "Decorative panel with lace-like border pattern and corner rose ornaments",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#0a0a0a]/95",
        "border-2 border-[#4a1a4a]",
        "p-6"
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
            "classes": "p-4"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-6"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-8"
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
      },
      "rose": {
        "id": "rose",
        "label": "Rose",
        "labelZh": "玫瑰",
        "classes": [
          "border-[#8b1a2a]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "type": "children"
      }
    ],
    "states": {}
  },
  "ribbonBadge": {
    "id": "ribbonBadge",
    "name": "Ribbon Badge",
    "nameZh": "丝带徽章",
    "description": "Elegant ribbon-shaped badge with Victorian styling",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center",
        "px-4 py-1",
        "bg-[#4a1a4a]",
        "text-[#e5e5e5]",
        "font-serif text-sm",
        "relative"
      ]
    },
    "parameters": [
      {
        "id": "visible",
        "label": "Visible",
        "labelZh": "可见",
        "type": "boolean",
        "default": true,
        "trueClasses": "opacity-100",
        "falseClasses": "opacity-0"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "bg-[#4a1a4a]"
        ]
      },
      "rose": {
        "id": "rose",
        "label": "Rose",
        "labelZh": "玫瑰",
        "classes": [
          "bg-[#8b1a2a]"
        ]
      },
      "silver": {
        "id": "silver",
        "label": "Silver",
        "labelZh": "银白",
        "classes": [
          "bg-[#e5e5e5]/20 border border-[#e5e5e5]/40"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Badge",
        "type": "text"
      }
    ],
    "states": {}
  },
  "rosetteBadge": {
    "id": "rosetteBadge",
    "name": "Rosette Badge",
    "nameZh": "玫瑰花结徽章",
    "description": "Rosette badge with layered ribbon edges",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "w-16 h-16",
        "rounded-sm",
        "bg-[#8b1a2a]",
        "text-[#e5e5e5]",
        "font-serif font-bold",
        "shadow-[0_0_0_4px_#4a1a4a,0_0_0_6px_#8b1a2a]"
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
            "classes": "w-12 h-12 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-16 h-16 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-20 h-20 text-base"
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
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "NEW",
        "type": "text"
      }
    ],
    "states": {}
  },
  "rosaryProgress": {
    "id": "rosaryProgress",
    "name": "Rosary Progress",
    "nameZh": "念珠进度条",
    "description": "Progress indicator styled as a string of rosary beads",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "flex items-center gap-2"
      ]
    },
    "parameters": [
      {
        "id": "steps",
        "label": "Steps",
        "labelZh": "步数",
        "type": "select",
        "options": [
          {
            "value": "3",
            "label": "3 Steps",
            "labelZh": "3步",
            "classes": ""
          },
          {
            "value": "5",
            "label": "5 Steps",
            "labelZh": "5步",
            "classes": ""
          },
          {
            "value": "7",
            "label": "7 Steps",
            "labelZh": "7步",
            "classes": ""
          }
        ],
        "default": "5"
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
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": false,
        "type": "children"
      }
    ],
    "states": {}
  },
  "laceDivider": {
    "id": "laceDivider",
    "name": "Lace Divider",
    "nameZh": "蕾丝分隔线",
    "description": "Decorative horizontal divider with lace pattern",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "w-full h-px",
        "bg-gradient-to-r from-transparent via-[#4a1a4a] to-transparent",
        "relative"
      ]
    },
    "parameters": [
      {
        "id": "visible",
        "label": "Visible",
        "labelZh": "可见",
        "type": "boolean",
        "default": true,
        "trueClasses": "opacity-100",
        "falseClasses": "opacity-0"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "rose": {
        "id": "rose",
        "label": "Rose",
        "labelZh": "玫瑰",
        "classes": [
          "via-[#8b1a2a]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": false,
        "type": "children"
      }
    ],
    "states": {}
  },
  "ornateDropdown": {
    "id": "ornateDropdown",
    "name": "Ornate Dropdown",
    "nameZh": "华丽下拉菜单",
    "description": "Victorian-styled dropdown menu with decorative borders",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#0a0a0a]",
        "border border-[#4a1a4a]",
        "shadow-[0_4px_16px_rgba(74,26,74,0.4)]"
      ]
    },
    "parameters": [
      {
        "id": "visible",
        "label": "Visible",
        "labelZh": "可见",
        "type": "boolean",
        "default": true,
        "trueClasses": "opacity-100",
        "falseClasses": "opacity-0"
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
        "id": "trigger",
        "label": "Trigger",
        "labelZh": "触发器",
        "required": true,
        "type": "children"
      },
      {
        "id": "content",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#8b1a2a]"
      ]
    }
  }
}
```

## 示例提示词

### 暗色优雅落地页

维多利亚哥特风格的品牌落地页

```
用 Gothic Lolita 风格创建一个暗色优雅的落地页，要求：
1. 背景：黑色深色渐变
2. 标题：装饰性衬线字体，银白色
3. 装饰：蕾丝花边边框和十字架图案
4. 按钮：深紫配血红边框
5. 整体暗色浪漫氛围
```

### SaaS 着陆页

生成 哥特萝莉风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Gothic Lolita style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 哥特萝莉风风格的作品集页面

```
Create a portfolio showcase page using Gothic Lolita style with project grid, about section, contact form, and consistent visual language.
```

