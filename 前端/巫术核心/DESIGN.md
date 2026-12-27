# 巫术核心 (Witchcore)

**Slug**: `witchcore`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 巫术, 神秘, 塔罗, 月相, 水晶, 符文, 暗黑, expressive, bold, vibrant

---

## 简介

神秘学美学风格，塔罗牌、月相符号、水晶与草药元素。深紫色调搭配金色神秘符文，暗色背景上闪烁的星尘效果。

## 设计理念

Witchcore（巫术核心）设计灵感源自神秘学、塔罗牌与自然魔法传统，通过深邃的暗紫色调与闪烁的金色符文，构建一个充满仪式感与神秘力量的视觉世界。

核心理念：
- 神秘氛围：以深紫与午夜黑为基底，营造幽暗而深邃的空间感
- 符文装饰：金色符文与月相符号作为核心装饰元素，赋予界面仪式感
- 星尘质感：背景中散布微光粒子效果，如同星空中的尘埃闪烁
- 自然魔法：草药绿与紫水晶色作为辅助色，连接自然与超自然的桥梁

设计语言融合了中世纪炼金术手稿、维多利亚时期占卜美学与现代暗色界面设计。每一个交互元素都应如同施展咒语般具有仪式感——按钮如同激活符文，卡片如同翻开塔罗牌，输入框如同铭刻预言。

适合场景：神秘学应用、塔罗占卜平台、水晶疗愈商店、暗黑美学博客、独立游戏界面。

## 配色方案

- **主色 (Primary)**: `#4a1942`
- **次色 (Secondary)**: `#0d0b14`
- **强调色 (Accent)**:
  - Accent 1: `#c9a74e`
  - Accent 2: `#7b68ae`
  - Accent 3: `#3d8b6e`
  - Accent 4: `#6bc15e`

## ✅ 应该做的 (Do's)

- 背景使用深紫至午夜黑渐变 bg-gradient-to-b from-[#4a1942] to-[#0d0b14]
- 金色符文文字 text-[#c9a74e] 搭配微光效果 [text-shadow:0_0_8px_rgba(201,167,78,0.4)]
- 边框使用金色半透明 border border-[#c9a74e]/30 hover:border-[#c9a74e]/60
- 卡片背景使用 bg-[#0d0b14]/80 backdrop-blur-sm 营造朦胧感
- 星尘背景效果使用 radial-gradient 微光点缀
- 使用衬线字体 font-serif 搭配 tracking-wider 增加仪式感
- 交互元素悬停时增强金色光芒 hover:shadow-[0_0_20px_rgba(201,167,78,0.3)]
- 使用紫水晶色 text-[#7b68ae] 作为次要信息色

## ❌ 不应该做的 (Don'ts)

- 禁止使用明亮白色或浅灰色背景
- 禁止使用高饱和度的霓虹色（如 cyan、lime）
- 禁止使用圆润可爱的设计元素（如 rounded-full 按钮）
- 禁止使用现代无衬线字体作为主标题
- 禁止使用欢快明亮的渐变（如粉蓝、粉紫渐变）
- 禁止使用扁平化设计语言，所有元素需有层次与深度

## AI 开发规则

```
风格：Witchcore
类型：神秘学氛围的界面

## 必须遵守

- 背景使用深紫至午夜黑渐变 bg-gradient-to-b from-[#4a1942] to-[#0d0b14]
- 金色符文文字 text-[#c9a74e] 搭配微光效果 [text-shadow:0_0_8px_rgba(201,167,78,0.4)]
- 边框使用金色半透明 border border-[#c9a74e]/30 hover:border-[#c9a74e]/60
- 卡片背景使用 bg-[#0d0b14]/80 backdrop-blur-sm 营造朦胧感
- 星尘背景效果使用 radial-gradient 微光点缀
- 使用衬线字体 font-serif 搭配 tracking-wider 增加仪式感
- 交互元素悬停时增强金色光芒 hover:shadow-[0_0_20px_rgba(201,167,78,0.3)]
- 使用紫水晶色 text-[#7b68ae] 作为次要信息色

## 绝对禁止

- 禁止使用明亮白色或浅灰色背景
- 禁止使用高饱和度的霓虹色（如 cyan、lime）
- 禁止使用圆润可爱的设计元素（如 rounded-full 按钮）
- 禁止使用现代无衬线字体作为主标题
- 禁止使用欢快明亮的渐变（如粉蓝、粉紫渐变）
- 禁止使用扁平化设计语言，所有元素需有层次与深度

## 配色规则
- 主色：神秘紫（#4a1942）
- 次色：午夜黑（#0d0b14）
- 金色符文：#c9a74e
- 紫水晶色：#7b68ae
- 草本绿：#3d8b6e

## 特殊效果
- 星尘粒子叠层
- 符文辉光脉冲动画
- 以月相符号作为装饰元素
- 用径向渐变表现神秘光源

## 动画与交互规则
- 仪式悬浮：卡片和主要元素绝不能快速弹跳。使用极缓慢的上浮效果（hover:-translate-y-2），并设置 duration-1000 ease-in-out。营造仪式般的悬浮感，而不是弹簧感。
- 神秘辉光：悬停时，金色符文辉光（text-shadow 或使用 #c9a74e 的 box-shadow）必须扩散并脉动，仿佛注入了魔力。标题应使用 drop-shadow CSS filter 增强文字辉光。
- 暗影吞没：在深色背景（#0d0b14）上，悬停时应扩展深紫色/紫水晶色外部光晕，模拟暗物质或神秘雾气蔓延。
- 护符按压：在 :active 状态取消光晕，加入深邃的内阴影（active:shadow-[inset_0_0_20px_rgba(0,0,0,0.8)])，并轻微向下位移（active:translate-y-1），模拟按压沉重的护符或仪式物件。
```

## 全局 CSS

```css
/* Witchcore Global Styles */
@layer base {
  body {
    @apply bg-[#0d0b14] text-[#c9a74e]/80 antialiased;
    font-family: Georgia, 'Times New Roman', serif;
  }

  h1, h2, h3 {
    text-shadow: 0 0 12px rgba(201, 167, 78, 0.3);
  }

  ::selection {
    @apply bg-[#4a1942] text-[#c9a74e];
  }
}

/* Stardust background */
.witchcore-stardust {
  background-image:
    radial-gradient(1px 1px at 10% 20%, rgba(201, 167, 78, 0.3), transparent),
    radial-gradient(1px 1px at 30% 60%, rgba(123, 104, 174, 0.2), transparent),
    radial-gradient(1px 1px at 70% 40%, rgba(201, 167, 78, 0.2), transparent),
    radial-gradient(1px 1px at 90% 80%, rgba(61, 139, 110, 0.2), transparent);
}

@keyframes rune-pulse {
  0%, 100% { opacity: 1; text-shadow: 0 0 8px rgba(201, 167, 78, 0.4); }
  50% { opacity: 0.8; text-shadow: 0 0 16px rgba(201, 167, 78, 0.6); }
}
/* Witchcore Design Tokens */
:root {
  --witchcore-primary: #4a1942;
  --witchcore-secondary: #0d0b14;
  --witchcore-accent: #c9a74e;
  --witchcore-glow: rgba(74, 25, 66, 0.3);
}

.witchcore-card {
  position: relative;
  overflow: hidden;
}

.witchcore-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(74, 25, 66, 0.05), transparent);
  pointer-events: none;
}

.witchcore-card:hover::before {
  opacity: 1;
}

.witchcore-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(74, 25, 66, 0.08);
}

.witchcore-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.witchcore-animate-in {
  animation: witchcore-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

巫术核心风格的符文按钮

```jsx
// Rune Primary
<button className="px-10 py-3 bg-[#4a1942] border border-[#c9a74e]/50 text-[#c9a74e] font-serif uppercase tracking-[0.3em] shadow-[0_0_15px_rgba(201,167,78,0.2)] hover:shadow-[0_0_30px_rgba(201,167,78,0.6),inset_0_0_10px_rgba(201,167,78,0.2)] hover:border-[#c9a74e] hover:bg-[#5a1e50] active:shadow-[inset_0_0_20px_rgba(0,0,0,0.8)] active:translate-y-1 transition-all duration-700 ease-in-out">
  Invoke
</button>

// Rune Filled
<button className="px-8 py-3 bg-[#c9a74e] text-[#0d0b14] font-serif font-bold uppercase tracking-widest shadow-[0_0_20px_rgba(201,167,78,0.4)] hover:shadow-[0_0_30px_rgba(201,167,78,0.6)] transition-all duration-500">
  Activate
</button>

// Amethyst Variant
<button className="px-8 py-3 bg-transparent border border-[#7b68ae]/50 text-[#7b68ae] font-serif uppercase tracking-widest shadow-[0_0_15px_rgba(123,104,174,0.2)] hover:shadow-[0_0_25px_rgba(123,104,174,0.4)] hover:border-[#7b68ae] transition-all duration-500">
  Divine
</button>
```

### 卡片

巫术核心风格的塔罗卡片

```jsx
<div className="group p-10 bg-[#0d0b14]/95 border border-[#c9a74e]/30 shadow-[0_4px_20px_rgba(13,11,20,0.9)] hover:shadow-[0_0_40px_rgba(123,104,174,0.3)] hover:-translate-y-2 hover:border-[#c9a74e]/60 transition-all duration-1000 ease-in-out cursor-default relative overflow-hidden">
  <div className="absolute inset-0 bg-[radial-gradient(ellipse_at_top_right,rgba(123,104,174,0.1),transparent_50%)] opacity-50 group-hover:opacity-100 group-hover:scale-110 transition-all duration-1000" />
  <div className="relative z-10 flex flex-col items-center text-center">
    <div className="w-2 h-2 bg-[#c9a74e] rotate-45 shadow-[0_0_10px_rgba(201,167,78,0.8)] mb-6 group-hover:scale-150 group-hover:shadow-[0_0_20px_rgba(201,167,78,1)] transition-all duration-700" />
    <h3 className="text-[#c9a74e] font-serif text-2xl tracking-[0.2em] mb-4 uppercase group-hover:drop-shadow-[0_0_8px_rgba(201,167,78,0.5)] transition-all duration-700" style={{textShadow: "0 0 10px rgba(201,167,78,0.3)"}}>
      Lunar Divination
    </h3>
    <p className="text-[#7b68ae]/80 font-serif leading-relaxed group-hover:text-[#7b68ae] transition-colors duration-700">
      The veils between worlds grow thin under the waning crescent.
    </p>
  </div>
</div>
```

### 输入框

巫术核心风格的铭文输入框

```jsx
<div className="space-y-2">
  <label className="block text-[#c9a74e]/70 font-serif text-xs uppercase tracking-[0.2em]">Inscription</label>
  <div className="relative">
    <input
      type="text"
      className="w-full px-6 py-4 bg-[#0d0b14]/80 border border-[#c9a74e]/20 text-[#c9a74e] font-serif placeholder-[#c9a74e]/20 focus:outline-none focus:border-[#c9a74e]/60 focus:shadow-[0_0_15px_rgba(201,167,78,0.15)] transition-all duration-500"
      placeholder="Speak your truth..."
    />
    <div className="absolute right-4 top-1/2 -translate-y-1/2 text-[#c9a74e]/30 font-serif text-sm">&#9790;</div>
  </div>
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#c9a74e]/30",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_2px_8px_rgba(13,11,20,0.6)]",
    "md": "shadow-[0_4px_16px_rgba(13,11,20,0.7)]",
    "lg": "shadow-[0_8px_30px_rgba(13,11,20,0.8)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_0_25px_rgba(201,167,78,0.2)]",
    "focus": "focus:shadow-[0_0_15px_rgba(201,167,78,0.15)]",
    "colored": {
      "gold": "shadow-[0_0_20px_rgba(201,167,78,0.3)]",
      "amethyst": "shadow-[0_0_20px_rgba(123,104,174,0.3)]",
      "herb": "shadow-[0_0_20px_rgba(61,139,110,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-500 ease-in-out",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-[1.01]"
  },
  "typography": {
    "heading": "font-serif tracking-wider uppercase",
    "body": "font-serif",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl lg:text-8xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-16 md:py-24",
    "container": "px-4 md:px-8",
    "card": "p-8",
    "gap": {
      "sm": "gap-4",
      "md": "gap-6",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#0d0b14]",
      "secondary": "bg-[#4a1942]",
      "accent": [
        "bg-[#c9a74e]",
        "bg-[#7b68ae]",
        "bg-[#3d8b6e]"
      ]
    },
    "text": {
      "primary": "text-[#c9a74e]",
      "secondary": "text-[#7b68ae]",
      "muted": "text-[#c9a74e]/50"
    },
    "button": {
      "primary": "bg-[#4a1942] text-[#c9a74e] border border-[#c9a74e]/50",
      "secondary": "bg-transparent text-[#7b68ae] border border-[#7b68ae]/50",
      "danger": "bg-[#8b1a1a] text-[#c9a74e]"
    }
  },
  "forbidden": {
    "classes": [
      "bg-white",
      "bg-gray-50",
      "bg-gray-100",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "rounded-full",
      "rounded-2xl",
      "rounded-3xl",
      "text-cyan-",
      "text-lime-",
      "text-pink-",
      "bg-cyan-",
      "bg-lime-"
    ],
    "patterns": [
      "^bg-(?:white|gray-[1-3])",
      "^shadow-(?!\\[|none)",
      "^rounded-(?:full|2xl|3xl)",
      "^text-(?:cyan|lime|pink)-",
      "^bg-(?:cyan|lime|pink)-"
    ],
    "reasons": {
      "bg-white": "Witchcore uses dark backgrounds only",
      "shadow-md": "Use glowing shadows: shadow-[0_0_20px_rgba(201,167,78,0.3)]",
      "rounded-full": "Witchcore uses sharp edges, not rounded shapes",
      "text-cyan-": "Use gold (#c9a74e) or amethyst (#7b68ae) instead of neon colors"
    }
  },
  "required": {
    "button": [
      "font-serif",
      "tracking-wide",
      "transition-all",
      "duration-300"
    ],
    "card": [
      "bg-[#0d0b14]",
      "border",
      "border-[#4a1942]/60"
    ],
    "input": [
      "bg-[#0d0b14]",
      "border",
      "border-[#4a1942]/50",
      "text-[#c9a74e]/90",
      "font-serif",
      "focus:border-[#c9a74e]/70",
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
    "description": "Mystical button with gold accents and deep purple tones",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "font-semibold",
        "tracking-wide",
        "rounded-sm",
        "border",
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
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-7 py-3.5 text-lg"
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
          "bg-[#4a1942] text-[#c9a74e]",
          "border-[#c9a74e]/50",
          "shadow-[0_0_12px_rgba(201,167,78,0.3)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#0d0b14] text-[#7b68ae]",
          "border-[#7b68ae]/40",
          "shadow-[0_0_10px_rgba(123,104,174,0.2)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#c9a74e]",
          "border-[#c9a74e]/60"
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
        "default": "Enchant",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_24px_rgba(201,167,78,0.5)]",
        "hover:scale-105",
        "hover:border-[#c9a74e]"
      ],
      "active": [
        "active:scale-[0.97]"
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
    "description": "Dark gothic card with mystical border glow and elegant serif typography",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#0d0b14]",
        "border border-[#4a1942]/60",
        "rounded-sm",
        "font-serif",
        "text-[#c9a74e]/90",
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
            "classes": "p-3"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5"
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
          "shadow-[0_0_15px_rgba(74,25,66,0.4)]"
        ]
      },
      "golden": {
        "id": "golden",
        "label": "Golden",
        "labelZh": "金色",
        "classes": [
          "border-[#c9a74e]/40",
          "shadow-[0_0_15px_rgba(201,167,78,0.2)]"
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
        "hover:shadow-[0_0_25px_rgba(74,25,66,0.6)]",
        "hover:border-[#4a1942]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark mystical input with gold focus glow and serif font",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#0d0b14]",
        "border border-[#4a1942]/50",
        "rounded-sm",
        "font-serif",
        "text-[#c9a74e]/90",
        "placeholder:text-[#7b68ae]/40",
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
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2.5"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3.5 text-lg"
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
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "golden": {
        "id": "golden",
        "label": "Golden",
        "labelZh": "金色",
        "classes": [
          "border-[#c9a74e]/30",
          "text-[#c9a74e]",
          "placeholder:text-[#c9a74e]/30"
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
        "focus:border-[#c9a74e]/70",
        "focus:shadow-[0_0_12px_rgba(201,167,78,0.3)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 塔罗占卜界面

巫术核心风格的塔罗占卜应用

```
Create a tarot reading interface using Witchcore style:
- Dark midnight background with stardust particles
- Gold rune decorative borders
- Tarot card layout with flip animation
- Moon phase indicator at the top
- Serif typography with mystical glow
- Amethyst accent for secondary information
```

### SaaS 着陆页

生成 巫术核心风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Witchcore style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 巫术核心风格的作品集页面

```
Create a portfolio showcase page using Witchcore style with project grid, about section, contact form, and consistent visual language.
```

