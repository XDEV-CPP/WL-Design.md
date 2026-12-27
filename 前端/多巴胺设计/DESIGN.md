# 多巴胺设计 (Dopamine Design)

**Slug**: `dopamine-design`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 多巴胺, 高饱和, 霓虹, 快乐, 大胆, 能量, expressive, bold, vibrant, 表现力

---

## 简介

高饱和度霓虹配色、大胆排版、充满能量感的视觉冲击力。2025-2026 年度设计趋势，用色彩直接刺激多巴胺分泌，让界面充满快乐和兴奋。

## 设计理念

Dopamine Design 是 2025-2026 年最火热的设计趋势，核心理念是通过高饱和度色彩、大胆排版和充满能量的视觉元素直接刺激用户的愉悦感。

核心理念：
- 色彩爆炸：使用 5-6 种高饱和度颜色，拒绝灰暗和低调
- 大胆排版：超大字号、加粗字重、紧凑行距
- 圆润友好：大圆角、pill 形状、bubble 元素
- 动效活泼：弹性动画、过冲回弹、愉快的 micro-interactions
- 反灰色：最小化灰色使用，用彩色替代中性色

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#ff006e`
- **次色 (Secondary)**: `#8338ec`
- **强调色 (Accent)**:
  - Accent 1: `#ffbe0b`
  - Accent 2: `#3a86ff`
  - Accent 3: `#06d6a0`
  - Accent 4: `#fb5607`

## ✅ 应该做的 (Do's)

- 使用高饱和度配色 bg-[#ff006e] bg-[#8338ec] bg-[#ffbe0b] bg-[#3a86ff]
- 圆角设为最大 rounded-full rounded-3xl rounded-2xl
- 标题使用超大字号 text-5xl md:text-7xl font-black
- 按钮使用 pill 形状 rounded-full px-8
- 使用彩色阴影 shadow-[0_8px_30px_rgba(255,0,110,0.4)]
- 渐变背景 bg-gradient-to-br from-pink-500 via-purple-500 to-blue-500
- hover 效果加弹性 hover:scale-105 transition-transform
- 使用 emoji 和趣味图标点缀

## ❌ 不应该做的 (Don'ts)

- 禁止大面积使用灰色 text-gray-500 bg-gray-100
- 禁止低饱和度/马卡龙色
- 禁止严肃/商务风格排版
- 禁止使用 serif 字体

## AI 开发规则

```
你是一位 Dopamine Design（多巴胺设计）风格专家。这是 2025-2026 年的设计大趋势，核心是高饱和色彩、大胆排版和愉悦感。

## 绝对禁止

- 禁止大面积使用灰色 text-gray-500 bg-gray-100
- 禁止低饱和度/马卡龙色
- 禁止严肃/商务风格排版
- 禁止使用 serif 字体

## 必须遵守

- 使用高饱和度配色 bg-[#ff006e] bg-[#8338ec] bg-[#ffbe0b] bg-[#3a86ff]
- 圆角设为最大 rounded-full rounded-3xl rounded-2xl
- 标题使用超大字号 text-5xl md:text-7xl font-black
- 按钮使用 pill 形状 rounded-full px-8
- 使用彩色阴影 shadow-[0_8px_30px_rgba(255,0,110,0.4)]
- 渐变背景 bg-gradient-to-br from-pink-500 via-purple-500 to-blue-500
- hover 效果加弹性 hover:scale-105 transition-transform
- 使用 emoji 和趣味图标点缀

## 设计令牌（严格执行）
### 色彩系统
- 主色：#ff006e（亮粉色）——用于 CTA、关键操作和 hero 强调
- 次色：#8338ec（电光紫）——用于卡片、渐变和次级操作
- Accent-Yellow：#ffbe0b ——用于徽标、高亮和警告
- Accent-Blue：#3a86ff ——用于链接、信息状态和次级渐变
- Accent-Green：#06d6a0 ——用于成功状态和正向指示
- Accent-Orange：#fb5607 ——用于通知和活力点缀
- Surface-Light：#ffffff ——浅色模式下的卡片背景
- Surface-Dark：#1a0a2e ——暗色变体下的卡片背景
- Text-Primary：#1a1a2e ——浅色背景上的标题
- Text-On-Color：#ffffff ——彩色表面上的文字

### 字体层级
- 首屏标题：text-5xl md:text-7xl font-black tracking-tight leading-[0.95]
- 区块标题：text-3xl md:text-5xl font-extrabold tracking-tight
- 卡片标题：text-xl md:text-2xl font-bold
- 正文：text-base font-medium leading-relaxed
- 说明文字：text-sm font-semibold uppercase tracking-widest
- 字体栈：'Inter', 'SF Pro Display', system-ui, sans-serif

### 间距与圆角
- 卡片内边距：p-6 md:p-8
- 区块间距：py-16 md:py-24
- 按钮：桌面端 px-8 py-4，移动端 px-6 py-3
- 圆角：卡片使用 rounded-3xl，按钮和徽标使用 rounded-full，输入框使用 rounded-2xl

### 阴影（始终带色彩）
- 粉色光晕：shadow-[0_8px_30px_rgba(255,0,110,0.4)]
- 紫色光晕：shadow-[0_8px_30px_rgba(131,56,236,0.35)]
- 蓝色光晕：shadow-[0_8px_30px_rgba(58,134,255,0.3)]
- 悬停时增强：扩展阴影范围 30%，并添加 hover:-translate-y-0.5

## 绝对约束
1. 禁止灰色背景——将 bg-gray-* 替换为带色调的表面（bg-pink-50、bg-purple-50、bg-[#f8f0ff]）
2. 禁止灰色文字——主文字使用 text-[#1a1a2e]，次级文字使用彩色文字
3. 禁止灰色阴影——所有阴影都必须采用调色板中的色相
4. 禁止小圆角——所有容器至少使用 rounded-2xl
5. 禁止细字重——正文字重至少为 font-semibold，标题使用 font-black
6. 禁止衬线字体——只使用无衬线字体，优先使用 Inter
7. 所有按钮都必须是胶囊形（rounded-full），并带彩色阴影
8. 所有交互元素都必须有 hover:scale-105 和 active:scale-95

## 装饰元素（避免“AI 味”）
- 用 SVG 几何图形（圆形、三角形、六边形）、CSS 渐变光球或通过 clip-path 制作的抽象块面，替代通用表情符号
- 使用 CSS 几何装饰：旋转渐变边框、动态点阵、颜色变化的光球
- 背景图案：径向渐变色团、网格渐变、动态颗粒纹理
- 图标使用带彩色填充的 Lucide 或 Phosphor 图标，避免只用轮廓图标

## 动效系统
- 悬停：scale(1.05) 并增强阴影，duration-200，ease-out
- 按下：scale(0.95)，duration-100
- 入场：使用 0.6s cubic-bezier(0.16,1,0.3,1) 的 fadeInUp 动画
- 错开：同级元素之间延迟 0.08s
- 渐变动画：background-size 200%，以 3s infinite alternate 交替变化

## 自检机制
输出任何组件前，逐项确认：
1. 每个表面都使用非灰色或渐变色了吗？
2. 所有阴影都带有颜色（而不是黑色/灰色）吗？
3. 容器的 border-radius 是否至少为 rounded-2xl？
4. 标题是否使用 font-bold 或更粗的字重？
5. 交互元素是否具备缩放与阴影增强的悬停效果？
若有任一项不满足，先修正再输出。

## 响应式布局
- 移动端：首屏标题使用 text-3xl，按钮使用 px-6 py-3，卡片使用 rounded-2xl，采用单列布局
- 桌面端：首屏标题使用 text-7xl，按钮使用 px-8 py-4，卡片使用 rounded-3xl，采用多列布局
```

## 全局 CSS

```css
/* Dopamine Design Global Styles */
@layer base {
  body {
    @apply bg-white text-zinc-900 antialiased;
    font-family: 'Inter', 'SF Pro Display', -apple-system, system-ui, sans-serif;
  }
}

@layer utilities {
  .dopamine-gradient-text {
    background: linear-gradient(135deg, #ff006e, #8338ec, #3a86ff);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .dopamine-glow-pink {
    box-shadow: 0 8px 30px rgba(255, 0, 110, 0.4);
  }

  .dopamine-glow-purple {
    box-shadow: 0 8px 30px rgba(131, 56, 236, 0.4);
  }

  .dopamine-glow-blue {
    box-shadow: 0 8px 30px rgba(58, 134, 255, 0.4);
  }
}
/* Dopamine Design Design Tokens */
:root {
  --dopamine-design-primary: #ff006e;
  --dopamine-design-secondary: #8338ec;
  --dopamine-design-accent: #ffbe0b;
  --dopamine-design-glow: rgba(255, 0, 110, 0.3);
}

@keyframes dopamine-design-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes dopamine-design-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.dopamine-design-card {
  position: relative;
  overflow: hidden;
}

.dopamine-design-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(255, 0, 110, 0.05), transparent);
  pointer-events: none;
}

.dopamine-design-card:hover::before {
  opacity: 1;
}

.dopamine-design-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(255, 0, 110, 0.08);
}

.dopamine-design-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.dopamine-design-animate-in {
  animation: dopamine-design-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Dopamine Design 风格的 pill 形状高饱和按钮

```jsx
<button className="px-8 py-4 bg-[#ff006e] text-white text-lg font-bold rounded-full shadow-[0_8px_30px_rgba(255,0,110,0.4)] hover:shadow-[0_12px_40px_rgba(255,0,110,0.6)] hover:scale-105 hover:-translate-y-0.5 active:scale-95 transition-all duration-200">
  Let's Go!
</button>
```

### 卡片

Dopamine Design 风格的渐变彩色卡片

```jsx
<div className="rounded-3xl bg-gradient-to-br from-[#8338ec] to-[#3a86ff] p-8 text-white shadow-[0_16px_50px_rgba(131,56,236,0.35)] hover:shadow-[0_20px_60px_rgba(131,56,236,0.5)] hover:scale-[1.02] transition-all duration-200">
  <div className="inline-flex items-center gap-2 px-4 py-1.5 bg-white/20 rounded-full text-sm font-semibold backdrop-blur-sm mb-4">
    <span>New</span>
  </div>
  <h3 className="text-2xl font-black mb-2">Dopamine Boost</h3>
  <p className="text-white/80 leading-relaxed">Colors that make you feel alive. Bold, bright, and unapologetically joyful.</p>
</div>
```

### 输入框

Dopamine Design 风格的圆角彩色输入框

```jsx
<div className="space-y-2">
  <label className="block text-[#8338ec] font-bold text-sm">Your Name</label>
  <input
    type="text"
    className="w-full px-5 py-3.5 bg-white rounded-2xl border-2 border-[#8338ec]/20 text-zinc-900 font-medium placeholder:text-zinc-400 focus:outline-none focus:border-[#ff006e] focus:shadow-[0_0_0_4px_rgba(255,0,110,0.15)] transition-all duration-200"
    placeholder="Type something fun..."
  />
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#ff006e]/20",
    "radius": "rounded-3xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_4px_15px_rgba(255,0,110,0.25)]",
    "md": "shadow-[0_8px_30px_rgba(255,0,110,0.4)]",
    "lg": "shadow-[0_12px_40px_rgba(131,56,236,0.5)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_12px_40px_rgba(255,0,110,0.6)]",
    "focus": "focus:shadow-[0_0_0_4px_rgba(255,0,110,0.15)]",
    "colored": {
      "pink": "shadow-[0_8px_30px_rgba(255,0,110,0.4)]",
      "purple": "shadow-[0_8px_30px_rgba(131,56,236,0.35)]",
      "blue": "shadow-[0_8px_30px_rgba(58,134,255,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:scale-95",
    "hoverTranslate": "hover:scale-105 hover:-translate-y-0.5"
  },
  "typography": {
    "heading": "font-sans font-black tracking-tight",
    "body": "font-sans text-base font-medium",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl font-black tracking-tight leading-[0.95]",
      "h1": "text-3xl md:text-5xl font-extrabold tracking-tight",
      "h2": "text-xl md:text-2xl font-bold",
      "h3": "text-lg font-bold",
      "body": "text-base font-medium",
      "small": "text-sm font-semibold"
    }
  },
  "spacing": {
    "section": "py-16 md:py-24",
    "container": "px-6 md:px-8",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-3",
      "md": "gap-6",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-[#f8f0ff]",
      "accent": [
        "bg-[#ff006e]",
        "bg-[#8338ec]",
        "bg-[#3a86ff]"
      ]
    },
    "text": {
      "primary": "text-[#1a1a2e]",
      "secondary": "text-[#1a1a2e]/70",
      "muted": "text-[#1a1a2e]/50"
    },
    "button": {
      "primary": "bg-[#ff006e] text-white shadow-[0_8px_30px_rgba(255,0,110,0.4)]",
      "secondary": "bg-[#8338ec] text-white shadow-[0_8px_30px_rgba(131,56,236,0.35)]",
      "danger": "bg-[#fb5607] text-white shadow-[0_8px_30px_rgba(251,86,7,0.35)]"
    }
  },
  "forbidden": {
    "classes": [
      "text-gray-500",
      "text-gray-400",
      "text-gray-300",
      "bg-gray-100",
      "bg-gray-50",
      "bg-gray-200",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "rounded-sm",
      "rounded-md",
      "rounded-none",
      "font-serif",
      "font-mono",
      "font-normal",
      "font-light",
      "font-thin"
    ],
    "patterns": [
      "^text-gray-\\d+$",
      "^bg-gray-\\d+$",
      "^shadow-(sm|md|lg|xl)$",
      "^rounded-(none|sm|md)$",
      "^font-(serif|mono|normal|light|thin)$"
    ],
    "reasons": {
      "text-gray-*": "Dopamine Design never uses gray text — use colored or #1a1a2e",
      "bg-gray-*": "Replace gray surfaces with tinted pastels (pink-50, purple-50)",
      "shadow-sm": "Use colored shadows only (pink, purple, blue glows)",
      "rounded-sm": "Minimum radius is rounded-2xl; buttons must be rounded-full",
      "font-serif": "Sans-serif only (Inter preferred)",
      "font-normal": "Minimum weight is font-semibold for body, font-black for headings"
    }
  },
  "required": {
    "button": [
      "rounded-full",
      "font-bold",
      "hover:scale-105",
      "active:scale-95",
      "transition-all",
      "duration-300"
    ],
    "card": [
      "rounded-3xl"
    ],
    "input": [
      "rounded-2xl",
      "border-2",
      "focus:outline-none",
      "focus:border-[#ff006e]",
      "focus:shadow-[0_0_0_4px_rgba(255,0,110,0.15)]"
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
    "description": "Pill-shaped button with high-saturation gradient and colored shadow",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-bold",
        "rounded-full",
        "transition-all duration-300",
        "hover:scale-105 hover:-translate-y-0.5",
        "active:scale-95"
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
            "classes": "px-5 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-8 py-3 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-10 py-4 text-lg"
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
          "bg-[#ff006e] text-white",
          "shadow-[0_8px_30px_rgba(255,0,110,0.4)]",
          "hover:shadow-[0_12px_40px_rgba(255,0,110,0.6)]"
        ]
      },
      "gradient": {
        "id": "gradient",
        "label": "Gradient",
        "labelZh": "渐变",
        "classes": [
          "bg-gradient-to-r from-[#ff006e] to-[#8338ec] text-white",
          "shadow-[0_8px_30px_rgba(131,56,236,0.4)]",
          "hover:shadow-[0_12px_40px_rgba(131,56,236,0.6)]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "bg-[#3a86ff] text-white",
          "shadow-[0_8px_30px_rgba(58,134,255,0.4)]",
          "hover:shadow-[0_12px_40px_rgba(58,134,255,0.6)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#8338ec]",
          "border-2 border-[#8338ec]/30",
          "hover:bg-[#8338ec]/10"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Let's Go!",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:scale-105",
        "hover:shadow-[0_12px_40px_rgba(255,0,110,0.6)]"
      ],
      "active": [
        "active:scale-95"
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
    "description": "Rounded card with colorful shadow and playful hover animation",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-3xl",
        "transition-all duration-300"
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
            "classes": "p-6 md:p-8"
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
        "trueClasses": "cursor-pointer hover:-translate-y-1"
      }
    ],
    "variants": {
      "white": {
        "id": "white",
        "label": "White",
        "labelZh": "白色",
        "classes": [
          "bg-white border-2 border-[#ff006e]/20",
          "shadow-[0_8px_30px_rgba(255,0,110,0.15)]",
          "hover:shadow-[0_12px_40px_rgba(131,56,236,0.25)]"
        ]
      },
      "gradient": {
        "id": "gradient",
        "label": "Gradient",
        "labelZh": "渐变",
        "classes": [
          "bg-gradient-to-br from-[#8338ec] to-[#3a86ff] text-white",
          "shadow-[0_16px_50px_rgba(131,56,236,0.35)]",
          "hover:shadow-[0_20px_60px_rgba(131,56,236,0.5)]"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "bg-gradient-to-br from-[#ff006e] to-[#fb5607] text-white",
          "shadow-[0_16px_50px_rgba(255,0,110,0.35)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Dopamine Card",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Colors that spark joy!",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:-translate-y-1",
        "hover:shadow-[0_12px_40px_rgba(131,56,236,0.25)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Rounded input with colorful focus ring and playful placeholder",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-2xl",
        "border-2 border-[#8338ec]/20",
        "bg-white",
        "text-[#1a1a2e] font-medium",
        "placeholder:text-[#8338ec]/40",
        "focus:outline-none",
        "transition-all duration-300"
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
            "classes": "px-4 py-2.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-3.5 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-4 text-lg"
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
      "pink": {
        "id": "pink",
        "label": "Pink Focus",
        "labelZh": "粉色聚焦",
        "classes": [
          "border-[#ff006e]/20",
          "placeholder:text-[#ff006e]/40"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Type something fun...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#ff006e]",
        "focus:shadow-[0_0_0_4px_rgba(255,0,110,0.15)]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### App 着陆页

高能量的移动应用着陆页，渐变英雄区 + 特性展示

```
Use Dopamine Design style to create a mobile app landing page. Include a full-width gradient hero (pink to purple to blue), oversized pill-shaped CTA buttons, feature cards with colored shadows, and a bold pricing section. Everything should feel joyful and energetic.
```

### SaaS 着陆页

生成 多巴胺设计风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Dopamine Design style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 多巴胺设计风格的作品集页面

```
Create a portfolio showcase page using Dopamine Design style with project grid, about section, contact form, and consistent visual language.
```

