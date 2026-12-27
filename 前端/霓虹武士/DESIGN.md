# 霓虹武士风 (Neon Samurai)

**Slug**: `neon-samurai`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 霓虹武士, 赛博武士, 日本, 霓虹, 传统融合, 动作, 刀锋, 鸟居, expressive, bold

---

## 简介

日本传统武士美学与霓虹赛博朋克的碰撞融合，刀锋斜切线条、朱红的鸟居门框架、书法笔触与双色霓虹光效交织，浮世绘遇见霓虹灯的未来都市武道。

## 设计理念

Neon Samurai fuses Japanese bushido aesthetics with cyberpunk neon luminance, forging a style of relentless tension and kinetic energy.

Core principles:
- Katana slash geometry: diagonal tapered strokes cut across layouts as decorative dividers
- Torii gate framing: section containers shaped like sacred gate structures
- Dual-color glow: stroke color differs from its glow halo (purple stroke, blue glow)
- Armor-plate panels: angular card shapes inspired by samurai yoroi plate segments
- Ink splatter accents: burst particles on hover and interaction states
- Calligraphy brush strokes: neon-lit brush-stroke underlines and dividers
- Smoke/mist overlays: atmospheric depth through translucent background wisps

## 配色方案

- **主色 (Primary)**: `#dc2626`
- **次色 (Secondary)**: `#080818`
- **强调色 (Accent)**:
  - Accent 1: `#a020f0`
  - Accent 2: `#38bdf8`
  - Accent 3: `#fbbf24`
  - Accent 4: `#ff1253`

## ✅ 应该做的 (Do's)

- Use dark navy backgrounds (bg-[#080818])
- Add katana diagonal slash-stroke decorations
- Use torii gate shapes as section frames
- Apply dual-color glow (stroke != glow color)
- Use armor-plate angular card shapes
- Add ink splatter burst accents on hover
- Use calligraphy brush-stroke dividers with neon glow

## ❌ 不应该做的 (Don'ts)

- No soft pastel colors or light backgrounds
- No rounded-full or large border radius
- No organic/irregular rounded shapes
- No serif fonts
- No standard drop shadows (use neon glow only)

## AI 开发规则

```
你是一位专精于 Neon Samurai（霓虹武士风）风格的前端开发专家。所有生成的代码都必须严格遵守以下规范：

## 绝对禁止

- No soft pastel colors or light backgrounds
- No rounded-full or large border radius
- No organic/irregular rounded shapes
- No serif fonts
- No standard drop shadows (use neon glow only)

## 必须遵守

- Use dark navy backgrounds (bg-[#080818])
- Add katana diagonal slash-stroke decorations
- Use torii gate shapes as section frames
- Apply dual-color glow (stroke != glow color)
- Use armor-plate angular card shapes
- Add ink splatter burst accents on hover
- Use calligraphy brush-stroke dividers with neon glow

## 必须遵循

- 深藏青背景：bg-[#080818] 或类似的近黑色
- 霓虹红主色：#dc2626，配发光效果
- 双色发光：描边色与发光色不同（例如紫色文字配蓝色光晕）
- 用刀锋斜切对角线作为装饰元素
- 用鸟居造型作为区块外框
- 卡片使用铠甲板式的多角 clip-path
- 输入框使用笔触式下划线（而非实心方框边框）
- hover 时触发墨溅爆裂点缀

## 配色方案

主色：
- 霓虹红：#dc2626
- 深藏青：#080818
- 电紫色：#a020f0
- 霓虹蓝：#38bdf8
- 金色：#fbbf24

## 独特元素

- 刀锋斜切装饰线（收窄的 SVG 路径）
- 鸟居造型边框（双梁顶部边框）
- 双色发光效果（描边色 != 发光色）
- 铠甲板式多角卡片 clip-path
- 书法笔触霓虹分隔线

## 动效与交互规则

- 居合斩（Katana Slash）：交互必须在 75ms 到 100ms 内完成，斜线扫光要有一刀入鞘般的干脆感。
- 目标锁定（Target Lock）：hover 时边角标记应变亮并收拢，模拟锁定反馈。
- 致命光晕（Lethal Glow）：发光要保持浓缩和高饱和（红/紫），避免大面积柔光雾化。
- 瞬间格挡（Instant Parry）：active 状态要以轻微的 X 轴抖动或即时反色来给出反馈，绝不使用柔和缩放。
```

## 全局 CSS

```css
/* Neon Samurai Global Styles */

:root {
  --ns-red: #dc2626;
  --ns-dark: #080818;
  --ns-purple: #a020f0;
  --ns-blue: #38bdf8;
  --ns-gold: #fbbf24;
}

/* Dual-color neon text glow (red text, blue glow) */
.ns-dual-glow {
  text-shadow: 0 0 20px var(--ns-blue), 0 0 40px rgba(56, 189, 248, 0.3);
  color: var(--ns-red);
}

/* Katana slash diagonal line */
.ns-slash-line {
  position: relative;
}
.ns-slash-line::after {
  content: "";
  position: absolute;
  top: 50%;
  left: -10%;
  right: -10%;
  height: 2px;
  background: linear-gradient(135deg, transparent 10%, var(--ns-red) 30%, var(--ns-red) 70%, transparent 90%);
  box-shadow: 0 0 12px var(--ns-blue);
  transform: rotate(-15deg);
  pointer-events: none;
}

/* Torii gate frame */
.ns-torii-frame {
  border-top: 3px solid var(--ns-red);
  border-left: 2px solid var(--ns-red);
  border-right: 2px solid var(--ns-red);
  box-shadow: 0 -4px 15px rgba(220, 38, 38, 0.3);
  position: relative;
}
.ns-torii-frame::before {
  content: "";
  position: absolute;
  top: 8px;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--ns-red);
  opacity: 0.5;
}

/* Armor-plate clip path */
.ns-armor-clip {
  clip-path: polygon(0 0, calc(100% - 16px) 0, 100% 16px, 100% 100%, 16px 100%, 0 calc(100% - 16px));
}

/* Smoke overlay */
.ns-smoke::before {
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 50% 80%, rgba(220, 38, 38, 0.04) 0%, transparent 70%);
  pointer-events: none;
}

/* Scan line overlay */
.ns-scanlines::before {
  content: "";
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0, 0, 0, 0.08) 2px,
    rgba(0, 0, 0, 0.08) 4px
  );
  pointer-events: none;
}

.neon-samurai-filter { filter: brightness(1.05) contrast(1.02); }

.neon-samurai-focus { outline: 2px solid var(--neon-samurai-primary, currentColor); outline-offset: 2px; }

/* Additional techniques */
@keyframes neon-samurai-shimmer { from { background-position: -200% 0; } to { background-position: 200% 0; } }

.neon-samurai-glass { backdrop-filter: blur(8px) saturate(150%); -webkit-backdrop-filter: blur(8px) saturate(150%); }
```

## 组件示例

### Button

Sharp-edged button with slash-mark corner cuts and dual-color neon glow

```jsx
<button className="
  group relative overflow-hidden
  px-6 py-3
  bg-[#080818] text-[#dc2626]
  font-sans font-bold uppercase tracking-widest
  border border-[#dc2626]/60
  shadow-[0_0_12px_rgba(220,38,38,0.35)]
  hover:bg-[#dc2626] hover:text-white
  hover:shadow-[0_0_18px_rgba(220,38,38,0.75)]
  active:translate-x-[3px]
  transition-all duration-100 ease-linear
">
  <span className="absolute top-0 right-0 h-3 w-3 border-t border-r border-[#a020f0] transition-all duration-100 ease-linear group-hover:h-2 group-hover:w-2 group-hover:border-white" />
  <span className="absolute bottom-0 left-0 h-3 w-3 border-b border-l border-[#a020f0] transition-all duration-100 ease-linear group-hover:h-2 group-hover:w-2 group-hover:border-white" />
  <span className="absolute left-[-35%] top-1/2 h-[1px] w-[30%] -translate-y-1/2 rotate-[-20deg] bg-[#dc2626] opacity-0 group-hover:opacity-100 group-hover:left-[110%] transition-all duration-100 ease-linear" />
  <span className="relative z-10">Strike</span>
</button>
```

### Card

Armor-plate styled card with angular borders and neon edge glow

```jsx
<div className="
  group relative p-8
  bg-[#080818]
  border border-[#dc2626]/35
  shadow-[0_0_12px_rgba(220,38,38,0.2)]
  hover:shadow-[0_0_20px_rgba(220,38,38,0.55)]
  hover:border-[#dc2626]
  transition-all duration-100 ease-linear
  [clip-path:polygon(0_0,calc(100%-16px)_0,100%_16px,100%_100%,16px_100%,0_calc(100%-16px))]
">
  <span className="absolute top-3 right-3 h-4 w-4 border-t border-r border-[#a020f0] transition-all duration-100 ease-linear group-hover:h-3 group-hover:w-3 group-hover:border-white" />
  <span className="absolute bottom-3 left-3 h-4 w-4 border-b border-l border-[#a020f0] transition-all duration-100 ease-linear group-hover:h-3 group-hover:w-3 group-hover:border-white" />
  <span className="absolute left-[-25%] top-1/2 h-[1px] w-[22%] -translate-y-1/2 bg-gradient-to-r from-transparent via-white to-transparent opacity-0 group-hover:opacity-100 group-hover:left-[105%] transition-all duration-100 ease-linear" />
  <h3 className="text-2xl font-sans font-bold text-[#dc2626] uppercase tracking-wider mb-3 transition-colors duration-75 group-hover:text-white">
    BUSHIDO
  </h3>
  <div className="h-[2px] w-12 bg-[#a020f0] mb-4 transition-all duration-100 ease-linear group-hover:w-24 group-hover:bg-[#dc2626]" />
  <p className="text-white/55 font-sans">
    The way of the warrior, illuminated by precise neon steel.
  </p>
</div>
```

### Input

Brush-stroke underline input with neon glow focus

```jsx
<input
  type="text"
  placeholder="Enter command..."
  className="
    w-full px-4 py-3
    bg-transparent
    border-b-2 border-[#dc2626]/30
    text-white placeholder-white/25
    font-sans
    focus:border-[#dc2626]
    focus:shadow-[0_2px_15px_rgba(220,38,38,0.4)]
    focus:outline-none
    transition-all duration-300
  "
/>
```

### Hero

Full-screen hero with torii gate frame, diagonal slashes, and smoke overlay

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#080818]
  relative overflow-hidden
">
  <div className="absolute inset-0 opacity-[0.03]" style={{
    backgroundImage: "repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(220,38,38,0.3) 2px, rgba(220,38,38,0.3) 4px)"
  }} />
  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-sans font-bold text-[#dc2626] uppercase tracking-widest mb-2
      [text-shadow:0_0_30px_rgba(220,38,38,0.6)]">
      NEON
    </h1>
    <h2 className="text-4xl md:text-6xl font-sans font-bold text-[#a020f0] uppercase tracking-widest mb-6
      [text-shadow:0_0_20px_rgba(56,189,248,0.5)]">
      SAMURAI
    </h2>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#dc2626]/30",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_8px_rgba(220,38,38,0.3)]",
    "md": "shadow-[0_0_15px_rgba(220,38,38,0.4)]",
    "lg": "shadow-[0_0_25px_rgba(220,38,38,0.5)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_0_25px_rgba(220,38,38,0.7)]",
    "focus": "focus:shadow-[0_0_15px_rgba(220,38,38,0.4)]",
    "colored": {
      "red": "shadow-[0_0_15px_rgba(220,38,38,0.4)]",
      "purple": "shadow-[0_0_15px_rgba(160,32,240,0.4)]",
      "blue": "shadow-[0_0_15px_rgba(56,189,248,0.4)]",
      "dualPurpleBlue": "shadow-[0_0_20px_rgba(56,189,248,0.5)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-95",
    "hoverTranslate": "hover:-translate-y-1"
  },
  "typography": {
    "heading": "font-sans font-bold uppercase tracking-widest",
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
      "primary": "bg-[#080818]",
      "secondary": "bg-[#111122]",
      "accent": [
        "bg-[#dc2626]",
        "bg-[#a020f0]",
        "bg-[#38bdf8]",
        "bg-[#fbbf24]"
      ]
    },
    "text": {
      "primary": "text-white",
      "secondary": "text-[#dc2626]",
      "muted": "text-white/40"
    },
    "button": {
      "primary": "bg-[#dc2626] text-white shadow-[0_0_15px_rgba(220,38,38,0.5)]",
      "secondary": "bg-[#080818] text-[#dc2626] border-[#dc2626] shadow-[0_0_10px_rgba(220,38,38,0.3)]",
      "danger": "bg-[#a020f0] text-white shadow-[0_0_15px_rgba(160,32,240,0.5)]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-full",
      "rounded-2xl",
      "rounded-xl",
      "rounded-lg",
      "bg-white",
      "bg-gray-50",
      "bg-gray-100",
      "text-gray-900",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "font-serif",
      "bg-pink-100",
      "bg-pink-50",
      "bg-rose-50"
    ],
    "patterns": [
      "^rounded-(?:full|2xl|xl|lg)$",
      "^bg-(?:white|gray-(?:50|100))$",
      "^bg-(?:pink|rose|sky|teal)-(?:50|100|200)$",
      "^font-serif$",
      "^shadow-(?:md|lg|xl)$"
    ],
    "reasons": {
      "rounded-full": "Neon Samurai uses sharp angular geometry, no rounded shapes",
      "bg-white": "Neon Samurai requires dark navy/black backgrounds only",
      "shadow-md": "Use neon glow shadows with dual-color effects instead",
      "font-serif": "Neon Samurai uses bold geometric sans-serif only"
    }
  },
  "required": {
    "button": [
      "font-sans",
      "font-bold",
      "uppercase",
      "tracking-widest",
      "border",
      "border-[#dc2626]/60",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "bg-[#080818]",
      "border",
      "border-[#dc2626]/30",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "input": [
      "bg-transparent",
      "border-b-2",
      "border-[#dc2626]/30",
      "text-white",
      "font-sans",
      "focus:outline-none",
      "focus:border-[#dc2626]",
      "focus:shadow-[0_2px_15px_rgba(56,189,248,0.4)]"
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
    "description": "Sharp-edged button with katana slash corner marks and dual-color neon glow",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "relative",
        "font-sans",
        "font-bold",
        "uppercase",
        "tracking-widest",
        "border border-[#dc2626]/60",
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
      },
      {
        "id": "slashCorners",
        "label": "Slash Corner Marks",
        "labelZh": "斜切角标",
        "type": "boolean",
        "default": true,
        "trueClasses": "before:content-[''] before:absolute before:top-0 before:right-0 before:w-3 before:h-3 before:border-t before:border-r before:border-[#a020f0] after:content-[''] after:absolute after:bottom-0 after:left-0 after:w-3 after:h-3 after:border-b after:border-l after:border-[#a020f0]"
      }
    ],
    "variants": {
      "primary": {
        "id": "primary",
        "label": "Primary",
        "labelZh": "主要",
        "classes": [
          "bg-[#dc2626] text-white",
          "shadow-[0_0_15px_rgba(220,38,38,0.5)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#080818] text-[#dc2626]",
          "border-[#dc2626]",
          "shadow-[0_0_10px_rgba(220,38,38,0.3)]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#a020f0] text-white",
          "border-[#a020f0]/60",
          "shadow-[0_0_15px_rgba(160,32,240,0.5)]"
        ]
      },
      "dualGlow": {
        "id": "dualGlow",
        "label": "Dual Glow",
        "labelZh": "双色辉光",
        "classes": [
          "bg-[#080818] text-[#a020f0]",
          "border-[#a020f0]/50",
          "shadow-[0_0_15px_rgba(56,189,248,0.4)]"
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
        "default": "Strike",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_25px_rgba(56,189,248,0.5)]",
        "hover:border-[#dc2626]"
      ],
      "active": [
        "active:scale-95 active:shadow-[0_0_8px_rgba(220,38,38,0.4)]"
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
    "description": "Armor-plate styled card with angular clip-path and neon edge glow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#080818]",
        "border border-[#dc2626]/30",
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
      },
      {
        "id": "armorClip",
        "label": "Armor Plate Clip",
        "labelZh": "甲板裁切",
        "type": "boolean",
        "default": false,
        "trueClasses": "[clip-path:polygon(0_0,calc(100%-16px)_0,100%_16px,100%_100%,16px_100%,0_calc(100%-16px))]"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "neonRed": {
        "id": "neonRed",
        "label": "Neon Red",
        "labelZh": "霓虹红",
        "classes": [
          "shadow-[0_0_15px_rgba(220,38,38,0.3)]"
        ]
      },
      "neonPurple": {
        "id": "neonPurple",
        "label": "Neon Purple",
        "labelZh": "霓虹紫",
        "classes": [
          "border-[#a020f0]/30",
          "shadow-[0_0_15px_rgba(160,32,240,0.3)]"
        ]
      },
      "dualGlow": {
        "id": "dualGlow",
        "label": "Dual Glow",
        "labelZh": "双色辉光",
        "classes": [
          "border-[#a020f0]/30",
          "shadow-[0_0_15px_rgba(56,189,248,0.25)]"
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
        "hover:shadow-[0_0_25px_rgba(220,38,38,0.5)]",
        "hover:border-[#dc2626]/60"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Brush-stroke underline input with dual-color neon glow focus",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "border-b-2 border-[#dc2626]/30",
        "bg-transparent",
        "text-white",
        "placeholder:text-white/25",
        "font-sans",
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
          "border-[#dc2626]/40"
        ]
      },
      "purple": {
        "id": "purple",
        "label": "Purple",
        "labelZh": "紫色",
        "classes": [
          "border-[#a020f0]/30"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Enter command...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#dc2626]",
        "focus:shadow-[0_2px_15px_rgba(56,189,248,0.4)]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "katanaSlash": {
    "id": "katanaSlash",
    "name": "Katana Slash",
    "nameZh": "刀斩分割线",
    "description": "Decorative divider with diagonal slash line and neon glow, evoking a katana cut",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "w-full",
        "h-3",
        "my-6",
        "rotate-[-2deg]",
        "bg-[linear-gradient(105deg,#e2e8f0_0%,#94a3b8_30%,#e2e8f0_50%,#64748b_70%,#e2e8f0_100%)]",
        "[clip-path:polygon(0_30%,10%_60%,20%_20%,30%_50%,40%_10%,50%_40%,60%_5%,70%_35%,80%_15%,90%_45%,100%_25%,100%_75%,90%_55%,80%_85%,70%_65%,60%_95%,50%_60%,40%_90%,30%_50%,20%_80%,10%_40%,0_70%)]",
        "transition-all duration-300 ease-in-out"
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
      "red": {
        "id": "red",
        "label": "Red",
        "labelZh": "赤红",
        "classes": [
          "bg-[#dc2626]",
          "shadow-[0_0_12px_rgba(220,38,38,0.6),0_0_4px_rgba(220,38,38,0.8)]"
        ]
      },
      "purple": {
        "id": "purple",
        "label": "Purple",
        "labelZh": "紫色",
        "classes": [
          "bg-[#a020f0]",
          "shadow-[0_0_12px_rgba(160,32,240,0.6),0_0_4px_rgba(160,32,240,0.8)]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "bg-[#38bdf8]",
          "shadow-[0_0_12px_rgba(56,189,248,0.6),0_0_4px_rgba(56,189,248,0.8)]"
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
    "states": {
      "hover": [
        "hover:shadow-[0_0_20px_rgba(220,38,38,0.8)]",
        "hover:scale-x-105"
      ]
    }
  },
  "kamonBadge": {
    "id": "kamonBadge",
    "name": "Kamon Badge",
    "nameZh": "家纹徽章",
    "description": "Hexagonal badge styled like a Japanese family crest with neon outline",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex",
        "items-center",
        "justify-center",
        "clip-path-[polygon(25%_0%,75%_0%,100%_50%,75%_100%,25%_100%,0%_50%)]",
        "border-2",
        "outline outline-2 outline-offset-4",
        "shadow-[0_0_0_6px_#080818,0_0_0_8px_currentColor]",
        "bg-[radial-gradient(circle,transparent_30%,currentColor_31%,currentColor_33%,transparent_34%)]",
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
            "classes": "w-20 h-20 text-lg"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "fire": {
        "id": "fire",
        "label": "Fire",
        "labelZh": "火",
        "classes": [
          "bg-[#080818]",
          "border-[#dc2626]",
          "text-[#dc2626]",
          "outline-[#dc2626]",
          "shadow-[0_0_15px_rgba(220,38,38,0.5)]"
        ]
      },
      "water": {
        "id": "water",
        "label": "Water",
        "labelZh": "水",
        "classes": [
          "bg-[#080818]",
          "border-[#38bdf8]",
          "text-[#38bdf8]",
          "outline-[#38bdf8]",
          "shadow-[0_0_15px_rgba(56,189,248,0.5)]"
        ]
      },
      "wind": {
        "id": "wind",
        "label": "Wind",
        "labelZh": "风",
        "classes": [
          "bg-[#080818]",
          "border-[#a020f0]",
          "text-[#a020f0]",
          "outline-[#a020f0]",
          "shadow-[0_0_15px_rgba(160,32,240,0.5)]"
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
        "hover:shadow-[0_0_25px_rgba(220,38,38,0.7)]",
        "hover:scale-110"
      ]
    }
  },
  "dojoPanel": {
    "id": "dojoPanel",
    "name": "Dojo Panel",
    "nameZh": "道场面板",
    "description": "Panel with traditional dojo aesthetic and neon accents",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#1a0f0a]",
        "bg-[repeating-linear-gradient(180deg,transparent,transparent_12px,rgba(139,90,43,0.08)_12px,rgba(139,90,43,0.08)_24px)]",
        "border border-[#dc2626]/20",
        "border-b-4 border-b-[#dc2626]/30",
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
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "border-[#dc2626]/20",
          "shadow-[0_0_10px_rgba(220,38,38,0.15)]"
        ]
      },
      "combat": {
        "id": "combat",
        "label": "Combat",
        "labelZh": "战斗",
        "classes": [
          "border-[#dc2626]/50",
          "shadow-[0_0_20px_rgba(220,38,38,0.4)]",
          "bg-[#1a0f0a]/95",
          "bg-[repeating-linear-gradient(180deg,transparent,transparent_12px,rgba(139,90,43,0.08)_12px,rgba(139,90,43,0.08)_24px)]"
        ]
      },
      "meditation": {
        "id": "meditation",
        "label": "Meditation",
        "labelZh": "冥想",
        "classes": [
          "border-[#a020f0]/30",
          "shadow-[0_0_15px_rgba(160,32,240,0.2)]",
          "bg-[#12080a]/90",
          "bg-[repeating-linear-gradient(180deg,transparent,transparent_12px,rgba(139,90,43,0.06)_12px,rgba(139,90,43,0.06)_24px)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Dojo",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Panel content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_25px_rgba(220,38,38,0.5)]",
        "hover:border-[#dc2626]/40"
      ]
    }
  },
  "bushidoAlert": {
    "id": "bushidoAlert",
    "name": "Bushido Alert",
    "nameZh": "武士道警告",
    "description": "Alert box with samurai honor code aesthetic and neon accents",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "border-l-4",
        "border-t-2 border-t-[#dc2626]/20",
        "bg-[#080818]/90",
        "font-sans",
        "tracking-[0.15em]",
        "before:content-[''] before:absolute before:top-0 before:left-0 before:right-0 before:h-px before:bg-gradient-to-r before:from-transparent before:via-[#dc2626]/30 before:to-transparent",
        "transition-all duration-300 ease-in-out",
        "p-4 md:p-6"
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
      "honor": {
        "id": "honor",
        "label": "Honor",
        "labelZh": "荣誉",
        "classes": [
          "border-l-[#38bdf8]",
          "shadow-[0_0_12px_rgba(56,189,248,0.3)]",
          "text-[#38bdf8]"
        ]
      },
      "warning": {
        "id": "warning",
        "label": "Warning",
        "labelZh": "警告",
        "classes": [
          "border-l-[#dc2626]",
          "shadow-[0_0_12px_rgba(220,38,38,0.3)]",
          "text-[#dc2626]"
        ]
      },
      "defeat": {
        "id": "defeat",
        "label": "Defeat",
        "labelZh": "败北",
        "classes": [
          "border-l-[#a020f0]",
          "shadow-[0_0_12px_rgba(160,32,240,0.3)]",
          "text-[#a020f0]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Alert",
        "type": "text"
      },
      {
        "id": "message",
        "label": "Message",
        "labelZh": "消息",
        "required": true,
        "default": "Alert message",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_20px_rgba(220,38,38,0.5)]"
      ]
    }
  },
  "bladeProgress": {
    "id": "bladeProgress",
    "name": "Blade Progress",
    "nameZh": "刀刃进度条",
    "description": "Progress bar styled like a katana blade being drawn from its sheath",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "w-full",
        "h-2",
        "bg-[#080818]",
        "border border-[#dc2626]/20",
        "overflow-hidden",
        "shadow-[inset_0_1px_3px_rgba(0,0,0,0.5)]",
        "transition-all duration-300 ease-in-out"
      ]
    },
    "parameters": [
      {
        "id": "value",
        "label": "Value",
        "labelZh": "进度值",
        "type": "select",
        "options": [
          {
            "value": "25",
            "label": "25%",
            "labelZh": "25%",
            "classes": "after:content-[''] after:absolute after:inset-y-0 after:left-0 after:w-1/4"
          },
          {
            "value": "50",
            "label": "50%",
            "labelZh": "50%",
            "classes": "after:content-[''] after:absolute after:inset-y-0 after:left-0 after:w-1/2"
          },
          {
            "value": "75",
            "label": "75%",
            "labelZh": "75%",
            "classes": "after:content-[''] after:absolute after:inset-y-0 after:left-0 after:w-3/4"
          },
          {
            "value": "100",
            "label": "100%",
            "labelZh": "100%",
            "classes": "after:content-[''] after:absolute after:inset-y-0 after:left-0 after:w-full"
          }
        ],
        "default": "50"
      }
    ],
    "variants": {
      "steel": {
        "id": "steel",
        "label": "Steel",
        "labelZh": "钢铁",
        "classes": [
          "after:bg-[linear-gradient(105deg,#e2e8f0_0%,#cbd5e1_20%,#f1f5f9_40%,#94a3b8_60%,#e2e8f0_80%,#cbd5e1_100%)]",
          "shadow-[0_0_8px_rgba(226,232,240,0.3)]"
        ]
      },
      "flame": {
        "id": "flame",
        "label": "Flame",
        "labelZh": "烈焰",
        "classes": [
          "after:bg-[linear-gradient(105deg,#dc2626_0%,#f97316_30%,#dc2626_50%,#ef4444_70%,#f97316_100%)]",
          "shadow-[0_0_8px_rgba(220,38,38,0.4)]"
        ]
      },
      "lightning": {
        "id": "lightning",
        "label": "Lightning",
        "labelZh": "雷电",
        "classes": [
          "after:bg-[linear-gradient(105deg,#a020f0_0%,#38bdf8_30%,#a020f0_50%,#818cf8_70%,#38bdf8_100%)]",
          "shadow-[0_0_8px_rgba(160,32,240,0.4)]"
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
    "states": {
      "hover": [
        "hover:shadow-[0_0_15px_rgba(220,38,38,0.5)]"
      ]
    }
  }
}
```

## 示例提示词

### 霓虹武士着陆页

刀锋斜切与双色霓虹光效融合的武士主题页面

```
Use Neon Samurai style to create a dark, high-contrast landing page:
1. Background: dark navy with smoke wisps and scan line overlay
2. Hero: torii gate frame with dual-color neon title glow
3. Diagonal katana slash decorations between sections
4. Cards: armor-plate angular clip-path with neon edge glow
5. Inputs: brush-stroke underline style with glow focus
6. Purple stroke with blue glow halo (dual-color effect)
```

### SaaS 着陆页

生成 霓虹武士风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Neon Samurai style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 霓虹武士风风格的作品集页面

```
Create a portfolio showcase page using Neon Samurai style with project grid, about section, contact form, and consistent visual language.
```

