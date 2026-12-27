# Linear 风格 (Linear Style)

**Slug**: `linear-style`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: Linear, 极简, 暗色, 开发者, 精确, 工具, minimal, clean, simple, 留白

---

## 简介

受 Linear 应用启发的极简暗色设计风格。精确的排版、克制的动效、开发者审美的极致表达。深色背景配合微妙的渐变和精细的边框。

## 设计理念

Linear Style 源自备受开发者推崇的项目管理工具 Linear。其设计理念是"每一个像素都有目的"。

核心理念：
- 深色优先：几乎纯黑的背景（#0a0a0b），让内容成为唯一焦点
- 精确排版：Inter 字体，letter-spacing 微调，恰到好处的行高
- 克制渐变：紫色渐变仅用于主要 CTA 和品牌元素
- 微妙边框：1px 的半透明白色边框划分层级
- 无多余装饰：没有阴影、没有圆角过大的元素、没有花哨的效果

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#5e6ad2`
- **次色 (Secondary)**: `#0a0a0b`
- **强调色 (Accent)**:
  - Accent 1: `#f2c94c`
  - Accent 2: `#27ae60`
  - Accent 3: `#eb5757`
  - Accent 4: `#2d9cdb`

## ✅ 应该做的 (Do's)

- 背景使用近黑 bg-[#0a0a0b] 或 bg-zinc-950
- 文字使用 text-white 和 text-zinc-400 双层级
- 边框使用 border border-white/10
- 按钮渐变 bg-gradient-to-r from-[#5e6ad2] to-[#8b5cf6]
- 字体使用 Inter，tracking-tight 或 -tracking-[0.01em]
- 交互使用 opacity 变化而非颜色变化 hover:text-white
- 圆角克制 rounded-lg 为最大值
- 使用 backdrop-blur-sm 为浮层增加质感

## ❌ 不应该做的 (Don'ts)

- 禁止使用白色/浅色背景（暗色是根基）
- 禁止使用彩色阴影或大面积阴影
- 禁止使用多种字体（只用 Inter）
- 禁止使用饱和度过高的颜色（除品牌紫色外）
- 禁止装饰性元素（渐变背景、blob、噪点纹理等）

## AI 开发规则

```
你是 Linear Style 设计专家。这种风格借鉴项目管理工具 Linear 的设计语言：精准、克制，并面向开发者。

## 绝对禁止

- 禁止使用白色/浅色背景（暗色是根基）
- 禁止使用彩色阴影或大面积阴影
- 禁止使用多种字体（只用 Inter）
- 禁止使用饱和度过高的颜色（除品牌紫色外）
- 禁止装饰性元素（渐变背景、blob、噪点纹理等）

## 必须遵守

- 背景使用近黑 bg-[#0a0a0b] 或 bg-zinc-950
- 文字使用 text-white 和 text-zinc-400 双层级
- 边框使用 border border-white/10
- 按钮渐变 bg-gradient-to-r from-[#5e6ad2] to-[#8b5cf6]
- 字体使用 Inter，tracking-tight 或 -tracking-[0.01em]
- 交互使用 opacity 变化而非颜色变化 hover:text-white
- 圆角克制 rounded-lg 为最大值
- 使用 backdrop-blur-sm 为浮层增加质感

## 绝对规则
- 背景始终使用深色：#0a0a0b 或 bg-zinc-950
- 正文颜色：主要文字使用 text-white，次要文字使用 text-zinc-400，三级文字使用 text-zinc-500/600
- 边框使用 border border-white/10，始终为 1px 且半透明
- 品牌色为 #5e6ad2（靛蓝紫），仅少量用于 CTA 和强调
- 仅使用 Inter 字体；tracking-tight；正文默认字号为 text-sm
- 圆角最大使用 rounded-lg；较小元素使用 rounded-md

## 交互模式
- hover 状态使用透明度变化：hover:opacity-90 或 hover:bg-white/[0.06]
- 过渡动画必须迅速：duration-150
- hover 时不使用缩放变换
- 焦点状态：focus:border-[#5e6ad2]/50

## 字体层级
- Hero：text-4xl font-semibold tracking-tight
- 区块标题：text-2xl font-semibold tracking-tight
- 正文：text-sm text-zinc-400
- 标签：text-xs text-zinc-500 font-medium uppercase tracking-wider
```

## 全局 CSS

```css
/* Linear Style Global Styles */
@layer base {
  body {
    @apply bg-[#0a0a0b] text-white antialiased;
    font-family: 'Inter', -apple-system, system-ui, sans-serif;
    -webkit-font-smoothing: antialiased;
    letter-spacing: -0.01em;
  }
}

@layer utilities {
  .linear-border {
    border: 1px solid rgba(255, 255, 255, 0.1);
  }

  .linear-surface {
    background: rgba(255, 255, 255, 0.03);
  }

  .linear-surface-hover {
    background: rgba(255, 255, 255, 0.06);
  }

  .linear-gradient {
    background: linear-gradient(to right, #5e6ad2, #8b5cf6);
  }
}
/* Linear Style Design Tokens */
:root {
  --linear-style-primary: #5e6ad2;
  --linear-style-secondary: #0a0a0b;
  --linear-style-accent: #f2c94c;
  --linear-style-glow: rgba(94, 106, 210, 0.3);
}

@keyframes linear-style-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes linear-style-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.linear-style-card {
  position: relative;
  overflow: hidden;
}

.linear-style-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(94, 106, 210, 0.05), transparent);
  pointer-events: none;
}

.linear-style-card:hover::before {
  opacity: 1;
}

.linear-style-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(94, 106, 210, 0.08);
}

.linear-style-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.linear-style-animate-in {
  animation: linear-style-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Linear 风格的渐变按钮

```jsx
<button className="px-4 py-2 bg-gradient-to-r from-[#5e6ad2] to-[#8b5cf6] text-white text-sm font-medium rounded-lg hover:opacity-90 active:opacity-80 transition-opacity duration-150">
  Create Issue
</button>
```

### 卡片

Linear 风格的暗色卡片

```jsx
<div className="rounded-lg border border-white/10 bg-white/[0.03] p-5 hover:bg-white/[0.06] transition-colors duration-150">
  <div className="flex items-center gap-3 mb-3">
    <div className="w-4 h-4 rounded-full border-2 border-[#5e6ad2]" />
    <span className="text-sm text-white font-medium">STY-142</span>
    <span className="ml-auto text-xs text-zinc-500">2h ago</span>
  </div>
  <h4 className="text-white text-sm mb-1.5">Add dark mode support for dashboard</h4>
  <p className="text-zinc-500 text-xs leading-relaxed">Implement theme switching with system preference detection and manual override.</p>
  <div className="mt-3 flex items-center gap-2">
    <span className="px-2 py-0.5 text-[10px] font-medium text-[#5e6ad2] bg-[#5e6ad2]/10 rounded">Feature</span>
    <span className="px-2 py-0.5 text-[10px] font-medium text-[#f2c94c] bg-[#f2c94c]/10 rounded">In Progress</span>
  </div>
</div>
```

### 输入框

Linear 风格的暗色输入框

```jsx
<div className="space-y-1.5">
  <label className="block text-zinc-400 text-xs font-medium">Issue title</label>
  <input
    type="text"
    className="w-full px-3 py-2 bg-white/[0.03] border border-white/10 rounded-lg text-white text-sm placeholder:text-zinc-600 focus:outline-none focus:border-[#5e6ad2]/50 focus:bg-white/[0.05] transition-all duration-150"
    placeholder="Enter a title..."
  />
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-white/10",
    "radius": "rounded-lg",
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
    "transition": "transition-all duration-150",
    "active": "active:opacity-80",
    "hoverTranslate": ""
  },
  "typography": {
    "heading": "font-sans font-semibold tracking-tight",
    "body": "font-sans text-sm",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl font-semibold tracking-tight",
      "h1": "text-2xl font-semibold tracking-tight",
      "h2": "text-xl font-semibold tracking-tight",
      "h3": "text-base font-medium tracking-tight",
      "body": "text-sm",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-12 md:py-20",
    "container": "px-4 md:px-8",
    "card": "p-5",
    "gap": {
      "sm": "gap-1.5",
      "md": "gap-3",
      "lg": "gap-5"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#0a0a0b]",
      "secondary": "bg-white/[0.03]",
      "accent": [
        "bg-[#5e6ad2]"
      ]
    },
    "text": {
      "primary": "text-white",
      "secondary": "text-zinc-400",
      "muted": "text-zinc-500"
    },
    "button": {
      "primary": "bg-gradient-to-r from-[#5e6ad2] to-[#8b5cf6] text-white",
      "secondary": "bg-white/[0.03] text-white border border-white/10",
      "danger": "bg-[#eb5757] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "bg-white",
      "bg-gray-50",
      "bg-gray-100",
      "bg-slate-50",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "shadow-purple-500/20",
      "shadow-indigo-500/20",
      "font-serif",
      "font-mono",
      "text-pink-400",
      "text-green-400",
      "text-orange-400"
    ],
    "patterns": [
      "^bg-(?:white|gray-(?:50|100)|slate-50)$",
      "^rounded-(?:2xl|3xl|full)$",
      "^shadow-(?:sm|md|lg|xl|2xl)$",
      "^shadow-.*\\/\\d+$",
      "^font-(?:serif|mono)$"
    ],
    "reasons": {
      "bg-white": "Linear Style uses dark backgrounds only (#0a0a0b)",
      "rounded-2xl": "Linear Style uses rounded-lg max for restrained aesthetics",
      "shadow-sm": "Linear Style avoids shadows entirely; uses borders for hierarchy",
      "font-serif": "Linear Style uses Inter (sans-serif) exclusively",
      "font-mono": "Linear Style uses Inter (sans-serif) exclusively for UI text"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-medium",
      "text-sm",
      "transition-opacity",
      "duration-150"
    ],
    "card": [
      "rounded-lg",
      "border",
      "border-white/10",
      "bg-white/[0.03]"
    ],
    "input": [
      "rounded-lg",
      "border",
      "border-white/10",
      "bg-white/[0.03]",
      "text-white",
      "text-sm",
      "focus:outline-none",
      "focus:border-[#5e6ad2]/50"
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
    "description": "Linear-style gradient button with restrained hover opacity",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "text-sm",
        "rounded-lg",
        "transition-opacity duration-150"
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
            "classes": "px-5 py-2.5 text-sm"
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
          "bg-gradient-to-r from-[#5e6ad2] to-[#8b5cf6]",
          "text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-white/[0.03]",
          "text-white",
          "border border-white/10"
        ]
      },
      "ghost": {
        "id": "ghost",
        "label": "Ghost",
        "labelZh": "幽灵",
        "classes": [
          "bg-transparent",
          "text-zinc-400"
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
        "default": "Create Issue",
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
    "description": "Linear-style dark card with subtle border and surface background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-lg",
        "border border-white/10",
        "bg-white/[0.03]",
        "transition-colors duration-150"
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
            "classes": "p-6"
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
      "elevated": {
        "id": "elevated",
        "label": "Elevated",
        "labelZh": "浮起",
        "classes": [
          "bg-white/[0.05]"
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
        "default": "Card content goes here.",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-white/[0.06]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Linear-style dark input with subtle border and focus accent",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-lg",
        "border border-white/10",
        "bg-white/[0.03]",
        "text-white text-sm",
        "placeholder:text-zinc-600",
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
            "classes": "px-2.5 py-1.5 text-xs"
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
        "default": "Enter a title...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#5e6ad2]/50",
        "focus:bg-white/[0.05]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 项目管理 Dashboard

Linear 风格的项目看板，包含 issue 列表和状态管理

```
Create a project management dashboard in Linear style. Include a sidebar with workspace navigation, a main area with issue list (showing status icons, issue IDs, titles, labels, and assignees), and a top bar with filters. Use #0a0a0b background, border-white/10 borders, and #5e6ad2 for the primary action button.
```

### SaaS 着陆页

生成 Linear 风格风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Linear Style style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 Linear 风格风格的作品集页面

```
Create a portfolio showcase page using Linear Style style with project grid, about section, contact form, and consistent visual language.
```

