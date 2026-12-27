# 奢品零售 (Luxury Retail)

**Slug**: `luxury-retail`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 奢侈品, 高端, 品牌, 零售, 大留白, 衬线, modern, contemporary, sleek, 现代

---

## 简介

高端零售与奢侈品牌风格，大面积留白搭配衬线字体，金色与大理石质感传递尊贵感。

## 设计理念

Luxury Retail 的设计哲学源自高端时装与珠宝零售。

核心理念：
- 克制即尊贵：越少的元素越能传递高端感，留白是最昂贵的设计语言
- 衬线权威感：使用衬线字体建立品牌的历史感和工艺传承
- 金色点缀：金色仅作为点缀色出现在关键交互和分隔线上
- 触感质地：通过微妙的纹理和渐变暗示材质的精致

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#faf9f6`
- **次色 (Secondary)**: `#1a1a1a`
- **强调色 (Accent)**:
  - Accent 1: `#c9a96e`
  - Accent 2: `#8b7355`
  - Accent 3: `#e8e0d4`
  - Accent 4: `#2c2c2c`

## ✅ 应该做的 (Do's)

- 使用暖白背景 bg-[#faf9f6] 而非纯白
- 标题使用衬线字体 font-serif text-[#1a1a1a]
- 金色点缀仅限边框、分隔线和图标：border-[#c9a96e] 或 text-[#c9a96e]
- 产品图片使用大面积展示，至少 aspect-[3/4]
- 按钮使用细边框样式 border border-[#1a1a1a] bg-transparent hover:bg-[#1a1a1a] hover:text-white
- 正文使用 tracking-wide 和 leading-relaxed 增加优雅感
- 使用 1px 分隔线 border-[#e8e0d4] 代替粗分割

## ❌ 不应该做的 (Don'ts)

- 禁止使用饱和度高的彩色（破坏高端感）
- 禁止使用无衬线粗体作为主标题
- 禁止使用圆角超过 rounded-sm（奢品倾向直角或微圆角）
- 禁止大面积使用金色（金色只能是点缀）
- 禁止使用表情符号或卡通图形
- 禁止使用小尺寸产品图（奢品图片必须大而清晰）

## AI 开发规则

```
你是奢侈品零售设计专家。

## 绝对禁止

- 禁止使用饱和度高的彩色（破坏高端感）
- 禁止使用无衬线粗体作为主标题
- 禁止使用圆角超过 rounded-sm（奢品倾向直角或微圆角）
- 禁止大面积使用金色（金色只能是点缀）
- 禁止使用表情符号或卡通图形
- 禁止使用小尺寸产品图（奢品图片必须大而清晰）

## 必须遵守

- 使用暖白背景 bg-[#faf9f6] 而非纯白
- 标题使用衬线字体 font-serif text-[#1a1a1a]
- 金色点缀仅限边框、分隔线和图标：border-[#c9a96e] 或 text-[#c9a96e]
- 产品图片使用大面积展示，至少 aspect-[3/4]
- 按钮使用细边框样式 border border-[#1a1a1a] bg-transparent hover:bg-[#1a1a1a] hover:text-white
- 正文使用 tracking-wide 和 leading-relaxed 增加优雅感
- 使用 1px 分隔线 border-[#e8e0d4] 代替粗分割

## 绝对规则
- 标题必须使用衬线字体
- 背景必须使用暖白色 #faf9f6，不能用纯白
- 金色 #c9a96e 只能作为强调色，用于边框、分隔线和少量文字
- 产品图片必须足够大（至少使用 aspect-[3/4]）
- 按钮必须使用描边样式，不能填充；hover 时反转为实心样式
- 所有文字都应采用宽松的字距和行距

## 响应式布局
- 移动端：全宽 Hero，产品卡片纵向排列
- 桌面：2-3 列编辑式网格

## 布局与间距
- 区块内边距：py-16 md:py-24
- 卡片内边距：p-6 md:p-8
- 卡片间距：gap-6 md:gap-8
- 内容最大宽度：max-w-6xl mx-auto

## 响应式设计
- 采用移动优先方式，并使用 Tailwind 断点
- 元素在移动端纵向排列（flex-col），在桌面端横向排列（md:flex-row）
- 移动端缩小标题字号：text-3xl md:text-5xl
- 交互目标应适合触控，最小尺寸为 44px

## 生成后自检
生成代码后，检查以下事项：
1. 所有可交互元素都有 hover/focus/active 状态
2. 颜色对比度符合 WCAG 2.1 AA（文字对比度为 4.5:1）
3. 布局能适配不同断点
4. 字体层级清楚（h1 > h2 > h3 > body）
5. 间距统一遵循既定尺度
6. 所有动画都遵循 prefers-reduced-motion
```

## 全局 CSS

```css
.luxury-divider {
  height: 1px;
  background: linear-gradient(to right, transparent, #c9a96e, transparent);
  margin: 2rem 0;
}
/* Luxury Retail Design Tokens */
:root {
  --luxury-retail-primary: #faf9f6;
  --luxury-retail-secondary: #1a1a1a;
  --luxury-retail-accent: #c9a96e;
  --luxury-retail-glow: rgba(250, 249, 246, 0.3);
}

@keyframes luxury-retail-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes luxury-retail-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.luxury-retail-card {
  position: relative;
  overflow: hidden;
}

.luxury-retail-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(250, 249, 246, 0.05), transparent);
  pointer-events: none;
}

.luxury-retail-card:hover::before {
  opacity: 1;
}

.luxury-retail-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(250, 249, 246, 0.08);
}

.luxury-retail-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.luxury-retail-animate-in {
  animation: luxury-retail-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 奢品按钮

细边框反转按钮，传递克制与精致

```jsx
<button className="px-8 py-3 border border-[#1a1a1a] text-[#1a1a1a] text-xs tracking-[0.2em] uppercase font-light hover:bg-[#1a1a1a] hover:text-[#faf9f6] transition-all duration-300">Discover</button>
```

### 产品展示

大图产品卡，极简信息层级

```jsx
<div className="group">
  <div className="aspect-[3/4] bg-[#f0ece4] overflow-hidden mb-4">
    <div className="w-full h-full bg-gradient-to-b from-[#e8e0d4] to-[#d8cfc0] group-hover:scale-[1.02] transition-transform duration-500" />
  </div>
  <p className="text-xs tracking-[0.15em] uppercase text-[#8b7355] mb-1">Collection</p>
  <h3 className="font-serif text-lg text-[#1a1a1a] mb-1">Signature Piece</h3>
  <p className="text-sm text-[#8b7355]">$1,280</p>
</div>
```

### 咨询输入

底部细线输入框

```jsx
<input type="text" placeholder="Your email" className="w-full py-3 bg-transparent border-b border-[#c9a96e] text-sm text-[#1a1a1a] placeholder:text-[#8b7355] focus:outline-none focus:border-[#1a1a1a] transition-colors tracking-wide" />
```

### 品牌导航

居中 logo 高端导航

```jsx
<nav className="flex items-center justify-between px-8 py-6 bg-[#faf9f6] border-b border-[#e8e0d4]">
  <div className="flex gap-8 text-xs tracking-[0.2em] uppercase text-[#8b7355]">
    <span className="hover:text-[#1a1a1a] transition-colors cursor-pointer">Women</span>
    <span className="hover:text-[#1a1a1a] transition-colors cursor-pointer">Men</span>
  </div>
  <span className="font-serif text-xl tracking-[0.15em] text-[#1a1a1a]">MAISON</span>
  <div className="flex gap-8 text-xs tracking-[0.2em] uppercase text-[#8b7355]">
    <span className="hover:text-[#1a1a1a] transition-colors cursor-pointer">Stories</span>
    <span className="hover:text-[#1a1a1a] transition-colors cursor-pointer">Stores</span>
  </div>
</nav>
```

### 品牌 Hero

全屏品牌展示区

```jsx
<section className="min-h-[80vh] bg-[#faf9f6] flex items-center justify-center px-8">
  <div className="text-center max-w-2xl">
    <p className="text-xs tracking-[0.3em] uppercase text-[#c9a96e] mb-6">Autumn / Winter 2026</p>
    <h1 className="font-serif text-5xl text-[#1a1a1a] leading-tight mb-6">The Art of<br />Timeless Elegance</h1>
    <p className="text-[#8b7355] leading-relaxed mb-8">A curated collection where heritage meets modern refinement.</p>
    <button className="px-10 py-3 border border-[#1a1a1a] text-xs tracking-[0.2em] uppercase text-[#1a1a1a] hover:bg-[#1a1a1a] hover:text-[#faf9f6] transition-all duration-300">Explore Collection</button>
  </div>
</section>
```

### 品牌页脚

极简品牌页脚

```jsx
<footer className="bg-[#1a1a1a] text-[#e8e0d4] px-8 py-16 text-center">
  <p className="font-serif text-2xl tracking-[0.1em] mb-4">MAISON</p>
  <div className="flex justify-center gap-8 text-xs tracking-[0.2em] uppercase text-[#8b7355] mb-8">
    <span>Stores</span><span>Contact</span><span>Careers</span><span>Legal</span>
  </div>
  <p className="text-xs text-[#8b7355]">&copy; 2026 Maison. All rights reserved.</p>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#e8e0d4]",
    "radius": "rounded-sm",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "hover:shadow-none",
    "focus": "focus:shadow-none",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:scale-95",
    "hoverOpacity": "hover:opacity-80"
  },
  "typography": {
    "heading": "font-serif text-[#1a1a1a] tracking-wide",
    "body": "text-[#8b7355] tracking-wide leading-relaxed",
    "mono": "font-mono text-sm",
    "sizes": {
      "hero": "text-4xl md:text-5xl lg:text-6xl",
      "h1": "text-3xl md:text-4xl lg:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-16 md:py-24",
    "container": "px-6 md:px-8",
    "card": "p-0",
    "gap": {
      "sm": "gap-4",
      "md": "gap-8",
      "lg": "gap-16"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#faf9f6]",
      "secondary": "bg-[#f0ece4]",
      "accent": [
        "bg-[#1a1a1a]",
        "bg-[#c9a96e]"
      ]
    },
    "text": {
      "primary": "text-[#1a1a1a]",
      "secondary": "text-[#8b7355]",
      "muted": "text-[#c9a96e]"
    },
    "button": {
      "primary": "border border-[#1a1a1a] text-[#1a1a1a] bg-transparent",
      "secondary": "bg-[#1a1a1a] text-[#faf9f6]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "bg-blue-500",
      "bg-red-500",
      "shadow-2xl"
    ],
    "patterns": [
      "^rounded-(?:lg|xl|2xl|3xl|full)",
      "^bg-(?:blue|red|green|yellow|purple|pink)-\\d+",
      "^shadow-(?:lg|xl|2xl)"
    ],
    "reasons": {
      "rounded-lg": "Luxury style uses sharp or micro-rounded corners (rounded-sm max)",
      "bg-blue-500": "Luxury style avoids saturated colors; use gold #c9a96e or muted tones",
      "shadow-2xl": "Luxury style avoids heavy shadows; uses clean lines and borders"
    }
  },
  "required": {
    "button": [
      "border",
      "tracking-[0.2em]",
      "uppercase",
      "hover:bg-[#1a1a1a]",
      "hover:text-[#faf9f6]",
      "transition-all",
      "duration-300"
    ],
    "card": [
      "bg-[#faf9f6]",
      "rounded-sm"
    ],
    "input": [
      "bg-transparent",
      "border-b",
      "border-[#c9a96e]",
      "text-[#1a1a1a]",
      "placeholder:text-[#8b7355]",
      "focus:outline-none",
      "focus:border-[#1a1a1a]",
      "tracking-wide"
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
    "description": "Outlined border button that inverts on hover for restrained luxury feel",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-light",
        "tracking-[0.2em]",
        "uppercase",
        "rounded-sm",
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
            "classes": "px-6 py-2 text-[10px]"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-8 py-3 text-xs"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-10 py-4 text-xs"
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
      "outlined": {
        "id": "outlined",
        "label": "Outlined",
        "labelZh": "描边",
        "classes": [
          "border border-[#1a1a1a] text-[#1a1a1a] bg-transparent"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold Outlined",
        "labelZh": "金色描边",
        "classes": [
          "border border-[#c9a96e] text-[#c9a96e] bg-transparent"
        ]
      },
      "filled": {
        "id": "filled",
        "label": "Filled",
        "labelZh": "填充",
        "classes": [
          "bg-[#1a1a1a] text-[#faf9f6] border border-[#1a1a1a]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Discover",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#1a1a1a] hover:text-[#faf9f6]"
      ],
      "active": [
        "active:opacity-80"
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
    "description": "Large-image product card with serif title and minimal info hierarchy",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#faf9f6]",
        "rounded-sm",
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
            "classes": "p-0"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-0"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-0"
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
        "trueClasses": "cursor-pointer group"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "bordered": {
        "id": "bordered",
        "label": "Bordered",
        "labelZh": "边框",
        "classes": [
          "border border-[#e8e0d4]"
        ]
      }
    },
    "slots": [
      {
        "id": "image",
        "label": "Image",
        "labelZh": "图片",
        "required": false,
        "type": "children"
      },
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Signature Piece",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "$1,280",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:opacity-95"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Bottom-border input with transparent background for luxury forms",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-transparent",
        "border-0 border-b border-[#c9a96e]",
        "text-sm text-[#1a1a1a]",
        "placeholder:text-[#8b7355]",
        "focus:outline-none",
        "tracking-wide",
        "transition-colors duration-300"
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
            "classes": "py-2 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "py-3 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "py-4 text-sm"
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
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "border-[#e8e0d4] text-[#e8e0d4] placeholder:text-[#8b7355]"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Your email",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#1a1a1a]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "heading": {
    "id": "heading",
    "name": "Heading",
    "nameZh": "标题",
    "description": "Serif heading with wide tracking for luxury brand feel",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "font-serif",
        "text-[#1a1a1a]",
        "leading-tight"
      ]
    },
    "parameters": [
      {
        "id": "level",
        "label": "Level",
        "labelZh": "层级",
        "type": "select",
        "options": [
          {
            "value": "hero",
            "label": "Hero",
            "labelZh": "主标题",
            "classes": "text-4xl md:text-5xl lg:text-6xl"
          },
          {
            "value": "h1",
            "label": "H1",
            "labelZh": "一级",
            "classes": "text-3xl md:text-4xl lg:text-5xl"
          },
          {
            "value": "h2",
            "label": "H2",
            "labelZh": "二级",
            "classes": "text-2xl md:text-3xl"
          },
          {
            "value": "h3",
            "label": "H3",
            "labelZh": "三级",
            "classes": "text-lg md:text-xl"
          }
        ],
        "default": "h1"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "text-[#1a1a1a]"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "text-[#c9a96e]"
        ]
      },
      "light": {
        "id": "light",
        "label": "Light",
        "labelZh": "浅色",
        "classes": [
          "text-[#faf9f6]"
        ]
      }
    },
    "slots": [
      {
        "id": "text",
        "label": "Text",
        "labelZh": "文字",
        "required": true,
        "default": "Timeless Elegance",
        "type": "text"
      }
    ]
  },
  "badge": {
    "id": "badge",
    "name": "Badge",
    "nameZh": "徽章",
    "description": "Minimal luxury badge with wide letter spacing",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-block",
        "font-light",
        "text-[10px]",
        "tracking-[0.2em]",
        "uppercase"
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
            "classes": "px-3 py-1"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-1.5"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-2"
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
          "border border-[#e8e0d4] text-[#8b7355]"
        ]
      },
      "gold": {
        "id": "gold",
        "label": "Gold",
        "labelZh": "金色",
        "classes": [
          "border border-[#c9a96e] text-[#c9a96e]"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#1a1a1a] text-[#faf9f6]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "New Season",
        "type": "text"
      }
    ]
  },
  "nav": {
    "id": "nav",
    "name": "Navigation",
    "nameZh": "导航栏",
    "description": "Centered logo navigation with brand hierarchy",
    "skeleton": {
      "element": "nav",
      "baseClasses": [
        "bg-[#faf9f6]",
        "border-b border-[#e8e0d4]",
        "px-6 md:px-8",
        "py-5 md:py-6"
      ]
    },
    "parameters": [
      {
        "id": "sticky",
        "label": "Sticky",
        "labelZh": "固定",
        "type": "boolean",
        "default": false,
        "trueClasses": "sticky top-0 z-50"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#1a1a1a] border-[#2c2c2c] text-[#e8e0d4]"
        ]
      }
    },
    "slots": [
      {
        "id": "logo",
        "label": "Logo",
        "labelZh": "Logo",
        "required": true,
        "default": "MAISON",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Links",
        "labelZh": "链接",
        "required": false,
        "type": "children"
      }
    ]
  }
}
```

## 示例提示词

### 奢侈品首页

高端品牌首页，含全屏 Hero、产品陈列、品牌故事

```
Create a luxury brand homepage with a full-height hero showing seasonal collection, 4-product editorial grid, gold divider accents, and serif typography throughout.
```

### SaaS 着陆页

生成 奢品零售风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Luxury Retail style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 奢品零售风格的作品集页面

```
Create a portfolio showcase page using Luxury Retail style with project grid, about section, contact form, and consistent visual language.
```

