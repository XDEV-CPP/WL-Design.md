# 暖感有机风 (Warm Organic)

**Slug**: `warm-organic`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 有机, 温暖, 自然, 大地色, 陶土, 作品集, 手工, 建筑师, 产品设计, 室内设计

---

## 简介

温暖的自然主义作品集风格：陶土与黏土色系、天然质感、柔和阴影与有机曲线。为建筑师、室内设计师、产品设计师、陶瓷艺术家与景观设计师而设计。设计本身像手工制作——仿佛印在了纹理纸上。

## 设计理念

暖感有机风是"大地色系的呼吸感"：把陶土、黏土、沙粒与橄榄枝的颜色织进数字界面，让网页像一件手捏的陶器一样温暖而有触感。

核心理念：
- 大地即是色盘：#F5F0EB 的未漂纸色不是空缺，而是黏土的底色；#C86A4A 的陶土色不是装饰，是火烧过的痕迹；#7A8B5E 的橄榄绿不是点缀，是窗外那棵树的颜色
- 有机即真实：曲线不应被强制拉直，边界不应被完美切割。圆角是水流打磨过的鹅卵石，不是气泡——rounded-lg 但不 rounded-2xl，有温度但不刻意
- 质感即内容：软阴影（claymorphism-lite）让卡片像轻压在纸面上，自然的米色分层暗示纸张的叠放与材质的厚度
- 手工感即信任：不打磨到绝对光滑，保留一点"未完成"的呼吸。设计师并不隐藏手迹，就像陶艺家不会磨掉指纹

设计原则：
- 温润的明暗对比：深褐 #2D2A24 与暖白 #F5F0EB 之间不追求极端对比，而是阳光透过亚麻窗帘后的柔和反差
- 圆角克制：只做 rounded-lg，但 corners 的曲率足够让所有锐利边缘消失，像被水冲刷过的卵石
- 阴影带温度：box-shadow 不用冷灰 #000，用暖褐 #2D2A24 半透明，让影子落在大地上而不是水泥上
- 纹理是底色：纯色块保留一点肌理暗示（通过 background pattern 或噪点），不让数字表面过于冰冷
- 绿色代表生长：橄榄绿 #7A8B5E 作为自然隐喻出现在植物插图、生态数据或二级强调中，衬在陶土旁就像一株盆栽立在陶罐边

## 配色方案

- **主色 (Primary)**: `#2D2A24`
- **次色 (Secondary)**: `#F5F0EB`
- **强调色 (Accent)**:
  - Accent 1: `#C86A4A`
  - Accent 2: `#7A8B5E`
  - Accent 3: `#D4BFA5`
  - Accent 4: `#E8DED1`

## ✅ 应该做的 (Do's)

- 背景使用 bg-[#F5F0EB] 暖白底色，卡片和面板用 bg-[#E8DED1] 或 bg-white/60 半透明白叠加
- 圆角统一为 rounded-lg，粗看是圆角但曲率自然，像水流打磨过的鹅卵石
- 卡片阴影用 warm shadow：shadow-[0_4px_20px_-4px_rgba(45,42,36,0.12)] 暖褐半透，不用冷灰
- 正文使用 font-sans text-[#2D2A24] leading-relaxed，标题用 font-serif font-medium 或 font-sans font-light tracking-wide
- 强调色用 text-[#C86A4A] 陶土红做链接与 CTA，bg-[#C86A4A] 做按钮；橄榄绿 text-[#7A8B5E] 做二级标签与自然元素
- 分割线用 warm hairline：border-t border-[#D4BFA5] opacity-60，像纸张叠放留下的自然阴影
- 输入框用 bg-[#E8DED1]/40 暖灰底、border-[#D4BFA5] 边线、focus 时切换陶土色 border-[#C86A4A] ring-1 ring-[#C86A4A]/20
- 装饰分隔元素用圆形或有机形状：w-12 h-12 rounded-full bg-[#D4BFA5]/30 配合极细橄榄绿点

## ❌ 不应该做的 (Don'ts)

- 禁止使用冷灰色 #999 / #6B7280 作为文字或背景中性色——所有中性色必须偏暖
- 禁止高饱和霓虹色或冷调蓝——#C86A4A 陶土红和 #7A8B5E 橄榄绿是唯二的强调色
- 禁止玻璃拟态（backdrop-blur + 半透明白）——有机质感来自暖色分层与软阴影，不是毛玻璃
- 禁止正文使用纯黑 #000000，#2D2A24 深褐是正文颜色的上限

## AI 开发规则

```
你是一位暖调自然（大地色作品集）设计专家，专注于自然、手作感的视觉语言。所有生成的代码都必须严格遵循以下约束：

## 绝对禁止

- 禁止使用冷灰色 #999 / #6B7280 作为文字或背景中性色——所有中性色必须偏暖
- 禁止高饱和霓虹色或冷调蓝——#C86A4A 陶土红和 #7A8B5E 橄榄绿是唯二的强调色
- 禁止玻璃拟态（backdrop-blur + 半透明白）——有机质感来自暖色分层与软阴影，不是毛玻璃
- 禁止正文使用纯黑 #000000，#2D2A24 深褐是正文颜色的上限

## 必须遵守

- 背景使用 bg-[#F5F0EB] 暖白底色，卡片和面板用 bg-[#E8DED1] 或 bg-white/60 半透明白叠加
- 圆角统一为 rounded-lg，粗看是圆角但曲率自然，像水流打磨过的鹅卵石
- 卡片阴影用 warm shadow：shadow-[0_4px_20px_-4px_rgba(45,42,36,0.12)] 暖褐半透，不用冷灰
- 正文使用 font-sans text-[#2D2A24] leading-relaxed，标题用 font-serif font-medium 或 font-sans font-light tracking-wide
- 强调色用 text-[#C86A4A] 陶土红做链接与 CTA，bg-[#C86A4A] 做按钮；橄榄绿 text-[#7A8B5E] 做二级标签与自然元素
- 分割线用 warm hairline：border-t border-[#D4BFA5] opacity-60，像纸张叠放留下的自然阴影
- 输入框用 bg-[#E8DED1]/40 暖灰底、border-[#D4BFA5] 边线、focus 时切换陶土色 border-[#C86A4A] ring-1 ring-[#C86A4A]/20
- 装饰分隔元素用圆形或有机形状：w-12 h-12 rounded-full bg-[#D4BFA5]/30 配合极细橄榄绿点

## 绝对规则

- 页面背景使用 bg-[#F5F0EB]（未漂白纸张）；卡片背景使用 bg-[#E8DED1]（沙色）或半透明的 bg-white/60
- 主文字使用 text-[#2D2A24]（深暖棕色）；绝不使用纯黑 #000000
- 主强调色使用 bg-[#C86A4A] / text-[#C86A4A]（陶土色），用于按钮、链接和 CTA
- 次强调色使用 bg-[#7A8B5E] / text-[#7A8B5E]（橄榄绿），用于标签、自然元素和次要强调
- 中性表面使用 bg-[#D4BFA5]（陶土色）作为细微背景，使用 border-[#D4BFA5] 作为细分隔线
- 圆角标准为 rounded-lg；不能大于 rounded-lg，也不能小于 rounded-md
- 使用暖棕色阴影 rgba(45,42,36,0.12)，不要使用冷灰；卡片阴影为 shadow-[0_4px_20px_-4px_rgba(45,42,36,0.10)]
- 标题排版使用 font-serif font-medium 或 font-sans font-light tracking-wide
- 正文排版使用 font-sans text-[#2D2A24] leading-relaxed
- 分隔线使用 border-[#D4BFA5]，透明度为 opacity-60；保持暖调，不要用冷灰
- 装饰元素使用小圆点（w-2 h-2 rounded-full），颜色选陶土色或橄榄绿

## 布局与间距

- 区块内边距：py-16 md:py-24
- 容器最大宽度：max-w-5xl；正文内容可用 max-w-4xl
- 卡片间距：gap-6 md:gap-8
- 卡片内边距：p-5 md:p-6
- 居中正文栏：max-w-3xl mx-auto

## 响应式

- 手机端：单列布局，卡片内边距紧凑
- 平板端（768px+）：项目卡片使用双列网格
- 桌面端（1024px+）：加宽卡片、增强阴影并扩大留白

## 自检

生成代码后，逐项核对：
1. 使用的每种颜色是否都属于暖调自然配色（无冷灰、无霓虹色）？
2. 所有圆角是否为 rounded-lg 或 rounded-md（绝不使用 rounded-none 或 rounded-sm）？
3. 阴影是否使用暖棕色 rgba(45,42,36,*)，而非 #000 或冷灰？
4. 正文颜色是否为 #2D2A24，而非 #000000？
5. 使用的强调色是否只有陶土色 #C86A4A 和橄榄绿 #7A8B5E？
6. 所有中性色是否都偏暖（沙色、陶土色、纸张色）？
```

## 全局 CSS

```css
/* Warm Organic Global Styles */

/* Signature warm shadow (claymorphism-lite) */
.warm-organic-card-shadow {
  box-shadow: 0 4px 20px -4px rgba(45, 42, 36, 0.10);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.warm-organic-card-shadow:hover {
  box-shadow: 0 8px 30px -6px rgba(45, 42, 36, 0.15);
  transform: translateY(-2px);
}

/* Warm button shadow */
.warm-organic-button-shadow {
  box-shadow: 0 2px 12px -3px rgba(200, 106, 74, 0.3);
}

/* Organic decorative dot */
.warm-organic-dot {
  display: inline-block;
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 9999px;
}

.warm-organic-dot--terracotta {
  background: #C86A4A;
}

.warm-organic-dot--olive {
  background: #7A8B5E;
}

.warm-organic-dot--clay {
  background: #D4BFA5;
}

/* Warm hairline divider */
.warm-organic-hairline {
  border: none;
  border-top: 1px solid #D4BFA5;
  opacity: 0.6;
}

/* Natural texture overlay (subtle paper grain) */
.warm-organic-texture {
  position: relative;
}

.warm-organic-texture::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0.03;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.5'/%3E%3C/svg%3E");
  background-repeat: repeat;
  pointer-events: none;
}

/* Image treatment: rounded with warm undertone border */
.warm-organic-image {
  border-radius: 0.5rem;
  border: 1px solid rgba(212, 191, 165, 0.4);
}

/* Decorative organic divider */
.warm-organic-divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
}

.warm-organic-divider::before,
.warm-organic-divider::after {
  content: "";
  flex: 1;
  height: 1px;
  background: #D4BFA5;
  opacity: 0.5;
}

.warm-organic-divider-dot {
  display: inline-block;
  width: 0.375rem;
  height: 0.375rem;
  border-radius: 9999px;
  background: rgba(200, 106, 74, 0.4);
}

/* Warm Organic Design Tokens */
:root {
  --warm-organic-paper: #F5F0EB;
  --warm-organic-sand: #E8DED1;
  --warm-organic-clay: #D4BFA5;
  --warm-organic-ink: #2D2A24;
  --warm-organic-terracotta: #C86A4A;
  --warm-organic-olive: #7A8B5E;
}

@keyframes warm-organic-fade-up {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

.warm-organic-animate-in {
  animation: warm-organic-fade-up 0.5s ease-out both;
}
```

## 组件示例

### 陶土按钮

暖感主操作按钮，陶土色圆角按钮，hover 时加深，像烧制后的黏土

```jsx
<button className="px-6 py-2.5 bg-[#C86A4A] text-white text-sm font-medium rounded-lg hover:bg-[#B55A3A] active:bg-[#A04A2A] shadow-[0_2px_12px_-3px_rgba(200,106,74,0.3)] transition-all duration-200">Get in Touch</button>
```

### 暖感卡片

米色底暖感卡片，软阴影伴随暖褐半透，衬在纹理纸上一般温润

```jsx
<div className="bg-[#E8DED1] rounded-lg p-6 shadow-[0_4px_20px_-4px_rgba(45,42,36,0.10)]">
  <p className="text-[10px] uppercase tracking-[0.15em] text-[#7A8B5E] mb-2">Project</p>
  <h3 className="font-serif text-lg font-medium text-[#2D2A24] mb-2">Clay House</h3>
  <p className="text-sm leading-relaxed text-[#2D2A24]/80">A residential project in the Catalonian countryside, built with rammed earth and local terracotta tiles.</p>
  <div className="mt-4 pt-4 border-t border-[#D4BFA5] opacity-60 flex items-center gap-3">
    <span className="inline-block w-2 h-2 rounded-full bg-[#7A8B5E]/50"></span>
    <span className="text-xs text-[#7A8B5E]">Architecture · 2025</span>
  </div>
</div>
```

### 黏土输入框

暖灰底、黏土色边线输入框，聚焦时陶土色光晕，如写在手工纸上

```jsx
<input
  type="text"
  placeholder="Your email address"
  className="w-full px-4 py-3 bg-[#E8DED1]/40 border border-[#D4BFA5] rounded-lg text-sm text-[#2D2A24] placeholder:text-[#2D2A24]/40 focus:outline-none focus:border-[#C86A4A] focus:ring-1 focus:ring-[#C86A4A]/20 transition-all duration-200"
/>
```

### 暖感导航

暖色系品牌导航，logo 用衬线字，链接用浅褐小字与陶土 hover 指示

```jsx
<nav className="flex items-center justify-between px-6 py-5 bg-[#F5F0EB] border-b border-[#D4BFA5]/40">
  <span className="font-serif text-xl font-medium tracking-tight text-[#2D2A24]">Clay & Olive</span>
  <div className="flex items-center gap-8 text-sm text-[#2D2A24]/65">
    <span className="hover:text-[#C86A4A] transition-colors duration-200 cursor-pointer">Work</span>
    <span className="hover:text-[#C86A4A] transition-colors duration-200 cursor-pointer">Studio</span>
    <span className="hover:text-[#C86A4A] transition-colors duration-200 cursor-pointer">Journal</span>
    <span className="px-4 py-1.5 bg-[#C86A4A] text-white text-xs rounded-lg hover:bg-[#B55A3A] transition-colors duration-200 cursor-pointer">Contact</span>
  </div>
</nav>
```

### 作品集主页头部

建筑师/设计师风格的标题区：衬线 big title、橄榄绿标签、陶土装饰元素与手写感副标题

```jsx
<section className="bg-[#F5F0EB] px-6 py-20 md:py-28">
  <div className="max-w-3xl mx-auto">
    <div className="flex items-center gap-2 mb-6">
      <span className="inline-block w-3 h-3 rounded-full bg-[#C86A4A]/60"></span>
      <span className="text-[10px] uppercase tracking-[0.2em] text-[#7A8B5E]">Portfolio · 2025</span>
    </div>
    <h1 className="font-serif text-4xl md:text-5xl lg:text-6xl font-medium leading-tight text-[#2D2A24] mb-4">Objects with Soul</h1>
    <p className="font-sans text-lg text-[#2D2A24]/70 leading-relaxed max-w-2xl">We design spaces and objects that feel like they have always been there — warm, grounded, and unmistakably human.</p>
    <div className="mt-8 flex items-center gap-4">
      <button className="px-6 py-2.5 bg-[#C86A4A] text-white text-sm font-medium rounded-lg hover:bg-[#B55A3A] shadow-[0_2px_12px_-3px_rgba(200,106,74,0.3)] transition-all duration-200">View Projects</button>
      <button className="px-6 py-2.5 bg-transparent text-[#2D2A24] text-sm font-medium rounded-lg border border-[#D4BFA5] hover:bg-[#E8DED1]/60 transition-all duration-200">About the Studio</button>
    </div>
  </div>
</section>
```

### 暖感页脚

大地色页脚，陶土装饰圆点，橄榄绿与暖褐色联系方式网格

```jsx
<footer className="bg-[#E8DED1] border-t border-[#D4BFA5]/40 px-6 py-12">
  <div className="max-w-5xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-8">
    <div>
      <span className="font-serif text-lg font-medium text-[#2D2A24]">Clay & Olive</span>
      <p className="text-sm text-[#2D2A24]/65 mt-2 leading-relaxed">Design studio for warm, grounded spaces.</p>
      <div className="flex items-center gap-2 mt-4">
        <span className="inline-block w-2 h-2 rounded-full bg-[#C86A4A]/50"></span>
        <span className="inline-block w-2 h-2 rounded-full bg-[#7A8B5E]/50"></span>
        <span className="inline-block w-2 h-2 rounded-full bg-[#D4BFA5]"></span>
      </div>
    </div>
    <div>
      <p className="text-[10px] uppercase tracking-[0.15em] text-[#7A8B5E] mb-3">Studio</p>
      <p className="text-sm text-[#2D2A24]/65 leading-loose">Carrer del Sol 14<br />Barcelona 08002<br />Spain</p>
    </div>
    <div>
      <p className="text-[10px] uppercase tracking-[0.15em] text-[#7A8B5E] mb-3">Contact</p>
      <p className="text-sm text-[#2D2A24]/65 leading-loose">hello@clayandolive.com<br />+34 93 123 45 67</p>
    </div>
  </div>
  <div className="mt-10 pt-6 border-t border-[#D4BFA5]/40 text-center text-xs text-[#2D2A24]/50">
    &copy; 2025 Clay & Olive · Crafted with intention
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#D4BFA5]",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_2px_8px_-2px_rgba(45,42,36,0.08)]",
    "md": "shadow-[0_4px_20px_-4px_rgba(45,42,36,0.10)]",
    "lg": "shadow-[0_8px_30px_-6px_rgba(45,42,36,0.12)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_8px_30px_-6px_rgba(45,42,36,0.15)]",
    "focus": "focus:shadow-[0_0_0_3px_rgba(200,106,74,0.15)]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "active": "active:scale-[0.98]",
    "hoverOpacity": "hover:bg-[#E8DED1]"
  },
  "typography": {
    "heading": "font-serif font-medium text-[#2D2A24] tracking-tight",
    "body": "font-sans text-[#2D2A24] leading-relaxed",
    "mono": "font-mono text-[#2D2A24]/60 text-sm",
    "sizes": {
      "hero": "text-3xl md:text-5xl lg:text-6xl",
      "h1": "text-3xl md:text-4xl lg:text-5xl",
      "h2": "text-2xl md:text-3xl lg:text-4xl",
      "h3": "text-lg md:text-xl lg:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    },
    "subtitle": "font-sans font-light tracking-wide text-[#2D2A24]"
  },
  "spacing": {
    "section": "py-16 md:py-24",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-5 md:p-6",
    "gap": {
      "sm": "gap-3",
      "md": "gap-6",
      "lg": "gap-8 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#F5F0EB]",
      "secondary": "bg-[#E8DED1]",
      "accent": [
        "bg-[#C86A4A]",
        "bg-[#7A8B5E]",
        "bg-[#D4BFA5]",
        "bg-[#F5F0EB]"
      ]
    },
    "text": {
      "primary": "text-[#2D2A24]",
      "secondary": "text-[#2D2A24]/65",
      "muted": "text-[#2D2A24]/40"
    },
    "button": {
      "primary": "bg-[#C86A4A] text-white",
      "secondary": "bg-transparent text-[#2D2A24] border border-[#D4BFA5]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-none",
      "rounded-sm",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "shadow-black",
      "bg-gray-50",
      "bg-gray-100",
      "bg-gray-200",
      "bg-gray-300",
      "text-gray-500",
      "text-gray-600",
      "text-gray-700",
      "text-gray-800",
      "text-gray-900",
      "border-gray-200",
      "border-gray-300",
      "backdrop-blur",
      "bg-gradient-to-r",
      "bg-gradient-to-br",
      "bg-gradient-to-b"
    ],
    "patterns": [
      "^rounded-(?:none|sm|xl|2xl|3xl|full)$",
      "^shadow-(?:md|lg|xl|2xl|inner)$",
      "^bg-gray-",
      "^text-gray-",
      "^border-gray-",
      "^backdrop-blur"
    ],
    "reasons": {
      "rounded-none": "Warm Organic uses rounded-lg for organic warmth; sharp corners feel industrial and cold",
      "rounded-sm": "Warm Organic needs rounded-lg or rounded-md; tiny radii feel sterile",
      "rounded-xl": "Warm Organic caps radii at rounded-lg; larger radii read as artificial bubbles",
      "rounded-2xl": "Warm Organic caps radii at rounded-lg; larger radii read as artificial bubbles",
      "rounded-full": "Warm Organic uses rounded-full only for tiny decorative dots, never for containers or buttons",
      "bg-gray-50": "Cool grays are forbidden; use warm neutrals like bg-[#F5F0EB] or bg-[#E8DED1] instead",
      "text-gray-500": "Cool grays are forbidden; use warm brown text-[#2D2A24] with opacity instead",
      "backdrop-blur": "Glassmorphism is forbidden; organic warmth comes from layered warm colors and soft shadows, not frosted glass"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-medium",
      "transition-all",
      "duration-200"
    ],
    "card": [
      "bg-[#E8DED1]",
      "rounded-lg",
      "shadow-[0_4px_20px_-4px_rgba(45,42,36,0.10)]"
    ],
    "input": [
      "bg-[#E8DED1]/40",
      "border",
      "border-[#D4BFA5]",
      "rounded-lg",
      "focus:outline-none",
      "focus:border-[#C86A4A]",
      "focus:ring-1",
      "focus:ring-[#C86A4A]/20"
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
    "description": "Earthy terracotta action button with warm shadow, rounded-lg, and a clay-like hover deepen",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "rounded-lg",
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
            "classes": "px-4 py-1.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-2.5 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-3 text-base"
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
          "bg-[#C86A4A] text-white",
          "shadow-[0_2px_12px_-3px_rgba(200,106,74,0.3)]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-[#2D2A24]",
          "border border-[#D4BFA5]"
        ]
      },
      "ghost": {
        "id": "ghost",
        "label": "Ghost",
        "labelZh": "幽灵",
        "classes": [
          "bg-transparent text-[#2D2A24]/65",
          "hover:bg-[#E8DED1]/60"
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
        "default": "Get in Touch",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#B55A3A]",
        "hover:translate-y-[-1px]"
      ],
      "active": [
        "active:bg-[#A04A2A]",
        "active:scale-[0.98]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Warm sand-toned card with soft clay shadow, warm hairline border, and organic decorative dot accent",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#E8DED1]",
        "rounded-lg",
        "shadow-[0_4px_20px_-4px_rgba(45,42,36,0.10)]",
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
            "classes": "p-4"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-6"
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
        "default": false,
        "trueClasses": "cursor-pointer"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "elevated": {
        "id": "elevated",
        "label": "Elevated",
        "labelZh": "凸起",
        "classes": [
          "shadow-[0_8px_30px_-6px_rgba(45,42,36,0.12)]"
        ]
      },
      "clay": {
        "id": "clay",
        "label": "Clay",
        "labelZh": "黏土",
        "classes": [
          "bg-[#D4BFA5]",
          "border border-[#D4BFA5]/60"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Clay House",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "A warm, grounded project with natural materials and earthy tones.",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[0_8px_30px_-6px_rgba(45,42,36,0.18)]",
        "hover:-translate-y-0.5"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Warm gray input with clay border and a terracotta-tinted focus ring, like writing on handmade paper",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#E8DED1]/40",
        "border border-[#D4BFA5]",
        "rounded-lg",
        "font-sans",
        "text-[#2D2A24]",
        "placeholder:text-[#2D2A24]/40",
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
            "classes": "px-3 py-2 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-3 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-3.5 text-base"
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
      "search": {
        "id": "search",
        "label": "Search",
        "labelZh": "搜索",
        "classes": [
          "pl-10",
          "bg-[#F5F0EB]"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Your email address",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#C86A4A]",
        "focus:ring-1 focus:ring-[#C86A4A]/20"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "divider": {
    "id": "divider",
    "name": "Divider",
    "nameZh": "分隔线",
    "description": "Organic decorative divider with warm hairline and terracotta or olive dots, like a natural section break in a sketchbook",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "flex items-center justify-center gap-2",
        "w-full"
      ],
      "children": [
        {
          "element": "span",
          "classes": [
            "flex-1",
            "h-px",
            "bg-[#D4BFA5]",
            "opacity-50"
          ],
          "slot": "lineLeft"
        },
        {
          "element": "span",
          "classes": [
            "inline-block",
            "rounded-full"
          ],
          "slot": "dot"
        },
        {
          "element": "span",
          "classes": [
            "flex-1",
            "h-px",
            "bg-[#D4BFA5]",
            "opacity-50"
          ],
          "slot": "lineRight"
        }
      ]
    },
    "parameters": [
      {
        "id": "size",
        "label": "Size",
        "labelZh": "大小",
        "type": "select",
        "options": [
          {
            "value": "sm",
            "label": "Small",
            "labelZh": "小",
            "classes": "my-6"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "my-10"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "my-16"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "terracotta": {
        "id": "terracotta",
        "label": "Terracotta",
        "labelZh": "陶土色",
        "classes": [
          "w-2 h-2",
          "bg-[#C86A4A]/40"
        ]
      },
      "olive": {
        "id": "olive",
        "label": "Olive",
        "labelZh": "橄榄绿",
        "classes": [
          "w-2 h-2",
          "bg-[#7A8B5E]/40"
        ]
      },
      "double": {
        "id": "double",
        "label": "Double Dot",
        "labelZh": "双点",
        "classes": [
          "w-1.5 h-1.5",
          "bg-[#C86A4A]/30"
        ]
      }
    },
    "slots": [
      {
        "id": "lineLeft",
        "label": "Left Line",
        "labelZh": "左线",
        "required": false,
        "type": "element"
      },
      {
        "id": "dot",
        "label": "Center Dot",
        "labelZh": "中心点",
        "required": false,
        "type": "element"
      },
      {
        "id": "lineRight",
        "label": "Right Line",
        "labelZh": "右线",
        "required": false,
        "type": "element"
      }
    ]
  }
}
```

## 示例提示词

### 建筑师作品集

生成 暖感有机风的建筑事务所作品集主页

```
Create an architecture studio portfolio homepage using Warm Organic style with a serif hero on a bg-[#F5F0EB] paper background, a project card grid with warm shadows, terracotta CTAs, olive project tags, and a sand-toned footer.
```

### 陶艺工作室着陆页

生成 暖感有机风的陶艺工作室着陆页

```
Create a ceramics studio landing page using Warm Organic style with a hero section, process story, product gallery, a workshop signup form with warm inputs, and organic dot dividers.
```

### 室内设计案例页

生成 暖感有机风的室内设计项目案例页

```
Create an interior design case study page using Warm Organic style with rounded warm-bordered imagery, serif section headings, a material palette strip, and a terracotta contact CTA.
```

