# 暗黑模式 (Dark Mode)

**Slug**: `dark-mode`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 暗黑, 深色, 夜间, 开发, 专业, 护眼, modern, contemporary, sleek, 现代

---

## 简介

优雅的深色界面设计，低对比度层次、微妙的边框和高亮。适合开发工具、专业应用、深夜阅读模式。

## 设计理念

Dark Mode 设计强调在深色背景上创造舒适的阅读体验和清晰的信息层次。

核心理念：
- 护眼舒适：降低屏幕亮度，减少视觉疲劳
- 层次分明：通过灰度和透明度区分层级
- 高亮聚焦：使用高亮色引导用户注意力
- 专业氛围：传达技术感和专业感

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#3b82f6`
- **次色 (Secondary)**: `#0f172a`
- **强调色 (Accent)**:
  - Accent 1: `#22c55e`
  - Accent 2: `#f59e0b`
  - Accent 3: `#ef4444`
  - Accent 4: `#2ab5e5`

## ✅ 应该做的 (Do's)

- 使用深色背景 bg-slate-900, bg-gray-900, bg-[#0f172a]
- 卡片使用略浅的背景 bg-slate-800/50，hover 时提亮 hover:bg-slate-800
- 边框使用低对比度 border-slate-700，hover 时照亮 hover:border-slate-500
- 文字使用 text-slate-100 主要, text-slate-400 次要，group-hover 时次要文字提亮 group-hover:text-slate-300
- 高亮色保持高饱和度 blue-500, green-500
- 按钮使用内发光 shadow-[inset_0_1px_0_rgba(255,255,255,0.15)] 模拟暗色光源
- 按钮必须有 active:scale-[0.98] 触觉按压确认
- 所有可交互元素必须有 focus:ring-2 focus:ring-offset-2 focus:ring-offset-slate-900
- 卡片 hover 时 hover:-translate-y-0.5 + 深色外阴影上浮
- 使用 rounded-lg 或 rounded-xl 圆角

## ❌ 不应该做的 (Don'ts)

- 禁止使用纯白文字 text-white（过于刺眼）
- 禁止使用高对比度边框
- 禁止使用纯黑背景 #000000（过于沉闷）
- 禁止在深色背景上使用深色文字
- 禁止高亮色使用过多
- 禁止阴影使用浅色（深色背景上用浅色阴影无法体现层次）
- 禁止按钮缺少 active:scale-[0.98]（按钮需要触觉确认，否则如同装饰）
- 禁止 focus:ring 缺少 focus:ring-offset-slate-900（暗色背景上焦点环必须与元素分离才可见）

## AI 开发规则

```
风格：Dark Mode（暗色模式）
类型：专业的暗色界面设计

必须使用：
- 深色背景：bg-slate-900、bg-gray-900、bg-[#0f172a]
- 卡片背景：静止时 bg-slate-800/50（半透明），hover 时 bg-slate-800
- 低对比度边框：静止时 border-slate-700，hover 时 border-slate-500（边框点亮效果）
- 文字层级：text-slate-100（主要）、text-slate-400（次要）；次要文字 hover 时提亮为 group-hover:text-slate-300
- 高饱和度强调色：blue-500、green-500
- 按钮的内嵌顶边高光：shadow-[inset_0_1px_0_rgba(255,255,255,0.15)]
- hover 状态：hover:bg-slate-800、hover:bg-white/5
- 标准圆角：rounded-lg、rounded-xl

必须避免：
- 纯白色文字（过于刺眼）
- 高对比度边框
- 禁止纯黑色背景（#000000）
- 深色背景上使用深色文字
- 过多的高亮颜色
- 浅色阴影（浅色阴影在深色背景上不可见）
- 按钮缺少 active:scale-[0.98]（没有触觉确认）
- focus:ring 缺少 focus:ring-offset-slate-900（焦点环在深色背景上不可见）

色彩层级：
- 背景：slate-900（#0f172a）
- 表面：slate-800/50 → hover 时 slate-800
- 边框：slate-700 → hover 时 slate-500
- 主要文字：slate-100 → group-hover 时 white
- 次要文字：slate-400 → group-hover 时 slate-300
- 强调色：blue-500、green-500

字体排版：
- 标题：font-semibold text-slate-100
- 正文：text-slate-300 或 text-slate-400

## 绝对禁止

- 禁止使用纯白文字 text-white（过于刺眼）
- 禁止使用高对比度边框
- 禁止使用纯黑背景 #000000（过于沉闷）
- 禁止在深色背景上使用深色文字
- 禁止高亮色使用过多
- 禁止阴影使用浅色（深色背景上用浅色阴影无法体现层次）
- 禁止按钮缺少 active:scale-[0.98]（按钮需要触觉确认，否则如同装饰）
- 禁止 focus:ring 缺少 focus:ring-offset-slate-900（暗色背景上焦点环必须与元素分离才可见）

## 必须遵守

- 使用深色背景 bg-slate-900, bg-gray-900, bg-[#0f172a]
- 卡片使用略浅的背景 bg-slate-800/50，hover 时提亮 hover:bg-slate-800
- 边框使用低对比度 border-slate-700，hover 时照亮 hover:border-slate-500
- 文字使用 text-slate-100 主要, text-slate-400 次要，group-hover 时次要文字提亮 group-hover:text-slate-300
- 高亮色保持高饱和度 blue-500, green-500
- 按钮使用内发光 shadow-[inset_0_1px_0_rgba(255,255,255,0.15)] 模拟暗色光源
- 按钮必须有 active:scale-[0.98] 触觉按压确认
- 所有可交互元素必须有 focus:ring-2 focus:ring-offset-2 focus:ring-offset-slate-900
- 卡片 hover 时 hover:-translate-y-0.5 + 深色外阴影上浮
- 使用 rounded-lg 或 rounded-xl 圆角

## 动效与交互规则

- 光照物理：hover 时，边框从 slate-700 提亮到 slate-500（hover:border-slate-500）。这模拟的是附近光源照亮卡片边缘的效果——而不是背景色的变化。再配合 hover:bg-slate-800（表面轻微提亮），整体效果就是表面正在捕捉光线。
- 文字点亮：次要文字（text-slate-400）过渡为 group-hover:text-slate-300。标题文字（text-slate-200）过渡为 group-hover:text-white。使用 transition-colors duration-200。卡片必须使用 group 类。
- 内嵌高光按钮：主要按钮静止时使用 shadow-[inset_0_1px_0_rgba(255,255,255,0.15)]（顶边高光，模拟头顶光源）。hover 时：shadow-[inset_0_1px_0_rgba(255,255,255,0.2),0_0_10px_rgba(59,130,246,0.3)]——光晕增强并向外扩散。active 时：shadow-[inset_0_2px_4px_rgba(0,0,0,0.3)]——内凹阴影模拟按钮被物理按下的效果。
- 触觉确认：所有按钮都必须使用 active:scale-[0.98]。这 2% 的缩放幅度是"按下已发生"的最低限度信号。缺少它，深色按钮会显得完全没有反馈。
- 焦点环可见性：务必将 focus:ring-2 与 focus:ring-offset-2 focus:ring-offset-slate-900 搭配使用。缺少 ring-offset-slate-900，焦点环会与深色背景融为一体而变得不可见——违反 WCAG 2.1 AA。
- 卡片抬升：hover:-translate-y-0.5 + hover:shadow-[0_8px_30px_rgba(0,0,0,0.5)]——这一深色阴影强化了整体的暗色环境。切勿在深色背景上使用浅色阴影。
- 缓动：按钮和交互控件使用 duration-200 ease-out；卡片级过渡使用 duration-300 ease-out。时长永远不超过 duration-300。

## 自检清单

生成代码后，请逐项确认：
1. 所有按钮都有 active:scale-[0.98]
2. 所有可聚焦元素都有 focus:ring-2 focus:ring-{color}-500 focus:ring-offset-2 focus:ring-offset-slate-900
3. 卡片使用 group 类；文字使用 group-hover:text-* 实现点亮效果
4. 卡片 hover 时：边框提亮（hover:border-slate-500）+ 背景变亮（hover:bg-slate-800）+ hover:-translate-y-0.5
5. 按钮阴影：内嵌阴影表现光晕，深色阴影表现抬升
6. 任何地方都不使用浅色阴影
```

## 全局 CSS

```css
/* Dark Mode Global Styles */
@layer base {
  body {
    @apply bg-slate-900 text-slate-100 antialiased;
  }

  h1, h2, h3, h4 {
    @apply font-semibold text-slate-100;
  }

  ::selection {
    @apply bg-blue-600 text-white;
  }
}

/* Subtle glow for focus states */
.dark-focus-glow:focus {
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.3);
}
/* Dark Mode Design Tokens */
:root {
  --dark-mode-primary: #3b82f6;
  --dark-mode-secondary: #0f172a;
  --dark-mode-accent: #22c55e;
  --dark-mode-glow: rgba(59, 130, 246, 0.3);
}

@keyframes dark-mode-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes dark-mode-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.dark-mode-card {
  position: relative;
  overflow: hidden;
}

.dark-mode-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(59, 130, 246, 0.05), transparent);
  pointer-events: none;
}

.dark-mode-card:hover::before {
  opacity: 1;
}

.dark-mode-gradient {
  background: linear-gradient(135deg, #3b82f6, #22c55e);
}

.dark-mode-gradient-text {
  background: linear-gradient(135deg, #3b82f6, #22c55e);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.dark-mode-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(59, 130, 246, 0.08);
}

.dark-mode-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.dark-mode-animate-in {
  animation: dark-mode-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

暗黑模式三态按钮：顶边内发光模拟光源，hover 时蓝光晕外溢，active:scale-[0.98] 触觉按压，focus:ring-offset-slate-900 确保暗底焦点环可见

```jsx
{/* Primary Button — inset glow physics */}
<button className="
  px-4 py-2
  bg-blue-600 text-white
  rounded-lg font-medium
  shadow-[inset_0_1px_0_rgba(255,255,255,0.15)]
  hover:bg-blue-500
  hover:shadow-[inset_0_1px_0_rgba(255,255,255,0.2),0_0_10px_rgba(59,130,246,0.3)]
  focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 focus:ring-offset-slate-900
  active:scale-[0.98] active:shadow-[inset_0_2px_4px_rgba(0,0,0,0.3)]
  transition-all duration-200 ease-out
">
  Save Changes
</button>

{/* Secondary Button */}
<button className="
  px-4 py-2
  bg-slate-700 text-slate-200
  rounded-lg font-medium
  shadow-[inset_0_1px_0_rgba(255,255,255,0.08)]
  hover:bg-slate-600 hover:text-slate-100
  hover:shadow-[inset_0_1px_0_rgba(255,255,255,0.12)]
  focus:outline-none focus:ring-2 focus:ring-slate-500 focus:ring-offset-2 focus:ring-offset-slate-900
  active:scale-[0.98] active:shadow-[inset_0_2px_4px_rgba(0,0,0,0.4)]
  transition-all duration-200 ease-out
">
  Cancel
</button>

{/* Ghost Button */}
<button className="
  px-4 py-2
  text-slate-300
  rounded-lg font-medium
  hover:bg-white/5 hover:text-slate-100
  focus:outline-none focus:ring-2 focus:ring-slate-500 focus:ring-offset-2 focus:ring-offset-slate-900
  active:scale-[0.98] active:bg-white/10
  transition-all duration-200 ease-out
">
  Learn More
</button>

{/* Danger Button */}
<button className="
  px-4 py-2
  bg-red-600/20 text-red-400
  border border-red-500/30
  rounded-lg font-medium
  hover:bg-red-600/30 hover:border-red-500/50 hover:text-red-300
  focus:outline-none focus:ring-2 focus:ring-red-500 focus:ring-offset-2 focus:ring-offset-slate-900
  active:scale-[0.98]
  transition-all duration-200 ease-out
">
  Delete
</button>
```

### 卡片

暗黑模式卡片：group-hover 时边框照亮、次要文字提亮，模拟光源靠近效果；hover:-translate-y-0.5 + 深色外阴影上浮

```jsx
<div className="
  group
  bg-slate-800/50 border border-slate-700
  rounded-xl p-6
  hover:bg-slate-800 hover:border-slate-500 hover:-translate-y-0.5
  hover:shadow-[0_8px_30px_rgba(0,0,0,0.5)]
  transition-all duration-300 ease-out
  cursor-pointer
">
  <div className="flex items-center gap-3 mb-4">
    <div className="w-10 h-10 bg-blue-600/20 rounded-lg flex items-center justify-center
      group-hover:bg-blue-600/30 transition-colors duration-200">
      <svg className="w-5 h-5 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={1.5} d="M13 10V3L4 14h7v7l9-11h-7z" />
      </svg>
    </div>
    <h3 className="text-lg font-semibold text-slate-200 group-hover:text-white transition-colors duration-200">
      Feature Title
    </h3>
  </div>
  <p className="text-slate-400 leading-relaxed group-hover:text-slate-300 transition-colors duration-200">
    Description with comfortable contrast for night reading.
  </p>
</div>
```

### 输入框

暗黑模式输入框：聚焦时蓝色边框 + ring-offset-slate-900 确保焦点环可见

```jsx
<div className="space-y-1.5">
  <label className="block text-sm font-medium text-slate-300">Email</label>
  <input
    type="email"
    className="
      w-full px-3 py-2
      bg-slate-800 border border-slate-700
      rounded-lg text-slate-100
      placeholder:text-slate-500
      focus:outline-none focus:border-blue-500
      focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 focus:ring-offset-slate-900
      transition-all duration-200
    "
    placeholder="you@example.com"
  />
</div>
```

### 导航栏

暗黑模式顶部导航，链接 hover 时提亮，CTA 按钮带内发光和触觉反馈

```jsx
<nav className="bg-slate-900 border-b border-slate-800 px-6 py-3">
  <div className="max-w-6xl mx-auto flex items-center justify-between">
    <span className="text-lg font-semibold text-slate-100">DevTools</span>
    <div className="flex items-center gap-6">
      <a href="#" className="text-sm font-medium text-slate-400 hover:text-slate-100 transition-colors duration-200">Docs</a>
      <a href="#" className="text-sm font-medium text-slate-400 hover:text-slate-100 transition-colors duration-200">API</a>
      <a href="#" className="text-sm font-medium text-slate-400 hover:text-slate-100 transition-colors duration-200">Changelog</a>
    </div>
    <button className="
      px-4 py-2
      bg-blue-600 text-white text-sm
      rounded-lg font-medium
      shadow-[inset_0_1px_0_rgba(255,255,255,0.15)]
      hover:bg-blue-500 hover:shadow-[inset_0_1px_0_rgba(255,255,255,0.2),0_0_10px_rgba(59,130,246,0.3)]
      focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 focus:ring-offset-slate-900
      active:scale-[0.98]
      transition-all duration-200 ease-out
    ">
      Sign in
    </button>
  </div>
</nav>
```

### Hero 区块

暗黑模式 Hero：深色渐变背景，蓝色高亮强调字，双按钮 CTA 带完整三态交互

```jsx
<section className="bg-gradient-to-b from-slate-900 to-[#0f172a] py-24 px-4">
  <div className="max-w-4xl mx-auto text-center">
    <div className="inline-flex items-center gap-2 px-3 py-1 bg-blue-600/10 text-blue-400 rounded-full text-sm font-medium mb-6 border border-blue-500/20">
      <span className="w-1.5 h-1.5 rounded-full bg-blue-400" />
      Now in beta
    </div>
    <h1 className="text-4xl md:text-6xl font-bold text-slate-100 tracking-tight mb-6 leading-tight">
      Built for developers<br />
      <span className="text-blue-400">who ship at night.</span>
    </h1>
    <p className="text-lg text-slate-400 max-w-2xl mx-auto mb-10 leading-relaxed">
      A professional toolkit optimized for low-light environments and extended coding sessions.
    </p>
    <div className="flex flex-col sm:flex-row items-center justify-center gap-3">
      <button className="
        px-6 py-3
        bg-blue-600 text-white
        rounded-lg font-medium
        shadow-[inset_0_1px_0_rgba(255,255,255,0.15)]
        hover:bg-blue-500 hover:shadow-[inset_0_1px_0_rgba(255,255,255,0.2),0_0_15px_rgba(59,130,246,0.4)]
        focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 focus:ring-offset-slate-900
        active:scale-[0.98] active:shadow-[inset_0_2px_4px_rgba(0,0,0,0.3)]
        transition-all duration-200 ease-out
      ">
        Get started free
      </button>
      <button className="
        px-6 py-3
        bg-slate-800 text-slate-200
        border border-slate-700
        rounded-lg font-medium
        hover:bg-slate-700 hover:border-slate-600 hover:text-slate-100
        focus:outline-none focus:ring-2 focus:ring-slate-500 focus:ring-offset-2 focus:ring-offset-slate-900
        active:scale-[0.98]
        transition-all duration-200 ease-out
      ">
        View demo
      </button>
    </div>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-slate-700",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-lg shadow-black/20",
    "none": "shadow-none",
    "hover": "shadow-none",
    "focus": "ring-1 ring-blue-500",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-colors duration-200",
    "active": "active:scale-95",
    "hoverOpacity": "hover:bg-slate-700"
  },
  "typography": {
    "heading": "font-semibold",
    "body": "font-normal",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-5xl lg:text-6xl",
      "h1": "text-3xl md:text-4xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-12 md:py-16 lg:py-20",
    "container": "px-4 md:px-6 lg:px-8",
    "card": "p-6",
    "gap": {
      "sm": "gap-4",
      "md": "gap-6",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-slate-900",
      "secondary": "bg-slate-800",
      "accent": [
        "bg-blue-600",
        "bg-green-500",
        "bg-amber-500"
      ]
    },
    "text": {
      "primary": "text-slate-100",
      "secondary": "text-slate-300",
      "muted": "text-slate-400"
    },
    "button": {
      "primary": "bg-blue-600 text-white hover:bg-blue-500",
      "secondary": "bg-slate-700 text-slate-200 hover:bg-slate-600",
      "danger": "bg-red-600/20 text-red-400 border border-red-500/30"
    }
  },
  "forbidden": {
    "classes": [
      "bg-white",
      "bg-gray-50",
      "border-black",
      "shadow-white",
      "bg-black"
    ],
    "patterns": [
      "^bg-gray-[1-3]00",
      "^bg-black$"
    ],
    "reasons": {
      "bg-white": "Dark mode uses dark backgrounds",
      "bg-black": "Use bg-slate-900 for better depth"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-medium",
      "transition-all",
      "duration-200"
    ],
    "card": [
      "bg-gray-800",
      "border",
      "border-gray-700",
      "rounded-lg"
    ],
    "input": [
      "bg-gray-800",
      "border",
      "border-gray-700",
      "rounded-lg",
      "text-gray-100",
      "placeholder:text-gray-500",
      "focus:border-blue-500",
      "focus:ring-2",
      "focus:ring-blue-500/30"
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
    "description": "Dark background button with light text and subtle glow border",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "rounded-lg",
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
            "classes": "px-4 py-2 md:px-6 md:py-2.5 text-sm md:text-base"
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
          "bg-[#1f2937] text-white",
          "border border-gray-600"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-blue-600 text-white"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-gray-300",
          "border border-gray-600"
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
        "hover:bg-gray-700",
        "hover:border-gray-500"
      ],
      "active": [
        "active:bg-gray-800"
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
    "description": "Dark card with thin border and subtle shadow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-gray-800",
        "rounded-lg",
        "border border-gray-700",
        "text-gray-100",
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
        "trueClasses": "hover:-translate-y-0.5 cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-lg shadow-black/20"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "border-blue-500/30",
          "shadow-lg shadow-blue-500/10"
        ]
      },
      "elevated": {
        "id": "elevated",
        "label": "Elevated",
        "labelZh": "悬浮",
        "classes": [
          "bg-gray-750 shadow-xl shadow-black/30"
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
        "hover:border-gray-600",
        "hover:shadow-xl hover:shadow-black/30"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark input with light text and glowing focus ring",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-gray-800",
        "rounded-lg",
        "border border-gray-700",
        "text-gray-100",
        "placeholder:text-gray-500",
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
            "classes": "px-2.5 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-2 md:px-4 md:py-2.5 text-sm md:text-base"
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
      "filled": {
        "id": "filled",
        "label": "Filled",
        "labelZh": "填充",
        "classes": [
          "bg-gray-900"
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
        "focus:border-blue-500",
        "focus:ring-2 focus:ring-blue-500/30"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed bg-gray-900"
      ]
    }
  }
}
```

## 示例提示词

### 开发者仪表板

生成暗色开发者仪表板

```
Create a developer dashboard using Dark Mode style:
- Sidebar navigation with slate-800 background
- Main content on slate-900
- Metric cards with subtle borders
- Code blocks with syntax highlighting
- Status indicators with colored dots
- Blue accent for primary actions
- Comfortable contrast for long sessions
```

### SaaS 着陆页

生成 暗黑模式风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Dark Mode style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 暗黑模式风格的作品集页面

```
Create a portfolio showcase page using Dark Mode style with project grid, about section, contact form, and consistent visual language.
```

