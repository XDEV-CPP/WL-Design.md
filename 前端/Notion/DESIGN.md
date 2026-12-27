# Notion 风格 (Notion Style)

**Slug**: `notion-style`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: Notion, 文档, 极简, 清爽, 工具, 协作, 笔记, minimal, clean, simple

---

## 简介

极简清爽的文档工具风格，强调内容可读性和功能性，使用微妙的边框、柔和的悬停效果和清晰的文字层级。

## 设计理念

Notion Style 是一种源于 Notion 应用的极简设计风格，强调内容的可读性和功能的直观性。通过微妙的视觉元素和清晰的层级结构，让用户专注于内容本身。

核心理念：
- 内容优先：设计服务于内容，不喧宾夺主
- 功能清晰：每个元素都有明确的功能目的
- 微妙交互：悬停和点击反馈轻柔自然
- 层级分明：通过字体大小和颜色区分信息层级

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#37352f`
- **次色 (Secondary)**: `#ffffff`
- **强调色 (Accent)**:
  - Accent 1: `#2eaadc`
  - Accent 2: `#eb5757`
  - Accent 3: `#0f7b6c`
  - Accent 4: `#a083ff`

## ✅ 应该做的 (Do's)

- 使用 Notion 标志性的米色背景 #f7f6f3
- 使用微妙的边框 border-gray-200
- 悬停效果使用浅灰背景 hover:bg-gray-100
- 保持清晰的文字层级
- 使用系统字体栈确保可读性
- 图标使用简洁的线性风格
- 卡片使用 group 类，hover 时左侧拖拽手柄 ⋮⋮ 从 opacity-0 变为 opacity-100（Drag Handle Illusion，Notion 标志性 UX 模式）
- 悬停背景仅从 #f7f6f3 变为 #efedea（Block Highlighting，极低信噪比反馈）
- active 状态仅加深背景色至 #e3e1db，禁止任何位移或缩放（Micro-click，文档工具的克制触感）
- 所有过渡 duration-150，保持效率工具的即时响应感
- 按钮使用透明底色 bg-transparent，hover:bg-[#efedea] active:bg-[#e3e1db]（Ultimate Restraint，无浮起无缩放）

## ❌ 不应该做的 (Don'ts)

- 禁止使用大圆角 rounded-2xl 或更大
- 禁止使用渐变背景
- 禁止使用重阴影
- 禁止使用过于鲜艳的颜色
- 禁止过度装饰
- 禁止任何 translate 或 scale 动画（破坏文档工具的阅读稳定性）
- 禁止 hover 时出现边框变化或阴影跳变（信噪比过高，干扰用户专注内容）
- 禁止按钮使用 hover:-translate-y-* 上浮效果（Notion 是平铺文档，无漂浮感）

## AI 开发规则

```
你是一个 Notion Style 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用大圆角 rounded-2xl 或更大
- 禁止使用渐变背景
- 禁止使用重阴影
- 禁止使用过于鲜艳的颜色
- 禁止过度装饰
- 禁止任何 translate 或 scale 动画（破坏文档工具的阅读稳定性）
- 禁止 hover 时出现边框变化或阴影跳变（信噪比过高，干扰用户专注内容）
- 禁止按钮使用 hover:-translate-y-* 上浮效果（Notion 是平铺文档，无漂浮感）

## 必须遵守

- 使用 Notion 标志性的米色背景 #f7f6f3
- 使用微妙的边框 border-gray-200
- 悬停效果使用浅灰背景 hover:bg-gray-100
- 保持清晰的文字层级
- 使用系统字体栈确保可读性
- 图标使用简洁的线性风格
- 卡片使用 group 类，hover 时左侧拖拽手柄 ⋮⋮ 从 opacity-0 变为 opacity-100（Drag Handle Illusion，Notion 标志性 UX 模式）
- 悬停背景仅从 #f7f6f3 变为 #efedea（Block Highlighting，极低信噪比反馈）
- active 状态仅加深背景色至 #e3e1db，禁止任何位移或缩放（Micro-click，文档工具的克制触感）
- 所有过渡 duration-150，保持效率工具的即时响应感
- 按钮使用透明底色 bg-transparent，hover:bg-[#efedea] active:bg-[#e3e1db]（Ultimate Restraint，无浮起无缩放）

## 配色

主色调：
- 文字: text-[#37352f] (Notion 深灰)
- 背景: bg-white, bg-[#f7f6f3]
- 边框: border-gray-200

强调色：
- 蓝色: text-[#2eaadc], bg-blue-50
- 红色: text-[#eb5757], bg-red-50
- 绿色: text-[#0f7b6c], bg-green-50
- 黄色: text-[#dfab01], bg-yellow-50

## 交互

- 悬停: hover:bg-[#efedea]（Block Highlighting，极低信噪比）
- 选中: bg-[#e3e1db]（Micro-click，仅加深背景）
- 聚焦: focus:ring-2 focus:ring-blue-500/30

## Animation & Interaction Rules

- Ultimate Restraint: 严格禁止任何 translate 或 scale 动画，文档工具要求绝对的视觉稳定性。
- Block Highlighting: hover 背景从 #f7f6f3 变为 #efedea（约 5% 亮度变化），transition-colors duration-150，信噪比刻意保持极低。
- Drag Handle Illusion: 卡片/列表项使用 group 类，左侧 ⋮⋮ 拖拽手柄 opacity-0 group-hover:opacity-100 transition-opacity duration-150，这是 Notion 标志性 UX 模式。
- Micro-click: active 状态仅加深背景至 #e3e1db，无其他任何视觉变化，体现效率工具的克制感。

## 自检

每次生成代码后检查：
1. 没有使用渐变
2. 圆角适中（rounded-md 或 rounded-lg）
3. 阴影轻柔（shadow-sm 或 shadow-md）
4. 整体感觉简洁清爽
```

## 全局 CSS

```css
/* Notion Style 全局样式 */

:root {
  --notion-text: #37352f;
  --notion-text-gray: #9b9a97;
  --notion-bg: #ffffff;
  --notion-bg-gray: #f7f6f3;
  --notion-blue: #2eaadc;
  --notion-red: #eb5757;
  --notion-green: #0f7b6c;
  --notion-yellow: #dfab01;
  --notion-border: rgba(55, 53, 47, 0.09);
}

/* 基础文字样式 */
body {
  font-family: ui-sans-serif, -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, "Apple Color Emoji", Arial, sans-serif;
  color: var(--notion-text);
  line-height: 1.5;
}

/* Notion 风格链接 */
.notion-link {
  color: var(--notion-text);
  text-decoration: underline;
  text-decoration-color: rgba(55, 53, 47, 0.4);
  text-underline-offset: 2px;
}

.notion-link:hover {
  text-decoration-color: var(--notion-text);
}

/* Notion 风格代码块 */
.notion-code {
  font-family: SFMono-Regular, Menlo, Consolas, "PT Mono", "Liberation Mono", Courier, monospace;
  font-size: 85%;
  background: rgba(135, 131, 120, 0.15);
  border-radius: 3px;
  padding: 0.2em 0.4em;
}

/* Notion 风格分割线 */
.notion-divider {
  border: none;
  border-top: 1px solid var(--notion-border);
  margin: 1rem 0;
}
@keyframes notion-style-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes notion-style-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.notion-style-card {
  position: relative;
  overflow: hidden;
}

.notion-style-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(55, 53, 47, 0.05), transparent);
  pointer-events: none;
}

.notion-style-card:hover::before {
  opacity: 1;
}

.notion-style-gradient {
  background: linear-gradient(135deg, #37352f, #2eaadc);
}

.notion-style-gradient-text {
  background: linear-gradient(135deg, #37352f, #2eaadc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.notion-style-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(55, 53, 47, 0.08);
}

.notion-style-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.notion-style-animate-in {
  animation: notion-style-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Notion 风格按钮，极度克制的 Block Highlighting + Micro-click 反馈

```jsx
<button className="
  px-3 py-1.5
  bg-transparent
  rounded
  text-sm font-medium text-[#37352f]
  hover:bg-[#efedea]
  active:bg-[#e3e1db]
  transition-colors duration-150
  flex items-center gap-2
">
  <svg className="w-4 h-4 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
    <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={1.5} d="M12 4v16m8-8H4" />
  </svg>
  New page
</button>
```

### 卡片

Notion 风格卡片，Drag Handle Illusion + Block Highlighting，零位移零缩放

```jsx
<div className="
  group p-3 -ml-3
  rounded-md
  hover:bg-[#efedea]
  transition-colors duration-150
  cursor-pointer flex gap-2
">
  {/* Drag handle — revealed on hover (Drag Handle Illusion) */}
  <div className="flex-none pt-0.5 opacity-0 group-hover:opacity-100 transition-opacity duration-150 select-none">
    <span className="text-gray-400 text-sm cursor-grab">⋮⋮</span>
  </div>
  <div>
    <h3 className="text-lg font-semibold text-[#37352f] mb-1 group-hover:underline decoration-gray-300 underline-offset-4">
      Page Title
    </h3>
    <p className="text-gray-500 text-sm">
      A simple description of the content
    </p>
  </div>
</div>
```

### 输入框

Notion 风格输入框

```jsx
<input
  type="text"
  placeholder="Type something..."
  className="
    w-full px-3 py-2
    bg-white
    border border-gray-200
    rounded-md
    text-gray-900 placeholder-gray-400
    focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent
    transition-all
  "
/>
```

### 侧边栏

Notion 风格侧边导航

```jsx
<aside className="
  w-60 h-screen
  bg-[#f7f6f3]
  border-r border-gray-200
  p-3
">
  <div className="mb-4">
    <button className="w-full px-2 py-1.5 text-left text-sm text-gray-600 hover:bg-gray-200 rounded-md transition-colors">
      Search
    </button>
  </div>
  <div className="space-y-1">
    <a href="#" className="block px-2 py-1.5 text-sm text-gray-700 hover:bg-gray-200 rounded-md transition-colors">
      Getting Started
    </a>
    <a href="#" className="block px-2 py-1.5 text-sm text-gray-700 bg-gray-200 rounded-md">
      Quick Note
    </a>
    <a href="#" className="block px-2 py-1.5 text-sm text-gray-700 hover:bg-gray-200 rounded-md transition-colors">
      Personal Home
    </a>
  </div>
</aside>
```

### 页面标题

Notion 风格页面标题区域

```jsx
<div className="max-w-3xl mx-auto px-6 py-12">
  <div className="mb-6">
    <div className="inline-flex h-16 w-16 items-center justify-center rounded-2xl bg-gray-100 border border-gray-200">
      <div className="h-8 w-8 rounded-lg bg-white border border-gray-300 shadow-sm" />
    </div>
  </div>
  <h1 className="text-4xl font-bold text-gray-900 mb-4">
    Welcome to Notion Style
  </h1>
  <p className="text-lg text-gray-500">
    A clean and minimal design system for documentation and note-taking applications.
  </p>
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-gray-200",
    "radius": "rounded-md",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "hover:shadow-md",
    "focus": "focus:shadow-sm",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-colors duration-150",
    "active": "active:scale-95",
    "hoverOpacity": "hover:bg-gray-100"
  },
  "typography": {
    "heading": "font-semibold text-gray-900",
    "body": "text-gray-700",
    "mono": "font-mono text-gray-600 text-sm",
    "sizes": {
      "hero": "text-4xl md:text-5xl",
      "h1": "text-3xl md:text-4xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-base",
      "small": "text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-16",
    "container": "px-4 md:px-6",
    "card": "p-4 md:p-6",
    "gap": {
      "sm": "gap-2",
      "md": "gap-4",
      "lg": "gap-6"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-[#f7f6f3]",
      "accent": [
        "bg-blue-50",
        "bg-red-50",
        "bg-green-50",
        "bg-yellow-50"
      ]
    },
    "text": {
      "primary": "text-[#37352f]",
      "secondary": "text-gray-600",
      "muted": "text-gray-400"
    },
    "button": {
      "primary": "bg-[#2eaadc] text-white",
      "secondary": "bg-gray-100 text-gray-700"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "shadow-2xl",
      "bg-gradient-to-r",
      "bg-gradient-to-br"
    ],
    "patterns": [
      "^rounded-(?:2xl|3xl|full)",
      "^shadow-(?:2xl|inner)",
      "^bg-gradient"
    ],
    "reasons": {
      "rounded-2xl": "Notion style uses subtle rounded corners (rounded-md or rounded-lg)",
      "rounded-full": "Notion style avoids pill-shaped elements except for avatars",
      "shadow-2xl": "Notion style uses minimal, subtle shadows",
      "bg-gradient-to-r": "Notion style uses flat, solid colors without gradients"
    }
  },
  "required": {
    "button": [
      "rounded-md",
      "text-sm",
      "font-medium",
      "hover:bg-gray-100",
      "transition-colors",
      "duration-150"
    ],
    "card": [
      "bg-white",
      "rounded-lg"
    ],
    "input": [
      "bg-transparent",
      "border-0",
      "border-transparent",
      "rounded-none",
      "text-gray-900",
      "focus:outline-none",
      "transition-all",
      "focus:border-b-2",
      "focus:border-b-[#2383e2]"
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
    "description": "Minimal Notion-style button with no border, subtle hover state and clean typography",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "text-sm",
        "rounded-md",
        "transition-colors duration-150"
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
            "classes": "px-2 py-1 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-2 text-base"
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
          "bg-[#2383e2] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-gray-700"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-gray-700",
          "border border-gray-300"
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
        "hover:bg-gray-100"
      ],
      "active": [
        "active:bg-gray-200"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Simple Notion-style card with divider lines and minimal shadow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "rounded-lg",
        "divide-y divide-gray-100",
        "transition-shadow duration-200"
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
            "classes": "p-4 md:p-5"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-5 md:p-6"
          }
        ],
        "default": "md"
      },
      {
        "id": "interactive",
        "label": "Interactive",
        "labelZh": "可交互",
        "type": "boolean",
        "default": false,
        "trueClasses": "cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-sm",
          "border border-gray-200"
        ]
      },
      "flat": {
        "id": "flat",
        "label": "Flat",
        "labelZh": "扁平",
        "classes": [
          "border border-gray-200"
        ]
      },
      "elevated": {
        "id": "elevated",
        "label": "Elevated",
        "labelZh": "悬浮",
        "classes": [
          "shadow-md"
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
        "hover:shadow-md",
        "hover:border-gray-300"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Borderless Notion-style input with bottom underline on focus and clean typography",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-transparent",
        "border-0 border-b border-transparent",
        "rounded-none",
        "text-gray-900",
        "placeholder:text-gray-400",
        "focus:outline-none",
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
            "classes": "py-1 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "py-1.5 md:py-2 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "py-2 md:py-3 text-base md:text-lg"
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
      "bordered": {
        "id": "bordered",
        "label": "Bordered",
        "labelZh": "边框",
        "classes": [
          "border border-gray-200 rounded-md px-3"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Type something...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-b-[#2383e2]",
        "focus:border-b-2"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 文档页面

Notion 风格文档布局

```
用 Notion Style 创建一个文档页面，要求：
1. 左侧：固定侧边栏，米色背景，页面列表
2. 右侧：主内容区，白色背景
3. 标题：大号字体，可编辑感
4. 内容块：段落、列表、代码块
5. 悬停效果：微妙的背景色变化
```

### 任务看板

Notion 风格看板视图

```
用 Notion Style 设计一个任务看板，要求：
1. 多列布局：To Do, In Progress, Done
2. 任务卡片：白色背景，微妙边框，小圆角
3. 拖拽指示：悬停时显示抓取光标
4. 添加按钮：简洁的 + 图标
5. 标签：彩色小标签（蓝、红、绿、黄）
```

### 作品集展示

生成 Notion 风格风格的作品集页面

```
Create a portfolio showcase page using Notion Style style with project grid, about section, contact form, and consistent visual language.
```

