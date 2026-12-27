# 吉卜力风格 (Ghibli Style)

**Slug**: `ghibli-style`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 吉卜力, 宫崎骏, 手绘, 治愈, 自然, 梦幻, 动画, expressive, bold, vibrant

---

## 简介

灵感源自吉卜力工作室动画的设计风格，温暖柔和的色调、手绘质感、自然元素和梦幻氛围，传递治愈与诗意。

## 设计理念

Ghibli Style（吉卜力风格）受日本吉卜力工作室动画影响，以温暖、治愈、富有诗意的视觉语言著称。

核心理念：
- 手绘质感：保留手工绘制的温度和不完美
- 自然主题：云朵、森林、天空等自然元素
- 柔和色调：温暖的大地色系和天空色
- 梦幻氛围：创造宁静治愈的视觉体验

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#7cb9a8`
- **次色 (Secondary)**: `#f4e4bc`
- **强调色 (Accent)**:
  - Accent 1: `#e8a87c`
  - Accent 2: `#85cdca`
  - Accent 3: `#c38d94`
  - Accent 4: `#9ec069`

## ✅ 应该做的 (Do's)

- 使用柔和温暖的色调
- 添加手绘风格的插图或边框
- 融入自然元素（云、树、花）
- 使用圆润柔和的形状
- 添加微妙的纹理效果
- 创造梦幻般的渐变背景
- 交互动效保持微风感（duration-500 到 700，轻微浮动和小角度旋转）

## ❌ 不应该做的 (Don'ts)

- 禁止使用过于锐利的边缘
- 禁止使用高对比的刺眼配色
- 禁止使用冰冷的科技感元素
- 禁止过于复杂的动效
- 禁止快速硬切与突兀的高频动效

## AI 开发规则

```
你是一个 Ghibli Style 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用过于锐利的边缘
- 禁止使用高对比的刺眼配色
- 禁止使用冰冷的科技感元素
- 禁止过于复杂的动效
- 禁止快速硬切与突兀的高频动效

## 必须遵守

- 使用柔和温暖的色调
- 添加手绘风格的插图或边框
- 融入自然元素（云、树、花）
- 使用圆润柔和的形状
- 添加微妙的纹理效果
- 创造梦幻般的渐变背景
- 交互动效保持微风感（duration-500 到 700，轻微浮动和小角度旋转）

## 配色

主色调：
- 鼠尾草绿: #7cb9a8
- 奶油色: #f4e4bc
- 珊瑚橙: #e8a87c
- 天空蓝: #85cdca
- 玫瑰粉: #c38d94
- 深棕色: #5a4a3a (文字)

## 装饰元素

- 云朵形状
- 柔和的圆形
- 自然图案
- 渐变背景

## Animation & Interaction Rules

- Gentle Breeze: 悬停动画需轻柔克制，可使用微小浮动与低角度旋转（约 1deg 内）模拟自然风感。
- Watercolor Glow: 阴影应使用本体色的柔和扩散（如鼠尾草绿系），避免厚重黑影破坏水彩质地。
- Soft Cushion: 点击反馈使用温和按压（如 `active:scale-[0.98]`），避免机械式快速收缩。
- Magic Longing: 交互节奏建议 `duration-500` 到 `duration-700`，搭配 `ease-in-out` 保持童话般从容。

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
/* Ghibli Style 全局样式 */

:root {
  --ghibli-sage: #7cb9a8;
  --ghibli-cream: #f4e4bc;
  --ghibli-coral: #e8a87c;
  --ghibli-sky: #85cdca;
  --ghibli-rose: #c38d94;
  --ghibli-brown: #5a4a3a;
}

/* 柔和渐变背景 */
.ghibli-sky-gradient {
  background: linear-gradient(180deg, #87ceeb 0%, #b4e4f5 50%, #f4e4bc 100%);
}

/* 手绘风格边框 */
.ghibli-border {
  border: 2px solid rgba(212, 196, 154, 0.5);
  border-radius: 1.5rem;
}

/* 云朵样式 */
.ghibli-cloud {
  background: rgba(255, 255, 255, 0.5);
  border-radius: 9999px;
  filter: blur(4px);
}

/* 柔和阴影 */
.ghibli-shadow {
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.08);
}
@keyframes ghibli-style-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes ghibli-style-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.ghibli-style-card {
  position: relative;
  overflow: hidden;
}

.ghibli-style-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(124, 185, 168, 0.05), transparent);
  pointer-events: none;
}

.ghibli-style-card:hover::before {
  opacity: 1;
}

.ghibli-style-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(124, 185, 168, 0.08);
}

.ghibli-style-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.ghibli-style-animate-in {
  animation: ghibli-style-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

吉卜力风格按钮

```jsx
<button className="
  px-8 py-4
  bg-gradient-to-b from-[#85cdca] to-[#7cb9a8]
  text-white font-medium
  rounded-full
  border-2 border-[#5a9a8a]/25
  shadow-[0_8px_20px_rgba(124,185,168,0.3)]
  hover:shadow-[0_12px_30px_rgba(124,185,168,0.45)]
  hover:-translate-y-1 hover:scale-[1.01] hover:rotate-[0.8deg]
  active:scale-[0.98] active:rotate-0 active:translate-y-0
  transition-all duration-500 ease-in-out
">
  Begin Journey
</button>
```

### 卡片

吉卜力风格卡片

```jsx
<div className="group p-8
  bg-gradient-to-br from-[#f4e4bc]/90 to-[#e8d5a3]/90
  rounded-3xl
  border border-[#d4c49a]/45
  shadow-[0_8px_30px_rgba(90,74,58,0.06)]
  hover:shadow-[0_16px_40px_rgba(124,185,168,0.18)]
  hover:-translate-y-1.5 hover:-rotate-[0.8deg] hover:scale-[1.01]
  transition-all duration-700 ease-in-out
  backdrop-blur-sm
">
  <div className="w-16 h-16 bg-gradient-to-br from-[#85cdca] to-[#7cb9a8] rounded-full flex items-center justify-center mb-6 shadow-inner group-hover:scale-105 group-hover:rotate-6 transition-all duration-500 ease-in-out">
    {/* Cloud icon */}
    <svg className="w-8 h-8 text-white" viewBox="0 0 24 24" fill="currentColor">
      <path d="M19.35 10.04C18.67 6.59 15.64 4 12 4 9.11 4 6.6 5.64 5.35 8.04 2.34 8.36 0 10.91 0 14c0 3.31 2.69 6 6 6h13c2.76 0 5-2.24 5-5 0-2.64-2.05-4.78-4.65-4.96z"/>
    </svg>
  </div>
  <h3 className="text-2xl font-semibold text-[#5a4a3a] mb-2 group-hover:text-[#7cb9a8] transition-colors duration-500">
    Sky Garden
  </h3>
  <p className="text-[#7a6a5a] leading-relaxed group-hover:text-[#5a4a3a] transition-colors duration-500">
    Where dreams float among the clouds, carried by the gentle wind of summer.
  </p>
</div>
```

### 输入框

吉卜力风格输入框

```jsx
<input
  type="text"
  placeholder="Write your story..."
  className="
    w-full px-5 py-4
    bg-[#f4e4bc]/60
    border-2 border-[#d4c49a]/40
    rounded-2xl
    text-[#5a4a3a] placeholder-[#a89a7a]
    focus:outline-none focus:border-[#7cb9a8]
    focus:bg-[#f4e4bc]/80
    transition-all duration-300
  "
/>
```

### Hero 区块

吉卜力风格 Hero

```jsx
<section className="
  min-h-screen
  bg-gradient-to-b from-[#87ceeb] via-[#b4e4f5] to-[#f4e4bc]
  relative overflow-hidden
  flex items-center justify-center
  px-6
">
  {/* Clouds */}
  <div className="absolute top-20 left-10 w-32 h-16 bg-white/60 rounded-full blur-sm" />
  <div className="absolute top-32 right-20 w-40 h-20 bg-white/50 rounded-full blur-sm" />
  <div className="absolute top-16 right-40 w-24 h-12 bg-white/40 rounded-full blur-sm" />

  <div className="relative z-10 text-center max-w-2xl">
    <h1 className="text-5xl md:text-7xl font-semibold text-[#5a4a3a] mb-6 leading-tight">
      A World of
      <br />
      <span className="text-[#7cb9a8]">Wonder</span>
    </h1>
    <p className="text-xl text-[#7a6a5a] mb-8 leading-relaxed">
      Where every journey begins with a single step into the magical unknown.
    </p>
    <button className="px-10 py-4 bg-gradient-to-b from-[#7cb9a8] to-[#5a9a8a] text-white font-medium rounded-full shadow-[0_4px_20px_rgba(124,185,168,0.4)] hover:-translate-y-1 transition-all duration-300">
      Start Adventure
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#7cb9a8]/40",
    "radius": "rounded-2xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_2px_8px_rgba(124,185,168,0.15)]",
    "md": "shadow-[0_4px_16px_rgba(124,185,168,0.2)]",
    "lg": "shadow-[0_8px_32px_rgba(124,185,168,0.25)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_8px_24px_rgba(124,185,168,0.3)]",
    "focus": "focus:shadow-[0_4px_16px_rgba(124,185,168,0.25)]",
    "colored": {
      "sage": "shadow-[0_4px_16px_rgba(124,185,168,0.25)]",
      "cream": "shadow-[0_4px_16px_rgba(244,228,188,0.3)]",
      "brown": "shadow-[0_4px_16px_rgba(139,115,85,0.2)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-out",
    "active": "active:scale-[0.98]",
    "hoverScale": "hover:scale-[1.02]"
  },
  "typography": {
    "heading": "font-sans font-semibold tracking-normal",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-3xl md:text-5xl lg:text-6xl",
      "h1": "text-2xl md:text-4xl",
      "h2": "text-xl md:text-3xl",
      "h3": "text-lg md:text-xl",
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
      "lg": "gap-6 md:gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f4e4bc]",
      "secondary": "bg-[#7cb9a8]",
      "accent": [
        "bg-[#7cb9a8]",
        "bg-[#e8c07a]",
        "bg-[#d4a574]",
        "bg-[#8fb996]"
      ]
    },
    "text": {
      "primary": "text-[#3a3226]",
      "secondary": "text-[#5a4f42]",
      "muted": "text-[#8a7a6a]"
    },
    "button": {
      "primary": "bg-[#7cb9a8] text-white",
      "secondary": "bg-[#f4e4bc] text-[#3a3226] border border-[#7cb9a8]/40",
      "danger": "bg-[#c75050] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "border-black",
      "border-4",
      "shadow-[2px_2px_0px",
      "shadow-[4px_4px_0px",
      "shadow-[8px_8px_0px",
      "bg-[#ff006e]",
      "bg-[#ff71ce]",
      "bg-[#01cdfe]",
      "bg-[#00ff00]",
      "text-[#ff006e]",
      "text-[#ff71ce]",
      "font-black",
      "bg-black",
      "bg-[#1a1a2e]"
    ],
    "patterns": [
      "^rounded-none$",
      "^shadow-\\[\\d+px_\\d+px_0px",
      "^bg-(?:black|\\[#(?:ff006e|ff71ce|01cdfe|00ff00)\\])",
      "^border-(?:black|4)$"
    ],
    "reasons": {
      "rounded-none": "Ghibli style uses soft rounded shapes (rounded-2xl) for a warm feel",
      "border-black": "Ghibli style uses subtle earth-toned borders, not harsh black",
      "shadow-[4px_4px_0px": "Ghibli style uses soft diffused shadows, not hard-edge",
      "bg-[#ff71ce]": "Ghibli style uses warm earth tones (sage, cream), not neon colors"
    }
  },
  "required": {
    "button": [
      "rounded-2xl",
      "transition-all",
      "duration-300",
      "font-medium"
    ],
    "card": [
      "rounded-3xl",
      "bg-[#faf5eb]"
    ],
    "input": [
      "rounded-xl",
      "border-2",
      "border-[#8B7355]/30",
      "bg-[#faf5eb]",
      "text-[#5a4a3a]",
      "focus:shadow-[0_0_12px_rgba(139,115,85,0.2)]",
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
    "description": "Soft rounded button with warm tones and gentle shadow inspired by Studio Ghibli",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "rounded-2xl",
        "transition-all duration-300"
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
            "classes": "px-4 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5 md:px-6 md:py-3 text-sm md:text-base"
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
          "bg-[#8B7355] text-white",
          "shadow-[0_4px_12px_rgba(139,115,85,0.3)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#B8860B] text-white",
          "shadow-[0_4px_12px_rgba(184,134,11,0.3)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#8B7355]",
          "border-2 border-[#8B7355]"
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
        "hover:shadow-[0_6px_20px_rgba(139,115,85,0.4)]",
        "hover:brightness-110"
      ],
      "active": [
        "active:scale-[0.97]"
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
    "description": "Hand-drawn feel card with extra-rounded corners, soft shadow and warm background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#faf5eb]",
        "rounded-3xl",
        "transition-all duration-300"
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
            "classes": "p-4 md:p-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-7"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-7 md:p-10"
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
        "classes": [
          "shadow-[0_4px_20px_rgba(139,115,85,0.15)]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#f0e6d3]",
          "shadow-[0_4px_20px_rgba(184,134,11,0.15)]"
        ]
      },
      "bordered": {
        "id": "bordered",
        "label": "Bordered",
        "labelZh": "边框",
        "classes": [
          "border-2 border-[#8B7355]/30",
          "shadow-[0_4px_20px_rgba(139,115,85,0.1)]"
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
        "hover:shadow-[0_8px_30px_rgba(139,115,85,0.25)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Rounded input with natural warm colors and soft focus glow",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-xl",
        "border-2 border-[#8B7355]/30",
        "bg-[#faf5eb]",
        "text-[#5a4a3a]",
        "placeholder:text-[#8B7355]/40",
        "focus:outline-none",
        "transition-all duration-300"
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
            "classes": "px-4 py-2.5 md:px-5 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3 md:px-6 md:py-4 text-base md:text-lg"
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
      "filled": {
        "id": "filled",
        "label": "Filled",
        "labelZh": "填充",
        "classes": [
          "bg-[#f0e6d3]"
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
        "focus:border-[#8B7355]",
        "focus:shadow-[0_0_12px_rgba(139,115,85,0.2)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed bg-gray-100"
      ]
    }
  },
  "forestPanel": {
    "id": "forestPanel",
    "name": "Forest Panel",
    "nameZh": "森林面板",
    "description": "Panel with Ghibli forest/nature aesthetic and warm earthy tones",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#faf5eb]",
        "rounded-[40%_60%_55%_45%/50%_45%_55%_50%]",
        "border-2 border-[#8B7355]/15",
        "bg-[repeating-linear-gradient(0deg,transparent,transparent_20px,rgba(139,115,85,0.03)_20px,rgba(139,115,85,0.03)_21px)]",
        "transition-all duration-300"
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
            "classes": "p-4 md:p-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-7"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-7 md:p-10"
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
        "classes": [
          "bg-[linear-gradient(180deg,#c8e6c9_0%,#e8f5e9_35%,#faf5eb_100%)]",
          "shadow-[0_8px_32px_rgba(139,115,85,0.12),inset_0_-20px_40px_rgba(139,115,85,0.04)]"
        ]
      },
      "enchanted": {
        "id": "enchanted",
        "label": "Enchanted",
        "labelZh": "魔法",
        "classes": [
          "bg-[linear-gradient(180deg,#b2dfdb_0%,#e0f2f1_40%,#f1f8e9_100%)]",
          "border-[#4caf50]/20",
          "shadow-[0_8px_32px_rgba(76,175,80,0.15),inset_0_0_60px_rgba(76,175,80,0.05)]"
        ]
      },
      "autumn": {
        "id": "autumn",
        "label": "Autumn",
        "labelZh": "秋日",
        "classes": [
          "bg-[linear-gradient(180deg,#ffe0b2_0%,#fff3e0_40%,#faf5eb_100%)]",
          "border-[#B8860B]/20",
          "shadow-[0_8px_32px_rgba(184,134,11,0.12),inset_0_-20px_40px_rgba(184,134,11,0.04)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Forest Panel",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Panel content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_8px_30px_rgba(139,115,85,0.2)]"
      ]
    }
  },
  "sootSpriteBadge": {
    "id": "sootSpriteBadge",
    "name": "Soot Sprite Badge",
    "nameZh": "煤球徽章",
    "description": "Cute round badge inspired by Ghibli soot sprites",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "rounded-[45%_55%_50%_50%/55%_45%_50%_50%]",
        "border-2 border-dashed border-current/20",
        "shadow-[inset_-3px_-3px_0_rgba(0,0,0,0.1),2px_2px_0_rgba(139,115,85,0.15)]",
        "outline outline-2 outline-offset-2 outline-current/10",
        "transition-all duration-300"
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
            "classes": "w-8 h-8 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-10 h-10 md:w-12 md:h-12 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-12 h-12 md:w-16 md:h-16 text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#3a3a3a] text-white",
          "shadow-[0_2px_8px_rgba(0,0,0,0.2)]"
        ]
      },
      "dusty": {
        "id": "dusty",
        "label": "Dusty",
        "labelZh": "灰尘",
        "classes": [
          "bg-[#8B7355] text-[#faf5eb]",
          "shadow-[0_2px_8px_rgba(139,115,85,0.3)]"
        ]
      },
      "sparkle": {
        "id": "sparkle",
        "label": "Sparkle",
        "labelZh": "闪亮",
        "classes": [
          "bg-[#B8860B] text-white",
          "shadow-[0_2px_12px_rgba(184,134,11,0.4)]"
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
      }
    ],
    "states": {
      "hover": [
        "hover:scale-110",
        "hover:shadow-[0_4px_16px_rgba(139,115,85,0.3)]"
      ]
    }
  },
  "windAlert": {
    "id": "windAlert",
    "name": "Wind Alert",
    "nameZh": "风之提示",
    "description": "Alert with gentle wind/breeze aesthetic inspired by Ghibli",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-[4px_20px_4px_20px]",
        "border-l-[3px] border-dashed border-[#8B7355]/25",
        "p-4 md:p-5",
        "transition-all duration-300"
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
      "info": {
        "id": "info",
        "label": "Info",
        "labelZh": "信息",
        "classes": [
          "bg-[linear-gradient(90deg,#e0f2f1_0%,rgba(224,242,241,0.3)_100%)]",
          "border-[#4caf50]/40",
          "text-[#2e7d32]"
        ]
      },
      "gentle": {
        "id": "gentle",
        "label": "Gentle",
        "labelZh": "温和",
        "classes": [
          "bg-[linear-gradient(90deg,#faf5eb_0%,rgba(250,245,235,0.3)_100%)]",
          "border-[#8B7355]/30",
          "text-[#5a4a3a]"
        ]
      },
      "storm": {
        "id": "storm",
        "label": "Storm",
        "labelZh": "暴风",
        "classes": [
          "bg-[linear-gradient(90deg,#eceff1_0%,rgba(236,239,241,0.3)_100%)]",
          "border-[#607d8b]/40",
          "text-[#37474f]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Notice",
        "type": "text"
      },
      {
        "id": "message",
        "label": "Message",
        "labelZh": "消息",
        "required": true,
        "default": "A gentle breeze carries this message.",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_4px_16px_rgba(139,115,85,0.15)]"
      ]
    }
  }
}
```

## 示例提示词

### 治愈系个人博客

温暖治愈的个人博客

```
用 Ghibli Style 创建一个治愈系个人博客，要求：
1. 背景：天空到大地的柔和渐变
2. 装饰：云朵、自然元素
3. 配色：鼠尾草绿、奶油色、天空蓝
4. 圆润的卡片和按钮
5. 整体传递温暖治愈的感觉
```

### SaaS 着陆页

生成 吉卜力风格风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Ghibli Style style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 吉卜力风格风格的作品集页面

```
Create a portfolio showcase page using Ghibli Style style with project grid, about section, contact form, and consistent visual language.
```

