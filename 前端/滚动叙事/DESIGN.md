# 滚动叙事 (Scrollytelling)

**Slug**: `scrollytelling`
**分类**: 
**类型**: layout
**标签**: 
**关键词**: scrollytelling, scroll, narrative, data story, sticky, step, reveal, 滚动叙事, 数据故事, 步进, 揭示

---

## 简介

滚动就是叙事进度条。一块 sticky 画布钉在视口中央，文字步骤逐段划过时触发画布状态切换——数字跳动、图形变形、图层点亮。信息随阅读进度一帧帧揭示，像纽约时报的数据长报道。

## 设计理念

滚动叙事的信条：滚动不是浏览，是播放。当读者向下滚动，他们不是在翻页，而是在推动一条时间线——每个滚动位置对应故事的一帧，sticky 画布是舞台，文字步骤是旁白。

核心理念：
- 滚动即进度条：页面高度就是故事时长。读者用滚动速度控制自己的节奏，快进或倒带都由他们
- sticky 画布 + 步进文字：一块可视化钉在视口（position: sticky），文字段落（steps）在其上滚动；每个 step 进入视口时用 IntersectionObserver 切换画布状态
- 一次一个焦点：每一步只揭示一个新信息——一个数字、一条线、一个高亮。信息过载会毁掉叙事张力
- 状态是离散的：画布在有限的几个明确状态间切换（step 0/1/2/3…），不是连续 scrub。离散状态更好读、更好维护、无障碍更友好
- 数据是主角：图表、地图、数字动画是内容本身，不是插图。排版服务于让数据说话
- 克制的调色：深底 + 一支主强调（信号蓝 #2F6FED）+ 一支对比警示色（朱红 #E8503A），多了就乱

设计原则：
- 性能红线：画布状态用 transform/opacity 过渡，绝不在 scroll 事件里重算布局；IntersectionObserver 触发，不是 scroll 监听里读 offsetTop
- 无障碍红线：prefers-reduced-motion 下过渡瞬时完成（无补间），所有 step 文字始终可读，画布终态可访问；阅读顺序 = DOM 顺序
- 移动端：sticky 画布置顶或占半屏，文字在下方；绝不让画布挤掉文字
- 数字诚实：计数动画只是呈现，真实数值必须在 DOM 里可被读屏和搜索引擎读到

## 配色方案

- **主色 (Primary)**: `#0E1116`
- **次色 (Secondary)**: `#F7F5F0`
- **强调色 (Accent)**:
  - Accent 1: `#2F6FED`
  - Accent 2: `#E8503A`
  - Accent 3: `#1C2530`

## ✅ 应该做的 (Do's)

- 深底 #0E1116 + 暖白文字 #F7F5F0，营造数据长报道的沉浸感（也可反相：浅底深字）
- 一块 sticky 画布 position: sticky; top: 0; height: 100vh 钉在视口，文字 steps 在其上滚动
- 用 IntersectionObserver 监听每个 step 进入视口，切换画布到对应离散状态
- 每一步只揭示一个焦点：一个数字、一条线、一个高亮层
- 数字用 count-up 动画呈现，但真实数值写进 DOM 供读屏/SEO
- 画布状态过渡只用 transform/opacity，时长 0.5-0.8s ease-out
- 主强调信号蓝 #2F6FED 指示当前焦点，朱红 #E8503A 只用于对比/警示
- step 文字块之间留足空白（每块至少 60-80vh），给读者思考与画布过渡的时间
- prefers-reduced-motion 下过渡瞬时、计数直接显终值，阅读顺序不变

## ❌ 不应该做的 (Don'ts)

- 禁止在 scroll 事件里读 offsetTop/getBoundingClientRect 做连续 scrub（卡顿）——用 IntersectionObserver 触发离散状态
- 禁止一步塞多个新信息（叙事张力崩塌）
- 禁止画布状态改布局属性（top/width/height）——只用 transform/opacity
- 禁止让计数动画成为唯一数值来源（读屏/SEO 读不到）
- 禁止移动端画布挤掉文字
- 禁止超过两个强调色
- 禁止省略 prefers-reduced-motion 瞬时降级

## AI 开发规则

```
# 滚动叙事（Scrollytelling）设计系统

你是一个专精滚动叙事（Scrollytelling，滚动驱动的数据叙事）风格的前端开发专家，生成的所有代码都必须严格遵循以下规范。

## 绝对禁止

- 禁止在 scroll 事件里读 offsetTop/getBoundingClientRect 做连续 scrub（卡顿）——用 IntersectionObserver 触发离散状态
- 禁止一步塞多个新信息（叙事张力崩塌）
- 禁止画布状态改布局属性（top/width/height）——只用 transform/opacity
- 禁止让计数动画成为唯一数值来源（读屏/SEO 读不到）
- 禁止移动端画布挤掉文字
- 禁止超过两个强调色
- 禁止省略 prefers-reduced-motion 瞬时降级

## 必须遵守

- 深底 #0E1116 + 暖白文字 #F7F5F0，营造数据长报道的沉浸感（也可反相：浅底深字）
- 一块 sticky 画布 position: sticky; top: 0; height: 100vh 钉在视口，文字 steps 在其上滚动
- 用 IntersectionObserver 监听每个 step 进入视口，切换画布到对应离散状态
- 每一步只揭示一个焦点：一个数字、一条线、一个高亮层
- 数字用 count-up 动画呈现，但真实数值写进 DOM 供读屏/SEO
- 画布状态过渡只用 transform/opacity，时长 0.5-0.8s ease-out
- 主强调信号蓝 #2F6FED 指示当前焦点，朱红 #E8503A 只用于对比/警示
- step 文字块之间留足空白（每块至少 60-80vh），给读者思考与画布过渡的时间
- prefers-reduced-motion 下过渡瞬时、计数直接显终值，阅读顺序不变

## 风格身份
- **名称**：Scrollytelling（滚动叙事）
- **本质**：滚动即播放；sticky 画布配合步进文字驱动一段数据故事
- **气质**：编辑感、新闻纪实感、克制考究、以数据为先
- **灵感来源**：纽约时报／The Pudding／路透 Graphics 的滚动驱动专题

---

## 绝对禁止

| 模式 | 原因 |
|---------|--------|
| 在 scroll 事件里读取 offsetTop/getBoundingClientRect 做连续 scrub | 会卡顿；应改用 IntersectionObserver 触发离散状态 |
| 一步塞入多条新信息 | 叙事张力会崩塌 |
| 给画布状态添加布局属性动画（top/width/height） | 只能用 transform/opacity |
| 让 count-up 成为数字的唯一来源 | 读屏软件和 SEO 都读不到 |
| 移动端画布挤占文字空间 | 文字必须始终保持可读 |
| 超过两种强调色 | 会变成视觉噪音 |
| 缺少 prefers-reduced-motion 的瞬时降级 | 无障碍体验没有商量余地 |

## 必须遵守

### 调色
- 深底 #0E1116，抬升面 #1C2530，文字 #F7F5F0（也可反相为浅色）
- 主强调信号蓝 #2F6FED（当前焦点）
- 对比警示朱红 #E8503A（仅用于对比／警示）

### 核心结构：sticky 画布 + 步进文字
两部分叠加：
1. 一块 sticky 画布：position: sticky; top: 0; height: 100vh，承载可视化内容（图表／地图／数字／图层）
2. 一列 step 文字块：每块 min-height 80vh，处于正常文档流中
可以让透明的文字 step 叠在低 z-index 的画布上方，也可以分成两栏（画布一侧 sticky，文字另一侧滚动）。

### 步进触发（招牌，IntersectionObserver）
```js
const steps = document.querySelectorAll("[data-step]");
const io = new IntersectionObserver((entries) => {
  entries.forEach((e) => {
    if (e.isIntersecting) setCanvasState(Number(e.target.dataset.step));
  });
}, { rootMargin: "-45% 0px -45% 0px", threshold: 0 });  // 当某个 step 居中时触发
steps.forEach((s) => io.observe(s));
```

### 画布状态切换
- 离散状态 0/1/2/3……，每个状态对应一个焦点
- 图层通过 .st-layer[data-active] 控制 opacity/transform 实现交叉淡入淡出
- 数字 count-up：用 rAF 从旧值补间到新值，但 DOM 中要保留真实的终值

### 数字诚实
```html
<span aria-label="1,240 people">
  <span data-count-to="1240" aria-hidden>0</span>
</span>
```

### React 实现要点
- useRef 保存画布状态，useState 保存当前 step
- 在 useEffect 中创建 IntersectionObserver，并在 cleanup 中 disconnect
- reduced-motion：用 matchMedia 检测；命中时把过渡时长清零，数字直接跳到终值

### GSAP 配方（可选，项目已有 gsap 时优先）
```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);
ScrollTrigger.create({ trigger: ".st-canvas", pin: true, start: "top top", end: "+=300%" });
gsap.utils.toArray("[data-step]").forEach((el, i) => {
  ScrollTrigger.create({ trigger: el, start: "top center", onEnter: () => setState(i), onEnterBack: () => setState(i) });
});
```

### 排版
- 数字／标题使用 grotesque 无衬线字体（Archivo / Inter），强化数据感
- step 标题 text-2xl~3xl bold，正文 max-width 40ch，便于分步阅读
- 章节／step 编号使用等宽字体 + 信号蓝

## 自检清单

- [ ] 深底 + 一种信号蓝 + 一种朱红，强调色不超过两种
- [ ] 画布 sticky 钉住，文字 step 在其上滚动
- [ ] step 通过 IntersectionObserver 触发离散状态，而非连续 scroll scrub
- [ ] 每个 step 只揭示一个焦点
- [ ] count-up 的真实数值保留在 DOM 中供读屏使用
- [ ] 画布过渡只使用 transform/opacity
- [ ] 存在 prefers-reduced-motion 的瞬时降级
```

## 全局 CSS

```css
/* Scrollytelling Global Styles */

:root {
  --st-base: #0E1116;
  --st-surface: #1C2530;
  --st-paper: #F7F5F0;
  --st-signal: #2F6FED;
  --st-alert: #E8503A;
  --st-ease: cubic-bezier(0.22, 1, 0.36, 1);
}

/* The pinned stage */
.st-sticky {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Step narration blocks — give each room to breathe */
.st-step {
  min-height: 80vh;
  display: flex;
  align-items: center;
}

/* Canvas layers cross-fade / slide between discrete states (transform+opacity only) */
.st-layer {
  transition: opacity 0.6s var(--st-ease), transform 0.6s var(--st-ease);
  will-change: opacity, transform;
}
.st-layer[data-active="false"] { opacity: 0; }
.st-layer[data-active="true"] { opacity: 1; }

@media (prefers-reduced-motion: reduce) {
  .st-layer { transition: none; }
}
```

## 组件示例

### Button

Signal-blue step button with focus ring

```jsx
<button className="inline-flex items-center gap-2
  px-5 py-2.5 rounded-md
  bg-[#2F6FED] text-white font-semibold text-sm
  hover:bg-[#2560d4] active:scale-[0.98]
  focus:outline-none focus-visible:ring-2 focus-visible:ring-[#2F6FED]/50 focus-visible:ring-offset-2 focus-visible:ring-offset-[#0E1116]
  transition-all duration-200
">
  Next chapter
  <span aria-hidden>&darr;</span>
</button>
```

### Card

Step narration block with index and current-step accent

```jsx
<div className="relative pl-6 border-l-2 border-[#2F6FED] py-4">
  <span className="absolute -left-[9px] top-5 w-4 h-4 rounded-full bg-[#2F6FED] ring-4 ring-[#0E1116]" />
  <span className="font-mono text-xs uppercase tracking-widest text-[#2F6FED]">Step 02</span>
  <h3 className="text-2xl font-bold text-[#F7F5F0] mt-2 mb-2">The line crosses zero</h3>
  <p className="text-[#F7F5F0]/70 leading-relaxed max-w-md">
    As you reach this step, the chart above highlights the moment the trend flips.
  </p>
</div>
```

### Input

Dark-field input with blue focus ring

```jsx
<label className="block">
  <span className="block text-sm text-[#F7F5F0]/60 mb-1.5">Jump to year</span>
  <input type="number" placeholder="2024"
    className="w-full px-4 py-2.5 rounded-md
      bg-[#1C2530] border border-white/10
      text-[#F7F5F0] placeholder-[#F7F5F0]/30
      focus:outline-none focus:border-[#2F6FED] focus:ring-2 focus:ring-[#2F6FED]/30
      transition-all duration-200" />
</label>
```

### Navigation

Feature masthead with reading-progress rule

```jsx
<nav className="sticky top-0 z-50 bg-[#0E1116]/90 backdrop-blur border-b border-white/10">
  <div className="max-w-6xl mx-auto px-6 h-14 flex items-center justify-between">
    <span className="font-bold text-[#F7F5F0] tracking-tight">The Feature</span>
    <div className="flex items-center gap-6 text-sm text-[#F7F5F0]/60">
      <a href="#story" className="hover:text-[#F7F5F0] transition-colors">Story</a>
      <a href="#method" className="hover:text-[#F7F5F0] transition-colors">Method</a>
    </div>
  </div>
  <div className="h-0.5 bg-[#2F6FED] origin-left" style={{ transform: 'scaleX(var(--progress, 0))' }} />
</nav>
```

### Hero

Full-bleed feature opener with scroll cue

```jsx
<section className="min-h-screen bg-[#0E1116] flex flex-col items-center justify-center text-center px-6">
  <span className="font-mono text-xs uppercase tracking-[0.3em] text-[#2F6FED] mb-6">Data Feature</span>
  <h1 className="text-5xl md:text-7xl font-bold text-[#F7F5F0] max-w-4xl leading-[1.05]">
    Scroll to watch the numbers move
  </h1>
  <p className="mt-6 text-lg text-[#F7F5F0]/60 max-w-xl">
    A sticky canvas, stepped narration, one focus at a time.
  </p>
  <span className="mt-16 font-mono text-[10px] uppercase tracking-[0.3em] text-[#F7F5F0]/40 animate-bounce">Scroll</span>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-white/10",
    "radius": "rounded-md",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_1px_2px_rgba(0,0,0,0.4)]",
    "md": "shadow-[0_4px_16px_rgba(0,0,0,0.5)]",
    "lg": "shadow-[0_16px_48px_rgba(0,0,0,0.6)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_8px_28px_rgba(47,111,237,0.25)]",
    "focus": "focus-visible:ring-2 focus-visible:ring-[#2F6FED]/50 focus-visible:ring-offset-2 focus-visible:ring-offset-[#0E1116]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-all duration-200 ease-out",
    "active": "active:scale-[0.98]",
    "hoverOpacity": "hover:bg-[#2560d4]"
  },
  "typography": {
    "heading": "font-bold text-[#F7F5F0] tracking-tight",
    "body": "text-[#F7F5F0]/70 leading-relaxed",
    "mono": "font-mono text-[#2F6FED] uppercase tracking-widest",
    "sizes": {
      "hero": "text-5xl md:text-7xl",
      "h1": "text-4xl md:text-5xl",
      "h2": "text-3xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-base md:text-lg",
      "small": "text-sm"
    }
  },
  "spacing": {
    "section": "py-20 md:py-28",
    "container": "px-6 md:px-8",
    "card": "py-4 pl-6",
    "gap": {
      "sm": "gap-4",
      "md": "gap-8",
      "lg": "gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#0E1116]",
      "secondary": "bg-[#1C2530]",
      "accent": [
        "bg-[#2F6FED]"
      ]
    },
    "text": {
      "primary": "text-[#F7F5F0]",
      "secondary": "text-[#F7F5F0]/70",
      "muted": "text-[#F7F5F0]/45"
    },
    "button": {
      "primary": "bg-[#2F6FED] text-white",
      "secondary": "bg-[#1C2530] text-[#F7F5F0] border border-white/10"
    }
  },
  "forbidden": {
    "classes": [
      "bg-white",
      "bg-gray-100",
      "bg-gradient-to-r",
      "from-indigo-600",
      "via-purple-600",
      "to-pink-500",
      "rounded-full",
      "duration-1000"
    ],
    "patterns": [
      "^bg-gradient-",
      "^bg-white$",
      "^from-(indigo|purple|pink|fuchsia)-"
    ],
    "reasons": {
      "bg-white": "Scrollytelling uses a dark data-feature base #0E1116 (or a controlled paper variant)",
      "bg-gradient-to-r": "The stage is flat; focus comes from signal-blue highlights, not gradients",
      "from-indigo-600": "No AI-cliche gradients; one signal blue and one vermilion accent only",
      "rounded-full": "Chart/data UI reads better with restrained rounded-md, not pills",
      "duration-1000": "Step transitions stay 0.5-0.8s so the narrative keeps pace"
    }
  },
  "required": {
    "button": [
      "font-semibold",
      "rounded-md",
      "active:scale-[0.98]",
      "focus:outline-none",
      "focus-visible:ring-2",
      "focus-visible:ring-[#2F6FED]/50",
      "transition-all",
      "duration-200"
    ],
    "card": [
      "border-l-2",
      "border-[#2F6FED]",
      "pl-6",
      "py-4",
      "bg-transparent"
    ],
    "input": [
      "bg-[#1C2530]",
      "border",
      "border-white/10",
      "rounded-md",
      "text-[#F7F5F0]",
      "placeholder-[#F7F5F0]/30",
      "focus:outline-none",
      "focus:border-[#2F6FED]",
      "focus:ring-2",
      "focus:ring-[#2F6FED]/30",
      "transition-all",
      "duration-200"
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
    "description": "Signal-blue step button with a visible focus ring",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "inline-flex items-center gap-2 font-semibold",
        "rounded-md",
        "transition-all duration-200 ease-out",
        "active:scale-[0.98]",
        "focus:outline-none focus-visible:ring-2 focus-visible:ring-[#2F6FED]/50 focus-visible:ring-offset-2 focus-visible:ring-offset-[#0E1116]"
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
            "classes": "px-4 py-2 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5 text-sm"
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
          "bg-[#2F6FED] text-white",
          "hover:bg-[#2560d4]"
        ]
      },
      "alert": {
        "id": "alert",
        "label": "Alert",
        "labelZh": "警示",
        "classes": [
          "bg-[#E8503A] text-white",
          "hover:bg-[#d4402c]"
        ]
      },
      "ghost": {
        "id": "ghost",
        "label": "Ghost",
        "labelZh": "幽灵",
        "classes": [
          "bg-transparent text-[#F7F5F0]/70 border border-white/10",
          "hover:text-[#F7F5F0] hover:border-white/25"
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
        "default": "Next chapter",
        "type": "text"
      }
    ],
    "states": {
      "hover": []
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Step narration block with index and current-step accent rail",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "border-l-2 border-[#2F6FED]",
        "rounded-none",
        "pl-6 py-4",
        "bg-transparent"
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
            "label": "Tight",
            "labelZh": "紧凑",
            "classes": "py-3"
          },
          {
            "value": "md",
            "label": "Default",
            "labelZh": "默认",
            "classes": "py-4"
          },
          {
            "value": "lg",
            "label": "Roomy",
            "labelZh": "宽松",
            "classes": "py-6"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "step": {
        "id": "step",
        "label": "Step",
        "labelZh": "步骤",
        "classes": []
      },
      "surface": {
        "id": "surface",
        "label": "Surface",
        "labelZh": "面板",
        "classes": [
          "bg-[#1C2530] rounded-md border-l-2"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "The line crosses zero",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "As you reach this step, the chart above highlights the moment the trend flips.",
        "type": "children"
      }
    ],
    "states": {
      "hover": []
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark-field input with a blue focus ring",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "bg-[#1C2530] border border-white/10",
        "rounded-md",
        "px-4 py-2.5",
        "text-[#F7F5F0] placeholder-[#F7F5F0]/30",
        "focus:outline-none focus:border-[#2F6FED] focus:ring-2 focus:ring-[#2F6FED]/30",
        "transition-all duration-200"
      ]
    },
    "parameters": [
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
      "ghost": {
        "id": "ghost",
        "label": "Ghost",
        "labelZh": "幽灵",
        "classes": [
          "bg-transparent border-white/15"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "2024",
        "type": "text"
      }
    ],
    "states": {
      "focus": []
    }
  }
}
```

## 示例提示词

### 数据故事长报道

滚动驱动的数据新闻长报道

```
Create a scrollytelling data feature with:
1. Dark base #0E1116, warm white #F7F5F0 text, signal blue #2F6FED lead accent, vermilion #E8503A for one alert moment
2. A sticky canvas (position: sticky; top:0; height:100vh) holding an SVG line chart
3. 5 text steps (each min-height 80vh) that, via IntersectionObserver with rootMargin -45% 0px -45%, switch the chart between discrete states: draw the line, highlight a peak, flip to a second series, mark the crossover in vermilion, show the final annotation
4. A count-up number in step 3 whose real value lives in the DOM (aria-label) for screen readers
5. A top reading-progress bar driven by scroll
6. All canvas transitions transform/opacity only, 0.6s; prefers-reduced-motion makes them instant and numbers jump to final
7. Mobile: canvas pinned to top half, steps below
```

### 产品原理滚动讲解

分步揭示产品原理的滚动页

```
Create a scrollytelling how-it-works page with:
1. Dark #0E1116 stage, #F7F5F0 type, signal blue #2F6FED focus accent
2. A sticky product diagram (SVG layers) pinned center-viewport
3. 4 steps that light up one diagram layer each via IntersectionObserver, dimming the rest, with a blue focus ring on the active part
4. Each step: a monospace "STEP 0N", a bold title, and body copy capped at 40ch
5. Discrete state switching (data-active on .st-layer), transform/opacity transitions at 0.6s ease-out
6. reduced-motion: instant layer swaps, no tween
7. Honest: any figures animated with count-up also present the real value in text
```

