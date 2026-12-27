# 非对称网格 (Asymmetric Grid)

**Slug**: `asymmetric-grid`
**分类**: 
**类型**: layout
**标签**: 
**关键词**: 非对称, 网格, 不规则, 动态, 张力, 重叠, 创意, modern, contemporary, sleek

---

## 简介

打破传统对称网格的布局方式，通过不规则的列宽、重叠元素和视觉张力创造动态有趣的页面结构，适合创意作品集、艺术展览和品牌展示。

## 设计理念

Asymmetric Grid 打破传统网格的均匀分布，通过不等宽列、元素重叠和留白对比创造视觉张力。

核心理念：
- 打破对称：故意使用不等宽的列和行
- 视觉张力：通过大小对比和位置偏移创造动感
- 留白即内容：大面积留白与密集区域形成对比
- 层次重叠：允许元素相互重叠产生深度感
- 空间突围：交互时元素从杂乱网格中"跳"到最前面

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#0f0f0f`
- **次色 (Secondary)**: `#ffffff`
- **强调色 (Accent)**:
  - Accent 1: `#ff3366`
  - Accent 2: `#00d4ff`
  - Accent 3: `#ffcc00`
  - Accent 4: `#b45700`

## ✅ 应该做的 (Do's)

- 使用 CSS Grid 的 grid-template-columns 定义不等宽列
- 允许元素跨越多列多行 col-span-2 row-span-3
- 使用 -translate 和 z-index 创造重叠效果
- 保持足够的留白与密集区域对比
- 使用大小差异明显的字体层级
- 让图片和内容块突破网格边界
- 悬停时大幅提升 z-index 和 scale，让元素从网格中弹出
- 使用硬边阴影（shadow-[Xpx_Ypx_0px_color]）强化物理剥离感
- 卡片内部标题/标签以不同 delay 位移，创造视差错位

## ❌ 不应该做的 (Don'ts)

- 禁止所有列宽完全相等
- 禁止元素整齐对齐毫无变化
- 禁止忽略移动端的响应式调整
- 禁止过度杂乱失去可读性
- 禁止所有元素大小相近
- 禁止使用过长的 duration（不超过 300ms）

## AI 开发规则

```
你是 Asymmetric Grid 布局专家。生成代码必须遵守：

## 绝对禁止

- 禁止所有列宽完全相等
- 禁止元素整齐对齐毫无变化
- 禁止忽略移动端的响应式调整
- 禁止过度杂乱失去可读性
- 禁止所有元素大小相近
- 禁止使用过长的 duration（不超过 300ms）

## 必须遵守

- 使用 CSS Grid 的 grid-template-columns 定义不等宽列
- 允许元素跨越多列多行 col-span-2 row-span-3
- 使用 -translate 和 z-index 创造重叠效果
- 保持足够的留白与密集区域对比
- 使用大小差异明显的字体层级
- 让图片和内容块突破网格边界
- 悬停时大幅提升 z-index 和 scale，让元素从网格中弹出
- 使用硬边阴影（shadow-[Xpx_Ypx_0px_color]）强化物理剥离感
- 卡片内部标题/标签以不同 delay 位移，创造视差错位

## 布局规则
- 使用 CSS Grid 12列系统，但列宽必须不相等
- 允许元素重叠，使用 z-index 控制层级
- 使用 -translate 创造偏移效果
- 保持视觉张力：大面积留白与密集区域对比

## Animation & Interaction Rules
- Spatial Tension: 悬停时大幅提升 z-index（z-50）并使用 scale-105，让元素从杂乱网格中"跳"到最前面。
- Hard Popping: 使用干脆的 ease-out 配合 duration-200 到 duration-300，配合高对比度硬阴影（shadow-[8px_8px_0px_color]）。
- Parallax Content: 卡片内部的标题、标签和描述在悬停时以不同的 delay（delay-75, delay-100）和 translate 距离位移，造成排版错位。
- Physical Feedback: active 状态归零 translate 和 shadow，模拟按压弹回。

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
/* Asymmetric Grid 全局样式 */
.asymmetric-grid {
  --ag-black: #0f0f0f;
  --ag-accent: #ff3366;
  --ag-secondary: #00d4ff;
  --ag-tertiary: #ffcc00;
}

/* 硬边阴影弹出 */
.ag-pop {
  transition: transform 0.2s ease-out, box-shadow 0.2s ease-out;
}

.ag-pop:hover {
  transform: translate(-4px, -4px);
  box-shadow: 8px 8px 0 var(--ag-accent);
}

.ag-pop:active {
  transform: translate(0, 0);
  box-shadow: none;
}
@keyframes asymmetric-grid-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes asymmetric-grid-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.asymmetric-grid-card {
  position: relative;
  overflow: hidden;
}

.asymmetric-grid-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(15, 15, 15, 0.05), transparent);
  pointer-events: none;
}

.asymmetric-grid-card:hover::before {
  opacity: 1;
}

.asymmetric-grid-gradient {
  background: linear-gradient(135deg, #0f0f0f, #ff3366);
}

.asymmetric-grid-gradient-text {
  background: linear-gradient(135deg, #0f0f0f, #ff3366);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.asymmetric-grid-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(15, 15, 15, 0.08);
}

.asymmetric-grid-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.asymmetric-grid-animate-in {
  animation: asymmetric-grid-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

动态偏移硬边阴影按钮

```jsx
<button className="
  relative px-8 py-4
  bg-[#0f0f0f] text-white
  font-bold uppercase tracking-widest
  hover:-translate-x-2 hover:-translate-y-2
  hover:shadow-[6px_6px_0px_#ff3366]
  active:translate-x-0 active:translate-y-0 active:shadow-none
  transition-all duration-200 ease-out
">
  Explore
</button>
```

### 不规则卡片

可重叠卡片，悬停时空间突围 + 内部视差

```jsx
<div className="
  group relative p-8
  bg-white
  border-2 border-[#0f0f0f]
  -rotate-2
  hover:rotate-1 hover:scale-105 hover:z-50
  hover:-translate-y-4
  hover:shadow-[8px_8px_0px_#ff3366]
  transition-all duration-300 ease-out
">
  <span className="inline-block text-xs uppercase tracking-widest text-gray-500 bg-gray-100 px-2 py-1 group-hover:-translate-y-2 group-hover:bg-[#ff3366] group-hover:text-white transition-all duration-300">Featured</span>
  <h3 className="text-3xl font-bold mt-4 mb-4 group-hover:translate-x-2 transition-transform duration-300 delay-75">Breaking the Grid</h3>
  <p className="text-gray-600 group-hover:translate-x-1 transition-transform duration-300 delay-100">Asymmetry creates visual tension and dynamic spatial interest.</p>
</div>
```

### 输入框

带偏移标签的输入框

```jsx
<div className="relative">
  <label className="
    absolute -top-3 left-4
    bg-white px-2
    text-xs uppercase tracking-widest
    text-[#0f0f0f]
  ">Email</label>
  <input
    type="email"
    className="
      w-full px-4 py-4
      border-2 border-[#0f0f0f]
      bg-transparent
      focus:border-[#ff3366]
      focus:shadow-[4px_4px_0px_#ff3366]
      focus:outline-none
      transition-all duration-200 ease-out
    "
    placeholder="your@email.com"
  />
</div>
```

### 非对称导航

偏移效果的导航栏

```jsx
<nav className="
  flex items-center justify-between
  px-8 py-6
  border-b-2 border-[#0f0f0f]
">
  <span className="text-2xl font-bold tracking-tighter">ASYMM.</span>
  <div className="flex gap-8">
    <a href="#" className="uppercase tracking-widest text-sm hover:text-[#ff3366] hover:-translate-y-1 transition-all duration-200">Work</a>
    <a href="#" className="uppercase tracking-widest text-sm hover:text-[#ff3366] hover:-translate-y-1 transition-all duration-200">About</a>
    <a href="#" className="uppercase tracking-widest text-sm hover:text-[#ff3366] hover:-translate-y-1 transition-all duration-200">Contact</a>
  </div>
</nav>
```

### 非对称 Hero

打破对称的主视觉区域

```jsx
<div className="
  grid grid-cols-12
  min-h-[80vh]
  relative
">
  <div className="col-span-8 bg-[#0f0f0f] p-16 flex flex-col justify-end">
    <h1 className="text-8xl font-bold text-white leading-none">
      CREATIVE<br/>TENSION
    </h1>
  </div>
  <div className="col-span-4 bg-[#ff3366] p-8 flex items-center">
    <p className="text-white text-xl">Breaking symmetry to create visual interest</p>
  </div>
  <div className="absolute bottom-16 left-1/2 -translate-x-1/2 bg-[#ffcc00] p-6 z-20 hover:-translate-y-2 hover:shadow-[6px_6px_0px_#0f0f0f] transition-all duration-200">
    <span className="text-sm uppercase tracking-widest font-bold">Scroll to explore</span>
  </div>
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#0f0f0f]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-[4px_4px_0px_#0f0f0f]",
    "lg": "shadow-[8px_8px_0px_#ff3366]",
    "none": "shadow-none",
    "hover": "hover:shadow-[4px_4px_0px_#ff3366]",
    "focus": "focus:shadow-[4px_4px_0px_#00d4ff]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "active": "active:scale-95",
    "hoverOpacity": "hover:opacity-100"
  },
  "typography": {
    "heading": "font-bold tracking-tight",
    "body": "font-sans",
    "mono": "font-mono uppercase tracking-widest",
    "sizes": {
      "hero": "text-7xl md:text-9xl",
      "h1": "text-5xl md:text-7xl",
      "h2": "text-3xl md:text-5xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-base",
      "small": "text-xs uppercase tracking-widest"
    }
  },
  "spacing": {
    "section": "py-16 md:py-24",
    "container": "px-6 md:px-12",
    "card": "p-6 md:p-10",
    "gap": {
      "sm": "gap-2",
      "md": "gap-4",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-[#0f0f0f]",
      "accent": [
        "bg-[#ff3366]",
        "bg-[#00d4ff]",
        "bg-[#ffcc00]"
      ]
    },
    "text": {
      "primary": "text-[#0f0f0f]",
      "secondary": "text-white",
      "muted": "text-gray-500"
    },
    "button": {
      "primary": "bg-[#0f0f0f] text-white",
      "secondary": "bg-white text-[#0f0f0f] border-2 border-[#0f0f0f]",
      "danger": "bg-[#ff3366] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "shadow-xl"
    ],
    "patterns": [
      "^rounded-(?:lg|xl|2xl|full)",
      "^shadow-(?:sm|md|lg|xl)"
    ],
    "reasons": {
      "rounded-lg": "Asymmetric Grid uses sharp edges only",
      "shadow-sm": "Asymmetric Grid uses offset shadows, not soft shadows"
    }
  },
  "required": {
    "button": [
      "font-bold",
      "uppercase",
      "tracking-widest"
    ],
    "card": [
      "border-2",
      "border-[#0f0f0f]"
    ],
    "input": [
      "border-2",
      "border-[#0f0f0f]"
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
    "description": "Dynamic offset button with sharp edges and hover displacement",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-bold",
        "uppercase",
        "tracking-widest",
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
            "classes": "px-4 py-2 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-3 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-4 text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "primary": {
        "id": "primary",
        "label": "Primary",
        "labelZh": "主要",
        "classes": [
          "bg-[#0f0f0f] text-white",
          "hover:-translate-x-1 hover:-translate-y-1",
          "hover:shadow-[4px_4px_0px_#ff3366]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-white text-[#0f0f0f]",
          "border-2 border-[#0f0f0f]",
          "hover:-translate-x-1 hover:-translate-y-1",
          "hover:shadow-[4px_4px_0px_#0f0f0f]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#ff3366] text-white",
          "hover:-translate-x-1 hover:-translate-y-1",
          "hover:shadow-[4px_4px_0px_#0f0f0f]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Explore",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:-translate-x-1",
        "hover:-translate-y-1"
      ],
      "active": [
        "active:translate-x-0 active:translate-y-0 active:shadow-none"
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
    "description": "Irregular card with rotation and overlap capability",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-white",
        "border-2 border-[#0f0f0f]",
        "transition-transform duration-300"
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
            "classes": "p-6 md:p-8"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-8 md:p-10"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-10 md:p-12"
          }
        ],
        "default": "md"
      },
      {
        "id": "rotation",
        "label": "Rotation",
        "labelZh": "旋转",
        "type": "select",
        "options": [
          {
            "value": "none",
            "label": "None",
            "labelZh": "无",
            "classes": ""
          },
          {
            "value": "slight-left",
            "label": "Slight Left",
            "labelZh": "左倾",
            "classes": "-rotate-1"
          },
          {
            "value": "slight-right",
            "label": "Slight Right",
            "labelZh": "右倾",
            "classes": "rotate-1"
          },
          {
            "value": "left",
            "label": "Left",
            "labelZh": "大左倾",
            "classes": "-rotate-2"
          },
          {
            "value": "right",
            "label": "Right",
            "labelZh": "大右倾",
            "classes": "rotate-2"
          }
        ],
        "default": "slight-left"
      },
      {
        "id": "zIndex",
        "label": "Layer",
        "labelZh": "层级",
        "type": "select",
        "options": [
          {
            "value": "back",
            "label": "Back",
            "labelZh": "后层",
            "classes": "z-0"
          },
          {
            "value": "middle",
            "label": "Middle",
            "labelZh": "中层",
            "classes": "z-10"
          },
          {
            "value": "front",
            "label": "Front",
            "labelZh": "前层",
            "classes": "z-20"
          }
        ],
        "default": "middle"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "bg-white"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#0f0f0f] text-white border-white"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#ff3366] text-white border-[#0f0f0f]"
        ]
      }
    },
    "slots": [
      {
        "id": "eyebrow",
        "label": "Eyebrow",
        "labelZh": "眉标",
        "required": false,
        "type": "text"
      },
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
        "hover:rotate-0"
      ],
      "active": [],
      "disabled": [
        "opacity-50"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Sharp-edged input with offset focus styling",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-transparent",
        "border-2 border-[#0f0f0f]",
        "text-[#0f0f0f]",
        "placeholder:text-gray-400",
        "focus:outline-none",
        "focus:border-[#ff3366]",
        "transition-colors duration-200"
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
            "classes": "px-3 py-3 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-4 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-5 text-lg"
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
      "inverted": {
        "id": "inverted",
        "label": "Inverted",
        "labelZh": "反色",
        "classes": [
          "bg-[#0f0f0f] text-white border-white",
          "placeholder:text-white/40",
          "focus:border-[#00d4ff]"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "your@email.com",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:shadow-[4px_4px_0px_#00d4ff]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "section": {
    "id": "section",
    "name": "Grid Section",
    "nameZh": "网格区块",
    "description": "Asymmetric grid section with unequal columns",
    "skeleton": {
      "element": "section",
      "baseClasses": [
        "grid grid-cols-12",
        "gap-4",
        "min-h-screen",
        "p-8"
      ]
    },
    "parameters": [
      {
        "id": "split",
        "label": "Column Split",
        "labelZh": "列分割",
        "type": "select",
        "options": [
          {
            "value": "5-7",
            "label": "5/7 Split",
            "labelZh": "5/7 分割",
            "classes": ""
          },
          {
            "value": "4-8",
            "label": "4/8 Split",
            "labelZh": "4/8 分割",
            "classes": ""
          },
          {
            "value": "3-9",
            "label": "3/9 Split",
            "labelZh": "3/9 分割",
            "classes": ""
          },
          {
            "value": "7-5",
            "label": "7/5 Split",
            "labelZh": "7/5 分割",
            "classes": ""
          },
          {
            "value": "8-4",
            "label": "8/4 Split",
            "labelZh": "8/4 分割",
            "classes": ""
          }
        ],
        "default": "5-7"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "bg-white"
        ]
      },
      "inverted": {
        "id": "inverted",
        "label": "Inverted",
        "labelZh": "反转",
        "classes": [
          "bg-[#0f0f0f]"
        ]
      }
    },
    "slots": [
      {
        "id": "left",
        "label": "Left Column",
        "labelZh": "左列",
        "required": true,
        "type": "element"
      },
      {
        "id": "right",
        "label": "Right Column",
        "labelZh": "右列",
        "required": true,
        "type": "element"
      }
    ],
    "states": {
      "hover": [],
      "active": [],
      "disabled": []
    }
  },
  "nav": {
    "id": "nav",
    "name": "Navigation",
    "nameZh": "导航",
    "description": "Sharp-edged navigation with offset hover effects",
    "skeleton": {
      "element": "nav",
      "baseClasses": [
        "flex items-center justify-between",
        "px-8",
        "border-b-2 border-[#0f0f0f]"
      ]
    },
    "parameters": [
      {
        "id": "density",
        "label": "Density",
        "labelZh": "密度",
        "type": "select",
        "options": [
          {
            "value": "compact",
            "label": "Compact",
            "labelZh": "紧凑",
            "classes": "py-4"
          },
          {
            "value": "comfortable",
            "label": "Comfortable",
            "labelZh": "舒适",
            "classes": "py-6"
          },
          {
            "value": "spacious",
            "label": "Spacious",
            "labelZh": "宽松",
            "classes": "py-8"
          }
        ],
        "default": "comfortable"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "bg-white"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#0f0f0f] text-white border-white"
        ]
      }
    },
    "slots": [
      {
        "id": "logo",
        "label": "Logo",
        "labelZh": "标志",
        "required": true,
        "type": "text"
      },
      {
        "id": "links",
        "label": "Links",
        "labelZh": "链接",
        "required": true,
        "type": "element"
      }
    ],
    "states": {
      "hover": [],
      "active": [],
      "disabled": []
    }
  }
}
```

## 示例提示词

### SaaS 着陆页

生成 非对称网格风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Asymmetric Grid style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 非对称网格风格的作品集页面

```
Create a portfolio showcase page using Asymmetric Grid style with project grid, about section, contact form, and consistent visual language.
```

