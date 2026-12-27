# 网页粗野主义 (Brutalist Web)

**Slug**: `brutalist-web`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: brutalist, raw html, 90s web, unstyled, lo-fi, system fonts, plain, minimal, content-first

---

## 简介

回归90年代早期互联网的原始HTML美学，系统字体、蓝色下划线链接、纯白背景、无装饰，内容优先于形式。

## 设计理念

Brutalist Web embraces the raw aesthetics of the early 1990s internet. Content is king; decoration is irrelevant.

Core principles:
- Content over decoration - every element serves an informational purpose
- System fonts and monospace stacks - no custom web fonts needed
- Unstyled HTML feel - as if CSS barely exists
- Intentional lo-fi appearance - the roughness is the design
- Blue underlined links, purple visited links - classic browser defaults
- Times New Roman or Georgia for headings, system sans-serif or monospace for body
- Pure white backgrounds with black text - maximum readability
- Thin 1px borders only - no thick borders, no decorative frames
- Minimal or zero padding - content touches edges
- No visual hierarchy tricks - the document structure IS the hierarchy

## 配色方案

- **主色 (Primary)**: `#000000`
- **次色 (Secondary)**: `#ffffff`
- **强调色 (Accent)**:
  - Accent 1: `#0000ff`
  - Accent 2: `#ff0000`
  - Accent 3: `#008000`
  - Accent 4: `#d60099`

## ✅ 应该做的 (Do's)

- Use pure white (#ffffff) backgrounds for all sections
- Use system font stacks: font-mono or system-ui, sans-serif for body text
- Use Times New Roman or Georgia (font-serif) for headings
- Use blue (#0000ff) underlined links as the primary interactive element
- Use thin 1px solid borders for structural separation
- Use no border-radius anywhere (border-radius: 0 or rounded-none)
- Keep layout linear and document-like - single column preferred
- Use minimal spacing - tight margins and padding
- Let HTML structure define visual hierarchy (h1 > h2 > h3 > p)
- Use plain black (#000000) text on white background
- 按钮使用 transition-none 确保零延迟状态切换
- 输入框聚焦时用 focus:bg-[#ffffcc] 黄色高亮，模拟90年代浏览器选中感

## ❌ 不应该做的 (Don'ts)

- Don't use rounded corners of any kind
- Don't use box shadows or text shadows
- Don't use gradients or background images
- Don't use CSS animations or transitions of any kind (transition-none is the rule)
- Don't use hover effects beyond underline or color changes
- Don't use custom web fonts or icon fonts
- Don't use background colors other than white
- Don't use large padding or excessive whitespace
- Don't use card-based layouts with visual embellishment
- Don't use focus:ring — use focus:outline-dotted instead

## AI 开发规则

```
你是一位 Brutalist Web（网页粗野主义）风格的前端开发专家。所有生成的代码都必须还原 1990 年代早期互联网 HTML 页面那种原始、未加样式的质感。

## 绝对禁止

- Don't use rounded corners of any kind
- Don't use box shadows or text shadows
- Don't use gradients or background images
- Don't use CSS animations or transitions of any kind (transition-none is the rule)
- Don't use hover effects beyond underline or color changes
- Don't use custom web fonts or icon fonts
- Don't use background colors other than white
- Don't use large padding or excessive whitespace
- Don't use card-based layouts with visual embellishment
- Don't use focus:ring — use focus:outline-dotted instead

## 必须遵守

- Use pure white (#ffffff) backgrounds for all sections
- Use system font stacks: font-mono or system-ui, sans-serif for body text
- Use Times New Roman or Georgia (font-serif) for headings
- Use blue (#0000ff) underlined links as the primary interactive element
- Use thin 1px solid borders for structural separation
- Use no border-radius anywhere (border-radius: 0 or rounded-none)
- Keep layout linear and document-like - single column preferred
- Use minimal spacing - tight margins and padding
- Let HTML structure define visual hierarchy (h1 > h2 > h3 > p)
- Use plain black (#000000) text on white background
- 按钮使用 transition-none 确保零延迟状态切换
- 输入框聚焦时用 focus:bg-[#ffffcc] 黄色高亮，模拟90年代浏览器选中感

## 动效与交互规则

- 零过渡：所有状态变化都必须是瞬时的。每个可交互元素都要加上 transition-none。hover、active、focus 状态切换都发生在 0ms — 这正是粗野主义的物理法则。
- 原生按钮斜面：按钮使用 Windows 95 式凸起边框错觉：border-2 border-t-white border-l-white border-r-[#808080] border-b-[#808080]。:active 时反转斜面：active:border-t-[#808080] active:border-l-[#808080] active:border-r-white active:border-b-white。没有阴影、没有缩放、没有位移 — 纯粹的边框反转。
- 原始 focus：绝不使用 focus:ring。使用 focus:outline-dotted focus:outline-1 focus:outline-black focus:outline-offset-1。输入框需加上 focus:bg-[#ffffcc]，模拟 90 年代黄色文本选中高亮。
- 链接 hover：只有颜色变化（蓝色 → 红色）和原有的下划线，没有其他效果。

## 配色方案

- 纯黑：#000000（所有文字、边框）
- 纯白：#ffffff（所有背景）
- 系统银灰：#dfdfdf（按钮背景）
- 系统灰：#808080（边框暗侧）
- 链接蓝：#0000ff（超链接）
- 已访问紫：#551a8b（访问过的链接）
- 红色：#ff0000（hover 状态、错误提示）
- 绿色：#008000（成功提示、次强调色）
- 黄色：#ffffcc（focus 高亮）

## 视觉参照

可以参照：早期的 Craigslist、学术个人主页、W3C 规范页面，以及几乎不加 CSS 的朴素 HTML。页面看起来应该像是用记事本写的、再通过 FTP 上传的。
```

## 全局 CSS

```css
/* Brutalist Web Global Styles */

:root {
  --bw-black: #000000;
  --bw-white: #ffffff;
  --bw-link: #0000ff;
  --bw-visited: #551a8b;
  --bw-red: #ff0000;
  --bw-green: #008000;
  --bw-gray: #808080;
  --bw-silver: #dfdfdf;
}

/* System font stack */
body {
  font-family: monospace, "Courier New", Courier, monospace;
  background: var(--bw-white);
  color: var(--bw-black);
  line-height: 1.4;
}

/* Headings use serif */
h1, h2, h3, h4, h5, h6 {
  font-family: "Times New Roman", Times, Georgia, serif;
  font-weight: bold;
}

/* Classic link styles */
a {
  color: var(--bw-link);
  text-decoration: underline;
}

a:visited {
  color: var(--bw-visited);
}

a:hover {
  color: var(--bw-red);
}

/* Thin borders only */
hr {
  border: none;
  border-top: 1px solid var(--bw-black);
}

/* Remove all border-radius */
*, *::before, *::after {
  border-radius: 0 !important;
}

/* Plain table styles */
table {
  border-collapse: collapse;
  width: 100%;
}

th, td {
  border: 1px solid var(--bw-black);
  padding: 4px 8px;
  text-align: left;
  font-family: monospace;
}

/* Windows 95 raised button */
.bw-btn {
  background: var(--bw-silver);
  border-width: 2px;
  border-style: solid;
  border-color: white var(--bw-gray) var(--bw-gray) white;
  cursor: pointer;
}

/* Windows 95 pressed button */
.bw-btn:active {
  border-color: var(--bw-gray) white white var(--bw-gray);
}

/* Inset input field (Windows 95 style) */
.bw-input {
  border-width: 2px;
  border-style: solid;
  border-color: var(--bw-gray) white white var(--bw-gray);
  background: var(--bw-white);
}

.bw-input:focus {
  outline: 1px dotted var(--bw-black);
  outline-offset: 1px;
  background: #ffffcc;
}
@keyframes brutalist-web-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes brutalist-web-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.brutalist-web-gradient {
  background: linear-gradient(135deg, #000000, #0000ff);
}

.brutalist-web-gradient-text {
  background: linear-gradient(135deg, #000000, #0000ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.brutalist-web-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(0, 0, 0, 0.08);
}

.brutalist-web-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.brutalist-web-animate-in {
  animation: brutalist-web-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

Windows 95 系统按钮：斜面边框营造凸起感，active 时边框反转模拟按压凹陷，transition-none 零延迟

```jsx
<button className="
  px-4 py-1.5
  bg-[#dfdfdf] text-black
  font-sans text-sm
  border-2 border-t-white border-l-white border-r-[#808080] border-b-[#808080]
  rounded-none
  cursor-pointer
  hover:bg-[#e9e9e9]
  active:border-t-[#808080] active:border-l-[#808080] active:border-r-white active:border-b-white
  transition-none
">
  Submit Form
</button>
```

### 卡片

Brutalist Web 风格卡片 - 简单1px边框容器，无阴影无装饰

```jsx
<div className="
  bg-white
  border border-black
  p-4
  rounded-none
">
  <h3 className="font-serif text-lg font-bold mb-1">Section Title</h3>
  <p className="font-mono text-sm text-black">Plain content block with minimal styling.</p>
  <a href="#" className="text-[#0000ff] underline text-sm font-mono">Read more</a>
</div>
```

### 输入框

内凹 Windows 95 式输入框：聚焦时黄色高亮，点状虚线焦点框

```jsx
<input
  type="text"
  placeholder="Enter text..."
  className="
    w-full px-2 py-1
    bg-white
    border-2 border-t-[#808080] border-l-[#808080] border-r-white border-b-white
    rounded-none
    text-black font-mono text-sm
    focus:outline-dotted focus:outline-1 focus:outline-black focus:outline-offset-1
    focus:bg-[#ffffcc]
    transition-none
  "
/>
```

### 导航栏

Brutalist Web 风格导航 - 蓝色下划线链接列表

```jsx
<nav className="
  bg-white
  border-b border-black
  px-4 py-2
  font-mono text-sm
">
  <a href="#" className="text-[#0000ff] underline mr-4 hover:text-[#ff0000]">Home</a>
  <a href="#" className="text-[#0000ff] underline mr-4 hover:text-[#ff0000]">About</a>
  <a href="#" className="text-[#0000ff] underline mr-4 hover:text-[#ff0000]">Archive</a>
  <a href="#" className="text-[#0000ff] underline hover:text-[#ff0000]">Links</a>
</nav>
```

### Hero 区块

Brutalist Web 风格 Hero - 纯白背景、大号衬线标题、朴素文本

```jsx
<section className="
  bg-white
  border-b border-black
  py-8 px-4
">
  <h1 className="
    text-3xl md:text-5xl
    font-serif font-bold
    text-black
    mb-2
  ">
    Welcome to My Website
  </h1>
  <p className="font-mono text-sm text-black max-w-xl">
    This is a website. It contains information. No more, no less.
  </p>
  <hr className="border-black mt-4" />
</section>
```

### 页脚

Brutalist Web 风格页脚 - 白底黑字、简单分隔线

```jsx
<footer className="
  bg-white text-black
  border-t border-black
  px-4 py-4
  font-mono text-xs
">
  <p>Last updated: 2026-01-01 | <a href="#" className="text-[#0000ff] underline">Webmaster</a></p>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-black",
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
    "transition": "",
    "active": "",
    "hoverTranslate": ""
  },
  "typography": {
    "heading": "font-serif font-bold",
    "body": "font-mono text-sm",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-3xl md:text-5xl",
      "h1": "text-2xl md:text-4xl",
      "h2": "text-xl md:text-2xl",
      "h3": "text-lg md:text-xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-6 md:py-8",
    "container": "px-4",
    "card": "p-4",
    "gap": {
      "sm": "gap-2",
      "md": "gap-3",
      "lg": "gap-4"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-white",
      "accent": [
        "bg-white"
      ]
    },
    "text": {
      "primary": "text-black",
      "secondary": "text-black",
      "muted": "text-black"
    },
    "button": {
      "primary": "bg-white text-black",
      "secondary": "bg-white text-black",
      "danger": "bg-white text-[#ff0000]"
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
      "rounded-full",
      "shadow-sm",
      "shadow",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "backdrop-blur",
      "backdrop-blur-sm",
      "backdrop-blur-md",
      "backdrop-blur-lg",
      "transition",
      "transition-all",
      "transition-colors",
      "duration-100",
      "duration-150",
      "duration-200",
      "duration-300",
      "animate-pulse",
      "animate-spin",
      "animate-bounce"
    ],
    "patterns": [
      "^rounded-(?!none)",
      "^shadow-(?!none)",
      "^bg-gradient-",
      "^backdrop-blur",
      "^animate-",
      "^transition-(?!none$)",
      "^duration-"
    ],
    "reasons": {
      "rounded-lg": "Brutalist Web uses zero border-radius. Everything is sharp and unstyled.",
      "shadow-lg": "Brutalist Web uses no shadows at all. Raw HTML has no shadows.",
      "bg-gradient-to-r": "Brutalist Web uses flat white backgrounds only. No gradients.",
      "backdrop-blur": "Brutalist Web rejects all modern visual effects. Plain and raw.",
      "transition-all": "Brutalist Web uses no CSS transitions or animations. Static pages only.",
      "animate-pulse": "Brutalist Web forbids all animations. The page is static like 90s HTML."
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "border-2",
      "border-[#000000]",
      "font-mono"
    ],
    "card": [
      "rounded-none",
      "border-2",
      "border-[#000000]",
      "bg-[#ffffff]"
    ],
    "input": [
      "rounded-none",
      "border-2",
      "border-[#000000]",
      "font-mono",
      "bg-[#ffffff]"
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
    "description": "Raw HTML-style button with no rounded corners and monospace type",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-mono",
        "font-bold",
        "uppercase",
        "border-2 border-[#000000]",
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
            "classes": "px-2 py-1 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2 text-sm"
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
          "bg-[#000000] text-[#ffffff]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#ffffff] text-[#000000]"
        ]
      },
      "link": {
        "id": "link",
        "label": "Link",
        "labelZh": "链接",
        "classes": [
          "bg-transparent text-[#0000ff] underline border-0"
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
        "default": "Click",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#0000ff] hover:text-[#ffffff]"
      ],
      "active": [
        "active:invert"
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
    "description": "Raw unstyled card with hard borders and no shadows",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#ffffff]",
        "border-2 border-[#000000]",
        "rounded-none",
        "font-mono"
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
            "classes": "p-2"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-4"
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
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "dashed": {
        "id": "dashed",
        "label": "Dashed",
        "labelZh": "虚线",
        "classes": [
          "border-dashed"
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
    "states": {}
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Raw HTML input with monospace font and hard border",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#ffffff]",
        "border-2 border-[#000000]",
        "rounded-none",
        "font-mono",
        "text-[#000000]",
        "placeholder:text-gray-500",
        "focus:outline-none"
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
            "classes": "px-2 py-1 text-xs"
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
            "classes": "px-4 py-3 text-base"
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
        "classes": []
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
        "focus:border-[#0000ff]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 90年代个人主页

纯白背景、蓝色下划线链接的朴素个人主页

```
Use Brutalist Web style to create a personal homepage:
1. White background, no decoration
2. Large serif heading with the person's name
3. Horizontal rule separator
4. Monospace body text with a brief bio
5. Blue underlined links section: "My Projects", "My Blog", "Contact"
6. Simple 1px border table listing recent updates with dates
7. Footer with "Last updated" date and webmaster email link
8. No shadows, no rounded corners, no gradients, no animations
9. Buttons: Windows 95 bevel border style, transition-none
10. Inputs: inset bevel border, focus:bg-[#ffffcc] yellow highlight
```

### 学术论文索引

类似早期学术网站的纯文本论文列表页

```
Use Brutalist Web style to create an academic paper index:
1. Serif heading: "Publications"
2. Numbered list of papers with titles as blue underlined links
3. Author names in monospace, dates in plain text
4. Thin 1px horizontal rules between sections
5. Navigation at top: simple blue links separated by " | "
6. No cards, no shadows, no visual decoration
7. Dense text layout with minimal spacing
```

### 极简博客

回归互联网本质的纯内容博客

```
Use Brutalist Web style to create a minimalist blog:
1. Site title in large serif font at the top
2. Navigation as plain blue underlined links below title
3. Blog posts listed with serif titles, monospace dates, plain text excerpts
4. "Read more" as a simple blue underlined link
5. 1px black border separating posts
6. Sidebar (if any) is just a list of links
7. Footer: plain text copyright and a link to RSS feed
8. Maximum readability, zero decoration
```

