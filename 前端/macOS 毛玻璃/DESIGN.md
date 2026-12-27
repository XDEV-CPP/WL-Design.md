# macOS 毛玻璃 (macOS Vibrancy)

**Slug**: `macos-vibrancy`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: macOS, 原生, 暗色, 毛玻璃, 桌面, vibrancy, 侧边栏, modern, contemporary, sleek

---

## 简介

macOS 原生暗色毛玻璃风格。通过多层深灰面板、系统级 backdrop-blur 和极度克制的装饰，还原桌面应用的沉稳质感。

## 设计理念

macOS Vibrancy 是 Apple 桌面应用设计语言的 Web 还原。它的核心不是炫技，而是克制。

核心理念：
- 层级即色彩：不用渐变和发光，纯靠背景深浅区分层级（#1c1c1e -> #2c2c2e -> #3a3a3c）
- 系统级模糊：侧边栏使用 backdrop-blur 让底层内容微微透出，模拟 NSVisualEffectView
- 排版驱动：衬线标题 + 无衬线正文 + 等宽代码，三种字体各司其职
- 1px 哲学：所有分隔都是 1px 半透明边框，不用阴影制造深度
- 无装饰主义：没有渐变、没有发光、没有动画，内容本身就是装饰

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#3a3a3c`
- **次色 (Secondary)**: `#1c1c1e`
- **强调色 (Accent)**:
  - Accent 1: `#0a84ff`
  - Accent 2: `#30d158`
  - Accent 3: `#ff9f0a`
  - Accent 4: `#ff453a`

## ✅ 应该做的 (Do's)

- Use three-depth dark gray system: #1c1c1e (deepest) -> #2c2c2e -> #3a3a3c (lightest)
- Sidebar uses backdrop-blur-xl with bg-[#1c1c1e]/80 for vibrancy effect
- All borders are 1px border-white/8 to border-white/12, never thicker
- Headings use serif font (Georgia, serif), body uses system sans-serif
- Transitions are subtle: duration-200 ease-out, colors only
- Active nav items use slightly lighter background bg-white/8 to bg-white/12
- Code blocks use monospace font with bg-[#1c1c1e] background
- System accent color #0a84ff for interactive highlights

## ❌ 不应该做的 (Don'ts)

- No gradients on any element (backgrounds are solid dark grays)
- No glow effects, no box-shadow larger than 2px spread
- No decorative animations (pulse, bounce, spin)
- No rounded-3xl or rounded-full (max rounded-xl)
- No bright accent colors as backgrounds (only for text highlights)
- No borders thicker than 1px

## AI 开发规则

```
你是一位专精于 macOS Vibrancy 风格的前端开发专家。所有代码都必须遵循以下规范：

## 绝对禁止

- No gradients on any element (backgrounds are solid dark grays)
- No glow effects, no box-shadow larger than 2px spread
- No decorative animations (pulse, bounce, spin)
- No rounded-3xl or rounded-full (max rounded-xl)
- No bright accent colors as backgrounds (only for text highlights)
- No borders thicker than 1px

## 必须遵守

- Use three-depth dark gray system: #1c1c1e (deepest) -> #2c2c2e -> #3a3a3c (lightest)
- Sidebar uses backdrop-blur-xl with bg-[#1c1c1e]/80 for vibrancy effect
- All borders are 1px border-white/8 to border-white/12, never thicker
- Headings use serif font (Georgia, serif), body uses system sans-serif
- Transitions are subtle: duration-200 ease-out, colors only
- Active nav items use slightly lighter background bg-white/8 to bg-white/12
- Code blocks use monospace font with bg-[#1c1c1e] background
- System accent color #0a84ff for interactive highlights

## 绝对规则

- 背景色只能从三级深度系统中选取：#1c1c1e（最深）、#2c2c2e（中间）、#3a3a3c（表面）
- 任何元素都不使用渐变
- 不使用发光效果或大尺寸阴影
- 不使用装饰性动画
- 所有边框都是 1px，透明度在 white/8 到 white/12 之间
- 圆角最大只到 rounded-xl，禁止使用 rounded-3xl 或 rounded-full
- 过渡只作用于颜色，duration-200，ease-out

## 排版

- 标题：衬线字体（Georgia、"Times New Roman"、serif）
- 正文：系统无衬线字体（-apple-system、BlinkMacSystemFont、sans-serif）
- 代码：等宽字体（SF Mono、Menlo、monospace）
- 文字颜色：white/95（主要）、white/70（次要）、white/40（弱化）

## 布局

- 三栏结构：侧边栏（最深）| 中间面板 | 内容区（最浅）
- 侧边栏：bg-[#1c1c1e]/80 backdrop-blur-xl，border-r border-white/8
- 中间面板：bg-[#2c2c2e]，border-r border-white/8
- 内容区：bg-[#2c2c2e] 或 bg-[#3a3a3c]

## 交互

- Hover：背景轻微提亮（bg-white/5 到 bg-white/8）
- 激活态导航项：bg-white/10 配 text-white/95
- Focus：border-white/25 或使用强调色的 ring
- 不使用 hover 上浮，不使用缩放变换

## 自检

1. 任何位置都没有渐变
2. 阴影不超过 2px
3. 只使用 1px 边框
4. 正确使用三级深度灰阶系统
5. 标题用衬线字体，正文用无衬线字体
6. 过渡效果克制（duration-200，只针对颜色）
```

## 全局 CSS

```css
/* macOS Vibrancy Global Styles */

:root {
  --mv-bg-deep: #1c1c1e;
  --mv-bg-mid: #2c2c2e;
  --mv-bg-surface: #3a3a3c;
  --mv-border: rgba(255, 255, 255, 0.08);
  --mv-text: rgba(255, 255, 255, 0.95);
  --mv-text-secondary: rgba(255, 255, 255, 0.7);
  --mv-text-muted: rgba(255, 255, 255, 0.4);
  --mv-accent: #0a84ff;
}

.mv-sidebar {
  background: rgba(28, 28, 30, 0.8);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-right: 1px solid var(--mv-border);
}

.mv-panel {
  background: var(--mv-bg-mid);
  border: 1px solid var(--mv-border);
}
@keyframes macos-vibrancy-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes macos-vibrancy-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.macos-vibrancy-card {
  position: relative;
  overflow: hidden;
}

.macos-vibrancy-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(58, 58, 60, 0.05), transparent);
  pointer-events: none;
}

.macos-vibrancy-card:hover::before {
  opacity: 1;
}

.macos-vibrancy-gradient {
  background: linear-gradient(135deg, #3a3a3c, #0a84ff);
}

.macos-vibrancy-gradient-text {
  background: linear-gradient(135deg, #3a3a3c, #0a84ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.macos-vibrancy-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.macos-vibrancy-animate-in {
  animation: macos-vibrancy-fade-in 0.5s ease-out both;
}
```

## 组件示例

### Button

Restrained dark button with subtle hover state

```jsx
<button className="
  px-4 py-2
  bg-[#3a3a3c] text-white/90
  rounded-lg
  text-sm font-medium
  hover:bg-[#48484a]
  active:opacity-80
  transition-colors duration-200
">
  Save Changes
</button>
```

### Card

Dark panel with 1px border, no shadow

```jsx
<div className="
  bg-[#2c2c2e]
  border border-white/8
  rounded-xl
  p-6
  hover:border-white/12
  transition-colors duration-200
">
  <h3 className="font-serif text-lg font-semibold text-white/95 mb-2">
    Panel Title
  </h3>
  <p className="text-sm text-white/60 leading-relaxed">
    Content sits quietly on dark surfaces.
  </p>
</div>
```

### Input

Dark inset input with subtle focus ring

```jsx
<input
  type="text"
  placeholder="Search..."
  className="
    w-full px-3 py-2
    bg-[#1c1c1e] text-white/90
    border border-white/10
    rounded-lg text-sm
    placeholder-white/30
    focus:outline-none focus:border-white/25
    transition-colors duration-200
  "
/>
```

### Sidebar

macOS-style sidebar with vibrancy blur

```jsx
<aside className="
  w-56 h-screen
  bg-[#1c1c1e]/80 backdrop-blur-xl
  border-r border-white/8
  p-3 flex flex-col gap-1
">
  <a href="#" className="
    px-3 py-2 rounded-lg text-sm
    bg-white/10 text-white/95
  ">
    Dashboard
  </a>
  <a href="#" className="
    px-3 py-2 rounded-lg text-sm
    text-white/55 hover:text-white/80 hover:bg-white/5
    transition-colors duration-200
  ">
    Settings
  </a>
</aside>
```

### Hero

Three-panel layout with sidebar vibrancy

```jsx
<div className="flex h-screen bg-[#1c1c1e]">
  <aside className="w-56 bg-[#1c1c1e]/80 backdrop-blur-xl border-r border-white/8 p-4">
    <h2 className="font-serif text-sm font-semibold text-white/50 uppercase tracking-wider mb-4">
      Navigation
    </h2>
    <nav className="space-y-1">
      <a href="#" className="block px-3 py-2 rounded-lg text-sm bg-white/10 text-white/95">Home</a>
      <a href="#" className="block px-3 py-2 rounded-lg text-sm text-white/55 hover:bg-white/5">About</a>
    </nav>
  </aside>
  <main className="flex-1 bg-[#2c2c2e] p-8">
    <h1 className="font-serif text-3xl font-bold text-white/95 mb-4">
      Content Area
    </h1>
    <p className="text-white/60 text-sm leading-relaxed max-w-lg">
      The main content sits on a slightly lighter surface.
    </p>
  </main>
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-white/10",
    "radius": "rounded-xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-[0_1px_0_rgba(255,255,255,0.05)]",
    "lg": "shadow-[0_2px_8px_rgba(0,0,0,0.3)]",
    "none": "shadow-none",
    "hover": "hover:shadow-none",
    "focus": "focus:shadow-[0_0_0_2px_rgba(100,100,255,0.3)]",
    "colored": {
      "inner": "shadow-none",
      "glow": "shadow-none",
      "blue": "shadow-[0_0_0_2px_rgba(50,130,246,0.4)]",
      "green": "shadow-[0_0_0_2px_rgba(52,199,89,0.4)]"
    }
  },
  "interaction": {
    "transition": "transition-colors duration-200 ease-out",
    "active": "active:opacity-80",
    "hoverOpacity": "hover:bg-white/8"
  },
  "typography": {
    "heading": "font-serif font-semibold text-white/95",
    "body": "text-white/70",
    "mono": "font-mono text-white/80",
    "sizes": {
      "hero": "text-3xl md:text-5xl",
      "h1": "text-2xl md:text-4xl",
      "h2": "text-xl md:text-2xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm",
      "small": "text-xs"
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
      "primary": "bg-[#1c1c1e]",
      "secondary": "bg-[#2c2c2e]",
      "accent": [
        "bg-[#3a3a3c]",
        "bg-blue-600",
        "bg-indigo-600"
      ]
    },
    "text": {
      "primary": "text-white/95",
      "secondary": "text-white/70",
      "muted": "text-white/40"
    },
    "button": {
      "primary": "bg-[#3a3a3c] text-white/90",
      "secondary": "bg-transparent text-white/70 border border-white/12"
    }
  },
  "forbidden": {
    "classes": [
      "bg-gradient-to-r",
      "bg-gradient-to-br",
      "bg-gradient-to-l",
      "shadow-xl",
      "shadow-2xl",
      "shadow-lg",
      "rounded-3xl",
      "rounded-full",
      "text-yellow-400",
      "text-pink-500",
      "text-green-400",
      "animate-pulse",
      "animate-bounce",
      "border-2",
      "border-4"
    ],
    "patterns": [
      "^bg-gradient",
      "^shadow-(xl|2xl|lg)$",
      "^rounded-(3xl|full)$",
      "^animate-",
      "^border-[2-9]$"
    ],
    "reasons": {
      "bg-gradient-to-r": "macOS Vibrancy uses solid dark backgrounds, not gradients",
      "shadow-xl": "macOS Vibrancy uses minimal shadows, depth comes from background layers",
      "rounded-3xl": "macOS Vibrancy uses moderate rounding (rounded-lg to rounded-xl)",
      "animate-pulse": "macOS Vibrancy avoids decorative animations",
      "border-2": "macOS Vibrancy uses 1px borders only"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "transition-colors",
      "duration-200"
    ],
    "card": [
      "bg-[#2c2c2e]",
      "border",
      "border-white/8",
      "rounded-xl"
    ],
    "input": [
      "bg-[#1c1c1e]",
      "border",
      "border-white/10",
      "rounded-lg",
      "text-white/90",
      "placeholder-white/30",
      "focus:outline-none",
      "focus:border-white/25",
      "transition-colors",
      "duration-200"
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
    "description": "Restrained dark button with subtle hover",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "rounded-lg",
        "transition-colors duration-200",
        "text-sm"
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
            "classes": "px-3 py-1.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-2.5 text-sm"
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
          "bg-[#3a3a3c] text-white/90 hover:bg-[#48484a]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#0a84ff] text-white hover:bg-[#0a84ff]/85"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "描边",
        "classes": [
          "bg-transparent text-white/70 border border-white/12 hover:bg-white/5 hover:text-white/90"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "type": "text",
        "default": "Save Changes",
        "required": true
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#48484a]"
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
    "description": "Dark panel with 1px border",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#2c2c2e]",
        "border border-white/8",
        "rounded-xl",
        "transition-colors duration-200"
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
            "classes": "p-4"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-6"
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
        "classes": [
          "hover:border-white/12"
        ]
      },
      "surface": {
        "id": "surface",
        "label": "Surface",
        "labelZh": "表面",
        "classes": [
          "bg-[#3a3a3c] hover:border-white/15"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "type": "text",
        "default": "Panel Title",
        "required": false
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "type": "children",
        "default": "Content on dark surface.",
        "required": true
      }
    ],
    "states": {
      "hover": [
        "hover:border-white/12"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark inset input with subtle focus",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "bg-[#1c1c1e]",
        "border border-white/10",
        "rounded-lg",
        "text-white/90 placeholder-white/30",
        "text-sm",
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
            "classes": "px-3 py-1.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-2 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-2.5 text-sm"
          }
        ],
        "default": "md"
      },
      {
        "id": "fullWidth",
        "label": "Full Width",
        "labelZh": "全宽",
        "type": "boolean",
        "default": true,
        "trueClasses": "w-full"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "focus:outline-none focus:border-white/25"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "type": "text",
        "default": "Search...",
        "required": false
      }
    ],
    "states": {
      "focus": [
        "focus:outline-none focus:border-white/25"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### macOS Settings App

macOS 风格的设置页面

```
Create a macOS Vibrancy settings page with:
1. Left sidebar: bg-[#1c1c1e]/80 backdrop-blur-xl, navigation items with icons
2. Active item: bg-white/10 rounded-lg
3. Main content: bg-[#2c2c2e], settings sections with 1px borders
4. Toggle switches, input fields, dropdown selects
5. All text white/95 for labels, white/60 for descriptions
6. No gradients, no shadows, no animations
```

### Code Editor

macOS 风格的代码编辑器

```
Create a macOS Vibrancy code editor layout with:
1. File tree sidebar: bg-[#1c1c1e]/80 backdrop-blur-xl, tree items with indent
2. Editor area: bg-[#2c2c2e], monospace font, line numbers in white/30
3. Tab bar: bg-[#2c2c2e] border-b border-white/8, active tab slightly lighter
4. Status bar: bg-[#1c1c1e] border-t border-white/8, small text
5. All borders 1px, no shadows, no gradients
```

### Chat Application

macOS 风格的聊天应用

```
Create a macOS Vibrancy chat app with:
1. Conversation list sidebar: bg-[#1c1c1e]/80 backdrop-blur-xl
2. Chat area: bg-[#2c2c2e], messages in bg-[#3a3a3c] rounded-xl
3. Input bar: bg-[#1c1c1e] border-t border-white/8
4. Search bar in sidebar: bg-[#1c1c1e] rounded-lg
5. Timestamps in white/40, names in white/90
6. No gradients, no glow, 1px borders only
```

