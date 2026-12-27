# 酸性平面设计 (Acid Graphics)

**Slug**: `acid-graphics`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 酸性, 迷幻, 荧光, 扭曲, 锐舞, Op-Art, 赛博, expressive, bold, vibrant

---

## 简介

高饱和度荧光色彩、扭曲字体、液态流动形态和迷幻视觉。源于锐舞文化和地下俱乐部美学，以强烈的视觉冲击力呈现反叛与实验精神。

## 设计理念

Acid Graphics 源于90年代锐舞文化和地下俱乐部场景，融合了赛博朋克、迷幻艺术和实验排版。

核心理念：
- 荧光色彩：使用高饱和度的荧光绿、酸性黄、电紫和赛博粉
- 暗色基底：深黑背景让荧光色彩更加刺眼和突出
- 扭曲变形：字体和形态的液态扭曲感，倾斜的卡片和元素
- 视觉噪声：扫描线叠加、Op-Art 棋盘格、3D 线框网格
- 多层叠加：文字和色彩的多层偏移堆叠，制造视觉干扰

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#39ff14`
- **次色 (Secondary)**: `#0a0a0a`
- **强调色 (Accent)**:
  - Accent 1: `#e6ff00`
  - Accent 2: `#a020f0`
  - Accent 3: `#ff6ec7`
  - Accent 4: `#00ffff`

## ✅ 应该做的 (Do's)

- 使用纯黑 #0a0a0a 作为主背景
- 使用荧光色系（绿 #39ff14、黄 #e6ff00、紫 #a020f0、粉 #ff6ec7）
- 使用等宽字体 font-mono
- 保持直角边缘（rounded-none）
- 使用硬边偏移阴影（shadow-[Npx_Npx_0px_color]）
- 文字全部大写 uppercase tracking-widest
- 添加扫描线叠加效果
- 使用 skew/rotate 创造扭曲感
- 使用极短或无过渡的生硬动画（duration-75 或 duration-0）
- 悬停时加入故障感反馈（如 hover:-skew-x-6、瞬时反差变化）

## ❌ 不应该做的 (Don'ts)

- 禁止使用柔和的粉彩色或低饱和度色
- 禁止使用圆角（rounded-md 及以上）
- 禁止使用衬线字体
- 禁止使用白色或浅色背景
- 禁止使用渐变（所有颜色必须是纯平面荧光色）
- 禁止使用平滑抛光感动效（ease-in-out、缓慢微交互）

## AI 开发规则

```
你是一位专精于 Acid Graphics（酸性平面设计）风格的前端开发专家。生成的所有代码都必须严格遵守以下约束。

## 绝对禁止

- 禁止使用柔和的粉彩色或低饱和度色
- 禁止使用圆角（rounded-md 及以上）
- 禁止使用衬线字体
- 禁止使用白色或浅色背景
- 禁止使用渐变（所有颜色必须是纯平面荧光色）
- 禁止使用平滑抛光感动效（ease-in-out、缓慢微交互）

## 必须遵守

- 使用纯黑 #0a0a0a 作为主背景
- 使用荧光色系（绿 #39ff14、黄 #e6ff00、紫 #a020f0、粉 #ff6ec7）
- 使用等宽字体 font-mono
- 保持直角边缘（rounded-none）
- 使用硬边偏移阴影（shadow-[Npx_Npx_0px_color]）
- 文字全部大写 uppercase tracking-widest
- 添加扫描线叠加效果
- 使用 skew/rotate 创造扭曲感
- 使用极短或无过渡的生硬动画（duration-75 或 duration-0）
- 悬停时加入故障感反馈（如 hover:-skew-x-6、瞬时反差变化）

## 动效与交互规则

- 只使用生硬、故障感的动效：交互过渡使用 duration-75 或 duration-0
- hover 必须带有不稳定感：skew 扭曲、突兀的偏移变化，或生硬的颜色切换
- active 状态必须干脆粗暴：阴影瞬间收起，并增大按压位移
- 避免打磨光滑的微交互；交互应该显得原始且具有冲击力

## 配色方案

主色：
- 荧光绿：#39ff14（主强调色）
- 黑色：#0a0a0a（背景）
- 酸性黄：#e6ff00（高亮）
- 电紫：#a020f0（阴影、次要色）
- 赛博粉：#ff6ec7（点缀色）

## 特殊元素

- 扫描线叠加效果（repeating-linear-gradient）
- Op-Art 棋盘格图案
- 镀铬文字叠层（多份偏移文字副本）
- 3D 线框网格背景
- 倾斜的卡片布局与倾斜元素
- 终端风格的表单输入框，配荧光光标
```

## 全局 CSS

```css
/* Acid Graphics Global Styles */

:root {
  --acid-green: #39ff14;
  --acid-black: #0a0a0a;
  --acid-yellow: #e6ff00;
  --acid-purple: #a020f0;
  --acid-pink: #ff6ec7;
  --acid-cyan: #00ffff;
}

/* Scanline overlay */
.acid-scanlines::after {
  content: "";
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(57, 255, 20, 0.03) 2px,
    rgba(57, 255, 20, 0.03) 4px
  );
  pointer-events: none;
}

/* Op-Art checkerboard */
.acid-checkerboard {
  background-image:
    linear-gradient(45deg, rgba(57, 255, 20, 0.04) 25%, transparent 25%),
    linear-gradient(-45deg, rgba(57, 255, 20, 0.04) 25%, transparent 25%),
    linear-gradient(45deg, transparent 75%, rgba(57, 255, 20, 0.04) 75%),
    linear-gradient(-45deg, transparent 75%, rgba(57, 255, 20, 0.04) 75%);
  background-size: 20px 20px;
  background-position: 0 0, 0 10px, 10px -10px, -10px 0;
}

/* Chrome text layering - use with data-text attribute */
.acid-chrome {
  position: relative;
}
.acid-chrome::before {
  content: attr(data-text);
  position: absolute;
  top: 2px;
  left: 3px;
  color: var(--acid-purple);
  opacity: 0.6;
}
.acid-chrome::after {
  content: attr(data-text);
  position: absolute;
  top: -2px;
  left: -2px;
  color: var(--acid-pink);
  opacity: 0.5;
}

/* Fluorescent glow */
.acid-glow {
  text-shadow: 0 0 10px var(--acid-green), 0 0 20px var(--acid-green), 0 0 40px var(--acid-green);
}

/* 3D wireframe grid */
.acid-wireframe-grid {
  background-image:
    linear-gradient(rgba(57, 255, 20, 0.08) 1px, transparent 1px),
    linear-gradient(90deg, rgba(57, 255, 20, 0.08) 1px, transparent 1px);
  background-size: 40px 40px;
}

.acid-graphics-filter { filter: brightness(1.05) contrast(1.02); }

.acid-graphics-hover-lift { transition: transform 0.3s ease; }

.acid-graphics-hover-lift:hover { transform: translateY(-2px); }
```

## 组件示例

### 按钮

Acid Graphics 风格按钮 - 荧光色硬边偏移阴影

```jsx
<button className="
  px-6 py-3
  bg-[#39ff14] text-[#0a0a0a]
  font-mono font-bold uppercase tracking-widest
  rounded-none
  border-2 border-[#39ff14]
  shadow-[4px_4px_0px_#a020f0]
  hover:translate-x-[2px] hover:translate-y-[2px]
  hover:shadow-[2px_2px_0px_#a020f0]
  hover:-skew-x-6
  active:translate-x-[6px] active:translate-y-[6px]
  active:shadow-none active:bg-[#ff6ec7] active:border-[#ff6ec7] active:text-white
  transition-all duration-75
">
  ACTIVATE
</button>
```

### 卡片

Acid Graphics 风格卡片 - 暗底荧光边框硬阴影

```jsx
<div className="
  group p-8
  bg-[#0a0a0a]
  border-2 border-[#39ff14]
  rounded-none
  shadow-[5px_5px_0px_#a020f0]
  hover:shadow-[8px_8px_0px_#e6ff00]
  hover:border-[#e6ff00]
  hover:-translate-y-1
  transition-all duration-75
  cursor-crosshair
">
  <h3 className="text-2xl font-mono font-bold text-[#39ff14] uppercase tracking-widest mb-3 group-hover:text-[#e6ff00]">
    ACID_ZONE
  </h3>
  <p className="text-[#39ff14]/50 font-mono text-sm group-hover:text-[#e6ff00]/70">
    Distorted reality interface module
  </p>
</div>
```

### 输入框

Acid Graphics 风格输入框 - 终端风暗底荧光文字

```jsx
<input
  type="text"
  placeholder="ENTER_DATA>_"
  className="
    w-full px-4 py-3
    bg-[#0a0a0a]
    border-2 border-[#39ff14]/60
    rounded-none
    text-[#39ff14] placeholder-[#39ff14]/25
    font-mono
    focus:border-[#39ff14]
    focus:shadow-[3px_3px_0px_#a020f0]
    focus:outline-none
    transition-all duration-150
  "
/>
```

### Hero 区块

Acid Graphics 风格 Hero - 多层叠加标题、扫描线、Op-Art 背景

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#0a0a0a]
  relative overflow-hidden
">
  {/* Scanline overlay */}
  <div className="absolute inset-0 pointer-events-none opacity-20"
    style={{
      backgroundImage: 'repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(57,255,20,0.03) 2px, rgba(57,255,20,0.03) 4px)'
    }}
  />
  <div className="relative z-10 px-6">
    {/* Chrome-layered title */}
    <div className="relative">
      <h1 className="text-7xl md:text-9xl font-mono font-black text-[#39ff14] uppercase tracking-tighter">
        ACID
      </h1>
      <h1 className="absolute inset-0 text-7xl md:text-9xl font-mono font-black text-[#a020f0] uppercase tracking-tighter translate-x-[3px] translate-y-[3px] opacity-60">
        ACID
      </h1>
    </div>
    <p className="text-sm text-[#39ff14]/40 font-mono uppercase tracking-[0.3em] mt-4">
      DISTORT // WARP // DISSOLVE
    </p>
    <button className="
      mt-8 px-10 py-4
      bg-[#39ff14] text-[#0a0a0a]
      font-mono font-bold uppercase tracking-widest
      rounded-none border-2 border-[#39ff14]
      shadow-[5px_5px_0px_#ff6ec7]
      hover:translate-x-[2px] hover:translate-y-[2px]
      hover:shadow-[3px_3px_0px_#ff6ec7]
      transition-all duration-150
    ">
      ENTER_VOID
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#39ff14]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[2px_2px_0px_#a020f0]",
    "md": "shadow-[4px_4px_0px_#a020f0]",
    "lg": "shadow-[6px_6px_0px_#a020f0]",
    "none": "shadow-none",
    "hover": "hover:shadow-[8px_8px_0px_#a020f0]",
    "focus": "focus:shadow-[3px_3px_0px_#ff6ec7]",
    "colored": {
      "green": "shadow-[4px_4px_0px_#39ff14]",
      "purple": "shadow-[4px_4px_0px_#a020f0]",
      "pink": "shadow-[4px_4px_0px_#ff6ec7]",
      "yellow": "shadow-[4px_4px_0px_#e6ff00]",
      "cyan": "shadow-[4px_4px_0px_#00ffff]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-150 ease-out",
    "active": "active:translate-x-[4px] active:translate-y-[4px] active:shadow-none",
    "hoverTranslate": "hover:translate-x-[2px] hover:translate-y-[2px]"
  },
  "typography": {
    "heading": "font-mono font-black uppercase tracking-widest",
    "body": "font-mono",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-9xl",
      "h1": "text-4xl md:text-6xl",
      "h2": "text-3xl md:text-5xl",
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
      "primary": "bg-[#0a0a0a]",
      "secondary": "bg-[#111111]",
      "accent": [
        "bg-[#39ff14]",
        "bg-[#e6ff00]",
        "bg-[#a020f0]",
        "bg-[#ff6ec7]",
        "bg-[#00ffff]"
      ]
    },
    "text": {
      "primary": "text-[#39ff14]",
      "secondary": "text-[#a020f0]",
      "muted": "text-[#39ff14]/40"
    },
    "button": {
      "primary": "bg-[#39ff14] text-[#0a0a0a] shadow-[4px_4px_0px_#a020f0]",
      "secondary": "bg-[#a020f0] text-[#39ff14] shadow-[4px_4px_0px_#e6ff00]",
      "danger": "bg-[#ff6ec7] text-[#0a0a0a] shadow-[4px_4px_0px_#39ff14]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-md",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "bg-gradient-to-r",
      "bg-gradient-to-b",
      "bg-gradient-to-br",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "backdrop-blur",
      "backdrop-blur-sm",
      "backdrop-blur-md",
      "font-serif",
      "bg-white",
      "bg-[#ffffff]",
      "text-gray-500",
      "text-slate-500"
    ],
    "patterns": [
      "^rounded-(?:md|lg|xl|2xl|full)$",
      "^bg-gradient-",
      "^shadow-(?:sm|md|lg|xl|2xl)$",
      "^backdrop-blur",
      "^font-serif$",
      "^bg-(?:white|\\[#fff)"
    ],
    "reasons": {
      "rounded-lg": "Acid Graphics uses sharp edges only (rounded-none) - digital brutalism",
      "bg-gradient-to-r": "Acid Graphics uses flat fluorescent colors, no gradients - colors are raw and unblended",
      "shadow-md": "Acid Graphics uses hard offset shadows (shadow-[Npx_Npx_0px_color]), never soft shadows",
      "backdrop-blur": "Acid Graphics is opaque and harsh, no frosted glass or blur effects",
      "font-serif": "Acid Graphics uses monospace fonts only (font-mono) for terminal/digital aesthetic",
      "bg-white": "Acid Graphics uses dark backgrounds only (bg-[#0a0a0a]), never white/light"
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "font-mono",
      "font-bold",
      "uppercase",
      "tracking-widest",
      "border-2",
      "transition-all",
      "duration-150",
      "ease-out"
    ],
    "card": [
      "rounded-none",
      "bg-[#0a0a0a]",
      "border-2",
      "border-[#39ff14]",
      "shadow-[5px_5px_0px_#a020f0]"
    ],
    "input": [
      "rounded-none",
      "border-2",
      "border-[#39ff14]/60",
      "bg-[#0a0a0a]",
      "text-[#39ff14]",
      "font-mono",
      "focus:outline-none",
      "focus:border-[#39ff14]",
      "focus:shadow-[3px_3px_0px_#a020f0]"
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
    "description": "Fluorescent button with hard offset shadow and terminal-style mono type",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-mono",
        "font-bold",
        "uppercase",
        "tracking-widest",
        "rounded-none",
        "transition-all duration-150 ease-out"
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
        "label": "Neon Green",
        "labelZh": "荧光绿",
        "classes": [
          "bg-[#39ff14] text-[#0a0a0a]",
          "border-2 border-[#39ff14]",
          "shadow-[4px_4px_0px_#a020f0]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Electric Purple",
        "labelZh": "电紫",
        "classes": [
          "bg-[#a020f0] text-[#39ff14]",
          "border-2 border-[#a020f0]",
          "shadow-[4px_4px_0px_#e6ff00]"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Cyber Pink",
        "labelZh": "赛博粉",
        "classes": [
          "bg-[#ff6ec7] text-[#0a0a0a]",
          "border-2 border-[#ff6ec7]",
          "shadow-[4px_4px_0px_#39ff14]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Wireframe",
        "labelZh": "线框",
        "classes": [
          "bg-transparent text-[#39ff14]",
          "border-2 border-[#39ff14]",
          "shadow-[3px_3px_0px_#ff6ec7]"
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
        "default": "ACTIVATE",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:translate-x-[2px] hover:translate-y-[2px]",
        "hover:shadow-[2px_2px_0px_#a020f0]",
        "hover:brightness-110"
      ],
      "active": [
        "active:translate-x-[4px] active:translate-y-[4px] active:shadow-none"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed grayscale"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Dark card with fluorescent border, hard offset shadow, and scanline-ready surface",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#0a0a0a]",
        "rounded-none",
        "border-2 border-[#39ff14]",
        "shadow-[5px_5px_0px_#a020f0]",
        "transition-all duration-150 ease-out"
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
        "id": "skewed",
        "label": "Skewed",
        "labelZh": "倾斜",
        "type": "boolean",
        "default": false,
        "trueClasses": "skew-y-[-1deg]"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "purple": {
        "id": "purple",
        "label": "Purple Glow",
        "labelZh": "紫色",
        "classes": [
          "border-[#a020f0]",
          "shadow-[5px_5px_0px_#39ff14]"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink Glow",
        "labelZh": "粉色",
        "classes": [
          "border-[#ff6ec7]",
          "shadow-[5px_5px_0px_#e6ff00]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Acid Yellow",
        "labelZh": "酸黄",
        "classes": [
          "border-[#e6ff00]",
          "shadow-[5px_5px_0px_#ff6ec7]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "ACID_ZONE",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Distorted reality interface",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[8px_8px_0px_#a020f0]",
        "hover:border-[#e6ff00]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Terminal-style input with fluorescent text cursor and dark field",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-none",
        "border-2 border-[#39ff14]/60",
        "bg-[#0a0a0a]",
        "text-[#39ff14]",
        "placeholder:text-[#39ff14]/25",
        "font-mono",
        "focus:outline-none",
        "transition-all duration-150 ease-out"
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
      "purple": {
        "id": "purple",
        "label": "Purple",
        "labelZh": "紫色",
        "classes": [
          "border-[#a020f0]/60",
          "text-[#a020f0]",
          "placeholder:text-[#a020f0]/25"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "border-[#ff6ec7]/60",
          "text-[#ff6ec7]",
          "placeholder:text-[#ff6ec7]/25"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "ENTER_DATA>_",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#39ff14]",
        "focus:shadow-[3px_3px_0px_#a020f0]",
        "focus:bg-[#0a0a0a]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "warpedBanner": {
    "id": "warpedBanner",
    "name": "Warped Banner",
    "nameZh": "扭曲横幅",
    "description": "Full-width banner with skewed transform and flat fluorescent background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "w-full",
        "py-6 px-8",
        "bg-[#39ff14]",
        "skew-y-[-2deg]",
        "rounded-none",
        "font-mono",
        "uppercase",
        "tracking-widest",
        "[text-shadow:2px_0_#ff0000,-2px_0_#00ffff]"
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
      "purple": {
        "id": "purple",
        "label": "Purple",
        "labelZh": "紫色",
        "classes": [
          "bg-[#a020f0]"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "bg-[#ff6ec7]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": true,
        "default": "ACID_ZONE",
        "type": "text"
      },
      {
        "id": "subtitle",
        "label": "Subtitle",
        "labelZh": "副标题",
        "required": false,
        "default": "ENTER THE VOID",
        "type": "text"
      }
    ],
    "states": {}
  },
  "scanlineOverlay": {
    "id": "scanlineOverlay",
    "name": "Scanline Overlay",
    "nameZh": "扫描线覆盖层",
    "description": "Decorative overlay panel with CSS scanline effect for retro CRT feel",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#0a0a0a]",
        "border-2 border-[#39ff14]/30",
        "rounded-none",
        "overflow-hidden",
        "p-6",
        "bg-[repeating-linear-gradient(0deg,transparent,transparent_2px,rgba(57,255,20,0.03)_2px,rgba(57,255,20,0.03)_4px)]"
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
      "dense": {
        "id": "dense",
        "label": "Dense",
        "labelZh": "密集",
        "classes": [
          "bg-[repeating-linear-gradient(0deg,transparent,transparent_1px,rgba(57,255,20,0.05)_1px,rgba(57,255,20,0.05)_2px)]"
        ]
      },
      "subtle": {
        "id": "subtle",
        "label": "Subtle",
        "labelZh": "微妙",
        "classes": [
          "bg-[repeating-linear-gradient(0deg,transparent,transparent_4px,rgba(57,255,20,0.02)_4px,rgba(57,255,20,0.02)_8px)]"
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
  "glitchBadge": {
    "id": "glitchBadge",
    "name": "Glitch Badge",
    "nameZh": "故障徽章",
    "description": "Small inline badge with offset shadow and monospace text",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "font-mono",
        "font-bold",
        "uppercase",
        "tracking-wider",
        "rounded-none",
        "bg-[#0a0a0a]"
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
            "classes": "px-2 py-0.5 text-[10px]"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-1 text-xs"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-1.5 text-sm"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "green": {
        "id": "green",
        "label": "Green",
        "labelZh": "绿色",
        "classes": [
          "text-[#39ff14]",
          "border border-[#39ff14]",
          "shadow-[2px_2px_0px_#a020f0]",
          "[text-shadow:2px_1px_#ff0000,-2px_-1px_#0000ff]"
        ]
      },
      "purple": {
        "id": "purple",
        "label": "Purple",
        "labelZh": "紫色",
        "classes": [
          "text-[#a020f0]",
          "border border-[#a020f0]",
          "shadow-[2px_2px_0px_#39ff14]",
          "[text-shadow:2px_1px_#39ff14,-2px_-1px_#ff6ec7]"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "text-[#ff6ec7]",
          "border border-[#ff6ec7]",
          "shadow-[2px_2px_0px_#e6ff00]",
          "[text-shadow:2px_1px_#a020f0,-2px_-1px_#39ff14]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow",
        "labelZh": "黄色",
        "classes": [
          "text-[#e6ff00]",
          "border border-[#e6ff00]",
          "shadow-[2px_2px_0px_#ff6ec7]",
          "[text-shadow:2px_1px_#ff6ec7,-2px_-1px_#a020f0]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "ACID",
        "type": "text"
      }
    ],
    "states": {}
  },
  "acidProgress": {
    "id": "acidProgress",
    "name": "Acid Progress",
    "nameZh": "酸性进度条",
    "description": "Progress bar with fluorescent fill and hard edges",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "h-6",
        "bg-[#0a0a0a]",
        "border-2 border-[#39ff14]/40",
        "rounded-none",
        "overflow-hidden",
        "[&>.fill]:mix-blend-screen"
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
      "green": {
        "id": "green",
        "label": "Green",
        "labelZh": "绿色",
        "classes": [
          "[&>.fill]:bg-[repeating-linear-gradient(90deg,#39ff14_0px,#39ff14_4px,#0a0a0a_4px,#0a0a0a_6px)]"
        ]
      },
      "purple": {
        "id": "purple",
        "label": "Purple",
        "labelZh": "紫色",
        "classes": [
          "[&>.fill]:bg-[repeating-linear-gradient(90deg,#a020f0_0px,#a020f0_4px,#0a0a0a_4px,#0a0a0a_6px)]"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "[&>.fill]:bg-[repeating-linear-gradient(90deg,#ff6ec7_0px,#ff6ec7_4px,#0a0a0a_4px,#0a0a0a_6px)]"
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
  "distortionDivider": {
    "id": "distortionDivider",
    "name": "Distortion Divider",
    "nameZh": "扭曲分隔线",
    "description": "Horizontal divider with zigzag distortion pattern",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "w-full h-6",
        "flex items-center justify-center",
        "bg-[linear-gradient(90deg,#39ff14,#a020f0,#ff6ec7,#e6ff00)]",
        "[clip-path:polygon(0_40%,5%_60%,10%_35%,15%_55%,20%_30%,25%_65%,30%_40%,35%_60%,40%_25%,45%_70%,50%_35%,55%_55%,60%_30%,65%_65%,70%_45%,75%_55%,80%_30%,85%_60%,90%_40%,95%_55%,100%_35%,100%_65%,95%_45%,90%_60%,85%_40%,80%_70%,75%_45%,70%_55%,65%_35%,60%_70%,55%_45%,50%_65%,45%_30%,40%_75%,35%_40%,30%_60%,25%_35%,20%_70%,15%_45%,10%_65%,5%_40%,0_60%)]",
        "shadow-[2px_0_#ff0000,-2px_0_#00ffff]"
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
      "thick": {
        "id": "thick",
        "label": "Thick",
        "labelZh": "粗",
        "classes": [
          "bg-[length:100%_4px]"
        ]
      },
      "dotted": {
        "id": "dotted",
        "label": "Dotted",
        "labelZh": "点状",
        "classes": [
          "bg-[repeating-linear-gradient(90deg,#39ff14_0px,#39ff14_4px,transparent_4px,transparent_8px,#ff6ec7_8px,#ff6ec7_12px,transparent_12px,transparent_16px)]"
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

### 酸性平面着陆页

荧光色迷幻风格的着陆页，包含扫描线和 Op-Art 元素

```
Use Acid Graphics style to create a landing page:
1. Background: pure black #0a0a0a with scanline overlay
2. Title: huge fluorescent green mono font, chrome-layered with purple offset
3. Cards: dark with fluorescent borders, hard offset shadows, slight skew
4. Only fluorescent colors on black - no white, no pastels
5. Terminal-style form inputs
6. Op-Art checkerboard pattern sections
7. Overall psychedelic, distorted, digital brutalism aesthetic
```

### SaaS 着陆页

生成 酸性平面设计风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Acid Graphics style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 酸性平面设计风格的作品集页面

```
Create a portfolio showcase page using Acid Graphics style with project grid, about section, contact form, and consistent visual language.
```

