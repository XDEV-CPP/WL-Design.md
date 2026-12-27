# 日系清新风 (Japanese Fresh)

**Slug**: `japanese-fresh`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: Ma, 侘寂, 留白, 发丝边框, 植物线描, 呼吸感, minimal, clean, simple, 极简

---

## 简介

以Ma (间) 留白哲学、侘寂美学和极致呼吸感为核心，通过发丝级边框、植物线描装饰和极简温暖中性色，营造沉静治愈的设计体验。

## 设计理念

Japanese Fresh embodies Ma (space between) and wabi-sabi (beauty in imperfection). Design is not about what you add, but what you allow to breathe.

Core principles:
- Ma (間): Intentional, generous whitespace is the primary design element. Sections use py-32+ to create profound breathing room between content
- Wabi-sabi: Embrace subtle imperfection -- asymmetric layouts, slightly off-center elements, and organic rather than rigid alignment
- Hairline Borders: All borders are 0.5-1px maximum, using warm neutral colors like #d4d4cf at 30-40% opacity
- Natural Textures: Subtle linen/paper grain texture backgrounds reference natural materials (washi paper, unbleached cotton)
- Botanical Accents: Single delicate line-drawn botanical SVG elements per section -- one branch, one leaf, never crowded
- Bottom-line Inputs: Inputs use only a bottom border line, floating labels, no surrounding frame
- No Shadows: Forms exist without shadow; they float in whitespace by their own presence

## 配色方案

- **主色 (Primary)**: `#64b5f6`
- **次色 (Secondary)**: `#fafaf8`
- **强调色 (Accent)**:
  - Accent 1: `#98d8c8`
  - Accent 2: `#ffb7c5`
  - Accent 3: `#b8d4e3`
  - Accent 4: `#b0cdf3`

## ✅ 应该做的 (Do's)

- Use extreme whitespace (py-32, py-40) between sections -- Ma is the primary design tool
- Use only hairline borders (border with opacity-30, never border-2)
- Include one delicate botanical SVG line drawing per major section
- Use font-extralight/font-light exclusively for all text
- Keep inputs as bottom-line only with floating labels
- Use warm neutral border color #d4d4cf instead of harsh gray
- Apply asymmetric element placement for wabi-sabi character
- Use transition duration-500 for slow, meditative interactions
- Use weightless hover feedback (subtle lift + transparent tint) instead of heavy depth

## ❌ 不应该做的 (Don'ts)

- Never use bold or heavy font weights (font-bold, font-semibold)
- Never use uppercase text -- it is too aggressive for this aesthetic
- Never use border-2 or thicker -- only hairline borders
- Never use visible shadows (shadow-lg/xl) -- elements float without weight
- Never use dark or black backgrounds
- Never use sharp corners (rounded-none) -- always gentle rounded-lg/xl
- Never crowd sections together -- maintain extreme breathing room
- Never use fast, abrupt interaction transitions under 200ms

## AI 开发规则

```
You are a Japanese Fresh design style frontend development expert. All generated code must strictly follow these constraints:

## 绝对禁止

- Never use bold or heavy font weights (font-bold, font-semibold)
- Never use uppercase text -- it is too aggressive for this aesthetic
- Never use border-2 or thicker -- only hairline borders
- Never use visible shadows (shadow-lg/xl) -- elements float without weight
- Never use dark or black backgrounds
- Never use sharp corners (rounded-none) -- always gentle rounded-lg/xl
- Never crowd sections together -- maintain extreme breathing room
- Never use fast, abrupt interaction transitions under 200ms

## 必须遵守

- Use extreme whitespace (py-32, py-40) between sections -- Ma is the primary design tool
- Use only hairline borders (border with opacity-30, never border-2)
- Include one delicate botanical SVG line drawing per major section
- Use font-extralight/font-light exclusively for all text
- Keep inputs as bottom-line only with floating labels
- Use warm neutral border color #d4d4cf instead of harsh gray
- Apply asymmetric element placement for wabi-sabi character
- Use transition duration-500 for slow, meditative interactions
- Use weightless hover feedback (subtle lift + transparent tint) instead of heavy depth

## Color Palette

Primary:
- Sky Blue: #64b5f6
- Rice White: #fafaf8
- Mint Green: #98d8c8
- Gentle Pink: #ffb7c5
- Powder Blue: #b8d4e3
- Text: #4a5568
- Secondary text: #7a8a9e
- Muted: #b0b8c4
- Border: #d4d4cf

## Unique Elements

- Ma-based extreme whitespace (py-32+ sections)
- Hairline 0.5px borders at 30% opacity
- Botanical line-drawing SVG accents (one per section)
- Bottom-line only input fields with floating labels
- Linen/paper texture background pattern

## Animation & Interaction Rules

- Weightless Float: hover 仅允许极轻上浮（约 0.5px），避免重阴影和大位移。
- Airy Transitions: 颜色变化采用 duration-500 + ease-in-out，像晨雾中缓慢显现。
- Subtle Focus: 表单 focus 只调整发丝级边框颜色，不使用粗 ring 或强 glow。
- Tactile Click: active 态优先微调透明度和背景层，不使用明显缩放。
```

## 全局 CSS

```css
/* Japanese Fresh Global Styles */

:root {
  --jf-sky: #64b5f6;
  --jf-rice: #fafaf8;
  --jf-mint: #98d8c8;
  --jf-pink: #ffb7c5;
  --jf-powder: #b8d4e3;
  --jf-text: #4a5568;
  --jf-muted: #b0b8c4;
  --jf-border: #d4d4cf;
}

/* Linen paper texture */
.jf-linen {
  background-image: url("data:image/svg+xml,%3Csvg width='6' height='6' xmlns='http://www.w3.org/2000/svg'%3E%3Crect width='6' height='6' fill='%23fafaf8'/%3E%3Crect x='0' y='0' width='1' height='1' fill='%23e8e8e4' opacity='0.12'/%3E%3Crect x='3' y='3' width='1' height='1' fill='%23e8e8e4' opacity='0.08'/%3E%3C/svg%3E");
}

/* Hairline divider */
.jf-divider {
  height: 0.5px;
  background: var(--jf-border);
  opacity: 0.4;
}

/* Bottom-line input focus */
.jf-input-underline {
  border: none;
  border-bottom: 1px solid var(--jf-border);
  border-radius: 0;
  background: transparent;
}
.jf-input-underline:focus {
  border-bottom-color: var(--jf-sky);
  box-shadow: none;
  outline: none;
}

/* Ma-based section spacing */
.jf-ma-section {
  padding-top: 8rem;
  padding-bottom: 8rem;
}

/* Botanical SVG accent */
.jf-botanical {
  opacity: 0.12;
  stroke: var(--jf-muted);
  fill: none;
  stroke-width: 0.7;
}
@keyframes japanese-fresh-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes japanese-fresh-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.japanese-fresh-card {
  position: relative;
  overflow: hidden;
}

.japanese-fresh-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(100, 181, 246, 0.05), transparent);
  pointer-events: none;
}

.japanese-fresh-card:hover::before {
  opacity: 1;
}

.japanese-fresh-gradient {
  background: linear-gradient(135deg, #64b5f6, #98d8c8);
}

.japanese-fresh-gradient-text {
  background: linear-gradient(135deg, #64b5f6, #98d8c8);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.japanese-fresh-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(100, 181, 246, 0.08);
}

.japanese-fresh-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.japanese-fresh-animate-in {
  animation: japanese-fresh-fade-in 0.5s ease-out both;
}
```

## 组件示例

### Whisper Button

Button with hairline border, huge padding, and barely-visible hover state

```jsx
<button className="
  px-10 py-3
  bg-transparent text-[#7a8a9e]
  font-sans font-light tracking-widest text-sm
  rounded-lg
  border border-[#d4d4cf]/40
  hover:-translate-y-0.5
  hover:bg-[#64b5f6]/5
  hover:border-[#64b5f6]/40 hover:text-[#64b5f6]
  active:bg-[#64b5f6]/10
  transition-all duration-500 ease-in-out
">
  Explore
</button>
```

### Breath Card

Card with 0.5px warm gray border, massive inner whitespace, and botanical accent

```jsx
<div className="
  group p-10 md:p-12
  bg-white
  rounded-lg
  border border-[#d4d4cf]/30
  hover:-translate-y-0.5
  hover:bg-[#64b5f6]/[0.02]
  hover:border-[#d4d4cf]/50
  transition-all duration-500 ease-in-out
">
  <h3 className="text-lg font-sans font-extralight text-[#4a5568] mb-4 tracking-widest group-hover:text-[#64b5f6] transition-colors duration-500">
    Morning Light
  </h3>
  <p className="text-[#b0b8c4] text-sm font-light leading-relaxed group-hover:text-[#7a8a9e] transition-colors duration-500">
    Gentle and simple, like morning light filtering through paper screens.
  </p>
</div>
```

### Bottom-line Input

Input with bottom border only, floating label style, and ultra-subtle focus

```jsx
<div className="relative pt-4">
  <input
    type="text"
    placeholder=" "
    className="
      w-full pb-2 pt-0
      bg-transparent
      border-b border-[#d4d4cf]
      text-[#4a5568]
      font-sans font-light
      focus:border-[#64b5f6]
      focus:outline-none
      transition-all duration-500
      peer
    "
  />
  <label className="absolute top-0 left-0 text-xs font-light text-[#b0b8c4] tracking-wide peer-focus:text-[#64b5f6] transition-all duration-500">
    Your name
  </label>
</div>
```

### Ma Hero

Hero section with extreme whitespace, single botanical SVG, and light typography

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#fafaf8]
  relative overflow-hidden
">
  <svg className="absolute left-12 bottom-24 w-32 h-64 opacity-[0.12]" viewBox="0 0 100 200" fill="none" stroke="#a0aec0" strokeWidth="0.8">
    <path d="M50 200 C50 160, 55 120, 58 80 C60 60, 55 40, 58 20"/>
    <path d="M58 80 C70 75, 80 65, 85 58 C78 68, 68 76, 58 80"/>
    <path d="M56 50 C44 42, 36 32, 30 24 C38 34, 46 44, 56 50"/>
  </svg>
  <div className="relative z-10 text-center px-8 max-w-xl">
    <h1 className="text-4xl md:text-6xl font-sans font-extralight text-[#4a5568] mb-6 tracking-wide">
      Japanese Fresh
    </h1>
    <p className="text-base text-[#b0b8c4] font-light leading-loose mb-16">
      the beauty of empty space
    </p>
    <button className="px-12 py-3 bg-transparent text-[#7a8a9e] font-light tracking-wide rounded-lg border border-[#d4d4cf]/40 hover:border-[#64b5f6]/40 hover:text-[#64b5f6] transition-all duration-500">
      Begin
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#d4d4cf]",
    "radius": "rounded-xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-[0_1px_3px_rgba(0,0,0,0.03)]",
    "lg": "shadow-[0_2px_6px_rgba(0,0,0,0.04)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_2px_8px_rgba(0,0,0,0.05)]",
    "focus": "focus:shadow-[0_0_0_2px_rgba(100,181,246,0.08)]",
    "colored": {
      "blue": "shadow-[0_1px_4px_rgba(100,181,246,0.1)]",
      "mint": "shadow-[0_1px_4px_rgba(152,216,200,0.1)]",
      "pink": "shadow-[0_1px_4px_rgba(255,183,197,0.1)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-500 ease-in-out",
    "active": "active:scale-[0.99]",
    "hoverScale": "hover:brightness-[1.02]",
    "hoverTranslate": "hover:-translate-y-px"
  },
  "typography": {
    "heading": "font-sans font-extralight text-[#4a5568] tracking-wide",
    "body": "font-sans font-light text-[#6b7280] leading-relaxed",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-3xl md:text-5xl lg:text-6xl",
      "h1": "text-2xl md:text-4xl",
      "h2": "text-xl md:text-2xl",
      "h3": "text-base md:text-lg",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-24 md:py-32 lg:py-40",
    "container": "px-8 md:px-12 lg:px-20",
    "card": "p-8 md:p-10",
    "gap": {
      "sm": "gap-4 md:gap-6",
      "md": "gap-8 md:gap-12",
      "lg": "gap-12 md:gap-20"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#fafaf8]",
      "secondary": "bg-white",
      "accent": [
        "bg-[#64b5f6]",
        "bg-[#98d8c8]",
        "bg-[#ffb7c5]",
        "bg-[#b8d4e3]"
      ]
    },
    "text": {
      "primary": "text-[#4a5568]",
      "secondary": "text-[#7a8a9e]",
      "muted": "text-[#b0b8c4]"
    },
    "button": {
      "primary": "bg-[#64b5f6]/90 text-white",
      "secondary": "bg-white text-[#7a8a9e] border-[#d4d4cf]",
      "danger": "bg-[#ffb7c5]/80 text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "rounded-sm",
      "border-2",
      "border-4",
      "font-bold",
      "font-black",
      "font-extrabold",
      "bg-[#0f0f1a]",
      "bg-black",
      "bg-[#1a1a1a]",
      "shadow-[0_0_",
      "text-[#ff006e]",
      "uppercase",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl"
    ],
    "patterns": [
      "^rounded-(?:none|sm)$",
      "^border-[2-9]$",
      "^font-(?:bold|black|extrabold|semibold)$",
      "^bg-(?:black|\\[#0)",
      "^uppercase$",
      "^shadow-(?:lg|xl|2xl)$"
    ],
    "reasons": {
      "rounded-none": "Japanese Fresh uses gentle curves inspired by natural forms, never sharp corners",
      "border-2": "Japanese Fresh uses only hairline borders (0.5-1px) for wabi-sabi delicacy",
      "font-bold": "Japanese Fresh uses light/extralight font weights to embody Ma and restraint",
      "bg-black": "Japanese Fresh uses warm off-white and natural tones only, darkness disrupts serenity",
      "uppercase": "Japanese Fresh avoids uppercase for a quieter, more contemplative reading experience",
      "shadow-lg": "Japanese Fresh avoids visible shadows; forms float in whitespace without weight"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-sans",
      "font-light",
      "border",
      "border-[#d4d4cf]/40",
      "transition-all",
      "duration-500",
      "ease-in-out"
    ],
    "card": [
      "bg-white",
      "rounded-xl",
      "border",
      "border-[#d4d4cf]/30"
    ],
    "input": [
      "border-b",
      "border-[#d4d4cf]",
      "bg-transparent",
      "font-sans",
      "font-light",
      "focus:outline-none",
      "focus:border-b-[#64b5f6]"
    ]
  }
}
```

## Component Recipes

```json
{
  "button": {
    "id": "button",
    "name": "Whisper Button",
    "nameZh": "低语按钮",
    "description": "Hairline border button with generous padding, barely-visible hover state, and slow meditative transition. Embodies Ma restraint -- the button exists through whitespace, not weight",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-light",
        "tracking-wide",
        "rounded-lg",
        "bg-transparent",
        "border border-[#d4d4cf]/40",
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
            "classes": "px-6 py-2 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-8 py-2.5 md:px-10 md:py-3 text-xs md:text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-10 py-3 md:px-12 md:py-3.5 text-sm md:text-base"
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
          "bg-[#64b5f6]/90 text-white",
          "border-[#64b5f6]/30"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-[#7a8a9e]",
          "border-[#d4d4cf]/40"
        ]
      },
      "mint": {
        "id": "mint",
        "label": "Mint",
        "labelZh": "薄荷",
        "classes": [
          "bg-transparent text-[#98d8c8]",
          "border-[#98d8c8]/30"
        ]
      },
      "whisper": {
        "id": "whisper",
        "label": "Whisper",
        "labelZh": "低语",
        "classes": [
          "bg-transparent text-[#b0b8c4]",
          "border-[#d4d4cf]/20"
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
        "default": "Explore",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#64b5f6]/40",
        "hover:text-[#64b5f6]"
      ],
      "active": [
        "active:scale-[0.99]"
      ],
      "disabled": [
        "opacity-30 cursor-not-allowed"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Breath Card",
    "nameZh": "呼吸卡片",
    "description": "Card with 0.5px warm gray hairline border, massive inner whitespace (p-10+), no shadows, and optional botanical SVG accent. Elements float in whitespace by their own presence",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "rounded-xl",
        "border border-[#d4d4cf]/30",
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
            "classes": "p-6 md:p-8"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-8 md:p-10"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-10 md:p-12"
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
        "trueClasses": "hover:-translate-y-px cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "mint": {
        "id": "mint",
        "label": "Mint",
        "labelZh": "薄荷",
        "classes": [
          "border-[#98d8c8]/25"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "border-[#ffb7c5]/25"
        ]
      },
      "sky": {
        "id": "sky",
        "label": "Sky",
        "labelZh": "天蓝",
        "classes": [
          "border-[#64b5f6]/20"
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
        "default": "Gentle and simple, like morning light through paper screens",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#d4d4cf]/50"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Bottom-line Input",
    "nameZh": "底线输入框",
    "description": "Input with bottom border only, floating label style, transparent background, and ultra-subtle focus state. No surrounding frame -- the underline alone defines the field",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "pb-2 pt-0",
        "bg-transparent",
        "border-0 border-b border-[#d4d4cf]",
        "rounded-xl",
        "text-[#4a5568]",
        "placeholder:text-[#b0b8c4]/60",
        "font-sans font-light",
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
            "classes": "text-xs pb-1.5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "text-xs md:text-sm pb-2"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "text-sm md:text-base pb-2.5"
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
      "mint": {
        "id": "mint",
        "label": "Mint",
        "labelZh": "薄荷",
        "classes": [
          "border-b-[#98d8c8]/60"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "border-b-[#ffb7c5]/60"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": " ",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-b-[#64b5f6]"
      ],
      "disabled": [
        "opacity-30 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 静谧日记

极致留白的个人日记页面

```
Use Japanese Fresh style to create a personal journal page:
1. Background: rice-white (#fafaf8) with subtle linen texture
2. Extreme whitespace between all sections (py-32+)
3. Hairline borders only (0.5px warm gray)
4. One delicate botanical line drawing SVG accent
5. Bottom-line inputs, no shadows, font-extralight throughout
```

### SaaS 着陆页

生成 日系清新风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Japanese Fresh style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 日系清新风风格的作品集页面

```
Create a portfolio showcase page using Japanese Fresh style with project grid, about section, contact form, and consistent visual language.
```

