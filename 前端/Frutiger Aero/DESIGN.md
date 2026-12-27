# Frutiger Aero (Frutiger Aero)

**Slug**: `frutiger-aero`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: aero glass, translucent, sky blue, glossy, Vista, Y2K, nature, bubbles, retro, vintage

---

## 简介

Windows Vista/7时代的玻璃质感美学，天空蓝渐变、半透明毛玻璃面板与自然元素融合，营造清新通透的数字自然感。

## 设计理念

Frutiger Aero draws inspiration from the Windows Vista/7 Aero glass aesthetic -- sky-blue gradients, frosted glass panels, water droplets, and a feeling of floating in clean air.

Core principles:
- Translucency: Semi-transparent white panels over bright sky gradients
- Nature meets technology: Organic shapes, bubbles, and leaves blended with digital UI
- Light and airy: Generous whitespace, soft shadows, rounded corners everywhere
- Glossy reflections: Subtle gradient highlights that simulate light on glass surfaces

## 配色方案

- **主色 (Primary)**: `#87CEEB`
- **次色 (Secondary)**: `#5FB3CC`
- **强调色 (Accent)**:
  - Accent 1: `#ffffff`
  - Accent 2: `#e0f2fe`
  - Accent 3: `#34d399`
  - Accent 4: `#7dd3fc`

## ✅ 应该做的 (Do's)

- Use sky blue gradient backgrounds (from-sky-300 to-sky-500)
- Apply backdrop-blur and translucent white panels (bg-white/30 to bg-white/50)
- Use large rounded corners (rounded-2xl to rounded-3xl)
- Add glossy top-half highlight div (absolute, bg-gradient-to-b from-white/60 to-white/10, h-1/2) on buttons and cards
- Include nature-inspired decorative elements (bubbles, leaves, water) as absolute positioned blur divs
- Use clean sans-serif typography
- Aurora orbs on cards: two absolute blur-3xl divs (green + sky-blue) that group-hover:scale-150
- Buttons use active:scale-95 for bouncy jelly press physics
- Luminous glow on button hover: hover:shadow-[0_8px_20px_rgba(2,132,199,0.6)]
- focus:ring-2 focus:ring-sky-300 focus:ring-offset-2 focus:ring-offset-sky-500 for all focusable elements

## ❌ 不应该做的 (Don'ts)

- Don't use dark or black backgrounds
- Don't use sharp corners or angular shapes
- Don't use neon or harsh colors
- Don't use monospace fonts
- Don't use flat/matte surfaces without any glass effect
- Don't use active:scale-[0.98] — use active:scale-95 for the jelly bounce physics
- Don't use focus:ring without focus:ring-offset-sky-500 (focus ring invisible on sky blue background)

## AI 开发规则

```
你是 Frutiger Aero 设计风格专家。所有生成的代码都必须遵循以下规则：

## 绝对禁止

- Don't use dark or black backgrounds
- Don't use sharp corners or angular shapes
- Don't use neon or harsh colors
- Don't use monospace fonts
- Don't use flat/matte surfaces without any glass effect
- Don't use active:scale-[0.98] — use active:scale-95 for the jelly bounce physics
- Don't use focus:ring without focus:ring-offset-sky-500 (focus ring invisible on sky blue background)

## 必须遵守

- Use sky blue gradient backgrounds (from-sky-300 to-sky-500)
- Apply backdrop-blur and translucent white panels (bg-white/30 to bg-white/50)
- Use large rounded corners (rounded-2xl to rounded-3xl)
- Add glossy top-half highlight div (absolute, bg-gradient-to-b from-white/60 to-white/10, h-1/2) on buttons and cards
- Include nature-inspired decorative elements (bubbles, leaves, water) as absolute positioned blur divs
- Use clean sans-serif typography
- Aurora orbs on cards: two absolute blur-3xl divs (green + sky-blue) that group-hover:scale-150
- Buttons use active:scale-95 for bouncy jelly press physics
- Luminous glow on button hover: hover:shadow-[0_8px_20px_rgba(2,132,199,0.6)]
- focus:ring-2 focus:ring-sky-300 focus:ring-offset-2 focus:ring-offset-sky-500 for all focusable elements

## 动效与交互规则

- Aero 光泽层：每个按钮和主要卡片都必须包含一个绝对定位在 top-0 left-0 right-0 h-1/2 的 div，使用 bg-gradient-to-b from-white/60 to-white/10 rounded-t-full（卡片则用 rounded-t-3xl）。group-hover 时提亮为 from-white/80 to-white/20。这模拟了经典 Web 2.0 风格的上半部玻璃反光。
- 极光光斑：卡片使用两个绝对定位的 blur-3xl 圆形 div —— 一个是 bg-green-400/20（右上角，-top-16 -right-16 w-40 h-40），一个是 bg-sky-400/20（左下角）。group-hover 时两者都放大为 group-hover:scale-150 并增强色彩（green-300/30、sky-300/30）。使用 transition-all duration-500。这些光斑营造出极光般的辉光氛围。
- 明亮光晕：主按钮 hover 时呈现 hover:shadow-[0_8px_20px_rgba(2,132,199,0.6),0_0_30px_rgba(125,211,252,0.3),...]。双重阴影（方向性阴影 + 环境光）营造出明亮的水色光晕。
- 果冻弹跳：active:scale-95（不是 0.98 或 0.97）。5% 的压缩正是 Aero 特有的"果冻"挤压感。配合 active:translate-y-0 与阴影收拢，会产生回弹效果。使用 active:shadow-[0_2px_5px_...]（小阴影表示按下状态）。
- 卡片浮起：hover:-translate-y-2 hover:scale-[1.02] —— 比其他风格更夸张，因为玻璃面板给人的感觉更轻盈。阴影随之扩展为 hover:shadow-[0_16px_48px_...]。
- 天空背景上的焦点环：focus:ring-2 focus:ring-sky-300 focus:ring-offset-2 focus:ring-offset-sky-500。若缺少 ring-offset-sky-500，焦点环会融入天蓝色背景而变得不可见。
- 缓动时长：按钮使用 duration-200 ease-out；卡片使用 duration-300 ease-out；极光光斑使用 duration-500（它们像云朵一样缓慢舒展）。

## 配色方案

天空渐变：from-sky-300、via-sky-400、to-sky-500
玻璃面板：bg-white/30、bg-white/40、bg-white/50、bg-white/70
文字：text-white（深色区域）、text-sky-900（玻璃面上）、text-sky-700/80（次要文字）
强调色：emerald-300/green-400（自然极光）、sky-200/sky-300（水色极光）

## 独有元素（仅 Aero 风格）

1. 光泽上半部：每个按钮和卡片上叠加的绝对定位 h-1/2 白色渐变层
2. 极光光斑：两个 blur-3xl 绝对定位 div（绿色 + 天蓝色），在 group-hover 时扩张
3. 明亮光晕：结合方向性阴影与环境天蓝色光晕的多重阴影
4. 果冻弹跳：active:scale-95（5% 压缩，比其他风格更明显）
5. 圆形胶囊按钮（rounded-full，绝不使用方形）

## 自检清单

生成代码后请核实：
1. 是否存在天蓝色渐变背景
2. 所有面板是否都有 backdrop-blur 和半透明白色背景
3. 按钮（h-1/2 绝对定位）和卡片上是否存在光泽上半部 div
4. 卡片上是否存在极光光斑（绿色 + 天蓝色 blur-3xl，group-hover:scale-150）
5. 是否使用 active:scale-95（而非 scale-[0.98] 或 scale-[0.97]）
6. 所有可聚焦元素是否都有 focus:ring-offset-sky-500
7. 所有元素是否都是大圆角（rounded-2xl 及以上）
```

## 全局 CSS

```css
/* Frutiger Aero Global Styles */

:root {
  --aero-sky-light: #87CEEB;
  --aero-sky-dark: #5FB3CC;
  --aero-glass-bg: rgba(255, 255, 255, 0.3);
  --aero-glass-border: rgba(255, 255, 255, 0.4);
}

@keyframes aero-float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
}

@keyframes aero-bubble {
  0% { transform: translateY(100%) scale(0.5); opacity: 0; }
  50% { opacity: 0.6; }
  100% { transform: translateY(-100vh) scale(1); opacity: 0; }
}

@keyframes aero-shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

.aero-glass {
  background: var(--aero-glass-bg);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid var(--aero-glass-border);
}
.frutiger-aero-card {
  position: relative;
  overflow: hidden;
}

.frutiger-aero-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(135, 206, 235, 0.05), transparent);
  pointer-events: none;
}

.frutiger-aero-card:hover::before {
  opacity: 1;
}

.frutiger-aero-gradient {
  background: linear-gradient(135deg, #87CEEB, #ffffff);
}

.frutiger-aero-gradient-text {
  background: linear-gradient(135deg, #87CEEB, #ffffff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.frutiger-aero-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.frutiger-aero-animate-in {
  animation: frutiger-aero-fade-in 0.5s ease-out both;
}
```

## 组件示例

### Button

Aero glossy capsule button: top-half white overlay simulates glass reflection, luminous sky-blue glow on hover, active:scale-95 jelly bounce press, focus ring offset matches sky background

```jsx
{/* Primary Aero Glossy Button */}
<button className="
  group relative
  px-8 py-3
  bg-gradient-to-b from-sky-400 to-sky-600
  border border-sky-300/50
  rounded-full
  text-white font-bold text-sm
  shadow-[0_4px_10px_rgba(2,132,199,0.4),inset_0_-3px_5px_rgba(0,0,0,0.2),inset_0_1px_1px_rgba(255,255,255,0.3)]
  hover:shadow-[0_8px_20px_rgba(2,132,199,0.6),0_0_30px_rgba(125,211,252,0.3),inset_0_-3px_5px_rgba(0,0,0,0.2)]
  hover:-translate-y-0.5
  focus:outline-none focus:ring-2 focus:ring-sky-300 focus:ring-offset-2 focus:ring-offset-sky-500
  active:scale-95 active:translate-y-0
  active:shadow-[0_2px_5px_rgba(2,132,199,0.3),inset_0_2px_4px_rgba(0,0,0,0.3)]
  transition-all duration-200 ease-out
  overflow-hidden
">
  {/* Glossy top-half highlight — brightens on group-hover */}
  <div className="
    absolute top-0 left-0 right-0 h-1/2
    bg-gradient-to-b from-white/60 to-white/10
    rounded-t-full
    group-hover:from-white/80 group-hover:to-white/20
    transition-colors duration-200
    pointer-events-none
  " />
  <span className="relative z-10 drop-shadow-sm">Glossy Button</span>
</button>

{/* Secondary Aero Glass Button */}
<button className="
  group relative
  px-8 py-3
  bg-gradient-to-b from-white/80 to-white/50
  backdrop-blur-md border border-white/60
  rounded-full
  text-sky-700 font-bold text-sm
  shadow-[0_4px_10px_rgba(255,255,255,0.4),inset_0_1px_1px_rgba(255,255,255,0.8)]
  hover:shadow-[0_8px_20px_rgba(255,255,255,0.5)] hover:-translate-y-0.5
  focus:outline-none focus:ring-2 focus:ring-white focus:ring-offset-2 focus:ring-offset-sky-500
  active:scale-95 active:translate-y-0
  transition-all duration-200 ease-out
  overflow-hidden
">
  <div className="
    absolute top-0 left-0 right-0 h-1/2
    bg-gradient-to-b from-white/70 to-white/20
    rounded-t-full
    group-hover:from-white/90 group-hover:to-white/30
    transition-colors duration-200
    pointer-events-none
  " />
  <span className="relative z-10">Glass Button</span>
</button>
```

### Card

Frosted glass card with aurora orbs: two absolute blur-3xl colored orbs scale-150 on group-hover, card lifts and scales, glossy top-half highlight

```jsx
<div className="
  group relative
  p-8
  bg-gradient-to-br from-white/70 to-white/30
  backdrop-blur-xl
  border border-white/60
  rounded-3xl
  shadow-[0_8px_32px_rgba(14,165,233,0.15),inset_0_0_0_1px_rgba(255,255,255,0.8)]
  hover:shadow-[0_16px_48px_rgba(14,165,233,0.3),0_0_60px_rgba(125,211,252,0.15),inset_0_0_0_1px_rgba(255,255,255,0.9)]
  hover:-translate-y-2 hover:scale-[1.02]
  transition-all duration-300 ease-out
  overflow-hidden
  cursor-pointer
">
  {/* Aurora orb — green, top-right, expands on group-hover */}
  <div className="
    absolute -top-16 -right-16 w-40 h-40
    bg-green-400/20 blur-3xl rounded-full
    group-hover:scale-150 group-hover:bg-green-300/30
    transition-all duration-500
    pointer-events-none
  " />
  {/* Aurora orb — sky-blue, bottom-left, expands on group-hover */}
  <div className="
    absolute -bottom-16 -left-16 w-40 h-40
    bg-sky-400/20 blur-3xl rounded-full
    group-hover:scale-150 group-hover:bg-sky-300/30
    transition-all duration-500
    pointer-events-none
  " />

  {/* Glossy top-edge highlight */}
  <div className="
    absolute top-0 left-0 right-0 h-1/3
    bg-gradient-to-b from-white/50 to-transparent
    rounded-t-3xl
    pointer-events-none
  " />

  <div className="relative z-10">
    <h3 className="text-xl font-semibold text-sky-900 mb-2">
      Aero Card
    </h3>
    <p className="text-sky-700/80 leading-relaxed">
      Frosted glass panel with aurora atmosphere and glossy reflection.
    </p>
  </div>
</div>
```

### Input

Glass input field with translucent background and soft focus state

```jsx
<input
  type="text"
  placeholder="Type here..."
  className="
    w-full px-4 py-3
    bg-white/30 backdrop-blur-md
    border border-white/40
    rounded-2xl
    text-sky-900 placeholder:text-sky-400/50
    hover:border-white/60 hover:bg-white/40
    focus:outline-none focus:border-white/80 focus:bg-white/50
    focus:ring-2 focus:ring-sky-300 focus:ring-offset-2 focus:ring-offset-sky-500
    transition-all duration-200
  "
/>
```

### Navigation

Translucent glass navigation bar with backdrop blur

```jsx
<nav className="
  fixed top-0 left-0 right-0 z-50
  px-6 py-4
  bg-white/30 backdrop-blur-xl
  border-b border-white/30
">
  <div className="max-w-6xl mx-auto flex items-center justify-between">
    <a href="/" className="text-sky-800 font-bold text-xl">
      Logo
    </a>
    <div className="flex gap-6">
      <a href="#" className="text-sky-700/80 hover:text-sky-900 transition-colors duration-200">
        Home
      </a>
      <a href="#" className="text-sky-700/80 hover:text-sky-900 transition-colors duration-200">
        About
      </a>
    </div>
  </div>
</nav>
```

### Hero

Sky-blue gradient hero section with floating glass card and aurora orbs

```jsx
<section className="
  relative min-h-screen
  flex items-center justify-center
  bg-gradient-to-b from-sky-300 via-sky-400 to-sky-500
  overflow-hidden px-6
">
  {/* Background aurora orbs */}
  <div className="absolute top-20 right-20 w-80 h-80 bg-green-400/20 blur-3xl rounded-full pointer-events-none" />
  <div className="absolute bottom-20 left-20 w-80 h-80 bg-white/20 blur-3xl rounded-full pointer-events-none" />

  <div className="
    relative z-10
    max-w-2xl mx-auto text-center
    p-8 md:p-12
    bg-white/30 backdrop-blur-xl
    border border-white/40
    rounded-3xl
    shadow-[0_8px_32px_rgba(14,165,233,0.2),inset_0_0_0_1px_rgba(255,255,255,0.7)]
    overflow-hidden
  ">
    {/* Glossy top-half */}
    <div className="absolute top-0 left-0 right-0 h-1/2 bg-gradient-to-b from-white/40 to-transparent rounded-t-3xl pointer-events-none" />
    <div className="relative z-10">
      <h1 className="text-4xl md:text-6xl font-bold text-white drop-shadow-lg mb-6">
        Frutiger Aero
      </h1>
      <p className="text-lg text-white/80 mb-8 leading-relaxed">
        Sky-blue glass aesthetic inspired by Windows Vista/7
      </p>
      <button className="
        group relative
        px-8 py-4
        bg-gradient-to-b from-sky-400 to-sky-600
        border border-sky-300/50
        rounded-full
        text-white font-semibold
        shadow-[0_4px_10px_rgba(2,132,199,0.4),inset_0_1px_1px_rgba(255,255,255,0.3)]
        hover:shadow-[0_8px_20px_rgba(2,132,199,0.6),0_0_30px_rgba(125,211,252,0.3)]
        hover:-translate-y-0.5
        focus:outline-none focus:ring-2 focus:ring-sky-300 focus:ring-offset-2 focus:ring-offset-sky-500
        active:scale-95 active:translate-y-0
        transition-all duration-200 ease-out
        overflow-hidden
      ">
        <div className="absolute top-0 left-0 right-0 h-1/2 bg-gradient-to-b from-white/60 to-white/10 rounded-t-full group-hover:from-white/80 transition-colors duration-200 pointer-events-none" />
        <span className="relative z-10">Explore</span>
      </button>
    </div>
  </div>
</section>
```

### Footer

Glass footer with translucent background

```jsx
<footer className="
  py-8 px-6
  bg-white/20 backdrop-blur-md
  border-t border-white/20
">
  <div className="max-w-6xl mx-auto text-center">
    <p className="text-sky-700/60 text-sm">
      Frutiger Aero Style
    </p>
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-white/40",
    "radius": "rounded-3xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-md",
    "md": "shadow-lg",
    "lg": "shadow-2xl",
    "none": "shadow-none",
    "hover": "hover:shadow-xl",
    "focus": "focus:shadow-lg",
    "colored": {
      "glow": "shadow-[0_0_30px_rgba(135,206,235,0.3)]",
      "inner": "shadow-[inset_0_1px_1px_rgba(255,255,255,0.4)]",
      "sky": "shadow-[0_0_20px_rgba(95,179,204,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-out",
    "active": "active:scale-[0.98]",
    "hoverScale": "hover:scale-[1.01]",
    "hoverOpacity": "hover:bg-white/50"
  },
  "typography": {
    "heading": "font-sans font-bold text-white drop-shadow-lg",
    "body": "font-sans text-white/80",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-16 md:py-24",
    "container": "px-6 md:px-8",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-4",
      "md": "gap-6",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-gradient-to-b from-sky-300 via-sky-400 to-sky-500",
      "secondary": "bg-white/30 backdrop-blur-xl",
      "accent": [
        "bg-sky-200/30",
        "bg-emerald-200/30",
        "bg-blue-200/30"
      ]
    },
    "text": {
      "primary": "text-white",
      "secondary": "text-sky-900",
      "muted": "text-white/60"
    },
    "button": {
      "primary": "bg-gradient-to-b from-white/90 to-white/60 text-sky-700",
      "secondary": "bg-sky-500/20 text-white border border-white/30",
      "danger": "bg-red-400/80 text-white"
    }
  },
  "forbidden": {
    "classes": [
      "bg-black",
      "bg-gray-900",
      "bg-gray-950",
      "bg-slate-900",
      "rounded-none",
      "rounded-sm",
      "font-mono",
      "border-black",
      "border-gray-900",
      "backdrop-blur-sm"
    ],
    "patterns": [
      "^bg-(black|gray-9|slate-9)",
      "^rounded-(none|sm)$",
      "^font-mono$",
      "^border-(black|gray-9)"
    ],
    "reasons": {
      "bg-black": "Frutiger Aero uses light sky-blue backgrounds, not dark themes",
      "bg-gray-900": "Frutiger Aero uses light sky-blue backgrounds, not dark themes",
      "bg-gray-950": "Frutiger Aero uses light sky-blue backgrounds, not dark themes",
      "bg-slate-900": "Frutiger Aero uses light sky-blue backgrounds, not dark themes",
      "rounded-none": "Frutiger Aero requires large rounded corners (rounded-2xl or rounded-3xl)",
      "rounded-sm": "Frutiger Aero requires large rounded corners (rounded-2xl or rounded-3xl)",
      "font-mono": "Frutiger Aero uses clean sans-serif typography only",
      "border-black": "Frutiger Aero uses subtle white borders (border-white/30 to border-white/50)",
      "border-gray-900": "Frutiger Aero uses subtle white borders (border-white/30 to border-white/50)",
      "backdrop-blur-sm": "Frutiger Aero requires strong blur (backdrop-blur-xl or higher)"
    }
  },
  "required": {
    "button": [
      "bg-gradient-to-b",
      "backdrop-blur-xl",
      "rounded-2xl",
      "shadow-md",
      "hover:shadow-lg",
      "transition-all",
      "duration-200"
    ],
    "card": [
      "bg-white/30",
      "backdrop-blur-xl",
      "border",
      "border-white/40",
      "rounded-2xl",
      "shadow-lg"
    ],
    "input": [
      "bg-white/50",
      "backdrop-blur-md",
      "border",
      "border-white/40",
      "rounded-xl",
      "text-sky-900",
      "placeholder:text-sky-600/50",
      "focus:outline-none",
      "focus:border-sky-300",
      "focus:bg-white/70",
      "transition-all"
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
    "description": "Glossy Aero button with gradient and blur",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-medium",
        "rounded-2xl",
        "backdrop-blur-xl",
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
          "bg-gradient-to-b from-white/90 to-white/60 text-sky-700 shadow-md"
        ]
      },
      "sky": {
        "id": "sky",
        "label": "Sky",
        "labelZh": "天空",
        "classes": [
          "bg-gradient-to-b from-sky-400 to-sky-500 text-white shadow-md"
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
        "hover:shadow-lg hover:brightness-105"
      ],
      "active": [
        "active:scale-[0.98]"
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
    "description": "Frosted glass card with sky gradient backdrop",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white/30",
        "backdrop-blur-xl",
        "border border-white/40",
        "rounded-2xl",
        "shadow-lg",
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
        "classes": []
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Aero Card",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Glossy and fresh",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-xl"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Frosted glass input with soft focus",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white/50",
        "backdrop-blur-md",
        "border border-white/40",
        "text-sky-900",
        "placeholder:text-sky-600/50",
        "focus:outline-none",
        "rounded-xl",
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
            "classes": "px-3 py-2 text-sm"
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
            "classes": "px-5 py-3 text-lg"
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
        "default": "Search...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-sky-300 focus:bg-white/70"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### Weather Dashboard

Aero glass weather panels on sky background

```
Create a weather dashboard in Frutiger Aero style:
1. Background: Full sky-blue gradient (from-sky-300 to-sky-500)
2. Main card: Current temperature with glass panel, large numbers
3. Hourly forecast: Horizontal scroll with small glass cards
4. Weekly forecast: List with glass rows
5. Decorative floating bubbles in the background
```

### Music Player

Vista-style translucent music controls

```
Create a music player in Frutiger Aero style:
1. Background: Sky gradient with floating bubbles
2. Album card: Glass panel with cover art
3. Controls: Translucent play/pause buttons with glass effect
4. Progress bar: Glass track with glossy slider
5. Playlist: Side panel with glass rows
```

### Product Showcase

Floating glass product cards on blue sky

```
Create a product showcase in Frutiger Aero style:
1. Background: Sky gradient with cloud-like decorations
2. Hero: Large title with glass overlay
3. Product grid: 3-column glass cards with hover float effect
4. Each card: Product image, name, price on translucent panel
5. CTA buttons: Glossy white glass with rounded-full
```

