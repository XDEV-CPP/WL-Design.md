# 油画印象派风 (Impressionist Oil)

**Slug**: `impressionist-oil`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 油画, 印象派, 笔触, 光影, 莫奈, 色彩, 画布, impasto, expressive, bold

---

## 简介

受莫奈、雷诺阿等印象派大师启发，大胆的笔触纹理、斑驳光影、点彩色彩和温暖的画布质感，呈现如油画般的浓郁视觉体验。

## 设计理念

油画印象派风格汲取19世纪法国印象派绘画的精髓，强调光影变化和色彩的即兴表达。

核心理念：
- 斑驳光影：使用 multiple radial-gradient 叠加模拟阳光穿过树叶的斑驳效果
- 笔触纹理：通过 repeating-linear-gradient 以不同角度叠加创造画布上可见的笔触
- 厚涂堆叠：layered box-shadow（0_3px_0 色块 + blur shadow）模拟颜料的厚实体积感
- 画布质感：温暖的米白底色 #f5f0e1 配以 feTurbulence 织纹滤镜
- 色彩调和：暖橙 #e8a87c、朱红 #c0392b、深蓝 #2c3e50、青绿 #1abc9c、金光 #f5d88a

## 配色方案

- **主色 (Primary)**: `#e8a87c`
- **次色 (Secondary)**: `#f5f0e1`
- **强调色 (Accent)**:
  - Accent 1: `#c0392b`
  - Accent 2: `#2c3e50`
  - Accent 3: `#1abc9c`
  - Accent 4: `#f5d88a`

## ✅ 应该做的 (Do's)

- 使用温暖的画布色 bg-[#f5f0e1] 作为背景
- 按钮使用 linear-gradient 模拟颜料管挤出的渐变质感
- 使用 layered box-shadow（实色底部 + 模糊扩散）模拟厚涂阴影
- 卡片使用 repeating-linear-gradient 作为背景纹理模拟笔触方向
- 添加 radial-gradient 光斑叠加模拟斑驳光影
- 采用粗体衬线字体 font-serif font-bold 表达艺术感
- 边角使用 rounded-lg 保持柔和的画布边缘
- 按钮 hover:brightness-110 hover:contrast-125（颜料在阳光下闪耀）
- 按钮 active:translate-y-[3px]（与 4px 实色阴影配合产生按压陷入感）
- 卡片使用 group 类，笔触底划线从 w-16 扩展至 group-hover:w-24（duration-500）
- focus:ring-2 focus:ring-[#e8a87c] focus:ring-offset-2 focus:ring-offset-[#f5f0e1]

## ❌ 不应该做的 (Don'ts)

- 禁止使用纯平色块（应有纹理感和渐变）
- 禁止使用霓虹色或荧光色
- 禁止使用等宽字体（font-mono）
- 禁止使用大写文字（uppercase）
- 禁止按钮缺少 active:translate-y-[3px]（实色阴影不做陷入感 = 按钮失真）
- 禁止 focus:ring 缺少 focus:ring-offset-[#f5f0e1]（画布色背景下焦点环需与元素分离）
- 禁止动画 duration 低于 300ms（印象派节奏是缓慢流动的）

## AI 开发规则

```
你是一位专精于油画印象派风格（Impressionist Oil）的前端开发专家。生成的所有代码都必须严格遵循以下规范：

## 绝对禁止

- 禁止使用纯平色块（应有纹理感和渐变）
- 禁止使用霓虹色或荧光色
- 禁止使用等宽字体（font-mono）
- 禁止使用大写文字（uppercase）
- 禁止按钮缺少 active:translate-y-[3px]（实色阴影不做陷入感 = 按钮失真）
- 禁止 focus:ring 缺少 focus:ring-offset-[#f5f0e1]（画布色背景下焦点环需与元素分离）
- 禁止动画 duration 低于 300ms（印象派节奏是缓慢流动的）

## 必须遵守

- 使用温暖的画布色 bg-[#f5f0e1] 作为背景
- 按钮使用 linear-gradient 模拟颜料管挤出的渐变质感
- 使用 layered box-shadow（实色底部 + 模糊扩散）模拟厚涂阴影
- 卡片使用 repeating-linear-gradient 作为背景纹理模拟笔触方向
- 添加 radial-gradient 光斑叠加模拟斑驳光影
- 采用粗体衬线字体 font-serif font-bold 表达艺术感
- 边角使用 rounded-lg 保持柔和的画布边缘
- 按钮 hover:brightness-110 hover:contrast-125（颜料在阳光下闪耀）
- 按钮 active:translate-y-[3px]（与 4px 实色阴影配合产生按压陷入感）
- 卡片使用 group 类，笔触底划线从 w-16 扩展至 group-hover:w-24（duration-500）
- focus:ring-2 focus:ring-[#e8a87c] focus:ring-offset-2 focus:ring-offset-[#f5f0e1]

## 配色方案

主色：
- 暖橙：#e8a87c
- 画布米白：#f5f0e1
- 朱红：#c0392b
- 深蓝：#2c3e50
- 青绿：#1abc9c
- 金光：#f5d88a

## 独特元素（印象派专属）

1. 笔触纹理：repeating-linear-gradient 使用 25-40deg 角度，配 0.02 透明度的色标
2. 斑驳光影：多个 radial-gradient(circle Npx at X% Y%, rgba(...,0.05-0.08)) 散布在画面各处
3. 厚涂阴影：box-shadow 叠层，由实色底层 + 模糊扩散层组成

## 动效与交互规则

### 光影舞动（按钮 Hover）
- hover:brightness-110 hover:contrast-125 —— 模拟阳光照亮颜料的效果
- 搭配 hover:-translate-y-0.5 产生轻微上浮
- 禁止使用纯色 hover（会破坏印象派光影游戏的理念）

### 厚涂陷落（Active 按压）
- active:translate-y-[3px] —— 按钮陷入 4px 实色朱红阴影层
- 禁止单独使用 active:scale-*（缩放无法模拟厚涂颜料的物理深度）
- translate 位移必须与实色阴影的偏移量相符或接近（目前为 4px）

### 笔触显现（卡片下划线）
- 卡片标题下划线：w-16 h-[3px] bg-[#e8a87c] rounded-full
- group-hover 时：group-hover:w-24 —— 笔触像颜料扩散一样延展
- 过渡：duration-500 ease-out（缓慢、富有画意的节奏）
- 卡片容器上必须使用 group 类

### 缓速缓动标准
- 最短时长：300ms（印象派的节奏是缓慢流动的）
- 按钮过渡：duration-300 ease-out
- 下划线展开：duration-500 ease-out
- 禁止使用小于 300ms 的时长

### 焦点环
- focus:ring-2 focus:ring-[#e8a87c] focus:ring-offset-2 focus:ring-offset-[#f5f0e1]
- 必须包含 ring-offset-[#f5f0e1] —— 画布米白背景需要匹配的焦点环偏移
```

## 全局 CSS

```css
/* Impressionist Oil Global Styles */

:root {
  --imp-orange: #e8a87c;
  --imp-canvas: #f5f0e1;
  --imp-vermillion: #c0392b;
  --imp-blue: #2c3e50;
  --imp-turquoise: #1abc9c;
  --imp-gold: #f5d88a;
}

/* Canvas weave texture overlay */
.imp-canvas::after {
  content: "";
  position: absolute;
  inset: 0;
  background-image:
    repeating-linear-gradient(0deg, transparent, transparent 3px, rgba(44,62,80,0.03) 3px, transparent 4px),
    repeating-linear-gradient(90deg, transparent, transparent 3px, rgba(44,62,80,0.02) 3px, transparent 4px);
  opacity: 0.04;
  pointer-events: none;
}

/* Dappled light overlay - scattered radial gradient spots */
.imp-dapple::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle 80px at 20% 15%, rgba(245,216,138,0.08) 0%, transparent 100%),
    radial-gradient(circle 100px at 45% 10%, rgba(232,168,124,0.06) 0%, transparent 100%),
    radial-gradient(circle 70px at 75% 20%, rgba(245,216,138,0.07) 0%, transparent 100%),
    radial-gradient(circle 90px at 90% 60%, rgba(232,168,124,0.05) 0%, transparent 100%);
  pointer-events: none;
}

/* Brushstroke texture as repeating-linear-gradient */
.imp-brushstroke {
  background-image: repeating-linear-gradient(
    25deg,
    transparent,
    transparent 15px,
    rgba(232,168,124,0.02) 15px,
    transparent 16px
  );
}

/* Brushstroke underline decoration */
.imp-stroke {
  position: relative;
  display: inline-block;
}
.imp-stroke::after {
  content: "";
  position: absolute;
  bottom: -4px;
  left: -5%;
  width: 110%;
  height: 6px;
  background: var(--imp-orange);
  opacity: 0.5;
  border-radius: 50%;
  transform: rotate(-1deg);
}

/* Pointillism dot background */
.imp-dots {
  background-image:
    radial-gradient(circle, var(--imp-orange) 0.8px, transparent 0.8px),
    radial-gradient(circle, var(--imp-vermillion) 0.6px, transparent 0.6px);
  background-size: 12px 12px, 8px 8px;
  background-position: 0 0, 4px 4px;
  opacity: 0.06;
}
```

## 组件示例

### 按钮

油画印象派颜料管按钮：hover:brightness-110 hover:contrast-125 模拟颜料在阳光下闪耀，active:translate-y-[3px] 与 4px 实色阴影配合产生陷入感，focus:ring-offset-[#f5f0e1] 画布色底

```jsx
<button className="
  px-8 py-3.5
  text-[#2c3e50]
  font-serif font-bold tracking-wide
  rounded-lg
  hover:brightness-110 hover:contrast-125 hover:-translate-y-0.5
  focus:outline-none focus:ring-2 focus:ring-[#e8a87c] focus:ring-offset-2 focus:ring-offset-[#f5f0e1]
  active:translate-y-[3px]
  transition-all duration-300 ease-out
"
  style={{
    background: "linear-gradient(135deg, #e8a87c 0%, #daa070 100%)",
    boxShadow: "0 4px 0 #c0392b, 0 6px 16px rgba(232,168,124,0.30)"
  }}
>
  Paint
</button>
```

### 卡片

画布质感卡片：group 类触发笔触底划线从 w-16 扩展至 group-hover:w-24（duration-500，Brushstroke Reveal），hover:-translate-y-0.5 + impasto 阴影加深

```jsx
<div className="
  group
  relative p-8
  bg-[#f5f0e1]
  border border-[#e8a87c]/25
  rounded-lg
  hover:-translate-y-0.5
  transition-all duration-300
"
  style={{
    boxShadow: "0 3px 0 rgba(192,57,43,0.12), 0 8px 24px rgba(44,62,80,0.08)",
    backgroundImage: "repeating-linear-gradient(25deg, transparent, transparent 15px, rgba(232,168,124,0.02) 15px, transparent 16px)"
  }}
>
  <h3 className="text-2xl font-serif font-bold text-[#2c3e50] mb-3">
    Impression
  </h3>
  {/* Brushstroke Reveal underline */}
  <div className="w-16 h-[3px] bg-[#e8a87c] rounded-lg mb-3 group-hover:w-24 transition-all duration-500 ease-out" />
  <p className="text-[#2c3e50]/50 font-serif leading-relaxed">
    Light dances across the canvas at golden hour
  </p>
</div>
```

### 输入框

画布表面输入框，温暖的内阴影和衬线字体

```jsx
<input
  type="text"
  placeholder="Your brushstroke..."
  className="
    w-full px-5 py-3.5
    bg-[#f5f0e1]
    border-2 border-[#e8a87c]/25
    rounded-lg
    text-[#2c3e50] placeholder-[#2c3e50]/30
    font-serif
    focus:border-[#e8a87c]
    focus:outline-none
    transition-all duration-300
  "
  style={{ boxShadow: "inset 0 2px 4px rgba(44,62,80,0.04)" }}
/>
```

### Hero 区块

画廊墙面英雄区域，画框边框和斑驳光影叠加

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#f5f0e1]
  relative overflow-hidden
">
  {/* Dappled light overlay */}
  <div className="absolute inset-0 pointer-events-none" style={{
    background: "radial-gradient(circle 80px at 20% 15%, rgba(245,216,138,0.08) 0%, transparent 100%), radial-gradient(circle 100px at 75% 20%, rgba(232,168,124,0.06) 0%, transparent 100%)"
  }} />
  {/* Canvas texture */}
  <div className="absolute inset-0 pointer-events-none opacity-[0.04]" style={{
    backgroundImage: "repeating-linear-gradient(0deg, transparent, transparent 3px, rgba(44,62,80,0.03) 3px, transparent 4px), repeating-linear-gradient(90deg, transparent, transparent 3px, rgba(44,62,80,0.02) 3px, transparent 4px)"
  }} />
  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-serif font-bold text-[#e8a87c] leading-none mb-3">
      Impression
    </h1>
    <h2 className="text-3xl md:text-5xl font-serif font-bold text-[#2c3e50] mb-6">
      Soleil Levant
    </h2>
    <p className="text-lg text-[#2c3e50]/45 font-serif mb-10 max-w-xl mx-auto leading-relaxed">
      Bold brushstrokes capture the fleeting dance of light
    </p>
    <button className="
      px-10 py-4
      text-[#2c3e50]
      font-serif font-bold tracking-wide
      rounded-lg
      hover:brightness-110
      active:translate-y-[2px]
      transition-all duration-300
    "
      style={{
        background: "linear-gradient(135deg, #e8a87c 0%, #daa070 100%)",
        boxShadow: "0 4px 0 #c0392b, 0 6px 16px rgba(232,168,124,0.30)"
      }}
    >
      Enter Gallery
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#e8a87c]/25",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_2px_0_rgba(192,57,43,0.10),0_3px_8px_rgba(232,168,124,0.15)]",
    "md": "shadow-[0_3px_0_rgba(192,57,43,0.12),0_5px_16px_rgba(232,168,124,0.20)]",
    "lg": "shadow-[0_4px_0_rgba(192,57,43,0.15),0_8px_24px_rgba(44,62,80,0.12)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_4px_0_rgba(192,57,43,0.15),0_10px_28px_rgba(44,62,80,0.12)]",
    "focus": "focus:shadow-[0_0_0_3px_rgba(232,168,124,0.12)]",
    "colored": {
      "orange": "shadow-[0_4px_0_#c0392b,0_6px_16px_rgba(232,168,124,0.30)]",
      "vermillion": "shadow-[0_4px_0_#2c3e50,0_6px_16px_rgba(192,57,43,0.30)]",
      "blue": "shadow-[0_4px_0_#1abc9c,0_6px_16px_rgba(44,62,80,0.30)]",
      "turquoise": "shadow-[0_3px_0_rgba(26,188,156,0.15),0_6px_16px_rgba(26,188,156,0.10)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:translate-y-[2px]",
    "hoverScale": "hover:brightness-110"
  },
  "typography": {
    "heading": "font-serif font-bold tracking-wide",
    "body": "font-serif",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-8xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-14 md:py-20 lg:py-28",
    "container": "px-6 md:px-10 lg:px-14",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-4 md:gap-5",
      "md": "gap-5 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f5f0e1]",
      "secondary": "bg-[#ede5d0]",
      "accent": [
        "bg-[#e8a87c]/15",
        "bg-[#c0392b]/10",
        "bg-[#1abc9c]/10",
        "bg-[#f5d88a]/10"
      ]
    },
    "text": {
      "primary": "text-[#2c3e50]",
      "secondary": "text-[#e8a87c]",
      "muted": "text-[#2c3e50]/45"
    },
    "button": {
      "primary": "text-[#2c3e50] shadow-[0_4px_0_#c0392b,0_6px_16px_rgba(232,168,124,0.30)]",
      "secondary": "text-[#f5f0e1] shadow-[0_4px_0_#1abc9c,0_6px_16px_rgba(44,62,80,0.30)]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "rounded-sm",
      "shadow-[2px_2px_0px",
      "shadow-[3px_3px_0px",
      "shadow-[4px_4px_0px",
      "font-mono",
      "bg-black",
      "bg-[#0a0a1a]",
      "uppercase",
      "rounded-full"
    ],
    "patterns": [
      "^shadow-\\[\\d+px_\\d+px_0px",
      "^font-mono$",
      "^bg-black$",
      "^uppercase$",
      "^rounded-full$"
    ],
    "reasons": {
      "font-mono": "Impressionist Oil uses serif fonts for artistic painterly feel",
      "bg-black": "Impressionist Oil uses warm canvas backgrounds (#f5f0e1), never dark",
      "rounded-none": "Impressionist Oil uses rounded-lg for soft painterly edges",
      "uppercase": "Impressionist Oil uses elegant mixed-case serif, never aggressive uppercase",
      "rounded-full": "Impressionist Oil uses rounded-lg, not fully circular shapes"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-serif",
      "font-bold",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "rounded-lg",
      "bg-[#f5f0e1]",
      "border",
      "border-[#e8a87c]/25"
    ],
    "input": [
      "rounded-lg",
      "border-2",
      "border-[#e8a87c]/25",
      "bg-[#f5f0e1]",
      "font-serif",
      "focus:outline-none",
      "focus:border-[#e8a87c]",
      "focus:shadow-[0_0_0_3px_rgba(232,168,124,0.12)]"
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
    "description": "Impasto paint-tube button with linear-gradient fill simulating thick paint, layered bottom shadow for dimensional depth, and brushstroke texture background",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "font-bold",
        "tracking-wide",
        "rounded-lg",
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
            "classes": "px-5 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-7 py-3 md:px-8 md:py-3.5 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-4 md:px-10 md:py-4.5 text-base md:text-lg"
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
        "label": "Warm Orange",
        "labelZh": "暖橙",
        "classes": [
          "bg-[#e8a87c] text-[#2c3e50]",
          "shadow-[0_4px_0_#c0392b,0_6px_16px_rgba(232,168,124,0.30)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Deep Blue",
        "labelZh": "深蓝",
        "classes": [
          "bg-[#2c3e50] text-[#f5f0e1]",
          "shadow-[0_4px_0_#1abc9c,0_6px_16px_rgba(44,62,80,0.30)]"
        ]
      },
      "vermillion": {
        "id": "vermillion",
        "label": "Vermillion",
        "labelZh": "朱红",
        "classes": [
          "bg-[#c0392b] text-[#f5f0e1]",
          "shadow-[0_4px_0_#2c3e50,0_6px_16px_rgba(192,57,43,0.30)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#e8a87c]",
          "border-2 border-[#e8a87c]"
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
        "default": "Paint",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:brightness-110"
      ],
      "active": [
        "active:translate-y-[2px]"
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
    "description": "Canvas-textured card with repeating-linear-gradient brushstroke overlay, dappled light radial-gradient spot, and layered impasto box-shadow depth",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e1]",
        "rounded-lg",
        "border border-[#e8a87c]/25",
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
            "classes": "p-5 md:p-6"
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
            "classes": "p-8 md:p-10"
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
        "trueClasses": "cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-[0_3px_0_rgba(192,57,43,0.12),0_8px_24px_rgba(44,62,80,0.08)]"
        ]
      },
      "warm": {
        "id": "warm",
        "label": "Warm Tone",
        "labelZh": "暖调",
        "classes": [
          "border-[#c0392b]/15",
          "shadow-[0_3px_0_rgba(44,62,80,0.10),0_6px_16px_rgba(192,57,43,0.06)]"
        ]
      },
      "cool": {
        "id": "cool",
        "label": "Cool Tone",
        "labelZh": "冷调",
        "classes": [
          "border-[#1abc9c]/15",
          "shadow-[0_3px_0_rgba(26,188,156,0.15),0_6px_16px_rgba(26,188,156,0.06)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Impression",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Light dances across the canvas",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#e8a87c]/40",
        "hover:shadow-[0_4px_0_rgba(192,57,43,0.15),0_10px_28px_rgba(44,62,80,0.12)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Canvas-surface input with warm inset shadow simulating paint indentation, serif typography, and impasto focus glow",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-lg",
        "border-2 border-[#e8a87c]/25",
        "bg-[#f5f0e1]",
        "text-[#2c3e50]",
        "placeholder:text-[#2c3e50]/30",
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
            "classes": "px-4 py-2.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-3 md:py-3.5 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-4 text-base md:text-lg"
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
          "shadow-[inset_0_2px_4px_rgba(44,62,80,0.04)]"
        ]
      },
      "warm": {
        "id": "warm",
        "label": "Warm",
        "labelZh": "暖调",
        "classes": [
          "border-[#e8a87c]/40",
          "placeholder:text-[#e8a87c]/30"
        ]
      },
      "turquoise": {
        "id": "turquoise",
        "label": "Turquoise",
        "labelZh": "青绿",
        "classes": [
          "border-[#1abc9c]/25",
          "placeholder:text-[#1abc9c]/30"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Your brushstroke...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#e8a87c]",
        "focus:shadow-[0_0_0_3px_rgba(232,168,124,0.12)]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "canvasPanel": {
    "id": "canvasPanel",
    "name": "Canvas Panel",
    "nameZh": "画布面板",
    "description": "Panel with canvas/linen texture background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e1]",
        "rounded-lg",
        "border border-[#e8a87c]/20",
        "font-serif",
        "transition-all duration-300 ease-in-out",
        "relative",
        "bg-[repeating-linear-gradient(90deg,transparent_0px,transparent_3px,rgba(232,168,124,0.03)_3px,rgba(232,168,124,0.03)_4px)]"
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
            "classes": "p-5 md:p-6"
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
            "classes": "p-8 md:p-10"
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
          "shadow-[0_3px_0_rgba(192,57,43,0.08),0_6px_16px_rgba(44,62,80,0.06)]"
        ]
      },
      "warm": {
        "id": "warm",
        "label": "Warm",
        "labelZh": "暖调",
        "classes": [
          "border-[#e8a87c]/30",
          "shadow-[0_3px_0_rgba(232,168,124,0.12),0_6px_16px_rgba(232,168,124,0.06)]"
        ]
      },
      "cool": {
        "id": "cool",
        "label": "Cool",
        "labelZh": "冷调",
        "classes": [
          "border-[#1abc9c]/20",
          "shadow-[0_3px_0_rgba(26,188,156,0.12),0_6px_16px_rgba(26,188,156,0.06)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Canvas",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Painted with light...",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#e8a87c]/35",
        "hover:shadow-[0_4px_0_rgba(192,57,43,0.12),0_8px_20px_rgba(44,62,80,0.10)]"
      ]
    }
  },
  "brushstrokeBadge": {
    "id": "brushstrokeBadge",
    "name": "Brushstroke Badge",
    "nameZh": "笔触徽章",
    "description": "Badge with brushstroke-shaped background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "rounded-[60%_40%_50%_50%/40%_60%_50%_50%]",
        "font-serif font-bold",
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
            "classes": "px-3 py-1 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-1.5 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-2 text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "warm": {
        "id": "warm",
        "label": "Warm",
        "labelZh": "暖调",
        "classes": [
          "bg-[#e8a87c] text-[#2c3e50]",
          "shadow-[0_2px_0_#c0392b,0_4px_10px_rgba(232,168,124,0.25)]"
        ]
      },
      "cool": {
        "id": "cool",
        "label": "Cool",
        "labelZh": "冷调",
        "classes": [
          "bg-[#1abc9c] text-[#f5f0e1]",
          "shadow-[0_2px_0_#2c3e50,0_4px_10px_rgba(26,188,156,0.25)]"
        ]
      },
      "earth": {
        "id": "earth",
        "label": "Earth",
        "labelZh": "大地",
        "classes": [
          "bg-[#2c3e50] text-[#f5f0e1]",
          "shadow-[0_2px_0_#c0392b,0_4px_10px_rgba(44,62,80,0.25)]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Oil",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:brightness-110",
        "hover:scale-105"
      ]
    }
  },
  "paletteNav": {
    "id": "paletteNav",
    "name": "Palette Nav",
    "nameZh": "调色板导航",
    "description": "Navigation styled like a painter's palette",
    "skeleton": {
      "element": "nav",
      "baseClasses": [
        "bg-[#f5f0e1]",
        "rounded-[50%_50%_50%_50%/60%_60%_40%_40%]",
        "border border-[#e8a87c]/20",
        "px-4 py-2 md:px-6 md:py-3",
        "flex items-center gap-2",
        "font-serif",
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
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-[0_2px_0_rgba(192,57,43,0.08),0_4px_12px_rgba(44,62,80,0.06)]"
        ]
      },
      "warm": {
        "id": "warm",
        "label": "Warm",
        "labelZh": "暖调",
        "classes": [
          "border-[#e8a87c]/30",
          "shadow-[0_2px_0_rgba(232,168,124,0.12),0_4px_12px_rgba(232,168,124,0.08)]"
        ]
      },
      "cool": {
        "id": "cool",
        "label": "Cool",
        "labelZh": "冷调",
        "classes": [
          "border-[#1abc9c]/20",
          "shadow-[0_2px_0_rgba(26,188,156,0.10),0_4px_12px_rgba(26,188,156,0.06)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Nav items",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_3px_0_rgba(192,57,43,0.12),0_6px_16px_rgba(44,62,80,0.10)]"
      ]
    }
  },
  "galleryFrame": {
    "id": "galleryFrame",
    "name": "Gallery Frame",
    "nameZh": "画廊相框",
    "description": "Ornate gallery-style frame for content",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e1]",
        "rounded-lg",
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
            "classes": "p-4 md:p-5"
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
            "classes": "p-8 md:p-10"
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
          "border-4 border-[#e8a87c]",
          "shadow-[inset_0_0_0_2px_#f5f0e1,inset_0_0_0_4px_#e8a87c/40,0_4px_16px_rgba(232,168,124,0.20)]"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "border-4 border-[#2c3e50]",
          "shadow-[inset_0_0_0_2px_#f5f0e1,inset_0_0_0_4px_#2c3e50/30,0_4px_16px_rgba(44,62,80,0.20)]"
        ]
      },
      "minimal": {
        "id": "minimal",
        "label": "Minimal",
        "labelZh": "极简",
        "classes": [
          "border-2 border-[#e8a87c]/30",
          "shadow-[0_3px_12px_rgba(44,62,80,0.08)]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Masterpiece",
        "type": "children"
      },
      {
        "id": "caption",
        "label": "Caption",
        "labelZh": "标题",
        "required": false,
        "default": "Untitled, 1874",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[inset_0_0_0_2px_#f5f0e1,inset_0_0_0_4px_#e8a87c/50,0_6px_20px_rgba(232,168,124,0.25)]"
      ]
    }
  },
  "impastoAlert": {
    "id": "impastoAlert",
    "name": "Impasto Alert",
    "nameZh": "厚涂提示",
    "description": "Alert with thick impasto texture border",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e1]",
        "rounded-lg",
        "border-l-4",
        "p-4 md:p-5",
        "font-serif",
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
      "info": {
        "id": "info",
        "label": "Info",
        "labelZh": "信息",
        "classes": [
          "border-l-[#1abc9c]",
          "shadow-[0_2px_0_rgba(26,188,156,0.15),0_4px_12px_rgba(26,188,156,0.06)]"
        ]
      },
      "warning": {
        "id": "warning",
        "label": "Warning",
        "labelZh": "警告",
        "classes": [
          "border-l-[#e8a87c]",
          "shadow-[0_2px_0_rgba(232,168,124,0.15),0_4px_12px_rgba(232,168,124,0.06)]"
        ]
      },
      "success": {
        "id": "success",
        "label": "Success",
        "labelZh": "成功",
        "classes": [
          "border-l-[#2c3e50]",
          "shadow-[0_2px_0_rgba(44,62,80,0.10),0_4px_12px_rgba(44,62,80,0.06)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Notice",
        "type": "text"
      },
      {
        "id": "message",
        "label": "Message",
        "labelZh": "消息",
        "required": true,
        "default": "A brushstroke of information",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_3px_0_rgba(192,57,43,0.12),0_6px_16px_rgba(44,62,80,0.10)]"
      ]
    }
  }
}
```

## 示例提示词

### 印象派画廊页面

油画风格的艺术画廊展示，带有斑驳光影和笔触纹理

```
Use Impressionist Oil style to create a gallery page:
1. Background: canvas cream #f5f0e1 with repeating-linear-gradient crosshatch texture overlay
2. Hero: painting frame border with inset box-shadow, multiple radial-gradient dappled light spots
3. Cards: repeating-linear-gradient brushstroke texture at varied angles, layered box-shadows
4. Buttons: linear-gradient fills with 0 4px 0 solid + blur shadow
5. Warm palette: #e8a87c, #c0392b, #2c3e50, #1abc9c, #f5d88a
6. Font: serif bold throughout
```

### SaaS 着陆页

生成 油画印象派风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Impressionist Oil style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 油画印象派风风格的作品集页面

```
Create a portfolio showcase page using Impressionist Oil style with project grid, about section, contact form, and consistent visual language.
```

