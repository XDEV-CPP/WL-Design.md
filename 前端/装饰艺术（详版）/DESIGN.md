# 装饰艺术风格 (Art Deco)

**Slug**: `art-deco`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 装饰艺术, 奢华, 金色, 几何, 1920年代, 优雅, 高端, retro, vintage, nostalgic

---

## 简介

1920-30年代的奢华设计风格，几何对称图案、金色装饰、优雅线条和高端质感，传达精致与繁荣。

## 设计理念

Art Deco（装饰艺术）是1920-30年代流行的设计风格，融合了现代主义的几何形式与传统工艺的奢华感。

核心理念：
- 几何对称：放射状线条、重复几何图案
- 奢华感：金色、黑色、深蓝的高端配色
- 精致工艺：细腻的线条和装饰细节
- 现代与传统：机械时代美学与古典优雅的结合

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#d4af37`
- **次色 (Secondary)**: `#1a1a2e`
- **强调色 (Accent)**:
  - Accent 1: `#c9a227`
  - Accent 2: `#2d2d44`
  - Accent 3: `#f5f5dc`
  - Accent 4: `#4bc542`

## ✅ 应该做的 (Do's)

- 使用金色和深色的高对比配色
- 添加几何对称图案和放射状线条
- 使用优雅的衬线字体
- 添加金色边框和装饰线
- 保持对称和平衡的布局
- 使用细腻的线条装饰

## ❌ 不应该做的 (Don'ts)

- 禁止使用过于鲜艳的配色
- 禁止使用不对称的混乱布局
- 禁止使用过于现代的无衬线字体
- 禁止省略装饰性元素

## AI 开发规则

```
你是一个 Art Deco 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用过于鲜艳的配色
- 禁止使用不对称的混乱布局
- 禁止使用过于现代的无衬线字体
- 禁止省略装饰性元素

## 必须遵守

- 使用金色和深色的高对比配色
- 添加几何对称图案和放射状线条
- 使用优雅的衬线字体
- 添加金色边框和装饰线
- 保持对称和平衡的布局
- 使用细腻的线条装饰

## 配色

主色调：
- 金色: #d4af37, text-yellow-500, border-yellow-500
- 深蓝: #1a1a2e, bg-slate-900
- 海军蓝: #2d2d44, bg-slate-800
- 奶油色: #f5f5dc

## 装饰元素

- 角落装饰边框
- 放射状线条
- 渐变分隔线
- 几何图案

## Animation & Interaction Rules

- Elegant & Slow: 动画必须显得高贵从容。使用较长持续时间，如 `duration-500` 或 `duration-700`，绝不能有急促弹跳感。
- Golden Shimmer: 悬停时，通过背景渐变位置移动（如 `bg-[length:200%_auto] hover:bg-right`）模拟黄金材质反光与流泽。
- Symmetrical Expansion: 交互时，尽量保持对称性。例如悬停卡片时，四角装饰线框可以产生向外轻微扩张（通过 `group-hover:translate` 实现）。
- Subtle Lift: 采用极轻微上浮和金色光晕放大效果。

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
/* Art Deco 全局样式 */

:root {
  --deco-gold: #d4af37;
  --deco-dark: #1a1a2e;
  --deco-navy: #2d2d44;
  --deco-cream: #f5f5dc;
}

/* 金色渐变 */
.deco-gold {
  background: linear-gradient(135deg, #d4af37 0%, #f5d67a 50%, #d4af37 100%);
}

/* 放射状线条 */
.deco-sunburst {
  background-image: repeating-conic-gradient(
    from 0deg,
    transparent 0deg 15deg,
    rgba(212, 175, 55, 0.1) 15deg 30deg
  );
}

/* 几何边框 */
.deco-border {
  border: 1px solid var(--deco-gold);
  position: relative;
}

.deco-border::before,
.deco-border::after {
  content: "";
  position: absolute;
  width: 20px;
  height: 20px;
  border: 2px solid var(--deco-gold);
}

.deco-border::before {
  top: -5px;
  left: -5px;
  border-right: none;
  border-bottom: none;
}

.deco-border::after {
  bottom: -5px;
  right: -5px;
  border-left: none;
  border-top: none;
}

/* 装饰分隔线 */
.deco-divider {
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--deco-gold), transparent);
}
@keyframes art-deco-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes art-deco-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.art-deco-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(212, 175, 55, 0.08);
}

.art-deco-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.art-deco-animate-in {
  animation: art-deco-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

装饰艺术风格按钮

```jsx
<button className="
  px-10 py-4
  bg-gradient-to-r from-yellow-700 via-yellow-400 to-yellow-700
  bg-[length:200%_auto]
  text-slate-900 font-serif font-bold uppercase tracking-[0.3em]
  border border-yellow-300
  shadow-[0_0_20px_rgba(212,175,55,0.2)]
  hover:shadow-[0_0_30px_rgba(212,175,55,0.6)]
  hover:bg-right
  hover:-translate-y-0.5
  active:translate-y-0
  active:shadow-[0_0_10px_rgba(212,175,55,0.4)]
  transition-all duration-700 ease-out
">
  Discover
</button>
```

### 卡片

装饰艺术风格卡片

```jsx
<div className="
  group relative p-10
  bg-gradient-to-b from-slate-900 to-slate-800
  border border-yellow-600/30
  hover:border-yellow-500/80
  transition-colors duration-700
  overflow-hidden
">
  {/* Corner decorations */}
  <div className="absolute top-0 left-0 w-8 h-8 border-t-2 border-l-2 border-yellow-600/50 group-hover:border-yellow-400 group-hover:-translate-x-1 group-hover:-translate-y-1 transition-all duration-500" />
  <div className="absolute top-0 right-0 w-8 h-8 border-t-2 border-r-2 border-yellow-600/50 group-hover:border-yellow-400 group-hover:translate-x-1 group-hover:-translate-y-1 transition-all duration-500" />
  <div className="absolute bottom-0 left-0 w-8 h-8 border-b-2 border-l-2 border-yellow-600/50 group-hover:border-yellow-400 group-hover:-translate-x-1 group-hover:translate-y-1 transition-all duration-500" />
  <div className="absolute bottom-0 right-0 w-8 h-8 border-b-2 border-r-2 border-yellow-600/50 group-hover:border-yellow-400 group-hover:translate-x-1 group-hover:translate-y-1 transition-all duration-500" />

  <div className="relative z-10 flex flex-col items-center">
    <h3 className="text-3xl font-serif text-transparent bg-clip-text bg-gradient-to-r from-yellow-600 via-yellow-300 to-yellow-600 bg-[length:200%_auto] group-hover:bg-right transition-all duration-1000 mb-6 tracking-[0.2em] text-center">
      ELEGANCE
    </h3>
    <div className="w-12 h-[1px] bg-yellow-500/50 group-hover:w-24 transition-all duration-700 mb-6" />
    <p className="text-slate-400 text-center font-serif group-hover:text-slate-300 transition-colors duration-500">
      Timeless sophistication and golden era luxury.
    </p>
  </div>
</div>
```

### 输入框

装饰艺术风格输入框

```jsx
<input
  type="text"
  placeholder="Enter your name..."
  className="
    w-full px-6 py-4
    bg-slate-900
    border border-yellow-600/50
    text-yellow-100 placeholder-yellow-600/50
    font-serif tracking-wider
    focus:border-yellow-500
    focus:shadow-[0_0_15px_rgba(212,175,55,0.2)]
    focus:outline-none
    transition-all
  "
/>
```

### Hero 区块

装饰艺术风格 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-gradient-to-b from-slate-900 via-slate-800 to-slate-900
  relative overflow-hidden
">
  {/* Radial lines decoration */}
  <div className="absolute inset-0 opacity-10">
    <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[800px] h-[800px]">
      {[...Array(12)].map((_, i) => (
        <div
          key={i}
          className="absolute top-1/2 left-1/2 w-full h-0.5 bg-gradient-to-r from-transparent via-yellow-500 to-transparent origin-left"
          style={{ transform: `rotate(${i * 30}deg)` }}
        />
      ))}
    </div>
  </div>

  <div className="relative z-10 text-center px-6">
    <div className="w-24 h-0.5 bg-gradient-to-r from-transparent via-yellow-500 to-transparent mx-auto mb-8" />
    <h1 className="text-5xl md:text-7xl font-serif text-yellow-500 mb-6 tracking-[0.2em]">
      ART DECO
    </h1>
    <p className="text-xl text-gray-400 mb-8 tracking-wider">
      The Golden Age of Design
    </p>
    <div className="w-24 h-0.5 bg-gradient-to-r from-transparent via-yellow-500 to-transparent mx-auto mb-8" />
    <button className="
      px-12 py-4
      bg-transparent
      border-2 border-yellow-500
      text-yellow-500 font-serif uppercase tracking-[0.3em]
      hover:bg-yellow-500 hover:text-slate-900
      transition-all duration-300
    ">
      Enter
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#d4af37]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_2px_4px_rgba(212,175,55,0.15)]",
    "md": "shadow-[0_4px_12px_rgba(212,175,55,0.2)]",
    "lg": "shadow-[0_8px_24px_rgba(212,175,55,0.25)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_6px_20px_rgba(212,175,55,0.3)]",
    "focus": "focus:shadow-[0_4px_16px_rgba(212,175,55,0.25)]",
    "colored": {
      "gold": "shadow-[0_4px_16px_rgba(212,175,55,0.3)]",
      "navy": "shadow-[0_4px_16px_rgba(26,26,46,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-400 ease-in-out",
    "active": "active:opacity-80",
    "hoverOpacity": "hover:opacity-90"
  },
  "typography": {
    "heading": "font-serif font-bold tracking-widest uppercase",
    "body": "font-serif",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl lg:text-7xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-16 md:py-28 lg:py-36",
    "container": "px-6 md:px-12 lg:px-20",
    "card": "p-6 md:p-10",
    "gap": {
      "sm": "gap-3 md:gap-5",
      "md": "gap-5 md:gap-8",
      "lg": "gap-8 md:gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#1a1a2e]",
      "secondary": "bg-[#0f0f1a]",
      "accent": [
        "bg-[#d4af37]",
        "bg-[#c9a832]",
        "bg-[#2c2c54]",
        "bg-[#8b6914]"
      ]
    },
    "text": {
      "primary": "text-[#d4af37]",
      "secondary": "text-[#f0e6d0]",
      "muted": "text-[#8a7a5a]"
    },
    "button": {
      "primary": "bg-[#d4af37] text-[#1a1a2e]",
      "secondary": "bg-transparent text-[#d4af37] border-2 border-[#d4af37]",
      "danger": "bg-[#8b0000] text-[#f0e6d0]"
    }
  },
  "forbidden": {
    "classes": [
      "font-sans",
      "font-mono",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "bg-[#ff71ce]",
      "bg-[#01cdfe]",
      "bg-[#ff69b4]",
      "bg-[#00ff00]",
      "text-[#ff71ce]",
      "text-[#01cdfe]",
      "text-[#ff69b4]",
      "border-[#ff71ce]",
      "border-[#01cdfe]"
    ],
    "patterns": [
      "^font-(?:sans|mono)$",
      "^rounded-(?:lg|xl|2xl|3xl|full)$",
      "^bg-(?:pink|cyan|lime|green)-",
      "^text-(?:pink|cyan|lime|green)-"
    ],
    "reasons": {
      "font-sans": "Art Deco uses serif typography for elegance (font-serif)",
      "rounded-xl": "Art Deco uses sharp geometric corners (rounded-none)",
      "bg-pink-500": "Art Deco uses gold, navy and deep warm tones, not bright neons",
      "text-cyan-400": "Art Deco uses gold and cream text, not neon colors"
    }
  },
  "required": {
    "button": [
      "border",
      "border-[#D4AF37]",
      "font-serif",
      "font-semibold",
      "tracking-[0.3em]",
      "uppercase",
      "transition-all",
      "duration-300"
    ],
    "card": [
      "border",
      "border-[#D4AF37]/50",
      "bg-gray-900"
    ],
    "input": [
      "border",
      "border-[#D4AF37]/50",
      "bg-gray-900",
      "text-[#f5f5dc]",
      "font-serif",
      "focus:shadow-[0_0_15px_rgba(212,175,55,0.2)]",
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
    "description": "Elegant Art Deco button with gold accents, serif font, and wide tracking",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "font-semibold",
        "uppercase",
        "tracking-[0.3em]",
        "border border-[#D4AF37]",
        "transition-all duration-300"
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
            "classes": "px-5 py-2 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-8 py-3 md:px-10 md:py-4 text-xs md:text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-10 py-4 md:px-12 md:py-5 text-sm md:text-base"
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
          "bg-transparent text-[#D4AF37]",
          "border-2 border-[#D4AF37]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#D4AF37] text-gray-900",
          "shadow-[0_0_20px_rgba(212,175,55,0.3)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#D4AF37]/70",
          "border border-[#D4AF37]/50"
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
        "hover:bg-[#D4AF37] hover:text-gray-900",
        "hover:shadow-[0_0_30px_rgba(212,175,55,0.5)]"
      ],
      "active": [
        "active:bg-[#c9a227]"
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
    "description": "Dark elegant card with gold border accents and serif typography",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-gray-900",
        "border border-[#D4AF37]/50",
        "relative",
        "transition-all duration-300"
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
            "classes": "p-4 md:p-6"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-6 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-8 md:p-12"
          }
        ],
        "default": "md"
      },
      {
        "id": "interactive",
        "label": "Interactive",
        "labelZh": "可交互",
        "type": "boolean",
        "default": false,
        "trueClasses": "cursor-pointer"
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
        "label": "Gold Border",
        "labelZh": "金色边框",
        "classes": [
          "border-2 border-[#D4AF37]"
        ]
      },
      "gradient": {
        "id": "gradient",
        "label": "Gradient",
        "labelZh": "渐变",
        "classes": [
          "bg-gradient-to-b from-gray-900 to-gray-800"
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
        "hover:border-[#D4AF37]",
        "hover:shadow-[0_0_20px_rgba(212,175,55,0.15)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark Art Deco input with gold border and serif placeholder",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-gray-900",
        "border border-[#D4AF37]/50",
        "text-[#f5f5dc]",
        "font-serif",
        "tracking-wider",
        "placeholder:text-[#D4AF37]/40",
        "focus:outline-none",
        "transition-all duration-300"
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
            "classes": "px-4 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-3 md:px-6 md:py-4 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-4 md:px-7 md:py-5 text-base md:text-lg"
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
        "label": "Gold Border",
        "labelZh": "金色边框",
        "classes": [
          "border-[#D4AF37]"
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
        "focus:border-[#D4AF37]",
        "focus:shadow-[0_0_15px_rgba(212,175,55,0.2)]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "ornateFrame": {
    "id": "ornateFrame",
    "name": "Ornate Frame",
    "nameZh": "装饰框架",
    "description": "Frame with Art Deco geometric border pattern and gold accents",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-gray-900",
        "border-2 border-[#D4AF37]",
        "relative",
        "font-serif",
        "transition-all duration-300",
        "overflow-hidden",
        "bg-[repeating-linear-gradient(135deg,transparent,transparent_8px,rgba(212,175,55,0.15)_8px,rgba(212,175,55,0.15)_9px)]",
        "before:content-[''] before:absolute before:top-2 before:left-2 before:w-6 before:h-6 before:border-t-2 before:border-l-2 before:border-[#D4AF37]",
        "after:content-[''] after:absolute after:bottom-2 after:right-2 after:w-6 after:h-6 after:border-b-2 after:border-r-2 after:border-[#D4AF37]"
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
            "classes": "p-4 md:p-6"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-6 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-8 md:p-12"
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
          "border-[#D4AF37]",
          "shadow-[inset_0_0_0_4px_rgba(212,175,55,0.15),0_0_20px_rgba(212,175,55,0.1)]"
        ]
      },
      "silver": {
        "id": "silver",
        "label": "Silver",
        "labelZh": "银色",
        "classes": [
          "border-[#C0C0C0]",
          "shadow-[inset_0_0_0_4px_rgba(192,192,192,0.15),0_0_20px_rgba(192,192,192,0.1)]"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-black border-[#D4AF37]/60",
          "shadow-[inset_0_0_0_4px_rgba(212,175,55,0.1)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Framed content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[inset_0_0_0_4px_rgba(212,175,55,0.25),0_0_30px_rgba(212,175,55,0.2)]"
      ]
    }
  },
  "decoSeparator": {
    "id": "decoSeparator",
    "name": "Deco Separator",
    "nameZh": "装饰分隔线",
    "description": "Decorative separator with Art Deco fan/sunburst motif",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "w-full",
        "h-8",
        "bg-gradient-to-r from-transparent via-[#D4AF37]/40 to-transparent",
        "relative",
        "my-4 md:my-6",
        "flex items-center justify-center",
        "overflow-hidden",
        "before:content-[''] before:absolute before:w-8 before:h-8 before:bg-[conic-gradient(from_0deg,transparent_0deg,#D4AF37_10deg,transparent_20deg,transparent_40deg,#D4AF37_50deg,transparent_60deg,transparent_80deg,#D4AF37_90deg,transparent_100deg,transparent_120deg,#D4AF37_130deg,transparent_140deg,transparent_160deg,#D4AF37_170deg,transparent_180deg,transparent_200deg,#D4AF37_210deg,transparent_220deg,transparent_240deg,#D4AF37_250deg,transparent_260deg,transparent_280deg,#D4AF37_290deg,transparent_300deg,transparent_320deg,#D4AF37_330deg,transparent_340deg,transparent_360deg)] before:rounded-t-full before:opacity-60"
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
          "h-8"
        ]
      },
      "wide": {
        "id": "wide",
        "label": "Wide",
        "labelZh": "宽",
        "classes": [
          "h-10 bg-gradient-to-r from-transparent via-[#D4AF37] to-transparent",
          "before:w-10 before:h-10 before:opacity-80"
        ]
      },
      "narrow": {
        "id": "narrow",
        "label": "Narrow",
        "labelZh": "窄",
        "classes": [
          "h-6 max-w-xs mx-auto",
          "before:w-5 before:h-5"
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
  "goldAccentBadge": {
    "id": "goldAccentBadge",
    "name": "Gold Accent Badge",
    "nameZh": "金色徽章",
    "description": "Badge with gold accent and geometric Art Deco shape",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "font-serif",
        "uppercase",
        "tracking-[0.2em]",
        "border border-[#D4AF37]",
        "bg-gray-900",
        "text-[#D4AF37]",
        "transition-all duration-300",
        "[clip-path:polygon(30%_0%,70%_0%,100%_30%,100%_70%,70%_100%,30%_100%,0%_70%,0%_30%)]",
        "bg-[repeating-linear-gradient(0deg,transparent,transparent_3px,rgba(212,175,55,0.1)_3px,rgba(212,175,55,0.1)_4px)]"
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
            "classes": "px-5 py-2 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-3 text-xs md:text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-4 text-sm md:text-base"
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
          "border-[#D4AF37] text-[#D4AF37]",
          "shadow-[0_0_10px_rgba(212,175,55,0.2)]"
        ]
      },
      "silver": {
        "id": "silver",
        "label": "Silver",
        "labelZh": "银色",
        "classes": [
          "border-[#C0C0C0] text-[#C0C0C0]",
          "shadow-[0_0_10px_rgba(192,192,192,0.2)]"
        ]
      },
      "bronze": {
        "id": "bronze",
        "label": "Bronze",
        "labelZh": "铜色",
        "classes": [
          "border-[#CD7F32] text-[#CD7F32]",
          "shadow-[0_0_10px_rgba(205,127,50,0.2)]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Badge",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_20px_rgba(212,175,55,0.4)]"
      ]
    }
  }
}
```

## 示例提示词

### 奢侈品牌官网

高端奢华的品牌网站

```
用 Art Deco 风格创建一个奢侈品牌官网，要求：
1. 背景：深色渐变
2. 标题：金色衬线字体 + 宽字距
3. 装饰：放射状线条 + 角落边框
4. 按钮：金色边框 + 悬停填充
5. 整体对称优雅
```

### SaaS 着陆页

生成 装饰艺术风格风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Art Deco style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 装饰艺术风格风格的作品集页面

```
Create a portfolio showcase page using Art Deco style with project grid, about section, contact form, and consistent visual language.
```

