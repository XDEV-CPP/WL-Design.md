# 霓虹东京 (Neon Tokyo)

**Slug**: `neon-tokyo`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 霓虹, 东京, 夜景, 歌舞伎町, 都市, 招牌, 倒影, modern, contemporary, sleek

---

## 简介

东京歌舞伎町霓虹夜景风格，湿润的街道倒影、叠层霓虹招牌、赛博朋克城市夜色。不同于cyberpunk-neon的科幻感，更偏向真实都市夜景。

## 设计理念

Neon Tokyo（霓虹东京）灵感源自东京歌舞伎町、新宿和涩谷的霓虹夜景。不同于 Cyberpunk Neon 的科幻未来感，这个风格更贴近真实的都市夜色——雨后的街道倒映着层叠的霓虹招牌，暖色与冷色交织在潮湿的沥青上。

核心理念：
- 都市夜色：以近黑的深蓝灰为基底，模拟东京深夜的城市天际线
- 霓虹招牌：多色霓虹灯光叠加，粉色、青色、橙色和紫色交错闪烁
- 湿润反射：元素带有微妙的反射感，如同雨后街道上的霓虹倒影
- 层次纵深：前景明亮、背景幽暗，模拟城市街巷的视觉纵深

与 Cyberpunk Neon 的关键区别在于：Neon Tokyo 更温暖、更有机、更接近真实摄影质感。它不追求冰冷的科技感，而是捕捉深夜独行者在霓虹丛林中的那种孤独浪漫。

适合场景：夜生活应用、音乐流媒体、潮流品牌、城市摄影作品集、日式居酒屋菜单。

## 配色方案

- **主色 (Primary)**: `#ff1493`
- **次色 (Secondary)**: `#0a0a1a`
- **强调色 (Accent)**:
  - Accent 1: `#00f0ff`
  - Accent 2: `#ff6b00`
  - Accent 3: `#bc13fe`
  - Accent 4: `#97b6ff`

## ✅ 应该做的 (Do's)

- 背景使用深夜蓝黑 bg-[#0a0a1a] 或 bg-gradient-to-b from-[#0a0a1a] to-[#12041e]
- 霓虹粉色文字 text-[#ff1493] 搭配发光 [text-shadow:0_0_10px_rgba(255,20,147,0.6)]
- 多色霓虹边框交替使用 border-[#ff1493]、border-[#00f0ff]、border-[#ff6b00]
- 悬停时增强霓虹光晕 hover:shadow-[0_0_30px_rgba(255,20,147,0.5)]
- 使用 sans-serif 粗体字搭配日文假名装饰元素
- 卡片背景添加微透明 bg-[#0a0a1a]/80 backdrop-blur-md 模拟玻璃反射
- 渐变文字效果 bg-gradient-to-r from-[#ff1493] to-[#00f0ff] bg-clip-text text-transparent
- 使用 box-shadow 多层叠加模拟霓虹灯管的光晕扩散

## ❌ 不应该做的 (Don'ts)

- 禁止使用白色或浅色背景
- 禁止使用低饱和度、灰暗的颜色
- 禁止使用柔和的渐变（如柔粉、淡蓝）
- 禁止使用衬线字体（除非作为日式装饰元素）
- 禁止使用过于规整、企业化的布局
- 禁止使用单一颜色的霓虹（必须多色交织）

## AI 开发规则

```
风格：Neon Tokyo
类型：都市夜景界面

## 必须遵守

- 背景使用深夜蓝黑 bg-[#0a0a1a] 或 bg-gradient-to-b from-[#0a0a1a] to-[#12041e]
- 霓虹粉色文字 text-[#ff1493] 搭配发光 [text-shadow:0_0_10px_rgba(255,20,147,0.6)]
- 多色霓虹边框交替使用 border-[#ff1493]、border-[#00f0ff]、border-[#ff6b00]
- 悬停时增强霓虹光晕 hover:shadow-[0_0_30px_rgba(255,20,147,0.5)]
- 使用 sans-serif 粗体字搭配日文假名装饰元素
- 卡片背景添加微透明 bg-[#0a0a1a]/80 backdrop-blur-md 模拟玻璃反射
- 渐变文字效果 bg-gradient-to-r from-[#ff1493] to-[#00f0ff] bg-clip-text text-transparent
- 使用 box-shadow 多层叠加模拟霓虹灯管的光晕扩散

## 绝对禁止

- 禁止使用白色或浅色背景
- 禁止使用低饱和度、灰暗的颜色
- 禁止使用柔和的渐变（如柔粉、淡蓝）
- 禁止使用衬线字体（除非作为日式装饰元素）
- 禁止使用过于规整、企业化的布局
- 禁止使用单一颜色的霓虹（必须多色交织）

## 配色规则
- 霓虹粉：#ff1493（主色）
- 夜空：#0a0a1a（背景）
- 青色霓虹：#00f0ff
- 暖色霓虹：#ff6b00
- 紫色霓虹：#bc13fe

## 与 Cyberpunk-Neon 的区别
- 氛围更温暖、更自然
- 混合使用多色霓虹，不以青色为主导
- 采用街头摄影美学，而不是科幻风格
- 表现潮湿路面的反光，而不是扫描线

## 动画与交互规则

- 雨后反光：悬停时，底部反射渐变应提高不透明度并增强混色折射。
- 招牌闪烁：主霓虹标题可以使用轻微且不规则的闪烁，模拟老旧街头招牌。
- 溢光：悬停状态应同时扩展粉色/青色/橙色的光晕层，让光线从边缘溢出。
- 潮湿氛围：过渡保持平滑（duration-300 to 500），延续雨夜气息，避免街机式的生硬运动。
```

## 全局 CSS

```css
/* Neon Tokyo Global Styles */
@layer base {
  body {
    @apply bg-[#0a0a1a] text-white antialiased;
  }

  h1, h2, h3 {
    text-shadow: 0 0 15px rgba(255, 20, 147, 0.4);
  }

  ::selection {
    @apply bg-[#ff1493] text-white;
  }
}

/* Wet street reflection */
.neon-tokyo-reflect {
  position: relative;
}
.neon-tokyo-reflect::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    transparent 60%,
    rgba(255, 20, 147, 0.03) 80%,
    rgba(0, 240, 255, 0.03) 100%
  );
  pointer-events: none;
}

@keyframes neon-flicker {
  0%, 95%, 100% { opacity: 1; }
  96% { opacity: 0.6; }
  97% { opacity: 1; }
  98% { opacity: 0.8; }
}
/* Neon Tokyo Design Tokens */
:root {
  --neon-tokyo-primary: #ff1493;
  --neon-tokyo-secondary: #0a0a1a;
  --neon-tokyo-accent: #00f0ff;
  --neon-tokyo-glow: rgba(255, 20, 147, 0.3);
}

.neon-tokyo-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(255, 20, 147, 0.08);
}

.neon-tokyo-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.neon-tokyo-animate-in {
  animation: neon-tokyo-fade-in 0.5s ease-out both;
}

.neon-tokyo-hover-lift { transition: transform 0.3s ease; }

.neon-tokyo-hover-lift:hover { transform: translateY(-2px); }

.neon-tokyo-focus { outline: 2px solid var(--neon-tokyo-primary, currentColor); outline-offset: 2px; }
```

## 组件示例

### 按钮

霓虹东京风格的发光按钮

```jsx
<button className="
  group relative
  px-6 py-3
  bg-[#0a0a1a]/80 backdrop-blur-md
  border-2 border-[#ff1493]
  text-[#ff1493] font-bold uppercase tracking-wider
  shadow-[0_0_15px_rgba(255,20,147,0.4),0_0_20px_rgba(0,240,255,0.15),inset_0_0_12px_rgba(255,20,147,0.08)]
  hover:text-white hover:border-[#00f0ff] hover:bg-[#ff1493]/10
  hover:shadow-[0_0_28px_rgba(255,20,147,0.7),0_0_36px_rgba(0,240,255,0.45),0_0_44px_rgba(255,107,0,0.3)]
  active:bg-[#ff1493]/20
  transition-all duration-500
  rounded-sm
">
  Enter
</button>
```

### 卡片

霓虹东京风格的街景卡片

```jsx
<div className="group relative overflow-hidden bg-[#0a0a1a]/80 backdrop-blur-md border border-[#ff1493]/30 rounded-sm p-6 shadow-[0_0_15px_rgba(255,20,147,0.15)] hover:border-[#ff1493]/60 hover:shadow-[0_0_28px_rgba(255,20,147,0.35),0_0_44px_rgba(0,240,255,0.18)] transition-all duration-500">
  <div className="absolute inset-x-0 bottom-0 h-1/2 bg-gradient-to-t from-[#ff1493]/10 via-[#00f0ff]/0 to-transparent pointer-events-none transition-all duration-500 group-hover:from-[#ff1493]/30 group-hover:via-[#00f0ff]/15" />
  <div className="absolute inset-x-0 bottom-0 h-1/3 bg-gradient-to-t from-[#ff6b00]/10 to-transparent pointer-events-none opacity-60 transition-opacity duration-500 group-hover:opacity-100" />

  <div className="relative">
    <div className="flex items-center justify-between mb-4">
      <span className="text-[#00f0ff] text-xs font-bold uppercase tracking-widest transition-colors duration-300 group-hover:text-white">Kabukicho</span>
      <div className="flex gap-1">
        <div className="w-1.5 h-1.5 bg-[#ff1493] shadow-[0_0_6px_rgba(255,20,147,0.8)] transition-all duration-300 group-hover:scale-150 group-hover:shadow-[0_0_14px_rgba(255,20,147,1)]" />
        <div className="w-1.5 h-1.5 bg-[#00f0ff] shadow-[0_0_6px_rgba(0,240,255,0.8)] transition-all duration-300 delay-75 group-hover:scale-150 group-hover:shadow-[0_0_14px_rgba(0,240,255,1)]" />
        <div className="w-1.5 h-1.5 bg-[#ff6b00] shadow-[0_0_6px_rgba(255,107,0,0.8)] transition-all duration-300 delay-150 group-hover:scale-150 group-hover:shadow-[0_0_14px_rgba(255,107,0,1)]" />
      </div>
    </div>
    <h3 className="text-white text-xl font-bold mb-3 animate-[neon-flicker_3s_linear_infinite] transition-all duration-300 group-hover:[text-shadow:0_0_16px_rgba(255,20,147,0.8),0_0_28px_rgba(0,240,255,0.35)]">
      Midnight Alley
    </h3>
    <p className="text-gray-400 leading-relaxed text-sm transition-colors duration-300 group-hover:text-gray-200">
      Neon signs flicker above rain-slicked streets, casting liquid color across the pavement.
    </p>
  </div>
</div>
```

### 输入框

霓虹东京风格的输入框

```jsx
<div className="space-y-2">
  <label className="block text-[#00f0ff] text-xs font-bold uppercase tracking-widest">Location</label>
  <div className="relative">
    <input
      type="text"
      className="w-full px-4 py-3 bg-[#0a0a1a]/80 backdrop-blur-sm border border-[#ff1493]/30 rounded-sm text-white placeholder-gray-600 focus:outline-none focus:border-[#ff1493] focus:shadow-[0_0_15px_rgba(255,20,147,0.3)] transition-all duration-300"
      placeholder="Search the neon streets..."
    />
    <div className="absolute right-3 top-1/2 -translate-y-1/2 w-2 h-2 bg-[#ff1493] shadow-[0_0_8px_rgba(255,20,147,0.8)] animate-pulse" />
  </div>
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#ff1493]/30",
    "radius": "rounded-sm",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_10px_rgba(255,20,147,0.2)]",
    "md": "shadow-[0_0_15px_rgba(255,20,147,0.3)]",
    "lg": "shadow-[0_0_25px_rgba(255,20,147,0.4)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_0_30px_rgba(255,20,147,0.5)]",
    "focus": "focus:shadow-[0_0_20px_rgba(255,20,147,0.4)]",
    "colored": {
      "pink": "shadow-[0_0_20px_rgba(255,20,147,0.5)]",
      "cyan": "shadow-[0_0_20px_rgba(0,240,255,0.5)]",
      "orange": "shadow-[0_0_20px_rgba(255,107,0,0.5)]",
      "purple": "shadow-[0_0_20px_rgba(188,19,254,0.5)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:scale-95",
    "hoverScale": "hover:shadow-[0_0_30px_rgba(255,20,147,0.5)]"
  },
  "typography": {
    "heading": "font-bold",
    "body": "font-sans",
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
      "primary": "bg-[#0a0a1a]",
      "secondary": "bg-[#0a0a1a]/80",
      "accent": [
        "bg-[#ff1493]",
        "bg-[#00f0ff]",
        "bg-[#ff6b00]",
        "bg-[#bc13fe]"
      ]
    },
    "text": {
      "primary": "text-white",
      "secondary": "text-[#ff1493]",
      "muted": "text-gray-400"
    },
    "button": {
      "primary": "bg-transparent text-[#ff1493] border-2 border-[#ff1493]",
      "secondary": "bg-[#00f0ff] text-[#0a0a1a]",
      "danger": "bg-red-600 text-white shadow-[0_0_15px_rgba(255,0,0,0.5)]"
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
      "text-gray-900",
      "rounded-2xl",
      "rounded-3xl"
    ],
    "patterns": [
      "^bg-(?:white|gray-[1-3]|slate-[1-3])",
      "^shadow-(?!\\[|none)",
      "^rounded-(?:2xl|3xl)"
    ],
    "reasons": {
      "bg-white": "Neon Tokyo uses dark night-sky backgrounds only",
      "shadow-md": "Use colored neon glow: shadow-[0_0_20px_rgba(255,20,147,0.5)]",
      "rounded-2xl": "Keep corners minimal (rounded-sm max)"
    }
  },
  "required": {
    "button": [
      "font-bold",
      "uppercase",
      "tracking-widest",
      "transition-all",
      "duration-200",
      "rounded-none"
    ],
    "card": [
      "bg-[#0a0a1a]",
      "border",
      "border-[#ff1493]/30",
      "rounded-none"
    ],
    "input": [
      "bg-[#0a0a1a]",
      "border-2",
      "border-[#ff1493]/30",
      "rounded-none",
      "text-[#00f0ff]",
      "focus:border-[#00f0ff]",
      "focus:shadow-[0_0_15px_rgba(0,240,255,0.4)]",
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
    "description": "Cyberpunk neon button with hot pink glow and sharp edges",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-mono",
        "font-bold",
        "uppercase",
        "tracking-widest",
        "rounded-none",
        "border-2",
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
          "bg-[#ff1493] text-[#0a0a1a]",
          "border-[#ff1493]",
          "shadow-[0_0_20px_rgba(255,20,147,0.5)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-[#00f0ff]",
          "border-[#00f0ff]",
          "shadow-[0_0_15px_rgba(0,240,255,0.3)]"
        ]
      },
      "orange": {
        "id": "orange",
        "label": "Orange",
        "labelZh": "橙色",
        "classes": [
          "bg-transparent text-[#ff6b00]",
          "border-[#ff6b00]",
          "shadow-[0_0_15px_rgba(255,107,0,0.3)]"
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
        "default": "Execute",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_35px_rgba(255,20,147,0.7)]",
        "hover:scale-105",
        "hover:tracking-[0.2em]"
      ],
      "active": [
        "active:scale-[0.96]"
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
    "description": "Dark cyberpunk panel with neon border accents and sharp corners",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#0a0a1a]",
        "border border-[#ff1493]/30",
        "rounded-none",
        "font-mono",
        "text-[#00f0ff]/90",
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
          "shadow-[0_0_15px_rgba(255,20,147,0.2)]"
        ]
      },
      "cyan": {
        "id": "cyan",
        "label": "Cyan",
        "labelZh": "青色",
        "classes": [
          "border-[#00f0ff]/30",
          "shadow-[0_0_15px_rgba(0,240,255,0.2)]"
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
        "hover:shadow-[0_0_30px_rgba(255,20,147,0.4)]",
        "hover:border-[#ff1493]/60"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark neon input with glowing cyan focus and monospace font",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#0a0a1a]",
        "border-2 border-[#ff1493]/30",
        "rounded-none",
        "font-mono",
        "text-[#00f0ff]",
        "placeholder:text-[#ff1493]/30",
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
      "orange": {
        "id": "orange",
        "label": "Orange",
        "labelZh": "橙色",
        "classes": [
          "border-[#ff6b00]/30",
          "text-[#ff6b00]",
          "placeholder:text-[#ff6b00]/30"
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
        "focus:border-[#00f0ff]",
        "focus:shadow-[0_0_15px_rgba(0,240,255,0.4)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 夜间餐厅菜单

霓虹东京风格的深夜食堂界面

```
Create a late-night restaurant menu using Neon Tokyo style:
- Dark background with neon sign decorations
- Menu items with warm orange and pink neon accents
- Category tabs with multi-color neon borders
- Hero section with flickering neon sign effect
- Wet street reflection aesthetic at the bottom
- Japanese text decorations for atmosphere
```

### SaaS 着陆页

生成 霓虹东京风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Neon Tokyo style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 霓虹东京风格的作品集页面

```
Create a portfolio showcase page using Neon Tokyo style with project grid, about section, contact form, and consistent visual language.
```

