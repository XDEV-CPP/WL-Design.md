# 超现实主义风 (Surrealism)

**Slug**: `surrealism`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 超现实, 梦境, Dali, 融化, 不合逻辑, 潜意识, 奇幻, expressive, bold, vibrant

---

## 简介

灵感源自Dali等超现实主义大师，梦境般的场景构成、不合逻辑的空间关系、融化变形的形态和意想不到的色彩组合，营造神秘而引人入胜的视觉体验。

## 设计理念

Surrealism（超现实主义）是20世纪初的艺术运动，致力于释放潜意识的创造力，打破理性与非理性的界限。

核心理念：
- 梦境逻辑：超越现实的视觉叙事
- 意外并置：不相关元素的奇妙组合
- 变形流动：融化、扭曲的形态
- 潜意识探索：深层心理的视觉表达

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#1a1a3e`
- **次色 (Secondary)**: `#f0ece4`
- **强调色 (Accent)**:
  - Accent 1: `#d4a574`
  - Accent 2: `#c38d94`
  - Accent 3: `#4a3f6b`
  - Accent 4: `#90ba6d`

## ✅ 应该做的 (Do's)

- 使用午夜蓝和沙漠金的配色
- 创造梦境般的柔和渐变
- 使用意想不到的元素组合
- 添加柔和的阴影营造深度
- 使用衬线字体和斜体
- 保持神秘而优雅的氛围
- Dream-like Distortion: hover applies subtle geometric reality-bending `hover:skew-x-2 hover:-rotate-1` — as if the element is being pulled through a dream portal
- Timeless Easing: all transitions use `duration-700 ease-in-out` or `duration-1000 ease-in-out` — surrealist time is elastic, never hurried
- Abyssal Glow: hover shadow uses large diffuse rose/gold `hover:shadow-[0_0_50px_rgba(195,141,148,0.3)]` — light emerges from deep within, never black drop shadows
- Color Melting: blurred orb decorations expand on hover `group-hover:scale-150 transition-transform duration-[2000ms]` — colors slowly bleed and melt across the canvas

## ❌ 不应该做的 (Don'ts)

- 禁止使用过于明亮的纯色
- 禁止使用严格对称的网格布局
- 禁止使用现代简约的无装饰设计
- 禁止使用刺眼的霓虹色彩
- 禁止使用 `hover:scale-105`（超现实主义使用 `skew` 和 `rotate` 扭曲现实，不是放大）
- 禁止使用黑色投影（Abyssal Glow 使用玫瑰/金色漫射光晕，黑色阴影会破坏梦境感）
- 禁止使用 `duration-200` 或更短的过渡（Timeless Easing 要求 `duration-700` 以上——梦境时间是弹性的）
- 禁止在卡片装饰光球上使用 `transition-none`（Color Melting 需要缓慢的 `duration-[2000ms]` 扩散）

## AI 开发规则

```
你是一个 Surrealism 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用过于明亮的纯色
- 禁止使用严格对称的网格布局
- 禁止使用现代简约的无装饰设计
- 禁止使用刺眼的霓虹色彩
- 禁止使用 `hover:scale-105`（超现实主义使用 `skew` 和 `rotate` 扭曲现实，不是放大）
- 禁止使用黑色投影（Abyssal Glow 使用玫瑰/金色漫射光晕，黑色阴影会破坏梦境感）
- 禁止使用 `duration-200` 或更短的过渡（Timeless Easing 要求 `duration-700` 以上——梦境时间是弹性的）
- 禁止在卡片装饰光球上使用 `transition-none`（Color Melting 需要缓慢的 `duration-[2000ms]` 扩散）

## 必须遵守

- 使用午夜蓝和沙漠金的配色
- 创造梦境般的柔和渐变
- 使用意想不到的元素组合
- 添加柔和的阴影营造深度
- 使用衬线字体和斜体
- 保持神秘而优雅的氛围
- Dream-like Distortion: hover applies subtle geometric reality-bending `hover:skew-x-2 hover:-rotate-1` — as if the element is being pulled through a dream portal
- Timeless Easing: all transitions use `duration-700 ease-in-out` or `duration-1000 ease-in-out` — surrealist time is elastic, never hurried
- Abyssal Glow: hover shadow uses large diffuse rose/gold `hover:shadow-[0_0_50px_rgba(195,141,148,0.3)]` — light emerges from deep within, never black drop shadows
- Color Melting: blurred orb decorations expand on hover `group-hover:scale-150 transition-transform duration-[2000ms]` — colors slowly bleed and melt across the canvas

## 配色

主色调：
- 午夜蓝: #1a1a3e
- 沙漠金: #d4a574
- 玫瑰粉: #c38d94
- 奶油白: #f0ece4

## 特殊元素

- 模糊光晕背景装饰
- 非对称布局和有机形状
- 柔和的过渡动画 (duration-500)
- 意想不到的颜色渐变组合

## Animation & Interaction Rules

- Dream-like Distortion: Hover applies geometric reality-bending `hover:skew-x-2 hover:-rotate-1` — as if the element is being pulled through a dream portal. Never use `hover:scale-105` alone; distortion (skew/rotate) is how surrealism deforms reality.
- Timeless Easing: All transitions use `duration-700 ease-in-out` minimum, preferring `duration-1000 ease-in-out` — surrealist time is elastic. Never use `duration-200` or faster; urgency is a rational concept.
- Abyssal Glow: Hover shadow uses large diffuse rose/gold `hover:shadow-[0_0_50px_rgba(195,141,148,0.3)]` — light wells up from within the dream. Never use black drop shadows; they belong to the rational world.
- Color Melting: Blurred orb decorations slowly expand `group-hover:scale-150 transition-transform duration-[2000ms] ease-in-out` — colors bleed across the canvas over 2 full seconds. The expanding underline `group-hover:w-full transition-all duration-1000` and heading `group-hover:tracking-widest transition-all duration-1000` melt together.
```

## 全局 CSS

```css
/* Surrealism 全局样式 */

:root {
  --sr-midnight: #1a1a3e;
  --sr-gold: #d4a574;
  --sr-rose: #c38d94;
  --sr-cream: #f0ece4;
}

/* 梦境模糊光晕 */
.sr-dream-glow {
  box-shadow:
    0 0 40px rgba(212, 165, 116, 0.2),
    0 0 80px rgba(195, 141, 148, 0.1);
}

/* 超现实渐变 */
.sr-gradient {
  background: linear-gradient(
    135deg,
    var(--sr-midnight) 0%,
    #2a2a5e 40%,
    var(--sr-rose) 70%,
    var(--sr-gold) 100%
  );
}

/* 融化效果 */
.sr-melt {
  border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
}

/* 飘浮阴影 */
.sr-float-shadow {
  box-shadow:
    0 20px 60px rgba(26, 26, 62, 0.3),
    0 0 40px rgba(195, 141, 148, 0.15);
}
@keyframes surrealism-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes surrealism-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.surrealism-card {
  position: relative;
  overflow: hidden;
}

.surrealism-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(26, 26, 62, 0.05), transparent);
  pointer-events: none;
}

.surrealism-card:hover::before {
  opacity: 1;
}

.surrealism-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(26, 26, 62, 0.08);
}

.surrealism-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.surrealism-animate-in {
  animation: surrealism-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

超现实主义风格按钮，Dream-like Distortion `skew+rotate` + Timeless Easing `duration-1000` + Abyssal Glow 漫射光晕 + 有机圆角

```jsx
<button className="
  px-10 py-4
  bg-gradient-to-br from-[#1a1a3e] to-[#c38d94]
  text-[#f0ece4] font-serif italic tracking-wide
  border border-[#d4a574]/50
  rounded-[40%_60%_70%_30%/30%_30%_70%_70%]
  shadow-[0_4px_20px_rgba(195,141,148,0.2)]
  hover:shadow-[0_0_50px_rgba(195,141,148,0.3)]
  hover:-translate-y-1 hover:skew-x-2 hover:-rotate-1
  active:translate-y-1 active:skew-x-0 active:rotate-0
  transition-all duration-1000 ease-in-out
">
  Enter the Dream
</button>
```

### 卡片

超现实主义风格卡片，Color Melting 光球扩散 `group-hover:scale-150 duration-[2000ms]` + 标题字距扩展 + 下划线延伸 + Dream-like Distortion

```jsx
<div className="group relative p-8 bg-gradient-to-br from-[#f0ece4] to-[#f0ece4]/80 border border-[#d4a574]/30 rounded-2xl overflow-hidden hover:shadow-[0_0_50px_rgba(195,141,148,0.3)] hover:-translate-y-1 hover:skew-x-1 transition-all duration-700 ease-in-out cursor-pointer">
  {/* Melting orb — gold */}
  <div className="absolute -top-8 -right-8 w-32 h-32 rounded-full bg-[#d4a574]/20 blur-2xl group-hover:scale-150 transition-transform duration-[2000ms] ease-in-out" />
  {/* Melting orb — rose */}
  <div className="absolute -bottom-8 -left-8 w-24 h-24 rounded-full bg-[#c38d94]/20 blur-2xl group-hover:scale-150 transition-transform duration-[2000ms] ease-in-out" />
  <div className="relative z-10">
    <h3 className="text-2xl font-serif italic text-[#1a1a3e] mb-1 group-hover:tracking-widest transition-all duration-1000 ease-in-out">
      The Persistence of Memory
    </h3>
    <div className="h-px bg-[#d4a574] w-8 group-hover:w-full transition-all duration-1000 ease-in-out mb-4 mt-2" />
    <p className="text-[#1a1a3e]/60 font-serif">
      Time melts in the desert of consciousness
    </p>
  </div>
</div>
```

### 输入框

超现实主义风格输入框

```jsx
<input
  type="text"
  placeholder="Whisper your dreams..."
  className="
    w-full px-6 py-4
    bg-[#f0ece4]
    border border-[#d4a574]/40
    rounded-lg
    text-[#1a1a3e] placeholder-[#c38d94]/50
    font-serif italic
    focus:border-[#c38d94]
    focus:shadow-[0_0_16px_rgba(195,141,148,0.3)]
    focus:outline-none
    transition-all duration-500
  "
/>
```

### Hero 区块

超现实主义风格 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-gradient-to-b from-[#1a1a3e] via-[#2a2a5e] to-[#d4a574]/30
  relative overflow-hidden
">
  <div className="absolute top-20 right-20 w-64 h-64 rounded-full bg-[#d4a574]/20 blur-3xl" />
  <div className="absolute bottom-20 left-20 w-48 h-48 rounded-full bg-[#c38d94]/20 blur-3xl" />

  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-serif italic text-[#f0ece4] mb-6">
      Surrealism
    </h1>
    <p className="text-xl text-[#d4a574] font-serif italic mb-8">
      Beyond the threshold of consciousness
    </p>
    <button className="
      px-10 py-4
      bg-gradient-to-r from-[#c38d94] to-[#d4a574]
      text-[#1a1a3e] font-serif italic tracking-wide
      rounded-lg shadow-lg
      hover:shadow-[0_8px_30px_rgba(212,165,116,0.5)]
      transition-all duration-500
    ">
      Descend
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#d4a574]/30",
    "radius": "rounded-2xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-md",
    "md": "shadow-lg",
    "lg": "shadow-xl",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_12px_40px_rgba(26,26,62,0.2)]",
    "focus": "focus:shadow-[0_0_16px_rgba(195,141,148,0.3)]",
    "colored": {
      "midnight": "shadow-[0_8px_30px_rgba(26,26,62,0.3)]",
      "rose": "shadow-[0_8px_30px_rgba(195,141,148,0.3)]",
      "gold": "shadow-[0_8px_30px_rgba(212,165,116,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-500 ease-in-out",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-105",
    "hoverTranslate": "hover:-translate-y-1"
  },
  "typography": {
    "heading": "font-serif italic",
    "body": "font-serif",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl lg:text-8xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-20 lg:py-28",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-5 md:p-8",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f0ece4]",
      "secondary": "bg-[#1a1a3e]",
      "accent": [
        "bg-[#d4a574]",
        "bg-[#c38d94]",
        "bg-[#4a3f6b]"
      ]
    },
    "text": {
      "primary": "text-[#1a1a3e]",
      "secondary": "text-[#d4a574]",
      "muted": "text-[#1a1a3e]/60"
    },
    "button": {
      "primary": "bg-gradient-to-r from-[#1a1a3e] to-[#c38d94] text-[#f0ece4]",
      "secondary": "bg-[#d4a574]/20 text-[#1a1a3e] border border-[#1a1a3e]/30"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "bg-white",
      "bg-gray-50",
      "shadow-[0_0_16px_rgba(255,0,255",
      "text-[#ff00ff]",
      "text-[#00ffff]",
      "border-[#ff00ff]",
      "uppercase tracking-widest",
      "font-bold"
    ],
    "patterns": [
      "^bg-(?:white|gray-5)",
      "^text-\\[#(?:ff00ff|00ffff|00ff00)",
      "^shadow-\\[0_0_\\d+px_rgba\\((?:255,0,255|0,255,255)"
    ],
    "reasons": {
      "bg-white": "Surrealism uses warm cream tones, not pure white",
      "text-[#ff00ff]": "Surrealism uses muted, dreamlike tones, not neon",
      "rounded-none": "Surrealism uses soft, organic shapes",
      "font-bold": "Surrealism prefers elegant serif italic over bold text"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-serif",
      "italic",
      "transition-all",
      "duration-500",
      "ease-in-out"
    ],
    "card": [
      "rounded-2xl",
      "bg-gradient-to-br",
      "from-[#f0ece4]",
      "to-[#f0ece4]/80",
      "border",
      "border-[#d4a574]/30",
      "shadow-lg"
    ],
    "input": [
      "rounded-lg",
      "border",
      "border-[#d4a574]/40",
      "bg-[#f0ece4]",
      "text-[#1a1a3e]",
      "focus:border-[#c38d94]",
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
    "description": "Dreamlike button with surreal color shifts and unexpected visual combinations",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "italic",
        "tracking-wide",
        "rounded-lg",
        "transition-all duration-500 ease-in-out"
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
          "bg-gradient-to-r from-[#1a1a3e] to-[#c38d94] text-[#f0ece4]",
          "border border-[#d4a574]/50",
          "shadow-lg"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#d4a574]/20 text-[#1a1a3e]",
          "border border-[#1a1a3e]/30"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#c38d94]",
          "border-2 border-[#c38d94]/50"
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
        "hover:shadow-[0_8px_30px_rgba(195,141,148,0.4)]",
        "hover:scale-105"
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
    "description": "Dreamscape card with melting form aesthetics and surreal depth",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-gradient-to-br from-[#f0ece4] to-[#f0ece4]/80",
        "rounded-2xl",
        "border border-[#d4a574]/30",
        "shadow-lg",
        "transition-all duration-500 ease-in-out"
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
            "classes": "p-3 md:p-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-10"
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
        "trueClasses": "hover:-translate-y-1 cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "midnight": {
        "id": "midnight",
        "label": "Midnight",
        "labelZh": "午夜",
        "classes": [
          "bg-gradient-to-br from-[#1a1a3e] to-[#1a1a3e]/90",
          "border-[#c38d94]/30",
          "text-[#f0ece4]"
        ]
      },
      "dream": {
        "id": "dream",
        "label": "Dream",
        "labelZh": "梦境",
        "classes": [
          "bg-gradient-to-br from-[#c38d94]/20 to-[#d4a574]/20",
          "border-[#c38d94]/40"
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
        "hover:shadow-[0_12px_40px_rgba(26,26,62,0.2)]",
        "hover:border-[#d4a574]/60"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Surreal input with dreamlike transitions and soft desert-toned styling",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-lg",
        "border border-[#d4a574]/40",
        "bg-[#f0ece4]",
        "text-[#1a1a3e]",
        "placeholder:text-[#c38d94]/50",
        "focus:outline-none",
        "transition-all duration-500 ease-in-out"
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
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#1a1a3e]/90",
          "border-[#c38d94]/40",
          "text-[#f0ece4]",
          "placeholder:text-[#d4a574]/50"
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
        "focus:border-[#c38d94]",
        "focus:shadow-[0_0_16px_rgba(195,141,148,0.3)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "meltingFrame": {
    "id": "meltingFrame",
    "name": "Melting Frame",
    "nameZh": "融化边框",
    "description": "Frame with melting/dripping edge effect and surreal depth",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-gradient-to-br from-[#f0ece4] to-[#f0ece4]/80",
        "rounded-[1rem_1rem_2rem_0.5rem]",
        "border border-[#d4a574]/30",
        "shadow-lg",
        "transition-all duration-500 ease-in-out"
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
            "classes": "p-3 md:p-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-10"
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
          "shadow-[0_8px_30px_rgba(26,26,62,0.15)]"
        ]
      },
      "warm": {
        "id": "warm",
        "label": "Warm",
        "labelZh": "暖色",
        "classes": [
          "bg-gradient-to-br from-[#d4a574]/20 to-[#c38d94]/20",
          "border-[#c38d94]/40",
          "shadow-[0_8px_30px_rgba(195,141,148,0.2)]"
        ]
      },
      "cool": {
        "id": "cool",
        "label": "Cool",
        "labelZh": "冷色",
        "classes": [
          "bg-gradient-to-br from-[#1a1a3e]/10 to-[#c38d94]/10",
          "border-[#1a1a3e]/30",
          "shadow-[0_8px_30px_rgba(26,26,62,0.2)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Melting content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_12px_40px_rgba(26,26,62,0.25)]",
        "hover:rounded-[1.5rem_0.5rem_2.5rem_1rem]"
      ]
    }
  },
  "dreamPanel": {
    "id": "dreamPanel",
    "name": "Dream Panel",
    "nameZh": "梦境面板",
    "description": "Panel with dreamy, ethereal background and surreal styling",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-gradient-to-br from-[#f0ece4]/90 to-[#c38d94]/10",
        "rounded-2xl",
        "border border-[#d4a574]/20",
        "backdrop-blur-sm",
        "transition-all duration-500 ease-in-out"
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
            "classes": "p-3 md:p-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-10"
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
          "shadow-[0_4px_20px_rgba(195,141,148,0.15)]"
        ]
      },
      "twilight": {
        "id": "twilight",
        "label": "Twilight",
        "labelZh": "暮光",
        "classes": [
          "bg-gradient-to-br from-[#1a1a3e]/80 to-[#c38d94]/30",
          "border-[#c38d94]/30",
          "text-[#f0ece4]",
          "shadow-[0_4px_20px_rgba(26,26,62,0.3)]"
        ]
      },
      "dawn": {
        "id": "dawn",
        "label": "Dawn",
        "labelZh": "黎明",
        "classes": [
          "bg-gradient-to-br from-[#d4a574]/20 to-[#f0ece4]",
          "border-[#d4a574]/30",
          "shadow-[0_4px_20px_rgba(212,165,116,0.2)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Dream Title",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Ethereal content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_8px_32px_rgba(195,141,148,0.25)]",
        "hover:border-[#d4a574]/40"
      ]
    }
  },
  "eyeBadge": {
    "id": "eyeBadge",
    "name": "Eye Badge",
    "nameZh": "眼睛徽章",
    "description": "Badge with surrealist eye motif and dreamlike styling",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "rounded-[50%/40%]",
        "border border-[#d4a574]/40",
        "font-serif italic",
        "transition-all duration-500 ease-in-out"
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
            "classes": "w-14 h-10 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-20 h-14 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-28 h-20 text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "open": {
        "id": "open",
        "label": "Open",
        "labelZh": "睁开",
        "classes": [
          "bg-gradient-to-r from-[#f0ece4] to-[#c38d94]/20",
          "text-[#1a1a3e]",
          "shadow-[0_4px_16px_rgba(195,141,148,0.3)]"
        ]
      },
      "closed": {
        "id": "closed",
        "label": "Closed",
        "labelZh": "闭合",
        "classes": [
          "bg-[#1a1a3e]",
          "text-[#f0ece4]",
          "border-[#c38d94]/40",
          "shadow-[0_4px_16px_rgba(26,26,62,0.3)]"
        ]
      },
      "dreaming": {
        "id": "dreaming",
        "label": "Dreaming",
        "labelZh": "梦境",
        "classes": [
          "bg-gradient-to-r from-[#c38d94]/30 to-[#d4a574]/30",
          "text-[#1a1a3e]",
          "border-[#d4a574]/50",
          "shadow-[0_4px_16px_rgba(212,165,116,0.3)]"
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
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_8px_24px_rgba(195,141,148,0.4)]",
        "hover:scale-110"
      ]
    }
  }
}
```

## 示例提示词

### 梦境画廊

超现实主义风格的艺术画廊

```
用 Surrealism 风格创建一个梦境画廊页面，要求：
1. 背景：午夜蓝到沙漠金的渐变
2. 标题：衬线斜体，奶油白色
3. 卡片：圆角带光晕阴影
4. 添加模糊光球装饰
5. 整体梦境般的神秘氛围
```

### SaaS 着陆页

生成 超现实主义风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Surrealism style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 超现实主义风风格的作品集页面

```
Create a portfolio showcase page using Surrealism style with project grid, about section, contact form, and consistent visual language.
```

