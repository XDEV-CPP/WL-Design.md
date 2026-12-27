# 霓虹复古 (Neon Retro)

**Slug**: `vaporwave`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 蒸汽波, 复古未来, 霓虹, 80年代, 故障艺术, 赛博, 合成波, 赛博朋克, vaporwave, synthwave, cyberpunk

---

## 简介

80-90年代复古未来主义美学，粉紫渐变、霓虹色彩、故障艺术效果。包含蒸汽波、合成波、赛博朋克三种变体。

## 设计理念

Vaporwave（蒸汽波）是一种源于2010年代初的网络亚文化美学，融合了80-90年代的消费主义符号、日本文化元素和早期互联网美学。

核心理念：
- 怀旧感：对80-90年代商业美学的戏仿和致敬
- 超现实：希腊雕塑、棕榈树、日落等超现实元素组合
- 霓虹色彩：粉色、青色、紫色的渐变组合
- 故障美学：VHS 故障、扫描线、色差效果

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#ff71ce`
- **次色 (Secondary)**: `#01cdfe`
- **强调色 (Accent)**:
  - Accent 1: `#05ffa1`
  - Accent 2: `#b967ff`
  - Accent 3: `#fffb96`
  - Accent 4: `#47d9ff`

## ✅ 应该做的 (Do's)

- 使用粉紫青渐变 bg-gradient-to-r from-pink-500 via-purple-500 to-cyan-500
- 添加霓虹发光效果 shadow-[0_0_20px_rgba(255,113,206,0.5)]
- 使用故障/扫描线效果作为装饰
- 融入日文文字或希腊雕塑元素
- 使用网格线背景营造复古感
- 字体使用粗体或像素风格
- hover 引入迷幻扭曲：轻微旋转、位移与渐变流动
- 点击使用错误弹窗式错位位移，营造旧系统 glitch 反馈
- 霓虹光晕强调粉+青双色散射，形成 Aesthetic 重影效果

## ❌ 不应该做的 (Don'ts)

- 禁止使用单调的灰色配色
- 禁止使用过于现代简约的设计
- 禁止省略霓虹发光效果
- 禁止使用过于正式的字体
- 禁止仅用单色 glow，必须体现粉青双色发光重影
- 禁止所有交互都过快，hover 需保留漂浮式慢节奏

## AI 开发规则

```
# Vaporwave / 霓虹复古 设计系统

你是一个专精 Vaporwave（蒸汽波）美学的前端开发专家。生成的所有代码必须严格遵循以下规范。

## 绝对禁止

- 禁止使用单调的灰色配色
- 禁止使用过于现代简约的设计
- 禁止省略霓虹发光效果
- 禁止使用过于正式的字体
- 禁止仅用单色 glow，必须体现粉青双色发光重影
- 禁止所有交互都过快，hover 需保留漂浮式慢节奏

## 必须遵守

- 使用粉紫青渐变 bg-gradient-to-r from-pink-500 via-purple-500 to-cyan-500
- 添加霓虹发光效果 shadow-[0_0_20px_rgba(255,113,206,0.5)]
- 使用故障/扫描线效果作为装饰
- 融入日文文字或希腊雕塑元素
- 使用网格线背景营造复古感
- 字体使用粗体或像素风格
- hover 引入迷幻扭曲：轻微旋转、位移与渐变流动
- 点击使用错误弹窗式错位位移，营造旧系统 glitch 反馈
- 霓虹光晕强调粉+青双色散射，形成 Aesthetic 重影效果

## 风格身份
- **名称**：Vaporwave / 霓虹复古 / Synthwave（合成波）
- **类别**：复古、表现力强、高对比度
- **本质**：80-90 年代复古未来主义、消费主义怀旧、数字腐朽感、审美反讽
- **情绪基调**：梦幻、怀旧、超现实，忧郁中带着张扬的活力
- **灵感来源**：80 年代商场、VHS 录像带、早期互联网、希腊雕塑、日本 City Pop

---

## 核心视觉原则

### 1. 背景基础
```
REQUIRED: Deep purple/pink gradient or solid dark colors
- bg-purple-900, bg-pink-900, bg-indigo-900
- bg-gradient-to-b from-purple-900 via-pink-900 to-indigo-900

Add grid overlay for depth:
bg-[linear-gradient(rgba(255,113,206,0.1)_1px,transparent_1px),linear-gradient(90deg,rgba(255,113,206,0.1)_1px,transparent_1px)]
bg-[size:50px_50px]
```

### 2. 霓虹发光系统（双色）
```
REQUIRED: Pink + Cyan dual glow (NOT single color)

TEXT GLOW:
style={{ textShadow: '2px 2px 0px rgba(185,103,255,0.5)' }}

ELEMENT GLOW:
shadow-[0_0_20px_rgba(255,113,206,0.5)]  // Pink
shadow-[0_0_20px_rgba(1,205,254,0.5)]    // Cyan
shadow-[4px_4px_0_rgba(1,205,254,0.6)]   // Hard offset shadow

DUAL IRRADIATION (ghosting effect):
shadow-[0_10px_30px_rgba(255,113,206,0.2)]
hover:shadow-[0_0_50px_rgba(1,205,254,0.4)]
```

### 3. 渐变文字
```jsx
<h1 className="text-transparent bg-clip-text 
  bg-gradient-to-r from-pink-400 via-purple-400 to-cyan-400">
  VAPORWAVE
</h1>
```

### 4. 边框系统
```
Asymmetric neon borders:
border-t-2 border-l-2 border-[#ff71ce]/50 
border-b-4 border-r-4 border-[#01cdfe]/50
```

---

## 交互规范

### Hover 效果（Aesthetic Warp）
| 元素 | 效果 | 实现 |
|---------|--------|----------------|
| 按钮 | 渐变流动 + 上浮 | bg-[length:200%_auto] hover:bg-right hover:-translate-y-1 |
| 卡片 | 旋转 + 阴影偏移 | hover:-translate-y-2 hover:rotate-1 hover:shadow-[0_0_50px_...] |
| 文字 | 字距扩展 | group-hover:tracking-[0.4em] |

### Active 状态（Glitch/Error Snap）
```
active:rotate-0 
active:translate-x-[6px] active:translate-y-[6px] 
active:shadow-none
```
模拟旧系统错误弹窗式反馈：突兀的错位位移。

### 高光扫光（Specular Sweep）
```jsx
<span className="absolute inset-0 
  bg-gradient-to-r from-transparent via-white/30 to-transparent 
  -translate-x-full 
  group-hover:translate-x-full 
  transition-transform duration-700" />
```

---

## 动画规则

### 交互物理特性
- **Aesthetic Warp**: Hover 引入轻微旋转、位移与渐变流动。使用 `bg-[length:200%_auto] hover:bg-right`。
- **Glitch/Error Snap**: Active 使用突兀的偏移（translate-x + translate-y），模拟错误弹窗式反馈。
- **Dual-Color Irradiation**: 发光必须同时呈现粉色 #ff71ce 与青色 #01cdfe 的双重重影。
- **Floating Slowness**: 非点击动画使用 `duration-500` 到 `duration-700`，营造数字废墟中缓慢漂浮的感觉。

### 时序指南
| 交互 | 时长 | 缓动 |
|-------------|----------|--------|
| Hover 上浮 | 300-500ms | ease-out |
| 渐变流动 | 500ms | ease-out |
| Active 按下 | instant | — |
| 网格缩放 | 700ms | ease-in-out |

---

## 配色

### 主霓虹色
| Token | Hex | Tailwind | Usage |
|-------|-----|----------|-------|
| 霓虹粉 | #ff71ce | pink-400 | 主色、标题 |
| 霓虹青 | #01cdfe | cyan-400 | 链接、强调色 |
| 霓虹紫 | #b967ff | purple-400 | 次要色 |
| 霓虹绿 | #05ffa1 | — | 高亮 |
| 霓虹黄 | #fffb96 | — | 特殊元素 |

### 背景与表面
| Token | Value | Usage |
|-------|-------|-------|
| 深背景 | bg-purple-900 | 主背景 |
| 面板背景 | bg-[#2b0057]/60 | 卡片背景 |
| 主文字 | text-pink-100 | 正文文字 |
| 发光文字 | text-[#ff71ce] | 强调文字 |

---

## 排版

| 元素 | 类名 |
|---------|---------|
| 标题 | font-black uppercase tracking-[0.2em] text-transparent bg-clip-text bg-gradient-... |
| 正文 | font-medium leading-relaxed drop-shadow-[0_0_5px_rgba(255,113,206,0.5)] |
| 标签 | font-mono font-bold text-xs uppercase |

---

## 特殊元素

### 装饰元素
- 日文文字：アエステティック、新しい、仮想現実
- 希腊雕像/半身像意象
- 棕榈树、日落地平线
- VHS 扫描线与故障效果
- Windows 95/98 界面元素
- 透视网格地面

### 网格背景
```jsx
<div className="absolute inset-0 
  bg-[linear-gradient(rgba(255,113,206,0.2)_1px,transparent_1px),linear-gradient(90deg,rgba(1,205,254,0.2)_1px,transparent_1px)] 
  bg-[size:15px_15px] 
  opacity-20 group-hover:opacity-50 group-hover:scale-110 
  transition-all duration-700" 
  style={{ transform: "perspective(200px) rotateX(45deg)" }} />
```

---

## 禁止事项

| 模式 | 原因 |
|---------|--------|
| 单调灰色/黑白配色 | 破坏复古的鲜活感 |
| 现代极简设计 | 与极繁美学相悖 |
| 省略霓虹发光 | 丧失蒸汽波辨识度 |
| 正式衬线字体 | 年代错位、氛围不对 |
| 单色发光 | 必须呈现粉青双色重影 |
| 过快的交互 | 应使用缓慢梦幻的节奏 |

---

## 响应式指南

### 发光缩放
```
Mobile: shadow-[0_0_10px_...]
Desktop (md:): shadow-[0_0_20px_...]
```

### 网格尺寸
```
Mobile: bg-[size:30px_30px]
Desktop: bg-[size:50px_50px]
```

---

## 自检清单

输出代码前，请确认：
- [ ] 背景是紫粉渐变或纯深紫色
- [ ] 霓虹发光同时使用粉色与青色（双色重影）
- [ ] 主要区块上叠加了网格线
- [ ] 主标题使用渐变文字
- [ ] Hover 包含旋转/位移/渐变流动
- [ ] Active 使用突兀偏移（glitch snap）
- [ ] 过渡时长在 duration-500 以上，营造漂浮感
- [ ] 合适位置有日文装饰文字
- [ ] 边框是非对称的（右下更粗）
```

## 全局 CSS

```css
/* Vaporwave 全局样式 */

:root {
  --vapor-pink: #ff71ce;
  --vapor-cyan: #01cdfe;
  --vapor-purple: #b967ff;
  --vapor-green: #05ffa1;
  --vapor-yellow: #fffb96;
}

/* 霓虹发光效果 */
.vapor-glow {
  text-shadow:
    0 0 10px var(--vapor-pink),
    0 0 20px var(--vapor-pink),
    0 0 40px var(--vapor-cyan);
}

/* 网格背景 */
.vapor-grid {
  background-image:
    linear-gradient(rgba(255, 113, 206, 0.1) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 113, 206, 0.1) 1px, transparent 1px);
  background-size: 50px 50px;
}

/* 扫描线效果 */
.vapor-scanlines::after {
  content: "";
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    rgba(0, 0, 0, 0.1) 0px,
    rgba(0, 0, 0, 0.1) 1px,
    transparent 1px,
    transparent 2px
  );
  pointer-events: none;
}
@keyframes vaporwave-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes vaporwave-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.vaporwave-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(255, 113, 206, 0.08);
}

.vaporwave-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.vaporwave-animate-in {
  animation: vaporwave-fade-in 0.5s ease-out both;
}

.vaporwave-focus { outline: 2px solid var(--vaporwave-primary, currentColor); outline-offset: 2px; }

/* Responsive utilities */
@media (prefers-reduced-motion: reduce) {
  .vaporwave-animate-in {
    animation: none;
  }
}

@media (min-width: 768px) {
  .vaporwave-card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }
}

/* Print styles */
@media print {
  .vaporwave-gradient,
  .vaporwave-frosted {
    background: none;
    backdrop-filter: none;
  }
}
```

## 组件示例

### 按钮

蒸汽波风格按钮，霓虹发光效果

```jsx
<button className="
  relative px-10 py-3
  bg-gradient-to-r from-[#ff71ce] via-[#b967ff] to-[#01cdfe] bg-[length:200%_auto]
  text-white font-black uppercase tracking-[0.3em]
  border-2 border-white/50
  shadow-[4px_4px_0_rgba(1,205,254,0.6)]
  hover:bg-right
  hover:shadow-[8px_8px_0_rgba(255,113,206,0.8),0_0_30px_rgba(185,103,255,0.5)]
  hover:-translate-y-1 hover:-rotate-2
  active:rotate-0 active:translate-x-[6px] active:translate-y-[6px] active:shadow-none
  transition-all duration-300 ease-out
">
  A E S T H E T I C S
</button>
```

### 卡片

蒸汽波风格卡片

```jsx
<div className="
  group p-8
  bg-[#2b0057]/60 backdrop-blur-xl
  border-t-2 border-l-2 border-[#ff71ce]/50 border-b-4 border-r-4 border-[#01cdfe]/50
  shadow-[0_10px_30px_rgba(255,113,206,0.2)]
  hover:shadow-[0_0_50px_rgba(1,205,254,0.4)]
  hover:-translate-y-2 hover:rotate-1
  transition-all duration-500
  relative overflow-hidden cursor-pointer
">
  <div className="absolute inset-0 bg-[linear-gradient(rgba(255,113,206,0.2)_1px,transparent_1px),linear-gradient(90deg,rgba(1,205,254,0.2)_1px,transparent_1px)] bg-[size:15px_15px] opacity-20 group-hover:opacity-50 group-hover:scale-110 transition-all duration-700" style={{ transform: "perspective(200px) rotateX(45deg)" }} />

  <div className="relative z-10">
    <h3 className="text-3xl font-black text-transparent bg-clip-text bg-gradient-to-b from-[#ff71ce] to-[#01cdfe] mb-3 tracking-[0.2em] group-hover:tracking-[0.4em] transition-all duration-500" style={{ textShadow: "2px 2px 0px rgba(185,103,255,0.5)" }}>
      V I R T U A L
    </h3>
    <div className="inline-block bg-[#01cdfe] text-[#2b0057] px-2 py-1 font-mono font-bold text-xs uppercase mb-4">
      Windows 95.exe
    </div>
    <p className="text-[#ff71ce] font-medium leading-relaxed drop-shadow-[0_0_5px_rgba(255,113,206,0.5)]">
      Welcome to the aesthetic dimension. Where marble statues cry digital tears and the mall music never stops playing.
    </p>
  </div>
</div>
```

### 输入框

蒸汽波风格输入框

```jsx
<input
  type="text"
  placeholder="输入..."
  className="
    w-full px-6 py-4
    bg-purple-900/50
    border-2 border-pink-500/50
    text-pink-100 placeholder-pink-300/50
    shadow-[0_0_15px_rgba(255,113,206,0.2)]
    focus:border-cyan-400
    focus:shadow-[0_0_25px_rgba(1,205,254,0.4)]
    focus:outline-none
    transition-all
  "
/>
```

### Hero 区块

蒸汽波风格 Hero

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-gradient-to-b from-purple-900 via-pink-900 to-indigo-900
  relative overflow-hidden
">
  {/* Grid background */}
  <div className="absolute inset-0 bg-[linear-gradient(rgba(255,113,206,0.1)_1px,transparent_1px),linear-gradient(90deg,rgba(255,113,206,0.1)_1px,transparent_1px)] bg-[size:50px_50px]" />

  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-bold text-transparent bg-clip-text bg-gradient-to-r from-pink-400 via-purple-400 to-cyan-400 mb-6">
      VAPORWAVE
    </h1>
    <p className="text-xl text-pink-200/80 mb-8">
      アエステティック・ドリーム
    </p>
    <button className="
      px-10 py-4
      bg-gradient-to-r from-pink-500 to-cyan-500
      text-white font-bold uppercase
      shadow-[0_0_30px_rgba(255,113,206,0.5)]
      hover:shadow-[0_0_50px_rgba(255,113,206,0.7)]
      transition-all
    ">
      Enter the Dream
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#ff71ce]/50",
    "radius": "rounded-xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_8px_rgba(255,113,206,0.4)] md:shadow-[0_0_12px_rgba(255,113,206,0.4)]",
    "md": "shadow-[0_0_16px_rgba(255,113,206,0.5)] md:shadow-[0_0_24px_rgba(255,113,206,0.5)]",
    "lg": "shadow-[0_0_24px_rgba(255,113,206,0.6)] md:shadow-[0_0_40px_rgba(255,113,206,0.6)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_0_32px_rgba(1,205,254,0.7)]",
    "focus": "focus:shadow-[0_0_20px_rgba(1,205,254,0.6)]",
    "colored": {
      "pink": "shadow-[0_0_20px_rgba(255,113,206,0.6)]",
      "cyan": "shadow-[0_0_20px_rgba(1,205,254,0.6)]",
      "purple": "shadow-[0_0_20px_rgba(185,103,255,0.6)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-95",
    "hoverScale": "hover:scale-105"
  },
  "typography": {
    "heading": "font-bold tracking-wide",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl lg:text-8xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-4xl",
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
      "primary": "bg-[#1a0a2e]",
      "secondary": "bg-[#16082a]",
      "accent": [
        "bg-[#ff71ce]",
        "bg-[#01cdfe]",
        "bg-[#b967ff]",
        "bg-[#05ffa1]"
      ]
    },
    "text": {
      "primary": "text-[#ff71ce]",
      "secondary": "text-[#01cdfe]",
      "muted": "text-[#b967ff]/70"
    },
    "button": {
      "primary": "bg-gradient-to-r from-[#ff71ce] to-[#b967ff] text-white",
      "secondary": "bg-[#01cdfe]/20 text-[#01cdfe] border border-[#01cdfe]/50",
      "danger": "bg-red-500/80 text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "border-black",
      "border-4",
      "bg-white",
      "bg-gray-50",
      "bg-gray-100",
      "text-black",
      "text-gray-900",
      "text-gray-800",
      "shadow-[2px_2px_0px",
      "shadow-[4px_4px_0px",
      "shadow-[8px_8px_0px"
    ],
    "patterns": [
      "^rounded-none$",
      "^shadow-\\[\\d+px_\\d+px_0px",
      "^bg-gray-(?:[1-4])",
      "^text-gray-(?:[7-9])"
    ],
    "reasons": {
      "rounded-none": "Vaporwave uses soft rounded shapes (rounded-xl or higher)",
      "border-black": "Vaporwave uses neon-colored translucent borders, not solid black",
      "shadow-[4px_4px_0px_0px": "Vaporwave uses glow shadows (0_0_Xpx_rgba), not hard-edge",
      "bg-white": "Vaporwave uses dark backgrounds with neon accents"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "hover:shadow-[0_0_30px_rgba(255,113,206,0.7)]",
      "transition-all",
      "duration-300",
      "font-bold"
    ],
    "card": [
      "rounded-xl",
      "border",
      "border-[#ff71ce]/30"
    ],
    "input": [
      "rounded-lg",
      "border",
      "border-[#ff71ce]/30",
      "bg-white/5",
      "text-white",
      "focus:shadow-[0_0_15px_rgba(255,113,206,0.4)]",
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
    "description": "Neon gradient button with glow effect and retro-futuristic aesthetics",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-bold",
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
          "bg-gradient-to-r from-[#ff71ce] to-[#01cdfe] text-white",
          "shadow-[0_0_20px_rgba(255,113,206,0.5)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#01cdfe]/20 text-[#01cdfe] border border-[#01cdfe]/50",
          "shadow-[0_0_20px_rgba(1,205,254,0.5)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#ff71ce]",
          "border-2 border-[#ff71ce]",
          "shadow-[0_0_10px_rgba(255,113,206,0.3)]"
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
        "hover:shadow-[0_0_30px_rgba(255,113,206,0.7)]",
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
    "description": "Semi-transparent gradient card with glowing border and backdrop blur",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "backdrop-blur-md",
        "rounded-xl",
        "border border-[#ff71ce]/30",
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
          "bg-gradient-to-br from-[#ff71ce]/10 to-[#01cdfe]/10",
          "shadow-[0_0_15px_rgba(255,113,206,0.2)]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-gradient-to-br from-[#01cdfe]/20 to-[#05ffa1]/20",
          "border-[#05ffa1]/30",
          "shadow-[0_0_15px_rgba(5,255,161,0.2)]"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-gradient-to-br from-[#2d1b69]/60 to-[#11001c]/60",
          "shadow-[0_0_15px_rgba(255,113,206,0.15)]"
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
        "hover:shadow-[0_0_25px_rgba(255,113,206,0.4)]",
        "hover:border-[#ff71ce]/50"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Neon-glow input with translucent background and glowing focus",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white/5",
        "backdrop-blur-sm",
        "rounded-lg",
        "border border-[#ff71ce]/30",
        "text-white",
        "placeholder:text-white/40",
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
      "filled": {
        "id": "filled",
        "label": "Filled",
        "labelZh": "填充",
        "classes": [
          "bg-[#2d1b69]/40"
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
        "focus:border-[#ff71ce]",
        "focus:shadow-[0_0_15px_rgba(255,113,206,0.4)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 复古音乐播放器

80年代风格音乐界面

```
用 Vaporwave 风格创建一个音乐播放器界面，要求：
1. 背景：紫粉渐变 + 网格线
2. 专辑封面：带霓虹边框发光
3. 播放控制：霓虹按钮
4. 进度条：渐变色
5. 添加日文装饰文字
```

### SaaS 着陆页

生成 霓虹复古风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Neon Retro style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 霓虹复古风格的作品集页面

```
Create a portfolio showcase page using Neon Retro style with project grid, about section, contact form, and consistent visual language.
```

