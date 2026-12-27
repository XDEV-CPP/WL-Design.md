# 孟菲斯风格 (Memphis)

**Slug**: `memphis`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 孟菲斯, 几何, 撞色, 80年代, 波普, 图案, 大胆, retro, vintage, nostalgic

---

## 简介

80年代意大利设计运动，大胆的几何图形、鲜艳的撞色、不规则形状和有趣的图案，打破传统设计规则。

## 设计理念

Memphis（孟菲斯）是1980年代由意大利设计师 Ettore Sottsass 创立的设计运动，以打破传统、拥抱混乱和趣味性著称。

核心理念：
- 反叛传统：打破功能主义的严肃设计
- 大胆撞色：鲜艳、对比强烈的色彩组合
- 几何图形：圆形、三角形、波浪线的自由组合
- 趣味性：设计应该有趣、令人愉悦

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#ff6b6b`
- **次色 (Secondary)**: `#feca57`
- **强调色 (Accent)**:
  - Accent 1: `#48dbfb`
  - Accent 2: `#ff9ff3`
  - Accent 3: `#1dd1a1`
  - Accent 4: `#5f27cd`

## ✅ 应该做的 (Do's)

- 使用鲜艳的撞色组合
- 添加几何图形装饰（圆、三角、波浪）
- 使用粗边框 border-4
- 不规则的布局和形状
- 添加点状、条纹、波浪图案
- 使用粗体无衬线字体
- 卡片使用 group 类，内部几何装饰在 hover 时各自向不同方向位移或旋转（Playful Chaos，游乐场活泼感）
- 标题和文字在 group-hover 时可瞬间切换高饱和撞色（Pop Swap，波普色彩反转），使用 transition-colors duration-150
- 所有动画使用 duration-150 ease-out，保持波普玩具的干脆感
- 按钮 hover 时换色并增大阴影：hover:bg-pink-400 hover:shadow-[8px_8px_0px_#000]（撞色波普强化）

## ❌ 不应该做的 (Don'ts)

- 禁止使用单调的配色
- 禁止过于对称规整的布局
- 禁止使用细边框
- 禁止省略几何装饰元素
- 禁止几何装饰在 hover 时保持静止（失去孟菲斯游乐场的灵魂）
- 禁止按钮 hover 使用位移减小阴影（应是增大阴影 + 换色，而非向阴影方向移动）

## AI 开发规则

```
你是一个 Memphis 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用单调的配色
- 禁止过于对称规整的布局
- 禁止使用细边框
- 禁止省略几何装饰元素
- 禁止几何装饰在 hover 时保持静止（失去孟菲斯游乐场的灵魂）
- 禁止按钮 hover 使用位移减小阴影（应是增大阴影 + 换色，而非向阴影方向移动）

## 必须遵守

- 使用鲜艳的撞色组合
- 添加几何图形装饰（圆、三角、波浪）
- 使用粗边框 border-4
- 不规则的布局和形状
- 添加点状、条纹、波浪图案
- 使用粗体无衬线字体
- 卡片使用 group 类，内部几何装饰在 hover 时各自向不同方向位移或旋转（Playful Chaos，游乐场活泼感）
- 标题和文字在 group-hover 时可瞬间切换高饱和撞色（Pop Swap，波普色彩反转），使用 transition-colors duration-150
- 所有动画使用 duration-150 ease-out，保持波普玩具的干脆感
- 按钮 hover 时换色并增大阴影：hover:bg-pink-400 hover:shadow-[8px_8px_0px_#000]（撞色波普强化）

## 配色

主色调：
- 红色: #ff6b6b, bg-red-500
- 黄色: #feca57, bg-yellow-400
- 青色: #48dbfb, bg-cyan-400
- 粉色: #ff9ff3, bg-pink-300
- 绿色: #1dd1a1, bg-green-400

## 装饰元素

- 圆形 rounded-full
- 三角形（用 border 实现）
- 方形 rotate-45
- 波浪线、点状、条纹图案

## Animation & Interaction Rules

- Playful Chaos: 卡片内装饰几何使用 group 类各自向不同方向独立运动（circle: group-hover:translate-x-4 group-hover:-translate-y-2；triangle: group-hover:-translate-x-2 group-hover:rotate-12），禁止统一方向。
- Toy Button Physics: 按钮 active 状态 active:translate-x-[6px] active:translate-y-[6px] active:shadow-none，模拟玩具按键完全贴地。
- Pop Swap: hover 时即刻切换高饱和撞色（hover:bg-pink-400），transition-colors duration-150，禁止使用渐变过渡。
- Snappy Motion: 所有动画 duration-150 ease-out，保持波普玩具的干脆感。
```

## 全局 CSS

```css
/* Memphis 全局样式 */

:root {
  --memphis-red: #ff6b6b;
  --memphis-yellow: #feca57;
  --memphis-cyan: #48dbfb;
  --memphis-pink: #ff9ff3;
  --memphis-green: #1dd1a1;
  --memphis-purple: #5f27cd;
}

/* 孟菲斯阴影 */
.memphis-shadow {
  box-shadow: 6px 6px 0px #000;
}

/* 波浪线背景 */
.memphis-waves {
  background-image: url("data:image/svg+xml,%3Csvg width='100' height='20' viewBox='0 0 100 20' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 10 Q25 0 50 10 T100 10' stroke='%23000' stroke-width='2' fill='none'/%3E%3C/svg%3E");
  background-repeat: repeat-x;
}

/* 点状图案 */
.memphis-dots {
  background-image: radial-gradient(#000 2px, transparent 2px);
  background-size: 20px 20px;
}

/* 条纹图案 */
.memphis-stripes {
  background-image: repeating-linear-gradient(
    45deg,
    transparent,
    transparent 10px,
    #000 10px,
    #000 12px
  );
}
@keyframes memphis-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes memphis-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.memphis-card {
  position: relative;
  overflow: hidden;
}

.memphis-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(255, 107, 107, 0.05), transparent);
  pointer-events: none;
}

.memphis-card:hover::before {
  opacity: 1;
}

.memphis-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(255, 107, 107, 0.08);
}

.memphis-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.memphis-animate-in {
  animation: memphis-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

孟菲斯风格按钮，波普换色 + 玩具按键触感

```jsx
<button className="
  group relative px-8 py-4
  bg-yellow-400
  border-4 border-black
  text-black font-black uppercase
  shadow-[6px_6px_0px_#000]
  hover:bg-pink-400
  hover:shadow-[8px_8px_0px_#000]
  hover:-translate-y-1 hover:-rotate-2
  active:translate-x-[6px] active:translate-y-[6px]
  active:shadow-none
  transition-all duration-150 ease-out
">
  <span className="absolute -top-3 -right-3 w-6 h-6 bg-red-500 rounded-full border-2 border-black group-hover:scale-125 transition-transform duration-150" />
  <span className="absolute -bottom-2 -left-2 w-4 h-4 bg-cyan-400 border-2 border-black group-hover:-translate-x-2 group-hover:rotate-45 transition-all duration-150" />
  Click Me!
</button>
```

### 卡片

孟菲斯风格卡片，Playful Chaos 几何各自独立运动 + Pop Swap 撞色反转

```jsx
<div className="
  group relative p-8
  bg-pink-300
  border-4 border-black
  shadow-[8px_8px_0px_#000]
  hover:shadow-[12px_12px_0px_#000]
  hover:-translate-y-2 hover:-rotate-1
  transition-all duration-200 ease-out
  cursor-pointer
">
  {/* Decorative shapes — each moves in a different direction (Playful Chaos) */}
  <div className="absolute -top-4 -left-4 w-10 h-10 bg-yellow-400 rounded-full border-2 border-black group-hover:translate-x-4 group-hover:-translate-y-2 transition-transform duration-200 ease-out" />
  <div className="absolute -bottom-3 -right-3 w-0 h-0 border-l-[20px] border-l-transparent border-b-[30px] border-b-cyan-400 border-r-[20px] border-r-transparent group-hover:-translate-x-2 group-hover:translate-y-2 group-hover:rotate-12 transition-all duration-200 ease-out" />

  <h3 className="text-2xl font-black text-black mb-3 group-hover:text-white transition-colors duration-150">
    MEMPHIS
  </h3>
  <p className="text-black/80 font-medium group-hover:bg-yellow-400 group-hover:text-black transition-colors duration-150 px-1">
    Bold, colorful, and fun!
  </p>
</div>
```

### 输入框

孟菲斯风格输入框

```jsx
<input
  type="text"
  placeholder="Type here..."
  className="
    w-full px-6 py-4
    bg-white
    border-4 border-black
    text-black font-bold placeholder-gray-400
    shadow-[4px_4px_0px_#48dbfb]
    focus:shadow-[4px_4px_0px_#ff6b6b]
    focus:outline-none
    transition-all
  "
/>
```

### Hero 区块

孟菲斯风格 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-gradient-to-br from-yellow-300 via-pink-300 to-cyan-300
  relative overflow-hidden
  px-6 py-20
">
  {/* Decorative elements */}
  <div className="absolute top-20 left-20 w-20 h-20 bg-red-500 rounded-full border-4 border-black" />
  <div className="absolute bottom-32 right-20 w-16 h-16 bg-blue-500 border-4 border-black rotate-45" />
  <div className="absolute top-40 right-40 w-0 h-0 border-l-[30px] border-l-transparent border-b-[50px] border-b-green-400 border-r-[30px] border-r-transparent" />

  <div className="relative z-10 text-center">
    <h1 className="text-6xl md:text-8xl font-black text-black mb-6" style="text-shadow: 4px 4px 0 #ff6b6b, 8px 8px 0 #48dbfb">
      MEMPHIS
    </h1>
    <p className="text-xl font-bold text-black/80 mb-8">
      Design should be fun!
    </p>
    <button className="
      px-10 py-5
      bg-yellow-400
      border-4 border-black
      text-black font-black text-lg uppercase
      shadow-[8px_8px_0px_#000]
      hover:shadow-[4px_4px_0px_#000]
      hover:translate-x-1 hover:translate-y-1
      transition-all
    ">
      Let's Go!
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-4",
    "color": "border-black",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[3px_3px_0px_0px_rgba(0,0,0,1)] md:shadow-[5px_5px_0px_0px_rgba(0,0,0,1)]",
    "md": "shadow-[5px_5px_0px_0px_rgba(0,0,0,1)] md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]",
    "lg": "shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] md:shadow-[12px_12px_0px_0px_rgba(0,0,0,1)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[2px_2px_0px_0px_rgba(0,0,0,1)]",
    "focus": "focus:shadow-[5px_5px_0px_0px_rgba(0,0,0,1)]",
    "colored": {
      "coral": "shadow-[5px_5px_0px_0px_rgba(255,107,107,1)]",
      "yellow": "shadow-[5px_5px_0px_0px_rgba(254,202,87,1)]",
      "teal": "shadow-[5px_5px_0px_0px_rgba(72,219,251,1)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "active": "active:translate-x-[5px] active:translate-y-[5px]",
    "hoverTranslate": "hover:translate-x-[3px] hover:translate-y-[3px]"
  },
  "typography": {
    "heading": "font-black tracking-tight",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-9xl",
      "h1": "text-4xl md:text-6xl",
      "h2": "text-3xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-24 lg:py-32",
    "container": "px-4 md:px-8 lg:px-16",
    "card": "p-5 md:p-8",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#fef9ef]",
      "secondary": "bg-black",
      "accent": [
        "bg-[#ff6b6b]",
        "bg-[#feca57]",
        "bg-[#48dbfb]",
        "bg-[#ff9ff3]"
      ]
    },
    "text": {
      "primary": "text-black",
      "secondary": "text-white",
      "muted": "text-gray-600"
    },
    "button": {
      "primary": "bg-[#ff6b6b] text-black",
      "secondary": "bg-[#feca57] text-black",
      "danger": "bg-red-600 text-white"
    }
  },
  "forbidden": {
    "classes": [
      "border",
      "border-[0.5px]",
      "border-gray-200",
      "border-gray-300",
      "border-slate-200",
      "bg-gray-50",
      "bg-gray-100",
      "bg-slate-50",
      "text-gray-400",
      "text-gray-500",
      "shadow-sm",
      "shadow",
      "shadow-md",
      "opacity-50",
      "opacity-60"
    ],
    "patterns": [
      "^border-(?:gray|slate)-",
      "^shadow-(?!\\[|none)",
      "^bg-(?:gray|slate)-(?:[1-3])",
      "^text-(?:gray|slate)-(?:[3-5])"
    ],
    "reasons": {
      "border-gray-200": "Memphis uses thick black borders (border-4 border-black), not subtle grays",
      "shadow-md": "Memphis uses hard-edge offset shadows, not blurred shadows",
      "bg-gray-50": "Memphis uses bold vivid colors (coral, yellow, teal), not muted grays",
      "text-gray-400": "Memphis uses high-contrast text, not subtle muted text"
    }
  },
  "required": {
    "button": [
      "border-4",
      "border-black",
      "hover:translate-x-[3px]",
      "hover:translate-y-[3px]",
      "hover:shadow-[3px_3px_0px_#000]",
      "transition-all",
      "duration-150",
      "font-black"
    ],
    "card": [
      "border-4",
      "border-black",
      "shadow-[8px_8px_0px_#000]"
    ],
    "input": [
      "border-4",
      "border-black",
      "focus:shadow-[4px_4px_0px_#ff6b6b]",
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
    "description": "Bold Memphis button with thick border, hard shadow, and bright colors",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-black",
        "uppercase",
        "border-4 border-black",
        "transition-all duration-150"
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
            "classes": "px-4 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-3 md:px-8 md:py-4 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-4 md:px-10 md:py-5 text-base md:text-lg"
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
          "bg-yellow-400 text-black",
          "shadow-[6px_6px_0px_#000]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#ff6b6b] text-white",
          "shadow-[6px_6px_0px_#000]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-white text-black",
          "shadow-[6px_6px_0px_#48dbfb]"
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
        "hover:shadow-[3px_3px_0px_#000]",
        "hover:translate-x-[3px] hover:translate-y-[3px]"
      ],
      "active": [
        "active:shadow-none active:translate-x-[6px] active:translate-y-[6px]"
      ],
      "disabled": [
        "grayscale cursor-not-allowed"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Colorful Memphis card with thick border and hard offset shadow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "border-4 border-black",
        "relative",
        "transition-all duration-200"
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
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-8 md:p-10"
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
          "bg-pink-300",
          "shadow-[8px_8px_0px_#000]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow",
        "labelZh": "黄色",
        "classes": [
          "bg-yellow-300",
          "shadow-[8px_8px_0px_#000]"
        ]
      },
      "cyan": {
        "id": "cyan",
        "label": "Cyan",
        "labelZh": "青色",
        "classes": [
          "bg-[#48dbfb]",
          "shadow-[8px_8px_0px_#000]"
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
        "hover:shadow-[10px_10px_0px_#000]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Memphis-style input with thick border and colored offset shadow",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white",
        "border-4 border-black",
        "text-black",
        "font-bold",
        "placeholder:text-gray-600",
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
            "classes": "px-4 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-3 md:px-6 md:py-4 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-4 md:px-7 md:py-5 text-base md:text-lg"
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
          "shadow-[4px_4px_0px_#48dbfb]"
        ]
      },
      "red": {
        "id": "red",
        "label": "Red Shadow",
        "labelZh": "红色阴影",
        "classes": [
          "shadow-[4px_4px_0px_#ff6b6b]"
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
        "focus:shadow-[4px_4px_0px_#ff6b6b]"
      ],
      "disabled": [
        "grayscale cursor-not-allowed"
      ]
    }
  },
  "squiggleDivider": {
    "id": "squiggleDivider",
    "name": "Squiggle Divider",
    "nameZh": "波浪分隔线",
    "description": "Divider with Memphis-style squiggly line pattern",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "w-full",
        "h-3",
        "bg-[url('data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%2240%22%20height%3D%2212%22%3E%3Cpath%20d%3D%22M0%206c5%200%205-6%2010-6s5%206%2010%206%205-6%2010-6%205%206%2010%206%22%20fill%3D%22none%22%20stroke%3D%22%23000%22%20stroke-width%3D%223%22%2F%3E%3C%2Fsvg%3E')]",
        "bg-repeat-x bg-center",
        "my-4 md:my-6"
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
      "colorful": {
        "id": "colorful",
        "label": "Colorful",
        "labelZh": "彩色",
        "classes": [
          "bg-[url('data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%2240%22%20height%3D%2212%22%3E%3Cpath%20d%3D%22M0%206c5%200%205-6%2010-6s5%206%2010%206%205-6%2010-6%205%206%2010%206%22%20fill%3D%22none%22%20stroke%3D%22%23ff6b6b%22%20stroke-width%3D%223%22%2F%3E%3C%2Fsvg%3E')]",
          "shadow-[0_4px_0px_#48dbfb]"
        ]
      },
      "bold": {
        "id": "bold",
        "label": "Bold",
        "labelZh": "粗体",
        "classes": [
          "h-4",
          "bg-[url('data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%2240%22%20height%3D%2212%22%3E%3Cpath%20d%3D%22M0%206c5%200%205-6%2010-6s5%206%2010%206%205-6%2010-6%205%206%2010%206%22%20fill%3D%22none%22%20stroke%3D%22%23000%22%20stroke-width%3D%225%22%2F%3E%3C%2Fsvg%3E')]",
          "shadow-[0_4px_0px_#ffd700]"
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
  "shapeCard": {
    "id": "shapeCard",
    "name": "Shape Card",
    "nameZh": "几何卡片",
    "description": "Card decorated with random Memphis geometric shapes",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "border-4 border-black",
        "relative",
        "overflow-visible",
        "transition-all duration-200",
        "before:content-[''] before:absolute before:top-[-12px] before:right-[-12px] before:w-10 before:h-10 before:bg-[#48dbfb] before:rounded-full before:border-4 before:border-black before:z-10",
        "after:content-[''] after:absolute after:bottom-[-8px] after:left-4 after:w-0 after:h-0 after:border-l-[16px] after:border-l-transparent after:border-r-[16px] after:border-r-transparent after:border-t-[20px] after:border-t-[#ff6b6b] after:z-10"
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
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-8 md:p-10"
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
          "bg-white",
          "shadow-[8px_8px_0px_#000]"
        ]
      },
      "pastel": {
        "id": "pastel",
        "label": "Pastel",
        "labelZh": "柔和",
        "classes": [
          "bg-pink-100",
          "shadow-[8px_8px_0px_#48dbfb]",
          "before:bg-pink-300",
          "after:border-t-yellow-400"
        ]
      },
      "bold": {
        "id": "bold",
        "label": "Bold",
        "labelZh": "大胆",
        "classes": [
          "bg-yellow-300",
          "shadow-[8px_8px_0px_#ff6b6b]",
          "before:bg-[#ff6b6b]",
          "after:border-t-[#48dbfb]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Shape Card",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Card content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[10px_10px_0px_#000]",
        "hover:-translate-y-1"
      ]
    }
  },
  "patternBadge": {
    "id": "patternBadge",
    "name": "Pattern Badge",
    "nameZh": "图案徽章",
    "description": "Badge with Memphis pattern background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "font-black",
        "uppercase",
        "border-4 border-black",
        "transition-all duration-150"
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
            "classes": "px-3 py-1 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-1.5 text-xs md:text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-2 text-sm md:text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "dots": {
        "id": "dots",
        "label": "Dots",
        "labelZh": "圆点",
        "classes": [
          "bg-[radial-gradient(circle,#000_1.5px,transparent_1.5px)] bg-[size:8px_8px] bg-yellow-400 text-black",
          "shadow-[4px_4px_0px_#000]"
        ]
      },
      "stripes": {
        "id": "stripes",
        "label": "Stripes",
        "labelZh": "条纹",
        "classes": [
          "bg-[repeating-linear-gradient(45deg,#ff6b6b,#ff6b6b_4px,#ff8e8e_4px,#ff8e8e_8px)] text-white",
          "shadow-[4px_4px_0px_#000]"
        ]
      },
      "zigzag": {
        "id": "zigzag",
        "label": "Zigzag",
        "labelZh": "锯齿",
        "classes": [
          "bg-[repeating-linear-gradient(135deg,#48dbfb,#48dbfb_5px,#7ae7ff_5px,#7ae7ff_10px)] text-black",
          "shadow-[4px_4px_0px_#000]"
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
    "states": {
      "hover": [
        "hover:shadow-[2px_2px_0px_#000]",
        "hover:translate-x-[2px] hover:translate-y-[2px]"
      ]
    }
  }
}
```

## 示例提示词

### 创意工作室官网

大胆有趣的创意网站

```
用 Memphis 风格创建一个创意工作室官网，要求：
1. 背景：多彩渐变 + 几何装饰
2. 标题：粗体 + 多层阴影
3. 卡片：粗边框 + 硬阴影
4. 按钮：鲜艳撞色
5. 添加圆形、三角形装饰
```

### SaaS 着陆页

生成 孟菲斯风格风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Memphis style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 孟菲斯风格风格的作品集页面

```
Create a portfolio showcase page using Memphis style with project grid, about section, contact form, and consistent visual language.
```

