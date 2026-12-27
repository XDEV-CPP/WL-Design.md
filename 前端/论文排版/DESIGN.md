# 论文排版风 (LaTeX Paper)

**Slug**: `latex-paper`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 学术, 论文, LaTeX, 排版, 定理环境, 编号公式, booktabs, 参考文献, 研究主页, 课程讲义, academic, scholarly, serif

---

## 简介

把 LaTeX 学术论文的排版语言搬到网页：Computer Modern 字感、居中标题与 Abstract、层级编号小节、定理环境、编号公式、booktabs 表格与悬挂缩进参考文献。适合研究主页、课程讲义与学术型作品集。

## 设计理念

LaTeX Paper（论文排版风）把学术论文的排版系统当作一种视觉语言：一切都有编号，一切都可引用。秩序感本身就是学术可信度的外观。

核心理念：
- 编号即导航：小节 1 / 1.1 / 1.2、公式 (1) (2)、Theorem 1、Figure 1、Table 1、参考文献 [1]——每个元素都有唯一坐标，读者可以精确指认任何位置
- 仪式感即可信度：居中标题、作者行、日期、Abstract 窄块，这套百年不变的开场白让内容自动获得"经过同行评审"的气质
- 结构先于装饰：没有阴影、没有圆角、没有彩色按钮，唯一的强调手段是编号、斜体、粗细横线和 hyperref 蓝
- 黑白为主，蓝为引用：墨黑 #111111 承载正文，纸白 #FFFFFF 是版面，hyperref 蓝 #0B5394 只用于链接与交叉引用——蓝色出现的地方就是可以点的地方

设计原则：
- 全文衬线：模拟 Computer Modern 的字感，标题正文皆 serif，代码用等宽
- 定理环境承载重点：Theorem / Definition / Remark 用浅底或左线框出，斜体正文，替代一切"卡片"
- booktabs 三线表：上下粗横线 + 表头下细线，绝无竖线，绝无斑马纹
- 悬挂缩进参考文献：[1] 标号突出于左侧，第二行起对齐正文
- 页面即纸张：窄栏（65ch 左右）、充足行距、页码感页脚，读起来像一份可打印的 PDF

## 配色方案

- **主色 (Primary)**: `#111111`
- **次色 (Secondary)**: `#FFFFFF`
- **强调色 (Accent)**:
  - Accent 1: `#0B5394`
  - Accent 2: `#F5F5F0`
  - Accent 3: `#6B6B66`
  - Accent 4: `#D4D4D0`

## ✅ 应该做的 (Do's)

- 全文使用衬线字体 font-serif，标题加 tracking-tight 模拟 Computer Modern 字感
- 文档头部居中：标题 text-3xl md:text-4xl、作者行 text-sm、日期 italic，依次垂直排列
- Abstract 使用两侧缩进窄块 max-w-xl mx-auto px-8，顶部居中小标题 font-bold text-sm
- 小节标题使用层级编号：1 / 1.1 / 1.2，编号与标题之间留双空格感 gap-3
- 定理环境使用浅底 bg-[#F5F5F0] 或左线 border-l-2 border-[#111111]，标签粗体 + 正文斜体
- 公式独立成行居中，右侧放 (n) 编号：flex justify-between 或 relative + absolute right-0
- 表格使用 booktabs 三线表：border-t-2 border-b-2 border-[#111111] 粗线 + 表头下 border-b 细线
- 链接与交叉引用统一 hyperref 蓝 text-[#0B5394]，hover 加下划线
- 参考文献使用悬挂缩进：pl-8 -indent-8 或 grid grid-cols-[2rem_1fr]，[n] 标号在左
- 正文栏宽控制在 max-w-2xl 或 max-w-3xl，行距 leading-relaxed

## ❌ 不应该做的 (Don'ts)

- 禁止表格出现竖线或斑马纹底色——booktabs 只允许横线
- 禁止彩色大按钮和渐变——操作元素只能是墨黑实底、细边框或 hyperref 蓝链接
- 禁止正文使用无衬线字体——sans 破坏论文字感，代码请用等宽
- 禁止圆角——一律 rounded-none，纸上没有圆角
- 禁止阴影 shadow-*——纸张是平的，层次靠横线与留白
- 禁止装饰性图形、emoji、插画——图形只能以带编号图注的 Figure 形式出现

## AI 开发规则

```
你是一位 LaTeX Paper 风格设计专家。所有内容都要编号，并且都可以引用。

## 绝对禁止

- 禁止表格出现竖线或斑马纹底色——booktabs 只允许横线
- 禁止彩色大按钮和渐变——操作元素只能是墨黑实底、细边框或 hyperref 蓝链接
- 禁止正文使用无衬线字体——sans 破坏论文字感，代码请用等宽
- 禁止圆角——一律 rounded-none，纸上没有圆角
- 禁止阴影 shadow-*——纸张是平的，层次靠横线与留白
- 禁止装饰性图形、emoji、插画——图形只能以带编号图注的 Figure 形式出现

## 必须遵守

- 全文使用衬线字体 font-serif，标题加 tracking-tight 模拟 Computer Modern 字感
- 文档头部居中：标题 text-3xl md:text-4xl、作者行 text-sm、日期 italic，依次垂直排列
- Abstract 使用两侧缩进窄块 max-w-xl mx-auto px-8，顶部居中小标题 font-bold text-sm
- 小节标题使用层级编号：1 / 1.1 / 1.2，编号与标题之间留双空格感 gap-3
- 定理环境使用浅底 bg-[#F5F5F0] 或左线 border-l-2 border-[#111111]，标签粗体 + 正文斜体
- 公式独立成行居中，右侧放 (n) 编号：flex justify-between 或 relative + absolute right-0
- 表格使用 booktabs 三线表：border-t-2 border-b-2 border-[#111111] 粗线 + 表头下 border-b 细线
- 链接与交叉引用统一 hyperref 蓝 text-[#0B5394]，hover 加下划线
- 参考文献使用悬挂缩进：pl-8 -indent-8 或 grid grid-cols-[2rem_1fr]，[n] 标号在左
- 正文栏宽控制在 max-w-2xl 或 max-w-3xl，行距 leading-relaxed

## 核心配色
- 纸张：#FFFFFF（页面背景，也是唯一背景色）
- 墨色：#111111（全部文字、粗分隔线和主按钮）
- Hyperref 蓝：#0B5394（仅用于链接和交叉引用；蓝色表示可点击）
- 定理底色：#F5F5F0（定理、定义、备注环境）
- 规则线灰：#D4D4D0（细分隔线、输入框边框）；弱化文字：#6B6B66

## 字体排版
- 全文使用衬线字体：标题使用 font-serif 和 tracking-tight（Computer Modern 的观感）
- 文档标题区居中：标题、带上标单位编号的作者行、斜体日期依次排列
- 章节标题使用层级编号：1、1.1、1.2；编号加粗，并与标题排在同一行
- 正文栏宽使用 max-w-2xl 或 max-w-3xl，字号使用 text-[15px] 或 text-base，行距使用 leading-relaxed
- 代码使用 font-mono 并置于 bg-[#F5F5F0] 中；数学公式以斜体衬线字体模拟

## 结构环境
- 摘要：使用 max-w-xl mx-auto px-8 的窄幅居中区块，标题 Abstract 居中加粗
- 定理框：使用 bg-[#F5F5F0] 或 border-l-2 border-[#111111]；标签（如 Theorem 1.）加粗，正文使用斜体
- 独立公式：单独居中一行，使用斜体衬线字体，公式编号 (n) 靠右对齐
- 表格：仅使用 booktabs 样式——顶部和底部为 #111111 的 border-t-2 与 border-b-2，表头下方使用细 border-b；不使用竖线或斑马纹；标题置于表格上方（如 Table 1: ...）
- 插图：内容下方居中放置说明（如 Figure 1: ...），说明使用 text-sm
- 参考文献：使用悬挂缩进（pl-8 -indent-8）和 [n] 标签；正文中的引用写作 [1]，颜色为 #0B5394
- 脚注：使用 #0B5394 的上标编号链接至由分隔线隔开的页脚区块

## 交互
- 链接：使用 text-[#0B5394] hover:underline underline-offset-2，悬停时不改变颜色
- 按钮：使用 rounded-none；主按钮为纯 #111111，悬停时反转为白色；次按钮使用细边框
- 焦点：使用 focus:border-[#111111]，不使用环形边框或发光效果

## 响应式
- 手机端：单栏布局，文档标题区保持居中，表格使用横向滚动（overflow-x-auto）
- 桌面端：内容栏居中并使用 max-w-3xl；宽屏保持类似印刷页面的充足页边距
- 字号轻微调整：标题使用 text-3xl md:text-4xl；正文保持 15-16px

## 自检
1. 每个章节、公式、插图和表格是否都有编号？
2. 蓝色是否仅用于链接和交叉引用？
3. 所有转角是否为直角，所有表面是否平整无阴影？
4. 表格是否只使用横线？
5. 页面读起来是否像一份适合打印的 PDF？
```

## 全局 CSS

```css
/* LaTeX Paper global styles */
:root {
  --ltx-ink: #111111;
  --ltx-paper: #FFFFFF;
  --ltx-href: #0B5394;
  --ltx-thm-bg: #F5F5F0;
  --ltx-rule: #D4D4D0;
  --ltx-muted: #6B6B66;
}

body {
  font-family: "Computer Modern Serif", Georgia, Cambria, "Times New Roman", Times, serif;
  background: var(--ltx-paper);
  color: var(--ltx-ink);
  -webkit-font-smoothing: antialiased;
}

h1, h2, h3, h4 {
  font-family: inherit;
  letter-spacing: -0.01em;
}

::selection {
  background: var(--ltx-thm-bg);
  color: var(--ltx-ink);
}

/* Theorem environment: bold label, italic body, light fill */
.ltx-theorem {
  background: var(--ltx-thm-bg);
  border-left: 2px solid var(--ltx-ink);
  padding: 1.25rem 1.5rem;
}
.ltx-theorem .ltx-theorem-label {
  font-weight: 700;
  font-style: normal;
}
.ltx-theorem .ltx-theorem-body {
  font-style: italic;
}

/* Display equation: centered formula, (n) tag on the right */
.ltx-equation {
  display: flex;
  align-items: baseline;
  margin: 1.5rem 0;
}
.ltx-equation .ltx-equation-math {
  flex: 1;
  text-align: center;
  font-style: italic;
}
.ltx-equation .ltx-equation-tag {
  font-style: normal;
  color: var(--ltx-ink);
}

/* booktabs table: heavy top/bottom rules, thin midrule, no vertical rules */
.ltx-booktabs {
  width: 100%;
  border-collapse: collapse;
  border-top: 2px solid var(--ltx-ink);
  border-bottom: 2px solid var(--ltx-ink);
}
.ltx-booktabs thead th {
  border-bottom: 1px solid var(--ltx-ink);
  font-weight: 400;
  font-style: italic;
  padding: 0.5rem 0.75rem;
}
.ltx-booktabs td {
  padding: 0.45rem 0.75rem;
}

/* Hanging-indent reference list */
.ltx-refs {
  list-style: none;
  padding: 0;
}
.ltx-refs li {
  padding-left: 2rem;
  text-indent: -2rem;
  margin-bottom: 0.5rem;
}

/* Small-caps label, e.g. for keywords line */
.ltx-smallcaps {
  font-variant: small-caps;
  letter-spacing: 0.05em;
}

@keyframes latex-paper-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

.latex-paper-animate-in {
  animation: latex-paper-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

论文语境的操作元素：墨黑实底主按钮、细边框次按钮、hyperref 蓝引用式链接

```jsx
{/* Primary: solid ink, like a bold imperative */}
<button className="px-6 py-2.5 bg-[#111111] text-[#FFFFFF] font-serif text-sm tracking-tight rounded-none border border-[#111111] hover:bg-[#FFFFFF] hover:text-[#111111] transition-colors duration-200">
  Download PDF
</button>

{/* Secondary: thin ruled outline */}
<button className="px-6 py-2.5 bg-transparent text-[#111111] font-serif text-sm tracking-tight rounded-none border border-[#111111] hover:bg-[#F5F5F0] transition-colors duration-200">
  View Source
</button>

{/* Citation link: hyperref blue, like \cite{} */}
<button className="font-serif text-sm text-[#0B5394] hover:underline underline-offset-2">
  [BibTeX]
</button>
```

### 定理框

卡片以定理环境呈现：粗体标签 + 斜体正文，浅底无圆角无阴影

```jsx
<div className="bg-[#F5F5F0] border-l-2 border-[#111111] rounded-none px-6 py-5 max-w-2xl">
  <p className="font-serif text-[15px] leading-relaxed text-[#111111]">
    <span className="font-bold not-italic">Theorem 1.</span>{" "}
    <span className="italic">
      A layout in which every element carries a number can be referenced
      without ambiguity; order, once visible, reads as credibility.
    </span>
  </p>
  <p className="font-serif text-sm text-[#6B6B66] mt-3">
    See Section <span className="text-[#0B5394]">2.1</span> for the proof sketch.
  </p>
</div>
```

### 输入框

极简下线输入：白底细边框，聚焦时边框转墨黑，无圆角无光晕

```jsx
<div className="max-w-md">
  <label className="block font-serif text-sm text-[#111111] mb-1.5">
    Corresponding author<span className="text-[#0B5394]">*</span>
  </label>
  <input
    type="email"
    placeholder="name@university.edu"
    className="w-full px-3 py-2 bg-[#FFFFFF] font-serif text-sm text-[#111111] placeholder:text-[#6B6B66] placeholder:italic border border-[#D4D4D0] rounded-none focus:outline-none focus:border-[#111111] transition-colors duration-200"
  />
</div>
```

### 导航

页眉式导航：running head 小体例，细横线分隔，链接为 hyperref 蓝

```jsx
<header className="bg-[#FFFFFF] border-b border-[#D4D4D0]">
  <nav className="max-w-3xl mx-auto px-6 py-3 flex items-baseline justify-between font-serif text-sm">
    <span className="italic text-[#6B6B66]">J. Web Typogr. 12 (2026) 1&ndash;18</span>
    <div className="flex items-baseline gap-5">
      <a href="#" className="text-[#0B5394] hover:underline underline-offset-2">Abstract</a>
      <a href="#" className="text-[#0B5394] hover:underline underline-offset-2">Figures</a>
      <a href="#" className="text-[#0B5394] hover:underline underline-offset-2">References</a>
    </div>
  </nav>
</header>
```

### 文档头

论文开场式 Hero：居中标题、作者行、日期与 Abstract 窄块

```jsx
<section className="bg-[#FFFFFF] px-6 pt-16 pb-12 text-center">
  <h1 className="font-serif text-3xl md:text-4xl tracking-tight text-[#111111] max-w-2xl mx-auto leading-snug">
    Order as Interface: Typesetting the Web like a Paper
  </h1>
  <p className="font-serif text-sm text-[#111111] mt-5">
    A. Researcher<sup className="text-[#0B5394]">1</sup>
    <span className="mx-3" />
    B. Coauthor<sup className="text-[#0B5394]">2</sup>
  </p>
  <p className="font-serif text-sm italic text-[#6B6B66] mt-1">July 5, 2026</p>
  <div className="max-w-xl mx-auto mt-8 px-8 text-left">
    <p className="font-serif text-sm font-bold text-center mb-2">Abstract</p>
    <p className="font-serif text-sm leading-relaxed text-[#111111]">
      We port the typographic system of academic papers to the web: numbered
      sections, theorem environments, display equations, and booktabs tables.
    </p>
  </div>
</section>
```

### 页脚

页码感页脚：顶部细横线 + 居中页码 + 期刊行

```jsx
<footer className="bg-[#FFFFFF] border-t border-[#D4D4D0] px-6 py-6">
  <div className="max-w-3xl mx-auto font-serif text-sm text-center">
    <p className="text-[#111111]">1</p>
    <p className="text-[#6B6B66] italic mt-2">
      Preprint submitted to <span className="not-italic">The Web Typography Letters</span>
    </p>
    <p className="mt-1">
      <a href="#" className="text-[#0B5394] hover:underline underline-offset-2">arXiv:2607.00001</a>
    </p>
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#D4D4D0]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "shadow-none",
    "focus": "focus:border-[#111111]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-colors duration-200",
    "active": "active:bg-[#F5F5F0]"
  },
  "typography": {
    "heading": "font-serif tracking-tight",
    "body": "font-serif",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-3xl md:text-4xl",
      "h1": "text-2xl md:text-3xl",
      "h2": "text-xl md:text-2xl",
      "h3": "text-lg md:text-xl",
      "body": "text-[15px] md:text-base",
      "small": "text-sm"
    }
  },
  "spacing": {
    "section": "py-10 md:py-14",
    "container": "px-6 md:px-8",
    "card": "px-6 py-5",
    "gap": {
      "sm": "gap-2",
      "md": "gap-4",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#FFFFFF]",
      "secondary": "bg-[#F5F5F0]",
      "accent": [
        "bg-[#111111]",
        "bg-[#F5F5F0]"
      ]
    },
    "text": {
      "primary": "text-[#111111]",
      "secondary": "text-[#6B6B66]",
      "muted": "text-[#6B6B66]"
    },
    "button": {
      "primary": "bg-[#111111] text-[#FFFFFF] hover:bg-[#FFFFFF] hover:text-[#111111]",
      "secondary": "bg-transparent text-[#111111] border border-[#111111] hover:bg-[#F5F5F0]"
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
      "bg-gradient-to-r",
      "font-sans"
    ],
    "patterns": [
      "^rounded-(sm|md|lg|xl|2xl|3xl|full)",
      "^shadow-(sm|md|lg|xl|2xl)",
      "^bg-gradient-",
      "^divide-x"
    ],
    "reasons": {
      "rounded-lg": "Paper has no rounded corners; use rounded-none",
      "shadow-md": "Paper is flat; hierarchy comes from rules and whitespace, never shadows",
      "bg-gradient-to-r": "Only flat paper white, ink black, and theorem cream are allowed",
      "font-sans": "LaTeX Paper is serif throughout; monospace only for code"
    }
  },
  "required": {
    "button": [
      "font-serif",
      "rounded-none",
      "transition-colors",
      "duration-200"
    ],
    "card": [
      "rounded-none",
      "bg-[#F5F5F0]",
      "border-l-2",
      "border-[#111111]"
    ],
    "input": [
      "font-serif",
      "rounded-none",
      "focus:outline-none",
      "focus:border-[#111111]"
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
    "description": "Paper-context action: solid ink, thin ruled outline, or hyperref-blue citation link",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-serif",
        "tracking-tight",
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
            "classes": "px-4 py-1.5 text-sm"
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
          "bg-[#111111] text-[#FFFFFF]",
          "border border-[#111111]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-[#111111]",
          "border border-[#111111]"
        ]
      },
      "citation": {
        "id": "citation",
        "label": "Citation",
        "labelZh": "引用",
        "classes": [
          "bg-transparent text-[#0B5394]",
          "border border-transparent",
          "underline-offset-2"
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
        "default": "Download PDF",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#F5F5F0]"
      ],
      "active": [
        "active:bg-[#D4D4D0]/40"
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
    "description": "Theorem environment: bold label plus italic body on a light fill with a left rule",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#F5F5F0]",
        "border-l-2 border-[#111111]",
        "rounded-none",
        "font-serif"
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
            "classes": "px-4 py-3"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-5"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-6"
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
      "theorem": {
        "id": "theorem",
        "label": "Theorem",
        "labelZh": "定理",
        "classes": []
      },
      "definition": {
        "id": "definition",
        "label": "Definition",
        "labelZh": "定义",
        "classes": [
          "bg-[#FFFFFF]",
          "border border-[#111111] border-l-2"
        ]
      },
      "remark": {
        "id": "remark",
        "label": "Remark",
        "labelZh": "注记",
        "classes": [
          "bg-[#FFFFFF]",
          "border-l-2 border-[#D4D4D0]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Label",
        "labelZh": "标签",
        "required": false,
        "default": "Theorem 1.",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Body",
        "labelZh": "正文",
        "required": true,
        "default": "Order, once visible, reads as credibility.",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-l-[#0B5394]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Manuscript field: thin rule border that turns to ink on focus, no rings",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#FFFFFF]",
        "font-serif",
        "text-[#111111]",
        "placeholder:text-[#6B6B66] placeholder:italic",
        "rounded-none",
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
            "classes": "px-2.5 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-2 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-2.5 text-base"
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
        "classes": [
          "border border-[#D4D4D0]"
        ]
      },
      "underline": {
        "id": "underline",
        "label": "Underline",
        "labelZh": "下划线",
        "classes": [
          "border-0 border-b border-[#111111]",
          "px-0"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "name@university.edu",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#111111]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed bg-[#F5F5F0]"
      ]
    }
  }
}
```

## 示例提示词

### 研究者个人主页

论文列表、项目与 BibTeX 引用块的学术个人主页

```
Use LaTeX Paper style to build a researcher's personal homepage:
1. Document head: centered name as title (font-serif text-4xl tracking-tight), affiliation line with superscript numbers, italic contact line with hyperref-blue email link
2. Abstract-style bio: narrow centered block (max-w-xl mx-auto px-8) with bold centered "About" heading
3. Section "1  Publications": hanging-indent list with [1] [2] [3] labels, italic venue names, and [PDF] [DOI] [BibTeX] links in text-[#0B5394]
4. Expandable BibTeX citation block per paper: font-mono text-xs inside bg-[#F5F5F0] rounded-none, toggled by the [BibTeX] link
5. Section "2  Projects": theorem-style boxes (bg-[#F5F5F0] border-l-2 border-[#111111]) with bold project names and italic one-line summaries
6. Section "3  Teaching": booktabs table (border-t-2 border-b-2 border-[#111111], thin rule under header, no vertical rules) listing courses, terms, roles
7. Footer: thin top rule, centered page number, italic "Last compiled: <date>" line
8. Palette: #FFFFFF paper, #111111 ink, #0B5394 links only, rounded-none, no shadows, serif throughout
```

### 课程讲义页面

带定理环境、编号公式与习题的课程讲义

```
Use LaTeX Paper style to create a lecture notes page:
1. Running head: thin bottom rule, italic course code left ("CS 401: Design Science"), hyperref-blue anchor links right
2. Centered head: lecture title, lecturer line, italic date
3. Numbered sections 1 / 1.1 / 1.2 with bold section headings in font-serif tracking-tight
4. Definition and Theorem environments: bg-[#F5F5F0] boxes with bold labels ("Definition 1.", "Theorem 2.") and italic bodies
5. Display equations centered in italic serif with (1) (2) tags flushed right
6. A worked example in a border border-[#D4D4D0] box captioned "Example 1"
7. Exercises section: ordered list with bold "Exercise n." prefixes and difficulty stated in italic
8. Footnotes with superscript hyperref-blue numbers and a rule-separated footnote block
9. Strictly serif, rounded-none, no shadows, blue only for links and cross-references
```

### 学术型产品白皮书

以论文格式呈现产品技术白皮书的着陆页

```
Use LaTeX Paper style to build a product whitepaper landing page:
1. Paper head: centered product-as-paper title, team members as authors with superscripts, italic version date
2. Abstract block summarizing the product in 4-5 lines, narrow and indented
3. Section "1  Motivation" with body text max-w-2xl leading-relaxed and inline citations [1] [2] in #0B5394
4. Section "2  Method": theorem box stating the core guarantee, followed by a centered display equation with (1) tag
5. Section "3  Evaluation": booktabs comparison table (Table 1 caption above, heavy top/bottom rules, no vertical rules) versus competitors
6. Figure 1: simple inline SVG line chart with centered "Figure 1: ..." caption below
7. Call-to-action as paper artifacts: solid-ink "Download PDF" button and thin-outline "View Source" button, both rounded-none
8. References section with hanging indents and a footer with centered page number
```

