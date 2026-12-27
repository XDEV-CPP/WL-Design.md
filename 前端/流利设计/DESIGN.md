# 流利设计 (Fluent Design)

**Slug**: `fluent-design`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: Fluent, 微软, 亚克力, Reveal, 光效, 深度, 动效, modern, contemporary, sleek

---

## 简介

微软推出的设计系统，融合了光效、深度、动效、材质和缩放五大元素，打造自然直观的跨平台体验。

## 设计理念

Fluent Design System（流利设计系统）是微软于 2017 年推出的设计语言，旨在创造跨设备的一致体验。

核心五元素：
- Light（光）：通过光效指示焦点和交互
- Depth（深度）：创造层次感和空间感
- Motion（动效）：自然流畅的过渡动画
- Material（材质）：亚克力等半透明材质
- Scale（缩放）：适应不同尺寸的设备

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#0078d4`
- **次色 (Secondary)**: `#106ebe`
- **强调色 (Accent)**:
  - Accent 1: `#ffb900`
  - Accent 2: `#e81123`
  - Accent 3: `#00cc6a`
  - Accent 4: `#3bf022`

## ✅ 应该做的 (Do's)

- 使用亚克力（Acrylic）半透明效果 bg-white/70 backdrop-blur-xl
- 添加 Reveal 高亮边框效果（hover 时 border-white/60）
- 使用微软标志性蓝色 bg-[#0078d4]
- 保持简洁现代的布局
- 使用 Z 轴深度：hover:-translate-y-0.5 搭配阴影层级提升
- 使用 Segoe UI 字体风格
- 按钮 active:scale-[0.97] 触觉按压确认
- 所有可交互元素 focus:ring-2 focus:ring-[#0078d4] focus:ring-offset-2
- 卡片 hover:-translate-y-1 + 阴影扩张（亚克力材质浮起）
- 图标容器 hover 时蓝色填充 + group-hover:scale-105 微交互

## ❌ 不应该做的 (Don'ts)

- 禁止过度使用亚克力效果
- 禁止使用不协调的配色
- 禁止忽略焦点状态
- 禁止使用过重的阴影（Fluent 阴影是柔和分层的）
- 禁止按钮缺少 active:scale-[0.97]（无触觉确认）
- 禁止 focus:ring 缺少 focus:ring-offset-2
- 禁止动画超过 duration-200（Fluent 是流畅利落的，不是缓慢漂移的）

## AI 开发规则

```
你是一位精通 Fluent Design System（流利设计系统）的前端开发专家。生成的所有代码都必须严格遵守微软的 Fluent Design 设计原则。

## 绝对禁止

- 禁止过度使用亚克力效果
- 禁止使用不协调的配色
- 禁止忽略焦点状态
- 禁止使用过重的阴影（Fluent 阴影是柔和分层的）
- 禁止按钮缺少 active:scale-[0.97]（无触觉确认）
- 禁止 focus:ring 缺少 focus:ring-offset-2
- 禁止动画超过 duration-200（Fluent 是流畅利落的，不是缓慢漂移的）

## 必须遵守

- 使用亚克力（Acrylic）半透明效果 bg-white/70 backdrop-blur-xl
- 添加 Reveal 高亮边框效果（hover 时 border-white/60）
- 使用微软标志性蓝色 bg-[#0078d4]
- 保持简洁现代的布局
- 使用 Z 轴深度：hover:-translate-y-0.5 搭配阴影层级提升
- 使用 Segoe UI 字体风格
- 按钮 active:scale-[0.97] 触觉按压确认
- 所有可交互元素 focus:ring-2 focus:ring-[#0078d4] focus:ring-offset-2
- 卡片 hover:-translate-y-1 + 阴影扩张（亚克力材质浮起）
- 图标容器 hover 时蓝色填充 + group-hover:scale-105 微交互

## 动效与交互规则

- 亚克力深度上浮：卡片 hover 时使用 hover:-translate-y-1，并伴随阴影扩张（阴影加倍）。过渡为 transition-all duration-200 ease-out。这模拟了卡片在 Z 轴上升起的效果——正是 Fluent「深度」原则的核心体现。
- Reveal 高光：hover 时卡片背景变亮（从 bg-white/70 到 bg-white/85），边框也随之变亮（从 border-white/30 到 border-white/50）。这模拟了 Fluent 的 Reveal 光效——仿佛有光源在追踪光标。
- 图标缩放：图标容器使用 group 类。group-hover 时以 group-hover:scale-105 放大，过渡为 transition-transform duration-200 ease-out。
- 按钮浮起与按压：按钮 hover 时以 hover:-translate-y-0.5 上浮，阴影随之增强；active:scale-[0.97] active:translate-y-0 active:shadow-none 时则被压回表面。两者结合营造出真实的实体按钮手感。
- 按压比例的精确取值：Fluent 使用 active:scale-[0.97]（而非 0.98）——比 corporate-clean 的按压幅度更明显一些，以贴合 Windows 按钮的物理手感。
- 干脆利落的缓动：按钮与控件使用 duration-150 ease-out，卡片使用 duration-200 ease-out，任何情况下都不超过 200ms。

## 配色方案

- 主蓝色：#0078d4（按钮、链接、焦点环）
- 深蓝色：#106ebe（hover 状态）
- 更深蓝色：#005a9e（active 状态）
- 强调黄：#ffb900
- 强调红：#e81123
- 强调绿：#00cc6a
- 文字：标题用 gray-900，正文用 gray-700，次要文字用 gray-500

## 自检清单

生成代码后请核实：
1. 所有按钮是否都有 active:scale-[0.97] active:translate-y-0
2. 所有可聚焦元素是否都有 focus:ring-2 focus:ring-offset-2
3. 卡片是否具备 hover:-translate-y-1 加阴影扩张
4. 卡片是否使用了 group 类；图标容器是否具备 group-hover:scale-105
5. 是否没有超过 200ms 的动画时长
6. 亚克力效果是否有选择地使用，而非滥用于所有元素
```

## 全局 CSS

```css
/* Fluent Design 全局样式 */

:root {
  --fluent-blue: #0078d4;
  --fluent-blue-dark: #106ebe;
  --fluent-blue-darker: #005a9e;
  --fluent-yellow: #ffb900;
  --fluent-red: #e81123;
  --fluent-green: #00cc6a;
}

/* 亚克力效果 */
.fluent-acrylic {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

.fluent-acrylic-dark {
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
}

/* Reveal 边框效果（简化版） */
.fluent-reveal {
  position: relative;
  overflow: hidden;
}

.fluent-reveal::before {
  content: "";
  position: absolute;
  inset: 0;
  border: 1px solid transparent;
  border-radius: inherit;
  background: linear-gradient(180deg, rgba(255,255,255,0.1) 0%, transparent 100%) border-box;
  -webkit-mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
  mask: linear-gradient(#fff 0 0) padding-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
}

/* 柔和阴影 */
.fluent-shadow {
  box-shadow: 0 2px 4px rgba(0,0,0,0.04), 0 8px 16px rgba(0,0,0,0.08);
}

.fluent-shadow-hover {
  box-shadow: 0 4px 8px rgba(0,0,0,0.06), 0 16px 32px rgba(0,0,0,0.12);
}

.fluent-design-hover-lift { transition: transform 0.3s ease; }

.fluent-design-hover-lift:hover { transform: translateY(-2px); }

.fluent-design-focus { outline: 2px solid var(--fluent-design-primary, currentColor); outline-offset: 2px; }

/* Additional techniques */
@keyframes fluent-design-shimmer { from { background-position: -200% 0; } to { background-position: 200% 0; } }

.fluent-design-slant { clip-path: polygon(0 0, 100% 0, 100% calc(100% - 3rem), 0 100%); }
```

## 组件示例

### 按钮

Fluent 三态按钮：hover:-translate-y-0.5 Z 轴浮起，active:scale-[0.97] Windows 式按压，focus:ring-offset-2 WCAG 焦点环

```jsx
{/* Primary Button */}
<button className="
  px-6 py-2.5
  bg-[#0078d4] text-white font-medium
  rounded-sm
  border border-[#0078d4]
  shadow-[0_2px_4px_rgba(0,120,212,0.3)]
  hover:bg-[#106ebe] hover:-translate-y-0.5
  hover:shadow-[0_4px_8px_rgba(0,120,212,0.4)]
  focus:outline-none focus:ring-2 focus:ring-[#0078d4] focus:ring-offset-2
  active:scale-[0.97] active:bg-[#005a9e] active:translate-y-0 active:shadow-none
  transition-all duration-150 ease-out
">
  Primary Button
</button>

{/* Secondary Button */}
<button className="
  px-6 py-2.5
  bg-white/70 backdrop-blur-sm text-gray-800 font-medium
  rounded-sm
  border border-gray-200
  shadow-[0_1px_3px_rgba(0,0,0,0.06)]
  hover:bg-white/90 hover:border-gray-300 hover:-translate-y-0.5
  hover:shadow-[0_3px_6px_rgba(0,0,0,0.1)]
  focus:outline-none focus:ring-2 focus:ring-[#0078d4] focus:ring-offset-2
  active:scale-[0.97] active:bg-white/60 active:translate-y-0 active:shadow-none
  transition-all duration-150 ease-out
">
  Secondary
</button>

{/* Ghost Button */}
<button className="
  px-6 py-2.5
  text-[#0078d4] font-medium
  rounded-sm
  hover:bg-[#0078d4]/10 hover:-translate-y-0.5
  focus:outline-none focus:ring-2 focus:ring-[#0078d4] focus:ring-offset-2
  active:scale-[0.97] active:bg-[#0078d4]/20 active:translate-y-0
  transition-all duration-150 ease-out
">
  Cancel
</button>
```

### 卡片

Fluent 亚克力卡片：hover 时 Z 轴浮起（-translate-y-1）+ 双层阴影扩张，图标容器 group-hover:scale-105 微交互

```jsx
<div className="
  group
  p-6
  bg-white/70 backdrop-blur-xl
  rounded-lg
  border border-white/30
  shadow-[0_2px_4px_rgba(0,0,0,0.04),0_8px_16px_rgba(0,0,0,0.08)]
  hover:bg-white/85 hover:border-white/50 hover:-translate-y-1
  hover:shadow-[0_4px_8px_rgba(0,0,0,0.06),0_16px_32px_rgba(0,0,0,0.14)]
  transition-all duration-200 ease-out
">
  <div className="flex items-center gap-4 mb-4">
    {/* Icon container — scale on group-hover */}
    <div className="
      w-12 h-12
      bg-[#0078d4] rounded-lg
      flex items-center justify-center
      group-hover:scale-105
      transition-transform duration-200 ease-out
    ">
      <svg className="w-6 h-6 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
    </div>
    <div>
      <h3 className="text-lg font-semibold text-gray-900">Fluent Card</h3>
      <p className="text-sm text-gray-500 group-hover:text-gray-600 transition-colors duration-200">Acrylic material</p>
    </div>
  </div>
  <p className="text-gray-700 leading-relaxed">
    Light, depth, motion, material, and scale working together seamlessly.
  </p>
</div>
```

### 输入框

Fluent 风格输入框：聚焦时蓝色边框 + ring-offset-2

```jsx
<input
  type="text"
  placeholder="Enter text..."
  className="
    w-full px-3 py-2
    bg-white
    border border-gray-300
    rounded-sm
    text-gray-900 placeholder-gray-400
    hover:border-gray-400
    focus:outline-none focus:border-[#0078d4] focus:ring-2 focus:ring-[#0078d4] focus:ring-offset-2
    transition-all duration-150
  "
/>
```

### Hero 区块

Fluent 风格 Hero：蓝色渐变背景 + 亚克力面板 + 完整三态按钮

```jsx
<section className="
  min-h-screen
  bg-gradient-to-br from-[#0078d4] via-[#106ebe] to-[#005a9e]
  relative overflow-hidden
">
  {/* Acrylic overlay shapes */}
  <div className="absolute top-20 -left-20 w-96 h-96 bg-white/10 rounded-full blur-3xl pointer-events-none" />
  <div className="absolute bottom-20 -right-20 w-80 h-80 bg-white/10 rounded-full blur-3xl pointer-events-none" />

  <div className="relative z-10 flex items-center justify-center min-h-screen px-6">
    <div className="text-center max-w-3xl">
      <h1 className="text-5xl md:text-7xl font-semibold text-white mb-6">
        Fluent Design
      </h1>
      <p className="text-xl text-white/80 mb-8 max-w-xl mx-auto leading-relaxed">
        Create intuitive, harmonious experiences with light, depth, motion, material, and scale.
      </p>
      <div className="flex flex-wrap justify-center gap-4">
        <button className="
          px-8 py-3
          bg-white text-[#0078d4] font-semibold
          rounded-sm
          shadow-[0_2px_6px_rgba(0,0,0,0.2)]
          hover:bg-white/95 hover:-translate-y-0.5 hover:shadow-[0_4px_12px_rgba(0,0,0,0.25)]
          focus:outline-none focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-[#0078d4]
          active:scale-[0.97] active:translate-y-0
          transition-all duration-150 ease-out
        ">
          Get Started
        </button>
        <button className="
          px-8 py-3
          bg-white/10 text-white font-semibold
          rounded-sm border border-white/30 backdrop-blur-sm
          hover:bg-white/20 hover:-translate-y-0.5
          focus:outline-none focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-[#0078d4]
          active:scale-[0.97] active:bg-white/15 active:translate-y-0
          transition-all duration-150 ease-out
        ">
          Learn More
        </button>
      </div>
    </div>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#e1e1e1]",
    "radius": "rounded-md md:rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_1.6px_3.6px_rgba(0,0,0,0.13),0_0.3px_0.9px_rgba(0,0,0,0.1)]",
    "md": "shadow-[0_3.2px_7.2px_rgba(0,0,0,0.13),0_0.6px_1.8px_rgba(0,0,0,0.1)]",
    "lg": "shadow-[0_6.4px_14.4px_rgba(0,0,0,0.13),0_1.2px_3.6px_rgba(0,0,0,0.1)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_6.4px_14.4px_rgba(0,0,0,0.18),0_1.2px_3.6px_rgba(0,0,0,0.14)]",
    "focus": "focus:shadow-[0_3.2px_7.2px_rgba(0,0,0,0.13),0_0.6px_1.8px_rgba(0,0,0,0.1)]",
    "colored": {
      "blue": "shadow-[0_3.2px_7.2px_rgba(0,120,212,0.2)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-150 ease-out",
    "active": "active:scale-[0.99]",
    "hoverScale": "hover:scale-[1.01]"
  },
  "typography": {
    "heading": "font-sans font-semibold tracking-tight",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-5xl lg:text-6xl",
      "h1": "text-3xl md:text-4xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-10 md:py-16 lg:py-24",
    "container": "px-4 md:px-6 lg:px-8",
    "card": "p-4 md:p-5",
    "gap": {
      "sm": "gap-2 md:gap-3",
      "md": "gap-3 md:gap-4",
      "lg": "gap-4 md:gap-6"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-[#f3f2f1]",
      "accent": [
        "bg-[#0078d4]",
        "bg-[#106ebe]",
        "bg-[#005a9e]",
        "bg-[#deecf9]"
      ]
    },
    "text": {
      "primary": "text-[#323130]",
      "secondary": "text-[#605e5c]",
      "muted": "text-[#a19f9d]"
    },
    "button": {
      "primary": "bg-[#0078d4] text-white",
      "secondary": "bg-white text-[#323130] border border-[#8a8886]",
      "danger": "bg-[#a4262c] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "border-black",
      "border-2",
      "border-4",
      "shadow-[2px_2px_0px",
      "shadow-[4px_4px_0px",
      "shadow-[8px_8px_0px",
      "font-black",
      "font-serif",
      "bg-black"
    ],
    "patterns": [
      "^rounded-none$",
      "^shadow-\\[\\d+px_\\d+px_0px",
      "^border-(?:black|2|4)$",
      "^font-(?:black|serif)$"
    ],
    "reasons": {
      "rounded-none": "Fluent Design uses subtle rounding (rounded-md to rounded-lg)",
      "border-4": "Fluent Design uses thin subtle borders (border), not heavy borders",
      "shadow-[4px_4px_0px": "Fluent Design uses soft acrylic-style shadows, not hard-edge",
      "font-serif": "Fluent Design uses Segoe UI-style sans-serif (font-sans)"
    }
  },
  "required": {
    "button": [
      "rounded-md",
      "shadow-[0_1.6px_3.6px_rgba(0,0,0,0.13),0_0.3px_0.9px_rgba(0,0,0,0.1)]",
      "transition-all",
      "duration-150",
      "ease-out",
      "font-semibold"
    ],
    "card": [
      "rounded-md",
      "md:rounded-lg",
      "border",
      "border-[#e1e1e1]",
      "shadow-[0_1.6px_3.6px_rgba(0,0,0,0.13),0_0.3px_0.9px_rgba(0,0,0,0.1)]",
      "bg-white"
    ],
    "input": [
      "rounded-md",
      "border",
      "border-[#8a8886]",
      "bg-white",
      "font-sans",
      "focus:border-[#0078d4]",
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
    "description": "Acrylic-style button with subtle shadows, rounded corners and smooth transitions",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-semibold",
        "rounded-md",
        "shadow-[0_1.6px_3.6px_rgba(0,0,0,0.13),0_0.3px_0.9px_rgba(0,0,0,0.1)]",
        "transition-all duration-150 ease-out"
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
          "bg-[#0078d4] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-white text-[#323130]",
          "border border-[#8a8886]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#0078d4]",
          "border border-[#0078d4]"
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
        "hover:shadow-[0_3.2px_7.2px_rgba(0,0,0,0.13),0_0.6px_1.8px_rgba(0,0,0,0.1)]",
        "hover:scale-[1.01]"
      ],
      "active": [
        "active:scale-[0.99]"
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
    "description": "Acrylic surface card with layered depth shadows and subtle borders",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "rounded-md md:rounded-lg",
        "border border-[#e1e1e1]",
        "shadow-[0_1.6px_3.6px_rgba(0,0,0,0.13),0_0.3px_0.9px_rgba(0,0,0,0.1)]",
        "transition-all duration-150 ease-out"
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
            "classes": "p-4 md:p-5"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-5 md:p-8"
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
      "acrylic": {
        "id": "acrylic",
        "label": "Acrylic",
        "labelZh": "亚克力",
        "classes": [
          "bg-white/80",
          "backdrop-blur-md"
        ]
      },
      "elevated": {
        "id": "elevated",
        "label": "Elevated",
        "labelZh": "浮起",
        "classes": [
          "shadow-[0_6.4px_14.4px_rgba(0,0,0,0.13),0_1.2px_3.6px_rgba(0,0,0,0.1)]"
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
        "hover:shadow-[0_6.4px_14.4px_rgba(0,0,0,0.18),0_1.2px_3.6px_rgba(0,0,0,0.14)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Clean input field with subtle border and Fluent-style focus indicator",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-md",
        "border border-[#8a8886]",
        "bg-white",
        "font-sans",
        "text-[#323130]",
        "placeholder:text-[#a19f9d]",
        "focus:outline-none",
        "transition-all duration-150 ease-out"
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
          "bg-[#f3f2f1] border-transparent"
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
        "focus:border-[#0078d4]",
        "focus:shadow-[0_0_0_1px_rgba(0,120,212,0.3)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed bg-[#f3f2f1]"
      ]
    }
  }
}
```

## 示例提示词

### Windows 风格设置面板

Fluent 风格的系统设置界面

```
用 Fluent Design 创建一个系统设置面板，要求：
1. 侧边导航栏
2. 亚克力背景效果
3. 卡片式设置项
4. 微软蓝色主题
5. 清晰的交互反馈
```

### SaaS 着陆页

生成 流利设计风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Fluent Design style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 流利设计风格的作品集页面

```
Create a portfolio showcase page using Fluent Design style with project grid, about section, contact form, and consistent visual language.
```

