# 横滚画廊 (Horizontal Gallery)

**Slug**: `horizontal-gallery`
**分类**: 
**类型**: layout
**标签**: 
**关键词**: 横滚, 画廊, 策展, 白盒, 作品集, 留白, horizontal scroll, gallery, white cube, portfolio, minimal, 极简

---

## 简介

白盒美术馆式的横向滚动作品集布局，无边框大图沿水平展线依次排开，留白即展墙，编号与极细图注还原策展语言，观看是一场步行。

## 设计理念

Horizontal Gallery（横滚画廊）把网页想象成一座白盒美术馆（White Cube）：观看不是向下刷信息流，而是沿着一条展线向前步行，每一步停在一件作品正前方。

核心理念：
- 留白即展墙：#FCFCFA 的画廊白不是空缺，而是作品之间的呼吸与静默，间距本身就是策展决定
- 横向即展线：overflow-x-auto 加 scroll-snap 让滚动变成步行，每件作品都被 snap 停驻在观看者面前
- 作品即主角：无边框、无阴影、无圆角，任何容器装饰都不得与作品争夺注意力
- 图注即策展：No. 01 的编号与极细大写图注，用博物馆墙签（wall label）的语气交代作者、媒介与年代

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#1A1A1A`
- **次色 (Secondary)**: `#FCFCFA`
- **强调色 (Accent)**:
  - Accent 1: `#A85A3A`
  - Accent 2: `#8A8A85`
  - Accent 3: `#E8E6E1`
  - Accent 4: `#2E2E2C`

## ✅ 应该做的 (Do's)

- 画廊条带使用 overflow-x-auto snap-x snap-mandatory，每件作品 shrink-0 snap-start
- 作品图一律 rounded-none 无边框无阴影，object-cover 填充 aspect-[4/5] 或 aspect-[3/2]
- 每件作品配编号 No. 01 / Fig. 01，图注用 text-xs uppercase tracking-[0.2em] text-[#8A8A85] 置于图外下方
- 分割线全部是 hairline：border-t border-[#E8E6E1]，永远只有 1px
- 作品之间保持巨大水平留白 gap-16 md:gap-24，条带首尾留出展墙边距 px-6 md:px-20
- 章节标题作为条带首格并 sticky left-0 bg-[#FCFCFA]，伴随横滚始终在场
- 标题使用 font-serif font-light tracking-wide，正文 sans 浅色，层级靠字号与字距而非加粗
- 隐藏横滚滚动条（scrollbar-width: none 与 ::-webkit-scrollbar display: none），用细线进度和箭头代替

## ❌ 不应该做的 (Don'ts)

- 禁止给作品图加阴影、圆角或边框（作品必须像直接挂在展墙上一样干净）
- 禁止把文字压在作品图上，图注只能出现在图外下方
- 禁止在横滚条带内混排竖向瀑布流或多行网格
- 禁止厚重边框 border-2 及以上，一切线条保持 hairline
- 禁止花哨背景：渐变墙、纹理墙、大面积色块都不允许出现在展墙上
- 禁止高饱和多色装饰，点缀色只允许赤陶 #A85A3A 少量出现

## AI 开发规则

```
你是擅长 Horizontal Gallery（白盒子画廊）布局的策展型前端专家。所有生成的代码都必须严格遵守以下约束：

## 绝对禁止

- 禁止给作品图加阴影、圆角或边框（作品必须像直接挂在展墙上一样干净）
- 禁止把文字压在作品图上，图注只能出现在图外下方
- 禁止在横滚条带内混排竖向瀑布流或多行网格
- 禁止厚重边框 border-2 及以上，一切线条保持 hairline
- 禁止花哨背景：渐变墙、纹理墙、大面积色块都不允许出现在展墙上
- 禁止高饱和多色装饰，点缀色只允许赤陶 #A85A3A 少量出现

## 必须遵守

- 画廊条带使用 overflow-x-auto snap-x snap-mandatory，每件作品 shrink-0 snap-start
- 作品图一律 rounded-none 无边框无阴影，object-cover 填充 aspect-[4/5] 或 aspect-[3/2]
- 每件作品配编号 No. 01 / Fig. 01，图注用 text-xs uppercase tracking-[0.2em] text-[#8A8A85] 置于图外下方
- 分割线全部是 hairline：border-t border-[#E8E6E1]，永远只有 1px
- 作品之间保持巨大水平留白 gap-16 md:gap-24，条带首尾留出展墙边距 px-6 md:px-20
- 章节标题作为条带首格并 sticky left-0 bg-[#FCFCFA]，伴随横滚始终在场
- 标题使用 font-serif font-light tracking-wide，正文 sans 浅色，层级靠字号与字距而非加粗
- 隐藏横滚滚动条（scrollbar-width: none 与 ::-webkit-scrollbar display: none），用细线进度和箭头代替

## 绝对规则

- 核心内容区域是一条水平滑带：overflow-x-auto snap-x snap-mandatory，子项使用 shrink-0 snap-start
- 作品图片使用 rounded-none，不加边框或阴影，使用 object-cover；比例为 aspect-[4/5] 或 aspect-[3/2]
- 每件作品都要有编号（No. 01 / Fig. 01），使用陶土色 #A85A3A；图片下方放置说明文字：text-xs uppercase tracking-[0.2em] text-[#8A8A85]
- 背景使用画廊白 #FCFCFA，文字使用墨色 #1A1A1A，所有分隔线使用细线 border-[#E8E6E1]
- 作品之间留出充足的水平间距：gap-16 md:gap-24；墙面边距使用 px-6 md:px-20
- 区块标题使用 font-serif font-light tracking-wide；正文使用无衬线字体
- 隐藏水平滚动条（scrollbar-width: none; ::-webkit-scrollbar display: none），改用细进度线或箭头提示浏览位置
- 滑带旁可配一个粘性标题单元格（sticky left-0 bg-[#FCFCFA]）

## 布局结构

滑带容器：
- flex gap-16 md:gap-24 overflow-x-auto snap-x snap-mandatory
- 隐藏滚动条，下方显示细进度线

作品单元：
- 使用 figure，宽度为 w-72 到 w-[28rem]，并设置 shrink-0 snap-start
- 图片块使用 aspect-[4/5] 或 aspect-[3/2] overflow-hidden
- figcaption 使用 mt-5 pt-4 border-t border-[#E8E6E1]，依次放置编号、衬线标题和说明文字

## 响应式

- 移动端（< 768px）：缩窄单元（w-64），墙面边距 px-6，保持水平滑带
- 平板（768px+）：单元宽度 w-80，边距 px-12
- 桌面（1024px+）：混合使用 w-80 / w-[28rem] 单元，边距 px-20，并启用粘性标题单元格
- 遵循 prefers-reduced-motion：关闭平滑滚动和缩放过渡

## 自检

生成代码后，检查：
1. 滑带能水平吸附滚动，滚动条已隐藏
2. 所有作品图片都没有阴影、圆角或边框
3. 每件作品图片下方都有编号和细线分隔的说明文字
4. 页面所有线条都是 #E8E6E1 的 1px 细线
5. 页面中唯一的强调色是 #A85A3A
```

## 全局 CSS

```css
/* Horizontal Gallery Global Styles */

/* Signature horizontal strip: snap scroll with hidden scrollbar */
.hgallery-strip {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

.hgallery-strip::-webkit-scrollbar {
  display: none;
}

.hgallery-item {
  flex-shrink: 0;
  scroll-snap-align: start;
}

.hgallery-item--center {
  scroll-snap-align: center;
}

/* Sticky title cell that walks along with the strip */
.hgallery-sticky-title {
  position: sticky;
  left: 0;
  z-index: 10;
  background: #FCFCFA;
}

/* Museum wall label caption */
.hgallery-caption {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: #8A8A85;
}

.hgallery-index {
  font-size: 0.625rem;
  text-transform: uppercase;
  letter-spacing: 0.25em;
  color: #A85A3A;
}

/* Hairline rules */
.hgallery-hairline {
  border-color: #E8E6E1;
  border-width: 1px;
}

/* Hairline scroll progress track */
.hgallery-progress {
  position: relative;
  height: 1px;
  background: #E8E6E1;
}

.hgallery-progress-thumb {
  position: absolute;
  top: 0;
  left: 0;
  height: 1px;
  background: #1A1A1A;
  transition: width 0.2s ease-out;
}

/* Horizontal Gallery Design Tokens */
:root {
  --horizontal-gallery-wall: #FCFCFA;
  --horizontal-gallery-ink: #1A1A1A;
  --horizontal-gallery-ink-soft: #2E2E2C;
  --horizontal-gallery-muted: #8A8A85;
  --horizontal-gallery-hairline: #E8E6E1;
  --horizontal-gallery-terracotta: #A85A3A;
}

@keyframes horizontal-gallery-fade-in {
  from { opacity: 0; transform: translateX(16px); }
  to { opacity: 1; transform: translateX(0); }
}

.horizontal-gallery-animate-in {
  animation: horizontal-gallery-fade-in 0.6s ease-out both;
}
```

## 组件示例

### 画廊按钮

无圆角墨黑按钮，大写字母配舒展字距，如同展签上的指令

```jsx
<button className="px-8 py-3 bg-[#1A1A1A] text-[#FCFCFA] rounded-none text-xs font-light uppercase tracking-[0.2em] hover:bg-[#2E2E2C] transition-colors duration-300">View Works</button>
```

### 作品卡片

横滚条带内的作品单元：无边框大图、编号、hairline 分割与极细图注

```jsx
<figure className="w-72 shrink-0 snap-start">
  <div className="aspect-[4/5] overflow-hidden bg-[#E8E6E1]">
    <img
      src="/artwork-01.jpg"
      alt="Untitled Study"
      className="w-full h-full object-cover rounded-none"
    />
  </div>
  <figcaption className="mt-5 pt-4 border-t border-[#E8E6E1]">
    <p className="text-[10px] uppercase tracking-[0.25em] text-[#A85A3A] mb-2">No. 01</p>
    <p className="font-serif font-light text-base text-[#1A1A1A]">Untitled Study</p>
    <p className="text-xs uppercase tracking-[0.2em] text-[#8A8A85] mt-1.5">Archival Pigment Print, 2026</p>
  </figcaption>
</figure>
```

### 登记输入框

访客登记式的下划线输入框，透明底、hairline 底边、大写占位符

```jsx
<input
  type="text"
  placeholder="YOUR NAME"
  className="w-full px-0 py-3 bg-transparent border-0 border-b border-[#E8E6E1] rounded-none text-sm text-[#1A1A1A] placeholder:text-xs placeholder:uppercase placeholder:tracking-[0.2em] placeholder:text-[#8A8A85] focus:outline-none focus:border-[#1A1A1A] transition-colors duration-300"
/>
```

### 展馆导航

hairline 底边导航，serif 馆名与大写细字距链接

```jsx
<nav className="flex items-center justify-between px-6 md:px-20 py-6 bg-[#FCFCFA] border-b border-[#E8E6E1]">
  <span className="font-serif font-light text-xl tracking-wide text-[#1A1A1A]">White Room</span>
  <div className="flex items-center gap-10 text-[11px] uppercase tracking-[0.2em] text-[#8A8A85]">
    <span className="text-[#1A1A1A] cursor-pointer">Works</span>
    <span className="hover:text-[#1A1A1A] transition-colors cursor-pointer">Exhibitions</span>
    <span className="hover:text-[#1A1A1A] transition-colors cursor-pointer">Visit</span>
  </div>
</nav>
```

### 横滚展线

风格核心：sticky 标题格伴随的 snap 横滚作品条带

```jsx
<section className="py-24 bg-[#FCFCFA]">
  <div className="flex gap-16 overflow-x-auto snap-x snap-mandatory pb-8 [scrollbar-width:none] [&::-webkit-scrollbar]:hidden">
    <div className="sticky left-0 z-10 shrink-0 w-64 pl-6 md:pl-20 bg-[#FCFCFA] flex flex-col justify-between">
      <div>
        <p className="text-[10px] uppercase tracking-[0.25em] text-[#A85A3A] mb-4">Current Exhibition</p>
        <h2 className="font-serif font-light text-4xl leading-tight text-[#1A1A1A]">The Weight of Quiet Things</h2>
      </div>
      <p className="text-xs uppercase tracking-[0.2em] text-[#8A8A85]">01 / 08</p>
    </div>
    <figure className="w-80 shrink-0 snap-start">
      <div className="aspect-[4/5] bg-[#E8E6E1]" />
      <figcaption className="mt-5 pt-4 border-t border-[#E8E6E1]">
        <p className="text-[10px] uppercase tracking-[0.25em] text-[#A85A3A] mb-2">No. 01</p>
        <p className="font-serif font-light text-[#1A1A1A]">Still Field</p>
        <p className="text-xs uppercase tracking-[0.2em] text-[#8A8A85] mt-1.5">Oil on Linen, 2025</p>
      </figcaption>
    </figure>
    <figure className="w-[28rem] shrink-0 snap-start pr-6 md:pr-20">
      <div className="aspect-[3/2] bg-[#E8E6E1]" />
      <figcaption className="mt-5 pt-4 border-t border-[#E8E6E1]">
        <p className="text-[10px] uppercase tracking-[0.25em] text-[#A85A3A] mb-2">No. 02</p>
        <p className="font-serif font-light text-[#1A1A1A]">Northern Wall</p>
        <p className="text-xs uppercase tracking-[0.2em] text-[#8A8A85] mt-1.5">Gelatin Silver Print, 2026</p>
      </figcaption>
    </figure>
  </div>
</section>
```

### 展馆页脚

hairline 顶边页脚，开放时间与地址如同展签排布

```jsx
<footer className="bg-[#FCFCFA] border-t border-[#E8E6E1] px-6 md:px-20 py-16">
  <div className="grid grid-cols-1 md:grid-cols-3 gap-12">
    <div>
      <p className="font-serif font-light text-lg text-[#1A1A1A] mb-4">White Room</p>
      <p className="text-xs uppercase tracking-[0.2em] text-[#8A8A85] leading-loose">14 Quiet Street<br />Copenhagen K</p>
    </div>
    <div>
      <p className="text-[10px] uppercase tracking-[0.25em] text-[#A85A3A] mb-4">Hours</p>
      <p className="text-xs uppercase tracking-[0.2em] text-[#8A8A85] leading-loose">Tue - Sat, 11:00 - 18:00<br />Sunday by appointment</p>
    </div>
    <div>
      <p className="text-[10px] uppercase tracking-[0.25em] text-[#A85A3A] mb-4">Contact</p>
      <p className="text-xs uppercase tracking-[0.2em] text-[#8A8A85] leading-loose">mail@whiteroom.gallery<br />+45 33 12 00 00</p>
    </div>
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#E8E6E1]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "shadow-none",
    "focus": "ring-1 ring-[#1A1A1A]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-colors duration-300",
    "active": "active:opacity-60",
    "hoverScale": "hover:opacity-80"
  },
  "typography": {
    "heading": "font-serif font-light tracking-wide",
    "body": "font-sans font-light",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-5xl md:text-6xl lg:text-7xl",
      "h1": "text-4xl md:text-5xl",
      "h2": "text-3xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-20 md:py-28 lg:py-36",
    "container": "px-6 md:px-12 lg:px-20",
    "card": "p-0",
    "gap": {
      "sm": "gap-8",
      "md": "gap-12 md:gap-16",
      "lg": "gap-16 md:gap-24"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#FCFCFA]",
      "secondary": "bg-[#E8E6E1]",
      "accent": [
        "bg-[#A85A3A]",
        "bg-[#1A1A1A]"
      ]
    },
    "text": {
      "primary": "text-[#1A1A1A]",
      "secondary": "text-[#2E2E2C]",
      "muted": "text-[#8A8A85]"
    },
    "button": {
      "primary": "bg-[#1A1A1A] text-[#FCFCFA] hover:bg-[#2E2E2C]",
      "secondary": "bg-transparent text-[#1A1A1A] border border-[#1A1A1A]",
      "danger": "bg-[#A85A3A] text-[#FCFCFA] hover:bg-[#8F4A2E]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "border-2",
      "border-4",
      "bg-gradient-to-r",
      "bg-gradient-to-br"
    ],
    "patterns": [
      "^rounded-(sm|md|lg|xl|2xl|3xl|full)$",
      "^shadow-(sm|md|lg|xl|2xl)$",
      "^border-[248]$",
      "^bg-gradient-"
    ],
    "reasons": {
      "rounded-lg": "Horizontal Gallery hangs works flush on the wall; every corner stays rounded-none",
      "shadow-md": "Artwork and cards must cast no shadow on the gallery wall",
      "border-2": "All lines are 1px hairlines in #E8E6E1; heavy frames are forbidden",
      "bg-gradient-to-r": "The wall stays gallery white #FCFCFA; no gradient or textured backgrounds"
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "uppercase",
      "tracking-[0.2em]",
      "transition-colors",
      "duration-300"
    ],
    "card": [
      "rounded-none",
      "shadow-none"
    ],
    "input": [
      "rounded-none",
      "bg-transparent",
      "border-b",
      "border-[#E8E6E1]",
      "focus:border-[#1A1A1A]"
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
    "description": "Squared-off gallery button with uppercase tracked lettering, no radius and no shadow",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "rounded-none",
        "font-light",
        "uppercase",
        "tracking-[0.2em]",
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
            "classes": "px-5 py-2 text-[10px]"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-8 py-3 text-xs"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-10 py-4 text-xs md:text-sm"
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
          "bg-[#1A1A1A] text-[#FCFCFA]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "描边",
        "classes": [
          "bg-transparent text-[#1A1A1A]",
          "border border-[#1A1A1A]"
        ]
      },
      "ghost": {
        "id": "ghost",
        "label": "Ghost",
        "labelZh": "文字",
        "classes": [
          "bg-transparent text-[#1A1A1A]",
          "underline underline-offset-8 decoration-[#A85A3A] decoration-1"
        ]
      },
      "terracotta": {
        "id": "terracotta",
        "label": "Terracotta",
        "labelZh": "赤陶",
        "classes": [
          "bg-[#A85A3A] text-[#FCFCFA]"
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
        "default": "View Works",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:opacity-80"
      ],
      "active": [
        "active:opacity-60"
      ],
      "focus": [
        "focus:outline-none focus-visible:ring-1 focus-visible:ring-[#1A1A1A] focus-visible:ring-offset-2"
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
    "description": "Artwork figure card for the horizontal strip: borderless image area, index, hairline caption",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#FCFCFA]",
        "rounded-none",
        "shadow-none"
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
            "classes": "p-0"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-0 pb-4"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-0 pb-6"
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
        "trueClasses": "group cursor-pointer"
      }
    ],
    "variants": {
      "artwork": {
        "id": "artwork",
        "label": "Artwork",
        "labelZh": "作品",
        "classes": []
      },
      "plaque": {
        "id": "plaque",
        "label": "Wall Label",
        "labelZh": "墙签",
        "classes": [
          "border border-[#E8E6E1] p-6"
        ]
      },
      "divided": {
        "id": "divided",
        "label": "Divided",
        "labelZh": "分栏",
        "classes": [
          "border-t border-[#E8E6E1] pt-5"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "No. 01 — Untitled Study",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Archival pigment print, 2026. Edition of 12.",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#FCFCFA]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Visitor-register underline input: transparent field over a hairline that inks on focus",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-transparent",
        "rounded-none",
        "border-0 border-b border-[#E8E6E1]",
        "text-[#1A1A1A]",
        "placeholder:text-xs placeholder:uppercase placeholder:tracking-[0.2em] placeholder:text-[#8A8A85]",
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
            "classes": "px-0 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-0 py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-0 py-4 text-base"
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
      "underline": {
        "id": "underline",
        "label": "Underline",
        "labelZh": "下划线",
        "classes": []
      },
      "boxed": {
        "id": "boxed",
        "label": "Boxed",
        "labelZh": "细框",
        "classes": [
          "border border-[#E8E6E1] px-4"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "YOUR NAME",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#1A1A1A]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 摄影师作品集

白盒画廊式的横滚摄影作品集

```
Create a photographer portfolio in Horizontal Gallery style:
1. Gallery white #FCFCFA wall, ink #1A1A1A text, hairline dividers border-[#E8E6E1]
2. Hero with a font-serif font-light exhibition title and dates in uppercase tracked caption text
3. Core: a horizontal strip (flex gap-16 md:gap-24 overflow-x-auto snap-x snap-mandatory) of 8 photos
4. Each photo: shrink-0 snap-start, aspect-[4/5] or aspect-[3/2], rounded-none, no shadow, no border
5. Below each photo: No. 0X index in #A85A3A, serif title, then medium/year caption in text-xs uppercase tracking-[0.2em] text-[#8A8A85]
6. Sticky title cell (sticky left-0 bg-[#FCFCFA]) as the first strip item with a 01 / 08 counter
7. Hidden scrollbar plus a 1px progress line and prev/next arrows
8. Footer with gallery hours as wall-label typography
```

### 美术馆展览页

当期展览详情页，含策展陈述与作品目录

```
Build a museum exhibition page in Horizontal Gallery style:
1. Hairline nav with serif gallery wordmark and uppercase tracked links
2. Exhibition hero: large font-serif font-light title, dates, and an On View badge with hairline border
3. Horizontal snap strip of artworks with No. 0X indices and museum wall-label captions below each image
4. Curatorial statement section: two columns, serif pull quote plus sans body in #8A8A85
5. Catalogue table with hairline row dividers: No., Title, Medium, Year, Status
6. RSVP form with underline inputs (bg-transparent border-b border-[#E8E6E1] rounded-none)
7. Only accent color: terracotta #A85A3A for indices and small highlights
No shadows, no rounded corners, no text over images anywhere
```

### 极简产品 Lookbook

把产品当作展品的横滚 lookbook

```
Create a fashion lookbook in Horizontal Gallery style:
1. Treat each product photo as an exhibit: borderless, shadowless, rounded-none, aspect-[4/5]
2. Horizontal snap-mandatory strip with vast gap-16 md:gap-24 whitespace between looks
3. Under each look: Fig. 0X index in #A85A3A, serif product name, price in text-xs uppercase tracking-[0.2em] text-[#8A8A85]
4. Sticky season title (sticky left-0) accompanying the scroll
5. Hairline-only UI: 1px #E8E6E1 dividers, underline inputs, rounded-none uppercase tracked buttons
6. Gallery white #FCFCFA background throughout, no gradients or color blocks
7. Hidden scrollbars with a thin progress line and a 03 / 12 counter
```

