# 几何大胆风 (Geometric Bold)

**Slug**: `geometric-bold`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 几何, 大胆, 色块, 艺术, 创意, 设计, 先锋, expressive, bold, vibrant

---

## 简介

大胆的几何图形设计，强烈的形状对比、鲜明的色块、动态的构图。适合艺术展览、设计机构、创意品牌。

## 设计理念

Geometric Bold 风格受包豪斯和构成主义艺术的影响，通过简单但强烈的几何形状创造视觉冲击。

核心理念：
- 形状优先：几何形状是设计的核心语言
- 大胆对比：强烈的颜色和形状对比
- 动态平衡：通过不对称创造视觉张力
- 艺术表达：每个页面都是一件艺术品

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
  - Accent 2: `#0000ff`
  - Accent 3: `#ffff00`
  - Accent 4: `#6c3b00`

## ✅ 应该做的 (Do's)

- 使用纯色色块 bg-black, bg-white, bg-red-500, bg-blue-600
- 使用规则几何形状 circle, square, triangle
- 大胆使用超大字体 text-6xl, text-8xl, text-[10rem]
- 使用 absolute 定位创造重叠效果
- 边角使用 rounded-none 或 rounded-full
- 使用 rotate-* 旋转元素增加动态感
- 黑白为主，一到两种强调色

## ❌ 不应该做的 (Don'ts)

- 禁止使用渐变色
- 禁止使用柔和/低对比度的颜色
- 禁止使用阴影效果
- 禁止过多颜色（最多3-4种）
- 禁止对称/常规的布局

## AI 开发规则

```
STYLE: Geometric Bold
TYPE: Bold artistic design with strong shapes

## 必须遵守

- 使用纯色色块 bg-black, bg-white, bg-red-500, bg-blue-600
- 使用规则几何形状 circle, square, triangle
- 大胆使用超大字体 text-6xl, text-8xl, text-[10rem]
- 使用 absolute 定位创造重叠效果
- 边角使用 rounded-none 或 rounded-full
- 使用 rotate-* 旋转元素增加动态感
- 黑白为主，一到两种强调色

## 绝对禁止

- 禁止使用渐变色
- 禁止使用柔和/低对比度的颜色
- 禁止使用阴影效果
- 禁止过多颜色（最多3-4种）
- 禁止对称/常规的布局

COLOR RULES:
- Base: Black and White
- Accents: Primary colors (red, blue, yellow)
- Maximum 3-4 colors per design

TYPOGRAPHY:
- Headings: font-black uppercase
- Labels: text-xs tracking-[0.3em]
- Numbers: Often used as design elements

## Animation & Interaction Rules

- Blocky Impact: 交互使用纯色硬切与短位移反馈，避免柔和透明度过渡。
- Shape Snapping: 几何装饰在 hover 时可瞬时旋转/放大，形成结构突变感。
- Heavy Press: active 状态优先用位移与层级回弹表达按压，不依赖柔和缩放。
- Linear & Fast: 统一使用 duration-100 + ease-linear，拒绝弹簧感和慢速拖尾。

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
/* Geometric Bold Global Styles */
@layer base {
  body {
    @apply bg-white text-black antialiased;
  }

  h1, h2, h3 {
    @apply font-black uppercase tracking-tight;
  }

  ::selection {
    @apply bg-black text-white;
  }
}

/* Geometric shape utilities */
.shape-circle {
  @apply rounded-full;
}

.shape-square {
  @apply rounded-none aspect-square;
}
/* Geometric Bold Design Tokens */
:root {
  --geometric-bold-primary: #000000;
  --geometric-bold-secondary: #ffffff;
  --geometric-bold-accent: #ff0000;
  --geometric-bold-glow: rgba(0, 0, 0, 0.3);
}

@keyframes geometric-bold-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes geometric-bold-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.geometric-bold-card {
  position: relative;
  overflow: hidden;
}

.geometric-bold-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(0, 0, 0, 0.05), transparent);
  pointer-events: none;
}

.geometric-bold-card:hover::before {
  opacity: 1;
}

.geometric-bold-gradient {
  background: linear-gradient(135deg, #000000, #ff0000);
}

.geometric-bold-gradient-text {
  background: linear-gradient(135deg, #000000, #ff0000);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.geometric-bold-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 0, 0, 0.08);
}

.geometric-bold-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.geometric-bold-animate-in {
  animation: geometric-bold-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Geometric Bold 风格按钮，强调硬切换色块与几何碰撞反馈

```jsx
// Primary Button - Square
<button className="group relative px-8 py-4 bg-black text-white border-4 border-black font-bold uppercase tracking-widest transition-transform duration-100 ease-linear hover:bg-red-500 hover:-translate-x-1 hover:-translate-y-1 active:translate-x-1 active:translate-y-1">
  <span className="absolute inset-0 -z-10 translate-x-2 translate-y-2 bg-blue-600 transition-transform duration-100 ease-linear group-hover:translate-x-3 group-hover:translate-y-3 group-active:translate-x-1 group-active:translate-y-1" />
  <span className="relative">Explore</span>
</button>

// Circle Button
<button className="w-24 h-24 bg-blue-600 text-white rounded-full border-4 border-black font-bold uppercase text-xs tracking-widest transition-all duration-100 ease-linear hover:bg-black hover:text-white hover:scale-[1.08] active:scale-95">
  Click
</button>

// Outlined Button
<button className="px-8 py-4 bg-white text-black border-4 border-black font-bold uppercase tracking-widest transition-all duration-100 ease-linear hover:bg-black hover:text-white hover:translate-x-1 hover:-translate-y-1 active:translate-y-1 active:translate-x-1">
  View Work
</button>
```

### 卡片

Geometric Bold 风格卡片，强调形状突变与结构位移

```jsx
<div className="group relative bg-white border-4 border-black p-8 transition-all duration-100 ease-linear hover:bg-yellow-300 hover:-translate-x-2 hover:-translate-y-2">
  {/* Decorative shape */}
  <div className="absolute -top-6 -right-6 w-12 h-12 bg-red-500 rotate-45 border-4 border-black transition-all duration-100 ease-linear group-hover:scale-150 group-hover:rotate-90 group-hover:bg-blue-600" />

  <span className="inline-block text-xs font-bold uppercase tracking-[0.3em] bg-black text-white px-2 py-1 transition-colors duration-100 ease-linear group-hover:bg-red-500">01</span>
  <h3 className="text-4xl font-black uppercase mt-3 mb-4 leading-none">Project Name</h3>
  <p className="text-black/70 leading-relaxed">
    Bold geometric design with hard color cuts and shape-driven motion.
  </p>

  {/* Bottom accent bar */}
  <div className="absolute bottom-0 left-0 h-2 w-1/4 bg-black transition-all duration-100 ease-linear group-hover:w-full group-hover:bg-blue-600" />
</div>
```

### 输入框

Geometric Bold 风格的输入框

```jsx
<div className="space-y-2">
  <label className="block text-xs font-bold uppercase tracking-[0.3em]">Email</label>
  <input
    type="email"
    className="w-full px-4 py-4 bg-white border-4 border-black text-black font-medium placeholder:text-gray-600 focus:outline-none focus:bg-yellow-300 transition-colors duration-200"
    placeholder="YOUR@EMAIL.COM"
  />
</div>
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
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "shadow-none",
    "focus": "shadow-none",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-colors duration-200",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-105"
  },
  "typography": {
    "heading": "font-black uppercase tracking-tight",
    "body": "font-sans font-medium",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-6xl md:text-8xl lg:text-[10rem]",
      "h1": "text-4xl md:text-6xl",
      "h2": "text-3xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-24 lg:py-32",
    "container": "px-4 md:px-8 lg:px-12",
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
        "bg-red-500",
        "bg-blue-600",
        "bg-yellow-400"
      ]
    },
    "text": {
      "primary": "text-black",
      "secondary": "text-white",
      "muted": "text-gray-600"
    },
    "button": {
      "primary": "bg-black text-white",
      "secondary": "bg-white text-black border-4 border-black",
      "danger": "bg-red-500 text-white"
    }
  },
  "forbidden": {
    "classes": [
      "shadow-sm",
      "shadow",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "bg-gradient-to-r",
      "bg-gradient-to-b",
      "bg-gradient-to-l",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "text-gray-300",
      "text-gray-400",
      "bg-gray-100",
      "bg-gray-200",
      "opacity-50",
      "opacity-60",
      "opacity-70",
      "font-light",
      "font-normal",
      "font-thin"
    ],
    "patterns": [
      "^shadow-(?!none)",
      "^bg-gradient-",
      "^rounded-(?:sm|md|lg|xl|2xl|3xl)$",
      "^opacity-(?:[1-6]0)$",
      "^font-(?:light|thin|normal)$"
    ],
    "reasons": {
      "shadow-md": "Geometric Bold uses no shadows - pure flat shapes only",
      "bg-gradient-to-r": "Geometric Bold uses solid color blocks, no gradients",
      "rounded-lg": "Geometric Bold uses sharp corners (rounded-none) or full circles (rounded-full)",
      "opacity-50": "Geometric Bold uses full-opacity bold colors for maximum contrast",
      "font-light": "Geometric Bold uses heavy font weights (font-bold, font-black)"
    }
  },
  "required": {
    "button": [
      "font-bold",
      "uppercase",
      "tracking-widest",
      "transition-colors",
      "duration-200"
    ],
    "card": [
      "border-4",
      "border-black",
      "bg-white"
    ],
    "input": [
      "border-4",
      "border-black",
      "bg-white",
      "font-medium",
      "focus:outline-none",
      "focus:bg-yellow-300",
      "transition-colors",
      "duration-200",
      "focus:border-black"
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
    "description": "Bold button with thick borders, sharp corners, and high contrast",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-bold",
        "uppercase",
        "tracking-widest",
        "border-4 border-black",
        "rounded-none",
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
          "bg-black text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-white text-black"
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
        "hover:bg-red-500 hover:text-white hover:border-red-500"
      ],
      "active": [
        "active:bg-blue-600 active:border-blue-600 active:text-white"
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
    "description": "Bold card with thick border, sharp corners, and flat color blocks",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "border-4 border-black",
        "rounded-none",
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
          "shadow-none"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "border-red-600"
        ]
      },
      "inverted": {
        "id": "inverted",
        "label": "Inverted",
        "labelZh": "反色",
        "classes": [
          "bg-black text-white border-white"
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
        "hover:bg-yellow-300"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Bold input with thick border, sharp corners, and color focus",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white",
        "border-4 border-black",
        "rounded-none",
        "text-black",
        "font-medium",
        "placeholder:text-gray-600",
        "focus:outline-none",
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
            "classes": "px-3 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3.5 py-3 md:px-4 md:py-4 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-4 md:px-5 md:py-5 text-base md:text-lg"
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
      "offset": {
        "id": "offset",
        "label": "Offset Outline",
        "labelZh": "偏移描边",
        "classes": [
          "outline outline-4 outline-black outline-offset-4"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "TYPE HERE...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:bg-yellow-300",
        "focus:border-black"
      ],
      "disabled": [
        "grayscale cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 设计作品集

生成几何风设计机构作品集

```
Create a design agency portfolio using Geometric Bold style:
- Full-bleed hero with oversized typography
- Project grid with overlapping shapes
- About section with bold number accents
- Contact with geometric form fields
- Black/white base with red/blue accents
- Rotating/offset decorative shapes
- No shadows, no gradients
```

### SaaS 着陆页

生成 几何大胆风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Geometric Bold style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 几何大胆风风格的作品集页面

```
Create a portfolio showcase page using Geometric Bold style with project grid, about section, contact form, and consistent visual language.
```

