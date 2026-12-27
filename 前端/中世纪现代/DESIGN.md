# 中世纪现代 (Mid-Century Modern)

**Slug**: `mid-century-modern`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 中世纪, 原子时代, 有机曲线, 星芒, 复古现代, retro, vintage, nostalgic, 复古, 怀旧

---

## 简介

50年代原子时代设计美学，几何图案、有机曲线、饱和色彩。Eames椅、原子钟、星芒图案为灵感。

## 设计理念

Mid-Century Modern（中世纪现代主义）是20世纪40-60年代盛行的设计运动，诞生于战后乐观主义与太空时代的交汇点。它追求形式与功能的完美统一，相信好的设计应该服务于日常生活。

核心美学源自"有机现代主义"理念：几何形态与自然曲线的融合。椭圆、肾形、星芒、原子模型等图案反复出现，体现了那个时代对科学进步与自然和谐的双重信仰。

配色上偏爱饱和但不刺眼的暖色调——焦橙、芥末黄、橄榄绿、孔雀蓝——搭配奶油白和深炭灰的中性底色。这些颜色从自然界与现代材料中提取，既温暖又克制。

排版注重清晰与可读性，偏好无衬线字体，字重适中，间距宽松。标题往往采用大写加宽字距，正文则保持舒适的行高。

在界面设计中，Mid-Century Modern 强调留白、网格对齐与视觉层次。卡片和容器使用微妙的圆角（而非尖锐直角），阴影柔和克制，整体传达一种既复古又永不过时的优雅感。

## 配色方案

- **主色 (Primary)**: `#e8572a`
- **次色 (Secondary)**: `#f5f0e1`
- **强调色 (Accent)**:
  - Accent 1: `#2a6e5e`
  - Accent 2: `#c4a35a`
  - Accent 3: `#3d3d3d`
  - Accent 4: `#44628c`

## ✅ 应该做的 (Do's)

- 使用饱和暖色调 bg-[#e8572a] text-[#2a6e5e] 搭配奶油底 bg-[#f5f0e1]
- 使用中等圆角 rounded-lg rounded-xl 模拟有机曲线
- 使用宽松字距 tracking-wide tracking-wider 营造复古排版感
- 添加微妙柔和的阴影 shadow-md shadow-lg 增加层次
- 使用无衬线字体 font-sans 保持现代清晰感
- 保持充足留白 p-8 p-12 gap-8 让设计呼吸
- 使用 border-2 搭配风格色 border-[#e8572a] 强调几何结构
- 利用 grid 和 flexbox 实现对称均衡的布局

## ❌ 不应该做的 (Don'ts)

- 禁止使用荧光色或霓虹色 bg-pink-500 text-cyan-400
- 禁止使用衬线字体 font-serif 或手写字体
- 禁止使用渐变背景 bg-gradient-to-r 破坏平面色块感
- 禁止密集排列内容，缺乏留白
- 禁止使用纯黑背景 bg-black

## AI 开发规则

```
你是一个 Mid-Century Modern 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用荧光色或霓虹色 bg-pink-500 text-cyan-400
- 禁止使用衬线字体 font-serif 或手写字体
- 禁止使用渐变背景 bg-gradient-to-r 破坏平面色块感
- 禁止密集排列内容，缺乏留白
- 禁止使用纯黑背景 bg-black

## 必须遵守

- 使用饱和暖色调 bg-[#e8572a] text-[#2a6e5e] 搭配奶油底 bg-[#f5f0e1]
- 使用中等圆角 rounded-lg rounded-xl 模拟有机曲线
- 使用宽松字距 tracking-wide tracking-wider 营造复古排版感
- 添加微妙柔和的阴影 shadow-md shadow-lg 增加层次
- 使用无衬线字体 font-sans 保持现代清晰感
- 保持充足留白 p-8 p-12 gap-8 让设计呼吸
- 使用 border-2 搭配风格色 border-[#e8572a] 强调几何结构
- 利用 grid 和 flexbox 实现对称均衡的布局

## 配色

主色调：
- 焦橙: #e8572a
- 奶油白: #f5f0e1
- 孔雀蓝: #2a6e5e
- 金色: #c4a35a
- 炭灰: #3d3d3d

## 装饰元素

- 星芒图案
- 有机曲线形状
- 肾形和椭圆容器
- 色块分隔线
- 几何装饰图形

## Animation & Interaction Rules

- Analog Switch: 交互应模拟复古机械按键，active 以硬位移 + 阴影消失表达阻尼反馈。
- Brass Shimmer: 黄铜装饰（如星芒）在 hover 轻微旋转并加深色泽，营造金属反光。
- Retro Elevation: 卡片 hover 通过硬边阴影加长与轻微反向位移强化版画式层级。
- Warm Dimming: 奶油底色在交互时仅做轻微变暗，避免高对比闪烁或现代霓虹感。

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
/* Mid-Century Modern 全局样式 */

:root {
  --mcm-orange: #e8572a;
  --mcm-cream: #f5f0e1;
  --mcm-teal: #2a6e5e;
  --mcm-gold: #c4a35a;
  --mcm-charcoal: #3d3d3d;
}

/* 有机形状 */
.mcm-organic {
  border-radius: 40% 60% 60% 40% / 60% 40% 60% 40%;
}

/* 星芒装饰 */
.mcm-starburst {
  background-image: conic-gradient(
    from 0deg,
    transparent 0deg 30deg,
    rgba(196, 163, 90, 0.08) 30deg 33deg,
    transparent 33deg 60deg
  );
}

/* 复古分隔线 */
.mcm-divider {
  height: 3px;
  background: var(--mcm-orange);
  border-radius: 999px;
  max-width: 80px;
}

/* 卡片悬浮效果 */
.mcm-card-hover {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.mcm-card-hover:hover {
  transform: translateY(-4px);
  box-shadow: 6px 6px 0 var(--mcm-charcoal);
}

/* 肾形容器 */
.mcm-kidney {
  border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
}
@keyframes mid-century-modern-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes mid-century-modern-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.mid-century-modern-card {
  position: relative;
  overflow: hidden;
}

.mid-century-modern-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(232, 87, 42, 0.05), transparent);
  pointer-events: none;
}

.mid-century-modern-card:hover::before {
  opacity: 1;
}

.mid-century-modern-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(232, 87, 42, 0.08);
}

.mid-century-modern-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.mid-century-modern-animate-in {
  animation: mid-century-modern-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

中世纪现代风格按钮

```jsx
<button className="
  px-8 py-3
  bg-[#e8572a] text-[#f5f0e1]
  font-sans font-semibold uppercase tracking-wider text-sm
  rounded-lg
  border-2 border-[#3d3d3d]
  shadow-[4px_4px_0_#3d3d3d]
  hover:shadow-[6px_6px_0_#3d3d3d]
  hover:-translate-y-[2px] hover:-translate-x-[2px]
  active:shadow-none active:translate-y-[4px] active:translate-x-[4px]
  transition-all duration-150 ease-out
">
  Explore
</button>
```

### 卡片

中世纪现代风格卡片

```jsx
<div className="
  group relative p-8
  bg-[#f5f0e1]
  border-2 border-[#3d3d3d]
  rounded-xl
  shadow-[4px_4px_0_#3d3d3d]
  hover:bg-[#efe9d3]
  hover:shadow-[8px_8px_0_#3d3d3d]
  hover:-translate-y-1 hover:-translate-x-1
  transition-all duration-200 ease-out
">
  {/* Starburst decoration */}
  <div className="absolute top-4 right-4 w-8 h-8">
    <div className="w-full h-full text-[#c4a35a] group-hover:rotate-45 group-hover:text-[#a88945] transition-all duration-500 ease-in-out">
      <svg viewBox="0 0 24 24" fill="currentColor">
        <polygon points="12,0 14,9 24,9 16,14 18,24 12,18 6,24 8,14 0,9 10,9" />
      </svg>
    </div>
  </div>

  <div className="w-12 h-1 bg-[#e8572a] rounded-lg mb-4 group-hover:w-20 transition-all duration-300 ease-out" />
  <h3 className="text-xl font-sans font-bold text-[#3d3d3d] tracking-wide mb-3 group-hover:text-[#e8572a] transition-colors duration-200">
    Atomic Living
  </h3>
  <p className="text-[#3d3d3d]/75 font-sans leading-relaxed">
    Timeless design for the modern home. Where form meets function in perfect, analog harmony.
  </p>
</div>
```

### 输入框

中世纪现代风格输入框

```jsx
<input
  type="text"
  placeholder="Your name..."
  className="
    w-full px-5 py-3
    bg-white
    border-2 border-[#3d3d3d]/30
    rounded-lg
    text-[#3d3d3d] placeholder-[#3d3d3d]/40
    font-sans tracking-wide
    focus:border-[#e8572a]
    focus:shadow-[0_0_0_3px_rgba(232,87,42,0.15)]
    focus:outline-none
    transition-all duration-200
  "
/>
```

### Hero 区块

中世纪现代风格 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#f5f0e1]
  relative overflow-hidden
">
  {/* Background geometric shapes */}
  <div className="absolute top-20 left-20 w-32 h-32 rounded-full bg-[#2a6e5e]/10" />
  <div className="absolute bottom-32 right-16 w-48 h-24 bg-[#c4a35a]/15 rounded-[40%_60%_60%_40%/60%_40%_60%_40%]" />
  <div className="absolute top-1/3 right-1/4 w-16 h-16 bg-[#e8572a]/10 rotate-45" />

  <div className="relative z-10 text-center px-6 max-w-3xl">
    <div className="w-16 h-1 bg-[#e8572a] mx-auto mb-8 rounded-full" />
    <h1 className="text-5xl md:text-7xl font-sans font-bold text-[#3d3d3d] mb-6 tracking-wide">
      MID-CENTURY
    </h1>
    <p className="text-xl text-[#3d3d3d]/60 mb-10 tracking-wider font-sans">
      Where atomic age optimism meets organic modernism
    </p>
    <div className="flex gap-4 justify-center">
      <button className="
        px-10 py-4
        bg-[#e8572a] text-[#f5f0e1]
        font-sans font-semibold uppercase tracking-wider
        rounded-lg border-2 border-[#c4442020]
        shadow-[0_4px_0_#c4442020]
        hover:translate-y-[2px] hover:shadow-[0_2px_0_#c4442020]
        transition-all duration-200
      ">
        Discover
      </button>
      <button className="
        px-10 py-4
        bg-transparent text-[#3d3d3d]
        font-sans font-semibold uppercase tracking-wider
        rounded-lg border-2 border-[#3d3d3d]
        hover:bg-[#3d3d3d] hover:text-[#f5f0e1]
        transition-all duration-200
      ">
        Gallery
      </button>
    </div>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#3d3d3d]",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[2px_2px_0_#3d3d3d]",
    "md": "shadow-[4px_4px_0_#3d3d3d]",
    "lg": "shadow-[6px_6px_0_#3d3d3d]",
    "none": "shadow-none",
    "hover": "hover:shadow-[6px_6px_0_#3d3d3d]",
    "focus": "focus:shadow-[0_0_0_3px_rgba(232,87,42,0.15)]",
    "colored": {
      "orange": "shadow-[4px_4px_0_#e8572a]",
      "teal": "shadow-[4px_4px_0_#2a6e5e]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-200 ease-in-out",
    "active": "active:translate-y-[2px]",
    "hoverOpacity": "hover:opacity-90"
  },
  "typography": {
    "heading": "font-sans font-bold tracking-wide uppercase",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-8xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-16 md:py-24 lg:py-32",
    "container": "px-6 md:px-12 lg:px-20",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-5 md:gap-8",
      "lg": "gap-8 md:gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f5f0e1]",
      "secondary": "bg-white",
      "accent": [
        "bg-[#e8572a]",
        "bg-[#2a6e5e]",
        "bg-[#c4a35a]"
      ]
    },
    "text": {
      "primary": "text-[#3d3d3d]",
      "secondary": "text-[#3d3d3d]/70",
      "muted": "text-[#3d3d3d]/40"
    },
    "button": {
      "primary": "bg-[#e8572a] text-[#f5f0e1]",
      "secondary": "bg-transparent text-[#3d3d3d] border-2 border-[#3d3d3d]",
      "danger": "bg-[#cc3300] text-[#f5f0e1]"
    }
  },
  "forbidden": {
    "classes": [
      "font-serif",
      "rounded-none",
      "rounded-full",
      "shadow-2xl",
      "bg-gradient-to-r",
      "bg-gradient-to-l",
      "bg-gradient-to-b",
      "bg-gradient-to-t",
      "bg-black",
      "bg-[#ff71ce]",
      "bg-[#01cdfe]",
      "bg-[#00ff00]",
      "text-[#ff71ce]",
      "text-[#01cdfe]"
    ],
    "patterns": [
      "^font-serif$",
      "^rounded-(?:none|full)$",
      "^shadow-2xl$",
      "^bg-gradient-",
      "^bg-(?:pink|cyan|lime)-",
      "^text-(?:pink|cyan|lime)-"
    ],
    "reasons": {
      "font-serif": "Mid-Century Modern uses clean sans-serif typography (font-sans)",
      "rounded-none": "MCM uses organic curves with medium rounding (rounded-lg, rounded-xl)",
      "rounded-full": "MCM uses moderate rounding, not pill shapes",
      "bg-gradient-to-r": "MCM uses flat solid color blocks, not gradients",
      "bg-black": "MCM uses warm cream and charcoal, never pure black"
    }
  },
  "required": {
    "button": [
      "rounded-sm",
      "font-sans",
      "font-semibold",
      "uppercase",
      "tracking-wide",
      "transition-all",
      "duration-200"
    ],
    "card": [
      "rounded-sm",
      "bg-[#f5f0e1]"
    ],
    "input": [
      "rounded-lg",
      "bg-[#f5f0e1]",
      "text-[#1a1a1a]",
      "focus:outline-none",
      "focus:border-b-[#e8572a]"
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
    "description": "Clean geometric button with retro mid-century feel and subtle shadow",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-semibold",
        "tracking-wide",
        "uppercase",
        "rounded-sm",
        "shadow-sm",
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
            "classes": "px-3 py-1.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-7 py-3.5 text-base"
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
          "bg-[#e8572a] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#f5f0e1] text-[#e8572a] border-2 border-[#e8572a]"
        ]
      },
      "teal": {
        "id": "teal",
        "label": "Teal",
        "labelZh": "青色",
        "classes": [
          "bg-[#2a6e5e] text-white"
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
        "hover:shadow-md hover:translate-y-[-1px]"
      ],
      "active": [
        "active:shadow-none active:translate-y-0"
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
    "description": "Clean card with geometric accent and retro cream background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e1]",
        "rounded-sm",
        "shadow-sm",
        "border-l-4 border-l-[#e8572a]",
        "transition-shadow duration-200"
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
        "classes": []
      },
      "tealAccent": {
        "id": "tealAccent",
        "label": "Teal Accent",
        "labelZh": "青色强调",
        "classes": [
          "border-l-[#2a6e5e]"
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
        "hover:shadow-md"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Clean geometric input with retro mid-century styling",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#f5f0e1]",
        "border-b-2 border-b-[#2a6e5e]",
        "border-t-0 border-l-0 border-r-0",
        "rounded-lg",
        "text-[#1a1a1a]",
        "placeholder:text-[#2a6e5e]/40",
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
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2.5 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3.5 text-lg"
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
        "default": "Type here...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-b-[#e8572a]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 复古家居品牌官网

原子时代风格的家居品牌展示页

```
用 Mid-Century Modern 风格创建一个家居品牌官网，要求：
1. 背景：奶油白 #f5f0e1
2. 标题：炭灰无衬线字体 + 宽字距
3. 装饰：星芒图案 + 有机曲线形状
4. 按钮：焦橙色 + 中等圆角
5. 整体温暖、均衡、留白充足
```

### SaaS 着陆页

生成 中世纪现代风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Mid-Century Modern style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 中世纪现代风格的作品集页面

```
Create a portfolio showcase page using Mid-Century Modern style with project grid, about section, contact form, and consistent visual language.
```

