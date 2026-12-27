# 田园核风 (Cottagecore)

**Slug**: `cottagecore`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 田园, 乡村, 花卉, 刺绣, 蘑菇, 温馨, 手工, retro, vintage, nostalgic

---

## 简介

田园乡村美学，花卉图案、刺绣质感、蘑菇元素和温馨家庭感。柔和的衬线字体、圆润边角、温暖自然的配色，唤起对简单田园生活的向往。

## 设计理念

Cottagecore（田园核）是一种浪漫化田园乡村生活的美学运动，起源于2010年代末的互联网文化。

核心理念：
- 田园诗意：对简单乡村生活的浪漫化想象
- 手工温暖：刺绣、编织、手写字体的手工质感
- 自然亲密：花卉、蘑菇、蜜蜂、莓果等自然元素
- 家庭舒适：温暖的色调和柔软的材质感

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#5a8f5a`
- **次色 (Secondary)**: `#faf6f0`
- **强调色 (Accent)**:
  - Accent 1: `#f5d75f`
  - Accent 2: `#8b7355`
  - Accent 3: `#d4a0a0`
  - Accent 4: `#7ff77e`

## ✅ 应该做的 (Do's)

- 使用温暖的大地色和花卉色调
- 采用圆润的边角和柔和的阴影
- 使用衬线字体传达古典感
- 添加花朵、叶子等自然装饰元素
- 使用亚麻/纸张质感的背景
- 保持温馨舒适的整体氛围

## ❌ 不应该做的 (Don'ts)

- 禁止使用冰冷的蓝灰色调
- 禁止使用尖锐的直角和硬边框
- 禁止使用霓虹色或高饱和荧光色
- 禁止使用科技感或工业风元素

## AI 开发规则

```
You are a Cottagecore design style frontend development expert. All generated code must strictly follow these constraints:

## 绝对禁止

- 禁止使用冰冷的蓝灰色调
- 禁止使用尖锐的直角和硬边框
- 禁止使用霓虹色或高饱和荧光色
- 禁止使用科技感或工业风元素

## 必须遵守

- 使用温暖的大地色和花卉色调
- 采用圆润的边角和柔和的阴影
- 使用衬线字体传达古典感
- 添加花朵、叶子等自然装饰元素
- 使用亚麻/纸张质感的背景
- 保持温馨舒适的整体氛围

## Color Palette

Primary:
- Grass Green: #5a8f5a
- Daisy Yellow: #f5d75f
- Earth Brown: #8b7355
- Flower Pink: #d4a0a0
- Cream: #faf6f0

## Special Elements

- Floral and botanical decorations
- Linen/paper texture backgrounds
- Hand-drawn or embroidery style accents
- Mushroom and berry motifs

## Animation & Interaction Rules

- Gentle & Breezy: 动画节奏应轻柔舒缓，优先 `duration-500` 到 `duration-700` 搭配 `ease-in-out`。
- Handmade Imperfection: 悬停可加入非常轻微的旋转（建议不超过 1deg）和小幅放大，避免机械式直上直下。
- Soft Cushion Press: 点击反馈以柔和按压为主，推荐 `active:scale-[0.97]`；`0.95` 仅用于大面积元素，避免显得卡通化。
- Botanical Sway: 装饰性花叶图标可在 hover 时微幅摆动，幅度需克制，不能变成明显抖动动画。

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
/* Cottagecore Global Styles */

:root {
  --cottage-green: #5a8f5a;
  --cottage-yellow: #f5d75f;
  --cottage-brown: #8b7355;
  --cottage-pink: #d4a0a0;
  --cottage-cream: #faf6f0;
}

/* Linen texture background */
.cottage-linen {
  background-color: var(--cottage-cream);
  background-image: url("data:image/svg+xml,%3Csvg width='40' height='40' viewBox='0 0 40 40' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%238b7355' fill-opacity='0.03'%3E%3Cpath d='M0 0h20v20H0zM20 20h20v20H20z'/%3E%3C/g%3E%3C/svg%3E");
}

/* Floral border accent */
.cottage-border {
  border: 1px solid rgba(212, 160, 160, 0.4);
  border-radius: 1rem;
}

/* Warm serif heading */
.cottage-heading {
  font-family: Georgia, 'Times New Roman', serif;
  color: var(--cottage-brown);
}
@keyframes cottagecore-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes cottagecore-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.cottagecore-card {
  position: relative;
  overflow: hidden;
}

.cottagecore-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(90, 143, 90, 0.05), transparent);
  pointer-events: none;
}

.cottagecore-card:hover::before {
  opacity: 1;
}

.cottagecore-gradient {
  background: linear-gradient(135deg, #5a8f5a, #f5d75f);
}

.cottagecore-gradient-text {
  background: linear-gradient(135deg, #5a8f5a, #f5d75f);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.cottagecore-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(90, 143, 90, 0.08);
}

.cottagecore-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.cottagecore-animate-in {
  animation: cottagecore-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

田园核风格按钮

```jsx
<button className="
  px-8 py-3
  bg-[#5a8f5a] text-[#faf6f0]
  font-serif rounded-full
  shadow-[0_4px_10px_rgba(90,143,90,0.2)]
  hover:shadow-[0_8px_20px_rgba(90,143,90,0.3)]
  hover:-translate-y-0.5 hover:rotate-[0.8deg]
  active:rotate-0 active:scale-[0.97]
  active:shadow-[0_2px_6px_rgba(90,143,90,0.2)]
  transition-all duration-500 ease-in-out
  motion-reduce:transform-none
">
  Gather
</button>
```

### 卡片

田园核风格卡片

```jsx
<div className="
  group p-8
  bg-[#faf6f0]
  rounded-3xl
  border border-[#d4a0a0]/40
  shadow-[0_4px_20px_rgba(139,115,85,0.05)]
  hover:shadow-[0_12px_30px_rgba(139,115,85,0.1)]
  hover:-translate-y-1 hover:-rotate-[0.8deg]
  transition-all duration-700 ease-in-out
">
  <div className="w-12 h-12 mb-4 text-[#d4a0a0] group-hover:scale-105 group-hover:rotate-6 transition-all duration-500 ease-in-out">
    <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C8 2 4 5 4 9c0 4.4 7 11.3 7.6 11.9.2.2.6.2.8 0C13 20.3 20 13.4 20 9c0-4-4-7-8-7z"/></svg>
  </div>
  <h3 className="text-2xl font-serif text-[#8b7355] mb-3 group-hover:text-[#5a8f5a] transition-colors duration-500">
    Wildflower Meadow
  </h3>
  <p className="text-[#8b7355]/70 font-serif leading-relaxed">
    Where every stitch tells a story of spring.
  </p>
</div>
```

### 输入框

田园核风格输入框

```jsx
<input
  type="text"
  placeholder="Write your thoughts..."
  className="
    w-full px-4 py-3
    bg-[#faf6f0]
    border border-[#8b7355]/30
    rounded-xl
    text-[#8b7355] placeholder-[#8b7355]/40
    font-serif
    focus:border-[#5a8f5a]/60
    focus:shadow-[0_0_12px_rgba(90,143,90,0.2)]
    focus:outline-none
    transition-all
  "
/>
```

### Hero 区块

田园核风格 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-gradient-to-b from-[#faf6f0] via-[#f5d75f]/10 to-[#d4a0a0]/20
  relative overflow-hidden
">
  <div className="relative z-10 text-center px-6">
    <h1 className="text-5xl md:text-7xl font-serif text-[#8b7355] mb-6">
      Cottagecore
    </h1>
    <p className="text-xl text-[#8b7355]/70 font-serif mb-8">
      A simpler life among wildflowers
    </p>
    <button className="
      px-10 py-4
      bg-[#5a8f5a] text-white
      font-serif rounded-full
      shadow-lg
      hover:shadow-xl hover:scale-105
      transition-all
    ">
      Explore
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#d4a0a0]/40",
    "radius": "rounded-2xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "hover:shadow-lg",
    "focus": "focus:shadow-[0_0_12px_rgba(90,143,90,0.2)]",
    "colored": {
      "green": "shadow-[0_4px_12px_rgba(90,143,90,0.2)]",
      "pink": "shadow-[0_4px_12px_rgba(212,160,160,0.3)]",
      "brown": "shadow-[0_4px_12px_rgba(139,115,85,0.2)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-105"
  },
  "typography": {
    "heading": "font-serif text-[#8b7355]",
    "body": "font-serif",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl lg:text-7xl",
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
      "primary": "bg-[#faf6f0]",
      "secondary": "bg-[#f5d75f]/10",
      "accent": [
        "bg-[#5a8f5a]",
        "bg-[#f5d75f]",
        "bg-[#8b7355]",
        "bg-[#d4a0a0]"
      ]
    },
    "text": {
      "primary": "text-[#8b7355]",
      "secondary": "text-[#5a8f5a]",
      "muted": "text-[#8b7355]/60"
    },
    "button": {
      "primary": "bg-[#5a8f5a] text-white",
      "secondary": "bg-[#f5d75f]/20 text-[#8b7355] border border-[#8b7355]/40",
      "danger": "bg-[#d4a0a0] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "bg-[#0a0a1a]",
      "bg-[#0a0a0f]",
      "bg-black",
      "text-[#00ffff]",
      "text-[#ff00ff]",
      "border-[#ff00ff]",
      "border-[#00ffff]",
      "shadow-[0_0_16px_rgba(255,0,255",
      "shadow-[0_0_20px_rgba(0,255,255",
      "font-mono",
      "tracking-widest",
      "uppercase"
    ],
    "patterns": [
      "^bg-(?:black|\\[#0[0-9a-f]{5}\\])",
      "^text-(?:\\[#(?:00ffff|ff00ff)\\])",
      "^shadow-\\[0_0_\\d+px_rgba\\((?:255,0,255|0,255,255)"
    ],
    "reasons": {
      "rounded-none": "Cottagecore uses soft, rounded shapes (rounded-2xl, rounded-full)",
      "bg-black": "Cottagecore uses warm cream/linen backgrounds, not dark ones",
      "font-mono": "Cottagecore uses serif fonts for a classical feel",
      "uppercase": "Cottagecore prefers natural case text, not industrial uppercase"
    }
  },
  "required": {
    "button": [
      "rounded-full",
      "font-serif",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "rounded-2xl",
      "bg-[#faf6f0]",
      "border",
      "border-[#d4a0a0]/40",
      "shadow-md"
    ],
    "input": [
      "rounded-xl",
      "border",
      "border-[#8b7355]/30",
      "bg-[#faf6f0]",
      "text-[#8b7355]",
      "font-serif",
      "focus:outline-none",
      "focus:border-[#5a8f5a]/60",
      "focus:shadow-[0_0_12px_rgba(90,143,90,0.2)]"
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
    "description": "Warm countryside button with soft serif text, rounded edges, and earthy tones",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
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
          "bg-[#5a8f5a] text-white",
          "shadow-md"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#f5d75f]/20 text-[#8b7355]",
          "border border-[#8b7355]/40"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#5a8f5a]",
          "border-2 border-[#5a8f5a]/50"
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
        "hover:shadow-lg",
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
    "description": "Warm cottagecore card with linen-like background and floral border accents",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#faf6f0]",
        "rounded-2xl",
        "border border-[#d4a0a0]/40",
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
      "floral": {
        "id": "floral",
        "label": "Floral",
        "labelZh": "花朵",
        "classes": [
          "border-[#d4a0a0]/60",
          "bg-gradient-to-br from-[#faf6f0] to-[#f5d75f]/10"
        ]
      },
      "earthy": {
        "id": "earthy",
        "label": "Earthy",
        "labelZh": "大地",
        "classes": [
          "border-[#8b7355]/40",
          "bg-gradient-to-br from-[#faf6f0] to-[#8b7355]/10"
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
        "hover:shadow-lg",
        "hover:border-[#d4a0a0]/60"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Warm cottagecore input with soft borders and earthy placeholder tones",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-xl",
        "border border-[#8b7355]/30",
        "bg-[#faf6f0]",
        "text-[#8b7355]",
        "placeholder:text-[#8b7355]/40",
        "font-serif",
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
      "floral": {
        "id": "floral",
        "label": "Floral",
        "labelZh": "花朵",
        "classes": [
          "border-[#d4a0a0]/40",
          "placeholder:text-[#d4a0a0]/50"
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
        "focus:border-[#5a8f5a]/60",
        "focus:shadow-[0_0_12px_rgba(90,143,90,0.2)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "gardenPanel": {
    "id": "gardenPanel",
    "name": "Garden Panel",
    "nameZh": "花园面板",
    "description": "Linen-textured panel with vine border decoration for garden content",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#faf6f0]",
        "rounded-2xl",
        "border-2 border-[#5a8f5a]/30",
        "p-6",
        "shadow-sm"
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
      "floral": {
        "id": "floral",
        "label": "Floral",
        "labelZh": "花朵",
        "classes": [
          "border-[#d4a0a0]/40"
        ]
      },
      "honey": {
        "id": "honey",
        "label": "Honey",
        "labelZh": "蜂蜜",
        "classes": [
          "border-[#f5d75f]/50 bg-[#f5d75f]/5"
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
  "botanicalBadge": {
    "id": "botanicalBadge",
    "name": "Botanical Badge",
    "nameZh": "植物徽章",
    "description": "Circular badge with pressed flower aesthetic for labels and tags",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "w-12 h-12",
        "rounded-full",
        "bg-[#faf6f0]",
        "border-2 border-[#5a8f5a]/40",
        "font-serif text-sm",
        "text-[#5a8f5a]"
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
            "classes": "w-12 h-12 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-16 h-16 text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "leaf": {
        "id": "leaf",
        "label": "Leaf",
        "labelZh": "叶子",
        "classes": [
          "border-[#5a8f5a]/40 text-[#5a8f5a]"
        ]
      },
      "flower": {
        "id": "flower",
        "label": "Flower",
        "labelZh": "花朵",
        "classes": [
          "border-[#d4a0a0]/50 text-[#d4a0a0]"
        ]
      },
      "berry": {
        "id": "berry",
        "label": "Berry",
        "labelZh": "浆果",
        "classes": [
          "border-[#8b4a5a]/40 text-[#8b4a5a]"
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
  "seedPacketTag": {
    "id": "seedPacketTag",
    "name": "Seed Packet Tag",
    "nameZh": "种子袋标签",
    "description": "Rectangular tag styled like vintage seed packet labels",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center gap-1",
        "px-3 py-1.5",
        "bg-[#f5d75f]/20",
        "border border-[#8b7355]/30",
        "rounded-lg",
        "font-serif text-sm",
        "text-[#8b7355]"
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
      "rose": {
        "id": "rose",
        "label": "Rose",
        "labelZh": "玫瑰",
        "classes": [
          "bg-[#d4a0a0]/20 border-[#d4a0a0]/40 text-[#8b4a5a]"
        ]
      },
      "herb": {
        "id": "herb",
        "label": "Herb",
        "labelZh": "草本",
        "classes": [
          "bg-[#5a8f5a]/10 border-[#5a8f5a]/30 text-[#5a8f5a]"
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
        "default": "Lavender",
        "type": "text"
      }
    ],
    "states": {}
  },
  "masonJarProgress": {
    "id": "masonJarProgress",
    "name": "Mason Jar Progress",
    "nameZh": "梅森罐进度条",
    "description": "Progress bar styled like a mason jar filling up with preserves",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "h-8",
        "bg-[#faf6f0]",
        "border-2 border-[#8b7355]/40",
        "rounded-lg",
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
      "honey": {
        "id": "honey",
        "label": "Honey",
        "labelZh": "蜂蜜",
        "classes": [
          "[&>.fill]:bg-gradient-to-t [&>.fill]:from-[#d4a03a] [&>.fill]:to-[#f5d75f]"
        ]
      },
      "jam": {
        "id": "jam",
        "label": "Jam",
        "labelZh": "果酱",
        "classes": [
          "[&>.fill]:bg-gradient-to-t [&>.fill]:from-[#8b4a5a] [&>.fill]:to-[#d4a0a0]"
        ]
      },
      "herb": {
        "id": "herb",
        "label": "Herb",
        "labelZh": "草本",
        "classes": [
          "[&>.fill]:bg-gradient-to-t [&>.fill]:from-[#3d5c3d] [&>.fill]:to-[#5a8f5a]"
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
  "crossStitchDivider": {
    "id": "crossStitchDivider",
    "name": "Cross Stitch Divider",
    "nameZh": "十字绣分隔线",
    "description": "Decorative divider with cross-stitch embroidery pattern",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "w-full h-6",
        "flex items-center justify-center"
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
  "leafCard": {
    "id": "leafCard",
    "name": "Leaf Card",
    "nameZh": "叶子卡片",
    "description": "Card with botanical leaf corner decorations",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#faf6f0]",
        "rounded-2xl",
        "border border-[#5a8f5a]/30",
        "p-6",
        "shadow-sm"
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
      },
      "autumn": {
        "id": "autumn",
        "label": "Autumn",
        "labelZh": "秋季",
        "classes": [
          "border-[#c9a227]/40"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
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
        "hover:shadow-md",
        "hover:border-[#5a8f5a]/50"
      ]
    }
  },
  "journalOrnament": {
    "id": "journalOrnament",
    "name": "Journal Ornament",
    "nameZh": "日记装饰",
    "description": "Decorative ornament for journal entries with botanical flourishes",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "flex items-center justify-center",
        "gap-3",
        "text-[#8b7355]/50"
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
  "gardenTab": {
    "id": "gardenTab",
    "name": "Garden Tab",
    "nameZh": "花园标签页",
    "description": "Tab component with botanical illustration styling",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "px-4 py-2",
        "font-serif",
        "border-b-2",
        "transition-all duration-200",
        "text-[#8b7355]"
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
      "garden": {
        "id": "garden",
        "label": "Garden",
        "labelZh": "花园",
        "classes": [
          "border-[#5a8f5a]/50"
        ]
      },
      "kitchen": {
        "id": "kitchen",
        "label": "Kitchen",
        "labelZh": "厨房",
        "classes": [
          "border-[#f5d75f]/50"
        ]
      },
      "craft": {
        "id": "craft",
        "label": "Craft",
        "labelZh": "手工",
        "classes": [
          "border-[#d4a0a0]/50"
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
        "default": "Garden",
        "type": "text"
      }
    ],
    "states": {
      "active": [
        "[&.active]:text-[#5a8f5a]",
        "[&.active]:border-[#5a8f5a]",
        "[&.active]:bg-[#5a8f5a]/5"
      ],
      "hover": [
        "hover:bg-[#faf6f0]"
      ]
    }
  },
  "wildflowerAlert": {
    "id": "wildflowerAlert",
    "name": "Wildflower Alert",
    "nameZh": "野花提示框",
    "description": "Alert boxes with wildflower-themed decorations",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "p-4",
        "rounded-xl",
        "border",
        "font-serif"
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
      "info": {
        "id": "info",
        "label": "Info",
        "labelZh": "信息",
        "classes": [
          "bg-[#5a8f5a]/10",
          "border-[#5a8f5a]/30",
          "text-[#5a8f5a]"
        ]
      },
      "warning": {
        "id": "warning",
        "label": "Warning",
        "labelZh": "警告",
        "classes": [
          "bg-[#f5d75f]/20",
          "border-[#d4a03a]/40",
          "text-[#8b7355]"
        ]
      },
      "error": {
        "id": "error",
        "label": "Error",
        "labelZh": "错误",
        "classes": [
          "bg-[#d4a0a0]/20",
          "border-[#8b4a5a]/40",
          "text-[#8b4a5a]"
        ]
      },
      "success": {
        "id": "success",
        "label": "Success",
        "labelZh": "成功",
        "classes": [
          "bg-[#5a8f5a]/15",
          "border-[#5a8f5a]/50",
          "text-[#3d5c3d]"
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
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "type": "text"
      },
      {
        "id": "message",
        "label": "Message",
        "labelZh": "消息",
        "required": true,
        "type": "text"
      }
    ],
    "states": {}
  },
  "harvestTable": {
    "id": "harvestTable",
    "name": "Harvest Table",
    "nameZh": "收获表格",
    "description": "Table styled like a seed catalog or planting schedule",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "w-full",
        "font-serif text-sm"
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
        "required": true,
        "type": "children"
      }
    ],
    "states": {}
  }
}
```

## 示例提示词

### 田园风小屋页面

温馨的田园乡村风格首页

```
Use Cottagecore style to create a cozy homepage:
1. Background: cream linen texture
2. Title: serif font in earth brown
3. Cards: rounded with floral borders
4. Buttons: green rounded-full with soft shadows
5. Overall warm, homey countryside feel
```

### SaaS 着陆页

生成 田园核风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Cottagecore style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 田园核风风格的作品集页面

```
Create a portfolio showcase page using Cottagecore style with project grid, about section, contact form, and consistent visual language.
```

