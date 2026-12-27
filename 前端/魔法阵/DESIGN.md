# 魔法阵风 (Magic Circle)

**Slug**: `magic-circle`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 魔法阵, 符文, 神秘, 奇幻, 光效, 几何, 魔法, 同心圆, 六芒星

---

## 简介

同心圆环嵌套体系、六芒星几何核心、符文铭文沿圆路径排列、生命之花神圣几何、金色辉光辐射与炼金术符号交织的奇幻视觉风格。

## 设计理念

Magic Circle draws from the arcane tradition of geometric summoning circles, weaving precision geometry with radiant light effects.

Core principles:
- Concentric ring system: multiple nested circles of varying thickness, dash patterns, and colors
- Hexagram/pentagram central figures: overlapping triangles as primary structural motifs
- Runic inscription borders: text-like marks arranged along circular paths
- Sacred geometry patterns: Flower of Life, Metatron's Cube as background textures
- Rotating ring animation: slow counter-rotating rings suggesting arcane machinery
- Golden center radiation: warm glow emanating from the center of compositions
- Alchemical symbols: fire, water, air, earth triangles at intersection points

## 配色方案

- **主色 (Primary)**: `#1e1b4b`
- **次色 (Secondary)**: `#0a0920`
- **强调色 (Accent)**:
  - Accent 1: `#fbbf24`
  - Accent 2: `#e2e8f0`
  - Accent 3: `#818cf8`
  - Accent 4: `#56ed40`

## ✅ 应该做的 (Do's)

- Use deep dark navy backgrounds (bg-[#0a0920])
- Add concentric ring decorations around focal elements
- Use hexagonal or circular card layouts
- Apply runic inscription marks along borders
- Add golden glow radiation from center of elements
- Use sacred geometry patterns as subtle backgrounds
- Place alchemical symbols at geometric intersection points
- 卡片使用 group 类，hover 时内部虚线同心圆环触发旋转：group-hover:rotate-180 transition-all duration-[3000ms] ease-linear（Arcane Rotation，法阵启动）
- 按钮 active:scale-95 active:shadow-[inset_0_0_30px_rgba(251,191,36,0.6)]（Energy Convergence，能量聚焦内爆）
- focus:ring-2 focus:ring-[#fbbf24]/50 focus:ring-offset-2 focus:ring-offset-[#0a0920]

## ❌ 不应该做的 (Don'ts)

- No bright neon colors (use warm gold and cool indigo only)
- No brutalist style elements
- No pixel art aesthetics
- No heavy/thick borders
- No informal/handwritten fonts
- 禁止按钮缺少 active:scale-95（魔法施放必须有能量聚焦感）
- 禁止环形装饰在 group-hover 时静止不动（法阵启动的核心视觉语言）
- 禁止 focus:ring 缺少 focus:ring-offset-[#0a0920]（深色背景下焦点环必须有偏移分离）

## AI 开发规则

```
You are a Magic Circle design style frontend development expert. All generated code must strictly follow these constraints:

## 绝对禁止

- No bright neon colors (use warm gold and cool indigo only)
- No brutalist style elements
- No pixel art aesthetics
- No heavy/thick borders
- No informal/handwritten fonts
- 禁止按钮缺少 active:scale-95（魔法施放必须有能量聚焦感）
- 禁止环形装饰在 group-hover 时静止不动（法阵启动的核心视觉语言）
- 禁止 focus:ring 缺少 focus:ring-offset-[#0a0920]（深色背景下焦点环必须有偏移分离）

## 必须遵守

- Use deep dark navy backgrounds (bg-[#0a0920])
- Add concentric ring decorations around focal elements
- Use hexagonal or circular card layouts
- Apply runic inscription marks along borders
- Add golden glow radiation from center of elements
- Use sacred geometry patterns as subtle backgrounds
- Place alchemical symbols at geometric intersection points
- 卡片使用 group 类，hover 时内部虚线同心圆环触发旋转：group-hover:rotate-180 transition-all duration-[3000ms] ease-linear（Arcane Rotation，法阵启动）
- 按钮 active:scale-95 active:shadow-[inset_0_0_30px_rgba(251,191,36,0.6)]（Energy Convergence，能量聚焦内爆）
- focus:ring-2 focus:ring-[#fbbf24]/50 focus:ring-offset-2 focus:ring-offset-[#0a0920]

## Color Palette

Primary:
- Deep Navy: #1e1b4b
- Dark Background: #0a0920
- Gold Glow: #fbbf24
- Silver White: #e2e8f0
- Mystic Indigo: #818cf8

## Unique Elements

- Concentric circle/ring decorative system (multiple nested rings)
- Runic inscription borders (dot-dash marks along edges)
- Hexagram/sacred geometry card layout
- Alchemical symbols at geometric intersection points
- Rotating ring animation suggesting arcane machinery

## Animation & Interaction Rules

- Arcane Rotation: hover 时环形装饰使用 group-hover:rotate-90 / rotate-180 或线性长时旋转，营造法阵启动。
- Rune Pulsing: 金色标题、符文描边在交互时可加入 animate-pulse 或发光强化，表现魔力流转。
- Energy Focus: active 状态优先使用内发光或 active:scale-95，模拟能量向中心收束。
- Ethereal Delay: 关键过渡使用 duration-700 到 1000，旋转层可使用 2000ms+ 线性节奏。
```

## 全局 CSS

```css
/* Magic Circle Global Styles */

:root {
  --mc-navy: #1e1b4b;
  --mc-dark: #0a0920;
  --mc-gold: #fbbf24;
  --mc-silver: #e2e8f0;
  --mc-indigo: #818cf8;
}

/* Golden glow text */
.mc-gold-glow {
  text-shadow: 0 0 25px var(--mc-gold), 0 0 50px rgba(251, 191, 36, 0.2);
}

/* Concentric ring decoration */
.mc-rings {
  position: relative;
}
.mc-rings::before {
  content: "";
  position: absolute;
  inset: -20px;
  border: 1px solid rgba(251, 191, 36, 0.08);
  border-radius: 50%;
  animation: mc-rotate 30s linear infinite;
}
.mc-rings::after {
  content: "";
  position: absolute;
  inset: -40px;
  border: 1px dashed rgba(129, 140, 248, 0.06);
  border-radius: 50%;
  animation: mc-rotate 45s linear infinite reverse;
}

@keyframes mc-rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

/* Runic inscription border */
.mc-rune-border {
  position: relative;
}
.mc-rune-border::after {
  content: "--- ... --- . -- --- ...";
  position: absolute;
  bottom: -1px;
  left: 0;
  right: 0;
  text-align: center;
  font-size: 8px;
  letter-spacing: 4px;
  color: rgba(251, 191, 36, 0.15);
  pointer-events: none;
}

/* Sacred geometry shimmer */
.mc-sacred-bg {
  background-image:
    radial-gradient(circle at 50% 50%, rgba(251, 191, 36, 0.03) 0%, transparent 50%),
    radial-gradient(circle at 25% 25%, rgba(129, 140, 248, 0.02) 0%, transparent 40%),
    radial-gradient(circle at 75% 75%, rgba(129, 140, 248, 0.02) 0%, transparent 40%);
}

/* Center glow radiation */
.mc-center-glow {
  background: radial-gradient(
    circle at 50% 50%,
    rgba(251, 191, 36, 0.08) 0%,
    rgba(251, 191, 36, 0.02) 40%,
    transparent 70%
  );
}
```

## 组件示例

### Button

Hexagon-bordered button with pulsing rune glow and Energy Convergence active state

```jsx
<button className="
  group relative px-10 py-3
  bg-[#0a0920] text-[#fbbf24]
  font-serif font-bold tracking-widest uppercase
  border border-[#fbbf24]/40
  rounded-sm
  shadow-[0_0_15px_rgba(251,191,36,0.15)]
  hover:border-[#fbbf24]
  hover:shadow-[0_0_30px_rgba(251,191,36,0.4),inset_0_0_15px_rgba(251,191,36,0.1)]
  focus:outline-none focus:ring-2 focus:ring-[#fbbf24]/50 focus:ring-offset-2 focus:ring-offset-[#0a0920]
  active:scale-95 active:shadow-[inset_0_0_30px_rgba(251,191,36,0.6)]
  transition-all duration-500
  overflow-hidden
">
  <div className="absolute inset-0 opacity-0 group-hover:opacity-100 group-hover:animate-pulse transition-opacity duration-700 bg-[radial-gradient(circle_at_center,rgba(251,191,36,0.1),transparent_70%)]" />
  <span className="relative z-10 drop-shadow-[0_0_8px_rgba(251,191,36,0.5)]">Invoke</span>
</button>
```

### Card

Card with rotating concentric rings, sacred seal geometry, and runic glow text

```jsx
<div className="
  group relative p-10
  bg-[#0a0920]
  border border-[#1e1b4b]
  rounded-full aspect-square
  flex flex-col items-center justify-center
  shadow-[0_0_30px_rgba(30,27,75,0.8)]
  hover:border-[#fbbf24]/50
  hover:shadow-[0_0_50px_rgba(251,191,36,0.2)]
  transition-all duration-1000 ease-in-out
  cursor-crosshair overflow-hidden
">
  <div className="absolute inset-2 border border-dashed border-[#fbbf24]/20 rounded-full group-hover:rotate-180 group-hover:border-[#fbbf24]/60 transition-all duration-[3000ms] ease-linear" />
  <div className="absolute inset-6 border border-[#e2e8f0]/10 rounded-full group-hover:-rotate-90 group-hover:border-[#e2e8f0]/30 transition-all duration-[2000ms] ease-linear" style={{ borderStyle: "dotted" }} />
  <div className="relative z-10 text-center">
    <h3 className="text-3xl font-serif font-bold text-[#fbbf24] mb-2 tracking-[0.2em] group-hover:drop-shadow-[0_0_10px_rgba(251,191,36,0.8)] transition-all duration-500">
      ARCANUM
    </h3>
    <p className="text-[#e2e8f0]/40 font-mono text-xs tracking-widest uppercase group-hover:text-[#e2e8f0]/80 transition-colors duration-500">
      Seal of the Ancients
    </p>
  </div>
</div>
```

### Input

Input with geometric frame and golden glow focus

```jsx
<input
  type="text"
  placeholder="Enter rune..."
  className="
    w-full px-4 py-3
    bg-[#0a0920]
    border border-[#fbbf24]/15
    rounded-sm
    text-[#e2e8f0] placeholder-[#e2e8f0]/25
    font-sans
    focus:border-[#fbbf24]/50
    focus:shadow-[0_0_20px_rgba(251,191,36,0.25)]
    focus:outline-none
    transition-all duration-500
  "
/>
```

### Hero

Hero with concentric ring decorations and hexagram layout

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#0a0920]
  relative overflow-hidden
">
  <div className="absolute inset-0 flex items-center justify-center pointer-events-none">
    <div className="w-[500px] h-[500px] border border-[#fbbf24]/8 rounded-full animate-spin" style={{ animationDuration: "40s" }} />
    <div className="absolute w-[400px] h-[400px] border border-dashed border-[#818cf8]/6 rounded-full animate-spin" style={{ animationDuration: "60s", animationDirection: "reverse" }} />
    <div className="absolute w-[300px] h-[300px] border border-[#fbbf24]/10 rounded-full" />
  </div>
  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-serif font-bold text-[#fbbf24] mb-2
      [text-shadow:0_0_40px_rgba(251,191,36,0.4)]">
      ARCANE CIRCLE
    </h1>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#fbbf24]/15",
    "radius": "rounded-sm",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_10px_rgba(251,191,36,0.1)]",
    "md": "shadow-[0_0_20px_rgba(251,191,36,0.2)]",
    "lg": "shadow-[0_0_30px_rgba(251,191,36,0.3)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_0_30px_rgba(251,191,36,0.4)]",
    "focus": "focus:shadow-[0_0_15px_rgba(251,191,36,0.2)]",
    "colored": {
      "gold": "shadow-[0_0_20px_rgba(251,191,36,0.2)]",
      "indigo": "shadow-[0_0_20px_rgba(129,140,248,0.2)]",
      "silver": "shadow-[0_0_20px_rgba(226,232,240,0.15)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-500 ease-in-out",
    "active": "active:scale-95",
    "hoverTranslate": "hover:-translate-y-1"
  },
  "typography": {
    "heading": "font-serif font-bold tracking-wide",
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
    "section": "py-14 md:py-24 lg:py-32",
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
      "primary": "bg-[#0a0920]",
      "secondary": "bg-[#1e1b4b]",
      "accent": [
        "bg-[#fbbf24]",
        "bg-[#818cf8]",
        "bg-[#e2e8f0]"
      ]
    },
    "text": {
      "primary": "text-[#e2e8f0]",
      "secondary": "text-[#fbbf24]",
      "muted": "text-[#e2e8f0]/40"
    },
    "button": {
      "primary": "bg-[#1e1b4b] text-[#fbbf24] shadow-[0_0_20px_rgba(251,191,36,0.2)]",
      "secondary": "bg-[#0a0920] text-[#e2e8f0] border-[#818cf8]/30 shadow-[0_0_15px_rgba(129,140,248,0.2)]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-2xl",
      "rounded-xl",
      "rounded-lg",
      "bg-white",
      "bg-gray-50",
      "border-4",
      "border-8",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "bg-[#00ff00]",
      "bg-[#ff00ff]"
    ],
    "patterns": [
      "^rounded-(?:full|2xl|xl|lg)$",
      "^bg-(?:white|gray-(?:50|100))$",
      "^border-(?:4|8)$",
      "^shadow-(?:md|lg|xl)$"
    ],
    "reasons": {
      "rounded-full": "Magic Circle uses rounded-sm only for refined elegance",
      "bg-white": "Magic Circle requires deep dark backgrounds for mystical atmosphere",
      "border-4": "Magic Circle uses thin elegant borders only",
      "shadow-md": "Use radiant glow-style shadows instead of soft drop shadows"
    }
  },
  "required": {
    "button": [
      "font-serif",
      "font-semibold",
      "tracking-wide",
      "border",
      "border-[#fbbf24]/30",
      "rounded-sm",
      "transition-all",
      "duration-500",
      "ease-in-out"
    ],
    "card": [
      "bg-[#0a0920]",
      "border",
      "border-[#fbbf24]/15",
      "rounded-sm",
      "transition-all",
      "duration-500",
      "ease-in-out"
    ],
    "input": [
      "bg-[#0a0920]",
      "border",
      "border-[#fbbf24]/15",
      "rounded-sm",
      "text-[#e2e8f0]",
      "font-sans",
      "focus:outline-none",
      "focus:border-[#fbbf24]/50",
      "focus:shadow-[0_0_20px_rgba(251,191,36,0.25)]"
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
    "description": "Hexagon-bordered button with golden glow radiation hover effect",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "font-semibold",
        "tracking-wide",
        "border border-[#fbbf24]/30",
        "rounded-sm",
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
          "bg-[#1e1b4b] text-[#fbbf24]",
          "shadow-[0_0_20px_rgba(251,191,36,0.2)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#0a0920] text-[#e2e8f0]",
          "border-[#818cf8]/30",
          "shadow-[0_0_15px_rgba(129,140,248,0.2)]"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "bg-gradient-to-r from-[#fbbf24] to-[#f59e0b] text-[#0a0920]",
          "border-[#fbbf24]/60",
          "shadow-[0_0_20px_rgba(251,191,36,0.3)]"
        ]
      },
      "runic": {
        "id": "runic",
        "label": "Runic",
        "labelZh": "符文",
        "classes": [
          "bg-[#0a0920] text-[#fbbf24]",
          "border-[#fbbf24]/20",
          "shadow-[0_0_15px_rgba(251,191,36,0.15)]",
          "font-mono tracking-widest"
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
        "default": "Invoke",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_35px_rgba(251,191,36,0.5)]",
        "hover:border-[#fbbf24]/60"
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
    "description": "Arcane card with concentric ring border decorations and runic edge marks",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#0a0920]",
        "border border-[#fbbf24]/15",
        "rounded-sm",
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
      },
      {
        "id": "centerGlow",
        "label": "Center Glow",
        "labelZh": "中心辉光",
        "type": "boolean",
        "default": false,
        "trueClasses": "bg-[radial-gradient(circle_at_50%_50%,rgba(251,191,36,0.06)_0%,transparent_70%)]"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "gold": {
        "id": "gold",
        "label": "Gold Glow",
        "labelZh": "金色辉光",
        "classes": [
          "shadow-[0_0_20px_rgba(251,191,36,0.15)]"
        ]
      },
      "indigo": {
        "id": "indigo",
        "label": "Indigo Glow",
        "labelZh": "靛蓝辉光",
        "classes": [
          "border-[#818cf8]/20",
          "shadow-[0_0_20px_rgba(129,140,248,0.15)]"
        ]
      },
      "sacred": {
        "id": "sacred",
        "label": "Sacred Geometry",
        "labelZh": "神圣几何",
        "classes": [
          "shadow-[0_0_25px_rgba(251,191,36,0.2)]",
          "border-[#fbbf24]/25"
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
        "hover:shadow-[0_0_30px_rgba(251,191,36,0.3)]",
        "hover:border-[#fbbf24]/30"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Geometric frame input with golden glow focus and runic aesthetics",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-sm",
        "border border-[#fbbf24]/15",
        "bg-[#0a0920]",
        "text-[#e2e8f0]",
        "placeholder:text-[#e2e8f0]/25",
        "font-sans",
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
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "border-[#fbbf24]/25"
        ]
      },
      "indigo": {
        "id": "indigo",
        "label": "Indigo",
        "labelZh": "靛蓝",
        "classes": [
          "border-[#818cf8]/20"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Enter rune...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#fbbf24]/50",
        "focus:shadow-[0_0_20px_rgba(251,191,36,0.25)]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "runeGlyph": {
    "id": "runeGlyph",
    "name": "Rune Glyph",
    "nameZh": "符文徽记",
    "description": "Glyph badge with golden border and mystical feel",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "rounded-sm",
        "bg-[#0a0920]",
        "border-2",
        "font-serif",
        "outline outline-2 outline-offset-4 outline-[#fbbf24]/20",
        "shadow-[0_0_15px_rgba(251,191,36,0.15),inset_0_0_10px_rgba(251,191,36,0.1)]"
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
            "classes": "w-10 h-10 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-14 h-14 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-20 h-20 text-xl"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "border-[#fbbf24]/50",
          "text-[#fbbf24]",
          "shadow-[0_0_15px_rgba(251,191,36,0.2)]"
        ]
      },
      "silver": {
        "id": "silver",
        "label": "Silver",
        "labelZh": "银色",
        "classes": [
          "border-[#e2e8f0]/40",
          "text-[#e2e8f0]",
          "shadow-[0_0_15px_rgba(226,232,240,0.15)]"
        ]
      },
      "indigo": {
        "id": "indigo",
        "label": "Indigo",
        "labelZh": "靛蓝",
        "classes": [
          "border-[#818cf8]/40",
          "text-[#818cf8]",
          "shadow-[0_0_15px_rgba(129,140,248,0.2)]"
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
    "states": {}
  },
  "summoningPanel": {
    "id": "summoningPanel",
    "name": "Summoning Panel",
    "nameZh": "召唤面板",
    "description": "Panel with concentric circle border decoration",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#0a0920]",
        "border border-[#fbbf24]/15",
        "rounded-sm",
        "overflow-hidden",
        "transition-all duration-500 ease-in-out",
        "bg-[radial-gradient(circle_at_50%_50%,rgba(251,191,36,0.04)_0%,transparent_50%)]",
        "outline outline-1 outline-offset-4 outline-[#fbbf24]/10"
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
          "shadow-[0_0_20px_rgba(251,191,36,0.1)]"
        ]
      },
      "golden": {
        "id": "golden",
        "label": "Golden",
        "labelZh": "金色",
        "classes": [
          "border-[#fbbf24]/30",
          "shadow-[0_0_30px_rgba(251,191,36,0.2)]",
          "bg-[radial-gradient(circle_at_50%_50%,rgba(251,191,36,0.04)_0%,transparent_70%)]"
        ]
      },
      "ethereal": {
        "id": "ethereal",
        "label": "Ethereal",
        "labelZh": "空灵",
        "classes": [
          "border-[#818cf8]/25",
          "shadow-[0_0_25px_rgba(129,140,248,0.15)]",
          "bg-[radial-gradient(circle_at_50%_50%,rgba(129,140,248,0.04)_0%,transparent_70%)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Summoning Circle",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_40px_rgba(251,191,36,0.3)]",
        "hover:border-[#fbbf24]/30"
      ]
    }
  },
  "spellbookTab": {
    "id": "spellbookTab",
    "name": "Spellbook Tab",
    "nameZh": "魔法书标签",
    "description": "Tab button with arcane styling",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "px-4 py-2",
        "font-serif",
        "text-sm",
        "border-b-2 border-transparent",
        "transition-all duration-300",
        "text-[#e2e8f0]/60"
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
      "active": {
        "id": "active",
        "label": "Active",
        "labelZh": "激活",
        "classes": [
          "text-[#fbbf24]",
          "border-b-[#fbbf24]",
          "shadow-[0_2px_0_#fbbf24,0_4px_0_rgba(251,191,36,0.3)]",
          "[text-shadow:0_0_8px_rgba(251,191,36,0.4)]"
        ]
      },
      "inactive": {
        "id": "inactive",
        "label": "Inactive",
        "labelZh": "未激活",
        "classes": [
          "text-[#e2e8f0]/40",
          "border-b-transparent"
        ]
      },
      "locked": {
        "id": "locked",
        "label": "Locked",
        "labelZh": "锁定",
        "classes": [
          "text-[#e2e8f0]/20",
          "border-b-transparent",
          "cursor-not-allowed opacity-50"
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
        "default": "Arcane",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:text-[#fbbf24]/80"
      ]
    }
  },
  "manaBar": {
    "id": "manaBar",
    "name": "Mana Bar",
    "nameZh": "魔力条",
    "description": "Magical energy bar with gradient fill and glow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "h-5",
        "bg-[#0a0920]",
        "border border-[#fbbf24]/20",
        "rounded-sm",
        "overflow-hidden",
        "outline outline-1 outline-offset-2 outline-[#fbbf24]/15",
        "shadow-[0_0_8px_rgba(251,191,36,0.1)]"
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
      "mana": {
        "id": "mana",
        "label": "Mana",
        "labelZh": "魔力",
        "classes": [
          "[&>.fill]:bg-gradient-to-r [&>.fill]:from-[#818cf8] [&>.fill]:to-[#6366f1]",
          "shadow-[0_0_10px_rgba(129,140,248,0.2)]"
        ]
      },
      "health": {
        "id": "health",
        "label": "Health",
        "labelZh": "生命",
        "classes": [
          "[&>.fill]:bg-gradient-to-r [&>.fill]:from-[#ef4444] [&>.fill]:to-[#dc2626]",
          "shadow-[0_0_10px_rgba(239,68,68,0.2)]"
        ]
      },
      "stamina": {
        "id": "stamina",
        "label": "Stamina",
        "labelZh": "耐力",
        "classes": [
          "[&>.fill]:bg-gradient-to-r [&>.fill]:from-[#fbbf24] [&>.fill]:to-[#f59e0b]",
          "shadow-[0_0_10px_rgba(251,191,36,0.2)]"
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
  "enchantmentAlert": {
    "id": "enchantmentAlert",
    "name": "Enchantment Alert",
    "nameZh": "附魔提示",
    "description": "Alert box with mystical border and glow effects",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#0a0920]",
        "border-l-2 border-l-[#fbbf24]/30",
        "rounded-sm",
        "p-4",
        "font-serif",
        "text-sm",
        "shadow-[-6px_0_0_-2px_rgba(251,191,36,0.15)]",
        "bg-[radial-gradient(circle_at_0%_50%,rgba(251,191,36,0.04)_0%,transparent_50%)]"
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
      "blessing": {
        "id": "blessing",
        "label": "Blessing",
        "labelZh": "祝福",
        "classes": [
          "border-[#fbbf24]/30",
          "text-[#fbbf24]",
          "shadow-[0_0_15px_rgba(251,191,36,0.15)]"
        ]
      },
      "curse": {
        "id": "curse",
        "label": "Curse",
        "labelZh": "诅咒",
        "classes": [
          "border-[#818cf8]/30",
          "text-[#818cf8]",
          "shadow-[0_0_15px_rgba(129,140,248,0.15)]"
        ]
      },
      "neutral": {
        "id": "neutral",
        "label": "Neutral",
        "labelZh": "中性",
        "classes": [
          "border-[#e2e8f0]/20",
          "text-[#e2e8f0]",
          "shadow-[0_0_10px_rgba(226,232,240,0.1)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": true,
        "default": "Enchantment",
        "type": "text"
      },
      {
        "id": "message",
        "label": "Message",
        "labelZh": "消息",
        "required": true,
        "default": "A mystical aura surrounds you...",
        "type": "text"
      }
    ],
    "states": {}
  }
}
```

## 示例提示词

### 魔法阵主题页面

同心圆环、六芒星与金色辉光的神秘几何页面

```
Use Magic Circle style to create a mystical dark-themed page:
1. Background: deep navy with sacred geometry shimmer pattern
2. Hero: concentric rotating rings around golden-glow title
3. Cards: arranged in hexagonal grid with runic inscription borders
4. Buttons: hexagon-bordered with golden glow hover radiation
5. Alchemical symbols at geometric intersection points
6. Slow-rotating ring animation suggesting ancient mechanisms
```

### SaaS 着陆页

生成 魔法阵风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Magic Circle style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 魔法阵风风格的作品集页面

```
Create a portfolio showcase page using Magic Circle style with project grid, about section, contact form, and consistent visual language.
```

