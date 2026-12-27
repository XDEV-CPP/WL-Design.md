# 瑞士海报风 (Swiss Poster)

**Slug**: `swiss-poster`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 海报, 大字体, 网格, 实验排版, 国际主义, 12列网格, 色块, modern, contemporary, sleek

---

## 简介

大胆排版、网格对齐、原色色块和实验性布局。源于瑞士国际主义海报设计传统，以超大字体和强烈的视觉层次构建信息传达。与 swiss-style 的区别在于更注重海报级别的实验性大排版。

## 设计理念

Swiss Poster 风格源于瑞士国际主义设计运动的海报传统，追求极致的排版表现力。

核心理念：
- 超大排版：使用极端大小的字体创造视觉冲击（160px 标题 vs 10px 标签）
- 12列网格系统：所有内容严格对齐到 grid-cols-12，使用非对称分栏
- 原色色块：黑白为主，红蓝黄作为大面积色块强调
- 边框分隔：使用 border-2 border-[#000000] 分隔区域，不使用阴影或间距
- 零间距：gap-0 让元素边缘紧贴，以边框线作为视觉分隔
- 无装饰：没有圆角、阴影、渐变、模糊，只有纯色和线条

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
  - Accent 2: `#0057b8`
  - Accent 3: `#ffcc00`
  - Accent 4: `#6c3b00`

## ✅ 应该做的 (Do's)

- 使用超大号无衬线粗体字（font-sans font-black）
- 严格遵循 12 列网格对齐（grid-cols-12）
- 使用黑白为主色调
- 使用原色（红 #ff0000、蓝 #0057b8、黄 #ffcc00）作为色块强调
- 保持直角边缘（rounded-none）
- 文字全部大写（uppercase tracking-widest）
- 使用 border-2 border-[#000000] 分隔区域
- 使用 gap-0 让元素紧贴
- 使用非对称布局（如 3/9、8/4 分栏）
- Absolute Objectivity: zero translate, scale, or shadow on any element — Swiss Poster communicates through color and typography alone, motion is noise
- Snap Transitions: all interactions use `transition-none` — color changes are instantaneous hard cuts, like ink stamped onto paper
- Color Block Invasion: hover replaces background with solid black `hover:bg-[#000000]` and text inverts to white `hover:text-[#ffffff]` — the color block takes over the entire element
- Typographic Highlighting: year/label element switches to `group-hover:text-[#ff0000] transition-none` on hover — the red typographic accent activates like a stamp

## ❌ 不应该做的 (Don'ts)

- 禁止使用装饰性字体或等宽字体
- 禁止使用超过 rounded-sm 的圆角
- 禁止使用渐变
- 禁止使用虚线边框（border-dashed）
- 禁止使用元素间距（gap-4 等），用 gap-0 + 边框
- 禁止使用任何 `translate`、`scale` 或 `rotate` 动画（Absolute Objectivity — Swiss Poster 用色彩和排版传达，不用运动）
- 禁止使用 `active:scale-[0.98]` 或任何 scale（海报不会因为被触碰而缩放）
- 禁止使用 `transition-all duration-*` 中任何非零延迟（必须 `transition-none` — 印刷颜色切换是瞬时的）
- 禁止 hover 只改变文字颜色而不改变背景（Color Block Invasion 要求整块颜色翻转，不只是文字变色）

## AI 开发规则

```
你是一位专精于瑞士海报风格（Swiss Poster）的前端开发专家。生成的所有代码都必须严格遵循以下规范：

## 绝对禁止

- 禁止使用装饰性字体或等宽字体
- 禁止使用超过 rounded-sm 的圆角
- 禁止使用渐变
- 禁止使用虚线边框（border-dashed）
- 禁止使用元素间距（gap-4 等），用 gap-0 + 边框
- 禁止使用任何 `translate`、`scale` 或 `rotate` 动画（Absolute Objectivity — Swiss Poster 用色彩和排版传达，不用运动）
- 禁止使用 `active:scale-[0.98]` 或任何 scale（海报不会因为被触碰而缩放）
- 禁止使用 `transition-all duration-*` 中任何非零延迟（必须 `transition-none` — 印刷颜色切换是瞬时的）
- 禁止 hover 只改变文字颜色而不改变背景（Color Block Invasion 要求整块颜色翻转，不只是文字变色）

## 必须遵守

- 使用超大号无衬线粗体字（font-sans font-black）
- 严格遵循 12 列网格对齐（grid-cols-12）
- 使用黑白为主色调
- 使用原色（红 #ff0000、蓝 #0057b8、黄 #ffcc00）作为色块强调
- 保持直角边缘（rounded-none）
- 文字全部大写（uppercase tracking-widest）
- 使用 border-2 border-[#000000] 分隔区域
- 使用 gap-0 让元素紧贴
- 使用非对称布局（如 3/9、8/4 分栏）
- Absolute Objectivity: zero translate, scale, or shadow on any element — Swiss Poster communicates through color and typography alone, motion is noise
- Snap Transitions: all interactions use `transition-none` — color changes are instantaneous hard cuts, like ink stamped onto paper
- Color Block Invasion: hover replaces background with solid black `hover:bg-[#000000]` and text inverts to white `hover:text-[#ffffff]` — the color block takes over the entire element
- Typographic Highlighting: year/label element switches to `group-hover:text-[#ff0000] transition-none` on hover — the red typographic accent activates like a stamp

## 配色方案

主色：
- 黑色：#000000（文字、边框、背景）
- 白色：#ffffff（背景）
- 红色：#ff0000（色块、hover 状态）
- 蓝色：#0057b8（色块）
- 黄色：#ffcc00（色块）

## 特色元素

- 带可见结构线的 12 列网格系统
- 非对称分栏（不用 6/6，改用 3/9、8/4 等）
- 整块色块背景（整个区块使用红/蓝/黄）
- 可见的网格列标记
- 极端的字号对比（160px vs 10px）
- 边对边的按钮组（gap-0、border-l-0）
- 使用 writing-mode: vertical-lr 的竖排文字
- 用区块边框代替间距作视觉分隔

## 动效与交互规则

- 绝对客观（Absolute Objectivity）：任何可交互元素上都不允许出现 `translate`、`scale` 或 `shadow` 的变化。Swiss Poster 只靠色彩和排版传达信息——运动效果是干扰噪声，会削弱网格本身的权威感。
- 瞬切过渡（Snap Transitions）：所有状态变化都使用 `transition-none`——颜色翻转是瞬间完成的，就像油墨一次性盖印到纸上。禁止使用 `duration-100` 或任何带时长的过渡。
- 色块入侵（Color Block Invasion）：hover 时整个背景替换为纯黑 `hover:bg-[#000000]`，文字反转为 `hover:text-[#ffffff] transition-none`。色块必须完全接管元素——不允许局部填充，也不允许渐变。
- 字体高亮（Typographic Highlighting）：年份/分类标签在 hover 时切换为 `group-hover:text-[#ff0000] transition-none`——红色的排印强调像盖章一样瞬间激活，是黑白构图中唯一的色彩音符。
```

## 全局 CSS

```css
/* Swiss Poster Global Styles */

:root {
  --sp-black: #000000;
  --sp-white: #ffffff;
  --sp-red: #ff0000;
  --sp-blue: #0057b8;
  --sp-yellow: #ffcc00;
}

/* Structural grid overlay for development */
.sp-grid-overlay {
  background-image:
    linear-gradient(rgba(0, 0, 0, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 0, 0, 0.03) 1px, transparent 1px);
  background-size: calc(100% / 12) 100px;
}

/* Color block accents */
.sp-block-red { background-color: var(--sp-red); }
.sp-block-blue { background-color: var(--sp-blue); }
.sp-block-yellow { background-color: var(--sp-yellow); }

/* Tight tracking for poster headings */
.sp-tight { letter-spacing: -0.05em; }

/* Structural divider line */
.sp-divider {
  border-top: 2px solid var(--sp-black);
}

/* Vertical text for sidebar labels */
.sp-vertical-text {
  writing-mode: vertical-lr;
  transform: rotate(180deg);
  letter-spacing: 0.5em;
}

/* Asymmetric grid helper - 3/9 split */
.sp-grid-3-9 {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
}
.sp-grid-3-9 > :first-child { grid-column: span 3; }
.sp-grid-3-9 > :last-child { grid-column: span 9; }

/* Edge-to-edge buttons */
.sp-button-group {
  display: flex;
  gap: 0;
}
.sp-button-group > * + * {
  border-left: 0;
}
@keyframes swiss-poster-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes swiss-poster-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.swiss-poster-card {
  position: relative;
  overflow: hidden;
}

.swiss-poster-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(0, 0, 0, 0.05), transparent);
  pointer-events: none;
}

.swiss-poster-card:hover::before {
  opacity: 1;
}

.swiss-poster-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 0, 0, 0.08);
}

.swiss-poster-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.swiss-poster-animate-in {
  animation: swiss-poster-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Swiss Poster 风格按钮，Color Block Invasion 整块颜色翻转 + Snap Transitions `transition-none` + active 反转为白底黑字

```jsx
<button className="
  px-8 py-3
  bg-[#000000] text-[#ffffff]
  font-sans font-black uppercase tracking-widest
  rounded-none
  border-2 border-[#000000]
  hover:bg-[#ff0000] hover:border-[#ff0000]
  active:bg-[#ffffff] active:text-[#000000] active:border-[#000000]
  transition-none
">
  ENTER
</button>
```

### 卡片

Swiss Poster 风格卡片，Color Block Invasion 整块黑色 + Typographic Highlighting 年份标签变红 + `transition-none` 瞬切

```jsx
<div className="group p-8 bg-[#ffffff] border-2 border-[#000000] rounded-none hover:bg-[#000000] transition-none cursor-pointer">
  <span className="text-xs font-sans font-black text-[#000000]/40 group-hover:text-[#ff0000] uppercase tracking-[0.3em] transition-none">
    2024
  </span>
  <h3 className="text-3xl font-sans font-black text-[#000000] group-hover:text-[#ffffff] uppercase tracking-tight mb-3 mt-2 transition-none">
    HELVETICA
  </h3>
  <div className="h-[2px] bg-[#000000] group-hover:bg-[#ff0000] transition-none mb-4" />
  <p className="text-[#000000]/60 group-hover:text-[#ffffff]/70 font-sans transition-none">
    Grid-aligned typographic content
  </p>
</div>
```

### 输入框

Swiss Poster 风格输入框 - 仅底部边框透明背景

```jsx
<input
  type="text"
  placeholder="TYPE HERE"
  className="
    w-full px-0 py-3
    bg-transparent
    border-0 border-b-2 border-[#000000]
    rounded-none
    text-[#000000] placeholder-[#000000]/20
    font-sans font-bold text-lg
    focus:border-[#ff0000]
    focus:outline-none
    transition-all duration-100
  "
/>
```

### Hero 区块

Swiss Poster 风格 Hero - 非对称分栏超大排版

```jsx
<section className="border-b-2 border-[#000000]">
  <div className="grid grid-cols-12">
    <div className="col-span-12 md:col-span-8 px-6 md:px-12 pt-8 pb-12 md:border-r-2 border-[#000000]">
      <h1 className="text-[80px] md:text-[120px] lg:text-[160px] font-sans font-black text-[#000000] uppercase leading-[0.85] tracking-tighter">
        SWISS
      </h1>
      <h2 className="text-[50px] md:text-[80px] lg:text-[100px] font-sans font-black text-[#000000] uppercase leading-[0.85] tracking-tighter -mt-2">
        POSTER
      </h2>
      <p className="text-xs font-sans text-[#000000]/50 leading-relaxed uppercase tracking-wider mt-8 max-w-md">
        Bold typography. Mathematical grid system. Asymmetric composition.
      </p>
      <div className="flex gap-0 mt-10">
        <button className="px-8 py-4 bg-[#000000] text-[#ffffff] font-sans font-black uppercase tracking-widest rounded-none border-2 border-[#000000] hover:bg-[#ff0000] hover:border-[#ff0000] transition-all duration-100 text-sm">
          EXPLORE
        </button>
        <button className="px-8 py-4 bg-transparent text-[#000000] font-sans font-black uppercase tracking-widest rounded-none border-2 border-[#000000] border-l-0 hover:bg-[#000000] hover:text-[#ffffff] transition-all duration-100 text-sm">
          LEARN
        </button>
      </div>
    </div>
    <div className="hidden md:flex col-span-4 bg-[#ff0000] items-center justify-center min-h-[400px] relative">
      <span className="font-sans font-black text-[#ffffff] text-sm uppercase tracking-[0.5em] [writing-mode:vertical-lr] rotate-180">
        INTERNATIONAL STYLE
      </span>
    </div>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#000000]",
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
    "transition": "transition-all duration-100 ease-out",
    "active": "active:scale-[0.98]",
    "hoverTranslate": "hover:-translate-y-0.5"
  },
  "typography": {
    "heading": "font-sans font-black uppercase tracking-tighter",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-6xl md:text-[10rem] lg:text-[12rem]",
      "h1": "text-5xl md:text-7xl lg:text-8xl",
      "h2": "text-3xl md:text-5xl lg:text-6xl",
      "h3": "text-xl md:text-2xl lg:text-3xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-0",
    "container": "px-0",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-0",
      "md": "gap-0",
      "lg": "gap-0"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#ffffff]",
      "secondary": "bg-[#f5f5f5]",
      "accent": [
        "bg-[#ff0000]",
        "bg-[#0057b8]",
        "bg-[#ffcc00]"
      ]
    },
    "text": {
      "primary": "text-[#000000]",
      "secondary": "text-[#000000]/70",
      "muted": "text-[#000000]/30"
    },
    "button": {
      "primary": "bg-[#000000] text-[#ffffff]",
      "secondary": "bg-[#ff0000] text-[#ffffff]",
      "danger": "bg-[#ff0000] text-[#ffffff]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-md",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "bg-gradient-to-r",
      "bg-gradient-to-b",
      "bg-gradient-to-br",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "backdrop-blur",
      "backdrop-blur-sm",
      "font-serif",
      "font-mono",
      "border-dashed",
      "gap-4",
      "gap-6",
      "gap-8"
    ],
    "patterns": [
      "^rounded-(?:md|lg|xl|2xl|full)$",
      "^bg-gradient-",
      "^shadow-(?:sm|md|lg|xl|2xl)$",
      "^backdrop-blur",
      "^font-serif$",
      "^font-mono$"
    ],
    "reasons": {
      "rounded-lg": "Swiss Poster uses sharp edges only (rounded-none) - geometric precision",
      "bg-gradient-to-r": "Swiss Poster uses flat solid color blocks only, no gradients",
      "shadow-md": "Swiss Poster does not use shadows at all - relies on borders and color blocks for hierarchy",
      "backdrop-blur": "Swiss Poster is clean and opaque, no blur or glass effects",
      "font-serif": "Swiss Poster uses sans-serif only (Helvetica/Akzidenz-Grotesk tradition)",
      "font-mono": "Swiss Poster uses sans-serif only - monospace breaks the typographic tradition",
      "border-dashed": "Swiss Poster uses solid borders only - dashed lines break the clean grid aesthetic",
      "gap-4": "Swiss Poster uses gap-0 - elements butt against each other with borders as separators"
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "font-sans",
      "font-black",
      "uppercase",
      "tracking-widest",
      "border-2",
      "transition-all",
      "duration-100",
      "ease-out"
    ],
    "card": [
      "rounded-none",
      "bg-[#ffffff]",
      "border-2",
      "border-[#000000]"
    ],
    "input": [
      "rounded-none",
      "border-0",
      "border-b-2",
      "border-[#000000]",
      "bg-transparent",
      "font-sans",
      "font-bold",
      "focus:outline-none",
      "focus:border-[#ff0000]"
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
    "description": "Bold typographic button with sharp edges, no shadows, and edge-to-edge gap-0 placement",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-black",
        "uppercase",
        "tracking-widest",
        "rounded-none",
        "transition-all duration-100 ease-out"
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
            "classes": "px-4 py-2 text-[10px]"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5 md:px-8 md:py-3 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-3 md:px-10 md:py-4 text-base"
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
        "label": "Black",
        "labelZh": "黑色",
        "classes": [
          "bg-[#000000] text-[#ffffff]",
          "border-2 border-[#000000]"
        ]
      },
      "red": {
        "id": "red",
        "label": "Red",
        "labelZh": "红色",
        "classes": [
          "bg-[#ff0000] text-[#ffffff]",
          "border-2 border-[#ff0000]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "bg-[#0057b8] text-[#ffffff]",
          "border-2 border-[#0057b8]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow",
        "labelZh": "黄色",
        "classes": [
          "bg-[#ffcc00] text-[#000000]",
          "border-2 border-[#ffcc00]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#000000]",
          "border-2 border-[#000000]"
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
        "default": "ENTER",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#ff0000] hover:text-[#ffffff]",
        "hover:border-[#ff0000]"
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
    "description": "Grid-aligned card with bold borders, no shadows, and color block hover states",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#ffffff]",
        "rounded-none",
        "border-2 border-[#000000]",
        "transition-all duration-100 ease-out"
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
            "classes": "p-4 md:p-6"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-6 md:p-8"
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
      "black": {
        "id": "black",
        "label": "Black Block",
        "labelZh": "黑色色块",
        "classes": [
          "bg-[#000000] text-[#ffffff]",
          "border-[#000000]"
        ]
      },
      "red": {
        "id": "red",
        "label": "Red Block",
        "labelZh": "红色色块",
        "classes": [
          "bg-[#ff0000] text-[#ffffff]",
          "border-[#ff0000]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue Block",
        "labelZh": "蓝色色块",
        "classes": [
          "bg-[#0057b8] text-[#ffffff]",
          "border-[#0057b8]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "HELVETICA",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Grid-aligned typographic content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#ff0000] hover:text-[#ffffff]",
        "hover:border-[#ff0000]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Bottom-border-only input with bold sans-serif and transparent background",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-none",
        "border-0 border-b-2 border-[#000000]",
        "bg-transparent",
        "text-[#000000]",
        "placeholder:text-[#000000]/20",
        "font-sans font-bold",
        "focus:outline-none",
        "transition-all duration-100 ease-out"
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
            "classes": "px-0 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-0 py-2 md:py-3 text-sm md:text-lg"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-0 py-3 md:py-4 text-lg md:text-xl"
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
      "red": {
        "id": "red",
        "label": "Red Accent",
        "labelZh": "红色",
        "classes": [
          "border-[#ff0000]",
          "placeholder:text-[#ff0000]/20"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "TYPE HERE",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#ff0000]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 瑞士海报着陆页

12列网格非对称布局的海报风格着陆页

```
Use Swiss Poster style to create a landing page:
1. Background: white with visible 12-column structural grid
2. Title: extremely large (160px) black sans-serif, uppercase, tight tracking
3. Layout: asymmetric grid-cols-12 splits (8/4, 3/9), never symmetric
4. Cards: border-only, no shadows, color block hover states
5. Buttons: edge-to-edge gap-0, joined with border-l-0
6. Color blocks: large red/blue/yellow sections as accents
7. Section dividers: border-2 border-[#000000], no spacing
8. Overall bold, grid-based, mathematical typographic poster aesthetic
```

### SaaS 着陆页

生成 瑞士海报风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Swiss Poster style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 瑞士海报风风格的作品集页面

```
Create a portfolio showcase page using Swiss Poster style with project grid, about section, contact form, and consistent visual language.
```

