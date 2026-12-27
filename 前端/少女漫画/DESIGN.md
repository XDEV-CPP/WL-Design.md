# 少女漫画风 (Shoujo Manga)

**Slug**: `shoujo-manga`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 少女漫画, 樱花, 网点, 花框, 缎带, 闪光, 蕾丝, 爱心, 浪漫

---

## 简介

少女漫画特有的浪漫美学，网点纹理背景、花朵框线装饰、缎带横幅标题、多角星闪光效果、蕾丝边框和爱心元素，以粉色主色调呈现梦幻柔美的视觉体验。

## 设计理念

Shoujo Manga 风格源于日本少女漫画的经典视觉语言，以浪漫、梦幻、柔美为核心。

核心理念：
- 网点纹理：screentone dot pattern 作为面板和区域背景的标志性装饰
- 花朵框线：五瓣花作为面板边角装饰，营造画框感
- 缎带横幅：ribbon banner 作为章节标题和分割线
- 多角闪光：4/6/8-point sparkle star 星光效果，用金色呈现梦幻感
- 蕾丝边框：scalloped lace border 作为卡片顶部/底部装饰
- 漫画分格：asymmetric manga panel grid 模拟漫画页面排版
- 樱花飘落：cherry blossom petal 作为散点装饰元素

## 配色方案

- **主色 (Primary)**: `#ffb7c5`
- **次色 (Secondary)**: `#fff5f7`
- **强调色 (Accent)**:
  - Accent 1: `#c4b5fd`
  - Accent 2: `#fde68a`
  - Accent 3: `#fecdd3`
  - Accent 4: `#f8a9d7`

## ✅ 应该做的 (Do's)

- 使用粉色系作为主色调（樱花粉 #ffb7c5）
- 添加网点纹理背景 screentone（radial-gradient 实现圆点图案）
- 使用花朵图标 Flower2 作为面板边角装饰
- 使用缎带横幅（ribbon banner with clip-path tails）作为章节标题
- 添加多角星闪光效果（金色 #fde68a 圆点带 glow shadow）
- 使用蕾丝 scallop 边框（radial-gradient 实现波浪边缘）
- 使用圆角设计（rounded-full 按钮, rounded-2xl 卡片, rounded-3xl 面板）
- 保持浅色背景（珍珠白 #fff5f7, 白色 #ffffff）
- 使用漫画分格的不对称网格排版（grid-cols-12 span 混合）
- 交互采用柔和膨胀和粉色大光晕，模拟少女漫画心跳感（Dokidoki Bounce）
- 网点纹理在 hover 时可微幅提亮或轻微位移，增强翻页感
- active 状态使用柔软回弹和低冲击反馈，保持梦幻基调

## ❌ 不应该做的 (Don'ts)

- 禁止使用深色或暗色调背景
- 禁止使用野蛮主义风格的粗边框
- 禁止使用等宽字体 font-mono
- 禁止使用强烈的硬阴影或 RGB 分离阴影
- 禁止使用纯黑背景或深灰背景
- 禁止使用短促生硬的 100ms 动画和机械下沉反馈
- 禁止用高对比硬光代替柔焦粉彩阴影

## AI 开发规则

```
You are a Shoujo Manga design style frontend development expert. All generated code must strictly follow these constraints:

## 绝对禁止

- 禁止使用深色或暗色调背景
- 禁止使用野蛮主义风格的粗边框
- 禁止使用等宽字体 font-mono
- 禁止使用强烈的硬阴影或 RGB 分离阴影
- 禁止使用纯黑背景或深灰背景
- 禁止使用短促生硬的 100ms 动画和机械下沉反馈
- 禁止用高对比硬光代替柔焦粉彩阴影

## 必须遵守

- 使用粉色系作为主色调（樱花粉 #ffb7c5）
- 添加网点纹理背景 screentone（radial-gradient 实现圆点图案）
- 使用花朵图标 Flower2 作为面板边角装饰
- 使用缎带横幅（ribbon banner with clip-path tails）作为章节标题
- 添加多角星闪光效果（金色 #fde68a 圆点带 glow shadow）
- 使用蕾丝 scallop 边框（radial-gradient 实现波浪边缘）
- 使用圆角设计（rounded-full 按钮, rounded-2xl 卡片, rounded-3xl 面板）
- 保持浅色背景（珍珠白 #fff5f7, 白色 #ffffff）
- 使用漫画分格的不对称网格排版（grid-cols-12 span 混合）
- 交互采用柔和膨胀和粉色大光晕，模拟少女漫画心跳感（Dokidoki Bounce）
- 网点纹理在 hover 时可微幅提亮或轻微位移，增强翻页感
- active 状态使用柔软回弹和低冲击反馈，保持梦幻基调

## Color Palette

Primary:
- Sakura Pink: #ffb7c5 (main accent, buttons, borders)
- Pearl White: #fff5f7 (card backgrounds)
- Lavender Purple: #c4b5fd (secondary accent)
- Gold Sparkle: #fde68a (sparkle effects, decorative)
- Rose: #fecdd3 (tertiary, subtle accents)

## Unique Elements

- Screentone dot pattern: radial-gradient(circle, #ffb7c5 0.6px, transparent 0.6px) with 10px spacing at ~6% opacity
- Flower frame corners: Lucide Flower2 icons positioned at absolute corners of panels
- Ribbon banner titles: clip-path polygon tails with soft pink background for section headers
- Sparkle stars: gold #fde68a dots with glow shadow (shadow-[0_0_8px_#fde68a])
- Lace scallop borders: radial-gradient wave pattern at top/bottom of form cards
- Manga panel grid: asymmetric grid-cols-12 layout with col-span mixing for panel arrangement
- Cherry blossom petals: rotated rounded-[50%_0_50%_50%] divs as floating decorations

## Animation & Interaction Rules
- Dokidoki Bounce: hover 采用柔和 scale-105 和缓慢膨胀，表现心跳般节奏。
- Soft Focus Glow: 使用大范围低透明粉色阴影，避免硬边高对比发光。
- Screentone Shimmer: 网点纹理在 hover 时提升不透明度或轻微位移，增强漫画翻页感。
- Soft Squish: active 仅做温和 scale-95，不使用机械式强下沉。
```

## 全局 CSS

```css
/* Shoujo Manga Global Styles */

:root {
  --shoujo-pink: #ffb7c5;
  --shoujo-pearl: #fff5f7;
  --shoujo-lavender: #c4b5fd;
  --shoujo-gold: #fde68a;
  --shoujo-rose: #fecdd3;
}

/* Screentone dot pattern overlay */
.shoujo-screentone::before {
  content: "";
  position: absolute;
  inset: 0;
  background-image: radial-gradient(circle, var(--shoujo-pink) 0.6px, transparent 0.6px);
  background-size: 10px 10px;
  opacity: 0.06;
  pointer-events: none;
}

/* Floating petals animation */
.shoujo-petals::before,
.shoujo-petals::after {
  content: "";
  position: absolute;
  width: 12px;
  height: 12px;
  background: var(--shoujo-pink);
  border-radius: 50% 0 50% 50%;
  opacity: 0.3;
  animation: shoujoFloat 6s ease-in-out infinite;
}
.shoujo-petals::after {
  width: 8px;
  height: 8px;
  animation-delay: -3s;
  animation-duration: 8s;
}
@keyframes shoujoFloat {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(180deg); }
}

/* Sparkle star glow */
.shoujo-sparkle {
  position: relative;
}
.shoujo-sparkle::after {
  content: "";
  position: absolute;
  top: -4px;
  right: -4px;
  width: 8px;
  height: 8px;
  background: var(--shoujo-gold);
  border-radius: 50%;
  box-shadow: 0 0 8px var(--shoujo-gold);
  animation: shoujoSparkle 2s ease-in-out infinite;
}
@keyframes shoujoSparkle {
  0%, 100% { opacity: 0.4; transform: scale(0.8); }
  50% { opacity: 1; transform: scale(1.2); }
}

/* Ribbon banner with clip-path tails */
.shoujo-ribbon {
  position: relative;
  display: inline-block;
  padding: 4px 40px;
  background: rgba(255, 183, 197, 0.15);
  border-radius: 2px;
}
.shoujo-ribbon::before,
.shoujo-ribbon::after {
  content: "";
  position: absolute;
  top: 0;
  bottom: 0;
  width: 12px;
}
.shoujo-ribbon::before {
  left: -12px;
  background: rgba(255, 183, 197, 0.1);
  clip-path: polygon(100% 0, 100% 100%, 0 50%);
}
.shoujo-ribbon::after {
  right: -12px;
  background: rgba(255, 183, 197, 0.1);
  clip-path: polygon(0 0, 0 100%, 100% 50%);
}

/* Lace scallop border */
.shoujo-lace {
  position: relative;
}
.shoujo-lace::before {
  content: "";
  position: absolute;
  top: -4px;
  left: 16px;
  right: 16px;
  height: 8px;
  background-image: radial-gradient(circle at 50% 100%, white 6px, transparent 6px),
    radial-gradient(circle at 50% 100%, var(--shoujo-pink) 7px, transparent 7px);
  background-size: 16px 8px;
  opacity: 0.3;
}

/* Soft glow */
.shoujo-glow {
  box-shadow: 0 0 20px rgba(255, 183, 197, 0.3);
}
```

## 组件示例

### 按钮

少女漫画风格药丸按钮，带粉色光晕阴影

```jsx
<button className="
  px-10 py-3.5
  bg-[#ffb7c5] text-white
  font-sans font-bold tracking-wide
  rounded-full
  shadow-[0_8px_20px_rgba(255,183,197,0.4)]
  hover:bg-[#ff9eb3]
  hover:shadow-[0_15px_30px_rgba(255,183,197,0.6)]
  hover:-translate-y-1
  hover:scale-105
  active:scale-95
  active:shadow-[0_4px_10px_rgba(255,183,197,0.4)]
  transition-all duration-300 ease-out
">
  Sakura Bloom
</button>
```

### 卡片

漫画面板卡片，带网点纹理和花朵边角装饰

```jsx
<div className="
  group relative overflow-hidden
  p-10
  bg-[#fff5f7]
  border-[3px] border-[#ffb7c5]/30
  rounded-3xl
  shadow-[0_10px_30px_rgba(255,183,197,0.15)]
  hover:border-[#ffb7c5]/60
  hover:shadow-[0_20px_50px_rgba(255,183,197,0.3)]
  hover:-translate-y-2
  transition-all duration-500 ease-out
">
  <div className="absolute inset-0 pointer-events-none group-hover:opacity-10 transition-opacity duration-500"
    style={{
      backgroundImage: "radial-gradient(circle, #ffb7c5 1.5px, transparent 1px)",
      backgroundSize: "12px 12px",
      opacity: 0.05,
    }}
  />
  <div className="relative z-10">
    <div className="w-12 h-12 mx-auto mb-4 rounded-full bg-gradient-to-br from-[#ffb7c5] to-[#f5a5b8] shadow-inner group-hover:scale-110 group-hover:rotate-12 transition-transform duration-500 ease-out" />
    <h3 className="text-2xl font-sans font-bold text-[#ff9eb3] mb-3 group-hover:text-[#ff7a98] transition-colors duration-300 text-center">
      Spring Memory
    </h3>
    <p className="text-[#718096] font-medium leading-relaxed group-hover:text-[#4a5568] transition-colors duration-300 text-center">
      A gentle breeze carries cherry blossoms and soft daydreams across the page.
    </p>
  </div>
</div>
```

### 输入框

少女漫画风格药丸输入框，带粉色焦点光晕

```jsx
<input
  type="text"
  placeholder="Your name..."
  className="
    w-full px-5 py-3
    bg-[#fff5f7]
    border border-[#ffb7c5]/25
    rounded-full
    text-[#4a5568] placeholder-[#ffb7c5]/40
    font-sans
    focus:border-[#ffb7c5]
    focus:shadow-[0_0_12px_#ffb7c540]
    focus:outline-none
    transition-all
  "
/>
```

### Hero 区块

漫画风格 Hero，带花朵边角、网点背景和缎带横幅

```jsx
<section className="relative pt-16 pb-20 px-6">
  <div className="max-w-4xl mx-auto relative">
    <!-- Flower corner decorations (Lucide Flower2 icons) -->
    <div className="absolute -top-4 -left-4">
      <Flower2 className="w-8 h-8 text-[#ffb7c5]/40" />
    </div>
    <div className="absolute -top-4 -right-4">
      <Flower2 className="w-8 h-8 text-[#c4b5fd]/40" />
    </div>

    <!-- Panel with screentone -->
    <div className="relative border-2 border-[#ffb7c5]/20 rounded-3xl overflow-hidden bg-white/80 p-12 text-center">
      <!-- Screentone overlay -->
      <div className="absolute inset-0 pointer-events-none"
        style={{
          backgroundImage: "radial-gradient(circle, #ffb7c5 0.6px, transparent 0.6px)",
          backgroundSize: "10px 10px",
          opacity: 0.08,
        }}
      />
      <div className="relative z-10">
        <h1 className="text-6xl md:text-8xl font-sans font-bold text-[#ffb7c5] mb-2">Shoujo</h1>
        <h2 className="text-4xl md:text-6xl font-sans font-bold text-[#c4b5fd] mb-6">Manga</h2>
        <p className="text-[#4a5568]/40 font-sans text-sm tracking-[0.3em] uppercase mb-10">
          Romantic Dream Aesthetic
        </p>
      </div>
    </div>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#ffb7c5]/20",
    "radius": "rounded-2xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_2px_10px_#ffb7c520]",
    "md": "shadow-[0_4px_15px_#ffb7c530]",
    "lg": "shadow-[0_4px_20px_#ffb7c540]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_8px_30px_#ffb7c540]",
    "focus": "focus:shadow-[0_0_12px_#ffb7c540]",
    "colored": {
      "pink": "shadow-[0_4px_15px_#ffb7c560]",
      "lavender": "shadow-[0_4px_15px_#c4b5fd60]",
      "gold": "shadow-[0_4px_15px_#fde68a60]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-105"
  },
  "typography": {
    "heading": "font-sans font-bold",
    "body": "font-sans leading-relaxed",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-8xl",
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
      "primary": "bg-[#fff5f7]",
      "secondary": "bg-white",
      "accent": [
        "bg-[#ffb7c5]",
        "bg-[#c4b5fd]",
        "bg-[#fde68a]",
        "bg-[#fecdd3]"
      ]
    },
    "text": {
      "primary": "text-[#4a5568]",
      "secondary": "text-[#ffb7c5]",
      "muted": "text-[#4a5568]/40"
    },
    "button": {
      "primary": "bg-[#ffb7c5] text-white shadow-[0_4px_15px_#ffb7c560]",
      "secondary": "bg-[#c4b5fd] text-white shadow-[0_4px_15px_#c4b5fd60]",
      "danger": "bg-[#fde68a] text-[#4a5568] shadow-[0_4px_15px_#fde68a60]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "rounded-sm",
      "border-4",
      "border-8",
      "font-mono",
      "bg-black",
      "bg-[#0a0a0a]",
      "bg-gray-900",
      "bg-slate-900",
      "shadow-[3px_3px",
      "shadow-[4px_4px",
      "border-l-2 border-[",
      "uppercase tracking-widest"
    ],
    "patterns": [
      "^rounded-(?:none|sm)$",
      "^border-(?:4|8)$",
      "^font-mono$",
      "^bg-(?:black|gray-900|slate-900|\\[#0a0a0a\\])$",
      "^shadow-\\[\\d+px_\\d+px_0px",
      "^text-\\[#(?:00ffff|ff00ff)\\]$"
    ],
    "reasons": {
      "rounded-none": "Shoujo Manga uses soft rounded shapes (rounded-full, rounded-2xl, rounded-3xl)",
      "border-4": "Shoujo Manga uses subtle borders (border or border-2), not heavy ones",
      "font-mono": "Shoujo Manga uses rounded sans-serif fonts exclusively",
      "bg-black": "Shoujo Manga uses light pastel backgrounds only (pearl white, sakura pink)",
      "shadow-[3px_3px": "Shoujo Manga uses soft diffused shadows with color tinting, not hard offset ones",
      "uppercase tracking-widest": "Used sparingly for ribbon banners only, never for main content"
    }
  },
  "required": {
    "button": [
      "rounded-full",
      "font-sans",
      "font-medium",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "rounded-2xl",
      "bg-[#fff5f7]",
      "border-2",
      "border-[#ffb7c5]/20",
      "shadow-[0_4px_20px_#ffb7c520]"
    ],
    "input": [
      "rounded-full",
      "border",
      "border-[#ffb7c5]/25",
      "bg-[#fff5f7]",
      "font-sans",
      "focus:outline-none",
      "focus:border-[#ffb7c5]",
      "focus:shadow-[0_0_12px_#ffb7c540]"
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
    "description": "Soft pill-shaped button with pink tones, colored glow shadow, and scale hover",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-medium",
        "rounded-full",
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
            "classes": "px-4 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2 md:px-7 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-7 py-3 md:px-10 md:py-4 text-base md:text-lg"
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
        "label": "Sakura",
        "labelZh": "樱花",
        "classes": [
          "bg-[#ffb7c5] text-white",
          "shadow-[0_4px_15px_#ffb7c560]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Lavender",
        "labelZh": "薰衣草",
        "classes": [
          "bg-[#c4b5fd] text-white",
          "shadow-[0_4px_15px_#c4b5fd60]"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "bg-[#fde68a] text-[#4a5568]",
          "shadow-[0_4px_15px_#fde68a60]"
        ]
      },
      "rose": {
        "id": "rose",
        "label": "Rose",
        "labelZh": "玫瑰",
        "classes": [
          "bg-[#fecdd3] text-[#4a5568]",
          "shadow-[0_2px_10px_#fecdd320]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#ffb7c5]",
          "border-2 border-[#ffb7c5]/40"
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
        "hover:scale-105",
        "hover:shadow-[0_6px_20px_#ffb7c580]"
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
    "description": "Soft manga panel card with screentone background, flower corner icons, and pink-tinted shadow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fff5f7]",
        "rounded-2xl",
        "border-2 border-[#ffb7c5]/20",
        "shadow-[0_4px_20px_#ffb7c520]",
        "transition-all duration-300 ease-in-out",
        "relative overflow-hidden"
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
        "id": "screentone",
        "label": "Screentone BG",
        "labelZh": "网点背景",
        "type": "boolean",
        "default": false,
        "trueClasses": ""
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "lavender": {
        "id": "lavender",
        "label": "Lavender",
        "labelZh": "薰衣草",
        "classes": [
          "border-[#c4b5fd]/25",
          "shadow-[0_4px_20px_#c4b5fd20]"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "border-[#fde68a]/35",
          "shadow-[0_4px_20px_#fde68a30]"
        ]
      },
      "panel": {
        "id": "panel",
        "label": "Manga Panel",
        "labelZh": "漫画面板",
        "classes": [
          "bg-white/80",
          "border-2 border-[#ffb7c5]/15",
          "rounded-3xl"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Sakura Card",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "A gentle breeze carries cherry blossoms...",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_8px_30px_#ffb7c540]",
        "hover:border-[#ffb7c5]/35"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Soft pill-shaped input with pink focus glow on pearl background",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-full",
        "border border-[#ffb7c5]/25",
        "bg-[#fff5f7]",
        "text-[#4a5568]",
        "placeholder:text-[#ffb7c5]/40",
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
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2 md:px-5 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3 md:px-6 md:py-4 text-base md:text-lg"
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
      "lavender": {
        "id": "lavender",
        "label": "Lavender",
        "labelZh": "薰衣草",
        "classes": [
          "border-[#c4b5fd]/25",
          "placeholder:text-[#c4b5fd]/40"
        ]
      },
      "white": {
        "id": "white",
        "label": "White",
        "labelZh": "白色",
        "classes": [
          "bg-white",
          "border-[#ffb7c5]/30"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Your name...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#ffb7c5]",
        "focus:shadow-[0_0_12px_#ffb7c540]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "sakuraBadge": {
    "id": "sakuraBadge",
    "name": "Sakura Badge",
    "nameZh": "樱花徽章",
    "description": "Circular badge with soft pink gradient and petal-like border",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "[clip-path:polygon(50%_0%,65%_35%,100%_40%,75%_65%,80%_100%,50%_80%,20%_100%,25%_65%,0%_40%,35%_35%)]",
        "font-sans font-medium",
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
            "classes": "w-8 h-8 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-10 h-10 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-14 h-14 text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "bg-gradient-to-br from-[#ffb7c5] to-[#fecdd3]",
          "text-white",
          "shadow-[0_2px_10px_#ffb7c540]"
        ]
      },
      "lavender": {
        "id": "lavender",
        "label": "Lavender",
        "labelZh": "薰衣草",
        "classes": [
          "bg-gradient-to-br from-[#c4b5fd] to-[#ddd6fe]",
          "text-white",
          "shadow-[0_2px_10px_#c4b5fd40]"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "bg-gradient-to-br from-[#fde68a] to-[#fef3c7]",
          "text-[#4a5568]",
          "shadow-[0_2px_10px_#fde68a40]"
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
        "hover:scale-110",
        "hover:shadow-[0_4px_15px_#ffb7c560]"
      ]
    }
  },
  "sparklePanel": {
    "id": "sparklePanel",
    "name": "Sparkle Panel",
    "nameZh": "闪光面板",
    "description": "Panel with sparkle/glitter border decoration",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fff5f7]",
        "rounded-2xl",
        "border-2 border-[#ffb7c5]/25",
        "shadow-[0_0_20px_#ffb7c515,0_0_40px_#c4b5fd10]",
        "bg-[radial-gradient(circle_2px_at_20%_30%,rgba(255,182,193,0.4)_0%,transparent_100%),radial-gradient(circle_1.5px_at_70%_20%,rgba(255,182,193,0.3)_0%,transparent_100%),radial-gradient(circle_2px_at_50%_70%,rgba(255,182,193,0.35)_0%,transparent_100%)]",
        "transition-all duration-300 ease-in-out",
        "relative"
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
        "classes": []
      },
      "romantic": {
        "id": "romantic",
        "label": "Romantic",
        "labelZh": "浪漫",
        "classes": [
          "border-[#fecdd3]/40",
          "shadow-[0_0_20px_#fecdd320,0_0_40px_#ffb7c510]"
        ]
      },
      "dreamy": {
        "id": "dreamy",
        "label": "Dreamy",
        "labelZh": "梦幻",
        "classes": [
          "border-[#c4b5fd]/30",
          "shadow-[0_0_20px_#c4b5fd20,0_0_40px_#fde68a10]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Sparkle",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Shimmering content...",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_25px_#ffb7c530,0_0_50px_#c4b5fd20]",
        "hover:border-[#ffb7c5]/40"
      ]
    }
  },
  "ribbonBanner": {
    "id": "ribbonBanner",
    "name": "Ribbon Banner",
    "nameZh": "丝带横幅",
    "description": "Decorative ribbon-shaped banner",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "font-sans font-semibold",
        "px-6 py-2",
        "[clip-path:polygon(8px_0%,calc(100%-8px)_0%,100%_50%,calc(100%-8px)_100%,8px_100%,0%_50%)]",
        "relative",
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
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "bg-[#ffb7c5] text-white",
          "shadow-[0_3px_10px_#ffb7c540]",
          "shadow-[0_3px_0_rgba(0,0,0,0.1)]"
        ]
      },
      "lavender": {
        "id": "lavender",
        "label": "Lavender",
        "labelZh": "薰衣草",
        "classes": [
          "bg-[#c4b5fd] text-white",
          "shadow-[0_3px_10px_#c4b5fd40]",
          "shadow-[0_3px_0_rgba(0,0,0,0.1)]"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "bg-[#fde68a] text-[#4a5568]",
          "shadow-[0_3px_10px_#fde68a40]",
          "shadow-[0_3px_0_rgba(0,0,0,0.1)]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "New!",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:scale-105",
        "hover:shadow-[0_5px_15px_#ffb7c560]"
      ]
    }
  },
  "heartProgress": {
    "id": "heartProgress",
    "name": "Heart Progress",
    "nameZh": "心形进度条",
    "description": "Progress bar with heart-shaped fill aesthetic",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "w-full",
        "h-4",
        "rounded-full",
        "bg-[#fff5f7]",
        "border border-[#ffb7c5]/20",
        "overflow-hidden",
        "relative",
        "bg-[repeating-linear-gradient(90deg,transparent_0px,transparent_8px,rgba(255,182,193,0.2)_8px,rgba(255,182,193,0.2)_10px)]",
        "transition-all duration-300 ease-in-out"
      ]
    },
    "parameters": [
      {
        "id": "value",
        "label": "Value",
        "labelZh": "值",
        "type": "select",
        "options": [
          {
            "value": "25",
            "label": "25%",
            "labelZh": "25%",
            "classes": "[&>div]:w-1/4"
          },
          {
            "value": "50",
            "label": "50%",
            "labelZh": "50%",
            "classes": "[&>div]:w-1/2"
          },
          {
            "value": "75",
            "label": "75%",
            "labelZh": "75%",
            "classes": "[&>div]:w-3/4"
          },
          {
            "value": "100",
            "label": "100%",
            "labelZh": "100%",
            "classes": "[&>div]:w-full"
          }
        ],
        "default": "50"
      }
    ],
    "variants": {
      "love": {
        "id": "love",
        "label": "Love",
        "labelZh": "爱情",
        "classes": [
          "[&>div]:bg-gradient-to-r [&>div]:from-[#ffb7c5] [&>div]:to-[#fecdd3]",
          "shadow-[0_2px_8px_#ffb7c520]"
        ]
      },
      "friendship": {
        "id": "friendship",
        "label": "Friendship",
        "labelZh": "友情",
        "classes": [
          "[&>div]:bg-gradient-to-r [&>div]:from-[#c4b5fd] [&>div]:to-[#ddd6fe]",
          "shadow-[0_2px_8px_#c4b5fd20]"
        ]
      },
      "magic": {
        "id": "magic",
        "label": "Magic",
        "labelZh": "魔法",
        "classes": [
          "[&>div]:bg-gradient-to-r [&>div]:from-[#fde68a] [&>div]:to-[#ffb7c5]",
          "shadow-[0_2px_8px_#fde68a20]"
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
  "flowFrame": {
    "id": "flowFrame",
    "name": "Flow Frame",
    "nameZh": "花卉边框",
    "description": "Decorative frame with flowing floral border",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white/60",
        "rounded-3xl",
        "border-2 border-double border-[#ffb7c5]/25",
        "shadow-[0_4px_20px_#ffb7c515,inset_0_0_0_4px_rgba(255,182,193,0.15)]",
        "bg-[repeating-linear-gradient(45deg,transparent,transparent_8px,rgba(255,183,197,0.06)_8px,rgba(255,183,197,0.06)_10px)]",
        "transition-all duration-300 ease-in-out",
        "relative"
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
        "classes": []
      },
      "sakura": {
        "id": "sakura",
        "label": "Sakura",
        "labelZh": "樱花",
        "classes": [
          "border-[#ffb7c5]/40",
          "shadow-[0_4px_20px_#ffb7c525]"
        ]
      },
      "rose": {
        "id": "rose",
        "label": "Rose",
        "labelZh": "玫瑰",
        "classes": [
          "border-[#fecdd3]/50",
          "shadow-[0_4px_20px_#fecdd325]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Framed with flowers...",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#ffb7c5]/50",
        "hover:shadow-[0_6px_25px_#ffb7c530]"
      ]
    }
  }
}
```

## 示例提示词

### 少女漫画角色页

带网点纹理、花朵框线和缎带标题的浪漫风格页面

```
Use Shoujo Manga style to create a character profile page:
1. Background: soft pink-to-white gradient with screentone dot pattern overlay
2. Hero: manga panel frame with flower (Flower2) icons at corners and screentone bg
3. Section titles: ribbon banners with clip-path pointed tails
4. Cards: manga panel grid with asymmetric layout (grid-cols-12), screentone backgrounds
5. Form: love letter diary with lace scallop border at top and bottom
6. Decorations: scattered cherry blossom petals and gold sparkle star dots throughout
7. Buttons: pill-shaped (rounded-full) with pink glow shadows
```

### SaaS 着陆页

生成 少女漫画风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Shoujo Manga style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 少女漫画风风格的作品集页面

```
Create a portfolio showcase page using Shoujo Manga style with project grid, about section, contact form, and consistent visual language.
```

