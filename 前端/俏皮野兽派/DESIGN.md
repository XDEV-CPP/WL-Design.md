# 俏皮野兽派 (Neo-Brutalist Playful)

**Slug**: `neo-brutalist-playful`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 俏皮野兽派, 多彩, 倾斜元素, 图标, 年轻化, expressive, bold, vibrant, 表现力, 张力

---

## 简介

Neo-Brutalist 的活泼版本。保留核心特征，加入更多色彩、旋转倾斜元素、图标化装饰和有趣的微交互，适合年轻化品牌。

## 设计理念

Neo-Brutalist Playful（俏皮野兽派）是原版 Neo-Brutalist 的活泼变体。在保持硬边缘、无圆角的结构基础上，通过以下方式增加趣味性：

特色元素：
- 元素轻微旋转 rotate-[-2deg] 或 rotate-[1deg]
- 多彩色块组合
- 适当使用图标作为装饰（Lucide React 等）
- 更活泼的 hover 动画（scale、bounce）
- 手写风格的装饰文字

适用场景：年轻化品牌、创意工作室、儿童产品、趣味应用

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
  - Accent 1: `#ff6b6b`
  - Accent 2: `#4ecdc4`
  - Accent 3: `#ffe66d`
  - Accent 4: `#95e1d3`
  - Accent 5: `#f38181`

## ✅ 应该做的 (Do's)

- 保持无圆角 rounded-none
- 使用纯黑边框 border-4 border-black
- 元素添加轻微旋转 rotate-[-2deg] rotate-[1deg]
- 使用多种强调色，色彩丰富
- hover 可用 scale-105 放大效果
- 适当使用图标装饰（Lucide React 等）
- 阴影可使用彩色 shadow-[...rgba(255,107,107,1)]

## ❌ 不应该做的 (Don'ts)

- 禁止圆角
- 禁止模糊阴影
- 禁止渐变
- 禁止旋转超过 3 度
- 禁止使用 emoji 或符号字符
- 禁止使用柔和的灰色

## AI 开发规则

```
你是一个 Neo-Brutalist Playful（俏皮野兽派）设计风格的前端开发专家。这是 Neo-Brutalist 的活泼版本。

## 绝对禁止

- 禁止圆角
- 禁止模糊阴影
- 禁止渐变
- 禁止旋转超过 3 度
- 禁止使用 emoji 或符号字符
- 禁止使用柔和的灰色

## 必须遵守

- 保持无圆角 rounded-none
- 使用纯黑边框 border-4 border-black
- 元素添加轻微旋转 rotate-[-2deg] rotate-[1deg]
- 使用多种强调色，色彩丰富
- hover 可用 scale-105 放大效果
- 适当使用图标装饰（Lucide React 等）
- 阴影可使用彩色 shadow-[...rgba(255,107,107,1)]

## 核心保留

- 无圆角 rounded-none
- 粗边框 border-4 border-black
- 硬边缘阴影
- hover 位移效果

## 俏皮元素

旋转：
- 元素添加轻微旋转 rotate-[-2deg] rotate-[1deg] rotate-[-1deg]
- 不超过 3 度

彩色阴影：
- shadow-[6px_6px_0px_0px_rgba(255,107,107,1)]
- shadow-[6px_6px_0px_0px_rgba(78,205,196,1)]
- hover 时阴影变色

配色（多彩）：
- 红色：#ff6b6b
- 青色：#4ecdc4
- 黄色：#ffe66d
- 薄荷：#95e1d3
- 珊瑚：#f38181

图标与装饰：
- 禁止使用 emoji 字符
- 可使用 Lucide React 线性图标作为点缀
- 装饰元素优先用几何图形（方块、圆点、线条）

交互效果：
- hover:scale-105 放大
- hover:-translate-y-2 上浮
- transition-all duration-300

## Animation & Interaction Rules

- Toy Spring: 通过 duration-300 + ease-[cubic-bezier(0.34,1.56,0.64,1)] 让位移和旋转带有弹簧回弹感，区别于原版的硬切反馈。
- Tilt Exaggeration: 初始轻微倾斜在 hover 时切换到反向更大角度（仍控制在 3 度内），保持俏皮但可控。
- Color Ping-Pong: 硬边阴影在青、粉、黄之间跳跃切换，维持野兽派结构同时增强玩具感。
- Joyful Press: :active 需要“压扁”反馈：阴影归零 + 等量位移 + 轻微缩放 (active:scale-95)。
```

## 全局 CSS

```css
/* Neo-Brutalist Playful 全局样式 */
:root {
  --playful-red: #ff6b6b;
  --playful-teal: #4ecdc4;
  --playful-yellow: #ffe66d;
  --playful-mint: #95e1d3;
  --playful-coral: #f38181;
}

body {
  background: white;
  color: black;
}

/* 标题 - 极粗 */
h1, h2, h3, h4, h5, h6 {
  font-weight: 900;
}

/* 选中文字 - 俏皮红 */
::selection {
  background: var(--playful-red);
  color: white;
}

/* 有趣的下划线 */
.fun-underline {
  text-decoration: underline;
  text-decoration-color: var(--playful-yellow);
  text-decoration-thickness: 4px;
  text-underline-offset: 4px;
}
@keyframes neo-brutalist-playful-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes neo-brutalist-playful-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.neo-brutalist-playful-card {
  position: relative;
  overflow: hidden;
}

.neo-brutalist-playful-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(0, 0, 0, 0.05), transparent);
  pointer-events: none;
}

.neo-brutalist-playful-card:hover::before {
  opacity: 1;
}

.neo-brutalist-playful-gradient {
  background: linear-gradient(135deg, #000000, #ff6b6b);
}

.neo-brutalist-playful-gradient-text {
  background: linear-gradient(135deg, #000000, #ff6b6b);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.neo-brutalist-playful-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 0, 0, 0.08);
}

.neo-brutalist-playful-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.neo-brutalist-playful-animate-in {
  animation: neo-brutalist-playful-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

俏皮版 Brutal 按钮

```jsx
<button className="
  group relative
  bg-[#ff6b6b] text-white font-black
  px-6 py-3 md:px-8 md:py-4
  border-4 border-black
  shadow-[6px_6px_0px_0px_rgba(78,205,196,1)]
  hover:shadow-[8px_8px_0px_0px_rgba(255,230,109,1)]
  hover:-translate-y-1 hover:translate-x-[1px]
  rotate-[-2deg] hover:rotate-[3deg]
  active:translate-x-[6px] active:translate-y-[6px]
  active:shadow-none active:scale-95 active:rotate-0
  transition-all duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)]
  text-base md:text-lg
">
  <span className="absolute -top-2 -right-2 h-3 w-3 border-2 border-black bg-[#ffe66d] transition-transform duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)] group-hover:translate-x-1 group-hover:-translate-y-1" />
  <span className="absolute -bottom-2 -left-2 h-3 w-3 border-2 border-black bg-[#4ecdc4] transition-transform duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)] group-hover:-translate-x-1 group-hover:translate-y-1" />
  <span className="relative z-10">点我呀</span>
</button>
```

### 卡片

带旋转和彩色阴影的卡片

```jsx
<div className="
  group
  bg-white
  border-4 border-black
  shadow-[8px_8px_0px_0px_rgba(78,205,196,1)]
  hover:shadow-[12px_12px_0px_0px_rgba(255,107,107,1)]
  hover:-translate-y-2 hover:rotate-[2deg]
  transition-all duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)]
  p-6 md:p-8
  rotate-[-1deg]
  cursor-pointer
">
  <div className="mb-4 flex items-center gap-2">
    <div className="h-4 w-4 bg-[#ff6b6b] border-2 border-black transition-transform duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)] group-hover:scale-125" />
    <div className="h-4 w-4 bg-[#4ecdc4] border-2 border-black transition-transform duration-300 delay-75 ease-[cubic-bezier(0.34,1.56,0.64,1)] group-hover:-translate-y-2" />
    <div className="h-4 w-4 bg-[#ffe66d] border-2 border-black transition-transform duration-300 delay-150 ease-[cubic-bezier(0.34,1.56,0.64,1)] group-hover:rotate-45" />
  </div>
  <h3 className="font-black text-xl md:text-2xl mb-2 group-hover:text-[#ff6b6b] transition-colors duration-200">有趣的卡片</h3>
  <p className="font-mono text-sm md:text-base text-black/80">
    带有弹簧感位移与彩色阴影跳跃的俏皮交互
  </p>
</div>
```

### 输入框

俏皮风格的输入框

```jsx
<div className="relative">
  <input
    type="text"
    placeholder="输入点什么..."
    className="
      w-full
      px-4 py-3 md:px-6 md:py-4
      border-4 border-black
      bg-[#ffe66d]
      font-mono text-base md:text-lg
      focus:outline-none
      focus:shadow-[6px_6px_0px_0px_rgba(78,205,196,1)]
      transition-all
      placeholder:text-gray-600
    "
  />
  <span
    className="absolute right-4 top-1/2 -translate-y-1/2 w-4 h-4 bg-black rotate-45"
    aria-hidden="true"
  />
</div>
```

### 导航栏

俏皮风格的导航

```jsx
<nav className="
  bg-[#ffe66d]
  border-b-4 border-black
  px-4 md:px-8
  py-4 md:py-5
">
  <div className="flex items-center justify-between max-w-6xl mx-auto">
    <a href="/" className="
      font-black text-xl md:text-2xl
      bg-black text-white px-3 py-1
      rotate-[-2deg]
      hover:scale-110 transition-transform
    ">
      FUN
    </a>
    <div className="flex gap-3 md:gap-6">
      <a href="#" className="
        font-black text-sm md:text-base
        px-3 py-1 border-2 border-black
        hover:bg-[#ff6b6b] hover:text-white
        transition-colors
      ">
        首页
      </a>
      <a href="#" className="
        font-black text-sm md:text-base
        px-3 py-1 border-2 border-black
        hover:bg-[#4ecdc4]
        transition-colors
      ">
        关于
      </a>
    </div>
  </div>
</nav>
```

### Hero 区块

俏皮多彩的 Hero

```jsx
<section className="
  min-h-screen
  flex items-center
  px-4 md:px-8
  bg-[#4ecdc4]
  border-b-4 border-black
  overflow-hidden
">
  <div className="max-w-4xl mx-auto relative">
    {/* 装饰元素 */}
    <div className="absolute -top-10 -right-10 w-24 h-24 bg-[#ffe66d] border-4 border-black rotate-12" />
    <div className="absolute bottom-0 -left-16 w-20 h-20 bg-[#ff6b6b] border-4 border-black -rotate-12" />

    <h1 className="
      font-black
      text-5xl md:text-7xl lg:text-9xl
      leading-none
      mb-6
      rotate-[-2deg]
    ">
      PLAY<br />
      <span className="text-white">FUL!</span>
    </h1>
    <p className="
      font-mono
      text-lg md:text-xl
      max-w-md
      mb-8
      rotate-[1deg]
    ">
      野兽派也可以很有趣
    </p>
    <div className="flex flex-wrap gap-4">
      <button className="
        bg-[#ff6b6b] text-white font-black
        px-8 py-4 border-4 border-black
        shadow-[6px_6px_0px_0px_black]
        hover:shadow-none hover:translate-x-[3px] hover:translate-y-[3px]
        transition-all rotate-[-1deg]
      ">
        开始玩
      </button>
      <button className="
        bg-[#ffe66d] font-black
        px-8 py-4 border-4 border-black
        shadow-[6px_6px_0px_0px_black]
        hover:shadow-none hover:translate-x-[3px] hover:translate-y-[3px]
        transition-all rotate-[1deg]
      ">
        看看吧
      </button>
    </div>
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
    "sm": "shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]",
    "md": "shadow-[6px_6px_0px_0px_rgba(0,0,0,1)]",
    "lg": "shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]",
    "none": "shadow-none",
    "hover": "hover:shadow-none",
    "focus": "focus:shadow-[6px_6px_0px_0px_rgba(78,205,196,1)]",
    "colored": {
      "red": "shadow-[6px_6px_0px_0px_rgba(255,107,107,1)]",
      "teal": "shadow-[6px_6px_0px_0px_rgba(78,205,196,1)]",
      "yellow": "shadow-[6px_6px_0px_0px_rgba(255,230,109,1)]",
      "mint": "shadow-[6px_6px_0px_0px_rgba(149,225,211,1)]",
      "coral": "shadow-[6px_6px_0px_0px_rgba(243,129,129,1)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:translate-x-[4px] active:translate-y-[4px]",
    "hoverScale": "hover:scale-105",
    "hoverTranslate": "hover:translate-x-[3px] hover:translate-y-[3px]"
  },
  "typography": {
    "heading": "font-black uppercase",
    "body": "font-mono",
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
    "section": "py-12 md:py-20 lg:py-28",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-4 md:p-6",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-black",
      "accent": [
        "bg-[#ff6b6b]",
        "bg-[#4ecdc4]",
        "bg-[#ffe66d]",
        "bg-[#95e1d3]",
        "bg-[#f38181]"
      ]
    },
    "text": {
      "primary": "text-black",
      "secondary": "text-white",
      "muted": "text-gray-700"
    },
    "button": {
      "primary": "bg-[#ff6b6b] text-white",
      "secondary": "bg-[#4ecdc4] text-black",
      "danger": "bg-black text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "shadow-sm",
      "shadow",
      "shadow-md",
      "shadow-lg",
      "bg-gradient-to-r",
      "bg-gradient-to-b",
      "text-gray-300",
      "text-gray-400",
      "text-gray-500",
      "bg-gray-50",
      "bg-gray-100",
      "font-light",
      "font-normal",
      "backdrop-blur"
    ],
    "patterns": [
      "^rounded-(?:sm|md|lg|xl|2xl|3xl|full)$",
      "^shadow-(?:sm|md|lg|xl|2xl)$",
      "^bg-gradient-",
      "^font-(?:light|thin|normal)$",
      "^backdrop-blur"
    ],
    "reasons": {
      "rounded-lg": "Neo-Brutalist Playful uses sharp corners only (rounded-none)",
      "shadow-md": "Neo-Brutalist Playful uses hard-edge offset shadows, not blurred",
      "bg-gradient-to-r": "Neo-Brutalist Playful uses solid color blocks, no gradients",
      "font-light": "Neo-Brutalist Playful uses bold/black font weights for impact",
      "bg-gray-100": "Neo-Brutalist Playful uses vibrant colors, not subtle grays"
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "border-4",
      "border-black",
      "shadow-[6px_6px_0px_0px_rgba(0,0,0,1)]",
      "hover:shadow-none",
      "hover:translate-x-[3px]",
      "hover:translate-y-[3px]",
      "transition-all",
      "font-black"
    ],
    "card": [
      "rounded-none",
      "border-4",
      "border-black",
      "bg-white"
    ],
    "input": [
      "rounded-none",
      "border-4",
      "border-black",
      "font-mono",
      "focus:outline-none",
      "focus:shadow-[6px_6px_0px_0px_rgba(78,205,196,1)]",
      "transition-all"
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
    "description": "Colorful brutalist button with thick borders, bright colors and fun hover effects",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-black",
        "border-4 border-black",
        "rounded-none",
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
            "classes": "px-4 py-2 md:px-6 md:py-3 text-base md:text-lg"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-3 md:px-8 md:py-4 text-lg md:text-xl"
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
          "bg-[#ff6b6b] text-white",
          "shadow-[6px_6px_0px_0px_rgba(0,0,0,1)]",
          "rotate-[-1deg]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#4ecdc4] text-black",
          "shadow-[6px_6px_0px_0px_rgba(0,0,0,1)]",
          "rotate-[1deg]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-[#ffe66d] text-black",
          "shadow-[6px_6px_0px_0px_rgba(0,0,0,1)]"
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
        "hover:shadow-none",
        "hover:translate-x-[3px] hover:translate-y-[3px]",
        "hover:scale-105"
      ],
      "active": [
        "active:translate-x-[6px] active:translate-y-[6px]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed rotate-0"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Playful card with colorful shadows, slight rotation and vibrant hover effects",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "border-4 border-black",
        "rounded-none",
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
        "trueClasses": "hover:-translate-y-2 hover:scale-[1.02] cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-[8px_8px_0px_0px_rgba(78,205,196,1)]",
          "rotate-[1deg]"
        ]
      },
      "coral": {
        "id": "coral",
        "label": "Coral",
        "labelZh": "珊瑚",
        "classes": [
          "shadow-[8px_8px_0px_0px_rgba(255,107,107,1)]",
          "rotate-[-1deg]"
        ]
      },
      "sunny": {
        "id": "sunny",
        "label": "Sunny",
        "labelZh": "阳光",
        "classes": [
          "bg-[#ffe66d]",
          "shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]",
          "rotate-[2deg]"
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
        "hover:shadow-[12px_12px_0px_0px_rgba(255,107,107,1)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Playful input with colorful background, thick borders and vibrant focus state",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "border-4 border-black",
        "rounded-none",
        "bg-[#ffe66d]",
        "font-mono",
        "text-black",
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
            "classes": "px-2 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-2 md:px-4 md:py-3 text-base md:text-lg"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-3 md:px-6 md:py-4 text-lg md:text-xl"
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
      "mint": {
        "id": "mint",
        "label": "Mint",
        "labelZh": "薄荷",
        "classes": [
          "bg-[#95e1d3]"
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
        "focus:shadow-[6px_6px_0px_0px_rgba(78,205,196,1)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed bg-gray-200"
      ]
    }
  }
}
```

## 示例提示词

### 儿童教育网站

活泼有趣的学习平台

```
用 Neo-Brutalist Playful 风格创建一个儿童教育网站，要求：
1. 导航：彩色按钮，每个用不同鲜艳色
2. Hero：大标题带颜色高亮，可爱插图
3. 课程卡片：彩色边框和阴影，hover 放大 + 上浮
4. 进度条：彩色条纹或波浪效果
5. 按钮：圆形装饰点缀，hover 时旋转
配色：明黄、粉红、天蓝、青绿交替使用
```

### 活动报名页

有趣的活动宣传和报名

```
用 Neo-Brutalist Playful 风格设计一个活动报名页，要求：
1. Hero：大胆标题，彩色文字或高亮背景
2. 活动信息：卡片式布局，每个信息点用不同色块
3. 时间线：彩色圆点连接，每阶段不同色
4. 报名表单：彩色边框输入框，提交按钮醒目
5. 装饰：几何图形点缀（方块、圆点）
整体活泼但保持野兽派的硬边缘和粗边框
```

### 创意作品集

个性化的作品展示

```
用 Neo-Brutalist Playful 风格创建一个创意作品集，要求：
1. 首页：大胆的自我介绍，彩色文字
2. 作品网格：每个项目卡片用不同彩色阴影
3. 项目详情：全屏图片，彩色边框
4. 技能展示：彩色进度条或图标
5. 联系区：趣味表单，彩色按钮
保持无圆角、粗边框、硬阴影的野兽派特征
```

