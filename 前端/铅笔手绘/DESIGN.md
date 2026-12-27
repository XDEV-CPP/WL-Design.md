# 铅笔手绘风 (Sketch Style)

**Slug**: `sketch-style`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 手绘, 铅笔, 素描, 纸张, 手写, 涂鸦, 不规则, expressive, bold, vibrant

---

## 简介

模拟铅笔手绘的设计风格，不规则线条边框、纸张纹理背景、手写字体感、素描阴影和涂鸦装饰，传达亲切温暖的手工质感。

## 设计理念

Sketch Style 是一种模拟手绘铅笔素描的设计风格，通过不规则的线条、纸张纹理和手写感元素，为数字界面注入温暖的手工质感。

核心理念：
- 手工感：线条和形状不追求完美对齐，保留手绘的不规则感
- 纸张质感：使用暖色调米色背景模拟素描本纸张
- 铅笔线条：边框使用不均匀的手绘风格线条
- 素描阴影：使用交叉线条（cross-hatching）模拟阴影效果

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#2c2c2c`
- **次色 (Secondary)**: `#f5f0e8`
- **强调色 (Accent)**:
  - Accent 1: `#e74c3c`
  - Accent 2: `#3498db`
  - Accent 3: `#27ae60`
  - Accent 4: `#f39c12`

## ✅ 应该做的 (Do's)

- 使用纸张色背景 bg-[#f5f0e8]
- 边框使用不规则风格 border-2 border-dashed 或 wavy
- 使用手写风格字体或 serif 字体
- 阴影使用交叉线条效果而非纯色
- 元素保留轻微倾斜 rotate-[-1deg] 增加手绘感
- 使用铅笔灰色 #2c2c2c 作为主色调
- hover 时可模拟铅笔涂黑：从透明底迅速过渡到铅笔灰背景并反白文字
- 标题和链接的强调线使用虚线/波浪式手绘下划线而非完美直线
- active 状态强化按压感：减少阴影并增加轻微倾斜抖动

## ❌ 不应该做的 (Don'ts)

- 禁止使用完美的直线和圆角
- 禁止使用纯白背景（应使用纸张色）
- 禁止使用渐变效果
- 禁止使用玻璃模糊效果
- 禁止使用过于饱和的颜色
- 禁止长时间平滑动画（手绘反馈应短促直接）
- 禁止过度规则的 hover 变化（需保留笔触粗糙感）

## AI 开发规则

```
你是一个 Sketch Style 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用完美的直线和圆角
- 禁止使用纯白背景（应使用纸张色）
- 禁止使用渐变效果
- 禁止使用玻璃模糊效果
- 禁止使用过于饱和的颜色
- 禁止长时间平滑动画（手绘反馈应短促直接）
- 禁止过度规则的 hover 变化（需保留笔触粗糙感）

## 必须遵守

- 使用纸张色背景 bg-[#f5f0e8]
- 边框使用不规则风格 border-2 border-dashed 或 wavy
- 使用手写风格字体或 serif 字体
- 阴影使用交叉线条效果而非纯色
- 元素保留轻微倾斜 rotate-[-1deg] 增加手绘感
- 使用铅笔灰色 #2c2c2c 作为主色调
- hover 时可模拟铅笔涂黑：从透明底迅速过渡到铅笔灰背景并反白文字
- 标题和链接的强调线使用虚线/波浪式手绘下划线而非完美直线
- active 状态强化按压感：减少阴影并增加轻微倾斜抖动

## 配色

主色调：
- 铅笔灰: #2c2c2c
- 纸张米色: #f5f0e8

强调色（低饱和度）：
- 红色: #e74c3c
- 蓝色: #3498db
- 绿色: #27ae60
- 黄色: #f39c12

## 特殊效果

纸张纹理：使用 SVG 纹理背景
交叉阴影：线条状半透明阴影
手绘标注：虚线圆圈、波浪下划线
不规则排列：元素微微倾斜

## 自检

每次生成代码后检查：
1. 使用纸张色背景而非纯白
2. 边框为虚线或不规则风格
3. 文字使用衬线斜体
4. 元素有轻微倾斜
5. 整体感觉像手绘素描本

## Animation & Interaction Rules

- Pencil Shading: hover 时可将线框元素快速涂黑并反白文字，模拟铅笔涂抹。
- Stroke Jitter: 交互允许轻微旋转和位移抖动，保留手绘笔触不稳定感。
- Scribble Reveal: 文本强调优先使用虚线/波浪下划线或手绘轨迹样式。
- Paper Press: active 状态应减少阴影并增强倾斜，表现笔尖压纸阻尼感。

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
/* Sketch Style 全局样式 */

:root {
  --sketch-dark: #2c2c2c;
  --sketch-paper: #f5f0e8;
  --sketch-red: #e74c3c;
  --sketch-blue: #3498db;
  --sketch-green: #27ae60;
  --sketch-yellow: #f39c12;
}

/* 纸张纹理背景 */
.sketch-paper {
  background-color: var(--sketch-paper);
  background-image: url("data:image/svg+xml,%3Csvg width='6' height='6' viewBox='0 0 6 6' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%232c2c2c' fill-opacity='0.03' fill-rule='evenodd'%3E%3Cpath d='M5 0h1L0 6V5zM6 5v1H5z'/%3E%3C/g%3E%3C/svg%3E");
}

/* 手绘边框效果 */
.sketch-border {
  border: 2px dashed var(--sketch-dark);
  border-radius: 2px;
}

/* 交叉阴影效果 */
.sketch-shadow {
  box-shadow: 3px 3px 0 rgba(44, 44, 44, 0.15);
}

/* 手绘不规则效果 */
.sketch-wobbly {
  transform: rotate(-0.5deg);
}

.sketch-wobbly:nth-child(even) {
  transform: rotate(0.5deg);
}

/* 手写字体 */
.sketch-text {
  font-family: 'Georgia', 'Times New Roman', serif;
  font-style: italic;
}

/* 铅笔下划线 */
.sketch-underline {
  text-decoration: underline;
  text-decoration-style: wavy;
  text-decoration-color: var(--sketch-dark);
  text-underline-offset: 4px;
}

/* 涂鸦圆圈标记 */
.sketch-circle {
  border: 2px solid var(--sketch-dark);
  border-radius: 50%;
  transform: rotate(-2deg);
}
@keyframes sketch-style-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes sketch-style-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.sketch-style-card {
  position: relative;
  overflow: hidden;
}

.sketch-style-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(44, 44, 44, 0.05), transparent);
  pointer-events: none;
}

.sketch-style-card:hover::before {
  opacity: 1;
}

.sketch-style-gradient {
  background: linear-gradient(135deg, #2c2c2c, #e74c3c);
}

.sketch-style-gradient-text {
  background: linear-gradient(135deg, #2c2c2c, #e74c3c);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.sketch-style-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(44, 44, 44, 0.08);
}

.sketch-style-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.sketch-style-animate-in {
  animation: sketch-style-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

手绘风格按钮，不规则边框

```jsx
<button className="
  px-8 py-3
  bg-transparent
  text-[#2c2c2c] font-serif italic font-bold tracking-widest
  border-2 border-dashed border-[#2c2c2c]
  rounded-sm
  shadow-[4px_4px_0_rgba(44,44,44,0.15)]
  hover:bg-[#2c2c2c] hover:text-[#f5f0e8]
  hover:shadow-[6px_6px_0_rgba(44,44,44,0.25)]
  hover:-translate-y-1 hover:rotate-1
  active:translate-y-[4px] active:translate-x-[4px]
  active:rotate-[-2deg] active:shadow-none
  transition-all duration-150
">
  Sketch It
</button>
```

### 卡片

素描本风格卡片

```jsx
<div className="
  group p-8
  bg-[#f5f0e8]
  border-2 border-[#2c2c2c]
  rounded-sm
  -rotate-1
  relative
  shadow-[5px_5px_0_rgba(44,44,44,0.15)]
  hover:rotate-0
  hover:shadow-[8px_8px_0_rgba(44,44,44,0.2)]
  hover:-translate-y-1
  transition-all duration-200
  overflow-hidden
">
  <div className="absolute top-4 right-4 w-8 h-8 rounded-[40%_60%_70%_30%] border border-[#2c2c2c] opacity-0 group-hover:opacity-100 group-hover:scale-125 transition-all duration-300" />
  <div className="absolute top-4 right-4 w-8 h-8 rounded-[60%_40%_30%_70%] border border-[#2c2c2c] opacity-0 group-hover:opacity-100 group-hover:scale-110 transition-all duration-300 delay-75" />

  <h3 className="text-2xl font-serif italic font-bold text-[#2c2c2c] mb-4">
    Rough Draft
  </h3>
  <p className="text-[#555] font-serif leading-relaxed">
    Drawn with pencil, eraser, and intention. Imperfect lines still tell a clear story.
  </p>
</div>
```

### 输入框

手绘风格输入框

```jsx
<input
  type="text"
  placeholder="Write something..."
  className="
    w-full px-4 py-3
    bg-transparent
    border-0 border-b-2 border-dashed border-[#2c2c2c]
    text-[#2c2c2c] placeholder-[#999]
    font-serif italic
    focus:outline-none focus:border-solid focus:border-[#e74c3c]
    transition-all
  "
/>
```

### 导航栏

手绘风格导航栏

```jsx
<nav className="
  px-6 py-4
  bg-[#f5f0e8]
  border-b-2 border-dashed border-[#2c2c2c]
">
  <div className="max-w-4xl mx-auto flex items-center justify-between">
    <a href="/" className="text-[#2c2c2c] font-serif italic text-xl">
      Sketchbook
    </a>
    <div className="flex gap-6">
      <a href="#" className="text-[#2c2c2c] hover:text-[#e74c3c] font-serif italic text-sm transition-colors underline decoration-dashed">
        Drawings
      </a>
      <a href="#" className="text-[#2c2c2c] hover:text-[#e74c3c] font-serif italic text-sm transition-colors underline decoration-dashed">
        Gallery
      </a>
    </div>
  </div>
</nav>
```

### Hero 区块

手绘风格 Hero 展示区域

```jsx
<section className="
  min-h-screen
  flex flex-col items-center justify-center
  bg-[#f5f0e8]
  px-6 py-20
  relative
">
  <div className="absolute inset-0 opacity-5"
    style={{
      backgroundImage: 'url("data:image/svg+xml,%3Csvg width=\'6\' height=\'6\' viewBox=\'0 0 6 6\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cg fill=\'%232c2c2c\' fill-rule=\'evenodd\'%3E%3Cpath d=\'M5 0h1L0 6V5zM6 5v1H5z\'/%3E%3C/g%3E%3C/svg%3E")'
    }}
  />
  <h1 className="
    text-4xl md:text-6xl
    font-serif italic
    text-[#2c2c2c]
    mb-4
    rotate-[-1deg]
  ">
    Sketch Style
  </h1>
  <p className="text-xl font-serif text-[#666] mb-8 rotate-[0.5deg]">
    Every line tells a story
  </p>
  <button className="
    px-8 py-4
    bg-[#2c2c2c]
    text-[#f5f0e8]
    border-2 border-[#2c2c2c]
    rounded-sm
    font-serif italic text-lg
    hover:bg-transparent hover:text-[#2c2c2c]
    transition-all duration-300
    rotate-[-0.5deg]
  ">
    Open Sketchbook
  </button>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#2c2c2c]",
    "radius": "rounded-sm",
    "style": "border-dashed"
  },
  "shadow": {
    "sm": "shadow-[1px_1px_0px_rgba(44,44,44,0.3)]",
    "md": "shadow-[2px_2px_0px_rgba(44,44,44,0.3)]",
    "lg": "shadow-[3px_3px_0px_rgba(44,44,44,0.3)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[2px_2px_0px_rgba(44,44,44,0.5)]",
    "focus": "focus:shadow-[2px_2px_0px_rgba(44,44,44,0.4)]",
    "colored": {
      "pencil": "shadow-[2px_2px_0px_rgba(44,44,44,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-opacity duration-200",
    "active": "active:opacity-80",
    "hoverOpacity": "hover:opacity-90"
  },
  "typography": {
    "heading": "font-sans font-semibold tracking-normal",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-3xl md:text-5xl lg:text-6xl",
      "h1": "text-2xl md:text-4xl",
      "h2": "text-xl md:text-2xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-10 md:py-16 lg:py-24",
    "container": "px-4 md:px-6 lg:px-10",
    "card": "p-4 md:p-6",
    "gap": {
      "sm": "gap-2 md:gap-3",
      "md": "gap-3 md:gap-5",
      "lg": "gap-5 md:gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f5f0e8]",
      "secondary": "bg-[#e8e2d8]",
      "accent": [
        "bg-[#2c2c2c]",
        "bg-[#6b6b6b]",
        "bg-[#a0a0a0]"
      ]
    },
    "text": {
      "primary": "text-[#2c2c2c]",
      "secondary": "text-[#5a5a5a]",
      "muted": "text-[#8a8a8a]"
    },
    "button": {
      "primary": "bg-[#2c2c2c] text-[#f5f0e8]",
      "secondary": "bg-transparent text-[#2c2c2c] border-2 border-dashed border-[#2c2c2c]",
      "danger": "bg-[#8b3a3a] text-[#f5f0e8]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "bg-[#ff71ce]",
      "bg-[#01cdfe]",
      "bg-[#ff006e]",
      "bg-[#00ff00]",
      "text-[#ff71ce]",
      "text-[#01cdfe]",
      "text-[#ff006e]",
      "border-4",
      "font-black",
      "bg-gradient-to-r",
      "bg-gradient-to-l"
    ],
    "patterns": [
      "^rounded-(?:xl|2xl|3xl|full)$",
      "^shadow-(?:lg|xl|2xl)$",
      "^bg-(?:\\[#ff|\\[#01cd|\\[#00ff)",
      "^bg-gradient-"
    ],
    "reasons": {
      "rounded-xl": "Sketch style uses minimal rounding (rounded-sm) for a hand-drawn feel",
      "shadow-xl": "Sketch style uses very subtle pencil-like shadows, not heavy shadows",
      "bg-[#ff71ce]": "Sketch style uses pencil tones (grays, cream), not neon colors",
      "bg-gradient-to-r": "Sketch style uses flat paper-like surfaces, not gradients"
    }
  },
  "required": {
    "button": [
      "rounded-sm",
      "border-2",
      "border-dashed",
      "border-[#2c2c2c]",
      "transition-opacity",
      "duration-200",
      "font-semibold"
    ],
    "card": [
      "rounded-sm",
      "border-2",
      "border-dashed",
      "border-[#2c2c2c]",
      "bg-[#f5f0e8]",
      "shadow-[2px_2px_0px_rgba(44,44,44,0.3)]"
    ],
    "input": [
      "rounded-sm",
      "border-2",
      "border-dashed",
      "border-[#2c2c2c]",
      "bg-[#faf5ed]",
      "font-sans",
      "focus:shadow-[2px_2px_0px_rgba(44,44,44,0.4)]",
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
    "description": "Hand-drawn feel button with dashed borders, pencil tones and subtle shadows",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-semibold",
        "border-2 border-dashed border-[#2c2c2c]",
        "rounded-sm",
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
          "bg-[#2c2c2c] text-[#f5f0e8]",
          "shadow-[2px_2px_0px_rgba(44,44,44,0.3)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-[#2c2c2c]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-[#f5f0e8] text-[#2c2c2c]",
          "shadow-[1px_1px_0px_rgba(44,44,44,0.3)]"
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
        "hover:opacity-90"
      ],
      "active": [
        "active:opacity-80"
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
    "description": "Paper-like card with dashed borders and pencil-drawn aesthetic",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e8]",
        "border-2 border-dashed border-[#2c2c2c]",
        "rounded-sm",
        "shadow-[2px_2px_0px_rgba(44,44,44,0.3)]",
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
      "torn": {
        "id": "torn",
        "label": "Torn Edge",
        "labelZh": "撕纸效果",
        "classes": [
          "bg-[#e8e2d8]",
          "shadow-[3px_3px_0px_rgba(44,44,44,0.3)]"
        ]
      },
      "notebook": {
        "id": "notebook",
        "label": "Notebook",
        "labelZh": "笔记本",
        "classes": [
          "bg-white",
          "border-l-4 border-l-[#c85050]"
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
        "hover:shadow-[2px_2px_0px_rgba(44,44,44,0.5)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Pencil-sketch input with dashed border and warm paper background",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "border-2 border-dashed border-[#2c2c2c]",
        "rounded-sm",
        "bg-[#faf5ed]",
        "font-sans",
        "text-[#2c2c2c]",
        "placeholder:text-[#8a8a8a]",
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
      "underline": {
        "id": "underline",
        "label": "Underline",
        "labelZh": "下划线",
        "classes": [
          "border-0 border-b-2 border-dashed border-b-[#2c2c2c]",
          "rounded-none",
          "bg-transparent"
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
        "focus:shadow-[2px_2px_0px_rgba(44,44,44,0.4)]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 手绘作品集

铅笔手绘风格的个人作品集

```
用 Sketch Style 风格创建一个个人作品集页面，要求：
1. 纸张纹理背景 #f5f0e8
2. 虚线边框卡片展示作品
3. 衬线斜体字体标题
4. 元素微微倾斜增加手绘感
5. 铅笔灰色主色调
6. 涂鸦装饰元素
```

### 手绘笔记页面

仿手写笔记的博客页面

```
用 Sketch Style 风格设计一个笔记/博客页面，要求：
1. 模仿素描本的纸张质感
2. 手写风格的标题和正文
3. 波浪下划线标记重点
4. 涂鸦圆圈标注关键点
5. 虚线分割线分隔内容
6. 铅笔素描风格的图标
```

### 作品集展示

生成 铅笔手绘风风格的作品集页面

```
Create a portfolio showcase page using Sketch Style style with project grid, about section, contact form, and consistent visual language.
```

