# 学术科普风 (Distill Style)

**Slug**: `distill-style`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 学术, 科普, 论文排版, 边注, 引用, 图表, 衬线正文, 研究者主页, Distill, serif, academic, 期刊

---

## 简介

以 Distill.pub 为原型的学术科普设计语言：窄列 serif 正文承载论证，边注承载旁白，图表突破版心承载证据。适合科普博客、研究者主页与学术型作品集。

## 设计理念

学术科普风是"论文排版的网页化"：把期刊三百年攒下的排版严谨，翻译成网页原生的呼吸感。

核心理念：
- 论证优先：一切视觉决策服务于论证的可读与可信，装饰是噪音
- 窄列即尊重：正文列宽锁定约 42rem（65-75 字符），这是眼睛完成一次换行扫视的舒适极限
- 三层信息带宽：正文承载主线论证，边注承载旁白与出处，突破版心的图表承载证据
- 引用即链接：编号上标引用是学术写作的超链接原型，在网页上两者合一
- 色彩即语义：墨灰负责陈述，学术蓝只指向可点击与被引用之物，图表橙只强调数据

设计原则：
- 层级靠排版建立：字号、字重、间距和 hairline 细线完成全部层级，不借助色块与阴影
- 图表是一等公民：figure 允许突破正文列宽居中展开，配编号图注（图 1：）说明来源与结论
- 元信息仪式感：作者、机构、日期、DOI 组成 byline 信息块，hairline 分隔，像论文首页一样可信
- 表格用 booktabs 语法：上下粗横线加表头细线，无竖线无斑马纹
- 克制的交互：hover 只做下划线与浅灰底，转场不超过 200ms，禁止一切炫技动效

## 配色方案

- **主色 (Primary)**: `#1F2933`
- **次色 (Secondary)**: `#FFFFFF`
- **强调色 (Accent)**:
  - Accent 1: `#2A7AE2`
  - Accent 2: `#E4572E`
  - Accent 3: `#6B7280`
  - Accent 4: `#F3F4F6`

## ✅ 应该做的 (Do's)

- 正文使用 font-serif 窄列 max-w-[42rem] mx-auto，行高 leading-[1.75]
- 边注 sidenote：大屏 xl:absolute 悬浮到右缘的小号灰字（text-xs text-[#6B7280]），小屏折叠为内联浅灰块 bg-[#F3F4F6]
- 编号引用使用上标 <sup>[1]</sup>，学术蓝 text-[#2A7AE2]，页脚给出对应参考文献
- figure 突破版心：max-w-4xl mx-auto 居中，figcaption 用 text-[13px] text-[#6B7280] 并以「图 N：」开头
- 分割一律用 hairline：border-t border-[#E5E7EB]，粗细不超过 1px
- 学术蓝 #2A7AE2 仅用于链接、引用与关键强调；数据强调只用图表橙 #E4572E
- 作者信息块 byline：作者/机构/日期/DOI 组成 hairline 分隔的元信息网格，标签用小号大写字距 tracking-[0.12em]
- 表格用 booktabs 风：border-t-2 border-b-2 border-[#1F2933] 上下横线 + 表头细线，无竖线
- 标题 font-serif font-semibold text-[#1F2933]，层级靠字号与留白而非颜色

## ❌ 不应该做的 (Don'ts)

- 禁止任何渐变 bg-gradient-*（论文没有渐变，证据不需要滤镜）
- 禁止重阴影：最多 shadow-sm，杜绝 shadow-lg/shadow-2xl 与彩色阴影
- 禁止大圆角：最多 rounded-md，正文与图表容器优先直角
- 禁止正文全宽铺满：正文列宽不得超过 42rem，全宽只属于突破版心的图表
- 禁止多彩装饰与大面积色块：色彩只服务于信息，不服务于气氛
- 禁止 sans-serif 正文：正文必须衬线，无衬线只用于 UI 控件标签与元信息
- 禁止表格竖线与斑马纹底色（booktabs 的两条横线已经足够）

## AI 开发规则

```
你是一位 Distill Style（学术科普解释）设计专家。此风格将期刊级论文排版转化为适用于网页的布局，并以 Distill.pub 为范本。

## 绝对禁止

- 禁止任何渐变 bg-gradient-*（论文没有渐变，证据不需要滤镜）
- 禁止重阴影：最多 shadow-sm，杜绝 shadow-lg/shadow-2xl 与彩色阴影
- 禁止大圆角：最多 rounded-md，正文与图表容器优先直角
- 禁止正文全宽铺满：正文列宽不得超过 42rem，全宽只属于突破版心的图表
- 禁止多彩装饰与大面积色块：色彩只服务于信息，不服务于气氛
- 禁止 sans-serif 正文：正文必须衬线，无衬线只用于 UI 控件标签与元信息
- 禁止表格竖线与斑马纹底色（booktabs 的两条横线已经足够）

## 必须遵守

- 正文使用 font-serif 窄列 max-w-[42rem] mx-auto，行高 leading-[1.75]
- 边注 sidenote：大屏 xl:absolute 悬浮到右缘的小号灰字（text-xs text-[#6B7280]），小屏折叠为内联浅灰块 bg-[#F3F4F6]
- 编号引用使用上标 <sup>[1]</sup>，学术蓝 text-[#2A7AE2]，页脚给出对应参考文献
- figure 突破版心：max-w-4xl mx-auto 居中，figcaption 用 text-[13px] text-[#6B7280] 并以「图 N：」开头
- 分割一律用 hairline：border-t border-[#E5E7EB]，粗细不超过 1px
- 学术蓝 #2A7AE2 仅用于链接、引用与关键强调；数据强调只用图表橙 #E4572E
- 作者信息块 byline：作者/机构/日期/DOI 组成 hairline 分隔的元信息网格，标签用小号大写字距 tracking-[0.12em]
- 表格用 booktabs 风：border-t-2 border-b-2 border-[#1F2933] 上下横线 + 表头细线，无竖线
- 标题 font-serif font-semibold text-[#1F2933]，层级靠字号与留白而非颜色

## 绝对规则
- 背景：纯白 #FFFFFF；次级表面仅使用 #F3F4F6
- 正文：使用 font-serif，颜色 #1F2933；栏宽固定为 max-w-[42rem] mx-auto，行距为 leading-[1.75]
- 学术蓝 #2A7AE2 仅用于链接、编号引用和重点强调
- 图表橙 #E4572E 仅用于图表内部的数据强调
- 边注：在 xl:absolute 下以小号灰色无衬线文字浮于右侧页边；低于 xl 时改为行内浅灰区块
- 引用：使用学术蓝上标 [1]，并在页面末尾的编号参考文献列表中对应列出
- 插图可超出正文栏宽：使用 max-w-4xl mx-auto；下方始终附带顶部细线的图注，并以 Fig. N: 开头
- 作者信息区：将作者、单位、日期和 DOI 排成由细线分隔的元信息网格，标签使用大写字母并增加字距
- 表格：仅使用 booktabs 样式——顶部和底部为 2px 线，表头下方为 1px 线；不使用竖线或斑马纹
- 圆角最多使用 rounded-md；阴影最多使用 shadow-sm

## 布局与间距
- 文章区块之间的节奏：py-12 md:py-16
- 正文栏：max-w-[42rem]；插图栏：max-w-4xl；页面外壳：max-w-5xl
- 每个元信息区域使用 border-[#E5E7EB] 细线分隔

## 响应式
- 手机端：边注折叠为带边框的行内浅灰侧栏；插图扩展至全宽，宽表格可横向滚动
- 桌面端（xl+）：边注浮至右侧页边，正文栏保持居中

## 自检
生成代码后，逐项核对：
1. 正文是否使用衬线字体、宽度不超过 42rem，且行距为 leading-[1.75]？
2. 蓝色是否只用于链接、引用和强调，橙色是否只用于数据？
3. 每幅插图是否有带编号的图注，每个引用编号是否都能在参考文献中找到？
4. 是否没有渐变，阴影是否不超过 shadow-sm，圆角是否不超过 rounded-md？
5. 表格是否只使用横向分隔线？
6. 所有可交互元素是否都有清晰可见的悬停和焦点状态？
```

## 全局 CSS

```css
.distill-style-article {
  max-width: 42rem;
  margin-left: auto;
  margin-right: auto;
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
  font-size: 1.0625rem;
  line-height: 1.75;
  color: #1F2933;
}
.distill-style-article p + p {
  margin-top: 1.25rem;
}
.distill-style-cite {
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 0.68em;
  font-weight: 600;
  vertical-align: super;
  line-height: 0;
  color: #2A7AE2;
  text-decoration: none;
  cursor: pointer;
}
.distill-style-cite:hover {
  text-decoration: underline;
}
.distill-style-sidenote {
  display: block;
  margin: 1rem 0;
  padding: 0.625rem 0.875rem;
  border-left: 2px solid rgba(42, 122, 226, 0.4);
  border-radius: 0.125rem;
  background: #F3F4F6;
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 0.8125rem;
  line-height: 1.6;
  color: #6B7280;
}
@media (min-width: 1280px) {
  .distill-style-sidenote {
    position: absolute;
    top: 0;
    right: -14rem;
    width: 12rem;
    margin: 0;
    padding: 0.5rem 0 0 0;
    border-left: none;
    border-top: 1px solid #E5E7EB;
    background: transparent;
    font-size: 0.75rem;
  }
}
.distill-style-figure {
  max-width: 56rem;
  margin: 2.5rem auto;
}
.distill-style-figcaption {
  margin-top: 0.75rem;
  padding-top: 0.5rem;
  border-top: 1px solid #E5E7EB;
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 0.8125rem;
  line-height: 1.6;
  color: #6B7280;
}
.distill-style-table {
  width: 100%;
  border-collapse: collapse;
  border-top: 2px solid #1F2933;
  border-bottom: 2px solid #1F2933;
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 0.875rem;
}
.distill-style-table thead th {
  border-bottom: 1px solid #1F2933;
  padding: 0.5rem 0.75rem;
  text-align: left;
  font-weight: 600;
  color: #1F2933;
}
.distill-style-table tbody td {
  padding: 0.5rem 0.75rem;
  color: #1F2933;
}
.distill-style-hairline {
  border: none;
  border-top: 1px solid #E5E7EB;
}
.distill-style-smallcaps {
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 0.6875rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: #6B7280;
}
```

## 组件示例

### 学术操作按钮

克制的主操作按钮，墨灰底、rounded-md、小字号，像期刊页上的下载入口

```jsx
<button className="px-5 py-2.5 bg-[#1F2933] text-white text-sm font-medium rounded-md hover:bg-[#111827] transition-colors duration-150">Download PDF</button>
```

### 摘要卡片

论文摘要卡：hairline 边框、编号引用上标与底部元信息行，自带边注式旁白

```jsx
<div className="relative bg-white border border-[#E5E7EB] rounded-md p-6">
  <p className="text-[11px] uppercase tracking-[0.14em] text-[#6B7280] mb-2">Abstract</p>
  <h3 className="font-serif text-lg font-semibold text-[#1F2933] mb-2">Why Momentum Really Works</h3>
  <p className="font-serif text-sm leading-[1.75] text-[#1F2933]">We derive a closed-form view of momentum<sup className="text-[#2A7AE2] font-sans text-[10px]">[1]</sup> and visualize its damping behavior across the eigenspace of the loss surface.</p>
  <p className="mt-3 pt-3 border-t border-[#E5E7EB] text-xs text-[#6B7280] font-sans">Gabriel Goh - Distill, 2017 - DOI 10.23915/distill.00006</p>
  <p className="mt-2 text-xs leading-relaxed text-[#6B7280] font-sans border-l-2 border-[#2A7AE2]/40 bg-[#F3F4F6] px-3 py-2 rounded-sm"><span className="text-[#2A7AE2] font-medium">SN.</span> 边注：小屏内联折叠，大屏悬浮右缘。</p>
</div>
```

### 文献检索框

hairline 边框输入框，聚焦时学术蓝细环，无粗边无重投影

```jsx
<input type="text" placeholder="Search the archive, e.g. attention" className="w-full px-4 py-2.5 bg-white border border-[#E5E7EB] rounded-md font-serif text-sm text-[#1F2933] placeholder:text-[#9CA3AF] focus:outline-none focus:border-[#2A7AE2] focus:ring-1 focus:ring-[#2A7AE2]/30 transition-colors duration-150" />
```

### 期刊刊头

masthead 式顶栏：衬线刊名 + hairline 下边线 + 小号导航

```jsx
<nav className="flex items-center justify-between px-6 py-4 bg-white border-b border-[#E5E7EB]">
  <span className="font-serif text-lg font-semibold tracking-tight text-[#1F2933]">The Distill Review</span>
  <div className="flex items-center gap-6 text-sm text-[#6B7280] font-sans">
    <span className="hover:text-[#2A7AE2] hover:underline underline-offset-4 transition-colors cursor-pointer">Articles</span>
    <span className="hover:text-[#2A7AE2] hover:underline underline-offset-4 transition-colors cursor-pointer">About</span>
    <span className="hover:text-[#2A7AE2] hover:underline underline-offset-4 transition-colors cursor-pointer">Submit</span>
  </div>
</nav>
```

### 文章头部

论文式 hero：衬线大标题 + byline 作者信息块（作者/机构/日期/DOI）

```jsx
<section className="bg-white px-6 py-16">
  <div className="max-w-[42rem] mx-auto">
    <p className="text-[11px] uppercase tracking-[0.16em] text-[#2A7AE2] font-sans mb-4">Research Explainer</p>
    <h1 className="font-serif text-4xl font-semibold leading-tight text-[#1F2933] mb-4">The Emotional Geometry of Interface Styles</h1>
    <p className="font-serif text-lg leading-[1.75] text-[#6B7280] mb-8">How valence and arousal locate every design language on a single circle.</p>
    <div className="grid grid-cols-2 gap-x-8 gap-y-3 border-t border-b border-[#E5E7EB] py-4 text-sm font-sans">
      <div><p className="text-[10px] uppercase tracking-[0.14em] text-[#6B7280] mb-0.5">Authors</p><p className="text-[#1F2933]">Lin Qiao, J. A. Russell</p></div>
      <div><p className="text-[10px] uppercase tracking-[0.14em] text-[#6B7280] mb-0.5">Published</p><p className="text-[#1F2933]">July 5, 2026</p></div>
    </div>
  </div>
</section>
```

### 参考文献页脚

编号参考文献列表 + hairline 上边线，像论文最后一页

```jsx
<footer className="bg-[#F3F4F6] border-t border-[#E5E7EB] px-6 py-10">
  <div className="max-w-[42rem] mx-auto">
    <p className="text-[11px] uppercase tracking-[0.14em] text-[#6B7280] font-sans mb-4">References</p>
    <ol className="space-y-2 font-serif text-sm text-[#1F2933]">
      <li className="flex gap-3"><span className="text-[#2A7AE2] font-sans text-xs pt-0.5">[1]</span><span>Russell, J. A. (1980). A circumplex model of affect. <em>JPSP, 39</em>(6), 1161-1178.</span></li>
      <li className="flex gap-3"><span className="text-[#2A7AE2] font-sans text-xs pt-0.5">[2]</span><span>Kano, N. et al. (1984). Attractive quality and must-be quality. <em>Quality, 14</em>(2).</span></li>
    </ol>
    <p className="mt-6 pt-4 border-t border-[#E5E7EB] text-xs text-[#6B7280] font-sans">The Distill Review - ISSN 2026-0705</p>
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#E5E7EB]",
    "radius": "rounded-md",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-sm",
    "lg": "shadow-sm",
    "none": "shadow-none",
    "hover": "hover:shadow-sm",
    "focus": "focus:shadow-none",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-colors duration-150",
    "active": "active:bg-[#E5E7EB]",
    "hoverOpacity": "hover:bg-[#F3F4F6]"
  },
  "typography": {
    "heading": "font-serif font-semibold text-[#1F2933] tracking-tight",
    "body": "font-serif text-[#1F2933] leading-[1.75]",
    "mono": "font-mono text-[#6B7280] text-sm",
    "sizes": {
      "hero": "text-3xl md:text-4xl lg:text-5xl",
      "h1": "text-3xl md:text-4xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-lg md:text-xl",
      "body": "text-base md:text-[1.0625rem]",
      "small": "text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-16",
    "container": "px-4 md:px-6",
    "card": "p-5 md:p-6",
    "gap": {
      "sm": "gap-2",
      "md": "gap-4",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-[#F3F4F6]",
      "accent": [
        "bg-[#2A7AE2]",
        "bg-[#E4572E]",
        "bg-[#F3F4F6]",
        "bg-[#1F2933]"
      ]
    },
    "text": {
      "primary": "text-[#1F2933]",
      "secondary": "text-[#6B7280]",
      "muted": "text-[#9CA3AF]"
    },
    "button": {
      "primary": "bg-[#1F2933] text-white",
      "secondary": "bg-white text-[#1F2933] border border-[#E5E7EB]"
    }
  },
  "forbidden": {
    "classes": [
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
      "bg-gradient-to-b"
    ],
    "patterns": [
      "^rounded-(?:lg|xl|2xl|3xl|full)$",
      "^shadow-(?:md|lg|xl|2xl|inner)$",
      "^bg-gradient"
    ],
    "reasons": {
      "rounded-xl": "Distill Style caps radii at rounded-md; paper layouts prefer square corners",
      "rounded-full": "Distill Style avoids pill shapes; hierarchy comes from typography, not geometry",
      "shadow-lg": "Distill Style separates regions with hairlines, not elevation",
      "bg-gradient-to-r": "Academic surfaces are flat white or #F3F4F6; gradients are forbidden"
    }
  },
  "required": {
    "button": [
      "rounded-md",
      "font-medium",
      "transition-colors",
      "duration-150"
    ],
    "card": [
      "bg-white",
      "border",
      "border-[#E5E7EB]",
      "rounded-md"
    ],
    "input": [
      "bg-white",
      "border",
      "border-[#E5E7EB]",
      "rounded-md",
      "focus:outline-none",
      "focus:border-[#2A7AE2]",
      "focus:ring-1",
      "focus:ring-[#2A7AE2]/30"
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
    "description": "Restrained academic action button with ink background, small radius, and quiet hover",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "rounded-md",
        "transition-colors duration-150"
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
            "classes": "px-3 py-1.5 text-xs"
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
            "classes": "px-6 py-3 text-base"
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
          "bg-[#1F2933] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-white text-[#1F2933]",
          "border border-[#E5E7EB]"
        ]
      },
      "link": {
        "id": "link",
        "label": "Link",
        "labelZh": "链接",
        "classes": [
          "bg-transparent text-[#2A7AE2]",
          "underline underline-offset-4 decoration-[#2A7AE2]/40"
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
        "hover:bg-[#111827]"
      ],
      "active": [
        "active:bg-[#0B1220]"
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
    "description": "Paper abstract card with hairline border, serif title, and a metadata footer rule",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "rounded-md",
        "border border-[#E5E7EB]",
        "transition-colors duration-150"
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
        "classes": [
          "shadow-none"
        ]
      },
      "abstract": {
        "id": "abstract",
        "label": "Abstract",
        "labelZh": "摘要",
        "classes": [
          "font-serif",
          "leading-[1.75]"
        ]
      },
      "annotated": {
        "id": "annotated",
        "label": "Annotated",
        "labelZh": "批注",
        "classes": [
          "border-l-2 border-l-[#2A7AE2]",
          "bg-[#F3F4F6]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Why Momentum Really Works",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "A closed-form view of momentum and its damping behavior across the eigenspace.",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#D1D5DB]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Hairline-bordered archive search input with a thin academic-blue focus ring",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white",
        "border border-[#E5E7EB]",
        "rounded-md",
        "font-serif",
        "text-[#1F2933]",
        "placeholder:text-[#9CA3AF]",
        "focus:outline-none",
        "transition-colors duration-150"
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
            "classes": "px-3 py-1.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2.5 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-3 text-base"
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
      "underline": {
        "id": "underline",
        "label": "Underline",
        "labelZh": "下划线",
        "classes": [
          "border-0 border-b border-[#E5E7EB] rounded-none px-0 bg-transparent"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Search the archive, e.g. attention",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#2A7AE2]",
        "focus:ring-1 focus:ring-[#2A7AE2]/30"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 学术科普文章页

含狩野模型图、边注与参考文献的完整科普文章页

```
Build an academic explainer article page in Distill Style: journal masthead, serif title with an author byline block (authors, affiliations, date, DOI), an abstract, a narrow 42rem serif body with numbered superscript citations and margin sidenotes, one SVG figure of the Kano model (Must-be concave curve, One-dimensional straight line, Attractive convex curve with labeled axes) breaking the measure at max-w-4xl with a 'Fig. 1:' caption, a booktabs results table, and a numbered references footer.
```

### 研究者个人主页

论文列表、研究方向与简历下载的学术主页

```
Create a researcher homepage in Distill Style: white background, serif name and one-line research statement, a hairline-divided meta row (affiliation, email, ORCID), a publications list where each entry shows serif title, gray sans venue metadata, and small [PDF] [BibTeX] [Code] links in academic blue, plus a selected-projects section with abstract cards and a references-style footer.
```

### 学术型作品集

把项目当论文陈列的作品集：摘要、图表与引用式致谢

```
Design an academic portfolio in Distill Style: each project is presented like a paper with a serif title, an abstract paragraph in a narrow column, one wide figure with a numbered caption, tag badges styled like arXiv subject classes, and a credits line formatted as a citation. Keep hairline separators, blue reserved for links, and a booktabs skills table.
```

