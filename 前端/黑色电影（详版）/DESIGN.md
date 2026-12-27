# 黑色电影 (Film Noir)

**Slug**: `film-noir`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 黑色电影, 明暗对比, 光影, 戏剧, 复古, 神秘, 高对比, retro, vintage, nostalgic

---

## 简介

源自 1940-50 年代经典黑色电影的戏剧性视觉风格。极致的明暗对比、深沉的灰阶层次、斜线光影和神秘氛围，适合故事驱动的产品、摄影作品集和高端品牌。

## 设计理念

Film Noir 风格取自 1940-50 年代好莱坞黑色电影的视觉语言。

核心理念：
- 极致对比：深黑与亮白之间几乎没有中间地带，制造戏剧张力
- 光影叙事：斜线阴影、窗棂光影、聚光灯效果讲述故事
- 灰阶主导：以黑白灰为主色调，仅用极少量点缀色（猩红、金色）
- 排版古典：使用衬线标题 + 无衬线正文，呼应老式报刊美学
- 神秘氛围：信息隐约可见，吸引用户深入探索

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#1a1a1a`
- **次色 (Secondary)**: `#f5f5f0`
- **强调色 (Accent)**:
  - Accent 1: `#c41e3a`
  - Accent 2: `#8b7355`
  - Accent 3: `#d4af37`
  - Accent 4: `#7c3e00`

## ✅ 应该做的 (Do's)

- 背景使用深黑 bg-[#0a0a0a] 或 bg-neutral-950
- 文字使用灰白色 text-neutral-100 text-neutral-300
- 使用衬线字体作标题 font-serif italic
- 卡片使用极微妙的灰色区分层次 bg-neutral-900 bg-neutral-800
- 强调元素使用猩红色 text-[#c41e3a]（极少量）
- 使用线性渐变模拟光影效果
- 边框极细或无边框 border-neutral-800
- hover 效果使用亮度变化而非颜色变化
- 按钮使用 group 包裹，内置光束扫射层 (-translate-x-[200%] → group-hover:translate-x-[200%])
- active:scale-[0.98] 触觉按压确认
- focus:ring-2 focus:ring-neutral-400 focus:ring-offset-2 focus:ring-offset-neutral-950
- 猩红色血线：w-12 h-[2px] bg-[#c41e3a]，group-hover:w-full 扩展（duration-700）

## ❌ 不应该做的 (Don'ts)

- 禁止使用彩色背景
- 禁止使用高饱和度颜色（猩红仅作点缀）
- 禁止使用圆角过大 rounded-2xl+
- 禁止使用卡通/可爱元素
- 禁止使用阴影发光效果
- 禁止使用渐变按钮
- 禁止按钮缺少 active:scale-[0.98]（无触觉确认=按钮如同装饰）
- 禁止 focus:ring 缺少 focus:ring-offset-neutral-950（深色背景上焦点环必须与元素分离才可见）
- 禁止动画 duration 低于 300ms（Noir 节奏是慢戏剧性的，不是利落的）

## AI 开发规则

```
风格：Film Noir
类型：戏剧化的高对比度黑白界面

## 必须遵守

- 背景使用深黑 bg-[#0a0a0a] 或 bg-neutral-950
- 文字使用灰白色 text-neutral-100 text-neutral-300
- 使用衬线字体作标题 font-serif italic
- 卡片使用极微妙的灰色区分层次 bg-neutral-900 bg-neutral-800
- 强调元素使用猩红色 text-[#c41e3a]（极少量）
- 使用线性渐变模拟光影效果
- 边框极细或无边框 border-neutral-800
- hover 效果使用亮度变化而非颜色变化
- 按钮使用 group 包裹，内置光束扫射层 (-translate-x-[200%] → group-hover:translate-x-[200%])
- active:scale-[0.98] 触觉按压确认
- focus:ring-2 focus:ring-neutral-400 focus:ring-offset-2 focus:ring-offset-neutral-950
- 猩红色血线：w-12 h-[2px] bg-[#c41e3a]，group-hover:w-full 扩展（duration-700）

## 绝对禁止

- 禁止使用彩色背景
- 禁止使用高饱和度颜色（猩红仅作点缀）
- 禁止使用圆角过大 rounded-2xl+
- 禁止使用卡通/可爱元素
- 禁止使用阴影发光效果
- 禁止使用渐变按钮
- 禁止按钮缺少 active:scale-[0.98]（无触觉确认=按钮如同装饰）
- 禁止 focus:ring 缺少 focus:ring-offset-neutral-950（深色背景上焦点环必须与元素分离才可见）
- 禁止动画 duration 低于 300ms（Noir 节奏是慢戏剧性的，不是利落的）

## 色彩系统
- 背景：#0a0a0a（近黑色）
- 卡片：neutral-900
- 卡片边框悬停态：从 neutral-800 变为 neutral-600
- 主文字：neutral-100，悬停时通过 group-hover 变为 white
- 次级文字：neutral-400，悬停时通过 group-hover 变为 neutral-300
- 弱化文字：neutral-500
- 深红色点缀：#c41e3a（极少使用）
- 金色点缀：#d4af37（极少使用）
- 边框：neutral-700 至 neutral-800

## 动画与交互规则

- 光束扫过：所有按钮都必须带有 group 类。按钮内部放置一个绝对定位的 div，并使用 bg-gradient-to-r from-transparent via-white/30 to-transparent；光束从 -translate-x-[200%] skew-x-[-20deg] 开始，在 group-hover 时扫至 translate-x-[200%]。使用 transition-transform duration-700 ease-in-out。倾斜会形成斜向的“手电光束”效果。光束移动要缓慢而克制——这是 Noir 的节奏，不是冲刺。
- 强烈的黑白反转：主按钮悬停时使用 hover:bg-neutral-100 hover:text-neutral-950 hover:border-neutral-100。颜色要从暗到亮彻底反转，而非逐渐变浅；这种突变对应40 年代电影中明暗场景的硬切换。
- 百叶窗纹理：卡片添加绝对定位的遮罩 bg-[repeating-linear-gradient(180deg,transparent,transparent_4px,#fff_4px,#fff_6px)]，初始 opacity-0，悬停后转为 group-hover:opacity-[0.06]。效果应几乎不可察觉，像侦探办公室半掩的百叶窗透进的光。
- 深红渗染：卡片放置一条水平线 w-12 h-[2px] bg-[#c41e3a]，并在悬停时通过 group-hover:w-full 展开，过渡使用 duration-700 ease-out。效果应像血色蔓延，也像电影片名下的深红色线条缓缓展开。
- 文字显影：悬停时通过 group-hover 提亮卡片标题和正文（neutral-100→white、neutral-400→neutral-300），使用 transition-colors duration-500。结合百叶窗纹理，营造光线落在文字上的效果。
- 按压反馈：所有按钮都必须使用 active:scale-[0.98]。
- 深色焦点环：始终使用 focus:ring-2 focus:ring-neutral-400 focus:ring-offset-2 focus:ring-offset-neutral-950。
- 慢速缓动：按钮使用 duration-500，卡片使用 duration-700，扫光使用 duration-700 ease-in-out。绝不能使用低于 300ms 的时长——缓慢是 Noir 戏剧张力的一部分。

## 自检清单

生成代码后逐项确认：
1. 所有按钮都包在 group 中，且内部包含扫光 div
2. 所有按钮都有 active:scale-[0.98]
3. 所有可聚焦元素都有 focus:ring-offset-neutral-950
4. 卡片都有百叶窗遮罩（opacity-0 → group-hover:opacity-[0.06]）
5. 卡片都有深红色延展线（w-12 → group-hover:w-full）
6. 没有动画时长低于 300ms
7. 没有使用 rounded-2xl 或更大的圆角
```

## 全局 CSS

```css
/* Film Noir Global Styles */
@layer base {
  body {
    @apply bg-[#0a0a0a] text-neutral-300 antialiased;
  }

  h1, h2, h3 {
    @apply font-serif italic;
  }

  ::selection {
    @apply bg-neutral-300 text-neutral-950;
  }
}

@keyframes noir-spotlight {
  0%, 100% { opacity: 0.05; }
  50% { opacity: 0.1; }
}

@keyframes noir-fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
/* Film Noir Design Tokens */
:root {
  --film-noir-primary: #1a1a1a;
  --film-noir-secondary: #f5f5f0;
  --film-noir-accent: #c41e3a;
  --film-noir-glow: rgba(26, 26, 26, 0.3);
}

.film-noir-card {
  position: relative;
  overflow: hidden;
}

.film-noir-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(26, 26, 26, 0.05), transparent);
  pointer-events: none;
}

.film-noir-card:hover::before {
  opacity: 1;
}

.film-noir-gradient {
  background: linear-gradient(135deg, #1a1a1a, #c41e3a);
}

.film-noir-gradient-text {
  background: linear-gradient(135deg, #1a1a1a, #c41e3a);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.film-noir-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(26, 26, 26, 0.08);
}

.film-noir-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.film-noir-animate-in {
  animation: film-noir-fade-in 0.5s ease-out both;
}
```

## 组件示例

### Noir 按钮

光束扫射按钮：group 包裹，白色对角光束从左扫到右（duration-700），hover 时极端明暗翻转（dark→light），active:scale-[0.98] 触觉确认

```jsx
{/* Primary Noir — light shaft sweep + harsh monochrome swap */}
<button className="
  group relative
  px-6 py-3
  bg-neutral-950 text-neutral-100
  border border-neutral-700
  font-serif italic tracking-widest
  hover:bg-neutral-100 hover:text-neutral-950 hover:border-neutral-100
  focus:outline-none focus:ring-2 focus:ring-neutral-400 focus:ring-offset-2 focus:ring-offset-neutral-950
  active:scale-[0.98]
  transition-colors duration-500
  overflow-hidden
">
  {/* Light shaft — sweeps left to right on group-hover */}
  <div className="
    absolute inset-0
    bg-gradient-to-r from-transparent via-white/30 to-transparent
    -translate-x-[200%] skew-x-[-20deg]
    group-hover:translate-x-[200%]
    transition-transform duration-700 ease-in-out
    pointer-events-none
  " />
  <span className="relative z-10">Investigate</span>
</button>

{/* Ghost Noir */}
<button className="
  group relative
  px-6 py-3
  bg-transparent text-neutral-300
  border border-neutral-600
  font-serif italic tracking-widest
  hover:border-neutral-200 hover:text-neutral-100
  focus:outline-none focus:ring-2 focus:ring-neutral-500 focus:ring-offset-2 focus:ring-offset-neutral-950
  active:scale-[0.98]
  transition-colors duration-500
  overflow-hidden
">
  <div className="
    absolute inset-0
    bg-gradient-to-r from-transparent via-white/15 to-transparent
    -translate-x-[200%] skew-x-[-20deg]
    group-hover:translate-x-[200%]
    transition-transform duration-700 ease-in-out
    pointer-events-none
  " />
  <span className="relative z-10">Read More</span>
</button>

{/* Crimson Accent */}
<button className="
  group relative
  px-6 py-3
  bg-[#c41e3a] text-white
  font-serif italic tracking-widest
  hover:bg-[#a01830]
  focus:outline-none focus:ring-2 focus:ring-[#c41e3a] focus:ring-offset-2 focus:ring-offset-neutral-950
  active:scale-[0.98]
  transition-colors duration-500
  overflow-hidden
">
  <div className="
    absolute inset-0
    bg-gradient-to-r from-transparent via-white/20 to-transparent
    -translate-x-[200%] skew-x-[-20deg]
    group-hover:translate-x-[200%]
    transition-transform duration-700 ease-in-out
    pointer-events-none
  " />
  <span className="relative z-10">Confess</span>
</button>
```

### Noir 卡片

深色层次卡片：群组 hover 时威尼斯百叶窗光纹浮现（opacity-0 → opacity-[0.06]），猩红血线从 w-12 扩展至 full（duration-700），边框照亮

```jsx
<div className="
  group relative
  bg-neutral-900 border border-neutral-800
  p-8
  overflow-hidden
  hover:border-neutral-600
  transition-colors duration-700
  cursor-crosshair
">
  {/* Venetian blinds light pattern — barely visible on hover */}
  <div className="
    absolute inset-0
    opacity-0 group-hover:opacity-[0.06]
    transition-opacity duration-700
    bg-[repeating-linear-gradient(180deg,transparent,transparent_4px,#fff_4px,#fff_6px)]
    pointer-events-none
  " />

  {/* Diagonal light shaft — shifts on hover */}
  <div className="
    absolute -top-20 -right-20 w-40 h-80
    bg-gradient-to-b from-white/5 to-transparent
    rotate-45
    group-hover:from-white/10
    transition-all duration-700
    pointer-events-none
  " />

  <div className="relative">
    <p className="text-neutral-500 text-xs uppercase tracking-[0.2em] mb-3">Case File #47</p>
    <h3 className="text-neutral-100 text-xl font-serif italic mb-3 group-hover:text-white transition-colors duration-500">
      The Last Witness
    </h3>
    <p className="text-neutral-400 text-sm leading-relaxed group-hover:text-neutral-300 transition-colors duration-500">
      The rain hammered against the window as the detective studied the photograph.
      Something didn't add up.
    </p>
    {/* Crimson bleed line — expands from 48px to full width on hover */}
    <div className="mt-6 h-[2px] bg-[#c41e3a] w-12 group-hover:w-full transition-all duration-700 ease-out" />
  </div>
</div>
```

### Noir 输入框

暗色背景输入框，聚焦时底边照亮，焦点环在黑底上可见

```jsx
<div className="space-y-2">
  <label className="block text-neutral-400 text-xs uppercase tracking-[0.2em] font-serif">Subject Name</label>
  <input
    type="text"
    className="
      w-full px-4 py-3
      bg-neutral-950
      border-b border-neutral-700
      text-neutral-100 font-serif
      placeholder:text-neutral-600
      focus:outline-none focus:border-neutral-300
      focus:ring-0
      transition-colors duration-500
    "
    placeholder="Enter name..."
  />
</div>
```

### Noir 导航

近黑色导航栏，衬线链接 hover 时亮度提升

```jsx
<nav className="bg-[#0a0a0a] border-b border-neutral-800 px-8 py-4">
  <div className="max-w-6xl mx-auto flex items-center justify-between">
    <span className="text-neutral-100 font-serif italic text-lg tracking-widest">THE AGENCY</span>
    <div className="flex items-center gap-8">
      <a href="#" className="text-xs uppercase tracking-[0.2em] text-neutral-500 hover:text-neutral-200 transition-colors duration-500 font-sans">Cases</a>
      <a href="#" className="text-xs uppercase tracking-[0.2em] text-neutral-500 hover:text-neutral-200 transition-colors duration-500 font-sans">Archive</a>
      <a href="#" className="text-xs uppercase tracking-[0.2em] text-neutral-500 hover:text-neutral-200 transition-colors duration-500 font-sans">Contact</a>
    </div>
    <button className="
      group relative
      px-5 py-2
      bg-neutral-950 text-neutral-200 text-xs
      border border-neutral-700
      font-sans uppercase tracking-[0.15em]
      hover:bg-neutral-100 hover:text-neutral-950 hover:border-neutral-100
      focus:outline-none focus:ring-2 focus:ring-neutral-400 focus:ring-offset-2 focus:ring-offset-neutral-950
      active:scale-[0.98]
      transition-colors duration-500
      overflow-hidden
    ">
      <div className="absolute inset-0 bg-gradient-to-r from-transparent via-white/25 to-transparent -translate-x-[200%] skew-x-[-20deg] group-hover:translate-x-[200%] transition-transform duration-700 ease-in-out pointer-events-none" />
      <span className="relative z-10">Inquire</span>
    </button>
  </div>
</nav>
```

### Hero 区块

Film Noir Hero：聚光灯效果 + 对角光柱 + 极端明暗对比 + 衬线斜体大标题

```jsx
<section className="
  relative min-h-screen
  flex items-center justify-center
  bg-[#0a0a0a]
  overflow-hidden
">
  {/* Spotlight radial from top-left */}
  <div className="absolute top-0 left-0 w-[600px] h-[600px] bg-[radial-gradient(ellipse_at_top_left,rgba(255,255,255,0.07)_0%,transparent_70%)] pointer-events-none" />
  {/* Diagonal venetian blind shadow strips */}
  <div className="absolute inset-0 bg-[repeating-linear-gradient(115deg,transparent,transparent_80px,rgba(0,0,0,0.3)_80px,rgba(0,0,0,0.3)_82px)] pointer-events-none" />

  <div className="relative z-10 text-center max-w-4xl px-8">
    <p className="text-neutral-500 text-xs uppercase tracking-[0.4em] mb-8 font-sans">A Story of Shadows</p>
    <h1 className="text-6xl md:text-8xl font-serif italic text-neutral-100 leading-tight mb-6 tracking-tight">
      When the City<br />
      <span className="text-[#c41e3a]">Never Sleeps</span>
    </h1>
    <div className="w-24 h-px bg-neutral-600 mx-auto mb-8" />
    <p className="text-neutral-400 text-lg font-serif italic max-w-lg mx-auto mb-12 leading-relaxed">
      Every shadow tells a story. Every light reveals a secret.
    </p>
    <button className="
      group relative
      px-10 py-4
      bg-neutral-100 text-neutral-950
      font-serif italic tracking-widest text-sm
      hover:bg-white
      focus:outline-none focus:ring-2 focus:ring-neutral-400 focus:ring-offset-2 focus:ring-offset-neutral-950
      active:scale-[0.98]
      transition-colors duration-500
      overflow-hidden
    ">
      <div className="absolute inset-0 bg-gradient-to-r from-transparent via-white/60 to-transparent -translate-x-[200%] skew-x-[-20deg] group-hover:translate-x-[200%] transition-transform duration-700 ease-in-out pointer-events-none" />
      <span className="relative z-10">Begin Investigation</span>
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-b",
    "color": "border-neutral-800",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "shadow-lg",
    "focus": "ring-1 ring-neutral-600",
    "colored": {
      "crimson": "shadow-[0_4px_20px_rgba(196,30,58,0.2)]",
      "gold": "shadow-[0_4px_20px_rgba(212,175,55,0.15)]"
    }
  },
  "interaction": {
    "transition": "transition-colors duration-500",
    "active": "active:scale-95",
    "hoverScale": "hover:bg-neutral-800/80"
  },
  "typography": {
    "heading": "font-serif italic",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-8xl",
      "h1": "text-4xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-20 md:py-32",
    "container": "px-8 md:px-12",
    "card": "p-8",
    "gap": {
      "sm": "gap-4",
      "md": "gap-6",
      "lg": "gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#0a0a0a]",
      "secondary": "bg-neutral-900",
      "accent": [
        "bg-neutral-800",
        "bg-[#c41e3a]"
      ]
    },
    "text": {
      "primary": "text-neutral-100",
      "secondary": "text-neutral-400",
      "muted": "text-neutral-600"
    },
    "button": {
      "primary": "bg-neutral-100 text-neutral-950",
      "secondary": "bg-transparent border border-neutral-500 text-neutral-300",
      "danger": "bg-[#c41e3a] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "bg-blue-",
      "bg-green-",
      "bg-pink-",
      "bg-purple-",
      "bg-yellow-",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "shadow-[0_0_",
      "text-shadow",
      "bg-gradient-to-r from-pink",
      "bg-gradient-to-r from-blue",
      "animate-bounce",
      "animate-spin"
    ],
    "patterns": [
      "^bg-(?:blue|green|pink|purple|yellow|cyan|teal|indigo|violet|fuchsia)-",
      "^rounded-(?:2xl|3xl|full)",
      "^shadow-\\[0_0_",
      "^animate-(?:bounce|spin|wiggle)"
    ],
    "reasons": {
      "bg-blue-": "Film Noir uses grayscale only; no colored backgrounds",
      "rounded-2xl": "Film Noir uses sharp corners or minimal rounding",
      "shadow-[0_0_": "No glow effects; use directional shadows for drama",
      "animate-bounce": "Playful animations break the noir atmosphere"
    }
  },
  "required": {
    "button": [
      "font-serif",
      "tracking-wide",
      "transition-all"
    ],
    "card": [
      "bg-neutral-900",
      "overflow-hidden"
    ],
    "input": [
      "bg-[#0a0a0a]",
      "font-serif",
      "focus:outline-none",
      "focus:border-neutral-400"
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
    "description": "Dramatic high-contrast button with serif accents",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "tracking-wide",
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
            "classes": "px-4 py-1.5 text-sm"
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
          "bg-neutral-100 text-neutral-950"
        ]
      },
      "danger": {
        "id": "danger",
        "label": "Danger",
        "labelZh": "警告",
        "classes": [
          "bg-[#c41e3a] text-white"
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
        "default": "Enter",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-neutral-200"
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
    "description": "Dark dramatic card with stark contrast",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-neutral-900",
        "border border-neutral-700",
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
        "classes": []
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Film Noir",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Shadows and intrigue",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-neutral-500"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark input with high-contrast focus state",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#0a0a0a]",
        "border border-neutral-700",
        "text-neutral-100",
        "placeholder:text-neutral-500",
        "focus:outline-none",
        "font-serif",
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
            "classes": "px-5 py-3 text-lg"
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
        "default": "Search...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-neutral-400"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 侦探故事集

黑白灰调的故事驱动作品展示

```
Create a detective story portfolio using Film Noir style:
- Near-black background with subtle grey card layers
- Serif italic headings for dramatic titles
- Diagonal light shaft effects across cards
- Minimal crimson accent lines for emphasis
- Uppercase tracking labels for metadata
- Vintage newspaper-inspired typography
- Mysterious atmospheric hover effects
```

### SaaS 着陆页

生成 黑色电影风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Film Noir style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 黑色电影风格的作品集页面

```
Create a portfolio showcase page using Film Noir style with project grid, about section, contact form, and consistent visual language.
```

