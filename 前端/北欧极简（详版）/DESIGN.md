# 北欧极简风 (Scandinavian Minimalism)

**Slug**: `scandinavian`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 北欧, 斯堪的纳维亚, Hygge, 木质, 自然, 温暖, 留白, 舒适, minimal, clean

---

## 简介

源自北欧的温暖极简设计，强调自然材质、舒适留白、木质色调和Hygge生活美学，营造宁静温馨的视觉体验。

## 设计理念

北欧极简风（Scandinavian Minimalism）源自丹麦、瑞典、挪威、芬兰等北欧国家的设计传统。

核心理念：
- 少即是多：每个元素都有存在的理由
- 自然连接：使用木材、亚麻等自然材质的色调
- Hygge 精神：营造温馨、舒适、幸福的氛围
- 功能之美：实用性与美感的完美平衡
- 光的崇拜：大量留白模拟北欧的自然光线

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#3d3d3d`
- **次色 (Secondary)**: `#f5f0eb`
- **强调色 (Accent)**:
  - Accent 1: `#5a7a6b`
  - Accent 2: `#7ba0b8`
  - Accent 3: `#c9a88c`
  - Accent 4: `#607683`

## ✅ 应该做的 (Do's)

- 使用温暖的灰白色背景 bg-[#f5f0eb]
- 选择自然木质色系 text-[#a89279]
- 大量留白创造呼吸感 py-28 px-6
- 使用细腻的字重 font-extralight font-light
- 极简的边框和分隔 border-[#d4cdc5]/40
- 平滑缓慢的过渡动画 transition-colors duration-500
- 交互以亮度和色温微调为主，模拟羊毛和木材的温润触感
- 悬停提示优先使用边框或背景的细微变化，避免强阴影和明显位移
- 次级文本在 hover 时缓慢提亮，强化排版呼吸感

## ❌ 不应该做的 (Don'ts)

- 禁止使用高饱和度的鲜艳色彩
- 禁止使用粗重的边框和阴影
- 禁止密集排列元素，保持充分留白
- 禁止使用装饰性字体或过大字号
- 禁止弹跳、回弹或快速 scale 动效
- 禁止使用强烈按压反馈（active 仅允许细微明暗变化）

## AI 开发规则

```
You are designing in Scandinavian Minimalism style.
- Use warm neutral tones: birch white #f5f0eb, charcoal #3d3d3d, wool gray #d4cdc5
- Accent with natural colors: pine green #5a7a6b, fjord blue #7ba0b8
- Font weights: extralight and light only
- Generous whitespace and breathing room
- Subtle borders and transitions
- No bright colors, no heavy shadows
- Lowercase text for a calm, approachable feel

## 绝对禁止

- 禁止使用高饱和度的鲜艳色彩
- 禁止使用粗重的边框和阴影
- 禁止密集排列元素，保持充分留白
- 禁止使用装饰性字体或过大字号
- 禁止弹跳、回弹或快速 scale 动效
- 禁止使用强烈按压反馈（active 仅允许细微明暗变化）

## 必须遵守

- 使用温暖的灰白色背景 bg-[#f5f0eb]
- 选择自然木质色系 text-[#a89279]
- 大量留白创造呼吸感 py-28 px-6
- 使用细腻的字重 font-extralight font-light
- 极简的边框和分隔 border-[#d4cdc5]/40
- 平滑缓慢的过渡动画 transition-colors duration-500
- 交互以亮度和色温微调为主，模拟羊毛和木材的温润触感
- 悬停提示优先使用边框或背景的细微变化，避免强阴影和明显位移
- 次级文本在 hover 时缓慢提亮，强化排版呼吸感

## Animation & Interaction Rules

- Warm Texture: 动效应传达天然材质触感，优先亮度/色温微调，避免弹跳与缩放。
- Morning Fog: 过渡建议使用 duration-700 + ease-in-out，像晨雾散去般缓慢显现。
- Silent Elevation: hover 提示优先边框和底色细微变化，阴影保持极轻或省略。
- No Impact: active 状态仅做轻微明暗反馈，不做明显形变。
```

## 全局 CSS

```css
/* Scandinavian Minimalism */
:root {
  --scandinavian-bg: #f5f0eb;
  --scandinavian-text: #3d3d3d;
  --scandinavian-muted: #a89279;
  --scandinavian-accent: #5a7a6b;
  --scandinavian-border: #d4cdc5;
}
@keyframes scandinavian-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes scandinavian-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.scandinavian-card {
  position: relative;
  overflow: hidden;
}

.scandinavian-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(61, 61, 61, 0.05), transparent);
  pointer-events: none;
}

.scandinavian-card:hover::before {
  opacity: 1;
}

.scandinavian-gradient {
  background: linear-gradient(135deg, #3d3d3d, #5a7a6b);
}

.scandinavian-gradient-text {
  background: linear-gradient(135deg, #3d3d3d, #5a7a6b);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.scandinavian-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(61, 61, 61, 0.08);
}

.scandinavian-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.scandinavian-animate-in {
  animation: scandinavian-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

北欧极简风按钮，含蓄优雅

```jsx
<button className="
  px-10 py-3.5
  bg-[#3d3d3d] text-[#f5f0eb]
  font-light text-sm tracking-wide
  rounded-sm
  hover:bg-[#5a7a6b]
  hover:brightness-95
  active:bg-[#4a6358]
  transition-all duration-700 ease-in-out
">
  explore
</button>
```

### 卡片

北欧极简风卡片，自然简约

```jsx
<div className="
  group p-10
  bg-white/60
  rounded-sm
  border border-[#d4cdc5]/30
  hover:border-[#d4cdc5]/80
  hover:bg-[#fcfaf8]
  transition-all duration-700 ease-in-out
">
  <h3 className="text-xl font-light text-[#3d3d3d] mb-4 tracking-wide group-hover:text-[#5a7a6b] transition-colors duration-700">
    Hygge Moment
  </h3>
  <p className="text-sm font-light text-[#a89279] leading-relaxed group-hover:text-[#8a7660] transition-colors duration-700">
    Embracing the quiet comfort of simple things with balanced light, texture, and breath.
  </p>
</div>
```

### 输入框

北欧极简风输入框，底部边框

```jsx
<input
  type="text"
  placeholder="Your name"
  className="
    w-full px-4 py-2.5
    bg-transparent
    border-b border-[#d4cdc5]
    text-[#3d3d3d]
    placeholder-[#d4cdc5]
    focus:outline-none focus:border-[#5a7a6b]
    transition-colors
  "
/>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#d4cdc5]/40",
    "radius": "rounded-sm",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "hover:shadow-md",
    "focus": "focus:ring-2 focus:ring-[#5a7a6b]/30",
    "colored": {
      "green": "shadow-[0_4px_14px_rgba(90,122,107,0.15)]",
      "blue": "shadow-[0_4px_14px_rgba(123,160,184,0.15)]"
    }
  },
  "interaction": {
    "transition": "transition-colors duration-500",
    "active": "active:scale-[0.98]"
  },
  "typography": {
    "heading": "font-light tracking-wide",
    "body": "font-light",
    "mono": "font-mono font-light",
    "sizes": {
      "hero": "text-3xl md:text-5xl lg:text-7xl",
      "h1": "text-2xl md:text-4xl",
      "h2": "text-xl md:text-3xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-20 md:py-28 lg:py-36",
    "container": "px-6 md:px-12 lg:px-20",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-4",
      "md": "gap-8",
      "lg": "gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f5f0eb]",
      "secondary": "bg-white/60",
      "accent": [
        "bg-[#5a7a6b]/10",
        "bg-[#7ba0b8]/10",
        "bg-[#c9a88c]/10"
      ]
    },
    "text": {
      "primary": "text-[#3d3d3d]",
      "secondary": "text-[#a89279]",
      "muted": "text-[#d4cdc5]"
    },
    "button": {
      "primary": "bg-[#3d3d3d] text-[#f5f0eb]",
      "secondary": "bg-transparent border border-[#d4cdc5] text-[#3d3d3d]",
      "danger": "bg-[#c17767] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "bg-black",
      "bg-gray-900",
      "bg-slate-900",
      "font-black",
      "font-extrabold",
      "font-bold",
      "border-4",
      "border-[3px]",
      "border-[4px]",
      "shadow-[4px_4px",
      "shadow-[8px_8px",
      "rounded-none",
      "rounded-3xl",
      "rounded-full",
      "text-5xl",
      "text-6xl",
      "text-7xl",
      "text-8xl"
    ],
    "patterns": [
      "^bg-(?:black|gray-9|slate-9)",
      "^font-(?:black|extrabold|bold)$",
      "^border-(?:[3-9]|\\d{2})",
      "^shadow-\\[\\d+px_\\d+px_0"
    ],
    "reasons": {
      "bg-black": "Scandinavian style uses warm neutral backgrounds, not pure black",
      "font-black": "Only light and extralight font weights allowed for calm aesthetic",
      "border-4": "Borders must be subtle and thin",
      "rounded-none": "Use rounded-sm for gentle softness"
    }
  },
  "required": {
    "button": [
      "transition-all",
      "duration-200"
    ],
    "card": [
      "rounded-lg",
      "transition-all"
    ],
    "input": [
      "bg-white",
      "focus:outline-none",
      "focus:border-[#5a7a6b]",
      "focus:ring-1",
      "focus:ring-[#5a7a6b]/20"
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
    "description": "Clean, warm button with natural tones, rounded corners and hygge comfort",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-medium",
        "rounded-lg",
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
            "classes": "px-4 py-2 text-sm"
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
          "bg-[#5a7a6b] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#f5f0eb] text-[#3d3d3d] border border-[#d4ccc4]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#5a7a6b] border border-[#5a7a6b]"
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
        "default": "Continue",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:opacity-90",
        "hover:shadow-sm"
      ],
      "active": [
        "active:scale-[0.98]"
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
    "description": "Warm beige card with soft borders, natural tones and minimalist hygge feel",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0eb]",
        "border border-[#e0d8cf]",
        "rounded-lg",
        "overflow-hidden",
        "transition-all duration-200"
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
          "shadow-sm"
        ]
      },
      "white": {
        "id": "white",
        "label": "White",
        "labelZh": "白色",
        "classes": [
          "bg-white",
          "border-[#e8e2da]"
        ]
      },
      "sage": {
        "id": "sage",
        "label": "Sage",
        "labelZh": "鼠尾草",
        "classes": [
          "bg-[#5a7a6b]/5",
          "border-[#5a7a6b]/20"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Simple Living",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Less is more, warmth is everything",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-md",
        "hover:border-[#d4ccc4]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Clean input with warm background, soft border and natural feel",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white",
        "border border-[#d4ccc4]",
        "rounded-lg",
        "text-[#3d3d3d]",
        "placeholder:text-[#a09888]",
        "focus:outline-none",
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
            "classes": "px-5 py-3.5 text-lg"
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
      "beige": {
        "id": "beige",
        "label": "Beige",
        "labelZh": "米色",
        "classes": [
          "bg-[#f5f0eb]",
          "border-[#e0d8cf]"
        ]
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
        "focus:border-[#5a7a6b]",
        "focus:ring-1 focus:ring-[#5a7a6b]/20"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed bg-[#f5f0eb]"
      ]
    }
  }
}
```

## 示例提示词

### SaaS 着陆页

生成 北欧极简风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Scandinavian Minimalism style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 北欧极简风风格的作品集页面

```
Create a portfolio showcase page using Scandinavian Minimalism style with project grid, about section, contact form, and consistent visual language.
```

