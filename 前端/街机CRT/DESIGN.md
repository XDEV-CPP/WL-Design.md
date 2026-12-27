# 街机CRT (Arcade CRT)

**Slug**: `arcade-crt`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: CRT, scanlines, retro gaming, arcade, pixel, neon glow, chromatic aberration, retro, vintage, nostalgic

---

## 简介

80-90年代街机显示器美学，包含扫描线、屏幕曲率、霓虹辉光和RGB色差效果。适合游戏、复古科技、创意项目。

## 设计理念

Arcade CRT 风格再现了80-90年代街机CRT显示器的怀旧辉光。

核心理念：
- 扫描线叠加：所有内容区域使用 repeating-linear-gradient 扫描线效果
- 霓虹辉光：关键元素使用 text-shadow/box-shadow 发光效果
- 像素字体：所有文字使用 monospace 字体
- 极暗背景：近乎纯黑的背景最大化霓虹对比度
- RGB色差：标题使用品红和青色偏移的 text-shadow
- 高饱和度：仅使用高饱和度霓虹色

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#39ff14`
- **次色 (Secondary)**: `#050505`
- **强调色 (Accent)**:
  - Accent 1: `#ff00ff`
  - Accent 2: `#00ffff`
  - Accent 3: `#ff2a2a`
  - Accent 4: `#FFFF00`
  - Accent 5: `#ff8533`

## ✅ 应该做的 (Do's)

- Use scanline overlay on all content areas
- Apply neon glow (text-shadow/box-shadow) to key elements
- Use monospace/pixel fonts for all text
- Keep backgrounds near-black to maximize neon contrast
- Add RGB chromatic aberration on headlines
- Use high-saturation neon colors only

## ❌ 不应该做的 (Don'ts)

- Don't use pastel or muted colors
- Don't use serif or sans-serif body fonts
- Don't use rounded corners larger than 4px
- Don't use subtle shadows - only neon glows
- Don't use gradients that aren't neon-to-dark

## AI 开发规则

```
STYLE: Arcade CRT
TYPE: Retro gaming CRT monitor aesthetic

## 必须遵守

- Use scanline overlay on all content areas
- Apply neon glow (text-shadow/box-shadow) to key elements
- Use monospace/pixel fonts for all text
- Keep backgrounds near-black to maximize neon contrast
- Add RGB chromatic aberration on headlines
- Use high-saturation neon colors only

## 绝对禁止

- Don't use pastel or muted colors
- Don't use serif or sans-serif body fonts
- Don't use rounded corners larger than 4px
- Don't use subtle shadows - only neon glows
- Don't use gradients that aren't neon-to-dark

COLOR RULES:
- Primary: Neon Green (#39ff14)
- Accent 1: Magenta (#ff00ff)
- Accent 2: Cyan (#00ffff)
- Accent 3: Red (#ff2a2a)
- Accent 4: Yellow (#FFFF00)
- Background: Near-black (#050505)

SPECIAL EFFECTS:
- Scanline overlay via CSS repeating-linear-gradient
- RGB chromatic aberration on headings
- Neon flicker animation for atmosphere
- CRT screen curvature hint via vignette

Animation & Interaction Rules:
- Neon Breathing: 悬停时，外发光 (box-shadow) 必须明显膨胀，甚至可以加入微弱的 `animate-pulse` 模拟电压不稳的闪烁感。
- Arcade Button Press: 点击状态 (`:active`) 必须模拟真实的物理街机按键被用力砸下的感觉。使用强烈位移 `active:translate-y-[4px]`，并瞬间改变阴影大小。
- CRT Distortion: 交互时，可以通过改变 text-shadow 的偏移量，瞬间放大 RGB 色差（如洋红和青色分离距离）。
- Instant Feedback: CRT 没有平滑物理惯性，交互响应时间应偏短，如 `duration-100` 或 `duration-150`。
```

## 全局 CSS

```css
/* Arcade CRT Global Styles */
@layer base {
  body {
    @apply bg-[#050505] text-[#39ff14] antialiased;
    background-image:
      repeating-linear-gradient(
        0deg,
        transparent,
        transparent 2px,
        rgba(57, 255, 20, 0.03) 2px,
        rgba(57, 255, 20, 0.03) 4px
      );
  }

  h1, h2, h3 {
    text-shadow: -2px 0 #ff00ff, 2px 0 #00ffff;
  }

  ::selection {
    @apply bg-[#39ff14] text-black;
  }
}

@keyframes crt-flicker {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.98; }
}
@keyframes crt-scanline-move {
  0% { transform: translateY(0); }
  100% { transform: translateY(4px); }
}
@keyframes neon-flicker {
  0%, 19%, 21%, 23%, 25%, 54%, 56%, 100% { opacity: 1; }
  20%, 24%, 55% { opacity: 0.8; }
}
@keyframes rgb-shift {
  0%, 100% { text-shadow: -2px 0 #ff00ff, 2px 0 #00ffff; }
  50% { text-shadow: -3px 0 #ff00ff, 3px 0 #00ffff; }
}
/* Arcade CRT Design Tokens */
:root {
  --arcade-crt-primary: #39ff14;
  --arcade-crt-secondary: #050505;
  --arcade-crt-accent: #ff00ff;
  --arcade-crt-glow: rgba(57, 255, 20, 0.3);
}

.arcade-crt-card {
  position: relative;
  overflow: hidden;
}

.arcade-crt-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(57, 255, 20, 0.05), transparent);
  pointer-events: none;
}

.arcade-crt-card:hover::before {
  opacity: 1;
}

.arcade-crt-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(57, 255, 20, 0.08);
}

.arcade-crt-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.arcade-crt-animate-in {
  animation: arcade-crt-fade-in 0.5s ease-out both;
}

.arcade-crt-focus { outline: 2px solid var(--arcade-crt-primary, currentColor); outline-offset: 2px; }
```

## 组件示例

### 按钮

Arcade CRT 霓虹按钮，带发光效果和像素字体

```jsx
<button className="group relative px-8 py-4 bg-[#39ff14]/10 text-[#39ff14] font-mono text-xl uppercase tracking-[0.2em] border-2 border-[#39ff14] shadow-[0_0_15px_rgba(57,255,20,0.4),inset_0_0_15px_rgba(57,255,20,0.2)] hover:bg-[#39ff14] hover:text-black hover:shadow-[0_0_40px_rgba(57,255,20,0.8),inset_0_0_20px_rgba(57,255,20,0.5)] active:translate-y-[6px] active:shadow-[0_0_10px_rgba(57,255,20,0.5)] transition-all duration-150">
  <span className="group-hover:animate-pulse">INSERT COIN</span>
</button>
```

### 卡片

Arcade CRT 风格的发光边框卡片，带扫描线叠加

```jsx
<div className="group bg-[#0a0a0a] border-2 border-[#39ff14]/30 p-6 relative overflow-hidden hover:border-[#39ff14] hover:shadow-[0_0_30px_rgba(57,255,20,0.2)] hover:-translate-y-1 transition-all duration-200 cursor-crosshair">
  {/* Scanline overlay */}
  <div className="absolute inset-0 bg-[repeating-linear-gradient(0deg,transparent,transparent_2px,rgba(57,255,20,0.05)_2px,rgba(57,255,20,0.05)_4px)] pointer-events-none group-hover:opacity-50 transition-opacity duration-200" />

  <div className="relative">
    <div className="flex items-center gap-3 mb-3">
      <div className="w-3 h-3 bg-[#39ff14] shadow-[0_0_10px_rgba(57,255,20,0.8)] group-hover:animate-ping" />
      <h3 className="text-[#39ff14] font-mono text-xs uppercase tracking-[0.2em]">Game Module</h3>
    </div>
    <h4 className="text-white text-xl font-mono font-bold mb-2 transition-all duration-100 group-hover:text-[#39ff14] group-active:translate-x-[2px]" style={{textShadow: '-2px 0 #ff00ff, 2px 0 #00ffff'}}>
      TITLE HERE
    </h4>
    <p className="text-[#39ff14]/60 font-mono text-sm leading-relaxed group-hover:text-[#39ff14]/90">
      Description text with terminal green tint.
    </p>
  </div>
</div>
```

### 输入框

Arcade CRT 终端风格输入框

```jsx
<div className="space-y-2">
  <label className="block text-[#39ff14] font-mono text-xs uppercase tracking-[0.2em]">Player Name</label>
  <input
    type="text"
    className="w-full px-4 py-3 bg-black border-2 border-[#39ff14]/40 text-[#39ff14] font-mono text-sm placeholder:text-[#39ff14]/30 focus:outline-none focus:border-[#39ff14] focus:shadow-[0_0_15px_rgba(57,255,20,0.3)] transition-all duration-200"
    placeholder="ENTER NAME..."
  />
</div>
```

### 导航栏

Arcade CRT 导航栏，带扫描线和霓虹边框

```jsx
<nav className="bg-[#050505]/95 border-b-2 border-[#39ff14]/30 backdrop-blur-sm px-6 py-3 flex justify-between items-center">
  <span className="text-[#39ff14] font-mono text-sm uppercase tracking-[0.15em]">ARCADE CRT</span>
  <div className="flex gap-6">
    <a className="text-[#00ffff] font-mono text-xs uppercase tracking-widest hover:text-[#00ffff]/70 transition-colors">Games</a>
    <a className="text-[#39ff14]/60 font-mono text-xs uppercase tracking-widest hover:text-[#39ff14] transition-colors">Scores</a>
  </div>
</nav>
```

### Hero 区域

Arcade CRT Hero 区域，带 RGB 色差标题和扫描线

```jsx
<section className="relative bg-[#050505] overflow-hidden px-6 py-20">
  {/* Scanline overlay */}
  <div className="absolute inset-0 bg-[repeating-linear-gradient(0deg,transparent,transparent_2px,rgba(57,255,20,0.03)_2px,rgba(57,255,20,0.03)_4px)] pointer-events-none" />
  <div className="relative max-w-4xl mx-auto text-center">
    <h1 className="text-5xl md:text-7xl font-mono font-bold uppercase tracking-wider text-[#39ff14]" style={{textShadow: '-3px 0 #ff00ff, 3px 0 #00ffff'}}>
      ARCADE CRT
    </h1>
    <p className="mt-4 text-[#00ffff]/70 font-mono text-sm">
      Press Start to Begin
    </p>
  </div>
</section>
```

### 页脚

Arcade CRT 页脚

```jsx
<footer className="bg-[#050505] border-t-2 border-[#39ff14]/20 px-6 py-6">
  <p className="text-[#39ff14]/40 font-mono text-xs text-center uppercase tracking-widest">
    CREDITS: 00 // INSERT COIN
  </p>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#39ff14]/40",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_10px_rgba(57,255,20,0.3)]",
    "md": "shadow-[0_0_20px_rgba(57,255,20,0.5)]",
    "lg": "shadow-[0_0_40px_rgba(57,255,20,0.8)]",
    "none": "shadow-none",
    "hover": "shadow-[0_0_30px_rgba(57,255,20,0.6)]",
    "focus": "shadow-[0_0_15px_rgba(57,255,20,0.5)]",
    "colored": {
      "green": "shadow-[0_0_20px_rgba(57,255,20,0.5)]",
      "magenta": "shadow-[0_0_20px_rgba(255,0,255,0.5)]",
      "cyan": "shadow-[0_0_20px_rgba(0,255,255,0.5)]",
      "red": "shadow-[0_0_20px_rgba(255,42,42,0.5)]",
      "yellow": "shadow-[0_0_20px_rgba(255,255,0,0.5)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "active": "active:scale-[0.98]",
    "hoverScale": "hover:shadow-[0_0_30px_rgba(57,255,20,0.6)] hover:border-[#39ff14]"
  },
  "typography": {
    "heading": "font-mono font-bold uppercase tracking-[0.15em]",
    "body": "font-mono text-sm",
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
      "primary": "bg-[#050505]",
      "secondary": "bg-[#0a0a0a]",
      "accent": [
        "bg-[#39ff14]/10",
        "bg-[#ff00ff]/10",
        "bg-[#00ffff]/10"
      ]
    },
    "text": {
      "primary": "text-[#39ff14]",
      "secondary": "text-[#00ffff]",
      "muted": "text-[#39ff14]/50"
    },
    "button": {
      "primary": "bg-[#39ff14] text-black",
      "secondary": "bg-transparent text-[#00ffff] border-2 border-[#00ffff]",
      "danger": "bg-[#ff2a2a] text-white shadow-[0_0_15px_rgba(255,42,42,0.5)]"
    }
  },
  "forbidden": {
    "classes": [
      "bg-white",
      "bg-gray-50",
      "bg-gray-100",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "font-serif",
      "font-sans",
      "text-gray-900",
      "text-gray-800"
    ],
    "patterns": [
      "^bg-white",
      "^bg-gray-[1-3]",
      "^shadow-(?!\\[)",
      "^rounded-[23]xl",
      "^rounded-full",
      "^font-serif",
      "^font-sans"
    ],
    "reasons": {
      "bg-white": "CRT aesthetic requires near-black backgrounds only",
      "shadow-md": "Use neon glow shadows: shadow-[0_0_20px_rgba(57,255,20,0.5)]",
      "rounded-2xl": "CRT screens have sharp edges (rounded-none)",
      "font-sans": "Use monospace fonts only for CRT terminal aesthetic",
      "font-serif": "Use monospace fonts only for CRT terminal aesthetic"
    }
  },
  "required": {
    "button": [
      "font-mono",
      "uppercase",
      "tracking-wider",
      "border-2",
      "transition-all",
      "duration-200"
    ],
    "card": [
      "bg-[#0a0a0a]",
      "border"
    ],
    "input": [
      "bg-[#050505]",
      "border",
      "text-[#39ff14]",
      "font-mono",
      "focus:border-[#39ff14]",
      "focus:shadow-[0_0_8px_rgba(57,255,20,0.3)]"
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
    "description": "Retro arcade button with green CRT glow",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-mono",
        "uppercase",
        "tracking-wider",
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
            "classes": "px-3 py-1.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-7 py-3 text-base"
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
          "bg-[#39ff14] text-black border-[#39ff14]",
          "shadow-[0_0_10px_rgba(57,255,20,0.4)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-[#39ff14] border-[#39ff14]/60"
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
        "default": "START",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_0_20px_rgba(57,255,20,0.6)]"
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
    "description": "Dark CRT screen panel",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#0a0a0a]",
        "border border-[#39ff14]/30",
        "rounded-none",
        "overflow-hidden"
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
            "classes": "p-7"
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
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "ARCADE",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "INSERT COIN",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#39ff14]/50"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "CRT terminal input with green text",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#050505]",
        "border border-[#39ff14]/40",
        "text-[#39ff14]",
        "placeholder:text-[#39ff14]/30",
        "focus:outline-none",
        "font-mono",
        "rounded-none",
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
            "classes": "px-3 py-1.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2.5 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3 text-base"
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
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "> ENTER COMMAND_",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#39ff14] focus:shadow-[0_0_8px_rgba(57,255,20,0.3)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 街机游戏选择器

带CRT显示器边框和扫描线的游戏选择界面

```
Create an arcade game selector using Arcade CRT style:
- Dark background with scanline overlay
- Neon green game cards with glow borders
- RGB chromatic aberration on game titles
- INSERT COIN button with neon pulse
- Monospace pixel font throughout
```

### 复古高分排行榜

霓虹绿文字在黑色背景上的排行榜

```
Build a retro high-score leaderboard using Arcade CRT style:
- Near-black background with scanline effect
- Neon green text for scores
- Player names in cyan
- Rank numbers in yellow
- Pulsing top-score highlight
```

### 作品集展示

生成 街机CRT风格的作品集页面

```
Create a portfolio showcase page using Arcade CRT style with project grid, about section, contact form, and consistent visual language.
```

