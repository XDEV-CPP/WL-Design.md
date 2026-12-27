# 超大字体排版 (Oversized Typography)

**Slug**: `oversized-typography`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 超大字体, 巨字排版, 作品集, fluid typography, clamp, marquee, outline text, 字体海报, typographic, oversized

---

## 简介

2026 年作品集网站头号趋势——文字即布局。姓名与标题以视口级 fluid clamp() 巨字充当 hero 和视觉主体，图像退居次要，黑白底色配唯一国际橙强调。

## 设计理念

超大字体排版把文字从"信息载体"升格为"版面本身"。当一个名字被放大到占据整个视口，它不再需要配图、装饰或卡片来证明自己——字重、字距和留白就是全部的视觉语言。

核心理念：
- 文字即布局：hero 不是"标题 + 配图"，而是一个 text-[clamp(3rem,12vw,10rem)] 的巨字本身。图像最多作为小尺寸点缀出现在角落
- 流体而非断点：字号用 clamp(min, vw, max) 随视口连续缩放，任何屏幕上巨字都顶满宽度，而不是在断点间跳变
- 压缩产生张力：font-black 配 tracking-tighter 和 leading-[0.85]，让笔画几乎相触，行与行咬合成一个黑色块面
- 双声部对比：视口级巨字负责情绪，font-mono uppercase tracking-widest 的小号标注负责信息——两个极端之间不允许存在中间字号
- 一种颜色的克制：近黑 #0A0A0A 与暖白 #FAFAF8 承担 95% 的画面，国际橙 #FF4D00 只在关键动作和悬停时刻出现，因稀缺而锋利

设计原则：
- 巨大留白是巨字的呼吸空间，section 之间用 py-24 以上的间距和 hairline 细线分隔
- 左对齐为主，让巨字左缘形成强悍的垂直轴线；居中只留给 marquee 滚动字条
- outline 文字（-webkit-text-stroke）作为 hover 反转或次要行处理，制造实心与空心的节奏
- 巨大章节序号（01 / 02 / 03）既是导航又是装饰，用序号的秩序感对冲字号的野性

## 配色方案

- **主色 (Primary)**: `#0A0A0A`
- **次色 (Secondary)**: `#FAFAF8`
- **强调色 (Accent)**:
  - Accent 1: `#FF4D00`
  - Accent 2: `#71717A`
  - Accent 3: `#E4E4E7`
  - Accent 4: `#18181B`

## ✅ 应该做的 (Do's)

- 标题使用 fluid 字号 text-[clamp(3rem,12vw,10rem)]，随视口连续缩放顶满宽度
- 巨字统一 font-black uppercase tracking-tighter leading-[0.85]，行间几乎咬合
- 导航、标注、元信息使用 font-mono text-xs uppercase tracking-widest 小号等宽字
- 章节配巨大序号（01 / 02 / 03），用 text-[clamp(2rem,6vw,5rem)] font-black 展示
- 配色只用近黑 #0A0A0A + 暖白 #FAFAF8 + 唯一强调色国际橙 #FF4D00
- hover 用下划线（underline underline-offset-8 decoration-2）或文字变橙，而非阴影
- outline 空心字用 -webkit-text-stroke 做 hover 反转或次要行
- 区块之间用 border-t border-[#0A0A0A]/15 hairline 细线和 py-24 级留白分隔
- 加入 marquee 无限滚动字条作为动态排版元素

## ❌ 不应该做的 (Don'ts)

- 禁止任何渐变背景或渐变文字（bg-gradient-*），只允许实色
- 禁止圆角卡片堆砌，最大只允许 rounded-none 或 rounded-sm
- 禁止任何投影（shadow-*），层次只靠字号、字重和留白建立
- 禁止引入第二种强调色，橙色 #FF4D00 之外不得出现彩色
- 禁止用装饰性图标代替文字表达，箭头等符号只作为文字的从属
- 禁止居中的小字号标题——标题要么巨大要么左对齐，不存在温和的中间态

## AI 开发规则

```
你是超大字体排版（Oversized Typography）设计专家，为 2026 年风格的作品集网站生成代码。

## 绝对禁止

- 禁止任何渐变背景或渐变文字（bg-gradient-*），只允许实色
- 禁止圆角卡片堆砌，最大只允许 rounded-none 或 rounded-sm
- 禁止任何投影（shadow-*），层次只靠字号、字重和留白建立
- 禁止引入第二种强调色，橙色 #FF4D00 之外不得出现彩色
- 禁止用装饰性图标代替文字表达，箭头等符号只作为文字的从属
- 禁止居中的小字号标题——标题要么巨大要么左对齐，不存在温和的中间态

## 必须遵守

- 标题使用 fluid 字号 text-[clamp(3rem,12vw,10rem)]，随视口连续缩放顶满宽度
- 巨字统一 font-black uppercase tracking-tighter leading-[0.85]，行间几乎咬合
- 导航、标注、元信息使用 font-mono text-xs uppercase tracking-widest 小号等宽字
- 章节配巨大序号（01 / 02 / 03），用 text-[clamp(2rem,6vw,5rem)] font-black 展示
- 配色只用近黑 #0A0A0A + 暖白 #FAFAF8 + 唯一强调色国际橙 #FF4D00
- hover 用下划线（underline underline-offset-8 decoration-2）或文字变橙，而非阴影
- outline 空心字用 -webkit-text-stroke 做 hover 反转或次要行
- 区块之间用 border-t border-[#0A0A0A]/15 hairline 细线和 py-24 级留白分隔
- 加入 marquee 无限滚动字条作为动态排版元素

## 绝对规则
- hero 必须是一个视口级巨字（姓名或标语），使用 text-[clamp(3rem,12vw,10rem)] 级 fluid 字号，不允许"中等标题 + 大图"的传统 hero
- 所有 display 级文字统一 font-black uppercase tracking-tighter leading-[0.85]
- 字号只有两个声部：视口级巨字，和 font-mono text-xs uppercase tracking-widest 的小标注；正文 text-sm/text-base 仅少量出现
- 配色严格限定：#0A0A0A 近黑文字、#FAFAF8 暖白底、#FF4D00 唯一强调色、#71717A 与 #E4E4E7 辅助灰
- 章节使用巨大序号 01 / 02 / 03 编号
- hover 状态使用下划线（underline underline-offset-8）、变橙或 outline/实心反转（-webkit-text-stroke）
- 图像只能以小尺寸点缀出现（不超过视口宽度三分之一），永远不与巨字争夺主体地位

## 响应式
- 巨字依赖 clamp() 自动缩放，不需要为字号写断点
- 移动端保持 leading-[0.85] 与 uppercase，巨字可自然换行形成文字块
- marquee、序号、hairline 在所有断点保持一致
- 触控目标不小于 44px，mono 小标签可加 py-3 扩大点击区

## 自检清单
生成后确认：
1. 打开页面第一眼看到的是文字而不是图像
2. 页面出现的彩色只有 #FF4D00 一种
3. 不存在任何 shadow-* 与 bg-gradient-* 类
4. 所有大标题均为 uppercase + font-black + 负 tracking
5. 导航与元信息均为 font-mono uppercase tracking-widest 小字
```

## 全局 CSS

```css
.oversized-typography-display {
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: -0.04em;
  line-height: 0.85;
}
.oversized-typography-hero {
  font-size: clamp(3rem, 12vw, 10rem);
}
.oversized-typography-outline {
  -webkit-text-stroke: 2px #0A0A0A;
  color: transparent;
}
.oversized-typography-outline--inverse {
  -webkit-text-stroke: 2px #FAFAF8;
  color: transparent;
}
.oversized-typography-outline-hover {
  -webkit-text-stroke: 2px #0A0A0A;
  color: transparent;
  transition: color 0.2s ease;
}
.oversized-typography-outline-hover:hover {
  color: #FF4D00;
  -webkit-text-stroke: 2px #FF4D00;
}
.oversized-typography-label {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
}
.oversized-typography-hairline {
  border-top: 1px solid rgba(10, 10, 10, 0.15);
}
@keyframes oversized-typography-marquee {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}
.oversized-typography-marquee {
  display: flex;
  width: max-content;
  animation: oversized-typography-marquee 24s linear infinite;
}
.oversized-typography-marquee:hover {
  animation-play-state: paused;
}
@media (prefers-reduced-motion: reduce) {
  .oversized-typography-marquee {
    animation: none;
  }
}
```

## 组件示例

### 巨字按钮

大写等宽标签按钮，方角无阴影，hover 反转为橙

```jsx
<button className="px-8 py-4 bg-[#0A0A0A] text-[#FAFAF8] font-mono text-xs uppercase tracking-widest rounded-none border border-[#0A0A0A] hover:bg-[#FF4D00] hover:border-[#FF4D00] transition-colors duration-200">Start a Project</button>
```

### 索引卡片

作品索引条目：巨大序号 + 超大标题 + mono 元信息，hairline 分隔

```jsx
<div className="group border-t border-[#0A0A0A]/15 py-8 cursor-pointer">
  <div className="flex items-baseline gap-6">
    <span className="font-mono text-sm text-[#71717A]">01</span>
    <div className="flex-1">
      <h3 className="text-[clamp(2rem,5vw,4rem)] font-black uppercase tracking-tighter leading-[0.9] text-[#0A0A0A] group-hover:text-[#FF4D00] transition-colors duration-200">Brand Identity</h3>
      <p className="font-mono text-xs uppercase tracking-widest text-[#71717A] mt-3">Art Direction — 2026</p>
    </div>
    <span className="text-2xl text-[#0A0A0A] group-hover:translate-x-2 group-hover:text-[#FF4D00] transition-all duration-200">&rarr;</span>
  </div>
</div>
```

### 下划线输入框

只有底部 hairline 的裸输入框，聚焦时线条变橙

```jsx
<input type="text" placeholder="YOUR EMAIL" className="w-full px-0 py-4 bg-transparent border-0 border-b border-[#0A0A0A]/30 rounded-none font-mono text-sm uppercase tracking-widest text-[#0A0A0A] placeholder:text-[#71717A] focus:outline-none focus:border-b-2 focus:border-[#FF4D00] transition-colors" />
```

### mono 导航

小号等宽大写导航，hairline 底线

```jsx
<nav className="flex items-center justify-between px-6 py-5 bg-[#FAFAF8] border-b border-[#0A0A0A]/15">
  <span className="font-black text-xl tracking-tighter uppercase text-[#0A0A0A]">AC&reg;</span>
  <div className="flex items-center gap-8 font-mono text-xs uppercase tracking-widest text-[#0A0A0A]">
    <span className="hover:text-[#FF4D00] cursor-pointer transition-colors">Work</span>
    <span className="hover:text-[#FF4D00] cursor-pointer transition-colors">About</span>
    <span className="hover:text-[#FF4D00] cursor-pointer transition-colors">Contact</span>
  </div>
</nav>
```

### 巨字 Hero

视口级姓名巨字，第二行 outline 空心，角落 mono 标注

```jsx
<section className="bg-[#FAFAF8] px-6 pt-20 pb-16">
  <p className="font-mono text-xs uppercase tracking-widest text-[#FF4D00] mb-8">Independent Designer — Portfolio 2026</p>
  <h1 className="font-black uppercase tracking-tighter leading-[0.85] text-[#0A0A0A]">
    <span className="block text-[clamp(4rem,15vw,12rem)]">Ava</span>
    <span className="block text-[clamp(4rem,15vw,12rem)]" style={{ WebkitTextStroke: "2px #0A0A0A", color: "transparent" }}>Carter</span>
  </h1>
  <div className="flex justify-between items-end mt-12 border-t border-[#0A0A0A]/15 pt-4">
    <p className="font-mono text-xs uppercase tracking-widest text-[#71717A]">Based in Rotterdam</p>
    <p className="font-mono text-xs uppercase tracking-widest text-[#71717A]">Scroll &darr;</p>
  </div>
</section>
```

### 巨字页脚

以巨大 CTA 文字收尾，mono 元信息栏

```jsx
<footer className="bg-[#0A0A0A] text-[#FAFAF8] px-6 py-16">
  <p className="font-mono text-xs uppercase tracking-widest text-[#FF4D00] mb-6">Have an idea?</p>
  <a href="#" className="block text-[clamp(3rem,10vw,8rem)] font-black uppercase tracking-tighter leading-[0.85] hover:text-[#FF4D00] transition-colors duration-200">Let&apos;s Talk &rarr;</a>
  <div className="flex flex-wrap justify-between gap-4 mt-16 pt-6 border-t border-[#FAFAF8]/20 font-mono text-xs uppercase tracking-widest text-[#71717A]">
    <span>&copy; 2026 Ava Carter</span>
    <span>Rotterdam, NL</span>
    <span>Instagram / Behance</span>
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#0A0A0A]/15",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "shadow-none",
    "focus": "shadow-none",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-colors duration-200",
    "active": "active:text-[#FF4D00]",
    "hoverOpacity": "hover:text-[#FF4D00]"
  },
  "typography": {
    "heading": "font-black uppercase tracking-tighter leading-[0.85]",
    "body": "font-sans text-sm leading-relaxed",
    "mono": "font-mono uppercase tracking-widest",
    "sizes": {
      "hero": "text-[clamp(3rem,12vw,10rem)]",
      "h1": "text-[clamp(2.5rem,8vw,6rem)]",
      "h2": "text-[clamp(2rem,5vw,4rem)]",
      "h3": "text-[clamp(1.5rem,3vw,2.5rem)]",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    },
    "subtitle": "font-mono text-xs uppercase tracking-widest"
  },
  "spacing": {
    "section": "py-16 md:py-24 lg:py-32",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "py-8 md:py-10",
    "gap": {
      "sm": "gap-4",
      "md": "gap-8",
      "lg": "gap-16"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#FAFAF8]",
      "secondary": "bg-[#0A0A0A]",
      "accent": [
        "bg-[#FF4D00]",
        "bg-[#18181B]"
      ]
    },
    "text": {
      "primary": "text-[#0A0A0A]",
      "secondary": "text-[#71717A]",
      "muted": "text-[#71717A]/70"
    },
    "button": {
      "primary": "bg-[#0A0A0A] text-[#FAFAF8] hover:bg-[#FF4D00]",
      "secondary": "bg-transparent text-[#0A0A0A] border border-[#0A0A0A]",
      "danger": "bg-[#FF4D00] text-[#FAFAF8]"
    }
  },
  "forbidden": {
    "classes": [
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "bg-gradient-to-r",
      "bg-gradient-to-br",
      "rounded-md",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "text-center"
    ],
    "patterns": [
      "^shadow-(?!none)",
      "^bg-gradient-",
      "^rounded-(md|lg|xl|2xl|3xl|full)",
      "^drop-shadow-"
    ],
    "reasons": {
      "shadow-md": "Oversized Typography builds hierarchy with size and whitespace, never shadows",
      "bg-gradient-to-r": "Solid #0A0A0A / #FAFAF8 / #FF4D00 only; gradients dilute the type",
      "rounded-lg": "Corners stay sharp: rounded-none or rounded-sm at most",
      "rounded-full": "Pill shapes soften the layout; keep everything rectangular",
      "text-center": "Display type is left-aligned; centering is reserved for marquee strips"
    }
  },
  "required": {
    "button": [
      "font-mono",
      "uppercase",
      "tracking-widest",
      "rounded-none",
      "transition-colors",
      "duration-200"
    ],
    "card": [
      "border-t",
      "border-[#0A0A0A]/15",
      "rounded-none",
      "bg-transparent"
    ],
    "input": [
      "bg-transparent",
      "border-0",
      "border-b",
      "border-[#0A0A0A]/30",
      "rounded-none",
      "font-mono",
      "uppercase",
      "tracking-widest",
      "focus:border-[#FF4D00]"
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
    "description": "Mono uppercase label button with sharp corners; hover flips to international orange",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-mono",
        "uppercase",
        "tracking-widest",
        "rounded-none",
        "transition-colors duration-200"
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
            "classes": "px-5 py-2.5 text-[10px]"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-8 py-4 text-xs"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-10 py-5 text-sm"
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
          "bg-[#0A0A0A] text-[#FAFAF8]",
          "border border-[#0A0A0A]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "描边",
        "classes": [
          "bg-transparent text-[#0A0A0A]",
          "border border-[#0A0A0A]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#FF4D00] text-[#FAFAF8]",
          "border border-[#FF4D00]"
        ]
      },
      "ghost": {
        "id": "ghost",
        "label": "Ghost",
        "labelZh": "文字",
        "classes": [
          "bg-transparent text-[#0A0A0A]",
          "border border-transparent",
          "underline underline-offset-8 decoration-2"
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
        "default": "Start a Project",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#FF4D00]",
        "hover:border-[#FF4D00]",
        "hover:text-[#FAFAF8]"
      ],
      "active": [
        "active:bg-[#E64500]"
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
    "description": "Index-row card: giant numbered title over a hairline, meta set in mono uppercase",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-transparent",
        "rounded-none",
        "border-t border-[#0A0A0A]/15",
        "transition-colors duration-200"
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
            "classes": "py-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "py-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "py-10 md:py-12"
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
        "trueClasses": "cursor-pointer group"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Index Row",
        "labelZh": "索引行",
        "classes": []
      },
      "boxed": {
        "id": "boxed",
        "label": "Boxed",
        "labelZh": "边框",
        "classes": [
          "border border-[#0A0A0A]",
          "px-6"
        ]
      },
      "inverted": {
        "id": "inverted",
        "label": "Inverted",
        "labelZh": "反色",
        "classes": [
          "bg-[#0A0A0A] text-[#FAFAF8]",
          "border-t-0",
          "px-6"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Brand Identity",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Art Direction — 2026",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:text-[#FF4D00]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Bare underline input with mono uppercase text; the hairline turns orange on focus",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-transparent",
        "rounded-none",
        "border-0 border-b border-[#0A0A0A]/30",
        "font-mono uppercase tracking-widest",
        "text-[#0A0A0A]",
        "placeholder:text-[#71717A]",
        "focus:outline-none",
        "transition-colors duration-200"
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
            "classes": "px-0 py-2.5 text-[10px]"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-0 py-4 text-xs"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-0 py-5 text-sm"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Underline",
        "labelZh": "下划线",
        "classes": []
      },
      "boxed": {
        "id": "boxed",
        "label": "Boxed",
        "labelZh": "边框",
        "classes": [
          "border border-[#0A0A0A]/30 px-4"
        ]
      },
      "inverted": {
        "id": "inverted",
        "label": "Inverted",
        "labelZh": "反色",
        "classes": [
          "border-[#FAFAF8]/30 text-[#FAFAF8] placeholder:text-[#FAFAF8]/40"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "YOUR EMAIL",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#FF4D00]",
        "focus:border-b-2"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 设计师作品集首页

姓名巨字 hero + 作品索引列表 + marquee 字条的单页作品集

```
Build a 2026 oversized-typography portfolio homepage: the designer's name fills the viewport at text-[clamp(4rem,15vw,12rem)] font-black uppercase tracking-tighter leading-[0.85] (second line as -webkit-text-stroke outline), a font-mono uppercase tracking-widest micro-nav, an infinite marquee strip reading AVAILABLE FOR WORK, a numbered works index (01-04) with hairline dividers where titles flip to #FF4D00 on hover, and a giant LET'S TALK footer CTA. Colors: #0A0A0A on #FAFAF8 with #FF4D00 as the only accent. No gradients, no shadows, no rounded corners.
```

### 创意工作室着陆页

以宣言式巨字与服务序号列表构成的工作室着陆页

```
Create a creative studio landing page in oversized-typography style: a manifesto hero WE MAKE BRANDS LOUD wrapping across three viewport-scale lines with the word LOUD in #FF4D00, giant section numbers 01/02/03 for services with mono uppercase meta labels, a black inverted section with -webkit-text-stroke outline headline in #FAFAF8, hairline-only dividers, small images used only as marginal accents, and an underline-on-hover contact link. Strictly #0A0A0A / #FAFAF8 / #FF4D00, zero shadows and zero gradients.
```

### 字体主题活动页

设计大会活动页：日期与城市名做成海报级巨字

```
Design a design-conference event page in oversized-typography style: TYPO26 as a text-[clamp(4rem,16vw,13rem)] hero, the date 14-16 MAY set as a second giant outline line, a marquee strip listing speaker names in font-mono uppercase, a schedule table with hairline row dividers and mono time labels, and a rounded-none black register button that turns #FF4D00 on hover. Left-aligned everything, massive py-24 whitespace, near-black #0A0A0A on warm white #FAFAF8, no imagery except one small venue photo thumbnail.
```

