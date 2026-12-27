# 漫画风格 (Comic Style)

**Slug**: `comic-style`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 漫画, manga, 网点, 对话气泡, 分镜, 动作线, 墨线, expressive, bold, vibrant

---

## 简介

灵感源自漫画书和日式漫画的设计风格，浓重的墨线边框、网点填充、对话气泡、动作线和分镜面板布局，充满故事感和视觉冲击力。

## 设计理念

Comic Style 是一种源自漫画书和日式漫画的设计风格，通过浓重的墨线边框、半调网点、对话气泡和动态线条，将界面变成生动的漫画面板。

核心理念：
- 墨线感：使用粗重的黑色边框勾勒元素轮廓
- 网点效果：使用 halftone dots 模拟漫画印刷质感
- 动态感：通过速度线和动作线表达能量与运动
- 叙事性：每个区块都像漫画的一帧，讲述故事
- 情绪爆发：交互要像 POW! BAM! 一样夸张有力

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#1a1a1a`
- **次色 (Secondary)**: `#ffffff`
- **强调色 (Accent)**:
  - Accent 1: `#ff3333`
  - Accent 2: `#ffcc00`
  - Accent 3: `#3366ff`
  - Accent 4: `#33cc33`

## ✅ 应该做的 (Do's)

- 使用粗黑色边框 border-4 border-black 模拟墨线
- 使用硬边阴影 shadow-[4px_4px_0_#000] 模拟印刷偏移
- 使用对话气泡形状展示信息
- 使用半调网点作为背景纹理
- 文字使用大写粗体 uppercase font-black
- 按钮使用夸张的悬停效果
- hover 时 scale-110 + rotate(-3deg)，像漫画音效气泡弹出
- group-hover 时隐藏的 NEW! 标签从 scale-0 弹出 scale-100
- active 时阴影瞬间归零，制造墨水压迫感
- hover 时背景网点（radial-gradient）浮现（group-hover:opacity-20）

## ❌ 不应该做的 (Don'ts)

- 禁止使用过细的边框 border
- 禁止使用渐变作为主要视觉效果
- 禁止使用过于正式的排版
- 禁止缺少动态感和能量感
- 禁止使用圆角（rounded-lg, rounded-xl），对话气泡除外
- 禁止使用过长的 duration（最长 duration-100）

## AI 开发规则

```
你是一个 Comic Style 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用过细的边框 border
- 禁止使用渐变作为主要视觉效果
- 禁止使用过于正式的排版
- 禁止缺少动态感和能量感
- 禁止使用圆角（rounded-lg, rounded-xl），对话气泡除外
- 禁止使用过长的 duration（最长 duration-100）

## 必须遵守

- 使用粗黑色边框 border-4 border-black 模拟墨线
- 使用硬边阴影 shadow-[4px_4px_0_#000] 模拟印刷偏移
- 使用对话气泡形状展示信息
- 使用半调网点作为背景纹理
- 文字使用大写粗体 uppercase font-black
- 按钮使用夸张的悬停效果
- hover 时 scale-110 + rotate(-3deg)，像漫画音效气泡弹出
- group-hover 时隐藏的 NEW! 标签从 scale-0 弹出 scale-100
- active 时阴影瞬间归零，制造墨水压迫感
- hover 时背景网点（radial-gradient）浮现（group-hover:opacity-20）

## Animation & Interaction Rules

- Pop-Art Explosion: 悬停时元素夸张弹出（hover:scale-110 hover:-rotate-3），像漫画音效气泡 POW! BAM! 一样爆发。同时颜色翻转（如 hover:bg-[#ffcc00] hover:text-black）强化戏剧感。
- Halftone Reveal: 按钮/卡片内有隐藏的半调网点背景（radial-gradient），通过 group-hover:opacity-10 浮现（注意：必须用 group-hover 而非 hover，因为该层有 pointer-events-none）。
- Heavy Ink: 点击时（active）硬阴影瞬间归零（active:shadow-none），配合 active:translate-x-2 active:translate-y-2，产生强烈的墨水压迫感。
- Badge Pop: 卡片 group-hover 时，隐藏的 NEW! 标签从 scale-0 瞬间弹出到 scale-100（transition-transform duration-100）。
- Shadow Amplification: hover 时硬阴影从 8px 扩大到 16px，配合 -translate-y-2，强化漫画"翻页"的物理感。

## 配色

主色调：
- 黑色: #1a1a1a (墨线)
- 白色: #ffffff (面板背景)

强调色：
- 红色: #ff3333 (动作、CTA)
- 黄色: #ffcc00 (标签、高亮)
- 蓝色: #3366ff (信息、链接)
- 绿色: #33cc33 (成功)

## 特殊效果

半调网点：background-image: radial-gradient(circle, #000 1px, transparent 1px) + bg-[size:4px_4px]
对话气泡：border-4 border-black rounded-3xl + 三角尾部伪元素
动作线：repeating-linear-gradient
文字效果：[text-shadow:3px_3px_0_#ff3333,-3px_-3px_0_#3366ff]

## 自检

每次生成代码后检查：
1. 所有元素都有粗黑色边框 border-4
2. 使用硬边阴影而非柔和阴影
3. 文字大写加粗
4. 按钮 hover 有 scale-110 + rotate(-3deg) 爆发感
5. 按钮 active 有 shadow-none 瞬间归零
6. 卡片内有 group-hover 触发的隐藏元素
```

## 全局 CSS

```css
/* Comic Style 全局样式 */

:root {
  --comic-black: #1a1a1a;
  --comic-white: #ffffff;
  --comic-red: #ff3333;
  --comic-yellow: #ffcc00;
  --comic-blue: #3366ff;
  --comic-green: #33cc33;
}

/* 半调网点背景 */
.comic-halftone {
  background-image: radial-gradient(circle, var(--comic-black) 1px, transparent 1px);
  background-size: 6px 6px;
}

/* 对话气泡 */
.comic-bubble {
  position: relative;
  background: white;
  border: 4px solid var(--comic-black);
  border-radius: 24px;
  padding: 16px 20px;
}

.comic-bubble::after {
  content: '';
  position: absolute;
  bottom: -20px;
  left: 30px;
  width: 0;
  height: 0;
  border-left: 12px solid transparent;
  border-right: 12px solid transparent;
  border-top: 20px solid var(--comic-black);
}

/* 动作线 */
.comic-speed-lines {
  background: repeating-linear-gradient(
    90deg,
    transparent,
    transparent 8px,
    rgba(0, 0, 0, 0.05) 8px,
    rgba(0, 0, 0, 0.05) 10px
  );
}

/* 漫画面板边框 */
.comic-panel {
  border: 4px solid var(--comic-black);
  box-shadow: 6px 6px 0 var(--comic-black);
}

/* 漫画文字效果 */
.comic-text {
  font-family: 'Comic Sans MS', 'Bangers', cursive, sans-serif;
  font-weight: 900;
  text-transform: uppercase;
}

/* 爆炸效果标签 — hover 时弹出 */
.comic-burst {
  background: var(--comic-yellow);
  border: 3px solid var(--comic-black);
  font-weight: 900;
  transform: rotate(-3deg) scale(0);
  transition: transform 0.1s ease-out;
}

.group:hover .comic-burst {
  transform: rotate(-3deg) scale(1);
}

/* Pop-art 按钮弹出 */
.comic-pop {
  transition: all 0.1s ease-out;
  cursor: crosshair;
}

.comic-pop:hover {
  transform: scale(1.1) rotate(-3deg);
  box-shadow: 10px 10px 0 var(--comic-black);
}

.comic-pop:active {
  transform: scale(0.95) rotate(2deg) translate(4px, 4px);
  box-shadow: none;
}

.comic-style-filter { filter: brightness(1.05) contrast(1.02); }

.comic-style-focus { outline: 2px solid var(--comic-style-primary, currentColor); outline-offset: 2px; }
```

## 组件示例

### 按钮

漫画按钮，hover 夸张弹出 + 颜色翻转 + 网点浮现

```jsx
<button className="
  group relative px-8 py-3
  bg-[#ff3333]
  border-4 border-black
  rounded-none
  text-white font-black text-xl uppercase tracking-wider
  shadow-[6px_6px_0_#000]
  hover:scale-110 hover:-rotate-3
  hover:bg-[#ffcc00] hover:text-black
  hover:shadow-[10px_10px_0_#000]
  active:scale-95 active:rotate-2
  active:translate-x-2 active:translate-y-2
  active:shadow-none
  transition-all duration-100
  overflow-hidden cursor-crosshair
">
  <div className="absolute inset-0 bg-[radial-gradient(#000_20%,transparent_20%)] bg-[size:4px_4px] opacity-0 group-hover:opacity-10 pointer-events-none transition-opacity duration-100" />
  <span className="relative z-10 block">CLICK!</span>
</button>
```

### 卡片

漫画面板卡片，hover 时 NEW! 标签弹出 + 阴影扩张

```jsx
<div className="
  group relative p-6
  bg-white
  border-4 border-black
  rounded-none
  shadow-[8px_8px_0_#000]
  hover:-translate-y-2 hover:-rotate-1
  hover:shadow-[16px_16px_0_#000]
  transition-all duration-100 ease-out
">
  <div className="absolute -top-4 -right-4 bg-[#ffcc00] border-[3px] border-black px-3 py-1 font-black text-sm transform rotate-6 scale-0 group-hover:scale-100 transition-transform duration-100 ease-out">
    NEW!
  </div>
  <h3 className="text-2xl font-black uppercase mb-3 border-b-4 border-black pb-2 group-hover:text-[#ff3333] transition-colors duration-100">
    Episode 1
  </h3>
  <p className="font-bold leading-tight">
    In a world where ordinary UI elements become extraordinary...
  </p>
</div>
```

### 输入框

漫画风格输入框，聚焦时原色硬框

```jsx
<input
  type="text"
  placeholder="TYPE HERE..."
  className="
    w-full px-4 py-3
    bg-white
    border-4 border-black
    rounded-none
    text-black placeholder-gray-400
    font-bold uppercase
    focus:outline-none focus:border-[#ff3333]
    focus:shadow-[4px_4px_0_#ff3333]
    transition-all duration-100
  "
/>
```

### 导航栏

漫画风格导航栏

```jsx
<nav className="
  px-6 py-4
  bg-[#ffcc00]
  border-b-4 border-black
">
  <div className="max-w-4xl mx-auto flex items-center justify-between">
    <a href="/" className="text-black font-black uppercase tracking-wider text-xl hover:text-[#ff3333] hover:-rotate-2 transition-all duration-100">
      COMICS
    </a>
    <div className="flex gap-6">
      <a href="#" className="text-black hover:text-[#ff3333] hover:-translate-y-1 font-black uppercase text-sm transition-all duration-100">
        ISSUES
      </a>
      <a href="#" className="text-black hover:text-[#3366ff] hover:-translate-y-1 font-black uppercase text-sm transition-all duration-100">
        HEROES
      </a>
    </div>
  </div>
</nav>
```

### Hero 区块

漫画风格 Hero，网点背景 + 文字多色描边

```jsx
<section className="
  min-h-screen
  flex flex-col items-center justify-center
  bg-white
  px-6 py-20
  relative
  overflow-hidden
">
  <div className="absolute inset-0 opacity-10"
    style={{
      backgroundImage: 'radial-gradient(circle, #000 1px, transparent 1px)',
      backgroundSize: '8px 8px'
    }}
  />
  <h1 className="
    text-5xl md:text-7xl
    font-black uppercase tracking-tight
    text-black
    mb-4
    relative z-10
    [text-shadow:3px_3px_0_#ff3333,-3px_-3px_0_#3366ff]
  ">
    COMIC STYLE
  </h1>
  <p className="text-xl uppercase font-bold text-gray-700 mb-8 relative z-10">
    Every pixel tells a story
  </p>
  <button className="
    group relative z-10
    px-8 py-4
    bg-[#ff3333]
    border-4 border-black
    rounded-none
    text-white font-black uppercase text-xl
    shadow-[6px_6px_0_#000]
    hover:scale-110 hover:-rotate-2
    hover:bg-[#ffcc00] hover:text-black
    hover:shadow-[10px_10px_0_#000]
    active:scale-95 active:translate-x-2 active:translate-y-2 active:shadow-none
    transition-all duration-100
    overflow-hidden cursor-crosshair
  ">
    <div className="absolute inset-0 bg-[radial-gradient(#000_20%,transparent_20%)] bg-[size:4px_4px] opacity-0 group-hover:opacity-10 pointer-events-none transition-opacity duration-100" />
    <span className="relative z-10">READ NOW!</span>
  </button>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-4",
    "color": "border-[#1a1a1a]",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[3px_3px_0px_0px_rgba(26,26,26,1)] md:shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]",
    "md": "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)] md:shadow-[6px_6px_0px_0px_rgba(26,26,26,1)]",
    "lg": "shadow-[6px_6px_0px_0px_rgba(26,26,26,1)] md:shadow-[10px_10px_0px_0px_rgba(26,26,26,1)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[2px_2px_0px_0px_rgba(26,26,26,1)]",
    "focus": "focus:shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]",
    "colored": {
      "red": "shadow-[4px_4px_0px_0px_rgba(239,68,68,1)]",
      "blue": "shadow-[4px_4px_0px_0px_rgba(59,130,246,1)]",
      "yellow": "shadow-[4px_4px_0px_0px_rgba(250,204,21,1)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-150",
    "active": "active:translate-x-[4px] active:translate-y-[4px]",
    "hoverTranslate": "hover:translate-x-[2px] hover:translate-y-[2px]"
  },
  "typography": {
    "heading": "font-black uppercase tracking-wide",
    "body": "font-sans font-bold",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-8xl",
      "h1": "text-4xl md:text-5xl",
      "h2": "text-2xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-10 md:py-20 lg:py-28",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-4 md:p-6",
    "gap": {
      "sm": "gap-2 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#fffef0]",
      "secondary": "bg-[#1a1a1a]",
      "accent": [
        "bg-[#ef4444]",
        "bg-[#3b82f6]",
        "bg-[#facc15]",
        "bg-[#22c55e]"
      ]
    },
    "text": {
      "primary": "text-[#1a1a1a]",
      "secondary": "text-white",
      "muted": "text-[#4a4a4a]"
    },
    "button": {
      "primary": "bg-[#ef4444] text-white",
      "secondary": "bg-[#3b82f6] text-white",
      "danger": "bg-[#1a1a1a] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "border",
      "border-[0.5px]",
      "border-gray-200",
      "border-gray-300",
      "border-slate-200",
      "shadow-sm",
      "shadow",
      "shadow-md",
      "text-gray-400",
      "text-gray-500",
      "text-gray-300",
      "bg-gray-50",
      "bg-gray-100",
      "bg-slate-50",
      "opacity-50",
      "opacity-60",
      "font-light",
      "font-normal"
    ],
    "patterns": [
      "^border-(?:gray|slate)-",
      "^shadow-(?:sm|md|lg|xl)$",
      "^text-(?:gray|slate)-(?:[3-5])",
      "^bg-(?:gray|slate)-(?:[1-3])",
      "^font-(?:light|thin|normal)$"
    ],
    "reasons": {
      "border-gray-200": "Comic style uses thick black ink borders (border-4 border-[#1a1a1a])",
      "shadow-md": "Comic style uses hard-edge offset shadows, not blurred",
      "text-gray-400": "Comic style uses bold high-contrast text, not subtle muted colors",
      "font-light": "Comic style uses bold/black font weights for impact"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "border-4",
      "border-[#1a1a1a]",
      "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]",
      "hover:translate-x-[2px]",
      "hover:translate-y-[2px]",
      "hover:shadow-[2px_2px_0px_0px_rgba(26,26,26,1)]",
      "transition-all",
      "duration-150",
      "font-black",
      "uppercase"
    ],
    "card": [
      "rounded-lg",
      "border-4",
      "border-[#1a1a1a]",
      "bg-[#fffef0]"
    ],
    "input": [
      "rounded-lg",
      "border-4",
      "border-[#1a1a1a]",
      "font-bold",
      "focus:shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]",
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
    "description": "Bold comic button with thick black outlines, bright colors and action effects",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-black",
        "uppercase",
        "tracking-wide",
        "border-4 border-[#1a1a1a]",
        "rounded-lg",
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
          "bg-[#ef4444] text-white",
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)] md:shadow-[6px_6px_0px_0px_rgba(26,26,26,1)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#3b82f6] text-white",
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)] md:shadow-[6px_6px_0px_0px_rgba(26,26,26,1)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-[#fffef0] text-[#1a1a1a]",
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)] md:shadow-[6px_6px_0px_0px_rgba(26,26,26,1)]"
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
        "hover:shadow-[2px_2px_0px_0px_rgba(26,26,26,1)]",
        "hover:translate-x-[2px] hover:translate-y-[2px]"
      ],
      "active": [
        "active:translate-x-[4px] active:translate-y-[4px] active:shadow-none"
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
    "description": "Comic panel card with thick black borders, offset shadow and bright background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fffef0]",
        "border-4 border-[#1a1a1a]",
        "rounded-lg",
        "transition-all duration-150"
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
        "classes": [
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)] md:shadow-[6px_6px_0px_0px_rgba(26,26,26,1)]"
        ]
      },
      "action": {
        "id": "action",
        "label": "Action",
        "labelZh": "动作",
        "classes": [
          "shadow-[4px_4px_0px_0px_rgba(239,68,68,1)] md:shadow-[6px_6px_0px_0px_rgba(239,68,68,1)]"
        ]
      },
      "highlight": {
        "id": "highlight",
        "label": "Highlight",
        "labelZh": "高亮",
        "classes": [
          "bg-[#facc15]",
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)] md:shadow-[6px_6px_0px_0px_rgba(26,26,26,1)]"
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
        "hover:shadow-[2px_2px_0px_0px_rgba(26,26,26,1)]",
        "hover:translate-x-[2px] hover:translate-y-[2px]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Comic-style input with thick borders and bold typography",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "border-4 border-[#1a1a1a]",
        "rounded-lg",
        "bg-[#fffef0]",
        "font-bold",
        "text-[#1a1a1a]",
        "placeholder:text-[#4a4a4a]",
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
      "colored": {
        "id": "colored",
        "label": "Colored",
        "labelZh": "彩色",
        "classes": [
          "bg-[#facc15]/20"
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
        "focus:shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]"
      ],
      "disabled": [
        "grayscale cursor-not-allowed"
      ]
    }
  },
  "speechBubble": {
    "id": "speechBubble",
    "name": "Speech Bubble",
    "nameZh": "对话气泡",
    "description": "Comic speech bubble container with thick borders and tail",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fffef0]",
        "border-4 border-[#1a1a1a]",
        "rounded-2xl",
        "p-4 md:p-6",
        "relative",
        "font-bold",
        "transition-all duration-150"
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
      "speech": {
        "id": "speech",
        "label": "Speech",
        "labelZh": "对话",
        "classes": [
          "rounded-2xl",
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]"
        ]
      },
      "thought": {
        "id": "thought",
        "label": "Thought",
        "labelZh": "思考",
        "classes": [
          "rounded-[50%]",
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,0.5)]"
        ]
      },
      "shout": {
        "id": "shout",
        "label": "Shout",
        "labelZh": "喊叫",
        "classes": [
          "rounded-none",
          "bg-[#facc15]",
          "shadow-[6px_6px_0px_0px_rgba(239,68,68,1)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Hello!",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[2px_2px_0px_0px_rgba(26,26,26,1)]",
        "hover:translate-x-[2px] hover:translate-y-[2px]"
      ]
    }
  },
  "actionPanel": {
    "id": "actionPanel",
    "name": "Action Panel",
    "nameZh": "动作面板",
    "description": "Panel with comic action lines background effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fffef0]",
        "border-4 border-[#1a1a1a]",
        "rounded-lg",
        "relative",
        "overflow-hidden",
        "bg-[repeating-conic-gradient(#fffef0_0deg,#fffef0_5deg,rgba(26,26,26,0.03)_5deg,rgba(26,26,26,0.03)_10deg)]",
        "transition-all duration-150"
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
        "classes": [
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)] md:shadow-[6px_6px_0px_0px_rgba(26,26,26,1)]"
        ]
      },
      "intense": {
        "id": "intense",
        "label": "Intense",
        "labelZh": "强烈",
        "classes": [
          "bg-[#ef4444]/10",
          "shadow-[6px_6px_0px_0px_rgba(239,68,68,1)]"
        ]
      },
      "subtle": {
        "id": "subtle",
        "label": "Subtle",
        "labelZh": "柔和",
        "classes": [
          "border-2 border-[#1a1a1a]",
          "shadow-[3px_3px_0px_0px_rgba(26,26,26,0.5)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Action content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[2px_2px_0px_0px_rgba(26,26,26,1)]",
        "hover:translate-x-[2px] hover:translate-y-[2px]"
      ]
    }
  },
  "halftoneOverlay": {
    "id": "halftoneOverlay",
    "name": "Halftone Overlay",
    "nameZh": "半调叠加",
    "description": "Container with halftone dot pattern overlay effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fffef0]",
        "border-4 border-[#1a1a1a]",
        "rounded-lg",
        "p-4 md:p-6",
        "relative",
        "overflow-hidden",
        "bg-[radial-gradient(circle_1.5px,rgba(26,26,26,0.12)_0%,transparent_100%)]",
        "bg-[size:8px_8px]",
        "transition-all duration-150"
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
        "classes": [
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]"
        ]
      },
      "dense": {
        "id": "dense",
        "label": "Dense",
        "labelZh": "密集",
        "classes": [
          "bg-[#1a1a1a]/5",
          "shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]"
        ]
      },
      "sparse": {
        "id": "sparse",
        "label": "Sparse",
        "labelZh": "稀疏",
        "classes": [
          "bg-[#1a1a1a]/[0.02]",
          "shadow-[3px_3px_0px_0px_rgba(26,26,26,0.6)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Halftone content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[2px_2px_0px_0px_rgba(26,26,26,1)]",
        "hover:translate-x-[2px] hover:translate-y-[2px]"
      ]
    }
  }
}
```

## 示例提示词

### 漫画英雄页面

漫画风格的英雄介绍页

```
用 Comic Style 风格创建一个英雄介绍页，要求：
1. 使用漫画面板分镜布局
2. 粗墨线边框 border-4 border-black
3. 半调网点背景纹理（radial-gradient，opacity-10）
4. 对话气泡展示角色台词
5. 动作线表达能量和动态感
6. 鲜明的红黄蓝配色
7. 按钮 hover 时 scale-110 rotate(-3deg) 弹出 + 颜色翻转
```

### 漫画作品展示

漫画风格的作品集

```
用 Comic Style 风格设计一个作品展示页，要求：
1. 每个作品用漫画面板包裹（border-4 border-black）
2. 粗黑色边框和硬边阴影（shadow-[8px_8px_0_#000]）
3. 卡片 group-hover 时黄色 NEW! 标签从 scale-0 弹出
4. hover 时卡片阴影从 8px 扩大到 16px + -translate-y-2
5. 半调网点作为背景纹理
6. 点击时 active:shadow-none 瞬间墨水压迫感
```

### 作品集展示

生成 漫画风格风格的作品集页面

```
Create a portfolio showcase page using Comic Style style with project grid, about section, contact form, and consistent visual language.
```

