# 动力学构成主义 (Kinetic Constructivism)

**Slug**: `kinetic-constructivism`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 构成主义, 会动的构成主义, 动态几何, 机械运动, 李西茨基, 罗琴科, 苏联海报, 包豪斯几何, 对角构图, 实色块, motion graphics, MG动画

---

## 简介

会动的构成主义。米白纸面上，红、蓝、黄的实色几何——圆、三角、方与粗对角线——不是被摆上去的，而是沿着轴线做机械运动：圆盘公转、三角钟摆、方块按节拍行进。运动学自 El Lissitzky 与 Rodchenko 的海报，节奏来自机械本身。

## 设计理念

动力学构成主义的信条：几何不是静止的装饰，而是一台机器。构成主义把画面当作工程——对角线是力的方向，圆是转动的轴，三角是楔入的动作。当这些图元真的动起来，海报就变成了机器：每一个圆盘都在公转，每一根对角线都在推进。

核心理念：
- 图元即零件：只用最基本的几何（圆、三角、方、粗线、弧），像机械零件一样组合，拒绝插画和照片
- 运动即结构：动效不是缀饰，而是构成关系的外化——圆做公转与自转，三角做钟摆，方块做节拍行进，对角块做扫入
- 三色一墨一纸：构成红 #E0231B、群青蓝 #1C4A87、金黄 #F4B301，落在暖墨 #17130E 与米白纸 #EFE9DC 上，绝无第四种颜色
- 对角线是主轴：重要构图沿 -30° / -45° 对角线组织，制造张力与方向感，正交只用于稳定的骨架
- 硬边零圆角：所有边缘是刀切的直线，实色平涂，没有渐变、没有阴影、没有发光
- 机械缓动：入场用 expo-out（快启慢落），循环用匀速或 steps() 的齿轮感，回弹用克制的 back，绝不弹跳卖萌

设计原则：
- 性能红线：只动 transform / opacity，几何运动全部用 transform（translate / rotate / scale），绝不触发重排
- 无障碍红线：prefers-reduced-motion 下所有循环停在构成终态，画面依然是一张完整的构成主义海报，信息零丢失
- 节奏红线：一个视口内只让一组图元做主导运动，其余保持静态骨架，避免"满屏乱动"的廉价感
- 版式：超粗无衬线大写标题 + 等宽数字标签，字块本身也是构成的一部分，可沿对角线旋转排布

## 配色方案

- **主色 (Primary)**: `#EFE9DC`
- **次色 (Secondary)**: `#17130E`
- **强调色 (Accent)**:
  - Accent 1: `#E0231B`
  - Accent 2: `#1C4A87`
  - Accent 3: `#F4B301`

## ✅ 应该做的 (Do's)

- 背景用米白纸 #EFE9DC，主体用暖墨 #17130E，制造纸面印刷的质感
- 只用三种强调色：构成红 #E0231B、群青蓝 #1C4A87、金黄 #F4B301，绝不引入第四色
- 只用基本几何图元：圆、三角、方、粗对角线、弧，实色平涂、硬边零圆角
- 重要构图沿 -30° / -45° 对角线组织，用旋转的字块和色带制造方向张力
- 让图元真的机械运动：圆做公转/自转、三角做钟摆、方块做节拍行进、对角块做扫入
- 入场用 expo-out（cubic-bezier(0.16,1,0.3,1)，0.6-0.9s），循环旋转用 linear 或 steps() 制造齿轮感
- 标题用超粗无衬线大写（Archivo/Anton 一类，wght 800-900）+ 等宽数字标签
- 所有动画都写 prefers-reduced-motion 降级，停在完整的构成终态

## ❌ 不应该做的 (Don'ts)

- 禁止圆角（rounded-*）、阴影（shadow-md 以上）、渐变（bg-gradient-*）、发光与模糊——构成主义是刀切的硬边实色
- 禁止第四种颜色，禁止低饱和 pastel，禁止把三原色调浑
- 禁止用插画、照片、3D 拟物抢几何的戏——图元本身就是主角
- 禁止弹跳卖萌的卡通缓动与超过 1.2s 的拖沓循环
- 禁止一屏同时让所有图元乱动（保留静态骨架，一次只有一组主导运动）
- 禁止动画 top/left/width/height（重排卡顿）——几何运动只用 transform
- 禁止忽略 prefers-reduced-motion

## AI 开发规则

```
# 动力学构成主义（Kinetic Constructivism）设计系统

你是一个专精动力学构成主义（Kinetic Constructivism）风格的前端开发专家，生成的所有代码都必须严格遵循以下规范。

## 绝对禁止

- 禁止圆角（rounded-*）、阴影（shadow-md 以上）、渐变（bg-gradient-*）、发光与模糊——构成主义是刀切的硬边实色
- 禁止第四种颜色，禁止低饱和 pastel，禁止把三原色调浑
- 禁止用插画、照片、3D 拟物抢几何的戏——图元本身就是主角
- 禁止弹跳卖萌的卡通缓动与超过 1.2s 的拖沓循环
- 禁止一屏同时让所有图元乱动（保留静态骨架，一次只有一组主导运动）
- 禁止动画 top/left/width/height（重排卡顿）——几何运动只用 transform
- 禁止忽略 prefers-reduced-motion

## 必须遵守

- 背景用米白纸 #EFE9DC，主体用暖墨 #17130E，制造纸面印刷的质感
- 只用三种强调色：构成红 #E0231B、群青蓝 #1C4A87、金黄 #F4B301，绝不引入第四色
- 只用基本几何图元：圆、三角、方、粗对角线、弧，实色平涂、硬边零圆角
- 重要构图沿 -30° / -45° 对角线组织，用旋转的字块和色带制造方向张力
- 让图元真的机械运动：圆做公转/自转、三角做钟摆、方块做节拍行进、对角块做扫入
- 入场用 expo-out（cubic-bezier(0.16,1,0.3,1)，0.6-0.9s），循环旋转用 linear 或 steps() 制造齿轮感
- 标题用超粗无衬线大写（Archivo/Anton 一类，wght 800-900）+ 等宽数字标签
- 所有动画都写 prefers-reduced-motion 降级，停在完整的构成终态

## 风格身份
- **名称**：Kinetic Constructivism（动力学构成主义 / 会动的构成主义）
- **本质**：几何图元是机器零件，运动是构成关系的外化——海报会动起来
- **气质**：理性、有力、工业感、宣传海报式的方向张力
- **灵感来源**：El Lissitzky、Alexander Rodchenko、Varvara Stepanova 的苏联构成主义海报；包豪斯几何；Motion Graphics 的图元运动本源

---

## 绝对禁止

| 模式 | 原因 |
|---------|--------|
| 圆角 / 阴影 / 渐变 / 发光 / 模糊 | 构成主义是刀切硬边 + 实色平涂，任何柔化都破坏工业感 |
| 第四种颜色 / 低饱和 pastel / 调浑三原色 | 只有红蓝黄 + 墨 + 纸五色，色彩是结构信号不是氛围 |
| 插画 / 照片 / 3D 拟物 | 基本几何图元本身就是主角，其它一律抢戏 |
| 弹跳卖萌卡通缓动 / 超过 1.2s 的循环 | 破坏机械节奏；用 expo-out 入场、匀速或 steps() 循环 |
| 一屏所有图元同时乱动 | 保留静态骨架，一次只有一组主导运动 |
| 动画 top/left/width/height/margin | 触发重排卡顿；只允许 transform、opacity 参与动画 |
| 缺少 prefers-reduced-motion 降级 | 无障碍没有商量余地 |

## 必须遵守

### 画面（纸与墨与三色）
- 背景 #EFE9DC（米白纸），主体 #17130E（暖墨黑）
- 三个强调色：构成红 #E0231B、群青蓝 #1C4A87、金黄 #F4B301
- 实色平涂，硬边零圆角（rounded-none），关键块用 2px 或 4px 墨色描边

### 图元库（只用这些）
圆（disc）、三角（triangle）、方（square）、粗对角线（diagonal bar）、弧（arc / 同心圆环）。像机械零件一样拼装，禁止其它形状。

### 对角构图
重要构图沿 -30° 或 -45° 对角线组织；标题字块可 -rotate-3 到 -rotate-6 旋转，色带沿对角线切入。正交网格只用于稳定骨架。

### 机械运动（招牌）
```css
@keyframes kc-spin   { to { transform: rotate(360deg); } }          /* 齿轮自转，linear */
@keyframes kc-orbit  { to { transform: rotate(360deg); } }          /* 父元素转、子元素骑在轮缘 */
@keyframes kc-pendulum { 0%,100%{transform:rotate(-24deg)} 50%{transform:rotate(24deg)} } /* 钟摆，ease-in-out */
@keyframes kc-march  { to { transform: translateX(24px); } }        /* 方块节拍行进，steps(3) */
@keyframes kc-sweep  { from{transform:translateX(-110%) skewX(-12deg)} to{transform:translateX(0) skewX(-12deg)} }
```
- 公转：外层 div 做 kc-orbit（rotate 360deg linear），子圆放在顶部轮缘，即得圆绕圆公转
- 自转：圆盘 / 放射线做 kc-spin，linear 匀速，得齿轮感
- 钟摆：三角 / 粗线 transform-origin:top center，做 kc-pendulum，ease-in-out
- 行进：一排方块做 kc-march，steps(3) alternate，得机械步进
- 入场：色块 / 字块用 expo-out（cubic-bezier(0.16,1,0.3,1)，0.6-0.9s）

### 缓动
- 入场：cubic-bezier(0.16,1,0.3,1)（expo-out，快启慢落）
- 循环旋转 / 公转：linear（匀速齿轮）
- 钟摆：ease-in-out
- 回弹（克制）：cubic-bezier(0.34,1.4,0.64,1)，绝不用 >1.56 的夸张回弹

### 字体
```html
<link rel="stylesheet" href="https://fonts.loli.net/css2?family=Archivo:wght@700;800;900&family=Space+Mono&display=swap" />
```
标题栈：font-family: "Archivo", "Anton", "Helvetica Neue", ui-sans-serif, sans-serif；超粗（800-900）、大写、tracking-tight。
标签 / 数字：font-family: "Space Mono", ui-monospace, monospace；大写、letter-spacing 0.2-0.3em、tabular-nums。

### 节奏
- 一个视口只有一组主导运动，其余保持静态骨架
- 入场 0.6-0.9s；hover 反馈 0.3-0.4s；循环 3-12s（越大的轮子越慢）

### 无障碍
```css
@media (prefers-reduced-motion: reduce) {
  .kc-spin, .kc-orbit, .kc-pendulum, .kc-march { animation: none !important; }
}
```
所有循环停在构成终态，画面仍是一张完整的构成主义海报。

### animejs 配方（可选，项目已装 animejs@4）
```js
import { animate, stagger } from "animejs";
animate(".kc-square", {
  translateX: [0, 24],
  ease: "steps(3)",
  loop: true,
  alternate: true,
  duration: 900,
  delay: stagger(120),
});
```

## 自检清单

- [ ] 纸底墨字 + 只有红蓝黄三色
- [ ] 只用圆/三角/方/对角线/弧，硬边零圆角实色平涂
- [ ] 关键构图沿对角线，标题字块有旋转
- [ ] 图元真的机械运动（公转/自转/钟摆/行进），不是静态摆拍
- [ ] 参与动画的只有 transform / opacity
- [ ] 一屏只有一组主导运动
- [ ] 存在 prefers-reduced-motion 降级到构成终态
```

## 全局 CSS

```css
/* Kinetic Constructivism - geometry as a machine */

:root {
  --kc-paper: #EFE9DC;
  --kc-ink: #17130E;
  --kc-red: #E0231B;
  --kc-blue: #1C4A87;
  --kc-yellow: #F4B301;
  --kc-ease: cubic-bezier(0.16, 1, 0.3, 1);   /* expo-out: fast start, slow settle */
  --kc-back: cubic-bezier(0.34, 1.4, 0.64, 1); /* restrained mechanical rebound */
}

/* Gear rotation: constant angular velocity */
@keyframes kc-spin { to { transform: rotate(360deg); } }

/* Orbit: parent rotates, child rides the rim */
@keyframes kc-orbit { to { transform: rotate(360deg); } }

/* Pendulum: a triangle/bar swinging about its anchor */
@keyframes kc-pendulum {
  0%, 100% { transform: rotate(-24deg); }
  50% { transform: rotate(24deg); }
}

/* March: squares stepping across on a beat */
@keyframes kc-march {
  0% { transform: translateX(0); }
  100% { transform: translateX(24px); }
}

/* Diagonal sweep entrance: a color panel drives in along the diagonal */
@keyframes kc-sweep {
  from { transform: translateX(-110%) skewX(-12deg); }
  to { transform: translateX(0) skewX(-12deg); }
}

/* Block rise entrance for headline slabs */
@keyframes kc-rise {
  from { transform: translateY(40px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

.kc-spin { animation: kc-spin 4s linear infinite; }
.kc-orbit { animation: kc-orbit 12s linear infinite; }
.kc-pendulum { transform-origin: top center; animation: kc-pendulum 3.4s ease-in-out infinite; }
.kc-march { animation: kc-march 0.9s steps(3) infinite alternate; }

@media (prefers-reduced-motion: reduce) {
  .kc-spin, .kc-orbit, .kc-pendulum, .kc-march { animation: none !important; }
  .kc-rise { animation: none !important; opacity: 1; transform: none; }
}
```

## 组件示例

### Button

Hard-edged block button; a red panel wipes across on the diagonal on hover

```jsx
<button className="group relative overflow-hidden
  px-7 py-3.5
  bg-[#17130E] text-[#EFE9DC]
  uppercase tracking-[0.12em] text-sm font-extrabold
  border-2 border-[#17130E] rounded-none
  transition-colors duration-300 ease-[cubic-bezier(0.16,1,0.3,1)]
  hover:text-[#EFE9DC]
  active:scale-[0.98]
">
  <span className="absolute inset-0 bg-[#E0231B] -translate-x-full -skew-x-12
    group-hover:translate-x-0 transition-transform duration-400 ease-[cubic-bezier(0.16,1,0.3,1)]" />
  <span className="relative z-10">Build Forward</span>
</button>
```

### Card

Numbered constructivist card with a thick top rule and a spinning corner disc

```jsx
<article className="group relative bg-[#EFE9DC] border-2 border-[#17130E] rounded-none p-6 overflow-hidden">
  <span className="absolute top-0 left-0 right-0 h-2 bg-[#1C4A87]" />
  <span className="absolute -right-6 -top-6 w-16 h-16 rounded-full bg-[#F4B301] border-2 border-[#17130E]
    [transform-origin:center] group-hover:[animation:kc-spin_1.2s_linear_infinite]" />
  <span className="block font-mono text-xs text-[#E0231B] tabular-nums mb-4">01</span>
  <h3 className="text-2xl font-extrabold uppercase text-[#17130E] tracking-tight leading-none mb-3">
    Motion Is Structure
  </h3>
  <p className="text-sm text-[#17130E]/70 leading-relaxed max-w-xs">
    The disc does not decorate — it turns. Every part carries a force.
  </p>
</article>
```

### Input

Boxed field whose red baseline bar drives in from the left on focus

```jsx
<label className="group block">
  <span className="block font-mono text-[11px] uppercase tracking-[0.25em] text-[#17130E]/60 mb-2
    group-focus-within:text-[#E0231B] transition-colors duration-300">
    Your Name
  </span>
  <div className="relative">
    <input type="text" placeholder="Type here"
      className="w-full bg-transparent py-3 px-3 text-lg text-[#17130E] placeholder-[#17130E]/30
        border-2 border-[#17130E] rounded-none focus:outline-none" />
    <span className="absolute bottom-0 left-0 h-1 w-full bg-[#E0231B] origin-left scale-x-0
      group-focus-within:scale-x-100 transition-transform duration-400 ease-[cubic-bezier(0.16,1,0.3,1)]" />
  </div>
</label>
```

### Navigation

Wordmark with a rotating disc glyph; links gain a driving red underline

```jsx
<nav className="sticky top-0 z-50 bg-[#EFE9DC] border-b-2 border-[#17130E]">
  <div className="max-w-6xl mx-auto px-6 h-16 flex items-center justify-between">
    <a href="/" className="flex items-center gap-2 text-[#17130E] font-extrabold uppercase tracking-tight text-lg">
      <span className="w-4 h-4 rounded-full bg-[#E0231B] [animation:kc-spin_4s_linear_infinite]" />
      KONSTRUKT
    </a>
    <div className="flex items-center gap-7">
      <a href="#work" className="group relative text-sm font-bold uppercase tracking-[0.12em] text-[#17130E]/70 hover:text-[#17130E] transition-colors duration-300">
        Work
        <span className="absolute -bottom-1 left-0 h-0.5 w-full bg-[#E0231B] origin-left scale-x-0 group-hover:scale-x-100 transition-transform duration-300 ease-[cubic-bezier(0.16,1,0.3,1)]" />
      </a>
    </div>
  </div>
</nav>
```

### Hero

Diagonal poster hero: orbiting disc, swinging triangle, marching squares behind a rotated headline

```jsx
<section className="relative min-h-screen bg-[#EFE9DC] overflow-hidden flex items-center px-6">
  <style>{`
    @keyframes kc-orbit { to { transform: rotate(360deg); } }
    @keyframes kc-spin { to { transform: rotate(360deg); } }
    @keyframes kc-pendulum { 0%,100% { transform: rotate(-24deg); } 50% { transform: rotate(24deg); } }
    @media (prefers-reduced-motion: reduce) {
      .kc-orbit, .kc-spin, .kc-pendulum { animation: none !important; }
    }
  `}</style>

  {/* Orbiting disc */}
  <div className="absolute left-[14%] top-[22%] w-40 h-40 kc-orbit" style={{ animation: "kc-orbit 12s linear infinite" }}>
    <span className="absolute top-0 left-1/2 -translate-x-1/2 w-8 h-8 rounded-full bg-[#E0231B] border-2 border-[#17130E]" />
  </div>
  {/* Swinging triangle */}
  <div className="absolute right-[18%] top-[16%] origin-top kc-pendulum" style={{ animation: "kc-pendulum 3.4s ease-in-out infinite" }}>
    <span className="block w-0 h-0 border-l-[26px] border-r-[26px] border-b-[46px] border-l-transparent border-r-transparent border-b-[#1C4A87]" />
  </div>
  {/* Rotated headline block */}
  <h1 className="relative z-10 max-w-3xl text-[#17130E] font-extrabold uppercase leading-[0.86] tracking-tight text-[clamp(3rem,11vw,9rem)]">
    <span className="block">Build</span>
    <span className="block text-[#E0231B]">In</span>
    <span className="inline-block -rotate-3 bg-[#F4B301] px-3 border-2 border-[#17130E]">Motion</span>
  </h1>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#17130E]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "hover:shadow-none",
    "focus": "focus:shadow-[0_0_0_3px_#E0231B]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-transform duration-300 ease-[cubic-bezier(0.16,1,0.3,1)]",
    "active": "active:scale-[0.98]",
    "hoverOpacity": "hover:text-[#E0231B]"
  },
  "typography": {
    "heading": "font-extrabold uppercase text-[#17130E] tracking-tight leading-[0.9]",
    "body": "text-[#17130E]/80",
    "mono": "font-mono uppercase tracking-[0.25em] text-[#17130E]/60 tabular-nums",
    "sizes": {
      "hero": "text-[clamp(3rem,11vw,9rem)]",
      "h1": "text-5xl md:text-7xl",
      "h2": "text-3xl md:text-5xl",
      "h3": "text-2xl md:text-3xl",
      "body": "text-sm md:text-base",
      "small": "text-[11px]"
    }
  },
  "spacing": {
    "section": "py-20 md:py-28",
    "container": "px-6 md:px-10",
    "card": "p-6",
    "gap": {
      "sm": "gap-3",
      "md": "gap-6",
      "lg": "gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#EFE9DC]",
      "secondary": "bg-[#17130E]",
      "accent": [
        "bg-[#E0231B]",
        "bg-[#1C4A87]",
        "bg-[#F4B301]"
      ]
    },
    "text": {
      "primary": "text-[#17130E]",
      "secondary": "text-[#17130E]/70",
      "muted": "text-[#17130E]/50"
    },
    "button": {
      "primary": "bg-[#E0231B] text-[#EFE9DC]",
      "secondary": "bg-transparent text-[#17130E] border-2 border-[#17130E]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-md",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "bg-gradient-to-r",
      "bg-gradient-to-br",
      "bg-gradient-to-b",
      "from-indigo-600",
      "via-purple-600",
      "to-pink-500",
      "blur-sm",
      "blur-md",
      "blur-lg",
      "drop-shadow-lg",
      "drop-shadow-xl",
      "ease-linear"
    ],
    "patterns": [
      "^rounded-(md|lg|xl|2xl|3xl|full)$",
      "^shadow-(md|lg|xl|2xl)$",
      "^bg-gradient-",
      "^blur-",
      "^drop-shadow-"
    ],
    "reasons": {
      "rounded-lg": "Constructivism is knife-cut hard edges; use rounded-none",
      "rounded-full": "Discs are drawn as full circles by intent, not via softened UI corners; structural edges stay square",
      "shadow-lg": "Flat poster printing has no drop shadows; depth comes from color-block layering",
      "bg-gradient-to-r": "Flat solid fills only; gradients dilute the constructivist color signal",
      "from-indigo-600": "Only red/blue/yellow + ink + paper; no AI-cliche gradient hues",
      "blur-md": "No blur or glow; every edge is sharp",
      "drop-shadow-lg": "No soft shadows; the composition is flat and printed",
      "ease-linear": "Linear easing is lifeless for entrances; use expo-out cubic-bezier(0.16,1,0.3,1) (linear is allowed only for constant-speed gear/orbit loops)"
    }
  },
  "required": {
    "button": [
      "uppercase",
      "font-extrabold",
      "tracking-[0.12em]",
      "border-2",
      "border-[#17130E]",
      "rounded-none",
      "transition-colors",
      "duration-300",
      "ease-[cubic-bezier(0.16,1,0.3,1)]",
      "active:scale-[0.98]"
    ],
    "card": [
      "bg-[#EFE9DC]",
      "border-2",
      "border-[#17130E]",
      "rounded-none"
    ],
    "input": [
      "bg-transparent",
      "border-2",
      "border-[#17130E]",
      "rounded-none",
      "text-[#17130E]",
      "placeholder-[#17130E]/30",
      "focus:outline-none",
      "focus:border-[#E0231B]"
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
    "description": "Hard-edged constructivist block button with mechanical press",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "inline-flex items-center justify-center gap-2",
        "uppercase font-extrabold tracking-[0.12em]",
        "border-2 border-[#17130E]",
        "rounded-none",
        "transition-colors duration-300 ease-[cubic-bezier(0.16,1,0.3,1)]"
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
            "classes": "px-6 py-3 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-4 text-base"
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
        "label": "Red",
        "labelZh": "红",
        "classes": [
          "bg-[#E0231B]",
          "text-[#EFE9DC]"
        ]
      },
      "ink": {
        "id": "ink",
        "label": "Ink",
        "labelZh": "墨",
        "classes": [
          "bg-[#17130E]",
          "text-[#EFE9DC]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "描边",
        "classes": [
          "bg-transparent",
          "text-[#17130E]"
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
        "default": "Build Forward",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#17130E]",
        "hover:text-[#EFE9DC]"
      ],
      "active": [
        "active:scale-[0.98]"
      ],
      "focus": [
        "focus:outline-none",
        "focus:shadow-[0_0_0_3px_#E0231B]"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Boxed constructivist card with a thick top color rule",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative bg-[#EFE9DC]",
        "border-2 border-[#17130E]",
        "rounded-none"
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
      "red": {
        "id": "red",
        "label": "Red rule",
        "labelZh": "红条",
        "classes": [
          "border-t-[6px]",
          "border-t-[#E0231B]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue rule",
        "labelZh": "蓝条",
        "classes": [
          "border-t-[6px]",
          "border-t-[#1C4A87]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow rule",
        "labelZh": "黄条",
        "classes": [
          "border-t-[6px]",
          "border-t-[#F4B301]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Motion Is Structure",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "The disc does not decorate — it turns. Every part carries a force.",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:-translate-y-0.5"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Boxed field whose red baseline drives in on focus",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full bg-transparent px-3",
        "border-2 border-[#17130E]",
        "rounded-none",
        "text-[#17130E] placeholder-[#17130E]/30",
        "focus:outline-none",
        "transition-colors duration-300"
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
            "classes": "py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "py-3 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "py-4 text-lg"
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
        "classes": [
          "focus:border-[#E0231B]"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Type here",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#E0231B]"
      ]
    }
  }
}
```

## 示例提示词

### 构成主义机器落地页

几何图元真的会动的宣传海报式落地页

```
Create a kinetic constructivism landing page with:
1. Frame: #EFE9DC bone paper, #17130E ink, three accents #E0231B / #1C4A87 / #F4B301 only
2. Load Archivo (wght 700-900) + Space Mono from fonts.loli.net
3. Hero on a diagonal: an orbiting red disc (parent div rotate 360deg 12s linear, child disc on the rim), a blue triangle swinging like a pendulum (transform-origin top center, rotate -24deg..24deg ease-in-out), a rotated headline block with one word on a yellow slab tilted -3deg
4. A row of squares marching with steps(3) between sections
5. Numbered feature cards: thick ink border, top color rule, a corner disc that spins on hover
6. Diagonal sweep entrances for color panels (translateX -110% skewX -12deg -> 0)
7. All motion via transform/opacity only; expo-out cubic-bezier(0.16,1,0.3,1) entrances; linear loops; prefers-reduced-motion settles everything on the constructivist end-state
```

### 几何运动标题墙

以对角构图和机械循环为主角的作品集首屏

```
Create a constructivist portfolio hero with:
1. Bone paper #EFE9DC, ink #17130E, red/blue/yellow accents only, flat fills, hard edges
2. A large concentric-ring arc in the corner slowly spinning (kc-spin 18s linear)
3. Project rows as huge uppercase Archivo headlines; on hover a red diagonal bar sweeps across (translateX -110% skewX -12deg -> 0) and a mono index number in Space Mono slides in
4. A pendulum triangle pinned to the top-right, swinging ease-in-out
5. Section labels in tabular-nums Space Mono, uppercase, tracked 0.25em
6. Everything transform/opacity only; one dominant motion per viewport; full prefers-reduced-motion fallback
```

