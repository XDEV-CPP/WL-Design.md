# 可爱极简 (Kawaii Minimal)

**Slug**: `kawaii-minimal`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 可爱, 极简, 粉彩, 圆润, 温柔, 日系, 卡哇伊, minimal, clean, simple

---

## 简介

融合日系可爱文化与极简设计的温柔风格。柔和的粉彩色系、圆润形状、轻盈留白和细腻的微交互，适合生活方式应用、儿童产品和创意工具。

## 设计理念

Kawaii Minimal 风格融合日本可爱文化的温暖感与北欧极简主义的克制感。

核心理念：
- 柔和粉彩：使用低饱和度的粉、紫、蓝、黄色系，营造温柔氛围
- 圆润形状：大圆角、圆形元素、避免尖锐边角
- 轻盈留白：充足的呼吸空间让界面感觉轻松舒适
- 微交互：细腻的弹跳、摇摆动效增加趣味性
- 功能优先：可爱但不杂乱，保持信息清晰

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#F9A8D4`
- **次色 (Secondary)**: `#FFF7ED`
- **强调色 (Accent)**:
  - Accent 1: `#A78BFA`
  - Accent 2: `#67E8F9`
  - Accent 3: `#FDE68A`
  - Accent 4: `#f47abd`

## ✅ 应该做的 (Do's)

- 背景使用暖白 bg-[#FFF7ED] 或 bg-orange-50
- 使用大圆角 rounded-2xl rounded-3xl rounded-full
- 使用柔和阴影 shadow-sm shadow-md（避免深色强阴影）
- 文字使用圆润无衬线字体 font-sans font-medium
- 按钮使用粉彩渐变或柔和纯色
- 卡片使用浅色边框 border-pink-200 或无边框
- 交互使用弹跳缩放 hover:scale-105 active:scale-95
- 间距宽松 p-6 p-8 gap-6 gap-8
- 交互加入果冻式挤压回弹（squash and stretch）增强软糯触感

## ❌ 不应该做的 (Don'ts)

- 禁止使用深色/黑色背景
- 禁止使用发光/霓虹效果
- 禁止使用高饱和度荧光色
- 禁止使用粗体黑色边框
- 禁止信息过密，保持留白
- 禁止生硬线性过渡，优先使用带回弹感的缓动曲线

## AI 开发规则

```
STYLE: Kawaii Minimal
TYPE: Cute minimalist pastel interface

## 必须遵守

- 背景使用暖白 bg-[#FFF7ED] 或 bg-orange-50
- 使用大圆角 rounded-2xl rounded-3xl rounded-full
- 使用柔和阴影 shadow-sm shadow-md（避免深色强阴影）
- 文字使用圆润无衬线字体 font-sans font-medium
- 按钮使用粉彩渐变或柔和纯色
- 卡片使用浅色边框 border-pink-200 或无边框
- 交互使用弹跳缩放 hover:scale-105 active:scale-95
- 间距宽松 p-6 p-8 gap-6 gap-8
- 交互加入果冻式挤压回弹（squash and stretch）增强软糯触感

## 绝对禁止

- 禁止使用深色/黑色背景
- 禁止使用发光/霓虹效果
- 禁止使用高饱和度荧光色
- 禁止使用粗体黑色边框
- 禁止信息过密，保持留白
- 禁止生硬线性过渡，优先使用带回弹感的缓动曲线

COLOR SYSTEM:
- Background: #FFF7ED (warm white)
- Card: white
- Primary: #F9A8D4 (soft pink)
- Secondary: #A78BFA (soft purple)
- Tertiary: #67E8F9 (soft cyan)
- Accent: #FDE68A (soft yellow)
- Text primary: gray-800
- Text secondary: gray-500

SPECIAL EFFECTS:
- Bounce animation on hover (scale + shadow increase)
- Wiggle animation for attention elements
- Float animation for decorative elements
- Smooth transitions (200-300ms)

Animation & Interaction Rules:
- Jelly Bounce: hover 使用 squash-and-stretch（scale-x 与 scale-y 非等比变化）制造软糖弹性。
- Cloud Lift: 卡片可轻微上浮并增强粉彩阴影，保持轻盈愉悦的漂浮感。
- Squishy Press: active 使用更明显按压（0.90-0.95）并收紧阴影，模拟软糯触感。
- Spring Easing: 优先使用 cubic-bezier(0.34,1.56,0.64,1) 的回弹节奏，避免僵硬线性过渡。
```

## 全局 CSS

```css
/* Kawaii Minimal Global Styles */
@layer base {
  body {
    @apply bg-[#FFF7ED] text-gray-700 antialiased;
  }

  ::selection {
    @apply bg-pink-200 text-pink-800;
  }
}

@keyframes kawaii-bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-4px); }
}

@keyframes kawaii-wiggle {
  0%, 100% { transform: rotate(0deg); }
  25% { transform: rotate(-3deg); }
  75% { transform: rotate(3deg); }
}

@keyframes kawaii-float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}
/* Kawaii Minimal Design Tokens */
:root {
  --kawaii-minimal-primary: #F9A8D4;
  --kawaii-minimal-secondary: #FFF7ED;
  --kawaii-minimal-accent: #A78BFA;
  --kawaii-minimal-glow: rgba(249, 168, 212, 0.3);
}

.kawaii-minimal-card {
  position: relative;
  overflow: hidden;
}

.kawaii-minimal-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(249, 168, 212, 0.05), transparent);
  pointer-events: none;
}

.kawaii-minimal-card:hover::before {
  opacity: 1;
}

.kawaii-minimal-gradient {
  background: linear-gradient(135deg, #F9A8D4, #A78BFA);
}

.kawaii-minimal-gradient-text {
  background: linear-gradient(135deg, #F9A8D4, #A78BFA);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.kawaii-minimal-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(249, 168, 212, 0.08);
}

.kawaii-minimal-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.kawaii-minimal-animate-in {
  animation: kawaii-minimal-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 可爱按钮

圆润柔和的粉彩按钮，带弹跳交互

```jsx
// Primary Kawaii
<button className="px-8 py-4 bg-pink-300 text-white rounded-full shadow-[0_8px_0_#f472b6,0_15px_20px_rgba(244,114,182,0.35)] hover:bg-pink-400 hover:shadow-[0_6px_0_#f472b6,0_10px_15px_rgba(244,114,182,0.35)] hover:translate-y-[2px] hover:scale-x-[1.05] hover:scale-y-[0.97] active:translate-y-[8px] active:shadow-none active:scale-[0.95] transition-all duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)] font-medium">
  Click Me
</button>

// Pastel Outline
<button className="px-6 py-3 bg-white border-2 border-pink-200 text-pink-400 rounded-full hover:bg-pink-50 hover:border-pink-300 hover:scale-x-[1.04] hover:scale-y-[0.98] active:scale-[0.94] transition-all duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)] font-medium">
  Explore
</button>

// Gradient Kawaii
<button className="px-6 py-3 bg-gradient-to-r from-pink-300 to-purple-300 text-white rounded-full shadow-md hover:shadow-[0_12px_24px_rgba(244,114,182,0.28)] hover:-translate-y-1 hover:rotate-[1deg] active:scale-[0.93] transition-all duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)] font-medium">
  Let's Go
</button>
```

### 可爱卡片

圆润柔和的卡片，轻盈阴影和粉彩装饰

```jsx
<div className="group bg-white rounded-3xl p-8 shadow-[0_10px_30px_rgba(251,207,232,0.4)] border-2 border-pink-100 hover:shadow-[0_20px_40px_rgba(244,114,182,0.3)] hover:-translate-y-3 hover:rotate-[1deg] transition-all duration-300 ease-[cubic-bezier(0.34,1.56,0.64,1)] cursor-pointer">
  <div className="w-16 h-16 rounded-2xl bg-gradient-to-br from-pink-200 to-purple-200 flex items-center justify-center mb-6 shadow-inner group-hover:scale-110 group-hover:-rotate-[12deg] transition-transform duration-300 ease-out">
    <span className="text-white text-lg">*</span>
  </div>
  <h3 className="text-gray-800 text-xl font-bold mb-3 group-hover:text-pink-400 transition-colors duration-300">
    Sweet Feature
  </h3>
  <p className="text-gray-500 text-sm leading-relaxed font-medium">
    A delightful, marshmallow-soft experience designed with care and gentle playful energy.
  </p>
</div>
```

### 可爱输入框

圆润边框输入框，柔和聚焦效果

```jsx
<div className="space-y-2">
  <label className="block text-gray-600 text-sm font-medium">Your Name</label>
  <input
    type="text"
    className="w-full px-4 py-3 bg-white border-2 border-pink-200 rounded-2xl text-gray-700 placeholder:text-pink-300 focus:outline-none focus:border-pink-400 focus:ring-4 focus:ring-pink-100 transition-all duration-200"
    placeholder="Type here..."
  />
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-pink-200",
    "radius": "rounded-2xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "shadow-lg",
    "focus": "ring-4 ring-pink-100",
    "colored": {
      "pink": "shadow-[0_4px_14px_rgba(249,168,212,0.3)]",
      "purple": "shadow-[0_4px_14px_rgba(167,139,250,0.3)]",
      "cyan": "shadow-[0_4px_14px_rgba(103,232,249,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-105 hover:shadow-lg"
  },
  "typography": {
    "heading": "font-semibold",
    "body": "font-medium",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-5xl lg:text-6xl",
      "h1": "text-3xl md:text-4xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-16 md:py-24",
    "container": "px-6 md:px-8",
    "card": "p-6",
    "gap": {
      "sm": "gap-4",
      "md": "gap-6",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#FFF7ED]",
      "secondary": "bg-white",
      "accent": [
        "bg-pink-100",
        "bg-purple-100",
        "bg-cyan-100"
      ]
    },
    "text": {
      "primary": "text-gray-800",
      "secondary": "text-gray-500",
      "muted": "text-gray-400"
    },
    "button": {
      "primary": "bg-pink-300 text-white",
      "secondary": "bg-white border-2 border-pink-200 text-pink-400",
      "danger": "bg-red-300 text-white"
    }
  },
  "forbidden": {
    "classes": [
      "bg-gray-900",
      "bg-gray-950",
      "bg-black",
      "bg-slate-900",
      "rounded-none",
      "rounded-sm",
      "shadow-[0_0_",
      "text-shadow",
      "border-black",
      "border-gray-900",
      "font-mono"
    ],
    "patterns": [
      "^bg-(?:gray-9|black|slate-9)",
      "^rounded-(?:none|sm)$",
      "^shadow-\\[0_0_.*(?:rgba|#)",
      "^border-(?:black|gray-9)"
    ],
    "reasons": {
      "bg-black": "Kawaii style requires light warm backgrounds",
      "rounded-none": "Must use large rounded corners for cute aesthetic",
      "shadow-[0_0_": "Glow effects are forbidden; use soft standard shadows",
      "border-black": "Use pastel-colored light borders only"
    }
  },
  "required": {
    "button": [
      "rounded-full",
      "transition-all",
      "font-medium"
    ],
    "card": [
      "rounded-2xl",
      "shadow-sm"
    ],
    "input": [
      "rounded-full",
      "border",
      "focus:outline-none",
      "focus:border-pink-300",
      "focus:ring-2",
      "focus:ring-pink-200"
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
    "description": "Cute rounded button with soft pink accents",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-medium",
        "rounded-full",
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
            "classes": "px-4 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-2.5 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-3.5 text-lg"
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
          "bg-pink-300 text-white shadow-sm"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-purple-100 text-purple-600"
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
        "default": "Click",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-md hover:brightness-105"
      ],
      "active": [
        "active:scale-[0.97]"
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
    "description": "Soft warm card with gentle rounded corners",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "border border-pink-100",
        "rounded-2xl",
        "shadow-sm",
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
            "classes": "p-7"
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
        "default": "Kawaii Card",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "So cute and minimal",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-md"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Soft rounded input with pink focus ring",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#FFF7ED]",
        "border border-pink-200",
        "text-gray-800",
        "placeholder:text-gray-400",
        "focus:outline-none",
        "rounded-full",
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
            "classes": "px-4 py-1.5 text-sm"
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
            "classes": "px-6 py-3.5 text-lg"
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
        "default": "Type something cute...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-pink-300 focus:ring-2 focus:ring-pink-200"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 生活方式应用

粉彩配色的日记或习惯追踪应用

```
Create a lifestyle app interface using Kawaii Minimal style:
- Warm white background with pastel accents
- Rounded cards with soft shadows
- Pink/purple gradient buttons
- Bouncy hover interactions
- Clean typography with generous spacing
- Decorative rounded icons
- Habit tracker with pastel progress indicators
```

### SaaS 着陆页

生成 可爱极简风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Kawaii Minimal style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 可爱极简风格的作品集页面

```
Create a portfolio showcase page using Kawaii Minimal style with project grid, about section, contact form, and consistent visual language.
```

