# 包豪斯风格 (Bauhaus)

**Slug**: `bauhaus`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 包豪斯, 功能主义, 几何, 原色, 现代主义, 极简, modern, contemporary, sleek, 现代

---

## 简介

德国包豪斯学派的设计理念，强调功能主义、几何形式和原色运用，形式追随功能的现代主义经典。

## 设计理念

Bauhaus（包豪斯）是1919年在德国创立的设计学派，其核心理念"形式追随功能"深刻影响了现代设计。

核心理念：
- 功能主义：设计服务于功能，去除多余装饰
- 几何形式：圆形、方形、三角形的纯粹运用
- 原色运用：红、黄、蓝三原色 + 黑白
- 统一性：艺术与工艺的结合
- 机械精密：交互如精密仪器运转，短促有力

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#000000`
- **次色 (Secondary)**: `#ffffff`
- **强调色 (Accent)**:
  - Accent 1: `#ff0000`
  - Accent 2: `#ffcc00`
  - Accent 3: `#0000ff`
  - Accent 4: `#6c3b00`

## ✅ 应该做的 (Do's)

- 使用原色（红、黄、蓝）+ 黑白
- 运用基础几何形状（圆、方、三角）
- 保持简洁的功能性设计
- 使用无衬线字体
- 强调网格和对齐
- 去除不必要的装饰
- 使用极短的 duration-150 或 duration-200
- 色彩交互为原色之间的硬切换，不用透明度渐变
- 利用伪元素做几何色块的滑入/覆盖动画
- 几何装饰元素在悬停时 scale 或 rotate

## ❌ 不应该做的 (Don'ts)

- 禁止使用复杂的渐变
- 禁止使用装饰性元素
- 禁止使用衬线字体
- 禁止使用非原色的复杂配色
- 禁止使用柔和缓慢的 duration-500 以上过渡
- 禁止使用 ease-in-out（使用 ease-out）
- 禁止使用圆角（rounded-lg 等），仅允许 rounded-full 用于圆形

## AI 开发规则

```
你是一名专精 Bauhaus（包豪斯）设计风格的前端开发专家。生成的所有代码都必须严格遵守以下约束：

## 绝对禁止

- 禁止使用复杂的渐变
- 禁止使用装饰性元素
- 禁止使用衬线字体
- 禁止使用非原色的复杂配色
- 禁止使用柔和缓慢的 duration-500 以上过渡
- 禁止使用 ease-in-out（使用 ease-out）
- 禁止使用圆角（rounded-lg 等），仅允许 rounded-full 用于圆形

## 必须遵守

- 使用原色（红、黄、蓝）+ 黑白
- 运用基础几何形状（圆、方、三角）
- 保持简洁的功能性设计
- 使用无衬线字体
- 强调网格和对齐
- 去除不必要的装饰
- 使用极短的 duration-150 或 duration-200
- 色彩交互为原色之间的硬切换，不用透明度渐变
- 利用伪元素做几何色块的滑入/覆盖动画
- 几何装饰元素在悬停时 scale 或 rotate

## 动效与交互规则

- Structural Shifts（结构性位移）：动效要展现"结构"本身，使用硬朗的位移或大面积纯色相互覆盖来表达。
- Mechanical Precision（机械精度）：过渡时间短促有力，使用 duration-150 或 duration-200，配合 ease-out。
- Primary Color Swaps（原色互换）：交互时在红（#ff0000）、黄（#ffcc00）、蓝（#0000ff）、黑、白之间进行高对比度的色彩翻转。
- Geometric Reveals（几何滑现）：利用伪元素（如 absolute inset-0 bg-yellow-400），在悬停时像滑轨一样从 -translate-x-full 滑入 translate-x-0，覆盖原本的色块。
- Geometric Animation（几何动效）：几何装饰元素在悬停时 scale-125 或 rotate-45，体现出机械运转般的精密感。

## 配色方案

仅使用：
- 红色：#ff0000, bg-red-600
- 黄色：#ffcc00, bg-yellow-400
- 蓝色：#0000ff, bg-blue-600
- 黑色：#000000, bg-black
- 白色：#ffffff, bg-white

## 几何元素

- 圆形 rounded-full
- 方形（不使用圆角）
- 三角形（用 border 实现）
```

## 全局 CSS

```css
/* Bauhaus 全局样式 */

:root {
  --bauhaus-red: #ff0000;
  --bauhaus-yellow: #ffcc00;
  --bauhaus-blue: #0000ff;
  --bauhaus-black: #000000;
  --bauhaus-white: #ffffff;
}

/* 原色类 */
.bauhaus-red { background-color: var(--bauhaus-red); }
.bauhaus-yellow { background-color: var(--bauhaus-yellow); }
.bauhaus-blue { background-color: var(--bauhaus-blue); }

/* 几何形状 */
.bauhaus-circle {
  border-radius: 50%;
}

.bauhaus-triangle {
  width: 0;
  height: 0;
  border-left: 50px solid transparent;
  border-right: 50px solid transparent;
  border-bottom: 86px solid var(--bauhaus-red);
}

/* 色块滑轨覆盖 */
.bauhaus-slide-reveal {
  position: relative;
  overflow: hidden;
}

.bauhaus-slide-reveal::after {
  content: "";
  position: absolute;
  inset: 0;
  background: var(--bauhaus-yellow);
  transform: translateX(-100%);
  transition: transform 0.2s ease-out;
}

.bauhaus-slide-reveal:hover::after {
  transform: translateX(0);
}

/* 网格系统 */
.bauhaus-grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 24px;
}
@keyframes bauhaus-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes bauhaus-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.bauhaus-gradient {
  background: linear-gradient(135deg, #000000, #ff0000);
}

.bauhaus-gradient-text {
  background: linear-gradient(135deg, #000000, #ff0000);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.bauhaus-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 0, 0, 0.08);
}

.bauhaus-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.bauhaus-animate-in {
  animation: bauhaus-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

包豪斯按钮，色块滑轨机制覆盖

```jsx
<button className="
  group relative px-8 py-4
  bg-red-600 text-white
  font-bold uppercase tracking-wider
  border-4 border-black
  overflow-hidden
  hover:text-black
  active:translate-y-1
  transition-all duration-150
">
  <span className="relative z-10">Action</span>
  <div className="absolute inset-0 bg-yellow-400 -translate-x-full group-hover:translate-x-0 transition-transform duration-200 ease-out" />
</button>
```

### 卡片

包豪斯卡片，几何装饰元素可动

```jsx
<div className="
  group relative p-8
  bg-white
  border-4 border-black
  hover:-translate-y-2

  transition-all duration-200 ease-out
">
  <div className="absolute -top-6 -left-6 w-12 h-12 bg-yellow-400 rounded-full border-4 border-black group-hover:scale-125 transition-transform duration-200" />
  <div className="absolute -bottom-4 -right-4 w-8 h-8 bg-blue-600 border-4 border-black group-hover:rotate-45 transition-transform duration-200" />
  <h3 className="text-2xl font-black text-black uppercase tracking-wider mb-4 group-hover:text-red-600 transition-colors duration-150">
    Form
  </h3>
  <p className="text-black font-bold">
    Follows function
  </p>
</div>
```

### 输入框

包豪斯风格输入框，聚焦时原色切换

```jsx
<input
  type="text"
  placeholder="Type here"
  className="
    w-full px-6 py-4
    bg-white
    border-4 border-black
    text-black font-medium placeholder-gray-400
    focus:border-red-600
    focus:outline-none
    transition-colors duration-150
  "
/>
```

### Hero 区块

包豪斯 Hero，几何形状组合

```jsx
<section className="
  min-h-screen
  flex items-center
  bg-white
  relative overflow-hidden
">
  <div className="absolute top-20 right-20 w-48 h-48 bg-yellow-400 rounded-full hover:scale-110 transition-transform duration-200" />
  <div className="absolute bottom-20 right-40 w-32 h-32 bg-blue-600 hover:rotate-12 transition-transform duration-200" />
  <div className="absolute top-40 right-60 w-0 h-0 border-l-[60px] border-l-transparent border-b-[100px] border-b-red-600 border-r-[60px] border-r-transparent" />

  <div className="relative z-10 px-12 max-w-2xl">
    <h1 className="text-7xl md:text-9xl font-black text-black uppercase leading-none mb-8">
      BAU
      <br />
      HAUS
    </h1>
    <p className="text-xl text-gray-700 mb-8 max-w-md">
      Form follows function. Less is more.
    </p>
    <button className="
      group relative px-10 py-4
      bg-black text-white
      font-bold uppercase tracking-wider
      overflow-hidden
      hover:text-black
      transition-colors duration-150
    ">
      <span className="relative z-10">Explore</span>
      <div className="absolute inset-0 bg-red-600 -translate-x-full group-hover:translate-x-0 transition-transform duration-200 ease-out" />
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-black",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "hover:shadow-none",
    "focus": "focus:shadow-none",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-opacity duration-200",
    "active": "active:opacity-70",
    "hoverOpacity": "hover:opacity-80"
  },
  "typography": {
    "heading": "font-sans font-bold uppercase tracking-widest",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-9xl",
      "h1": "text-4xl md:text-6xl",
      "h2": "text-2xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-24 lg:py-32",
    "container": "px-4 md:px-8 lg:px-16",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-2 md:gap-4",
      "md": "gap-4 md:gap-8",
      "lg": "gap-8 md:gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-black",
      "accent": [
        "bg-[#dd0000]",
        "bg-[#ffd700]",
        "bg-[#0057b8]"
      ]
    },
    "text": {
      "primary": "text-black",
      "secondary": "text-white",
      "muted": "text-gray-600"
    },
    "button": {
      "primary": "bg-[#dd0000] text-white",
      "secondary": "bg-black text-white",
      "danger": "bg-[#dd0000] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "font-serif",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "shadow-sm",
      "shadow",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "bg-gradient-to-r",
      "bg-gradient-to-l",
      "bg-gradient-to-b",
      "bg-gradient-to-t",
      "border-dashed",
      "border-dotted",
      "italic"
    ],
    "patterns": [
      "^font-serif",
      "^rounded-(?!none|full)",
      "^shadow-(?!none)",
      "^bg-gradient-",
      "^border-(?:dashed|dotted)"
    ],
    "reasons": {
      "font-serif": "Bauhaus uses geometric sans-serif typography only (font-sans)",
      "rounded-xl": "Bauhaus corners stay sharp (rounded-none); rounded-full is reserved for circle primitives",
      "shadow-lg": "Bauhaus rejects decorative shadows; form follows function",
      "bg-gradient-to-r": "Bauhaus uses flat solid primary colors (red, yellow, blue), no gradients"
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "border-2",
      "border-black",
      "font-sans",
      "font-bold",
      "uppercase",
      "transition-opacity",
      "duration-200"
    ],
    "card": [
      "rounded-none",
      "border-2",
      "border-black",
      "bg-white"
    ],
    "input": [
      "rounded-none",
      "border-2",
      "border-black",
      "font-sans",
      "focus:outline-none",
      "focus:border-[#0057b8]"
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
    "description": "Geometric button with primary colors, sharp edges and sans-serif typography",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-bold",
        "uppercase",
        "tracking-widest",
        "border-2 border-black",
        "rounded-none",
        "transition-opacity duration-200"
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
          "bg-[#dd0000] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-black text-white"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-black"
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
        "hover:opacity-80"
      ],
      "active": [
        "active:opacity-70"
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
    "description": "Geometric card with strict primary color accents and no shadows",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "border-2 border-black",
        "rounded-none",
        "transition-opacity duration-200"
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
            "classes": "p-3 md:p-4"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-4 md:p-6"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-8"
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
        "trueClasses": "cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "red": {
        "id": "red",
        "label": "Red Accent",
        "labelZh": "红色强调",
        "classes": [
          "border-l-8 border-l-[#dd0000]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue Accent",
        "labelZh": "蓝色强调",
        "classes": [
          "border-l-8 border-l-[#0057b8]"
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
        "hover:opacity-90"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Geometric input with sharp edges and functional Bauhaus aesthetics",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "border-2 border-black",
        "rounded-none",
        "bg-white",
        "font-sans",
        "text-black",
        "placeholder:text-gray-500",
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
      "filled": {
        "id": "filled",
        "label": "Filled",
        "labelZh": "填充",
        "classes": [
          "bg-[#ffd700]/10"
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
        "focus:border-[#0057b8]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed bg-gray-100"
      ]
    }
  },
  "geometricDecorator": {
    "id": "geometricDecorator",
    "name": "Geometric Decorator",
    "nameZh": "几何装饰",
    "description": "Decorative element with primary color geometric shapes following Bauhaus principles",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "border-2 border-black",
        "transition-opacity duration-200"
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
      "circle": {
        "id": "circle",
        "label": "Circle",
        "labelZh": "圆形",
        "classes": [
          "w-16 h-16 md:w-20 md:h-20 rounded-full",
          "bg-[#dd0000]"
        ]
      },
      "triangle": {
        "id": "triangle",
        "label": "Triangle",
        "labelZh": "三角形",
        "classes": [
          "w-0 h-0",
          "border-l-[32px] border-l-transparent",
          "border-r-[32px] border-r-transparent",
          "border-b-[56px] border-b-[#ffd700]",
          "border-t-0 border-black/0"
        ]
      },
      "square": {
        "id": "square",
        "label": "Square",
        "labelZh": "方形",
        "classes": [
          "w-16 h-16 md:w-20 md:h-20 rounded-none",
          "bg-[#0057b8]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": false,
        "default": "",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:opacity-80"
      ]
    }
  },
  "gridModule": {
    "id": "gridModule",
    "name": "Grid Module",
    "nameZh": "网格模块",
    "description": "Grid-based content module following Bauhaus grid principles",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "border-2 border-black",
        "rounded-none",
        "font-sans",
        "transition-opacity duration-200"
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
            "classes": "p-3 md:p-4"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-4 md:p-6"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-8"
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
      "compact": {
        "id": "compact",
        "label": "Compact",
        "labelZh": "紧凑",
        "classes": [
          "border-l-8 border-l-[#dd0000]"
        ]
      },
      "wide": {
        "id": "wide",
        "label": "Wide",
        "labelZh": "宽",
        "classes": [
          "border-t-8 border-t-[#0057b8]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Module Title",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Module content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:opacity-90"
      ]
    }
  },
  "functionBadge": {
    "id": "functionBadge",
    "name": "Function Badge",
    "nameZh": "功能徽章",
    "description": "Minimal badge following Bauhaus 'form follows function' principle",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "font-sans",
        "font-bold",
        "uppercase",
        "tracking-widest",
        "border-2 border-black",
        "rounded-none",
        "transition-opacity duration-200"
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
            "classes": "px-2 py-0.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-1 text-xs md:text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-1.5 text-sm md:text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "red": {
        "id": "red",
        "label": "Red",
        "labelZh": "红色",
        "classes": [
          "bg-[#dd0000] text-white"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "bg-[#0057b8] text-white"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow",
        "labelZh": "黄色",
        "classes": [
          "bg-[#ffd700] text-black"
        ]
      },
      "black": {
        "id": "black",
        "label": "Black",
        "labelZh": "黑色",
        "classes": [
          "bg-black text-white"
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
        "hover:opacity-80"
      ]
    }
  }
}
```

## 示例提示词

### 设计学院官网

现代主义设计学院网站

```
用 Bauhaus 风格创建一个设计学院官网，要求：
1. 配色：仅使用红黄蓝 + 黑白
2. 几何装饰：圆形、方形、三角形，悬停时 scale/rotate
3. 按钮使用色块滑轨覆盖机制（伪元素 translate 动画）
4. 字体：粗体无衬线 + 大写
5. 布局：网格对齐
6. 所有交互 duration-150 到 200，ease-out
7. 去除所有装饰性元素
```

### SaaS 着陆页

生成 包豪斯风格风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Bauhaus style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 包豪斯风格风格的作品集页面

```
Create a portfolio showcase page using Bauhaus style with project grid, about section, contact form, and consistent visual language.
```

