# 蒸汽朋克 (Steampunk)

**Slug**: `steampunk`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 蒸汽朋克, 齿轮, 黄铜, 铜质, 工业, 发条, 维多利亚, 铆钉, expressive, bold

---

## 简介

维多利亚时代工业机械美学，黄铜与铜质金属元素、齿轮机关装饰、蒸汽管道铆钉细节。适合复古科幻、工业风格、创意展示项目。

## 设计理念

Steampunk 风格源自维多利亚时代工业革命的美学想象，通过黄铜/铜质金属质感、齿轮机关元素和精密的机械细节创造复古未来感。

核心理念：
- 金属质感：黄铜与铜质为核心色调，呈现温暖的金属光泽
- 机械装饰：齿轮、管道、铆钉等工业元素融入界面设计
- 维多利亚优雅：使用衬线字体和装饰性边框保持古典优雅
- 做旧纹理：深棕色背景与泛黄纸张色营造年代感

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#b5a642`
- **次色 (Secondary)**: `#3d2b1f`
- **强调色 (Accent)**:
  - Accent 1: `#b87333`
  - Accent 2: `#f5f0e1`
  - Accent 3: `#4a4a4a`
  - Accent 4: `#5a9025`

## ✅ 应该做的 (Do's)

- 背景使用深棕色 bg-[#3d2b1f] 或 bg-[#2a1f15]
- 使用 shadow-[0_0_15px_rgba(181,166,66,0.3)] 创造黄铜光泽效果
- 边框使用铜色调 border border-[#b87333]/50
- 文字使用奶油色 text-[#f5f0e1] 或黄铜色 text-[#b5a642]
- 使用装饰性边框和铆钉样式圆点元素
- 按钮使用黄铜色渐变 bg-gradient-to-b from-[#b5a642] to-[#8a7d32]
- 使用 font-serif 衬线字体体现维多利亚风格

## ❌ 不应该做的 (Don'ts)

- 禁止使用纯白色背景或现代极简风格
- 禁止使用霓虹色或高饱和度荧光色
- 禁止使用扁平无质感的设计
- 禁止使用现代无衬线字体作为标题
- 禁止使用过大圆角 rounded-2xl, rounded-3xl
- 禁止使用冷色调蓝色/紫色作为主色

## AI 开发规则

```
STYLE: Steampunk
TYPE: Victorian industrial machinery aesthetic

## 必须遵守

- 背景使用深棕色 bg-[#3d2b1f] 或 bg-[#2a1f15]
- 使用 shadow-[0_0_15px_rgba(181,166,66,0.3)] 创造黄铜光泽效果
- 边框使用铜色调 border border-[#b87333]/50
- 文字使用奶油色 text-[#f5f0e1] 或黄铜色 text-[#b5a642]
- 使用装饰性边框和铆钉样式圆点元素
- 按钮使用黄铜色渐变 bg-gradient-to-b from-[#b5a642] to-[#8a7d32]
- 使用 font-serif 衬线字体体现维多利亚风格

## 绝对禁止

- 禁止使用纯白色背景或现代极简风格
- 禁止使用霓虹色或高饱和度荧光色
- 禁止使用扁平无质感的设计
- 禁止使用现代无衬线字体作为标题
- 禁止使用过大圆角 rounded-2xl, rounded-3xl
- 禁止使用冷色调蓝色/紫色作为主色

COLOR RULES:
- Primary: Brass (#b5a642)
- Secondary: Copper (#b87333)
- Background: Dark Brown (#2a1f15, #3d2b1f)
- Text: Cream (#f5f0e1)
- Iron accent: (#4a4a4a)

SPECIAL EFFECTS:
- Corner rivet decorations (small brass circles)
- Metallic inset shadows for depth
- Warm glow on hover interactions
- Gradient overlays for metal texture

## Animation & Interaction Rules

- Clockwork Grind: 动效节奏短促且线性，模拟齿轮和杠杆的机械咬合，不做柔软回弹。
- Steam Release: active 时执行干脆下沉并压平阴影，释放时恢复黄铜高光，形成短促阀门反馈。
- Rivet Glint: 铆钉使用滑动渐变制造慢速反光流转，强调金属工艺细节。
- Brass Oxidation: hover 时深棕底色略加深，黄铜描边与文本同步提亮，拉开材质对比。
```

## 全局 CSS

```css
/* Steampunk Global Styles */
@layer base {
  body {
    @apply bg-[#2a1f15] text-[#f5f0e1] antialiased;
  }

  h1, h2, h3 {
    font-family: Georgia, 'Times New Roman', serif;
    text-shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
  }

  ::selection {
    @apply bg-[#b5a642] text-[#2a1f15];
  }
}

@keyframes gear-spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
/* Steampunk Design Tokens */
:root {
  --steampunk-primary: #b5a642;
  --steampunk-secondary: #3d2b1f;
  --steampunk-accent: #b87333;
  --steampunk-glow: rgba(181, 166, 66, 0.3);
}

.steampunk-card {
  position: relative;
  overflow: hidden;
}

.steampunk-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(181, 166, 66, 0.05), transparent);
  pointer-events: none;
}

.steampunk-card:hover::before {
  opacity: 1;
}

.steampunk-gradient {
  background: linear-gradient(135deg, #b5a642, #b87333);
}

.steampunk-gradient-text {
  background: linear-gradient(135deg, #b5a642, #b87333);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.steampunk-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(181, 166, 66, 0.08);
}

.steampunk-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.steampunk-animate-in {
  animation: steampunk-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

蒸汽朋克风格的黄铜机械按钮

```jsx
// Brass Primary
<button className="px-6 py-3 bg-gradient-to-b from-[#b5a642] via-[#d4c85c] to-[#8a7d32] bg-[length:100%_180%] bg-[position:0_0] text-[#2a1f15] rounded-sm border border-[#d4c85c] shadow-[0_6px_0_#5c4a1f,inset_0_1px_1px_rgba(255,255,255,0.35)] hover:bg-[position:0_100%] hover:shadow-[0_6px_0_#5c4a1f,0_0_20px_rgba(181,166,66,0.55)] hover:-translate-y-[1px] active:translate-y-[6px] active:shadow-[0_0_0_#5c4a1f,inset_0_2px_4px_rgba(0,0,0,0.5)] transition-all duration-100 ease-linear font-serif font-bold uppercase tracking-wider">
  Engage
</button>

// Copper Outline
<button className="px-6 py-3 bg-transparent border-2 border-[#b87333] text-[#b87333] rounded-sm shadow-[0_0_10px_rgba(184,115,51,0.2)] hover:bg-[#b87333]/10 hover:shadow-[0_0_20px_rgba(184,115,51,0.45)] hover:-translate-y-[1px] active:translate-y-[2px] transition-all duration-100 ease-linear font-serif font-bold uppercase tracking-wider">
  Activate
</button>

// Iron Variant
<button className="px-6 py-3 bg-gradient-to-b from-[#5a5a5a] to-[#3a3a3a] text-[#f5f0e1] rounded-sm border border-[#6a6a6a] shadow-[inset_0_1px_0_rgba(255,255,255,0.1),0_2px_4px_rgba(0,0,0,0.3)] hover:from-[#6a6a6a] hover:to-[#4a4a4a] active:translate-y-[2px] transition-all duration-100 ease-linear font-serif font-bold uppercase tracking-wider">
  Deploy
</button>
```

### 卡片

蒸汽朋克风格的机械面板卡片

```jsx
<div className="group bg-[#2a1f15] border-2 border-[#b87333]/40 rounded-sm p-6 shadow-[0_0_15px_rgba(184,115,51,0.15)] hover:bg-[#241a12] hover:shadow-[0_0_24px_rgba(184,115,51,0.3)] hover:border-[#b5a642]/70 transition-all duration-150 ease-linear relative overflow-hidden">
  {/* Corner rivets */}
  <div className="absolute top-2 left-2 w-2.5 h-2.5 rounded-full bg-[linear-gradient(135deg,#d4c85c_0%,#8a7d32_45%,#d4c85c_100%)] bg-[length:200%_100%] bg-[position:0_0] group-hover:bg-[position:100%_0] shadow-[inset_0_-1px_2px_rgba(0,0,0,0.45)] transition-all duration-300 ease-linear" />
  <div className="absolute top-2 right-2 w-2.5 h-2.5 rounded-full bg-[linear-gradient(135deg,#d4c85c_0%,#8a7d32_45%,#d4c85c_100%)] bg-[length:200%_100%] bg-[position:0_0] group-hover:bg-[position:100%_0] shadow-[inset_0_-1px_2px_rgba(0,0,0,0.45)] transition-all duration-300 ease-linear" />
  <div className="absolute bottom-2 left-2 w-2.5 h-2.5 rounded-full bg-[linear-gradient(135deg,#d4c85c_0%,#8a7d32_45%,#d4c85c_100%)] bg-[length:200%_100%] bg-[position:0_0] group-hover:bg-[position:100%_0] shadow-[inset_0_-1px_2px_rgba(0,0,0,0.45)] transition-all duration-300 ease-linear" />
  <div className="absolute bottom-2 right-2 w-2.5 h-2.5 rounded-full bg-[linear-gradient(135deg,#d4c85c_0%,#8a7d32_45%,#d4c85c_100%)] bg-[length:200%_100%] bg-[position:0_0] group-hover:bg-[position:100%_0] shadow-[inset_0_-1px_2px_rgba(0,0,0,0.45)] transition-all duration-300 ease-linear" />

  <div className="relative">
    <div className="flex items-center gap-3 mb-4">
      <div className="w-5 h-5 rounded-full border-2 border-[#b5a642] flex items-center justify-center">
        <div className="w-1.5 h-1.5 rounded-full bg-[#b5a642]" />
      </div>
      <h3 className="text-[#b5a642] font-serif uppercase tracking-wider text-sm">Mechanism Module</h3>
    </div>
    <h4 className="text-[#f5f0e1] text-xl font-serif font-bold mb-3">
      Clockwork Engine
    </h4>
    <p className="text-[#b87333]/80 leading-relaxed font-serif">
      Precision-engineered brass mechanism with steam-driven power core.
    </p>
  </div>
</div>
```

### 输入框

蒸汽朋克风格的输入框

```jsx
<div className="space-y-2">
  <label className="block text-[#b5a642] font-serif text-xs uppercase tracking-wider">Access Cipher</label>
  <div className="relative">
    <input
      type="text"
      className="w-full px-4 py-3 bg-[#2a1f15] border-2 border-[#b87333]/30 rounded text-[#f5f0e1] font-serif placeholder:text-[#b87333]/30 focus:outline-none focus:border-[#b5a642] focus:shadow-[0_0_12px_rgba(181,166,66,0.25)] transition-all duration-300"
      placeholder="Enter cipher key..."
    />
    <div className="absolute right-3 top-1/2 -translate-y-1/2 w-2.5 h-2.5 rounded-full bg-gradient-to-br from-[#d4c85c] to-[#8a7d32] shadow-[inset_0_-1px_2px_rgba(0,0,0,0.3)]" />
  </div>
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#b87333]/40",
    "radius": "rounded",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_8px_rgba(181,166,66,0.2)]",
    "md": "shadow-[0_0_15px_rgba(181,166,66,0.3)]",
    "lg": "shadow-[0_0_25px_rgba(181,166,66,0.4)]",
    "none": "shadow-none",
    "hover": "shadow-[0_0_20px_rgba(184,115,51,0.4)]",
    "focus": "shadow-[0_0_12px_rgba(181,166,66,0.25)]",
    "colored": {
      "brass": "shadow-[0_0_15px_rgba(181,166,66,0.3)]",
      "copper": "shadow-[0_0_15px_rgba(184,115,51,0.3)]",
      "iron": "shadow-[0_2px_8px_rgba(0,0,0,0.4)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:scale-95",
    "hoverScale": "hover:shadow-[0_0_25px_rgba(181,166,66,0.5)]"
  },
  "typography": {
    "heading": "font-serif font-bold",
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
    "card": "p-6",
    "gap": {
      "sm": "gap-4",
      "md": "gap-6",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#2a1f15]",
      "secondary": "bg-[#3d2b1f]",
      "accent": [
        "bg-[#b5a642]",
        "bg-[#b87333]",
        "bg-[#4a4a4a]"
      ]
    },
    "text": {
      "primary": "text-[#f5f0e1]",
      "secondary": "text-[#b5a642]",
      "muted": "text-[#b87333]/70"
    },
    "button": {
      "primary": "bg-gradient-to-b from-[#b5a642] to-[#8a7d32] text-[#2a1f15]",
      "secondary": "bg-transparent text-[#b87333] border-2 border-[#b87333]",
      "danger": "bg-gradient-to-b from-[#8b2500] to-[#5a1800] text-[#f5f0e1] shadow-[0_0_10px_rgba(139,37,0,0.3)]"
    }
  },
  "forbidden": {
    "classes": [
      "bg-white",
      "bg-gray-50",
      "bg-slate-50",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "text-cyan-400",
      "text-fuchsia-500",
      "rounded-2xl",
      "rounded-3xl"
    ],
    "patterns": [
      "^bg-white",
      "^bg-gray-[1-3]",
      "^bg-slate-[1-3]",
      "^shadow-(?!\\[)",
      "^rounded-[23]xl",
      "^text-cyan",
      "^text-fuchsia",
      "^bg-cyan",
      "^bg-fuchsia"
    ],
    "reasons": {
      "bg-white": "Steampunk uses dark brown backgrounds only",
      "shadow-md": "Use warm brass glow shadows: shadow-[0_0_15px_rgba(181,166,66,0.3)]",
      "rounded-2xl": "Keep corners subtle (rounded or rounded-lg max)",
      "text-cyan-400": "Use warm brass/copper tones, not neon colors"
    }
  },
  "required": {
    "button": [
      "rounded",
      "font-serif",
      "uppercase",
      "tracking-wider",
      "transition-all",
      "duration-300"
    ],
    "card": [
      "bg-[#2a1f15]",
      "border-2",
      "border-[#b87333]/40",
      "rounded"
    ],
    "input": [
      "bg-[#2a1f15]",
      "border-2",
      "border-[#b87333]/30",
      "rounded",
      "text-[#f5f0e1]",
      "font-serif",
      "focus:border-[#b5a642]",
      "focus:shadow-[0_0_12px_rgba(181,166,66,0.25)]"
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
    "description": "Victorian brass button with metallic gradients, warm glow and ornate styling",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "font-bold",
        "uppercase",
        "tracking-wider",
        "rounded",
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
          "bg-gradient-to-b from-[#b5a642] to-[#8a7d32] text-[#2a1f15]",
          "border border-[#d4c85c]",
          "shadow-[0_0_12px_rgba(181,166,66,0.3),inset_0_1px_0_rgba(255,255,255,0.2)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-[#b87333]",
          "border-2 border-[#b87333]",
          "shadow-[0_0_10px_rgba(184,115,51,0.2)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-gradient-to-b from-[#5a5a5a] to-[#3a3a3a] text-[#f5f0e1]",
          "border border-[#6a6a6a]",
          "shadow-[inset_0_1px_0_rgba(255,255,255,0.1),0_2px_4px_rgba(0,0,0,0.3)]"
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
        "default": "Engage",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_20px_rgba(181,166,66,0.5)]",
        "hover:scale-105"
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
    "description": "Dark panel with copper border, corner rivets and Victorian industrial aesthetic",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#2a1f15]",
        "border-2 border-[#b87333]/40",
        "rounded",
        "transition-all duration-300",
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
            "classes": "p-3 md:p-4"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-4 md:p-6"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-8"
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
        "classes": [
          "shadow-[0_0_15px_rgba(184,115,51,0.15)]"
        ]
      },
      "brass": {
        "id": "brass",
        "label": "Brass",
        "labelZh": "黄铜",
        "classes": [
          "border-[#b5a642]/40",
          "shadow-[0_0_15px_rgba(181,166,66,0.2)]"
        ]
      },
      "iron": {
        "id": "iron",
        "label": "Iron",
        "labelZh": "铸铁",
        "classes": [
          "bg-[#1a1a1a]",
          "border-[#4a4a4a]/50",
          "shadow-[0_2px_8px_rgba(0,0,0,0.4)]"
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
        "hover:shadow-[0_0_25px_rgba(184,115,51,0.3)]",
        "hover:border-[#b87333]/60"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Victorian-styled input with copper border and warm brass focus glow",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#2a1f15]",
        "border-2 border-[#b87333]/30",
        "rounded",
        "font-serif",
        "text-[#f5f0e1]",
        "placeholder:text-[#b87333]/30",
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
      "brass": {
        "id": "brass",
        "label": "Brass",
        "labelZh": "黄铜",
        "classes": [
          "border-[#b5a642]/30",
          "text-[#d4c85c]",
          "placeholder:text-[#b5a642]/30"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Enter cipher key...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#b5a642]",
        "focus:shadow-[0_0_12px_rgba(181,166,66,0.25)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed bg-[#1a1510]"
      ]
    }
  },
  "gearBadge": {
    "id": "gearBadge",
    "name": "Gear Badge",
    "nameZh": "齿轮徽章",
    "description": "Badge with gear/cog border decoration and metallic finish",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "rounded-full",
        "border-2",
        "font-serif",
        "outline outline-2 outline-offset-3 outline-current/25",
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
            "classes": "w-8 h-8 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-10 h-10 md:w-12 md:h-12 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-12 h-12 md:w-16 md:h-16 text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "brass": {
        "id": "brass",
        "label": "Brass",
        "labelZh": "黄铜",
        "classes": [
          "bg-gradient-to-b from-[#b5a642] to-[#8a7d32] text-[#2a1f15]",
          "border-[#d4c85c]",
          "shadow-[0_0_10px_rgba(181,166,66,0.3)]"
        ]
      },
      "copper": {
        "id": "copper",
        "label": "Copper",
        "labelZh": "紫铜",
        "classes": [
          "bg-gradient-to-b from-[#b87333] to-[#8a5522] text-[#f5f0e1]",
          "border-[#d4944a]",
          "shadow-[0_0_10px_rgba(184,115,51,0.3)]"
        ]
      },
      "iron": {
        "id": "iron",
        "label": "Iron",
        "labelZh": "铸铁",
        "classes": [
          "bg-gradient-to-b from-[#5a5a5a] to-[#3a3a3a] text-[#f5f0e1]",
          "border-[#6a6a6a]",
          "shadow-[0_0_10px_rgba(0,0,0,0.3)]"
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
        "hover:shadow-[0_0_20px_rgba(181,166,66,0.5)]",
        "hover:scale-110"
      ]
    }
  },
  "brassPanel": {
    "id": "brassPanel",
    "name": "Brass Panel",
    "nameZh": "黄铜面板",
    "description": "Panel with brass/copper frame and rivets in Victorian industrial style",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#2a1f15]",
        "border-2 border-[#b87333]/40",
        "rounded",
        "relative",
        "overflow-hidden",
        "font-serif",
        "shadow-[inset_8px_8px_0_-6px_#b87333,inset_-8px_-8px_0_-6px_#b87333,inset_8px_-8px_0_-6px_#b87333,inset_-8px_8px_0_-6px_#b87333]",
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
            "classes": "p-3 md:p-4"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-4 md:p-6"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-8"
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
          "border-[#b87333]/40",
          "shadow-[0_0_15px_rgba(184,115,51,0.15),inset_0_1px_0_rgba(255,255,255,0.05)]"
        ]
      },
      "aged": {
        "id": "aged",
        "label": "Aged",
        "labelZh": "做旧",
        "classes": [
          "bg-[#1a1510]",
          "border-[#b87333]/25",
          "shadow-[0_0_10px_rgba(184,115,51,0.1),inset_0_0_20px_rgba(0,0,0,0.3)]"
        ]
      },
      "polished": {
        "id": "polished",
        "label": "Polished",
        "labelZh": "抛光",
        "classes": [
          "border-[#b5a642]/50",
          "shadow-[0_0_20px_rgba(181,166,66,0.2),inset_0_1px_0_rgba(255,255,255,0.1)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Panel Title",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Panel content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_25px_rgba(184,115,51,0.3)]",
        "hover:border-[#b87333]/60"
      ]
    }
  },
  "clockworkProgress": {
    "id": "clockworkProgress",
    "name": "Clockwork Progress",
    "nameZh": "发条进度条",
    "description": "Progress bar with clockwork/gear aesthetic and metallic finish",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "w-full",
        "h-3 md:h-4",
        "bg-[#1a1510]",
        "border border-[#b87333]/30",
        "rounded-none",
        "overflow-hidden",
        "bg-[repeating-linear-gradient(90deg,transparent_0px,transparent_14px,rgba(184,115,51,0.15)_14px,rgba(184,115,51,0.15)_16px)]",
        "transition-all duration-300"
      ]
    },
    "parameters": [
      {
        "id": "value",
        "label": "Value",
        "labelZh": "进度值",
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
      "brass": {
        "id": "brass",
        "label": "Brass",
        "labelZh": "黄铜",
        "classes": [
          "border-[#b5a642]/30",
          "shadow-[inset_0_0_8px_rgba(181,166,66,0.1)]"
        ]
      },
      "copper": {
        "id": "copper",
        "label": "Copper",
        "labelZh": "紫铜",
        "classes": [
          "border-[#b87333]/30",
          "shadow-[inset_0_0_8px_rgba(184,115,51,0.1)]"
        ]
      },
      "iron": {
        "id": "iron",
        "label": "Iron",
        "labelZh": "铸铁",
        "classes": [
          "border-[#6a6a6a]/30",
          "shadow-[inset_0_0_8px_rgba(0,0,0,0.2)]"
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
  }
}
```

## 示例提示词

### 机械仪表盘

生成蒸汽朋克风格仪表盘界面

```
Create a dashboard interface using Steampunk style:
- Dark brown background with brass accents
- Gauge and dial-style data displays
- Cards with corner rivet decorations
- Brass gradient buttons with metallic sheen
- Victorian serif typography
- Copper border accents and warm glow effects
```

### SaaS 着陆页

生成 蒸汽朋克风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Steampunk style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 蒸汽朋克风格的作品集页面

```
Create a portfolio showcase page using Steampunk style with project grid, about section, contact form, and consistent visual language.
```

