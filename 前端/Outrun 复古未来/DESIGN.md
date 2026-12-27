# Outrun 复古未来 (Outrun)

**Slug**: `outrun`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: Outrun, 复古未来, 80年代, 日落, 跑车, 棕榈树, 霓虹, retro, vintage, nostalgic

---

## 简介

80年代日落、棕榈树剪影、跑车、网格地平线和复古浪潮美学。洋红与紫色霓虹、青色天空，充满速度感和怀旧未来主义。

## 设计理念

Outrun 是一种根植于80年代流行文化的视觉美学，命名自同名电子游戏。它将夕阳、跑车、棕榈树和霓虹灯光融为一体，创造出一种永恒的复古未来主义视觉语言。

核心理念：
- 日落驾驶：橙粉紫的日落天空下永恒的公路之旅
- 霓虹速度：洋红与紫色的霓虹灯光表达速度与激情
- 网格地平线：透视网格地板延伸向无限的地平线
- 棕榈剪影：黑色棕榈树映衬渐变天空

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#ff006e`
- **次色 (Secondary)**: `#a020f0`
- **强调色 (Accent)**:
  - Accent 1: `#00d4ff`
  - Accent 2: `#0a0a0a`
  - Accent 3: `#ff6b35`
  - Accent 4: `#9f9aff`

## ✅ 应该做的 (Do's)

- 使用洋红、紫色、青色霓虹配色
- 添加日落渐变天空背景
- 使用透视网格地面效果
- 添加霓虹发光效果
- 使用粗体无衬线字体
- 添加棕榈树或跑车剪影元素
- 交互叠加双霓虹光晕：hover:shadow-[0_0_20px_#ff006e,0_0_40px_#00d4ff]（Dual Neon Glow）
- 网格或扫描线在 hover 时可用 bg-position 产生位移，制造向地平线冲刺感（Perspective Drive）
- active 状态加入轻微屏幕闪烁（active:bg-[#ff006e]/20）与短促下压反馈

## ❌ 不应该做的 (Don'ts)

- 禁止使用明亮的白色背景
- 禁止使用现代简约风格
- 禁止省略霓虹发光效果
- 禁止使用柔和低饱和配色
- 禁止只使用单色发光（Outrun 必须有洋红+青色的色散层次）
- 禁止完全静止的网格背景（缺少速度幻觉会丢失风格核心）

## AI 开发规则

```
你是一个 Outrun 复古未来设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用明亮的白色背景
- 禁止使用现代简约风格
- 禁止省略霓虹发光效果
- 禁止使用柔和低饱和配色
- 禁止只使用单色发光（Outrun 必须有洋红+青色的色散层次）
- 禁止完全静止的网格背景（缺少速度幻觉会丢失风格核心）

## 必须遵守

- 使用洋红、紫色、青色霓虹配色
- 添加日落渐变天空背景
- 使用透视网格地面效果
- 添加霓虹发光效果
- 使用粗体无衬线字体
- 添加棕榈树或跑车剪影元素
- 交互叠加双霓虹光晕：hover:shadow-[0_0_20px_#ff006e,0_0_40px_#00d4ff]（Dual Neon Glow）
- 网格或扫描线在 hover 时可用 bg-position 产生位移，制造向地平线冲刺感（Perspective Drive）
- active 状态加入轻微屏幕闪烁（active:bg-[#ff006e]/20）与短促下压反馈

## 配色

主色调：
- 洋红: #ff006e
- 紫色: #a020f0
- 青色: #00d4ff
- 黑色: #0a0a0a
- 橙色: #ff6b35

## 特殊元素

- 透视网格地板
- 日落太阳
- 棕榈树剪影
- 扫描线效果

## Animation & Interaction Rules

- Perspective Drive: 网格或扫描线在 hover 时通过 bg-position 位移制造高速前冲幻觉。
- Dual Neon Glow: 悬停发光至少叠加洋红与青色两层阴影，形成复古霓虹色散。
- CRT Jitter: active 状态允许短促闪烁和轻微下压，模拟老式屏幕反馈。
- Horizon Tilt: 卡片交互可配合极轻微抬升和底部光带增强地平线动势。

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
/* Outrun 全局样式 */

:root {
  --outrun-magenta: #ff006e;
  --outrun-purple: #a020f0;
  --outrun-cyan: #00d4ff;
  --outrun-black: #0a0a0a;
  --outrun-orange: #ff6b35;
}

/* 霓虹发光 */
.outrun-glow {
  text-shadow:
    0 0 10px var(--outrun-magenta),
    0 0 20px var(--outrun-magenta),
    0 0 40px var(--outrun-magenta);
}

/* 网格地板 */
.outrun-grid {
  background-image:
    linear-gradient(90deg, rgba(255, 0, 110, 0.3) 1px, transparent 1px),
    linear-gradient(rgba(255, 0, 110, 0.3) 1px, transparent 1px);
  background-size: 60px 30px;
  transform: perspective(500px) rotateX(60deg);
  transform-origin: bottom;
}

/* 日落渐变 */
.outrun-sunset {
  background: linear-gradient(
    to bottom,
    #0a0a0a 0%,
    #2d0a4e 30%,
    #ff006e 60%,
    #ff6b35 100%
  );
}

/* 扫描线 */
.outrun-scanlines::after {
  content: "";
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    rgba(0, 0, 0, 0.15) 0px,
    rgba(0, 0, 0, 0.15) 1px,
    transparent 1px,
    transparent 2px
  );
  pointer-events: none;
}
@keyframes outrun-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes outrun-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.outrun-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(255, 0, 110, 0.08);
}

.outrun-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.outrun-animate-in {
  animation: outrun-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Outrun 风格按钮，双霓虹色散与扫描线位移反馈

```jsx
<button className="
  group relative px-10 py-4
  bg-gradient-to-b from-[#110022] to-[#0a0a0a]
  text-[#00d4ff] font-black uppercase tracking-[0.2em]
  rounded-sm
  border border-[#ff006e]
  shadow-[0_0_15px_rgba(255,0,110,0.5)]
  hover:text-white hover:border-[#00d4ff]
  hover:shadow-[0_0_25px_rgba(0,212,255,0.8),inset_0_0_15px_rgba(255,0,110,0.4)]
  active:scale-95 active:bg-[#ff006e]/20
  transition-all duration-300
  overflow-hidden
">
  <div className="absolute inset-0 bg-[repeating-linear-gradient(0deg,transparent,transparent_2px,#ff006e_2px,#ff006e_4px)] opacity-10 group-hover:[background-position:0_8px] transition-all duration-300" />
  <span className="relative z-10 drop-shadow-[0_0_5px_currentColor]">Drive</span>
</button>
```

### 卡片

Outrun 风格卡片，地平线网格与日落霓虹响应

```jsx
<div className="
  group relative p-8
  bg-[#0a0a0a]/90
  rounded-sm
  border-t border-[#ff006e]/50
  border-b-4 border-b-[#00d4ff]/80
  shadow-[0_0_30px_rgba(255,0,110,0.2)]
  hover:shadow-[0_10px_40px_rgba(0,212,255,0.4)]
  hover:-translate-y-1
  transition-all duration-300
  backdrop-blur-md overflow-hidden cursor-crosshair
">
  <div className="absolute bottom-0 left-0 w-full h-1/2 bg-[linear-gradient(transparent_50%,rgba(0,212,255,0.2)_50%)] bg-[length:100%_4px] opacity-30 group-hover:opacity-60 group-hover:[background-position:0_12px] transition-all duration-500 [transform:perspective(100px)_rotateX(60deg)]" />
  <div className="relative z-10">
    <div className="w-12 h-12 rounded-full bg-gradient-to-b from-[#ff6b35] via-[#ff006e] to-[#a020f0] mb-4 shadow-[0_0_15px_rgba(255,107,53,0.6)] group-hover:scale-110 group-hover:shadow-[0_0_25px_rgba(255,107,53,0.8)] transition-all duration-300" />
    <h3 className="text-3xl font-black text-transparent bg-clip-text bg-gradient-to-b from-white to-[#00d4ff] mb-2 tracking-wider">
      NIGHT CITY
    </h3>
    <p className="text-[#ff006e] font-mono text-sm uppercase tracking-widest group-hover:text-[#ff6b35] transition-colors">
      &gt; Grid simulation active
    </p>
  </div>
</div>
```

### 输入框

Outrun 风格输入框

```jsx
<input
  type="text"
  placeholder="Enter destination..."
  className="
    w-full px-6 py-4
    bg-[#0a0a0a]/60
    rounded-lg
    border border-[#a020f0]/50
    text-[#00d4ff] placeholder-[#a020f0]/50
    shadow-[0_0_10px_rgba(160,32,240,0.2)]
    focus:border-[#00d4ff]
    focus:shadow-[0_0_20px_rgba(0,212,255,0.4)]
    focus:outline-none
    transition-all
  "
/>
```

### Hero 区块

Outrun 风格 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-gradient-to-b from-[#0a0a0a] via-[#2d0a4e] to-[#ff006e]/30
  relative overflow-hidden
">
  {/* Sun */}
  <div className="absolute bottom-[20%] left-1/2 -translate-x-1/2 w-80 h-40 bg-gradient-to-t from-[#ff6b35] via-[#ff006e] to-[#a020f0] rounded-t-full opacity-80" />

  {/* Grid floor */}
  <div className="absolute bottom-0 left-0 right-0 h-1/2">
    <div className="absolute inset-0 bg-[linear-gradient(90deg,rgba(255,0,110,0.3)_1px,transparent_1px),linear-gradient(rgba(255,0,110,0.3)_1px,transparent_1px)] bg-[size:60px_30px] [transform:perspective(500px)_rotateX(60deg)] origin-bottom" />
  </div>

  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-bold text-transparent bg-clip-text bg-gradient-to-b from-[#ff006e] to-[#a020f0] mb-6">
      OUTRUN
    </h1>
    <p className="text-xl text-[#00d4ff]/80 mb-8">
      Chase the sunset
    </p>
    <button className="
      px-10 py-4
      bg-gradient-to-r from-[#ff006e] to-[#a020f0]
      text-white font-bold uppercase tracking-wider
      rounded-lg
      shadow-[0_0_30px_rgba(255,0,110,0.5)]
      hover:shadow-[0_0_50px_rgba(255,0,110,0.8)]
      transition-all
    ">
      Ride
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#ff006e]/50",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_8px_rgba(255,0,110,0.4)] md:shadow-[0_0_12px_rgba(255,0,110,0.4)]",
    "md": "shadow-[0_0_16px_rgba(255,0,110,0.5)] md:shadow-[0_0_24px_rgba(255,0,110,0.5)]",
    "lg": "shadow-[0_0_24px_rgba(255,0,110,0.6)] md:shadow-[0_0_40px_rgba(255,0,110,0.6)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_0_32px_rgba(0,212,255,0.7)]",
    "focus": "focus:shadow-[0_0_20px_rgba(0,212,255,0.6)]",
    "colored": {
      "magenta": "shadow-[0_0_20px_rgba(255,0,110,0.6)]",
      "cyan": "shadow-[0_0_20px_rgba(0,212,255,0.6)]",
      "purple": "shadow-[0_0_20px_rgba(160,32,240,0.6)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-105"
  },
  "typography": {
    "heading": "font-bold tracking-widest uppercase",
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
      "primary": "bg-[#0a0a0a]",
      "secondary": "bg-[#1a0a2e]",
      "accent": [
        "bg-[#ff006e]",
        "bg-[#00d4ff]",
        "bg-[#a020f0]",
        "bg-[#ff6b35]"
      ]
    },
    "text": {
      "primary": "text-[#ff006e]",
      "secondary": "text-[#00d4ff]",
      "muted": "text-[#a020f0]/70"
    },
    "button": {
      "primary": "bg-gradient-to-r from-[#ff006e] to-[#a020f0] text-white",
      "secondary": "bg-[#00d4ff]/10 text-[#00d4ff] border border-[#00d4ff]/50",
      "danger": "bg-[#ff006e] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "bg-white",
      "bg-gray-50",
      "bg-gray-100",
      "bg-[#f5f0e8]",
      "text-black",
      "text-gray-900",
      "border-black",
      "shadow-[2px_2px_0px",
      "shadow-[4px_4px_0px",
      "bg-amber-",
      "bg-stone-",
      "bg-yellow-",
      "text-amber-",
      "text-stone-"
    ],
    "patterns": [
      "^rounded-none$",
      "^shadow-\\[\\d+px_\\d+px_0px",
      "^bg-(?:white|gray-|stone-|amber-|yellow-)",
      "^text-(?:black|gray-(?:[7-9])|stone-|amber-)"
    ],
    "reasons": {
      "rounded-none": "Outrun uses rounded shapes (rounded-lg) for a retro-futuristic feel",
      "bg-white": "Outrun uses dark backgrounds with neon accents, not light colors",
      "shadow-[4px_4px_0px": "Outrun uses neon glow shadows (0_0_Xpx_rgba), not hard-edge",
      "text-black": "Outrun uses neon-colored text on dark backgrounds"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "hover:shadow-[0_0_32px_rgba(0,212,255,0.7)]",
      "transition-all",
      "duration-300",
      "ease-in-out",
      "font-bold",
      "uppercase"
    ],
    "card": [
      "rounded-lg",
      "bg-[#0a0a0a]/80",
      "border",
      "border-[#ff006e]/50",
      "shadow-[0_0_16px_rgba(255,0,110,0.4)]"
    ],
    "input": [
      "rounded-lg",
      "border",
      "border-[#a020f0]/50",
      "bg-[#0a0a0a]/60",
      "text-[#00d4ff]",
      "focus:shadow-[0_0_20px_rgba(0,212,255,0.6)]",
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
    "description": "Outrun retrowave button with neon glow, bold sans-serif and sunset gradient aesthetic",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-bold",
        "uppercase",
        "tracking-widest",
        "rounded-lg",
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
          "bg-gradient-to-r from-[#ff006e] to-[#a020f0] text-white",
          "shadow-[0_0_16px_rgba(255,0,110,0.5)] md:shadow-[0_0_24px_rgba(255,0,110,0.5)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#00d4ff]/10 text-[#00d4ff]",
          "border border-[#00d4ff]/50",
          "shadow-[0_0_12px_rgba(0,212,255,0.3)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#ff006e]",
          "border border-[#ff006e]/50",
          "shadow-[0_0_10px_rgba(255,0,110,0.3)]"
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
        "default": "LAUNCH",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_32px_rgba(0,212,255,0.7)]",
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
    "description": "Dark retro-futuristic card with neon magenta border glow and outrun palette",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#0a0a0a]/80",
        "rounded-lg",
        "border border-[#ff006e]/50",
        "shadow-[0_0_16px_rgba(255,0,110,0.4)] md:shadow-[0_0_24px_rgba(255,0,110,0.4)]",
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
      "cyan": {
        "id": "cyan",
        "label": "Cyan",
        "labelZh": "青色",
        "classes": [
          "border-[#00d4ff]/50",
          "shadow-[0_0_16px_rgba(0,212,255,0.4)] md:shadow-[0_0_24px_rgba(0,212,255,0.4)]"
        ]
      },
      "sunset": {
        "id": "sunset",
        "label": "Sunset",
        "labelZh": "日落",
        "classes": [
          "border-[#a020f0]/50",
          "shadow-[0_0_16px_rgba(160,32,240,0.4)] md:shadow-[0_0_24px_rgba(160,32,240,0.4)]"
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
        "hover:shadow-[0_0_32px_rgba(255,0,110,0.6)]",
        "hover:border-[#ff006e]/70"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Neon-glow input on dark surface with outrun retrowave color scheme",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-lg",
        "border border-[#a020f0]/50",
        "bg-[#0a0a0a]/60",
        "text-[#00d4ff]",
        "placeholder:text-[#a020f0]/50",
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
      "neon": {
        "id": "neon",
        "label": "Neon",
        "labelZh": "霓虹",
        "classes": [
          "border-[#ff006e]/50",
          "text-[#ff006e]",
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
        "default": "Enter destination...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#00d4ff]",
        "focus:shadow-[0_0_20px_rgba(0,212,255,0.6)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "neonGlowPanel": {
    "id": "neonGlowPanel",
    "name": "Neon Glow Panel",
    "nameZh": "霓虹发光面板",
    "description": "Dark panel with animated neon border glow effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#0a0a0a]/90",
        "rounded-lg",
        "border",
        "p-6"
      ]
    },
    "parameters": [
      {
        "id": "glowIntensity",
        "label": "Glow Intensity",
        "labelZh": "发光强度",
        "type": "select",
        "options": [
          {
            "value": "low",
            "label": "Low",
            "labelZh": "低",
            "classes": "shadow-[0_0_16px_currentColor]"
          },
          {
            "value": "medium",
            "label": "Medium",
            "labelZh": "中",
            "classes": "shadow-[0_0_24px_currentColor]"
          },
          {
            "value": "high",
            "label": "High",
            "labelZh": "高",
            "classes": "shadow-[0_0_32px_currentColor]"
          }
        ],
        "default": "medium"
      }
    ],
    "variants": {
      "magenta": {
        "id": "magenta",
        "label": "Magenta",
        "labelZh": "品红",
        "classes": [
          "border-[#ff006e] text-[#ff006e]"
        ]
      },
      "cyan": {
        "id": "cyan",
        "label": "Cyan",
        "labelZh": "青色",
        "classes": [
          "border-[#00d4ff] text-[#00d4ff]"
        ]
      },
      "purple": {
        "id": "purple",
        "label": "Purple",
        "labelZh": "紫色",
        "classes": [
          "border-[#a020f0] text-[#a020f0]"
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
  "chromeText": {
    "id": "chromeText",
    "name": "Chrome Text",
    "nameZh": "铬合金文字",
    "description": "Metallic chrome gradient text with reflective shine effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "font-bold uppercase tracking-widest",
        "bg-gradient-to-b from-white via-[#c0c0c0] to-[#808080]",
        "bg-clip-text text-transparent"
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
            "classes": "text-xl"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "text-3xl"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "text-5xl"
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
        "id": "text",
        "label": "Text",
        "labelZh": "文字",
        "required": true,
        "default": "CHROME",
        "type": "text"
      }
    ],
    "states": {}
  },
  "sunsetProgress": {
    "id": "sunsetProgress",
    "name": "Sunset Progress",
    "nameZh": "日落进度条",
    "description": "Progress bar with sunset gradient colors and neon glow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "h-3",
        "bg-[#0a0a0a]",
        "rounded-full",
        "border border-[#a020f0]/30",
        "overflow-hidden"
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
  "neonToggle": {
    "id": "neonToggle",
    "name": "Neon Toggle",
    "nameZh": "霓虹开关",
    "description": "Toggle switch with neon glow effect when active",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "relative",
        "w-14 h-7",
        "bg-[#0a0a0a]",
        "border border-[#a020f0]/50",
        "rounded-full",
        "transition-all duration-300"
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
    "states": {
      "active": [
        "[&.active]:border-[#00d4ff]",
        "[&.active]:shadow-[0_0_16px_rgba(0,212,255,0.6)]"
      ]
    }
  },
  "vhsBadge": {
    "id": "vhsBadge",
    "name": "VHS Badge",
    "nameZh": "VHS徽章",
    "description": "Retro VHS-style badge with tracking lines effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center gap-1",
        "px-3 py-1",
        "bg-[#0a0a0a]",
        "border border-[#ff006e]/50",
        "font-mono text-xs uppercase",
        "text-[#ff006e]"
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
      "rec": {
        "id": "rec",
        "label": "REC",
        "labelZh": "录制",
        "classes": [
          "text-[#ef4444] border-[#ef4444]/50"
        ]
      },
      "play": {
        "id": "play",
        "label": "PLAY",
        "labelZh": "播放",
        "classes": [
          "text-[#22c55e] border-[#22c55e]/50"
        ]
      },
      "pause": {
        "id": "pause",
        "label": "PAUSE",
        "labelZh": "暂停",
        "classes": [
          "text-[#fbbf24] border-[#fbbf24]/50"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "PLAY",
        "type": "text"
      }
    ],
    "states": {}
  },
  "gridDivider": {
    "id": "gridDivider",
    "name": "Grid Divider",
    "nameZh": "网格分隔线",
    "description": "Horizontal divider with perspective grid pattern",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "h-24",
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

### 复古赛车界面

80年代风格赛车游戏UI

```
用 Outrun 风格创建一个复古赛车界面，要求：
1. 背景：日落渐变 + 网格地板
2. 标题：霓虹发光效果
3. 按钮：洋红霓虹边框
4. 添加太阳和棕榈树剪影
5. 整体复古未来速度感
```

### SaaS 着陆页

生成 Outrun 复古未来风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Outrun style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 Outrun 复古未来风格的作品集页面

```
Create a portfolio showcase page using Outrun style with project grid, about section, contact form, and consistent visual language.
```

