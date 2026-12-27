# 新艺术运动风 (Art Nouveau)

**Slug**: `art-nouveau`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 新艺术, 有机曲线, 藤蔓, 花卉, Mucha, 装饰, 自然, retro, vintage, nostalgic

---

## 简介

源自19世纪末的有机曲线美学，以流动的藤蔓纹样、自然花卉元素、Mucha风格海报装饰和优雅的衬线字体为特征，传递自然与艺术的和谐统一。

## 设计理念

Art Nouveau（新艺术运动）是19世纪末至20世纪初的国际性艺术运动，以自然界的有机形态为灵感，将装饰艺术推向极致。

核心理念：
- 有机曲线：受植物和花卉启发的流动线条
- 自然统一：艺术与自然的和谐融合
- 整体设计：从建筑到家具到海报的统一美学
- 装饰之美：精致的装饰纹样赋予功能性物品以艺术价值
- 生长律动：交互应如植物生长般缓慢、柔和、有机

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#2d5016`
- **次色 (Secondary)**: `#f5f0e1`
- **强调色 (Accent)**:
  - Accent 1: `#c9a227`
  - Accent 2: `#8b6db5`
  - Accent 3: `#4a7c3f`
  - Accent 4: `#4bc542`

## ✅ 应该做的 (Do's)

- 使用有机曲线和流动线条
- 采用深绿、金色、象牙白为主色调
- 添加藤蔓、花卉等自然装饰元素
- 使用衬线或装饰性字体
- 保持优雅精致的整体质感
- 圆润的边角和柔和的过渡
- 使用 duration-500 或 duration-700 配合 ease-in-out 表现自然律动
- 悬停时光晕柔和扩散（shadow 变大变柔和）
- 装饰元素在悬停时轻微放大或旋转，像花朵绽放

## ❌ 不应该做的 (Don'ts)

- 禁止使用生硬的直角和几何形状
- 禁止使用霓虹或高饱和度的现代色彩
- 禁止使用粗犷的无装饰设计
- 禁止使用现代无衬线字体作为标题
- 禁止使用短促生硬的 duration-150 或 duration-200

## AI 开发规则

```
你是一个 Art Nouveau 设计风格的前端开发专家。生成的所有代码必须严格遵守以下约束：

## 绝对禁止

- 禁止使用生硬的直角和几何形状
- 禁止使用霓虹或高饱和度的现代色彩
- 禁止使用粗犷的无装饰设计
- 禁止使用现代无衬线字体作为标题
- 禁止使用短促生硬的 duration-150 或 duration-200

## 必须遵守

- 使用有机曲线和流动线条
- 采用深绿、金色、象牙白为主色调
- 添加藤蔓、花卉等自然装饰元素
- 使用衬线或装饰性字体
- 保持优雅精致的整体质感
- 圆润的边角和柔和的过渡
- 使用 duration-500 或 duration-700 配合 ease-in-out 表现自然律动
- 悬停时光晕柔和扩散（shadow 变大变柔和）
- 装饰元素在悬停时轻微放大或旋转，像花朵绽放

## Animation & Interaction Rules

- Organic Flow: 动画必须像植物生长一样自然流动。使用 duration-500 或 duration-700 配合平滑的 ease-in-out。
- Soft Glow: 悬停时光晕应该柔和地向外扩散（shadow 从小变大、从浅变深），不要使用生硬的位移。
- Decorative Flourishes: 装饰元素在悬停时产生轻微的放大或旋转（scale(1.1) rotate(5deg)），像花朵绽放。
- Radial Highlight: 卡片悬停时用 radial-gradient 伪元素产生角落光晕（opacity 0 -> 100）。
- Gentle Float: 卡片悬停时微微上浮 -translate-y-1，配合阴影扩散。

## 配色

主色调：
- 深绿: #2d5016
- 金色: #c9a227
- 象牙白: #f5f0e1
- 紫藤: #8b6db5

## 特殊元素

- 有机曲线 SVG 装饰
- 藤蔓和花卉图案
- 金色边框和光晕
- 优雅的渐变过渡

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
/* Art Nouveau 全局样式 */

:root {
  --an-green: #2d5016;
  --an-gold: #c9a227;
  --an-ivory: #f5f0e1;
  --an-wisteria: #8b6db5;
}

/* 有机曲线装饰 */
.an-vine-border {
  border-image: linear-gradient(
    135deg,
    var(--an-gold) 0%,
    var(--an-green) 50%,
    var(--an-gold) 100%
  ) 1;
}

/* 金色发光效果 */
.an-gold-glow {
  box-shadow: 0 0 20px rgba(201, 162, 39, 0.3);
  transition: box-shadow 0.7s ease-in-out;
}

.an-gold-glow:hover {
  box-shadow: 0 0 35px rgba(201, 162, 39, 0.5);
}

/* 花卉背景纹理 */
.an-floral-bg {
  background-image: radial-gradient(
    circle at 20% 80%,
    rgba(139, 109, 181, 0.1) 0%,
    transparent 50%
  ),
  radial-gradient(
    circle at 80% 20%,
    rgba(201, 162, 39, 0.1) 0%,
    transparent 50%
  );
}

/* 装饰元素绽放动画 */
.an-bloom {
  transition: transform 0.7s ease-in-out, opacity 0.7s ease-in-out;
}

.an-bloom:hover {
  transform: scale(1.1) rotate(5deg);
}

/* 衬线标题 */
.an-heading {
  font-family: Georgia, "Times New Roman", serif;
  letter-spacing: 0.05em;
}
@keyframes art-nouveau-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes art-nouveau-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.art-nouveau-card {
  position: relative;
  overflow: hidden;
}

.art-nouveau-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(45, 80, 22, 0.05), transparent);
  pointer-events: none;
}

.art-nouveau-card:hover::before {
  opacity: 1;
}

.art-nouveau-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(45, 80, 22, 0.08);
}

.art-nouveau-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.art-nouveau-animate-in {
  animation: art-nouveau-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

新艺术风格按钮，悬停时有光晕膨胀和色彩切换

```jsx
<button className="
  group px-8 py-4
  bg-[#2d5016] text-[#f5f0e1]
  border border-[#c9a227]
  rounded-full font-serif tracking-wide
  shadow-[0_4px_15px_rgba(45,80,22,0.2)]
  hover:bg-[#c9a227] hover:text-[#2d5016]
  hover:shadow-[0_8px_25px_rgba(201,162,39,0.4)]
  active:scale-[0.98]
  transition-all duration-500 ease-in-out
">
  <span className="flex items-center gap-2">
    Explore <span className="inline-block group-hover:translate-x-1 transition-transform duration-500">&rarr;</span>
  </span>
</button>
```

### 卡片

新艺术风格卡片，悬停时有光晕扩散和微浮动

```jsx
<div className="
  group p-8
  bg-[#f5f0e1]
  border border-[#c9a227]/40
  rounded-3xl
  shadow-[0_4px_20px_rgba(139,109,181,0.05)]
  hover:border-[#c9a227]
  hover:shadow-[0_12px_30px_rgba(139,109,181,0.15)]
  hover:-translate-y-1
  transition-all duration-700 ease-in-out
  relative overflow-hidden
">
  <div className="absolute top-0 right-0 w-32 h-32 bg-[radial-gradient(circle_at_top_right,rgba(201,162,39,0.15),transparent)] opacity-0 group-hover:opacity-100 transition-opacity duration-700" />
  <h3 className="text-2xl font-serif text-[#2d5016] mb-3 group-hover:text-[#c9a227] transition-colors duration-500">
    Nature's Beauty
  </h3>
  <p className="text-[#2d5016]/70 font-serif group-hover:text-[#2d5016]/90 transition-colors duration-500">
    Where art meets organic form in elegant harmony.
  </p>
</div>
```

### 输入框

新艺术风格输入框，聚焦时金色光晕

```jsx
<input
  type="text"
  placeholder="Enter text..."
  className="
    w-full px-6 py-4
    bg-[#f5f0e1]
    border border-[#c9a227]/40
    rounded-full
    text-[#2d5016] placeholder-[#8b6db5]/50
    focus:border-[#c9a227]
    focus:shadow-[0_0_20px_rgba(201,162,39,0.25)]
    focus:outline-none
    transition-all duration-500 ease-in-out
    font-serif
  "
/>
```

### Hero 区块

新艺术风格 Hero，有机曲线背景装饰

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-gradient-to-b from-[#f5f0e1] to-[#e8dcc8]
  relative overflow-hidden
">
  <div className="absolute inset-0 opacity-10">
    <svg viewBox="0 0 1200 800" className="w-full h-full">
      <path d="M0,400 Q300,100 600,400 T1200,400" fill="none" stroke="#2d5016" strokeWidth="2"/>
      <path d="M0,500 Q300,200 600,500 T1200,500" fill="none" stroke="#c9a227" strokeWidth="1.5"/>
    </svg>
  </div>

  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-serif text-[#2d5016] mb-6">
      Art Nouveau
    </h1>
    <p className="text-xl text-[#2d5016]/70 font-serif italic mb-8">
      The harmony of nature and art
    </p>
    <button className="
      px-10 py-4
      bg-[#2d5016] text-[#f5f0e1]
      border border-[#c9a227]
      rounded-full font-serif tracking-wide
      shadow-[0_4px_15px_rgba(45,80,22,0.2)]
      hover:bg-[#c9a227] hover:text-[#2d5016]
      hover:shadow-[0_8px_25px_rgba(201,162,39,0.4)]
      transition-all duration-500 ease-in-out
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
    "color": "border-[#c9a227]/60",
    "radius": "rounded-2xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "hover:shadow-lg",
    "focus": "focus:shadow-[0_0_12px_rgba(201,162,39,0.3)]",
    "colored": {
      "gold": "shadow-[0_4px_20px_rgba(201,162,39,0.2)]",
      "green": "shadow-[0_4px_20px_rgba(45,80,22,0.15)]",
      "wisteria": "shadow-[0_4px_20px_rgba(139,109,181,0.2)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-105",
    "hoverTranslate": "hover:-translate-y-1"
  },
  "typography": {
    "heading": "font-serif tracking-wide",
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
      "primary": "bg-[#f5f0e1]",
      "secondary": "bg-[#e8dcc8]",
      "accent": [
        "bg-[#2d5016]",
        "bg-[#c9a227]",
        "bg-[#8b6db5]"
      ]
    },
    "text": {
      "primary": "text-[#2d5016]",
      "secondary": "text-[#c9a227]",
      "muted": "text-[#2d5016]/60"
    },
    "button": {
      "primary": "bg-[#2d5016] text-[#f5f0e1] border-2 border-[#c9a227]",
      "secondary": "bg-[#f5f0e1] text-[#2d5016] border-2 border-[#2d5016]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "bg-black",
      "bg-gray-900",
      "bg-[#0a0a1a]",
      "text-[#ff00ff]",
      "text-[#00ffff]",
      "shadow-[0_0_16px_rgba(255,0,255",
      "border-[#ff00ff]",
      "border-[#00ffff]",
      "uppercase",
      "font-bold tracking-widest"
    ],
    "patterns": [
      "^bg-(?:black|gray-9|\\[#0a)",
      "^text-\\[#(?:ff00ff|00ffff)",
      "^shadow-\\[0_0_\\d+px_rgba\\((?:255,0,255|0,255,255)",
      "^border-\\[#(?:ff00ff|00ffff)"
    ],
    "reasons": {
      "bg-black": "Art Nouveau uses warm ivory/cream backgrounds, not dark themes",
      "text-[#ff00ff]": "Art Nouveau uses natural greens and golds, not neon colors",
      "rounded-none": "Art Nouveau uses organic curves and rounded shapes",
      "uppercase": "Art Nouveau uses elegant serif typography, not bold uppercase"
    }
  },
  "required": {
    "button": [
      "rounded-full",
      "font-serif",
      "border-2",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "rounded-2xl",
      "bg-[#f5f0e1]",
      "border-2",
      "border-[#c9a227]/60",
      "shadow-md"
    ],
    "input": [
      "rounded-full",
      "border-2",
      "border-[#c9a227]/40",
      "bg-[#f5f0e1]",
      "text-[#2d5016]",
      "focus:border-[#c9a227]",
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
    "description": "Organic curved button with flowing vine-like borders and Art Nouveau poster aesthetic",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "tracking-wide",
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
          "bg-[#2d5016] text-[#f5f0e1]",
          "border-2 border-[#c9a227]",
          "shadow-md"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#f5f0e1] text-[#2d5016]",
          "border-2 border-[#2d5016]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#c9a227]",
          "border-2 border-[#c9a227]"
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
        "hover:bg-[#c9a227] hover:text-[#2d5016]",
        "hover:shadow-lg"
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
    "description": "Elegant card with organic vine borders and Mucha-inspired decorative elements",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e1]",
        "rounded-2xl",
        "border-2 border-[#c9a227]/60",
        "shadow-md",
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
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "border-[#c9a227]",
          "shadow-[0_4px_20px_rgba(201,162,39,0.2)]"
        ]
      },
      "vine": {
        "id": "vine",
        "label": "Vine",
        "labelZh": "藤蔓",
        "classes": [
          "border-[#2d5016]",
          "shadow-[0_4px_20px_rgba(45,80,22,0.15)]"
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
        "hover:shadow-[0_8px_30px_rgba(201,162,39,0.3)]",
        "hover:border-[#c9a227]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Elegant input with organic Art Nouveau styling and golden accents",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-full",
        "border-2 border-[#c9a227]/40",
        "bg-[#f5f0e1]",
        "text-[#2d5016]",
        "placeholder:text-[#8b6db5]/50",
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
      "wisteria": {
        "id": "wisteria",
        "label": "Wisteria",
        "labelZh": "紫藤",
        "classes": [
          "border-[#8b6db5]/40",
          "text-[#8b6db5]",
          "placeholder:text-[#8b6db5]/40"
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
        "focus:border-[#c9a227]",
        "focus:shadow-[0_0_12px_rgba(201,162,39,0.3)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 花卉展览页面

Art Nouveau风格的花卉展览展示

```
用 Art Nouveau 风格创建一个花卉展览页面，要求：
1. 背景：象牙白渐变 + 有机曲线装饰
2. 标题：衬线字体，深绿色
3. 卡片：金色边框，圆润边角，hover 时光晕扩散 + 微浮动
4. 添加藤蔓和花卉 SVG 装饰元素
5. 所有交互 duration-500 以上，ease-in-out
6. 整体优雅精致的自然美学
```

### SaaS 着陆页

生成 新艺术运动风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Art Nouveau style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 新艺术运动风风格的作品集页面

```
Create a portfolio showcase page using Art Nouveau style with project grid, about section, contact form, and consistent visual language.
```

