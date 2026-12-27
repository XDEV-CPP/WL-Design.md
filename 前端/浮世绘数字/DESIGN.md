# 浮世绘数字风 (Ukiyo-e Digital)

**Slug**: `ukiyo-e-digital`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 浮世绘, 木版画, 北斋, 波浪, 和风, 扁平, 东方美学, retro, vintage, nostalgic

---

## 简介

灵感源自日本浮世绘木版画，以靛蓝、朱红、金叶为主色调，扁平化设计、强烈的轮廓线、波浪纹样和北斋式构图，将传统东方美学融入现代数字界面。

## 设计理念

Ukiyo-e Digital（浮世绘数字风）将江户时代的木版画艺术转化为现代数字设计语言，保留其独特的扁平透视和色彩分区技法。

核心理念：
- 扁平透视：无景深的层叠式构图
- 色彩分区：大面积的纯色填充和强烈轮廓
- 自然意象：波浪、山川、花鸟的装饰性表达
- 东方韵味：含蓄、留白与意境的美学追求

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#1a3055`
- **次色 (Secondary)**: `#f5f0e1`
- **强调色 (Accent)**:
  - Accent 1: `#d4553a`
  - Accent 2: `#c9a227`
  - Accent 3: `#2a5a8c`
  - Accent 4: `#747800`

## ✅ 应该做的 (Do's)

- 使用靛蓝、朱红、金叶为主色调
- 采用扁平设计和强烈的轮廓线
- 使用硬边阴影模拟版画质感
- 添加波浪和自然纹样装饰
- 米白色为背景营造和纸质感
- 使用粗体文字配合宽字距
- hover 采用木版错位：硬边偏移阴影 + 小幅位移，不用任何模糊
- active 模拟印章按压：取消阴影并切换朱红边框/文字反馈
- 交互节奏保持短促硬切（duration-75~100, ease-linear）

## ❌ 不应该做的 (Don'ts)

- 禁止使用渐变阴影或柔和模糊
- 禁止使用透明度和玻璃效果
- 禁止使用西式圆角和圆形按钮
- 禁止使用霓虹色或高饱和度现代色彩
- 禁止弹簧式回弹和现代 App 的丝滑动效
- 禁止软阴影与 glassmorphism 破坏木版硬朗质感

## AI 开发规则

```
你是一个 Ukiyo-e Digital 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用渐变阴影或柔和模糊
- 禁止使用透明度和玻璃效果
- 禁止使用西式圆角和圆形按钮
- 禁止使用霓虹色或高饱和度现代色彩
- 禁止弹簧式回弹和现代 App 的丝滑动效
- 禁止软阴影与 glassmorphism 破坏木版硬朗质感

## 必须遵守

- 使用靛蓝、朱红、金叶为主色调
- 采用扁平设计和强烈的轮廓线
- 使用硬边阴影模拟版画质感
- 添加波浪和自然纹样装饰
- 米白色为背景营造和纸质感
- 使用粗体文字配合宽字距
- hover 采用木版错位：硬边偏移阴影 + 小幅位移，不用任何模糊
- active 模拟印章按压：取消阴影并切换朱红边框/文字反馈
- 交互节奏保持短促硬切（duration-75~100, ease-linear）

## 配色

主色调：
- 靛蓝: #1a3055
- 朱红: #d4553a
- 金叶: #c9a227
- 米白: #f5f0e1

## 特殊元素

- 波浪纹 SVG 装饰
- 硬边阴影模拟版画质感
- 朱印/印章效果装饰
- 大面积扁平色块

## Animation & Interaction Rules

- Woodblock Offset: hover 必须使用硬边偏移阴影（无 blur）+ 轻微位移，模拟木版错位叠印。
- Stamp Press: active 瞬间取消阴影与位移，并切换朱红边框/文字反馈，表现印章压印。
- Zero Fluidity: 使用 duration-75 ease-linear 或 transition-none，拒绝现代丝滑动效。
- Motif Reveal: 波纹/云纹等传统图案可在 hover 进行不透明度硬切，强化版面层次。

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
/* Ukiyo-e Digital 全局样式 */

:root {
  --ue-indigo: #1a3055;
  --ue-vermilion: #d4553a;
  --ue-gold: #c9a227;
  --ue-rice: #f5f0e1;
}

/* 硬边阴影 */
.ue-shadow {
  box-shadow: 4px 4px 0px var(--ue-indigo);
}

/* 波浪纹装饰 */
.ue-wave-bg {
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 50' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0,25 Q50,0 100,25 T200,25' fill='none' stroke='%231a3055' stroke-width='1' opacity='0.1'/%3E%3C/svg%3E");
  background-size: 200px 50px;
  background-repeat: repeat;
}

/* 和纸质感 */
.ue-washi {
  background-color: var(--ue-rice);
  background-image: radial-gradient(
    circle at 50% 50%,
    rgba(26, 48, 85, 0.02) 0%,
    transparent 80%
  );
}

/* 朱印效果 */
.ue-stamp {
  border: 2px solid var(--ue-vermilion);
  padding: 4px 8px;
  color: var(--ue-vermilion);
  font-weight: bold;
}
@keyframes ukiyo-e-digital-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes ukiyo-e-digital-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.ukiyo-e-digital-card {
  position: relative;
  overflow: hidden;
}

.ukiyo-e-digital-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(26, 48, 85, 0.05), transparent);
  pointer-events: none;
}

.ukiyo-e-digital-card:hover::before {
  opacity: 1;
}

.ukiyo-e-digital-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(26, 48, 85, 0.08);
}

.ukiyo-e-digital-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.ukiyo-e-digital-animate-in {
  animation: ukiyo-e-digital-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

浮世绘数字风按钮

```jsx
<button className="
  px-10 py-3
  bg-[#d4553a] text-[#f5f0e1]
  border-[3px] border-[#1a3055]
  rounded-none font-bold tracking-widest uppercase
  shadow-[4px_4px_0px_#1a3055]
  hover:shadow-[8px_8px_0px_#1a3055]
  hover:-translate-y-1 hover:-translate-x-1
  active:shadow-none
  active:translate-y-[4px] active:translate-x-[4px]
  active:border-[#d4553a]
  transition-all duration-75 ease-linear
">
  Enter Domain
</button>
```

### 卡片

浮世绘数字风卡片

```jsx
<div className="
  group p-8
  bg-[#f5f0e1]
  border-[3px] border-[#1a3055]
  rounded-none
  shadow-[6px_6px_0px_#1a3055]
  hover:shadow-[12px_12px_0px_#d4553a]
  hover:-translate-y-1.5 hover:-translate-x-1.5
  transition-all duration-100 ease-linear
  cursor-pointer
  relative overflow-hidden
">
  <div className="absolute top-4 right-4 w-8 h-8 border-[3px] border-[#d4553a] text-[#d4553a] flex items-center justify-center font-bold opacity-80 group-hover:opacity-100 group-hover:bg-[#d4553a] group-hover:text-[#f5f0e1] transition-colors duration-75">
    印
  </div>

  <h3 className="text-3xl font-black text-[#1a3055] tracking-widest mb-4 mt-2 group-hover:text-[#d4553a] transition-colors duration-75">
    GREAT WAVE
  </h3>
  <div className="w-16 h-1 bg-[#1a3055] mb-5 group-hover:bg-[#d4553a] transition-colors duration-75" />
  <p className="text-[#1a3055] font-bold leading-relaxed pr-8">
    Beneath the shadow of the mountain, the digital woodblock breathes. Hard edges, flat colors, and deliberate imperfections.
  </p>
</div>
```

### 输入框

浮世绘数字风输入框

```jsx
<input
  type="text"
  placeholder="Enter text..."
  className="
    w-full px-6 py-4
    bg-[#f5f0e1]
    border-2 border-[#1a3055]/60
    rounded-none
    text-[#1a3055] placeholder-[#1a3055]/40
    focus:border-[#d4553a]
    focus:shadow-[2px_2px_0px_#d4553a]
    focus:outline-none
    transition-all duration-75 ease-linear
  "
/>
```

### Hero 区块

浮世绘数字风 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#f5f0e1]
  relative overflow-hidden
">
  {/* Wave decoration */}
  <div className="absolute bottom-0 left-0 right-0 h-1/3">
    <svg viewBox="0 0 1200 300" className="w-full h-full fill-[#1a3055]/10">
      <path d="M0,150 Q150,50 300,150 T600,150 T900,150 T1200,150 L1200,300 L0,300 Z" />
    </svg>
  </div>

  {/* Sun circle */}
  <div className="absolute top-20 right-20 w-40 h-40 rounded-full bg-[#d4553a]/20 border-2 border-[#d4553a]/30" />

  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-bold text-[#1a3055] tracking-wider mb-6">
      UKIYO-E
    </h1>
    <p className="text-xl text-[#1a3055]/70 tracking-widest mb-8">
      Floating world in digital form
    </p>
    <button className="
      px-10 py-4
      bg-[#d4553a] text-[#f5f0e1]
      border-2 border-[#1a3055]
      rounded-sm font-bold tracking-wider
      shadow-[4px_4px_0px_#1a3055]
      hover:shadow-[6px_6px_0px_#1a3055]
      hover:-translate-y-0.5
      transition-all duration-300
    ">
      Discover
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#1a3055]",
    "radius": "rounded-sm",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[2px_2px_0px_#1a3055]",
    "md": "shadow-[4px_4px_0px_#1a3055]",
    "lg": "shadow-[6px_6px_0px_#1a3055]",
    "none": "shadow-none",
    "hover": "hover:shadow-[6px_6px_0px_#1a3055]",
    "focus": "focus:shadow-[2px_2px_0px_#d4553a]",
    "colored": {
      "indigo": "shadow-[4px_4px_0px_#1a3055]",
      "vermilion": "shadow-[4px_4px_0px_#d4553a]",
      "gold": "shadow-[4px_4px_0px_#c9a227]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:translate-y-0.5",
    "hoverTranslate": "hover:-translate-y-0.5"
  },
  "typography": {
    "heading": "font-bold tracking-wider",
    "body": "font-sans",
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
      "primary": "bg-[#f5f0e1]",
      "secondary": "bg-[#1a3055]",
      "accent": [
        "bg-[#d4553a]",
        "bg-[#c9a227]",
        "bg-[#2a5a8c]"
      ]
    },
    "text": {
      "primary": "text-[#1a3055]",
      "secondary": "text-[#d4553a]",
      "muted": "text-[#1a3055]/60"
    },
    "button": {
      "primary": "bg-[#d4553a] text-[#f5f0e1] border-2 border-[#1a3055]",
      "secondary": "bg-[#1a3055] text-[#f5f0e1] border-2 border-[#c9a227]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-full",
      "rounded-2xl",
      "rounded-xl",
      "rounded-lg",
      "bg-gradient-to-r",
      "bg-gradient-to-br",
      "backdrop-blur",
      "backdrop-blur-sm",
      "backdrop-blur-md",
      "shadow-[0_0_16px_rgba",
      "shadow-[0_0_20px_rgba",
      "text-[#ff00ff]",
      "text-[#00ffff]"
    ],
    "patterns": [
      "^rounded-(?:full|2xl|xl|lg)",
      "^bg-gradient",
      "^backdrop-blur",
      "^shadow-\\[0_0_\\d+px_rgba"
    ],
    "reasons": {
      "rounded-full": "Ukiyo-e uses sharp edges (rounded-sm) to emulate woodblock print",
      "bg-gradient-to-r": "Ukiyo-e uses flat solid colors, not gradients",
      "backdrop-blur": "Ukiyo-e uses flat opaque surfaces, not transparency effects",
      "shadow-[0_0_16px_rgba": "Ukiyo-e uses hard-edge block shadows, not soft glow"
    }
  },
  "required": {
    "button": [
      "rounded-sm",
      "border-2",
      "font-bold",
      "tracking-wider",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "rounded-sm",
      "bg-[#f5f0e1]",
      "border-2",
      "border-[#1a3055]",
      "shadow-[4px_4px_0px_#1a3055]"
    ],
    "input": [
      "rounded-sm",
      "border-2",
      "border-[#1a3055]/60",
      "bg-[#f5f0e1]",
      "text-[#1a3055]",
      "focus:border-[#d4553a]",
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
    "description": "Japanese woodblock print inspired button with strong outlines and flat color fills",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-bold",
        "tracking-wider",
        "rounded-sm",
        "border-2",
        "transition-all duration-300 ease-in-out"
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
          "bg-[#d4553a] text-[#f5f0e1]",
          "border-[#1a3055]",
          "shadow-[3px_3px_0px_#1a3055]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#1a3055] text-[#f5f0e1]",
          "border-[#c9a227]",
          "shadow-[3px_3px_0px_#c9a227]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#1a3055]",
          "border-[#1a3055]",
          "shadow-[3px_3px_0px_#1a3055]"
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
        "hover:shadow-[4px_4px_0px_#1a3055]",
        "hover:-translate-y-0.5"
      ],
      "active": [
        "active:shadow-[1px_1px_0px_#1a3055] active:translate-y-0.5"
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
    "description": "Woodblock print style card with strong outlines and flat color areas",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e1]",
        "rounded-sm",
        "border-2 border-[#1a3055]",
        "shadow-[4px_4px_0px_#1a3055]",
        "transition-all duration-300 ease-in-out"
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
      "vermilion": {
        "id": "vermilion",
        "label": "Vermilion",
        "labelZh": "朱红",
        "classes": [
          "border-[#d4553a]",
          "shadow-[4px_4px_0px_#d4553a]"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金叶",
        "classes": [
          "border-[#c9a227]",
          "shadow-[4px_4px_0px_#c9a227]"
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
        "hover:shadow-[6px_6px_0px_#1a3055]",
        "hover:border-[#d4553a]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Woodblock print inspired input with strong outlines on rice paper background",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-sm",
        "border-2 border-[#1a3055]/60",
        "bg-[#f5f0e1]",
        "text-[#1a3055]",
        "placeholder:text-[#1a3055]/40",
        "focus:outline-none",
        "transition-all duration-300 ease-in-out"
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
      "vermilion": {
        "id": "vermilion",
        "label": "Vermilion",
        "labelZh": "朱红",
        "classes": [
          "border-[#d4553a]/60",
          "text-[#d4553a]",
          "placeholder:text-[#d4553a]/40"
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
        "focus:border-[#d4553a]",
        "focus:shadow-[2px_2px_0px_#d4553a]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "woodblockPanel": {
    "id": "woodblockPanel",
    "name": "Woodblock Panel",
    "nameZh": "木版画面板",
    "description": "Panel with woodblock print aesthetic and strong border outlines",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#f5f0e1]",
        "border-3 border-[#1a3055]",
        "p-6"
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
        "classes": []
      },
      "indigo": {
        "id": "indigo",
        "label": "Indigo",
        "labelZh": "靛蓝",
        "classes": [
          "bg-[#1a3055] text-[#f5f0e1]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "type": "children"
      }
    ],
    "states": {}
  },
  "hankoSeal": {
    "id": "hankoSeal",
    "name": "Hanko Seal",
    "nameZh": "印章",
    "description": "Traditional Japanese hanko (name seal) style badge",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "w-12 h-12",
        "bg-[#d4553a]",
        "border-2 border-[#8b1a1a]",
        "rounded-sm",
        "text-[#f5f0e1]",
        "font-bold text-lg",
        "transform rotate-[-5deg]"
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
            "classes": "w-8 h-8 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-12 h-12 text-lg"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-16 h-16 text-xl"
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
        "id": "character",
        "label": "Character",
        "labelZh": "文字",
        "required": true,
        "default": "印",
        "type": "text"
      }
    ],
    "states": {}
  },
  "waveDivider": {
    "id": "waveDivider",
    "name": "Wave Divider",
    "nameZh": "波浪分隔线",
    "description": "Decorative divider inspired by ukiyo-e wave patterns",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "w-full h-8",
        "overflow-hidden"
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
        "classes": []
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": false,
        "type": "children"
      }
    ],
    "states": {}
  },
  "inkProgress": {
    "id": "inkProgress",
    "name": "Ink Progress",
    "nameZh": "墨迹进度条",
    "description": "Progress bar with brush stroke ink effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "h-4",
        "bg-[#f5f0e1]",
        "border-2 border-[#1a3055]"
      ]
    },
    "parameters": [
      {
        "id": "value",
        "label": "Value",
        "labelZh": "数值",
        "type": "select",
        "options": [
          {
            "value": "25",
            "label": "25%",
            "labelZh": "25%",
            "classes": ""
          },
          {
            "value": "50",
            "label": "50%",
            "labelZh": "50%",
            "classes": ""
          },
          {
            "value": "75",
            "label": "75%",
            "labelZh": "75%",
            "classes": ""
          },
          {
            "value": "100",
            "label": "100%",
            "labelZh": "100%",
            "classes": ""
          }
        ],
        "default": "75"
      }
    ],
    "variants": {
      "indigo": {
        "id": "indigo",
        "label": "Indigo",
        "labelZh": "靛蓝",
        "classes": [
          "[&>.fill]:bg-[#1a3055]"
        ]
      },
      "vermilion": {
        "id": "vermilion",
        "label": "Vermilion",
        "labelZh": "朱红",
        "classes": [
          "[&>.fill]:bg-[#d4553a]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": false,
        "type": "children"
      }
    ],
    "states": {}
  },
  "seasonalTab": {
    "id": "seasonalTab",
    "name": "Seasonal Tab",
    "nameZh": "季节标签",
    "description": "Tab component with seasonal color themes",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "px-4 py-2",
        "font-bold tracking-wider",
        "border-b-3",
        "transition-all duration-200"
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
      "spring": {
        "id": "spring",
        "label": "Spring",
        "labelZh": "春",
        "classes": [
          "text-[#e8a0b0] border-[#e8a0b0]"
        ]
      },
      "summer": {
        "id": "summer",
        "label": "Summer",
        "labelZh": "夏",
        "classes": [
          "text-[#4a7c59] border-[#4a7c59]"
        ]
      },
      "autumn": {
        "id": "autumn",
        "label": "Autumn",
        "labelZh": "秋",
        "classes": [
          "text-[#d4553a] border-[#d4553a]"
        ]
      },
      "winter": {
        "id": "winter",
        "label": "Winter",
        "labelZh": "冬",
        "classes": [
          "text-[#1a3055] border-[#1a3055]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Tab",
        "type": "text"
      }
    ],
    "states": {
      "active": [
        "[&.active]:bg-[#1a3055]/10"
      ]
    }
  },
  "brushHeading": {
    "id": "brushHeading",
    "name": "Brush Heading",
    "nameZh": "毛笔标题",
    "description": "Heading with brush stroke underline decoration",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "inline-block",
        "font-bold text-2xl",
        "text-[#1a3055]",
        "pb-2"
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
        "classes": []
      }
    },
    "slots": [
      {
        "id": "text",
        "label": "Text",
        "labelZh": "文字",
        "required": true,
        "default": "Heading",
        "type": "text"
      }
    ],
    "states": {}
  },
  "layeredMountain": {
    "id": "layeredMountain",
    "name": "Layered Mountain",
    "nameZh": "层叠山峦",
    "description": "Decorative background element with layered mountain silhouettes",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "w-full h-32",
        "overflow-hidden"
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
        "classes": []
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": false,
        "type": "children"
      }
    ],
    "states": {}
  }
}
```

## 示例提示词

### 浮世绘风展示页

木版画风格的展示页面

```
用 Ukiyo-e Digital 风格创建一个展示页面，要求：
1. 背景：米白色和纸质感
2. 标题：靛蓝粗体字，宽字距
3. 卡片：硬边阴影，强轮廓
4. 添加波浪纹和朱红装饰元素
5. 整体东方木版画美学
```

### SaaS 着陆页

生成 浮世绘数字风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Ukiyo-e Digital style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 浮世绘数字风风格的作品集页面

```
Create a portfolio showcase page using Ukiyo-e Digital style with project grid, about section, contact form, and consistent visual language.
```

