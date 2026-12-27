# Apple 风格 (Apple Style)

**Slug**: `apple-style`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: Apple, 极简, 高端, 科技, 产品, 留白, 精致, minimal, clean, simple

---

## 简介

极致简约的高端设计风格，大量留白、精致圆角、微妙阴影和 SF Pro 风格字体，传达高端科技产品的品质感。

## 设计理念

Apple Style 是一种源于 Apple 设计语言的极致简约风格，通过大量留白、精致的细节和克制的配色，传达高端科技产品的品质感和信任感。

核心理念：
- 极致简约：去除一切不必要的元素
- 大量留白：让内容呼吸，突出重点
- 精致细节：每个像素都经过精心设计
- 克制配色：黑白灰为主，蓝色点缀

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#000000`
- **次色 (Secondary)**: `#f5f5f7`
- **强调色 (Accent)**:
  - Accent 1: `#0071e3`
  - Accent 2: `#34c759`
  - Accent 3: `#ff3b30`
  - Accent 4: `#a13ff6`

## ✅ 应该做的 (Do's)

- 使用大量留白，让内容呼吸
- 使用 Apple 灰 #f5f5f7 作为背景
- 使用 Apple 蓝 #0071e3 作为强调色
- 使用精致的圆角 rounded-xl 或 rounded-2xl
- 使用微妙的阴影
- 使用 SF Pro 风格字体（-apple-system）

## ❌ 不应该做的 (Don'ts)

- 禁止使用过多颜色
- 禁止使用渐变背景
- 禁止使用重阴影
- 禁止元素过于拥挤
- 禁止使用花哨的装饰

## AI 开发规则

```
你是一名专精 Apple Style 设计风格的前端开发专家。生成的所有代码都必须严格遵守以下约束：

## 绝对禁止

- 禁止使用过多颜色
- 禁止使用渐变背景
- 禁止使用重阴影
- 禁止元素过于拥挤
- 禁止使用花哨的装饰

## 必须遵守

- 使用大量留白，让内容呼吸
- 使用 Apple 灰 #f5f5f7 作为背景
- 使用 Apple 蓝 #0071e3 作为强调色
- 使用精致的圆角 rounded-xl 或 rounded-2xl
- 使用微妙的阴影
- 使用 SF Pro 风格字体（-apple-system）

## 配色方案

主色：
- 黑色：text-black, bg-black
- 白色：text-white, bg-white
- Apple 灰：bg-[#f5f5f7]

强调色：
- Apple 蓝：#0071e3
- Apple 绿：#34c759
- Apple 红：#ff3b30

## 字体排印

- 标题：font-semibold tracking-tight
- 正文：font-normal
- 链接：text-[#0071e3] hover:underline

## 布局

- 最大宽度：max-w-5xl 或 max-w-[980px]
- 大量留白：py-20, py-24
- 居中对齐：text-center, mx-auto

## 动效与交互规则

- Spring Physics（弹簧物理）：严禁使用默认的 linear 或基础 ease。必须使用丝滑的减速曲线，如 `transition-all duration-500 ease-[cubic-bezier(0.25,0.1,0.25,1)]`。
- Haptic Touch（触感反馈）：所有可交互元素（按钮、卡片）都必须具备物理按压的阻尼感，强制添加 `active:scale-[0.98]` 或 `active:scale-[0.96]`。
- Contextual Depth（情境纵深）：卡片悬停时，利用 `group-hover` 让内部图片或图标产生微妙放大（`scale-105`），营造视差纵深感。
- Subtle Blurs（微妙模糊）：交互过程可以伴随背景模糊度或不透明度的平滑过渡。

## 自检清单

每次生成代码后请检查：
1. 留白是否足够充分
2. 配色是否克制（黑白灰 + 蓝色点缀）
3. 是否没有使用渐变
4. 整体是否呈现高端简约的观感
```

## 全局 CSS

```css
/* Apple Style 全局样式 */

:root {
  --apple-black: #000000;
  --apple-white: #ffffff;
  --apple-gray: #f5f5f7;
  --apple-blue: #0071e3;
  --apple-blue-hover: #0077ed;
  --apple-green: #34c759;
  --apple-red: #ff3b30;
}

/* Apple 风格字体 */
body {
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "Helvetica Neue", Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Apple 风格标题 */
.apple-headline {
  font-weight: 600;
  letter-spacing: -0.02em;
  line-height: 1.1;
}

/* Apple 风格链接 */
.apple-link {
  color: var(--apple-blue);
  text-decoration: none;
}

.apple-link:hover {
  text-decoration: underline;
}

/* Apple 风格按钮 */
.apple-button {
  background: var(--apple-blue);
  color: white;
  border-radius: 9999px;
  font-weight: 500;
  transition: background-color 0.2s ease;
}

.apple-button:hover {
  background: var(--apple-blue-hover);
}

/* Apple 风格卡片 */
.apple-card {
  background: white;
  border-radius: 18px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}
@keyframes apple-style-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes apple-style-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.apple-style-card {
  position: relative;
  overflow: hidden;
}

.apple-style-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(0, 0, 0, 0.05), transparent);
  pointer-events: none;
}

.apple-style-card:hover::before {
  opacity: 1;
}

.apple-style-gradient {
  background: linear-gradient(135deg, #000000, #0071e3);
}

.apple-style-gradient-text {
  background: linear-gradient(135deg, #000000, #0071e3);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.apple-style-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 0, 0, 0.08);
}

.apple-style-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.apple-style-animate-in {
  animation: apple-style-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Apple 风格按钮，简洁精致

```jsx
<button className="
  px-6 py-3
  bg-[#0071e3]
  rounded-full
  text-white font-medium
  shadow-[0_4px_14px_rgba(0,113,227,0.3)]
  hover:shadow-[0_6px_20px_rgba(0,113,227,0.4)]
  hover:-translate-y-0.5
  hover:bg-[#0077ed]
  active:scale-[0.96]
  transition-all duration-500 ease-[cubic-bezier(0.25,0.1,0.25,1)]
">
  Buy
</button>
```

### 卡片

Apple 风格产品卡片

```jsx
<div className="
  group p-8
  bg-white
  rounded-3xl
  shadow-[0_4px_12px_rgba(0,0,0,0.04)]
  hover:shadow-[0_20px_40px_rgba(0,0,0,0.08)]
  hover:-translate-y-1
  active:scale-[0.98]
  transition-all duration-500 ease-[cubic-bezier(0.25,0.1,0.25,1)]
  text-center
  cursor-pointer
  overflow-hidden
">
  <div className="w-48 h-48 mx-auto mb-6 bg-[#f5f5f7] rounded-2xl flex items-center justify-center group-hover:scale-105 transition-transform duration-500 ease-[cubic-bezier(0.25,0.1,0.25,1)]">
    <span className="text-6xl text-gray-300 group-hover:text-gray-400 transition-colors duration-500"></span>
  </div>
  <h3 className="text-2xl font-semibold text-black mb-2 tracking-tight">
    iPhone 15 Pro
  </h3>
  <p className="text-gray-500 mb-4 group-hover:text-gray-700 transition-colors duration-500">
    Titanium. So strong. So light. So Pro.
  </p>
  <p className="text-lg font-medium text-black">
    From $999
  </p>
</div>
```

### 输入框

Apple 风格输入框

```jsx
<input
  type="text"
  placeholder="Search"
  className="
    w-full px-4 py-3
    bg-[#f5f5f7]
    rounded-xl
    text-black placeholder-gray-400
    focus:outline-none focus:ring-2 focus:ring-[#0071e3]
    transition-all
  "
/>
```

### 导航栏

Apple 风格导航栏

```jsx
<nav className="
  px-6 py-3
  bg-white/80
  backdrop-blur-xl
  border-b border-gray-200/50
">
  <div className="max-w-5xl mx-auto flex items-center justify-between">
    <a href="/" className="text-black">
      <svg className="w-5 h-5" viewBox="0 0 17 21" fill="currentColor">
        <path d="M8.5 0C5.5 0 3.5 2 3.5 5c0 2 1 3.5 2.5 4.5-1.5 1-2.5 3-2.5 5.5 0 3.5 2.5 6 6 6s6-2.5 6-6c0-2.5-1-4.5-2.5-5.5 1.5-1 2.5-2.5 2.5-4.5 0-3-2-5-5-5z"/>
      </svg>
    </a>
    <div className="flex items-center gap-8">
      <a href="#" className="text-xs text-black hover:text-gray-500 transition-colors">
        Store
      </a>
      <a href="#" className="text-xs text-black hover:text-gray-500 transition-colors">
        Mac
      </a>
      <a href="#" className="text-xs text-black hover:text-gray-500 transition-colors">
        iPhone
      </a>
    </div>
  </div>
</nav>
```

### Hero 区块

Apple 风格产品展示区域

```jsx
<section className="
  min-h-screen
  flex flex-col items-center justify-center
  bg-black
  text-white
  px-6 py-20
">
  <h1 className="text-5xl md:text-7xl font-semibold tracking-tight text-center mb-4">
    iPhone 15 Pro
  </h1>
  <h2 className="text-2xl md:text-3xl text-gray-400 font-medium text-center mb-8">
    Titanium. So strong. So light. So Pro.
  </h2>
  <div className="flex gap-6 mb-12">
    <a href="#" className="text-[#2997ff] hover:underline">
      Learn more &gt;
    </a>
    <a href="#" className="text-[#2997ff] hover:underline">
      Buy &gt;
    </a>
  </div>
  <div className="w-full max-w-4xl aspect-video bg-gray-900 rounded-3xl flex items-center justify-center">
    <span className="text-gray-600 text-2xl">Product Image</span>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-0",
    "color": "border-gray-200",
    "radius": "rounded-2xl",
    "style": "border-none"
  },
  "shadow": {
    "sm": "shadow-[0_2px_8px_rgba(0,0,0,0.04)]",
    "md": "shadow-[0_4px_12px_rgba(0,0,0,0.08)]",
    "lg": "shadow-[0_8px_24px_rgba(0,0,0,0.12)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_8px_24px_rgba(0,0,0,0.12)]",
    "focus": "focus:shadow-[0_0_0_4px_rgba(0,113,227,0.3)]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "active": "active:scale-95",
    "hoverOpacity": "hover:opacity-80"
  },
  "typography": {
    "heading": "font-semibold tracking-tight text-black",
    "body": "text-gray-600",
    "mono": "font-mono text-sm",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-8xl",
      "h1": "text-4xl md:text-5xl lg:text-6xl",
      "h2": "text-3xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-base md:text-lg",
      "small": "text-sm"
    }
  },
  "spacing": {
    "section": "py-20 md:py-32",
    "container": "px-6 md:px-8",
    "card": "p-8 md:p-12",
    "gap": {
      "sm": "gap-4",
      "md": "gap-8",
      "lg": "gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-[#f5f5f7]",
      "accent": [
        "bg-black",
        "bg-[#0071e3]"
      ]
    },
    "text": {
      "primary": "text-black",
      "secondary": "text-gray-500",
      "muted": "text-gray-400"
    },
    "button": {
      "primary": "bg-[#0071e3] text-white",
      "secondary": "bg-black text-white"
    }
  },
  "forbidden": {
    "classes": [
      "bg-gradient-to-r",
      "bg-gradient-to-br",
      "shadow-2xl",
      "shadow-inner",
      "border-2",
      "border-4"
    ],
    "patterns": [
      "^bg-gradient",
      "^shadow-(?:2xl|inner)",
      "^border-(?:2|4|8)"
    ],
    "reasons": {
      "bg-gradient-to-r": "Apple style uses solid colors, not gradients",
      "shadow-2xl": "Apple style uses subtle, refined shadows",
      "border-2": "Apple style uses minimal or no borders"
    }
  },
  "required": {
    "button": [
      "rounded-full",
      "font-medium",
      "transition-all",
      "duration-300"
    ],
    "card": [
      "bg-white",
      "rounded-2xl",
      "shadow-sm"
    ],
    "input": [
      "bg-[#f5f5f7]",
      "rounded-xl",
      "text-[#1d1d1f]",
      "focus:outline-none",
      "focus:ring-2",
      "focus:ring-[#0071e3]/30",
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
    "description": "Clean pill-shaped button with Apple-inspired minimal design",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "tracking-tight",
        "rounded-full",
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
            "classes": "px-5 py-2 md:px-6 md:py-2.5 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-3 md:px-8 md:py-3.5 text-base md:text-lg"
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
          "bg-[#0071e3] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#f5f5f7] text-[#1d1d1f]"
        ]
      },
      "link": {
        "id": "link",
        "label": "Link",
        "labelZh": "链接",
        "classes": [
          "bg-transparent text-[#0071e3]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#0071e3]",
          "border border-[#0071e3]"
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
        "default": "Learn More",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:opacity-85"
      ],
      "active": [
        "active:scale-[0.98]"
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
    "description": "Minimal Apple-style card with subtle shadow and rounded corners",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "rounded-2xl",
        "shadow-sm",
        "border border-gray-100",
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
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-8 md:p-12"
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
        "trueClasses": "hover:-translate-y-0.5 cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "elevated": {
        "id": "elevated",
        "label": "Elevated",
        "labelZh": "悬浮",
        "classes": [
          "shadow-md border-transparent"
        ]
      },
      "flat": {
        "id": "flat",
        "label": "Flat",
        "labelZh": "扁平",
        "classes": [
          "bg-[#f5f5f7] shadow-none border-transparent"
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
        "hover:shadow-md"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Apple-style input with subtle background and rounded corners",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#f5f5f7]",
        "rounded-xl",
        "border-none",
        "text-[#1d1d1f]",
        "placeholder:text-gray-400",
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
            "classes": "px-3.5 py-2.5 md:px-4 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-3 md:px-5 md:py-3.5 text-base md:text-lg"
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
      "outlined": {
        "id": "outlined",
        "label": "Outlined",
        "labelZh": "描边",
        "classes": [
          "bg-white border border-gray-200"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Search...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:ring-2 focus:ring-[#0071e3]/30",
        "focus:bg-white"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "heading": {
    "id": "heading",
    "name": "Heading",
    "nameZh": "标题",
    "description": "Apple-style heading with tight tracking and bold weight",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "font-bold",
        "tracking-tight",
        "leading-tight",
        "text-[#1d1d1f]"
      ]
    },
    "parameters": [
      {
        "id": "level",
        "label": "Level",
        "labelZh": "层级",
        "type": "select",
        "options": [
          {
            "value": "hero",
            "label": "Hero",
            "labelZh": "主标题",
            "classes": "text-4xl md:text-6xl lg:text-8xl"
          },
          {
            "value": "h1",
            "label": "H1",
            "labelZh": "一级",
            "classes": "text-3xl md:text-5xl"
          },
          {
            "value": "h2",
            "label": "H2",
            "labelZh": "二级",
            "classes": "text-2xl md:text-4xl"
          },
          {
            "value": "h3",
            "label": "H3",
            "labelZh": "三级",
            "classes": "text-xl md:text-2xl"
          }
        ],
        "default": "h1"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "text-[#1d1d1f]"
        ]
      },
      "muted": {
        "id": "muted",
        "label": "Muted",
        "labelZh": "柔和",
        "classes": [
          "text-[#86868b]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "text-[#0071e3]"
        ]
      }
    },
    "slots": [
      {
        "id": "text",
        "label": "Text",
        "labelZh": "文字",
        "required": true,
        "default": "Clean Heading",
        "type": "text"
      }
    ]
  },
  "badge": {
    "id": "badge",
    "name": "Badge",
    "nameZh": "徽章",
    "description": "Minimal Apple-style pill badge",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-block",
        "font-medium",
        "text-xs md:text-sm",
        "rounded-full"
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
            "classes": "px-2.5 py-0.5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-1"
          }
        ],
        "default": "sm"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "bg-[#f5f5f7] text-[#1d1d1f]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "bg-[#0071e3]/10 text-[#0071e3]"
        ]
      },
      "green": {
        "id": "green",
        "label": "Green",
        "labelZh": "绿色",
        "classes": [
          "bg-[#34c759]/10 text-[#248a3d]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "New",
        "type": "text"
      }
    ]
  },
  "nav": {
    "id": "nav",
    "name": "Navigation",
    "nameZh": "导航栏",
    "description": "Apple-style clean navigation bar",
    "skeleton": {
      "element": "nav",
      "baseClasses": [
        "bg-white/80",
        "backdrop-blur-lg",
        "border-b border-gray-200/50",
        "px-4 md:px-8",
        "py-2.5 md:py-3"
      ]
    },
    "parameters": [
      {
        "id": "sticky",
        "label": "Sticky",
        "labelZh": "固定",
        "type": "boolean",
        "default": true,
        "trueClasses": "sticky top-0 z-50"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#1d1d1f]/80 text-white border-gray-700/50"
        ]
      }
    },
    "slots": [
      {
        "id": "logo",
        "label": "Logo",
        "labelZh": "Logo",
        "required": true,
        "default": "Apple",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Links",
        "labelZh": "链接",
        "required": false,
        "type": "children"
      }
    ]
  }
}
```

## 示例提示词

### 产品展示页

Apple 风格产品介绍

```
用 Apple Style 创建一个产品展示页面，要求：
1. Hero：全屏黑色背景，大标题居中，产品图片
2. 特性区：白色背景，大量留白，图文交替
3. 规格区：Apple 灰背景，简洁的参数列表
4. 购买区：价格、颜色选择、购买按钮
5. 整体：极简、高端、大量留白
```

### 服务页面

Apple 风格服务介绍

```
用 Apple Style 设计一个服务介绍页面，要求：
1. 标题区：简洁有力的标题和副标题
2. 服务卡片：白色背景，圆角，微妙阴影
3. 定价区：清晰的价格对比
4. CTA：Apple 蓝按钮，圆角胶囊形状
5. 整体：专业、可信、简约
```

### 作品集展示

生成 Apple 风格风格的作品集页面

```
Create a portfolio showcase page using Apple Style style with project grid, about section, contact form, and consistent visual language.
```

