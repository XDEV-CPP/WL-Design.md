# 赛博朋克霓虹 (Cyberpunk Neon)

**Slug**: `cyberpunk-neon`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 赛博朋克, 霓虹, 未来, 发光, 游戏, 科技, expressive, bold, vibrant, 表现力

---

## 简介

未来感十足的赛博朋克风格，霓虹发光效果、深色背景、高科技感的 UI 元素。适合游戏、科技产品、创意工作室。

## 设计理念

Cyberpunk Neon 风格来源于赛博朋克科幻美学，通过霓虹发光、深色背景和高对比度创造未来感。

核心理念：
- 霓虹发光：核心元素使用发光效果突出
- 深色主导：近乎纯黑的背景让霓虹更加醒目
- 高科技感：使用网格、扫描线等元素增加科技感
- 色彩冲击：青色、品红、黄色等高饱和度颜色

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#00ffff`
- **次色 (Secondary)**: `#0a0a0f`
- **强调色 (Accent)**:
  - Accent 1: `#ff00ff`
  - Accent 2: `#ffff00`
  - Accent 3: `#00ff00`
  - Accent 4: `#ff0506`

## ✅ 应该做的 (Do's)

- 背景使用深色 bg-[#0a0a0f] 或 bg-gray-950
- 使用 shadow-[0_0_20px_rgba(0,255,255,0.5)] 创造发光效果
- 文字发光 [text-shadow:0_0_10px_currentColor]
- 边框发光 border border-cyan-400 shadow-[0_0_10px_rgba(0,255,255,0.3)]
- 使用扫描线背景效果增加科技感
- 按钮悬停增强发光 hover:shadow-[0_0_30px_rgba(0,255,255,0.7)]
- 渐变文字 bg-gradient-to-r from-cyan-400 to-purple-500 bg-clip-text text-transparent

## ❌ 不应该做的 (Don'ts)

- 禁止使用浅色/白色背景
- 禁止使用低饱和度颜色
- 禁止使用暖色调（除非作为警告/错误色）
- 禁止圆角过大 rounded-2xl, rounded-3xl
- 禁止使用柔和/温暖的设计语言

## AI 开发规则

```
风格：Cyberpunk Neon
类型：未来感科幻界面

必须使用：
- 深色背景：bg-[#0a0a0f] 或 bg-gray-950
- 霓虹发光阴影：shadow-[0_0_20px_rgba(0,255,255,0.5)]
- 文字发光：style={{textShadow: '0 0 10px currentColor'}}
- 发光边框：border border-cyan-400 shadow-[0_0_10px...]
- 高饱和度颜色：cyan-400、fuchsia-500、yellow-400
- 科技感文字使用 font-mono
- 标签使用 uppercase tracking-wider

必须避免：
- 浅色/白色背景
- 低饱和度颜色
- 普通阴影（shadow-md）
- 暖色调配色
- 过大的圆角（rounded-2xl 及以上）
- 柔和/亲和的设计语言

配色规则：
- 主色：青色 (#00ffff)
- 强调色：品红 (#ff00ff)
- 背景：近黑色 (#0a0a0f)
- 文字：带发光效果的白色
- 边框：主色调发光

特殊效果：
- 扫描线叠加层，营造科技感
- 使用 animate-pulse 制造脉冲元素
- hover 时发光增强

---

## 绝对禁止

- 禁止使用浅色/白色背景
- 禁止使用低饱和度颜色
- 禁止使用暖色调（除非作为警告/错误色）
- 禁止圆角过大 rounded-2xl, rounded-3xl
- 禁止使用柔和/温暖的设计语言

## 必须遵守

- 背景使用深色 bg-[#0a0a0f] 或 bg-gray-950
- 使用 shadow-[0_0_20px_rgba(0,255,255,0.5)] 创造发光效果
- 文字发光 [text-shadow:0_0_10px_currentColor]
- 边框发光 border border-cyan-400 shadow-[0_0_10px_rgba(0,255,255,0.3)]
- 使用扫描线背景效果增加科技感
- 按钮悬停增强发光 hover:shadow-[0_0_30px_rgba(0,255,255,0.7)]
- 渐变文字 bg-gradient-to-r from-cyan-400 to-purple-500 bg-clip-text text-transparent

## 动效规则

### 交互物理
- **Unstable Neon**：发光效果可以带有轻微脉冲，谨慎使用 `animate-pulse`。禁止高频闪烁影响可读性。
- **Glitch Press**：active 状态使用偏移位移 + 颜色反转，而不是缩放。例如：`active:translate-x-[2px] active:-translate-y-[1px] active:text-fuchsia-400`
- **CRT Scanline**：卡片在 hover 时提升扫描线密度/可见度，模拟终端扫描效果。
- **Fast & Raw**：常规交互使用 `duration-100` 到 `duration-150`；只有扫光效果可以放宽到 `duration-300`。

### 时长参考
| 交互 | 时长 | 缓动 |
|-------------|----------|--------|
| 按钮 hover | 100-150ms | ease-out |
| 发光脉冲 | 2-3s | ease-in-out（循环） |
| 扫光 | 150-300ms | ease-out |
| Glitch Press | 瞬间 | — |

---

## 排版

| 元素 | 类名 |
|---------|---------|
| 标题 | font-mono font-bold uppercase tracking-[0.2em] |
| 标签 | text-xs font-mono uppercase tracking-wider |
| 正文 | font-mono text-sm |
| 代码/数据 | font-mono tabular-nums |

---

## 禁止使用的模式

| 模式 | 原因 |
|---------|--------|
| 浅色/白色背景 | 破坏霓虹的可见度 |
| 低饱和度颜色 | 失去赛博朋克的强度感 |
| shadow-md, shadow-lg | 不使用模糊阴影——只用发光 |
| 暖色调配色 | 与冷峻科技美学相悖 |
| rounded-2xl, rounded-3xl | 过于柔和，缺乏科技感 |
| 柔和/亲和的语言 | 破坏沉浸感 |
| active 状态使用 scale 变换 | 应改用 glitch 偏移 |

---

## 自检清单

输出代码前请逐项确认：
- [ ] 背景是近黑色（#0a0a0f 或 bg-gray-950）
- [ ] 霓虹发光使用 shadow-[0_0_Xpx_rgba(...)] 格式
- [ ] 文字在合适的地方带有 textShadow 发光效果
- [ ] 仅使用高饱和度颜色（青、品红、黄、绿）
- [ ] 所有文字元素都使用 font-mono
- [ ] Active 状态使用 glitch 偏移，而不是 scale
- [ ] 圆角是 rounded-sm 或 rounded-none
- [ ] 过渡要快：duration-100 到 duration-150
```

## 全局 CSS

```css
/* Cyberpunk Neon Global Styles */
@layer base {
  body {
    @apply bg-[#0a0a0f] text-white antialiased;
    background-image:
      linear-gradient(transparent 50%, rgba(0, 255, 255, 0.02) 50%);
    background-size: 100% 4px;
  }

  h1, h2, h3 {
    text-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
  }

  ::selection {
    @apply bg-cyan-400 text-black;
  }
}

@keyframes neon-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}
/* Cyberpunk Neon Design Tokens */
:root {
  --cyberpunk-neon-primary: #00ffff;
  --cyberpunk-neon-secondary: #0a0a0f;
  --cyberpunk-neon-accent: #ff00ff;
  --cyberpunk-neon-glow: rgba(0, 255, 255, 0.3);
}

.cyberpunk-neon-card {
  position: relative;
  overflow: hidden;
}

.cyberpunk-neon-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(0, 255, 255, 0.05), transparent);
  pointer-events: none;
}

.cyberpunk-neon-card:hover::before {
  opacity: 1;
}

.cyberpunk-neon-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 255, 255, 0.08);
}

.cyberpunk-neon-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.cyberpunk-neon-animate-in {
  animation: cyberpunk-neon-fade-in 0.5s ease-out both;
}

.cyberpunk-neon-hover-lift { transition: transform 0.3s ease; }

.cyberpunk-neon-hover-lift:hover { transform: translateY(-2px); }

.cyberpunk-neon-focus { outline: 2px solid var(--cyberpunk-neon-primary, currentColor); outline-offset: 2px; }
```

## 组件示例

### 按钮

Cyberpunk 风格的霓虹按钮

```jsx
<button className="group relative px-6 py-3 bg-transparent border border-cyan-400 text-cyan-300 rounded-sm font-mono text-sm uppercase tracking-[0.18em] shadow-[0_0_10px_rgba(0,255,255,0.4),inset_0_0_10px_rgba(0,255,255,0.15)] hover:bg-cyan-400/15 hover:shadow-[0_0_26px_rgba(0,255,255,0.8),inset_0_0_18px_rgba(0,255,255,0.35)] hover:text-cyan-100 active:translate-x-[2px] active:-translate-y-[1px] active:border-fuchsia-500 active:text-fuchsia-400 active:shadow-[0_0_8px_rgba(255,0,255,0.75)] transition-all duration-100 overflow-hidden motion-reduce:transition-none">
  <span className="absolute inset-y-0 -left-1/3 w-1/3 bg-gradient-to-r from-transparent via-cyan-300/40 to-transparent skew-x-12 group-hover:left-[120%] transition-all duration-150" />
  <span className="relative z-10 drop-shadow-[0_0_8px_currentColor] group-hover:animate-pulse">Initialize</span>
</button>
```

### 卡片

Cyberpunk 风格的发光卡片

```jsx
<div className="group bg-gray-950 border border-cyan-400/30 rounded-sm p-6 shadow-[0_0_15px_rgba(0,255,255,0.15)] hover:shadow-[0_0_30px_rgba(0,255,255,0.45)] hover:border-cyan-300 transition-all duration-150 relative overflow-hidden">
  {/* Scan line effect */}
  <div className="absolute inset-0 bg-[linear-gradient(transparent_50%,rgba(0,255,255,0.03)_50%)] bg-[length:100%_4px] pointer-events-none opacity-60 group-hover:opacity-100 group-hover:bg-[length:100%_2px] transition-all duration-150" />
  <div className="absolute inset-0 opacity-0 group-hover:opacity-100 bg-[radial-gradient(circle_at_top,rgba(255,0,255,0.12),transparent_45%)] pointer-events-none transition-opacity duration-150" />

  <div className="relative">
    <div className="flex items-center gap-3 mb-4">
      <div className="w-2 h-2 rounded-none bg-cyan-400 shadow-[0_0_10px_rgba(0,255,255,0.8)] group-hover:animate-ping" />
      <h3 className="text-cyan-400 font-mono uppercase tracking-[0.2em] text-xs group-hover:text-white transition-colors duration-150">System Module</h3>
    </div>
    <h4 className="text-white text-xl font-bold mb-3 group-hover:drop-shadow-[0_0_10px_rgba(255,255,255,0.8)] group-active:translate-x-[1px] transition-all duration-150">
      Neural Interface
    </h4>
    <p className="text-gray-400 leading-relaxed font-mono text-sm group-hover:text-cyan-400/80 transition-colors duration-150">
      &gt; Advanced cybernetic enhancement module operational.
    </p>
  </div>
</div>
```

### 输入框

Cyberpunk 风格的输入框

```jsx
<div className="space-y-2">
  <label className="block text-cyan-400 font-mono text-xs uppercase tracking-wider">Access Code</label>
  <div className="relative">
    <input
      type="text"
      className="w-full px-4 py-3 bg-gray-950 border border-cyan-400/30 rounded-lg text-cyan-400 font-mono placeholder:text-cyan-400/30 focus:outline-none focus:border-cyan-400 focus:shadow-[0_0_15px_rgba(0,255,255,0.3)] transition-all duration-300"
      placeholder="Enter credentials..."
    />
    <div className="absolute right-3 top-1/2 -translate-y-1/2 w-2 h-2 rounded-full bg-cyan-400 shadow-[0_0_10px_rgba(0,255,255,0.8)] animate-pulse" />
  </div>
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-cyan-400/30",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_10px_rgba(0,255,255,0.3)]",
    "md": "shadow-[0_0_15px_rgba(0,255,255,0.4)]",
    "lg": "shadow-[0_0_25px_rgba(0,255,255,0.5)]",
    "none": "shadow-none",
    "hover": "shadow-[0_0_30px_rgba(0,255,255,0.6)]",
    "focus": "shadow-[0_0_20px_rgba(0,255,255,0.5)]",
    "colored": {
      "cyan": "shadow-[0_0_20px_rgba(0,255,255,0.5)]",
      "magenta": "shadow-[0_0_20px_rgba(255,0,255,0.5)]",
      "yellow": "shadow-[0_0_20px_rgba(255,255,0,0.5)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:scale-95",
    "hoverScale": "hover:shadow-[0_0_30px_rgba(0,255,255,0.6)]"
  },
  "typography": {
    "heading": "font-bold",
    "body": "font-mono",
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
      "primary": "bg-[#0a0a0f]",
      "secondary": "bg-gray-950",
      "accent": [
        "bg-cyan-400",
        "bg-fuchsia-500",
        "bg-yellow-400"
      ]
    },
    "text": {
      "primary": "text-white",
      "secondary": "text-cyan-400",
      "muted": "text-gray-400"
    },
    "button": {
      "primary": "bg-cyan-400 text-black",
      "secondary": "bg-transparent text-cyan-400 border border-cyan-400",
      "danger": "bg-red-500 text-white shadow-[0_0_15px_rgba(255,0,0,0.5)]"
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
      "text-gray-900",
      "rounded-2xl",
      "rounded-3xl"
    ],
    "patterns": [
      "^bg-white",
      "^bg-gray-[1-3]",
      "^bg-slate-[1-3]",
      "^shadow-(?!\\[)",
      "^rounded-[23]xl"
    ],
    "reasons": {
      "bg-white": "Cyberpunk uses dark backgrounds only",
      "shadow-md": "Use neon glow shadows: shadow-[0_0_20px_rgba(0,255,255,0.5)]",
      "rounded-2xl": "Keep corners subtle (rounded-lg max)"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-mono",
      "uppercase",
      "tracking-wider",
      "transition-all",
      "duration-300"
    ],
    "card": [
      "bg-gray-950",
      "border",
      "border-cyan-400/30",
      "rounded-lg"
    ],
    "input": [
      "bg-gray-950",
      "border",
      "border-cyan-400/30",
      "rounded-lg",
      "text-cyan-400",
      "font-mono",
      "focus:border-cyan-400",
      "focus:shadow-[0_0_15px_rgba(0,255,255,0.3)]"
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
    "description": "Neon-glow button with dark background, cyan/magenta accents and sharp edges",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-mono",
        "font-bold",
        "uppercase",
        "tracking-wider",
        "rounded-lg",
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
          "bg-cyan-400 text-black",
          "shadow-[0_0_15px_rgba(0,255,255,0.4)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-cyan-400",
          "border border-cyan-400",
          "shadow-[0_0_10px_rgba(0,255,255,0.3)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-fuchsia-500",
          "border border-fuchsia-500",
          "shadow-[0_0_10px_rgba(255,0,255,0.3)]"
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
        "hover:shadow-[0_0_30px_rgba(0,255,255,0.6)]",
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
    "description": "Dark card panel with neon border glow and cyberpunk aesthetic",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-gray-950",
        "border border-cyan-400/30",
        "rounded-lg",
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
          "shadow-[0_0_15px_rgba(0,255,255,0.2)]"
        ]
      },
      "magenta": {
        "id": "magenta",
        "label": "Magenta",
        "labelZh": "品红",
        "classes": [
          "border-fuchsia-500/30",
          "shadow-[0_0_15px_rgba(255,0,255,0.2)]"
        ]
      },
      "terminal": {
        "id": "terminal",
        "label": "Terminal",
        "labelZh": "终端",
        "classes": [
          "bg-[#0a0a0f]",
          "border-lime-400/30",
          "shadow-[0_0_15px_rgba(132,204,22,0.2)]"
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
        "hover:shadow-[0_0_25px_rgba(0,255,255,0.4)]",
        "hover:border-cyan-400/50"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark neon input with glowing focus state and monospace font",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-gray-950",
        "border border-cyan-400/30",
        "rounded-lg",
        "font-mono",
        "text-cyan-400",
        "placeholder:text-gray-500",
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
      "magenta": {
        "id": "magenta",
        "label": "Magenta",
        "labelZh": "品红",
        "classes": [
          "border-fuchsia-500/30",
          "text-fuchsia-400",
          "placeholder:text-fuchsia-400/40"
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
        "focus:border-cyan-400",
        "focus:shadow-[0_0_15px_rgba(0,255,255,0.3)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed bg-gray-900"
      ]
    }
  }
}
```

## 示例提示词

### 游戏界面

生成赛博朋克风格游戏 UI

```
Create a game interface using Cyberpunk Neon style:
- Dark background with scan line effect
- Neon glowing HUD elements
- Stats cards with cyan borders and glow
- Action buttons with pulse animation
- Futuristic font-mono typography
- Magenta accent for alerts/warnings
```

### SaaS 着陆页

生成 赛博朋克霓虹风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Cyberpunk Neon style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 赛博朋克霓虹风格的作品集页面

```
Create a portfolio showcase page using Cyberpunk Neon style with project grid, about section, contact form, and consistent visual language.
```

