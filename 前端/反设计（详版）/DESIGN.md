# 反设计 (Anti-Design)

**Slug**: `anti-design`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: brutalism, anti-design, raw, experimental, bold, punk, rebellious, expressive, vibrant, 表现力

---

## 简介

故意打破传统UI规范的粗野主义实验风格，极粗边框、高饱和色彩与不规则排版

## 设计理念

Anti-Design deliberately breaks every UI convention. Where traditional design seeks harmony, Anti-Design seeks visual conflict.

Core principles:
- Ultra-thick black borders (4-8px) on every element
- Sharp corners only (border-radius: 0) - nothing is ever rounded
- High-saturation primary colors: red, blue, yellow, magenta, cyan, green
- Rotated text and elements at odd angles (-3deg to 5deg)
- Dramatically mixed font sizes within the same section
- Asymmetric, uneven borders (thicker on right/bottom)
- Intentional visual conflict between adjacent elements
- Hard offset shadows only - no soft shadows ever

## 配色方案

- **主色 (Primary)**: `#000000`
- **次色 (Secondary)**: `#FFFFFF`
- **强调色 (Accent)**:
  - Accent 1: `#FF0000`
  - Accent 2: `#0000FF`
  - Accent 3: `#FFFF00`
  - Accent 4: `#FF00FF`
  - Accent 5: `#00FFFF`
  - Accent 6: `#00FF00`

## ✅ 应该做的 (Do's)

- Use ultra-thick black borders (4-8px) on everything
- Use sharp corners only (border-radius: 0)
- Apply high-saturation primary colors (red, blue, yellow, magenta)
- Rotate text and elements at odd angles (-3deg to 5deg)
- Mix font sizes dramatically within the same section
- Use asymmetric, uneven borders (thicker on right/bottom)
- Create intentional visual conflict between adjacent elements
- Use hard offset shadows only (e.g., shadow-[8px_8px_0_#000])
- Use font-black weight and uppercase for emphasis
- Use aggressive hover states with abrupt color flips and border jumps
- Break alignment on interaction using translate/rotate/size shifts
- Prefer transition-none or linear timing for raw feedback

## ❌ 不应该做的 (Don'ts)

- Don't use rounded corners of any kind
- Don't use subtle or muted colors
- Don't use consistent spacing or alignment
- Don't use drop shadows or soft shadows
- Don't use gradients (flat colors only)
- Don't make things pretty or harmonious
- Don't use backdrop-blur or translucency
- Don't use smooth polished easing (ease-in-out, spring, bounce)

## AI 开发规则

```
你是一位 Anti-Design（反设计）风格的前端开发专家。所有生成的代码都必须严格遵守以下约束：

## 绝对禁止

- Don't use rounded corners of any kind
- Don't use subtle or muted colors
- Don't use consistent spacing or alignment
- Don't use drop shadows or soft shadows
- Don't use gradients (flat colors only)
- Don't make things pretty or harmonious
- Don't use backdrop-blur or translucency
- Don't use smooth polished easing (ease-in-out, spring, bounce)

## 必须遵守

- Use ultra-thick black borders (4-8px) on everything
- Use sharp corners only (border-radius: 0)
- Apply high-saturation primary colors (red, blue, yellow, magenta)
- Rotate text and elements at odd angles (-3deg to 5deg)
- Mix font sizes dramatically within the same section
- Use asymmetric, uneven borders (thicker on right/bottom)
- Create intentional visual conflict between adjacent elements
- Use hard offset shadows only (e.g., shadow-[8px_8px_0_#000])
- Use font-black weight and uppercase for emphasis
- Use aggressive hover states with abrupt color flips and border jumps
- Break alignment on interaction using translate/rotate/size shifts
- Prefer transition-none or linear timing for raw feedback

## 动效与交互规则

- 只使用强烈的 hover 效果：色彩碰撞式突变、边框粗细跳变、生硬的偏移
- 鼓励交互时布局"损坏"：hover/focus 时对齐可以刻意失效
- 零打磨：使用 transition-none 或近乎零时长的 linear，禁止平滑缓动曲线
- focus 状态应比默认状态更"响亮"（更粗的边框、更强的阴影、旋转/位移）

## 配色方案

主色：
- 纯黑：#000000（边框、文字、阴影）
- 纯白：#FFFFFF（背景）
- 红色：#FF0000（主强调色、按钮）
- 蓝色：#0000FF（次强调色、focus 状态）
- 黄色：#FFFF00（区块背景、高亮）
- 品红：#FF00FF（强调色）
- 青色：#00FFFF（强调色）
- 绿色：#00FF00（强调色）

## 特色元素

- 每个元素都使用超粗边框
- 无模糊的硬偏移阴影
- 旋转/倾斜元素制造视觉冲突
- 大幅混搭字号
- 非对称边框宽度
- 交替使用高饱和区块背景
```

## 全局 CSS

```css
/* Anti-Design Global Styles */

:root {
  --anti-black: #000000;
  --anti-white: #FFFFFF;
  --anti-red: #FF0000;
  --anti-blue: #0000FF;
  --anti-yellow: #FFFF00;
  --anti-magenta: #FF00FF;
  --anti-cyan: #00FFFF;
  --anti-green: #00FF00;
}

@keyframes anti-shake {
  0%, 100% { transform: rotate(0deg); }
  25% { transform: rotate(-1deg); }
  75% { transform: rotate(1deg); }
}

@keyframes anti-blink {
  0%, 49% { opacity: 1; }
  50%, 100% { opacity: 0; }
}

@keyframes anti-marquee {
  0% { transform: translateX(100%); }
  100% { transform: translateX(-100%); }
}

/* Thick asymmetric borders */
.anti-border-asymmetric {
  border-right-width: 6px;
  border-bottom-width: 6px;
  border-left-width: 4px;
  border-top-width: 4px;
}
.anti-design-card {
  position: relative;
  overflow: hidden;
}

.anti-design-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(0, 0, 0, 0.05), transparent);
  pointer-events: none;
}

.anti-design-card:hover::before {
  opacity: 1;
}

.anti-design-gradient {
  background: linear-gradient(135deg, #000000, #FF0000);
}

.anti-design-gradient-text {
  background: linear-gradient(135deg, #000000, #FF0000);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.anti-design-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 0, 0, 0.08);
}

.anti-design-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.anti-design-animate-in {
  animation: anti-design-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Anti-Design 风格按钮 - 极粗黑边、硬偏移阴影、高饱和色

```jsx
<button className="
  px-6 py-3
  bg-[#FF0000] text-white
  font-black text-xl uppercase
  border-4 border-black
  rounded-none
  shadow-[8px_8px_0_#000]
  hover:bg-[#0000FF] hover:text-[#FFFF00]
  hover:border-8 hover:shadow-[12px_12px_0_#000]
  hover:-translate-x-2 hover:rotate-3
  active:bg-[#FFFF00] active:text-black
  active:shadow-none active:translate-x-[8px] active:translate-y-[8px]
  transition-none
  cursor-help
">
  CLICK ME
</button>
```

### 卡片

Anti-Design 风格卡片 - 白底粗黑框硬偏移阴影

```jsx
<div className="
  bg-white
  border-4 border-black
  p-6
  rounded-none
  shadow-[8px_8px_0_#000]
  hover:bg-[#FFFF00]
  hover:border-8
  hover:shadow-[12px_12px_0_#000]
  hover:-translate-x-2 hover:-translate-y-2
  hover:rotate-1
  transition-none
">
  <h3 className="text-2xl font-black uppercase mb-2">CARD TITLE</h3>
  <p className="text-sm font-bold text-black/70">Raw brutalist content block</p>
</div>
```

### 输入框

Anti-Design 风格输入框 - 极粗黑边、蓝色聚焦态

```jsx
<input
  type="text"
  placeholder="TYPE HERE..."
  className="
    w-full px-4 py-3
    bg-white
    border-4 border-black
    rounded-none
    text-black font-black
    placeholder:text-gray-400
    focus:outline-none
    focus:bg-[#FFFF00]
    focus:border-8 focus:border-[#FF0000]
    focus:shadow-[16px_16px_0_#0000FF]
    focus:-translate-y-2 focus:rotate-1
    transition-none
  "
/>
```

### 导航栏

Anti-Design 风格导航 - 白底粗黑下边框

```jsx
<nav className="
  bg-white
  border-b-4 border-black
  px-6 py-4
  flex items-center justify-between
">
  <span className="font-black text-xl uppercase">ANTI-DESIGN</span>
  <div className="flex gap-4">
    <a className="font-black text-sm uppercase hover:text-[#FF0000]">LINK</a>
  </div>
</nav>
```

### Hero 区块

Anti-Design 风格 Hero - 黄色底、巨大倾斜黑色标题、粗边框

```jsx
<section className="
  bg-[#FFFF00]
  border-b-4 border-black
  py-20 px-6
">
  <h1 className="
    text-6xl md:text-9xl
    font-black uppercase
    text-black
    -rotate-2
  ">
    ANTI-DESIGN
  </h1>
  <p className="text-xl font-bold text-black/70 mt-4 max-w-xl">
    BREAK EVERY RULE. REJECT EVERY CONVENTION.
  </p>
</section>
```

### 页脚

Anti-Design 风格页脚 - 黑底白字粗上边框

```jsx
<footer className="
  bg-black text-white
  border-t-4 border-white
  px-6 py-8
">
  <p className="font-black text-sm uppercase">ANTI-DESIGN STUDIO</p>
</footer>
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
    "sm": "shadow-[4px_4px_0_#000]",
    "md": "shadow-[8px_8px_0_#000]",
    "lg": "shadow-[12px_12px_0_#000]",
    "none": "shadow-none",
    "hover": "hover:shadow-[12px_12px_0_#000]",
    "focus": "focus:shadow-[4px_4px_0_#0000FF]",
    "colored": {
      "red": "shadow-[8px_8px_0_#FF0000]",
      "blue": "shadow-[8px_8px_0_#0000FF]",
      "magenta": "shadow-[8px_8px_0_#FF00FF]",
      "green": "shadow-[8px_8px_0_#00FF00]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-100",
    "active": "active:translate-x-[2px] active:translate-y-[2px] active:shadow-[2px_2px_0_#000]",
    "hoverTranslate": "hover:-translate-x-1 hover:-translate-y-1"
  },
  "typography": {
    "heading": "font-black uppercase",
    "body": "font-bold text-sm",
    "mono": "font-mono font-bold",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-9xl",
      "h1": "text-4xl md:text-6xl",
      "h2": "text-3xl md:text-5xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-20 lg:py-28",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-6",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-[#FFFF00]",
      "accent": [
        "bg-[#FF0000]",
        "bg-[#0000FF]",
        "bg-[#FF00FF]",
        "bg-[#00FF00]"
      ]
    },
    "text": {
      "primary": "text-black",
      "secondary": "text-black/80",
      "muted": "text-gray-500"
    },
    "button": {
      "primary": "bg-[#FF0000] text-white",
      "secondary": "bg-[#FFFF00] text-black",
      "danger": "bg-black text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-sm",
      "rounded",
      "rounded-md",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "shadow-sm",
      "shadow",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "backdrop-blur",
      "backdrop-blur-sm",
      "backdrop-blur-md",
      "backdrop-blur-lg"
    ],
    "patterns": [
      "^rounded-(?!none)",
      "^shadow-(?!\\[|none)",
      "^bg-gradient-",
      "^backdrop-blur"
    ],
    "reasons": {
      "rounded-lg": "Anti-Design uses only sharp edges (rounded-none). Never round anything.",
      "shadow-lg": "Anti-Design uses hard offset shadows only (shadow-[Xpx_Xpx_0_#000]).",
      "bg-gradient-to-r": "Anti-Design uses flat high-saturation colors, no gradients.",
      "backdrop-blur": "Anti-Design rejects translucency. Use flat opaque colors."
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "border-4",
      "border-black",
      "font-black",
      "uppercase",
      "transition-all",
      "duration-100"
    ],
    "card": [
      "rounded-none",
      "border-4",
      "border-black",
      "bg-[#FFFF00]"
    ],
    "input": [
      "rounded-none",
      "border-4",
      "border-black",
      "font-black",
      "focus:outline-none",
      "focus:border-[#FF0000]"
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
    "description": "Intentionally chaotic button breaking design rules",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-mono",
        "font-black",
        "uppercase",
        "rounded-none",
        "transition-all duration-100"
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
          "bg-[#FF0000] text-white border-4 border-black"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow",
        "labelZh": "黄色",
        "classes": [
          "bg-[#FFFF00] text-black border-4 border-black"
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
        "default": "CLICK!!!",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:rotate-1 hover:scale-105"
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
    "description": "Mismatched chaotic card",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#FFFF00]",
        "border-4 border-black",
        "rounded-none",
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
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "ANTI DESIGN",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Rules are meant to be broken",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:-rotate-1"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Deliberately ugly input",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white",
        "border-4 border-black",
        "text-black",
        "placeholder:text-black/40",
        "focus:outline-none",
        "font-mono",
        "font-black",
        "rounded-none",
        "transition-all duration-100"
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
            "classes": "px-5 py-3 text-lg"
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
        "default": "TYPE HERE!!!",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:bg-[#FFFF00] focus:border-[#FF0000]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 反设计作品集页

极粗边框、冲突色彩的粗野主义作品集

```
Use Anti-Design style to create a portfolio page:
1. Yellow hero section with giant rotated black uppercase title
2. White cards with border-4 border-black and hard offset shadows
3. Each card has a different primary color accent strip
4. Mix font sizes dramatically - some text huge, some tiny
5. Rotate some elements slightly for visual chaos
6. No rounded corners anywhere - everything sharp
7. Footer: black background with white text and thick border
```

### 反设计活动海报

旋转文字和粗野排版的实验性活动页面

```
Use Anti-Design style to create an event poster page:
1. Alternating section backgrounds: yellow, red, blue, white
2. Giant uppercase titles with -rotate-2 to rotate-3
3. Deliberately misaligned text blocks
4. All borders 4-8px solid black
5. Hard offset shadows shadow-[8px_8px_0_#000]
6. Button row with each button a different primary color
7. Intentional visual conflict between adjacent sections
```

### 反设计产品页

打破一切UI规范的叛逆产品展示页

```
Use Anti-Design style to create a product page:
1. Hero: yellow background, massive tilted product name
2. Feature cards with different accent color tops (red, blue, magenta, green)
3. Rules section on blue #0000FF background with white text
4. Component showcase with buttons, inputs, all thick black borders
5. Color palette section showing flat color blocks
6. No subtle anything - maximum visual impact
```

