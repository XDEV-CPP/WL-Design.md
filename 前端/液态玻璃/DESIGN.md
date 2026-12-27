# 液态玻璃 (Liquid Glass)

**Slug**: `liquid-glass`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 液态玻璃, 流动玻璃, Apple, 透明材质, 光学折射, 浮动导航, 回弹

---

## 简介

通透的玻璃浮在内容之上：中心清晰、边缘轻折光，白色细高光勾勒厚度。用在浮动导航、搜索和控制面板，触碰时轻压、拖动时伸展、松手后回弹。

## 设计理念

玻璃属于操作层。先布置清晰的内容，再把用户下一步要用的导航、搜索和控制放在其上方。玻璃从场景借色，靠一条细高光表现厚度。折射集中在边缘，中心要能辨认原来的线条和纹理。

材质分成三种：清透玻璃给有纹理的图片或图形上的小控件；着色玻璃给菜单、搜索和设置；实体表面承载正文、列表和表格。动效来自手势：按下轻压，拖动时沿方向伸展，释放后迅速归位。

## 配色方案

- **主色 (Primary)**: `#f3f2ed`
- **次色 (Secondary)**: `#202929`
- **强调色 (Accent)**:
  - Accent 1: `#25414a`
  - Accent 2: `#e4efeb`
  - Accent 3: `#c7e4e5`
  - Accent 4: `#557b79`

## ✅ 应该做的 (Do's)

- 把浮动导航和主要控件作为玻璃层，正文和长列表放在实体表面。
- 让中心保留背景细节，把中性折射和约 1px 的白色高光集中在边缘。
- 过亮、复杂或变化大的背景上提高着色浓度，保持文字和焦点清晰。
- 短操作用胶囊，浮层用 22–28px 圆角；底栏内共用一块移动的选中胶囊。
- 按压约 110ms，释放在约 420ms 内归位；键盘和触屏都能操作。
- 提供静止和实体材质选项；不支持实时折射时保留色调、细边和可读性。

## ❌ 不应该做的 (Don'ts)

- 避免霓虹标题、彩虹边框、发光描边和夸张的 RGB 分离；真实折射边缘允许微量色散。
- 不要给每个卡片或每个导航按钮单独加一层玻璃。
- 不要用重度模糊掩盖背景，也不要把 CSS 模糊描述成实时折射。
- 不要让内容文字变形或让动效循环；也不要用纯颜色区分选中、禁用与聚焦。
- 不要将清透白字控件直接放在高亮背景上，或把拖动作为唯一操作方式。

## AI 开发规则

```
# 液态玻璃 · 实现规范

## 绝对禁止

- 避免霓虹标题、彩虹边框、发光描边和夸张的 RGB 分离；真实折射边缘允许微量色散。
- 不要给每个卡片或每个导航按钮单独加一层玻璃。
- 不要用重度模糊掩盖背景，也不要把 CSS 模糊描述成实时折射。
- 不要让内容文字变形或让动效循环；也不要用纯颜色区分选中、禁用与聚焦。
- 不要将清透白字控件直接放在高亮背景上，或把拖动作为唯一操作方式。

## 必须遵守

- 把浮动导航和主要控件作为玻璃层，正文和长列表放在实体表面。
- 让中心保留背景细节，把中性折射和约 1px 的白色高光集中在边缘。
- 过亮、复杂或变化大的背景上提高着色浓度，保持文字和焦点清晰。
- 短操作用胶囊，浮层用 22–28px 圆角；底栏内共用一块移动的选中胶囊。
- 按压约 110ms，释放在约 420ms 内归位；键盘和触屏都能操作。
- 提供静止和实体材质选项；不支持实时折射时保留色调、细边和可读性。

## 材质与层级
- 先做内容层，再把玻璃放在操作层。阅读内容用纸白 #f3f2ed 或白色，标题和正文用墨色 #202929。
- 用深青灰 #25414a 的等高线、照片或滚动内容给玻璃提供可辨认的纹理。玻璃跟随场景色；不在材质本身涂彩虹。
- 清透玻璃用在经过对比度检查的深色媒体上，例如浮动底栏和单个工具按钮。中心低模糊，边缘约 1px 白色方向性高光。
- 着色玻璃用在搜索、菜单、设置面板等带文字的操作层，先保证清楚再保留少量背景。
- 正文、卡片内容、密集列表和表格保持实体表面。大面积玻璃会抹平内容层级。

## 光学实现
- 在支持的 Chromium 浏览器，必须默认启用真实 SVG 背景位移；只用半透明背景和 blur 不构成液态玻璃。位移图由曲面法线和 Snell 折射曲线生成，在中心完全中性，靠窄边带弯折。允许极轻的 RGB 色散。仅处理背景，把可交互子元素留在滤镜之外。
- 只有检测到可用的 SVG 背景滤镜且贴图准备好才启用折射。浏览器只支持模糊时，清透层可用约 4px，着色层约 12px；完全无滤镜时用实体填色。
- 先准备不透明底色和可靠文字对比，再逐步增强材质。用直线网格和深浅背景检查折射，避免以彩色边框模拟。

## 组件与交互
- 底栏使用一个共享胶囊容器，按钮用真实导航或可按压语义。选中态除颜色外有轮廓或位置；拖拽时选中胶囊横向拉伸，松手后落到目标，点按和键盘也能切换。
- 按钮和搜索用胶囊形状，面板约 22–28px 圆角。按下约 110ms 轻压，释放约 420ms 归位。留出至少 44px 触控目标。
- 搜索和输入保留可见标签。弹层能用 Escape 关闭并把焦点交回触发按钮；禁用态不可触发。
- 对比度随背景检查，普通文本至少 4.5:1。焦点环可辨，减少动态效果时取消拉伸和弹跳；减少透明度或强制颜色时使用实体底色。
- 展示页用真实背景切换、折射调节和同位置清透/磨砂对比来说明材质。移动透镜只更新位置，不重建位移图。拖动取消、失去捕获或 Escape 时恢复起点，方向键和居中按钮提供等价操作。不要用没有接通音频的播放器或占位功能填充展示。
- 不使用霓虹标题、绘制的彩虹边、整页重模糊、循环抖动、发光文字或重复叠滤镜。
- CSS tokens/recipes 仅是降级外观，必须搭配共享 LiquidGlass 渲染器。参考固定实现：rdev/liquid-glass-react@ac48eab18d1f7f444ae30002d240cae29c863a21；9und30/glassy-liquid@2361eb1f03979703db988180028ccc6d5fc23fe5；shuding/liquid-glass@a2d2e847f793430e3409a52927af815a23f4d372。复制或改编须保留完整 MIT 署名。
```

## 全局 CSS

```css
/* Liquid Glass fallback skin. Live rim refraction requires the shared LiquidGlass renderer. Use .liquid-system on the owning region. */
.liquid-system {
  --liquid-paper: #f3f2ed;
  --liquid-ink: #202929;
  --liquid-muted: #4c5d57;
  --liquid-scene: #25414a;
  --liquid-glint: rgb(255 255 255 / 62%);
  --liquid-rim: rgb(255 255 255 / 25%);
  --liquid-clear-fill: rgb(15 25 32 / 21%);
  --liquid-tinted-fill: rgb(17 29 37 / 88%);
  --liquid-opaque: #20343b;
  --liquid-on-glass: #fff;
  --liquid-selection: rgb(255 255 255 / 18%);
  --liquid-placeholder: #d5e0e0;
  --liquid-focus: #c7e4e5;
  --liquid-focus-on-paper: #557b79;
  --liquid-panel-radius: 24px;
  --liquid-press: 110ms;
  --liquid-release: 420ms cubic-bezier(.26, 1.55, .52, 1);
  color: var(--liquid-ink);
  background: var(--liquid-paper);
  font-family: system-ui, sans-serif;
}

.liquid-system [data-liquid-tone="light"] {
  --liquid-clear-fill: rgb(243 242 237 / 68%);
  --liquid-tinted-fill: rgb(243 242 237 / 92%);
  --liquid-opaque: #f3f2ed;
  --liquid-on-glass: #202929;
  --liquid-selection: rgb(32 41 41 / 12%);
  --liquid-placeholder: #4c5d57;
  --liquid-focus: var(--liquid-focus-on-paper);
}

.liquid-scene {
  display: grid;
  justify-items: start;
  align-content: center;
  min-block-size: 18rem;
  gap: 1rem;
  padding: clamp(1.5rem, 5vw, 4rem);
  border-radius: var(--liquid-panel-radius);
  color: #fff;
  background:
    repeating-linear-gradient(163deg, transparent 0 19px, rgb(221 239 234 / 16%) 20px 21px),
    linear-gradient(140deg, #18262e, var(--liquid-scene) 62%, #486d72);
}

.liquid-kicker {
  margin: 0;
  font-size: .75rem;
  font-weight: 600;
  letter-spacing: .08em;
}

.liquid-glass {
  --liquid-fill: var(--liquid-clear-fill);
  --liquid-blur: blur(4px);
  position: relative;
  box-sizing: border-box;
  border: 1px solid var(--liquid-rim);
  border-radius: var(--liquid-panel-radius);
  color: var(--liquid-on-glass);
  background-color: var(--liquid-opaque);
  box-shadow: inset 0 1px 0 var(--liquid-glint), 0 8px 24px -18px rgb(8 24 38 / 55%);
}

.liquid-glass--tinted {
  --liquid-fill: var(--liquid-tinted-fill);
  --liquid-blur: blur(12px);
}

@supports ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .liquid-glass {
    background-color: var(--liquid-fill);
    -webkit-backdrop-filter: var(--liquid-blur);
    backdrop-filter: var(--liquid-blur);
  }
}

/* Only opt in after verifying SVG backdrop support and attaching a live lens map. */
.liquid-glass[data-liquid-optics="svg"] {
  backdrop-filter: var(--liquid-refraction-filter, var(--liquid-blur));
}

.liquid-content {
  padding: clamp(1rem, 3vw, 2rem);
  border: 1px solid #d9e0db;
  border-radius: var(--liquid-panel-radius);
  background: #fff;
  color: var(--liquid-ink);
}

.liquid-dock {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 4px;
  max-inline-size: 100%;
  padding: 5px;
  border-radius: 999px;
}

.liquid-button,
.liquid-input {
  box-sizing: border-box;
  min-block-size: 44px;
  border-radius: 999px;
  padding: .625rem 1rem;
  font: inherit;
}

.liquid-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: inherit;
  text-decoration: none;
  cursor: pointer;
}

.liquid-button[aria-current]:not([aria-current="false"]),
.liquid-button[aria-pressed="true"] {
  background: var(--liquid-selection);
  box-shadow: inset 0 1px 0 var(--liquid-glint);
}

.liquid-pressable {
  transition: transform var(--liquid-release);
}

.liquid-pressable:active:not(:disabled) {
  transform: scale(.97, .92);
  transition-duration: var(--liquid-press);
}

.liquid-button:disabled {
  opacity: .55;
  cursor: not-allowed;
}

.liquid-field {
  display: grid;
  gap: .375rem;
}

.liquid-input {
  inline-size: 100%;
}

.liquid-input::placeholder {
  color: var(--liquid-placeholder);
  opacity: 1;
}

.liquid-content :focus-visible {
  outline: 2px solid var(--liquid-focus-on-paper);
  outline-offset: 3px;
}

.liquid-button:focus-visible,
.liquid-input:focus-visible {
  outline: 2px solid var(--liquid-focus);
  outline-offset: 3px;
}

.liquid-system[data-liquid-transparency="reduce"] .liquid-glass {
  -webkit-backdrop-filter: none;
  backdrop-filter: none;
  background-color: var(--liquid-opaque);
}

@media (prefers-reduced-transparency: reduce) {
  .liquid-system .liquid-glass {
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
    background-color: var(--liquid-opaque);
  }
}

@media (prefers-reduced-motion: reduce) {
  .liquid-system .liquid-pressable {
    transition: none;
  }
  .liquid-system .liquid-pressable:active {
    transform: none;
  }
}

@media (forced-colors: active) {
  .liquid-system .liquid-glass {
    border: 1px solid ButtonText;
    color: ButtonText;
    background: ButtonFace;
    -webkit-backdrop-filter: none;
    backdrop-filter: none;
    box-shadow: none;
  }
  .liquid-button[aria-current]:not([aria-current="false"]),
  .liquid-button[aria-pressed="true"] {
    outline: 1px solid Highlight;
    outline-offset: -2px;
  }
  .liquid-button:focus-visible,
  .liquid-input:focus-visible {
    outline-color: Highlight;
  }
}
```

## 组件示例

### 玻璃按钮

胶囊形操作按钮，细高光，按下轻压，适合在深色场景上操作。

```jsx
import { LiquidGlass } from "@/components/liquid-glass/liquid-glass";

<LiquidGlass appearance="clear" radius={999} className="inline-block text-white"
  settings={{ refraction: 62, depth: 40, spread: 52, dispersion: 5, frost: 1.1, light: 72 }}
  tint="rgba(20,43,54,0.64)">
  <button type="button" className="liquid-button liquid-pressable">查看场景</button>
</LiquidGlass>
```

### 玻璃信息卡

短信息浮在清透玻璃上，背景只在边缘弯折；长篇正文使用实体阅读面板。

```jsx
import { LiquidGlass } from "@/components/liquid-glass/liquid-glass";

<LiquidGlass appearance="clear" radius={24} className="max-w-72 text-[#17374c]"
  settings={{ refraction: 62, depth: 40, spread: 52, dispersion: 5, frost: 1.1, light: 72 }}
  tint="rgba(240,250,255,0.065)" contentClassName="min-h-36 px-5 py-4">
  <article>
    <h2 className="font-sans text-base font-semibold">冰河湖的光</h2>
    <p className="mt-1 text-xs">冰岛 · 杰古沙龙冰河湖</p>
  </article>
</LiquidGlass>
```

### 玻璃搜索

着色胶囊保持输入文字清晰，始终提供可见标签和键盘焦点。

```jsx
import { LiquidGlass } from "@/components/liquid-glass/liquid-glass";

<label className="liquid-field">
  <span>搜索场景</span>
  <LiquidGlass appearance="clear" radius={999} className="text-white"
    settings={{ refraction: 62, depth: 40, spread: 52, dispersion: 5, frost: 1.1, light: 72 }}
    tint="rgba(20,43,54,0.72)">
    <input className="liquid-input" type="search" placeholder="例如：潮汐" />
  </LiquidGlass>
</label>
```

### 浮动底栏

共用一块清透玻璃，选中项有胶囊形轮廓和语义状态。

```jsx
import { LiquidGlass } from "@/components/liquid-glass/liquid-glass";

<LiquidGlass appearance="clear" radius={999} className="inline-block text-white"
  settings={{ refraction: 62, depth: 40, spread: 52, dispersion: 5, frost: 1.1, light: 72 }}
  tint="rgba(20,43,54,0.64)">
  <nav className="liquid-dock" aria-label="场景导航">
    <a href="#tide" className="liquid-button" aria-current="page">潮汐</a>
    <a href="#ridge" className="liquid-button">山脊</a>
    <a href="#rain" className="liquid-button">细雨</a>
  </nav>
</LiquidGlass>
```

### 光学场景

让等高线经过玻璃下面，保留清晰的标题和足够的控件对比度。

```jsx
import { LiquidGlass } from "@/components/liquid-glass/liquid-glass";

<section className="liquid-scene" id="tide">
  <p className="liquid-kicker">光学场景</p>
  <h1>潮汐</h1>
  <LiquidGlass appearance="clear" radius={999} tint="rgba(20,43,54,0.64)">
    <a className="liquid-button" href="#scenes">浏览场景</a>
  </LiquidGlass>
</section>
```

### 实体页脚

页脚使用与内容一致的实体材质，为信息留出清晰的收尾。

```jsx
<footer className="liquid-content" id="scenes">
  <p>场景资料库</p>
  <a href="#tide">回到潮汐</a>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-white/24",
    "radius": "rounded-[24px]",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_2px_8px_rgba(8,24,50,0.08)]",
    "md": "shadow-[0_8px_22px_rgba(8,24,50,0.12)]",
    "lg": "shadow-[0_12px_32px_rgba(8,24,50,0.16)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_14px_32px_rgba(8,24,50,0.16)]",
    "focus": "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#557b79] dark:focus-visible:ring-[#c7e4e5]",
    "colored": {
      "inner": "[box-shadow:inset_0_1px_0_rgba(255,255,255,0.48)]",
      "teal": "shadow-[0_8px_24px_rgba(37,65,74,0.14)]"
    }
  },
  "interaction": {
    "transition": "transition-[transform,background-color,border-color,box-shadow] duration-[420ms] ease-[cubic-bezier(0.2,0.8,0.2,1)] motion-reduce:transition-none",
    "active": "active:duration-[110ms] active:scale-[0.985] active:translate-y-px motion-reduce:active:duration-0 motion-reduce:active:scale-100 motion-reduce:active:translate-y-0",
    "hoverOpacity": "hover:bg-[#25414a]/95"
  },
  "typography": {
    "heading": "font-medium tracking-[-0.025em] text-[#202929]",
    "body": "font-sans text-[#202929]",
    "mono": "font-mono tabular-nums text-[#25414a]",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-8xl",
      "h1": "text-4xl md:text-5xl",
      "h2": "text-3xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    },
    "subtitle": "font-medium text-[#4c5d57]"
  },
  "spacing": {
    "section": "py-16 md:py-24",
    "container": "px-6 md:px-8",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-4",
      "md": "gap-6",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f3f2ed]",
      "secondary": "bg-[#e4efeb]",
      "accent": [
        "bg-[#e4efeb]",
        "bg-white",
        "bg-[#c7e4e5]"
      ]
    },
    "text": {
      "primary": "text-[#202929]",
      "secondary": "text-[#25414a]",
      "muted": "text-[#4c5d57]"
    },
    "button": {
      "primary": "bg-[#25414a]/85 text-white border border-white/25 backdrop-blur-[10px]",
      "secondary": "bg-[#25414a] text-white border border-white/24"
    }
  },
  "forbidden": {
    "classes": [
      "bg-[#ff2d92]",
      "bg-[#a855f7]",
      "bg-[#4ecdc4]",
      "text-[#ff2d92]",
      "text-[#a855f7]",
      "from-[#ff6b6b]",
      "via-[#4ecdc4]",
      "to-[#a855f7]",
      "backdrop-saturate-[1.8]",
      "backdrop-saturate-200"
    ],
    "patterns": [
      "(?:^|:)(?:from|via|to)-\\[#(?:ff6b6b|ff2d92|a855f7|4ecdc4)",
      "^backdrop-saturate-",
      "^text-transparent$"
    ],
    "reasons": {
      "bg-[#ff2d92]": "Use muted glass tints and the teal scene palette, not neon surfaces.",
      "bg-[#a855f7]": "The material uses neutral light, not purple neon surfaces.",
      "bg-[#4ecdc4]": "Keep cyan as a restrained highlight rather than a filled surface.",
      "text-[#ff2d92]": "Keep interface text neutral and readable.",
      "text-[#a855f7]": "Keep interface text neutral and readable.",
      "from-[#ff6b6b]": "Liquid Glass uses a fine neutral rim, not rainbow borders.",
      "via-[#4ecdc4]": "Liquid Glass uses a fine neutral rim, not rainbow borders.",
      "to-[#a855f7]": "Liquid Glass uses a fine neutral rim, not rainbow borders.",
      "backdrop-saturate-[1.8]": "Keep colors from the scene natural instead of boosting saturation.",
      "backdrop-saturate-200": "Keep colors from the scene natural instead of boosting saturation."
    }
  },
  "required": {
    "button": [
      "relative",
      "inline-flex",
      "items-center",
      "justify-center",
      "min-h-[44px]",
      "min-w-[44px]",
      "rounded-full",
      "border",
      "backdrop-blur-[10px]",
      "transition-[transform,background-color,border-color,box-shadow]",
      "duration-[420ms]",
      "active:duration-[110ms]",
      "active:scale-[0.985]",
      "motion-reduce:transition-none"
    ],
    "card": [
      "relative",
      "rounded-[24px]",
      "border",
      "shadow-[0_12px_32px_rgba(8,24,50,0.12)]",
      "transition-[transform,background-color,border-color,box-shadow]",
      "duration-[420ms]",
      "motion-reduce:transition-none"
    ],
    "input": [
      "w-full",
      "min-h-[44px]",
      "rounded-full",
      "border",
      "backdrop-blur-[12px]",
      "focus:outline-none",
      "transition-[background-color,border-color,box-shadow]",
      "duration-[420ms]",
      "motion-reduce:transition-none"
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
    "description": "CSS fallback skin for a tinted pill; pair with LiquidGlass for real edge refraction, a sharp label, and tactile press",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "relative",
        "isolate inline-flex items-center justify-center gap-2 select-none",
        "min-h-[44px] min-w-[44px]",
        "font-medium",
        "backdrop-blur-[10px] rounded-full border text-white",
        "shadow-[0_4px_16px_rgba(8,24,50,0.16)]",
        "transition-[transform,background-color,border-color,box-shadow] duration-[420ms] ease-[cubic-bezier(0.2,0.8,0.2,1)]",
        "active:duration-[110ms] active:scale-[0.985] active:translate-y-px",
        "motion-reduce:transition-none motion-reduce:active:duration-0 motion-reduce:active:scale-100 motion-reduce:active:translate-y-0",
        "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#557b79] dark:focus-visible:ring-[#c7e4e5]"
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
            "classes": "px-4 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5 md:px-6 md:py-3 text-sm md:text-base"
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
        "label": "Tinted",
        "labelZh": "柔色玻璃",
        "classes": [
          "bg-white/12 border-white/25"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Clear",
        "labelZh": "清透玻璃",
        "classes": [
          "bg-white/5 border-white/25"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Solid",
        "labelZh": "实色",
        "classes": [
          "bg-[#25414a] border-white/28"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent",
          "border-white/45"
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
        "hover:bg-white/16 hover:border-white/40 hover:shadow-[0_8px_22px_rgba(8,24,50,0.18)]"
      ],
      "active": [
        "active:duration-[110ms] active:scale-[0.985] active:translate-y-px"
      ],
      "focus": [
        "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#557b79] dark:focus-visible:ring-[#c7e4e5]"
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
    "description": "Solid reading card; clear/tinted variants are CSS fallback skins and require the shared LiquidGlass renderer for live curved-rim refraction",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "rounded-[24px] border",
        "shadow-[0_12px_32px_rgba(8,24,50,0.12)]",
        "transition-[transform,background-color,border-color,box-shadow] duration-[420ms] ease-[cubic-bezier(0.2,0.8,0.2,1)] motion-reduce:transition-none"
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
            "classes": "p-5 md:p-7"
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
        "trueClasses": "motion-safe:hover:-translate-y-0.5 cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Solid",
        "labelZh": "实色",
        "classes": [
          "bg-[#f3f2ed] border-[#557b79]/18 text-[#202929]"
        ]
      },
      "light": {
        "id": "light",
        "label": "Clear",
        "labelZh": "清透玻璃",
        "classes": [
          "bg-white/10 border-white/35 text-white backdrop-blur-[8px]"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Tinted",
        "labelZh": "柔色玻璃",
        "classes": [
          "bg-[#202929]/78 border-white/24 text-white backdrop-blur-[12px]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Deep Teal",
        "labelZh": "深青玻璃",
        "classes": [
          "bg-[#25414a]/86 border-white/28 text-white backdrop-blur-[12px]"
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
        "motion-safe:hover:-translate-y-0.5 hover:shadow-[0_16px_36px_rgba(8,24,50,0.16)]"
      ],
      "active": [
        "active:duration-[110ms] active:scale-[0.995] active:translate-y-px motion-reduce:active:scale-100 motion-reduce:active:translate-y-0"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "CSS fallback skin for a tinted search field; the outer LiquidGlass renderer supplies refraction while input text stays sharp",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "min-h-[44px]",
        "backdrop-blur-[12px]",
        "rounded-full border",
        "focus:outline-none",
        "transition-[background-color,border-color,box-shadow] duration-[420ms] ease-[cubic-bezier(0.2,0.8,0.2,1)] motion-reduce:transition-none"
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
            "classes": "px-4 py-2.5 md:px-5 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3 md:px-6 md:py-4 text-base md:text-lg"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Tinted",
        "labelZh": "柔色玻璃",
        "classes": [
          "bg-white/12 border-white/24 text-white placeholder:text-white/60"
        ]
      },
      "filled": {
        "id": "filled",
        "label": "Solid",
        "labelZh": "实色",
        "classes": [
          "bg-[#f3f2ed] border-[#557b79]/24 text-[#202929] placeholder:text-[#557b79]"
        ]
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
        "focus:border-[#557b79] focus-visible:ring-2 focus-visible:ring-[#557b79] dark:focus-visible:border-[#c7e4e5] dark:focus-visible:ring-[#c7e4e5]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "glassPanel": {
    "id": "glassPanel",
    "name": "Glass Panel",
    "nameZh": "玻璃面板",
    "description": "Tinted fallback panel for controls and popovers; the shared LiquidGlass renderer is required on compatible engines",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "bg-[#202929]/78 backdrop-blur-[12px]",
        "rounded-[28px] border border-white/24 text-white",
        "shadow-[0_12px_36px_rgba(8,24,50,0.14)]",
        "[box-shadow:inset_0_1px_0_rgba(255,255,255,0.38)]"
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
            "classes": "p-6 md:p-8"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-8 md:p-12"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-10 md:p-16"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Tinted",
        "labelZh": "柔色玻璃",
        "classes": []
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
  "refractionBadge": {
    "id": "refractionBadge",
    "name": "Refraction Badge",
    "nameZh": "折射徽章",
    "description": "CSS fallback badge skin with status tint; use LiquidGlass for optical refraction, and keep this noninteractive label separate from control hit areas",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative inline-flex items-center gap-1.5",
        "backdrop-blur-[8px] rounded-full border text-white",
        "[box-shadow:inset_0_1px_0_rgba(255,255,255,0.42)]"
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
            "classes": "px-2.5 py-1 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-1.5 text-sm"
          }
        ],
        "default": "sm"
      },
      {
        "id": "pulse",
        "label": "Pulse Animation",
        "labelZh": "脉冲动画",
        "type": "boolean",
        "default": false,
        "trueClasses": "motion-safe:animate-[pulse_420ms_ease-out_1]"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Clear",
        "labelZh": "清透玻璃",
        "classes": [
          "bg-white/12 border-white/24"
        ]
      },
      "success": {
        "id": "success",
        "label": "Success",
        "labelZh": "成功",
        "classes": [
          "bg-[#35675c]/42 border-[#c7e4e5]/35"
        ]
      },
      "warning": {
        "id": "warning",
        "label": "Warning",
        "labelZh": "警告",
        "classes": [
          "bg-[#85714d]/50 border-[#e8dcc3]/40"
        ]
      },
      "error": {
        "id": "error",
        "label": "Error",
        "labelZh": "错误",
        "classes": [
          "bg-[#7b4844]/48 border-[#efd2ca]/38"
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
        "default": "Badge",
        "type": "text"
      }
    ],
    "states": {}
  },
  "glassStack": {
    "id": "glassStack",
    "name": "Glass Stack",
    "nameZh": "玻璃堆叠",
    "description": "Layout-only fallback composition for stable content and one optical control layer; supply the LiquidGlass renderer for the glass layer",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative"
      ]
    },
    "parameters": [
      {
        "id": "layers",
        "label": "Layers",
        "labelZh": "层数",
        "type": "select",
        "options": [
          {
            "value": "3",
            "label": "3 Layers",
            "labelZh": "3层",
            "classes": ""
          },
          {
            "value": "4",
            "label": "4 Layers",
            "labelZh": "4层",
            "classes": ""
          },
          {
            "value": "5",
            "label": "5 Layers",
            "labelZh": "5层",
            "classes": ""
          }
        ],
        "default": "3"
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
        "id": "children",
        "label": "Cards",
        "labelZh": "卡片",
        "required": true,
        "type": "children"
      }
    ],
    "states": {}
  },
  "nav": {
    "id": "nav",
    "name": "Navigation",
    "nameZh": "导航栏",
    "description": "Fallback navigation skin; wrap the navigation in LiquidGlass so compatible engines show real rim refraction",
    "skeleton": {
      "element": "nav",
      "baseClasses": [
        "mx-auto inline-flex w-fit max-w-full items-center gap-1 rounded-full",
        "backdrop-blur-[8px] border px-2 py-1.5",
        "[box-shadow:inset_0_1px_0_rgba(255,255,255,0.48),0_6px_22px_rgba(8,24,50,0.16)]"
      ]
    },
    "parameters": [
      {
        "id": "sticky",
        "label": "Sticky",
        "labelZh": "固定",
        "type": "boolean",
        "default": false,
        "trueClasses": "fixed top-0 left-0 right-0 z-50"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Clear",
        "labelZh": "清透玻璃",
        "classes": [
          "bg-white/10 border-white/26 text-white"
        ]
      },
      "solid": {
        "id": "solid",
        "label": "Solid",
        "labelZh": "实色",
        "classes": [
          "bg-[#f3f2ed]/95 border-[#557b79]/18 text-[#202929]"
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
    ],
    "states": {}
  },
  "toggle": {
    "id": "toggle",
    "name": "Toggle Switch",
    "nameZh": "开关",
    "description": "CSS fallback toggle skin with a 44px minimum button hit area around a smaller visual track; wire aria-pressed and onClick, and use LiquidGlass for optical refraction",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "relative",
        "inline-grid min-h-[44px] min-w-[44px] place-items-center rounded-full border-0 bg-transparent p-0 text-white",
        "before:pointer-events-none before:absolute before:left-1/2 before:top-1/2 before:-translate-x-1/2 before:-translate-y-1/2 before:content-['']",
        "before:w-[var(--toggle-track-width)] before:h-[var(--toggle-track-height)] before:rounded-full before:border before:border-white/24 before:bg-white/12 before:backdrop-blur-[8px]",
        "[&>*]:pointer-events-none [&>*]:absolute [&>*]:top-1/2 [&>*]:-translate-y-1/2 [&>*]:left-[calc((100%-var(--toggle-track-width))/2+2px)]",
        "transition-[transform,background-color,border-color,box-shadow] duration-[420ms] ease-[cubic-bezier(0.2,0.8,0.2,1)]",
        "active:duration-[110ms] active:scale-[0.98] active:translate-y-px",
        "motion-reduce:transition-none motion-reduce:active:duration-0 motion-reduce:active:scale-100 motion-reduce:active:translate-y-0",
        "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#557b79] dark:focus-visible:ring-[#c7e4e5]"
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
            "classes": "w-10 [--toggle-track-width:40px] [--toggle-track-height:24px]"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-12 [--toggle-track-width:48px] [--toggle-track-height:28px]"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-14 [--toggle-track-width:56px] [--toggle-track-height:32px]"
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
        "id": "thumb",
        "label": "Thumb",
        "labelZh": "滑块",
        "required": true,
        "type": "children"
      }
    ],
    "states": {
      "active": [
        "[&.active]:before:bg-[#557b79]/82 [&[aria-pressed=true]]:before:bg-[#557b79]/82",
        "[&.active]:before:border-[#c7e4e5]/72 [&[aria-pressed=true]]:before:border-[#c7e4e5]/72",
        "[&.active>*]:translate-x-[calc(var(--toggle-track-width)-var(--toggle-track-height))] [&[aria-pressed=true]>*]:translate-x-[calc(var(--toggle-track-width)-var(--toggle-track-height))]"
      ]
    }
  },
  "slider": {
    "id": "slider",
    "name": "Slider",
    "nameZh": "滑块",
    "description": "CSS fallback visual track only; pair with a keyboard-accessible range input and at least a 44px hit area, and use LiquidGlass where optical refraction is needed",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "relative",
        "h-2",
        "bg-white/12 backdrop-blur-[8px]",
        "rounded-full",
        "border border-white/22",
        "[box-shadow:inset_0_1px_0_rgba(255,255,255,0.42)]"
      ]
    },
    "parameters": [
      {
        "id": "width",
        "label": "Width",
        "labelZh": "宽度",
        "type": "select",
        "options": [
          {
            "value": "sm",
            "label": "Small",
            "labelZh": "小",
            "classes": "w-32"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-48"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-64"
          },
          {
            "value": "full",
            "label": "Full",
            "labelZh": "全宽",
            "classes": "w-full"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Clear",
        "labelZh": "清透玻璃",
        "classes": []
      },
      "accent": {
        "id": "accent",
        "label": "Tinted",
        "labelZh": "柔色玻璃",
        "classes": [
          "[&>.fill]:bg-[#c7e4e5]"
        ]
      }
    },
    "slots": [
      {
        "id": "fill",
        "label": "Fill Track",
        "labelZh": "填充轨道",
        "required": true,
        "type": "children"
      }
    ],
    "states": {}
  }
}
```

## 示例提示词

### 清透材质体验

在同一幅画面上移动透镜，比较真实折射和磨砂。

```
设计一个液态玻璃材质体验页。用有明确许可的明亮照片承托一枚可移动的透明透镜，提供照片、等高线、网格三种真实背景切换，以及同一位置的清透/磨砂对比和折射强度调节。内容文字保持锐利。拖动取消或 Escape 恢复起点，方向键可移动、按钮可居中。适配深浅主题、触屏、减少运动和减少透明度；不支持 SVG 背景折射时明确显示磨砂降级。不要添加占位播放器。
```

### 快速控制面板

可读的设置浮层和独立的滑块、开关。

```
用深青灰光学场景承托着色控制面板。包含亮度、音量、两项切换和关闭按钮。白色细边只在光照方向突出；旋钮拖动时增强触感，正文和数值始终清楚。Escape 关闭并恢复焦点；背景太亮时提高面板不透明度。
```

### 图册与悬浮搜索

照片保持清晰，导航和搜索用适当透明度的玻璃。

```
设计一套作品图册。照片和说明保持实体材质，把搜索入口与分类切换放在下方悬浮操作层。分类按钮共用一块清玻璃，带文字的搜索和筛选弹层使用着色玻璃。提供无结果、清空、聚焦和回到触发器的状态。
```

