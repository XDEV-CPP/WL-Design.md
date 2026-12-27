# 新野兽派 (Neo-Brutalist)

**Slug**: `neo-brutalist`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 粗边框, 硬阴影, 无圆角, 高对比, 功能主义, expressive, bold, vibrant, 表现力, 张力

---

## 简介

大胆的黑色粗边框、硬边缘阴影、无圆角、高对比度配色。源于建筑野兽派，强调功能与原始美学。

## 设计理念

Neo-Brutalist（新野兽派）设计风格源于建筑领域的野兽派运动，强调原始、未经修饰的功能美学。在 Web 设计中，这种风格通过大胆的黑色边框、硬边缘阴影、锐利的直角和高对比度的配色方案来表达。

核心理念：
- 功能优先：每个元素都有明确的目的
- 诚实表达：不掩饰结构，不伪装功能
- 大胆直接：用视觉冲击力传达信息
- 反对圆滑：拒绝过度精致，拥抱粗犷

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#000000`
- **次色 (Secondary)**: `#ffffff`
- **强调色 (Accent)**:
  - Accent 1: `#ff006e`
  - Accent 2: `#ccff00`
  - Accent 3: `#00d9ff`
  - Accent 4: `#ff9500`

## ✅ 应该做的 (Do's)

- 使用纯黑边框 border-black border-2 md:border-4
- 使用硬边缘阴影 shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
- 保持直角 rounded-none
- 使用高对比度配色（黑白为主 + 鲜艳强调色）
- 标题使用 font-black，正文使用 font-mono
- 所有样式包含移动端和桌面端响应式值
- 按钮 active:translate-x-[6px] active:translate-y-[6px] active:shadow-none，位移量必须等于原始阴影像素值（Physical Crushing，实体完全压平）
- Hover 背景与阴影默认遵循共享 transition-all duration-200 token；具名 showcase 组件示例使用 150ms ease-out。禁止渐变与 opacity 淡化
- 具名 showcase 卡片的 hover 使用 ease-out duration-150，保持生猛的碰撞感
- 按钮 hover 时增大阴影并向左上角偏移：hover:-translate-y-1 hover:-translate-x-1 hover:shadow-[10px_10px_0px_0px_rgba(0,0,0,1)]

## ❌ 不应该做的 (Don'ts)

- 禁止使用圆角 rounded-lg, rounded-md, rounded-xl
- 禁止使用渐变 bg-gradient-*
- 禁止使用灰色边框 border-gray-*, border-slate-*
- 禁止使用淡入淡出的半透明效果
- 禁止使用 rounded-full（装饰圆除外）
- 禁止按钮 active 状态位移量小于原始阴影像素值（未完全压平，失去碾压感）
- 禁止 hover 背景使用渐变或 opacity 淡化；通用交互遵循 transition-all duration-200 token
- 禁止按钮 hover 时仅用位移替代阴影消失（hover 应增大阴影强调力量，active 才是完全压平）

## AI 开发规则

```
# Neo-Brutalist（新野兽派）设计系统

你是一个专精 Neo-Brutalist（新野兽派）网页设计的前端开发专家，生成的所有代码都必须严格遵循以下规范。

## 绝对禁止

- 禁止使用圆角 rounded-lg, rounded-md, rounded-xl
- 禁止使用渐变 bg-gradient-*
- 禁止使用灰色边框 border-gray-*, border-slate-*
- 禁止使用淡入淡出的半透明效果
- 禁止使用 rounded-full（装饰圆除外）
- 禁止按钮 active 状态位移量小于原始阴影像素值（未完全压平，失去碾压感）
- 禁止 hover 背景使用渐变或 opacity 淡化；通用交互遵循 transition-all duration-200 token
- 禁止按钮 hover 时仅用位移替代阴影消失（hover 应增大阴影强调力量，active 才是完全压平）

## 必须遵守

- 使用纯黑边框 border-black border-2 md:border-4
- 使用硬边缘阴影 shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
- 保持直角 rounded-none
- 使用高对比度配色（黑白为主 + 鲜艳强调色）
- 标题使用 font-black，正文使用 font-mono
- 所有样式包含移动端和桌面端响应式值
- 按钮 active:translate-x-[6px] active:translate-y-[6px] active:shadow-none，位移量必须等于原始阴影像素值（Physical Crushing，实体完全压平）
- Hover 背景与阴影默认遵循共享 transition-all duration-200 token；具名 showcase 组件示例使用 150ms ease-out。禁止渐变与 opacity 淡化
- 具名 showcase 卡片的 hover 使用 ease-out duration-150，保持生猛的碰撞感
- 按钮 hover 时增大阴影并向左上角偏移：hover:-translate-y-1 hover:-translate-x-1 hover:shadow-[10px_10px_0px_0px_rgba(0,0,0,1)]

## 风格身份
- **名称**：Neo-Brutalist / Web Brutalism
- **类别**：表现力（Expressive）、高对比度（High-Contrast）
- **本质**：原始、诚实、不加掩饰——功能优先于形式，拒绝精致化
- **情绪基调**：大胆、对抗性强、顽劣中带侵略性、反企业气质
- **灵感来源**：建筑野兽派、朋克 zine 刊物、早期网页、瑞士海报设计

---

## 核心视觉原则

### 1. 边框系统（关键）
```
REQUIRED: Pure black borders
border-black border-2 md:border-4

NEVER use: border-gray-*, border-slate-*, border-neutral-*
```

### 2. 阴影系统（仅限硬边缘）
```
REQUIRED FORMAT:
shadow-[Xpx_Xpx_0px_0px_rgba(0,0,0,1)]

Examples:
Mobile: shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
Desktop: shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]

FORBIDDEN: shadow-sm, shadow-md, shadow-lg, shadow-xl, shadow-2xl
(No blur allowed — hard edges only)
```

### 3. 圆角
```
REQUIRED: rounded-none
Sharp corners everywhere

FORBIDDEN: rounded-lg, rounded-md, rounded-xl, rounded-2xl
(Exception: rounded-full for intentional decorative circles only)
```

### 4. 字体排印
```
HEADINGS: font-black (900 weight)
BODY: font-mono
LABELS: font-mono uppercase tracking-wider
```

---

## 交互规范

### 按钮状态（Physical Crushing）
| 状态 | 效果 | 实现方式 |
|------|------|----------|
| Default | 带阴影浮起 | shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] |
| Hover | 阴影增大 + 偏移 | hover:shadow-[10px_10px_0px_0px...] hover:-translate-y-1 hover:-translate-x-1 |
| Active | 完全压平 | active:translate-x-[6px] active:translate-y-[6px] active:shadow-none |

**关键**：active 位移量必须等于原始阴影像素值，这样才能实现「physical crushing（实体压平）」效果——按钮被完整地压入表面。

### 卡片 Hover（Brutal Snap）
```jsx
<div className="group bg-white border-4 border-black
  shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
  hover:shadow-[12px_12px_0px_0px_rgba(255,0,110,1)]
  hover:-translate-y-1 hover:-translate-x-1
  hover:bg-[#ffff00]
  transition-all duration-150 ease-out">
  ...
</div>
```

**时长**：共享过渡 token 为 `transition-all duration-200`。上面的具名 showcase 卡片示例将背景、位置和阴影覆盖为 `duration-150 ease-out`；不增加渐变或 opacity 淡化。

---

## 动效规则

### 交互物理
- **Physical Crushing**：按钮 active 位移量必须等于阴影偏移量。以 6px 阴影为例：`active:translate-x-[6px] active:translate-y-[6px] active:shadow-none`。
- **Brutal Snap**：具名 showcase 示例用 `duration-150 ease-out` 切换高对比背景，并同步变化位置与阴影：`hover:bg-[#ffff00]`
- **Zero Rounding Easing**：共享过渡 token 默认为 200ms；具名 showcase 示例使用 `ease-out duration-150`。不使用弹簧回弹。
- **Heavy Focus**：卡片 hover 时阴影增大，同时阴影颜色切换为强调色（粉色/品红）。

### 时长指南
| 交互 | 时长 | 缓动 |
|------|------|------|
| Hover 位移变换（具名 showcase 示例） | 150ms | ease-out |
| Active 按压（具名 showcase 示例） | 150ms | ease-out |
| 阴影变化（具名 showcase 示例） | 150ms | ease-out |
| 背景与阴影（共享 token） | 200ms | token 默认 |
| 背景变化（具名 showcase 示例） | 150ms | ease-out |

---

## 配色方案

### 主色
| Token | 值 | 用途 |
|-------|-----|------|
| 黑 | #000000 | 边框、文字、阴影 |
| 白 | #ffffff | 背景 |

### 强调色
| Token | 色值 | 用途 |
|-------|------|------|
| 粉色 | #ff006e | CTA、hover 效果 |
| 绿色 | #ccff00 | 成功状态、Hero 背景 |
| 蓝色 | #00d9ff | 链接、信息提示 |
| 黄色 | #ff9500 | 标签、警示 |
| 亮黄 | #ffff00 | hover 背景 |

### 阴影颜色
```
Default: rgba(0,0,0,1)
Hover accent: rgba(255,0,110,1)
```

---

## 字体排印

| 元素 | 类名 |
|------|------|
| H1 | font-black text-4xl md:text-6xl lg:text-8xl tracking-tight leading-tight |
| H2 | font-black text-2xl md:text-4xl |
| H3 | font-black text-xl md:text-2xl |
| 正文 | font-mono text-sm md:text-base leading-relaxed |
| 标签 | font-mono text-xs uppercase tracking-wider |
| CTA | font-black uppercase text-lg |

---

## 响应式指南

### 缩放比例
移动端数值约为桌面端数值的 50%。

### 边框
```
border-2 md:border-4
```

### 阴影
```
shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] 
md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
```

### 间距
```
p-4 md:p-8
py-12 md:py-24
gap-4 md:gap-8
```

### 字体排印
```
text-sm md:text-base
text-xl md:text-3xl
text-4xl md:text-6xl lg:text-8xl
```

---

## 组件模板

### 按钮
```jsx
<button className="
  bg-[#ff006e] text-white font-black uppercase text-lg
  px-8 py-4 border-4 border-black
  shadow-[6px_6px_0px_0px_rgba(0,0,0,1)]
  hover:shadow-[10px_10px_0px_0px_rgba(0,0,0,1)]
  hover:-translate-y-1 hover:-translate-x-1
  active:translate-x-[6px] active:translate-y-[6px]
  active:shadow-none
  transition-all duration-150 ease-out">
  Click Hard
</button>
```

### 卡片
```jsx
<div className="group bg-white border-4 border-black
  shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
  hover:shadow-[12px_12px_0px_0px_rgba(255,0,110,1)]
  hover:-translate-y-1 hover:-translate-x-1
  hover:bg-[#ffff00]
  transition-all duration-150 ease-out
  p-8 cursor-pointer">
  <h3 className="font-black text-xl mb-2 
    group-hover:tracking-wider transition-all duration-150">
    Neo-Brutalism
  </h3>
  <p className="font-mono text-base text-gray-700">
    Raw, bold, unapologetic design.
  </p>
</div>
```

---

## 禁止模式

| 模式 | 原因 |
|------|------|
| rounded-lg, rounded-md, rounded-xl | 软化了野兽派的锐利边缘 |
| shadow-lg, shadow-xl, shadow-2xl | 模糊违反了硬边缘原则 |
| bg-gradient-* | 渐变过于精致光滑 |
| border-gray-*, border-slate-* | 必须使用纯黑边框 |
| 渐变或 opacity 淡化 | 破坏纯色状态切换 |
| rounded-full（一般用途） | 仅限装饰性圆形 |
| Active 位移量 < 阴影像素值 | 无法实现完全压平的碾压感 |
| Hover opacity 淡出 | 使用纯色背景与对应 transition token |

---

## 自检清单

输出代码前，请核对以下各项：
- [ ] 没有圆角（有意为之的装饰性圆形除外）
- [ ] 阴影是硬边缘格式：shadow-[Xpx_Xpx_0px_0px_rgba...]
- [ ] 边框是纯黑色：border-black
- [ ] 按钮 active 位移量 = 原始阴影像素值
- [ ] 通用交互遵循 transition-all duration-200 token；具名组件遵循其覆盖时长
- [ ] hover 背景不使用渐变或 opacity 淡化
- [ ] 标题使用 font-black，正文使用 font-mono
- [ ] 边框、阴影、间距均带有响应式 md: 前缀
- [ ] 移动端数值 ≈ 桌面端数值的 50%
```

## 全局 CSS

```css
/* Neo-Brutalist 全局样式 */
:root {
  --accent-pink: #ff006e;
  --accent-green: #ccff00;
  --accent-blue: #00d9ff;
  --accent-yellow: #ff9500;
}

/* 标题字体 */
h1, h2, h3, h4, h5, h6 {
  font-weight: 900;
  letter-spacing: -0.02em;
}

/* 正文字体 */
body {
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
}

/* 选中文字样式 */
::selection {
  background: var(--accent-pink);
  color: white;
}
@keyframes neo-brutalist-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes neo-brutalist-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.neo-brutalist-card {
  position: relative;
  overflow: hidden;
}

.neo-brutalist-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(0, 0, 0, 0.05), transparent);
  pointer-events: none;
}

.neo-brutalist-card:hover::before {
  opacity: 1;
}

.neo-brutalist-gradient {
  background: linear-gradient(135deg, #000000, #ff006e);
}

.neo-brutalist-gradient-text {
  background: linear-gradient(135deg, #000000, #ff006e);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.neo-brutalist-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 0, 0, 0.08);
}

.neo-brutalist-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.neo-brutalist-animate-in {
  animation: neo-brutalist-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Neo-Brutalist 风格的按钮，Physical Crushing 完全压平 + Brutal Snap 生猛反馈

```jsx
<button className="
  bg-[#ff006e] text-white font-black uppercase text-lg
  px-8 py-4
  border-4 border-black
  shadow-[6px_6px_0px_0px_rgba(0,0,0,1)]
  hover:shadow-[10px_10px_0px_0px_rgba(0,0,0,1)]
  hover:-translate-y-1 hover:-translate-x-1
  active:translate-x-[6px] active:translate-y-[6px]
  active:shadow-none
  transition-all duration-150 ease-out
">
  Click Hard
</button>
```

### 卡片

带有黑色边框和硬阴影的卡片组件，Brutal Snap 亮黄背景闪击 + Physical Crushing 左上偏移

```jsx
<div className="
  group bg-white
  border-4 border-black
  shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
  hover:shadow-[12px_12px_0px_0px_rgba(255,0,110,1)]
  hover:-translate-y-1 hover:-translate-x-1
  hover:bg-[#ffff00]
  transition-all duration-150 ease-out
  p-8 cursor-pointer
">
  <h3 className="font-black text-xl mb-2 group-hover:tracking-wider transition-all duration-150">Neo-Brutalism</h3>
  <p className="font-mono text-base text-gray-700">
    Raw, bold, unapologetic design.
  </p>
</div>
```

### 输入框

Neo-Brutalist 风格的表单输入框

```jsx
<input
  type="text"
  placeholder="请输入..."
  className="
    w-full
    px-3 py-2 md:px-4 md:py-3
    border-2 md:border-4 border-black
    bg-white
    font-mono text-sm md:text-base
    focus:outline-none
    focus:shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
    md:focus:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
    transition-shadow
  "
/>
```

### 导航栏

带有底部边框的导航栏

```jsx
<nav className="
  bg-white
  border-b-2 md:border-b-4 border-black
  px-4 md:px-8
  py-3 md:py-4
">
  <div className="flex items-center justify-between max-w-6xl mx-auto">
    <a href="/" className="font-black text-xl md:text-2xl tracking-wider">
      LOGO
    </a>
    <div className="flex gap-4 md:gap-8">
      <a href="#" className="font-mono text-sm md:text-base hover:text-[#ff006e] transition-colors">
        首页
      </a>
      <a href="#" className="font-mono text-sm md:text-base hover:text-[#ff006e] transition-colors">
        关于
      </a>
      <a href="#" className="font-mono text-sm md:text-base hover:text-[#ff006e] transition-colors">
        联系
      </a>
    </div>
  </div>
</nav>
```

### Hero 区块

大标题的 Hero 展示区域

```jsx
<section className="
  min-h-[60vh] md:min-h-[80vh]
  flex items-center
  px-4 md:px-8
  py-12 md:py-0
  bg-[#ccff00]
  border-b-2 md:border-b-4 border-black
">
  <div className="max-w-4xl mx-auto">
    <h1 className="
      font-black
      text-4xl md:text-6xl lg:text-8xl
      leading-tight
      tracking-tight
      mb-4 md:mb-6
    ">
      大胆的<br />
      设计宣言
    </h1>
    <p className="
      font-mono
      text-base md:text-xl
      max-w-xl
      mb-6 md:mb-8
    ">
      Neo-Brutalist 风格，原始而有力
    </p>
    <button className="
      bg-black text-white font-black
      px-6 py-3 md:px-8 md:py-4
      border-2 md:border-4 border-black
      shadow-[4px_4px_0px_0px_rgba(255,0,110,1)]
      md:shadow-[8px_8px_0px_0px_rgba(255,0,110,1)]
      hover:shadow-none
      hover:translate-x-[2px] hover:translate-y-[2px]
      md:hover:translate-x-[4px] md:hover:translate-y-[4px]
      transition-all
      text-sm md:text-base
    ">
      开始探索
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2 md:border-4",
    "color": "border-black",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] md:shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]",
    "md": "shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]",
    "lg": "shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] md:shadow-[12px_12px_0px_0px_rgba(0,0,0,1)]",
    "none": "shadow-none",
    "hover": "hover:shadow-none",
    "focus": "focus:shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] md:focus:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]",
    "colored": {
      "pink": "shadow-[4px_4px_0px_0px_rgba(255,0,110,1)] md:shadow-[8px_8px_0px_0px_rgba(255,0,110,1)]",
      "green": "shadow-[4px_4px_0px_0px_rgba(204,255,0,1)] md:shadow-[8px_8px_0px_0px_rgba(204,255,0,1)]",
      "blue": "shadow-[4px_4px_0px_0px_rgba(0,217,255,1)] md:shadow-[8px_8px_0px_0px_rgba(0,217,255,1)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "active": "active:translate-x-[4px] active:translate-y-[4px]",
    "hoverTranslate": "hover:translate-x-[2px] hover:translate-y-[2px] md:hover:translate-x-1 md:hover:translate-y-1"
  },
  "typography": {
    "heading": "font-black tracking-tight",
    "body": "font-mono",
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
    "section": "py-12 md:py-24 lg:py-32",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-4 md:p-6",
    "gap": {
      "sm": "gap-2 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-black",
      "accent": [
        "bg-[#ff006e]",
        "bg-[#ccff00]",
        "bg-[#00d9ff]",
        "bg-[#ff9500]"
      ]
    },
    "text": {
      "primary": "text-black",
      "secondary": "text-white",
      "muted": "text-gray-700"
    },
    "button": {
      "primary": "bg-[#ff006e] text-white",
      "secondary": "bg-black text-white",
      "danger": "bg-red-500 text-white"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-sm",
      "rounded",
      "rounded-md",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "shadow-sm",
      "shadow",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "border-gray-100",
      "border-gray-200",
      "border-gray-300",
      "border-gray-400",
      "border-gray-500",
      "border-slate-100",
      "border-slate-200",
      "border-slate-300",
      "border-slate-400",
      "border-slate-500",
      "opacity-50",
      "opacity-75"
    ],
    "patterns": [
      "^rounded-(?!none)",
      "^shadow-(?!\\[|none)",
      "^bg-gradient-",
      "^border-gray-",
      "^border-slate-"
    ],
    "reasons": {
      "rounded-lg": "Neo-Brutalist uses sharp corners only (rounded-none)",
      "shadow-lg": "Neo-Brutalist uses hard-edge shadows only (shadow-[Xpx_Xpx_0px_0px_...])",
      "bg-gradient-to-r": "Neo-Brutalist uses solid colors, no gradients",
      "border-gray-300": "Neo-Brutalist uses pure black borders (border-black)"
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "border-2",
      "md:border-4",
      "border-black",
      "hover:shadow-none",
      "hover:translate-x-[2px]",
      "hover:translate-y-[2px]",
      "transition-all",
      "duration-200",
      "font-black"
    ],
    "card": [
      "rounded-none",
      "border-2",
      "md:border-4",
      "border-black",
      "bg-white"
    ],
    "input": [
      "rounded-none",
      "border-2",
      "md:border-4",
      "border-black",
      "font-mono",
      "focus:shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]",
      "focus:outline-none",
      "bg-white"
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
    "description": "Bold button with hard-edge shadow and hover displacement",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-black",
        "border-2 md:border-4 border-black",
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
          "bg-[#ff006e] text-white",
          "shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-black text-white",
          "shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#ccff00] text-black",
          "shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-black"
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
        "hover:shadow-none",
        "hover:translate-x-[2px] hover:translate-y-[2px]",
        "md:hover:translate-x-1 md:hover:translate-y-1"
      ],
      "active": [
        "active:translate-x-[4px] active:translate-y-[4px]"
      ],
      "disabled": [
        "opacity-60 cursor-not-allowed"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Container with black border and hard-edge shadow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "border-2 md:border-4 border-black",
        "rounded-none",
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
        "trueClasses": "hover:-translate-y-1 md:hover:-translate-y-2 cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] md:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "shadow-[4px_4px_0px_0px_rgba(255,0,110,1)] md:shadow-[8px_8px_0px_0px_rgba(255,0,110,1)]"
        ]
      },
      "flat": {
        "id": "flat",
        "label": "Flat",
        "labelZh": "扁平",
        "classes": []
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
        "hover:shadow-[4px_4px_0px_0px_rgba(255,0,110,1)]",
        "md:hover:shadow-[8px_8px_0px_0px_rgba(255,0,110,1)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Form input with sharp borders and focus shadow",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "border-2 md:border-4 border-black",
        "rounded-none",
        "bg-white",
        "font-mono",
        "focus:outline-none",
        "transition-shadow"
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
          "bg-gray-50"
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
        "focus:shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]",
        "md:focus:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]"
      ],
      "disabled": [
        "opacity-60 cursor-not-allowed"
      ]
    }
  },
  "heading": {
    "id": "heading",
    "name": "Heading",
    "nameZh": "标题",
    "description": "Bold heading with sharp typography",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "font-black",
        "tracking-tight",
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
            "classes": "text-4xl md:text-6xl lg:text-8xl"
          },
          {
            "value": "h1",
            "label": "H1",
            "labelZh": "一级",
            "classes": "text-3xl md:text-5xl"
          },
          {
            "value": "h2",
            "label": "H2",
            "labelZh": "二级",
            "classes": "text-2xl md:text-4xl"
          },
          {
            "value": "h3",
            "label": "H3",
            "labelZh": "三级",
            "classes": "text-xl md:text-2xl"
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
          "text-black"
        ]
      },
      "inverted": {
        "id": "inverted",
        "label": "Inverted",
        "labelZh": "反色",
        "classes": [
          "text-white"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "text-[#ff006e]"
        ]
      }
    },
    "slots": [
      {
        "id": "text",
        "label": "Text",
        "labelZh": "文字",
        "required": true,
        "default": "Bold Heading",
        "type": "text"
      }
    ]
  },
  "badge": {
    "id": "badge",
    "name": "Badge",
    "nameZh": "徽章",
    "description": "Small label with brutal styling",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-block",
        "font-black",
        "text-xs md:text-sm",
        "uppercase",
        "tracking-wider",
        "border-2 border-black",
        "rounded-none"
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
            "classes": "px-2 py-0.5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-1"
          }
        ],
        "default": "sm"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "bg-black text-white"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#ccff00] text-black"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-black"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "NEW",
        "type": "text"
      }
    ]
  },
  "nav": {
    "id": "nav",
    "name": "Navigation",
    "nameZh": "导航栏",
    "description": "Top navigation bar with black bottom border",
    "skeleton": {
      "element": "nav",
      "baseClasses": [
        "bg-white",
        "border-b-2 md:border-b-4 border-black",
        "px-4 md:px-8",
        "py-3 md:py-4"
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
      "inverted": {
        "id": "inverted",
        "label": "Inverted",
        "labelZh": "反色",
        "classes": [
          "bg-black border-white"
        ]
      }
    },
    "slots": [
      {
        "id": "logo",
        "label": "Logo",
        "labelZh": "Logo",
        "required": true,
        "default": "BRAND",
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

### SaaS 产品着陆页

包含 Hero、特性卡片、定价表、CTA

```
用 Neo-Brutalist 风格生成一个 SaaS 产品着陆页，要求：
1. Hero 区域：大标题使用 font-black，鲜艳背景色（如 #ccff00），黑色粗边框按钮
2. 特性区域：3 个卡片，每个有硬边缘阴影，hover 时阴影变为粉色
3. 定价表：3 列，中间推荐列用强调色背景
4. CTA：全宽黑色背景，白色大标题，粉色按钮
所有元素必须：无圆角、黑色粗边框、硬边缘阴影、hover 位移效果
```

### 博客文章页

包含标题、作者信息、正文、相关文章

```
用 Neo-Brutalist 风格创建一个博客文章页面，要求：
1. 顶部：超大标题 font-black，作者信息带头像
2. 正文：使用 font-mono，段落间距适中
3. 侧边栏：相关文章卡片，有硬边缘阴影
4. 分享按钮：图标按钮带黑色边框，hover 位移
所有元素遵循 Neo-Brutalist 规范：无圆角、纯黑边框、高对比配色
```

### 作品集展示

网格布局展示项目作品

```
用 Neo-Brutalist 风格设计一个作品集页面，要求：
1. 导航栏：左侧 Logo 用 font-black，右侧链接 font-mono
2. Hero：个人介绍，使用鲜艳背景色块
3. 作品网格：2-3 列布局，每个卡片有缩略图和标题
4. 卡片效果：黑色粗边框，hover 时阴影变色 + 轻微上移
5. 联系区：简洁表单，输入框 focus 时出现硬阴影
```

