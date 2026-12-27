# 赛博和风 (Cyber Wafuu)

**Slug**: `cyber-wafuu`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 赛博和风, 数字和风, 青海波, 金继ぎ, 障子, 鸟居, 麻叶纹, 电路, expressive, bold

---

## 简介

青海波纹样与电路走线融合、鸟居门导航框架、麻叶纹网格、金继ぎ金色修复线、障子屏风格栅面板、传统纹样被科技'侵入'的日式赛博美学。

## 设计理念

Cyber Wafuu reimagines traditional Japanese visual culture through digital disruption, creating a sophisticated fusion where heritage patterns are "hacked" by technology.

Core principles:
- Seigaiha digital waves: the classic wave pattern overlaid with circuit board traces
- Torii gate navigation: sacred gate structure reborn as navigation frames
- Asanoha grid: hemp leaf geometric grid as layout scaffolding
- Kintsugi gold repair: golden crack lines as decorative borders and accents
- Shoji screen panels: traditional sliding door grids as card frame systems
- Cherry blossom + neon: organic sakura forms outlined in electric light
- Pattern collision: traditional repeating patterns visibly intersecting with digital traces

## 配色方案

- **主色 (Primary)**: `#1e3a5f`
- **次色 (Secondary)**: `#080814`
- **强调色 (Accent)**:
  - Accent 1: `#c41e3a`
  - Accent 2: `#c9a227`
  - Accent 3: `#38bdf8`
  - Accent 4: `#7c3e00`

## ✅ 应该做的 (Do's)

- Use dark indigo backgrounds (bg-[#080814])
- Add seigaiha wave pattern backgrounds with CSS repeating-radial-gradient
- Use shoji screen grid as card frame structure
- Apply kintsugi gold crack line borders and accents
- Use torii gate shape for navigation framing
- Add circuit trace connecting lines between elements
- Layer traditional patterns with digital overlay effects
- Use restrained interaction motion: subtle hover lift (1-2px) with circuit-glow amplification
- Trigger directional circuit sweeps or shoji-line brightening on hover/focus for ritual feedback

## ❌ 不应该做的 (Don'ts)

- No soft pastel colors
- No organic irregular rounded shapes
- No Western serif fonts
- No rounded-full borders
- No light backgrounds (bg-white, bg-gray-50)
- No bouncy spring motion or large scale transforms
- No slow dreamy transitions beyond 320ms on interactive controls

## AI 开发规则

```
你是一位专精于 Cyber Wafuu（赛博和风）风格的前端开发专家。所有生成的代码都必须严格遵守以下规范：

## 绝对禁止

- No soft pastel colors
- No organic irregular rounded shapes
- No Western serif fonts
- No rounded-full borders
- No light backgrounds (bg-white, bg-gray-50)
- No bouncy spring motion or large scale transforms
- No slow dreamy transitions beyond 320ms on interactive controls

## 必须遵守

- Use dark indigo backgrounds (bg-[#080814])
- Add seigaiha wave pattern backgrounds with CSS repeating-radial-gradient
- Use shoji screen grid as card frame structure
- Apply kintsugi gold crack line borders and accents
- Use torii gate shape for navigation framing
- Add circuit trace connecting lines between elements
- Layer traditional patterns with digital overlay effects
- Use restrained interaction motion: subtle hover lift (1-2px) with circuit-glow amplification
- Trigger directional circuit sweeps or shoji-line brightening on hover/focus for ritual feedback

## 必须遵循

- 深靛蓝背景：bg-[#080814] 或 bg-[#1e3a5f]
- 用青海波纹样作为背景纹理（repeating-radial-gradient）
- 卡片使用障子屏格栅结构
- 用金继ぎ金色裂纹线作为边框点缀
- 用鸟居造型作为导航外框
- 元素之间用电路走线连接
- 电光蓝强调色：#38bdf8，配发光效果
- 朱红 #c41e3a 与金色 #c9a227 用于传统点缀

## 动效与交互规则

- 动效要有仪式感、克制而精准，不能跳脱：过渡时长保持在 200-320ms，配 ease-out
- Hover 时使用轻微上浮（1-2px）、电路发光扩散和障子线条提亮
- Active 状态应轻柔压缩（下压 1px 或缩放到 0.98-0.99），同时收紧发光
- 优先使用由 hover 或 focus 触发的方向性扫光（电路走线 / 波纹微光），触发后即停止
- 避免在核心控件上使用无限装饰性循环、弹性回弹或过大的变换，以免打破这份沉静自持

## 配色方案

主色：
- 靛蓝：#1e3a5f
- 深色背景：#080814
- 朱红：#c41e3a
- 金箔：#c9a227
- 电光蓝：#38bdf8

## 独特元素

- 青海波纹样（CSS repeating-radial-gradient）
- 金继ぎ金色裂纹线点缀（渐变边框装饰）
- 障子屏格栅卡片边框（CSS 网格叠加）
- 鸟居导航外框
- 麻叶纹背景图案
```

## 全局 CSS

```css
/* Cyber Wafuu Global Styles */

:root {
  --cw-indigo: #1e3a5f;
  --cw-dark: #080814;
  --cw-vermillion: #c41e3a;
  --cw-gold: #c9a227;
  --cw-blue: #38bdf8;
}

/* Seigaiha wave pattern (digital version) */
.cw-seigaiha {
  background-image:
    radial-gradient(circle at 50% 100%, transparent 60%, rgba(56, 189, 248, 0.04) 60%, rgba(56, 189, 248, 0.04) 62%, transparent 62%),
    radial-gradient(circle at 0% 100%, transparent 60%, rgba(56, 189, 248, 0.04) 60%, rgba(56, 189, 248, 0.04) 62%, transparent 62%);
  background-size: 60px 30px;
}

/* Kintsugi gold crack line */
.cw-kintsugi {
  position: relative;
}
.cw-kintsugi::after {
  content: "";
  position: absolute;
  top: 4px;
  left: 8px;
  right: 8px;
  height: 1px;
  background: linear-gradient(90deg,
    transparent 0%,
    var(--cw-gold) 15%,
    transparent 30%,
    var(--cw-gold) 50%,
    transparent 65%,
    var(--cw-gold) 80%,
    transparent 100%
  );
  opacity: 0.3;
  box-shadow: 0 0 6px rgba(201, 162, 39, 0.3);
}

/* Shoji screen grid */
.cw-shoji-grid {
  position: relative;
}
.cw-shoji-grid::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    linear-gradient(to right, rgba(30, 58, 95, 0.12) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(30, 58, 95, 0.12) 1px, transparent 1px);
  background-size: 33.33% 50%;
  pointer-events: none;
}

/* Circuit trace decoration */
.cw-circuit::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg,
    transparent 0%,
    var(--cw-blue) 15%,
    transparent 35%,
    var(--cw-blue) 55%,
    transparent 75%,
    var(--cw-blue) 90%,
    transparent 100%
  );
  opacity: 0.2;
}

/* Asanoha hemp leaf pattern overlay */
.cw-asanoha {
  background-image:
    linear-gradient(30deg, rgba(30, 58, 95, 0.06) 12%, transparent 12.5%, transparent 87%, rgba(30, 58, 95, 0.06) 87.5%),
    linear-gradient(150deg, rgba(30, 58, 95, 0.06) 12%, transparent 12.5%, transparent 87%, rgba(30, 58, 95, 0.06) 87.5%),
    linear-gradient(30deg, rgba(30, 58, 95, 0.06) 12%, transparent 12.5%, transparent 87%, rgba(30, 58, 95, 0.06) 87.5%),
    linear-gradient(150deg, rgba(30, 58, 95, 0.06) 12%, transparent 12.5%, transparent 87%, rgba(30, 58, 95, 0.06) 87.5%);
  background-size: 40px 70px;
  background-position: 0 0, 0 0, 20px 35px, 20px 35px;
}

/* Gold foil shimmer */
.cw-gold-foil {
  background: linear-gradient(
    135deg,
    rgba(201, 162, 39, 0.08) 0%,
    rgba(201, 162, 39, 0.03) 50%,
    rgba(201, 162, 39, 0.12) 100%
  );
}

.cyber-wafuu-filter { filter: brightness(1.05) contrast(1.02); }

.cyber-wafuu-hover-lift { transition: transform 0.3s ease; }

.cyber-wafuu-hover-lift:hover { transform: translateY(-2px); }

.cyber-wafuu-focus { outline: 2px solid var(--cyber-wafuu-primary, currentColor); outline-offset: 2px; }
```

## 组件示例

### Button

Button with seigaiha pattern background and neon glow border

```jsx
<button className="
  group relative px-6 py-3 overflow-hidden
  bg-[#1e3a5f] text-[#e2e8f0] rounded-none
  font-sans font-semibold tracking-wider
  border border-[#1e3a5f]/60
  shadow-[0_0_12px_rgba(30,58,95,0.4)]
  hover:-translate-y-[1px]
  hover:shadow-[0_0_20px_rgba(56,189,248,0.4),0_0_32px_rgba(201,162,39,0.16)]
  hover:border-[#38bdf8]/60
  active:translate-y-[1px]
  active:shadow-[0_0_12px_rgba(56,189,248,0.28)]
  transition-[transform,box-shadow,border-color] duration-250 ease-out
">
  <span className="relative z-10">Execute</span>
  <span className="pointer-events-none absolute inset-y-0 -left-1/3 w-1/3 bg-gradient-to-r from-transparent via-[#38bdf8]/20 to-transparent skew-x-[-20deg] transition-transform duration-300 group-hover:translate-x-[420%]" />
</button>
```

### Card

Shoji grid frame card with kintsugi gold accent lines

```jsx
<div className="
  group relative p-8
  bg-[#080814]
  rounded-none
  border border-[#1e3a5f]/30
  shadow-[0_0_15px_rgba(30,58,95,0.2)]
  hover:-translate-y-[2px]
  hover:shadow-[0_0_24px_rgba(56,189,248,0.35),0_0_36px_rgba(201,162,39,0.16)]
  hover:border-[#38bdf8]/45
  active:translate-y-[1px]
  transition-[transform,box-shadow,border-color] duration-280 ease-out
">
  <div className="pointer-events-none absolute inset-0 opacity-0 transition-opacity duration-200 group-hover:opacity-100 bg-[linear-gradient(135deg,rgba(56,189,248,0.08),transparent_45%,rgba(201,162,39,0.05))]" />
  <div className="absolute top-0 left-1/3 w-px h-full bg-[#1e3a5f]/15 transition-opacity duration-200 group-hover:opacity-70" />
  <div className="absolute top-0 left-2/3 w-px h-full bg-[#1e3a5f]/15 transition-opacity duration-200 group-hover:opacity-70" />
  <div className="absolute top-1/2 left-0 w-full h-px bg-[#1e3a5f]/10 transition-opacity duration-200 group-hover:opacity-70" />
  <div className="absolute top-2 left-2 right-2 h-px bg-gradient-to-r from-transparent via-[#c9a227]/30 to-transparent transition-opacity duration-200 group-hover:opacity-80" />
  <div className="relative z-10">
    <h3 className="text-2xl font-sans font-bold text-[#38bdf8] tracking-wider mb-3">
      SEIGAIHA
    </h3>
    <p className="text-[#e2e8f0]/45 font-sans">
      Traditional waves, digitally reborn
    </p>
  </div>
</div>
```

### Input

Input with wave pattern underline and circuit trace focus glow

```jsx
<input
  type="text"
  placeholder="Input..."
  className="
    w-full px-4 py-3
    bg-[#080814]
    border border-[#1e3a5f]/30
    text-[#e2e8f0] placeholder-[#e2e8f0]/20
    font-sans
    focus:border-[#38bdf8]/60
    focus:shadow-[0_0_12px_rgba(56,189,248,0.3)]
    focus:outline-none
    transition-all duration-300
  "
/>
```

### Hero

Full-screen hero with seigaiha wave background and torii gate frame

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#080814]
  relative overflow-hidden
">
  <div className="absolute inset-0 opacity-[0.03]" style={{
    backgroundImage: "radial-gradient(circle at 50% 100%, transparent 60%, rgba(56,189,248,0.4) 60%, rgba(56,189,248,0.4) 62%, transparent 62%), radial-gradient(circle at 0% 100%, transparent 60%, rgba(56,189,248,0.4) 60%, rgba(56,189,248,0.4) 62%, transparent 62%)",
    backgroundSize: "60px 30px"
  }} />
  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-sans font-bold text-[#38bdf8] uppercase tracking-widest mb-2
      [text-shadow:0_0_25px_rgba(56,189,248,0.4)]">
      CYBER WAFUU
    </h1>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#1e3a5f]/30",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_8px_rgba(56,189,248,0.2)]",
    "md": "shadow-[0_0_15px_rgba(56,189,248,0.3)]",
    "lg": "shadow-[0_0_20px_rgba(56,189,248,0.4)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_0_20px_rgba(56,189,248,0.4)]",
    "focus": "focus:shadow-[0_0_12px_rgba(56,189,248,0.3)]",
    "colored": {
      "blue": "shadow-[0_0_15px_rgba(56,189,248,0.3)]",
      "vermillion": "shadow-[0_0_15px_rgba(196,30,58,0.3)]",
      "gold": "shadow-[0_0_15px_rgba(201,162,39,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-95",
    "hoverTranslate": "hover:-translate-y-1"
  },
  "typography": {
    "heading": "font-sans font-bold tracking-wider",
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
    "container": "px-6 md:px-10 lg:px-16",
    "card": "p-5 md:p-8",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-5 md:gap-8",
      "lg": "gap-8 md:gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#080814]",
      "secondary": "bg-[#1e3a5f]",
      "accent": [
        "bg-[#c41e3a]",
        "bg-[#c9a227]",
        "bg-[#38bdf8]"
      ]
    },
    "text": {
      "primary": "text-[#e2e8f0]",
      "secondary": "text-[#38bdf8]",
      "muted": "text-[#e2e8f0]/35"
    },
    "button": {
      "primary": "bg-[#1e3a5f] text-[#e2e8f0] shadow-[0_0_12px_rgba(30,58,95,0.4)]",
      "secondary": "bg-[#080814] text-[#38bdf8] border-[#38bdf8]/40 shadow-[0_0_10px_rgba(56,189,248,0.2)]",
      "danger": "bg-[#c41e3a] text-white shadow-[0_0_12px_rgba(196,30,58,0.4)]"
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
      "font-serif",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "bg-pink-100",
      "bg-pink-50",
      "bg-rose-50"
    ],
    "patterns": [
      "^rounded-(?:full|2xl|xl|lg)$",
      "^bg-(?:white|gray-(?:50|100))$",
      "^bg-(?:pink|rose)-(?:50|100|200)$",
      "^font-serif$",
      "^shadow-(?:md|lg|xl)$"
    ],
    "reasons": {
      "rounded-full": "Cyber Wafuu uses sharp shoji-grid geometry, no rounded shapes",
      "bg-white": "Cyber Wafuu requires dark indigo backgrounds",
      "font-serif": "Cyber Wafuu uses clean geometric sans-serif fonts",
      "shadow-md": "Use seigaiha-pattern glow shadows instead of soft shadows"
    }
  },
  "required": {
    "button": [
      "font-sans",
      "font-semibold",
      "tracking-wider",
      "border",
      "border-[#1e3a5f]/60",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "bg-[#080814]",
      "border",
      "border-[#1e3a5f]/30",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "input": [
      "bg-[#080814]",
      "border",
      "border-[#1e3a5f]/30",
      "text-[#e2e8f0]",
      "font-sans",
      "focus:outline-none",
      "focus:border-[#38bdf8]/60",
      "focus:shadow-[0_0_12px_rgba(56,189,248,0.3)]"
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
    "description": "Seigaiha-patterned button with circuit trace glow and shoji-grid geometry",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-semibold",
        "tracking-wider",
        "border border-[#1e3a5f]/60",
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
          "bg-[#1e3a5f] text-[#e2e8f0]",
          "shadow-[0_0_12px_rgba(30,58,95,0.4)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#080814] text-[#38bdf8]",
          "border-[#38bdf8]/40",
          "shadow-[0_0_10px_rgba(56,189,248,0.2)]"
        ]
      },
      "vermillion": {
        "id": "vermillion",
        "label": "Vermillion",
        "labelZh": "朱红",
        "classes": [
          "bg-[#c41e3a] text-white",
          "border-[#c41e3a]/60",
          "shadow-[0_0_12px_rgba(196,30,58,0.4)]"
        ]
      },
      "kintsugi": {
        "id": "kintsugi",
        "label": "Kintsugi Gold",
        "labelZh": "金继",
        "classes": [
          "bg-[#080814] text-[#c9a227]",
          "border-[#c9a227]/40",
          "shadow-[0_0_10px_rgba(201,162,39,0.25)]"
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
        "default": "Execute",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_20px_rgba(56,189,248,0.4)]",
        "hover:border-[#38bdf8]/60"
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
    "description": "Shoji screen grid frame card with kintsugi gold crack accents and circuit overlays",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#080814]",
        "border border-[#1e3a5f]/30",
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
        "id": "shojiGrid",
        "label": "Shoji Grid Overlay",
        "labelZh": "障子格栅",
        "type": "boolean",
        "default": false,
        "trueClasses": "before:content-[''] before:absolute before:inset-0 before:bg-[linear-gradient(to_right,rgba(30,58,95,0.1)_1px,transparent_1px),linear-gradient(to_bottom,rgba(30,58,95,0.1)_1px,transparent_1px)] before:bg-[size:33.33%_50%] before:pointer-events-none"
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
          "shadow-[0_0_15px_rgba(30,58,95,0.3)]"
        ]
      },
      "vermillion": {
        "id": "vermillion",
        "label": "Vermillion",
        "labelZh": "朱红",
        "classes": [
          "border-[#c41e3a]/30",
          "shadow-[0_0_15px_rgba(196,30,58,0.2)]"
        ]
      },
      "kintsugi": {
        "id": "kintsugi",
        "label": "Kintsugi Gold",
        "labelZh": "金继",
        "classes": [
          "border-[#c9a227]/20",
          "shadow-[0_0_12px_rgba(201,162,39,0.15)]"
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
        "hover:shadow-[0_0_20px_rgba(56,189,248,0.3)]",
        "hover:border-[#38bdf8]/40"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Wave-pattern underline input with circuit trace focus glow",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "border border-[#1e3a5f]/30",
        "bg-[#080814]",
        "text-[#e2e8f0]",
        "placeholder:text-[#e2e8f0]/20",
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
      "electric": {
        "id": "electric",
        "label": "Electric",
        "labelZh": "电蓝",
        "classes": [
          "border-[#38bdf8]/30"
        ]
      },
      "vermillion": {
        "id": "vermillion",
        "label": "Vermillion",
        "labelZh": "朱红",
        "classes": [
          "border-[#c41e3a]/20"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Input...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#38bdf8]/60",
        "focus:shadow-[0_0_12px_rgba(56,189,248,0.3)]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "shojiScreen": {
    "id": "shojiScreen",
    "name": "Shoji Screen",
    "nameZh": "障子屏风",
    "description": "Panel styled like a shoji sliding door with circuit pattern overlay",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#080814]/95",
        "border border-[#1e3a5f]/30",
        "before:content-['']",
        "before:absolute",
        "before:inset-0",
        "before:bg-[linear-gradient(to_right,rgba(30,58,95,0.08)_1px,transparent_1px),linear-gradient(to_bottom,rgba(30,58,95,0.08)_1px,transparent_1px)]",
        "before:bg-[size:25%_33.33%]",
        "before:pointer-events-none",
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
          "shadow-[0_0_10px_rgba(30,58,95,0.2)]"
        ]
      },
      "illuminated": {
        "id": "illuminated",
        "label": "Illuminated",
        "labelZh": "照明",
        "classes": [
          "bg-[#0c0c1a]/90",
          "border-[#38bdf8]/20",
          "shadow-[0_0_15px_rgba(56,189,248,0.2)]"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "暗色",
        "classes": [
          "bg-[#040408]",
          "border-[#1e3a5f]/15",
          "shadow-[0_0_8px_rgba(30,58,95,0.1)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Screen content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_20px_rgba(56,189,248,0.3)]",
        "hover:border-[#38bdf8]/30"
      ]
    }
  },
  "seigaihaBanner": {
    "id": "seigaihaBanner",
    "name": "Seigaiha Banner",
    "nameZh": "青海波横幅",
    "description": "Banner with seigaiha wave pattern border accents",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#080814]",
        "border-t-2 border-b-2",
        "py-4 px-6",
        "text-center",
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
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "border-[#1e3a5f]/40",
          "text-[#e2e8f0]",
          "shadow-[0_0_10px_rgba(30,58,95,0.2)]"
        ]
      },
      "golden": {
        "id": "golden",
        "label": "Golden",
        "labelZh": "金色",
        "classes": [
          "border-[#c9a227]/40",
          "text-[#c9a227]",
          "shadow-[0_0_10px_rgba(201,162,39,0.2)]"
        ]
      },
      "cyan": {
        "id": "cyan",
        "label": "Cyan",
        "labelZh": "青色",
        "classes": [
          "border-[#38bdf8]/40",
          "text-[#38bdf8]",
          "shadow-[0_0_10px_rgba(56,189,248,0.2)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": true,
        "default": "Banner Title",
        "type": "text"
      },
      {
        "id": "subtitle",
        "label": "Subtitle",
        "labelZh": "副标题",
        "required": false,
        "default": "Subtitle text",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_18px_rgba(56,189,248,0.3)]"
      ]
    }
  },
  "origamiCard": {
    "id": "origamiCard",
    "name": "Origami Card",
    "nameZh": "折纸卡片",
    "description": "Card with folded paper aesthetic and digital circuit accents",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#080814]",
        "border border-[#1e3a5f]/25",
        "before:content-['']",
        "before:absolute",
        "before:top-0",
        "before:right-0",
        "before:w-0",
        "before:h-0",
        "before:border-t-[20px]",
        "before:border-t-[#1e3a5f]/20",
        "before:border-l-[20px]",
        "before:border-l-transparent",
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
          "shadow-[0_0_10px_rgba(30,58,95,0.15)]"
        ]
      },
      "crane": {
        "id": "crane",
        "label": "Crane",
        "labelZh": "鹤",
        "classes": [
          "border-[#c9a227]/20",
          "before:border-t-[#c9a227]/20",
          "shadow-[0_0_12px_rgba(201,162,39,0.15)]"
        ]
      },
      "lotus": {
        "id": "lotus",
        "label": "Lotus",
        "labelZh": "莲",
        "classes": [
          "border-[#c41e3a]/20",
          "before:border-t-[#c41e3a]/20",
          "shadow-[0_0_12px_rgba(196,30,58,0.15)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Origami",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Card content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_20px_rgba(56,189,248,0.25)]",
        "hover:border-[#38bdf8]/30"
      ]
    }
  },
  "toriiDivider": {
    "id": "toriiDivider",
    "name": "Torii Divider",
    "nameZh": "鸟居分割线",
    "description": "Horizontal divider styled like a torii gate silhouette",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "w-full",
        "h-px",
        "my-6",
        "before:content-['']",
        "before:absolute",
        "before:left-1/2",
        "before:-translate-x-1/2",
        "before:-top-2",
        "before:w-12",
        "before:h-1",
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
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "bg-[#1e3a5f]/30",
          "before:bg-[#1e3a5f]/50",
          "shadow-[0_0_6px_rgba(30,58,95,0.2)]"
        ]
      },
      "golden": {
        "id": "golden",
        "label": "Golden",
        "labelZh": "金色",
        "classes": [
          "bg-[#c9a227]/30",
          "before:bg-[#c9a227]/50",
          "shadow-[0_0_6px_rgba(201,162,39,0.2)]"
        ]
      },
      "neon": {
        "id": "neon",
        "label": "Neon",
        "labelZh": "霓虹",
        "classes": [
          "bg-[#38bdf8]/30",
          "before:bg-[#38bdf8]/50",
          "shadow-[0_0_8px_rgba(56,189,248,0.3)]"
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
        "hover:shadow-[0_0_12px_rgba(56,189,248,0.4)]"
      ]
    }
  },
  "furoshikiWrap": {
    "id": "furoshikiWrap",
    "name": "Furoshiki Wrap",
    "nameZh": "风吕敷容器",
    "description": "Container with wrapping cloth aesthetic and tied corner accents",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#080814]",
        "border border-[#1e3a5f]/20",
        "rounded-sm",
        "before:content-['']",
        "before:absolute",
        "before:-top-1",
        "before:-right-1",
        "before:w-3",
        "before:h-3",
        "after:content-['']",
        "after:absolute",
        "after:-bottom-1",
        "after:-left-1",
        "after:w-3",
        "after:h-3",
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
          "before:bg-[#1e3a5f]/40",
          "after:bg-[#1e3a5f]/40",
          "shadow-[0_0_10px_rgba(30,58,95,0.15)]"
        ]
      },
      "silk": {
        "id": "silk",
        "label": "Silk",
        "labelZh": "丝绸",
        "classes": [
          "border-[#c9a227]/15",
          "before:bg-[#c9a227]/40",
          "after:bg-[#c9a227]/40",
          "shadow-[0_0_10px_rgba(201,162,39,0.15)]"
        ]
      },
      "digital": {
        "id": "digital",
        "label": "Digital",
        "labelZh": "数字",
        "classes": [
          "border-[#38bdf8]/15",
          "before:bg-[#38bdf8]/40",
          "after:bg-[#38bdf8]/40",
          "shadow-[0_0_10px_rgba(56,189,248,0.2)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Wrapped content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_18px_rgba(56,189,248,0.3)]",
        "hover:border-[#38bdf8]/25"
      ]
    }
  }
}
```

## 示例提示词

### 赛博和风着陆页

青海波、金继ぎ与障子屏风的数字融合页面

```
Use Cyber Wafuu style to create a dark Japanese-tech landing page:
1. Background: dark indigo with seigaiha wave pattern overlay
2. Navigation: torii gate shaped frame with vermillion accents
3. Cards: shoji screen grid frames with kintsugi gold crack accents
4. Circuit trace lines connecting card elements
5. Cherry blossom with neon outlines as decorative accents
6. Asanoha hemp leaf grid as section background
```

### SaaS 着陆页

生成 赛博和风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Cyber Wafuu style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 赛博和风风格的作品集页面

```
Create a portfolio showcase page using Cyber Wafuu style with project grid, about section, contact form, and consistent visual language.
```

