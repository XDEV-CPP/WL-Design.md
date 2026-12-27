# 蓝晒图鉴 (Cyanotype Atlas)

**Slug**: `cyanotype-atlas`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 蓝晒, 蓝印法, 普鲁士蓝, 感光纸, 植物图鉴, 标本, 海藻, 蕨类, 负像

---

## 简介

普鲁士蓝感光纸上，海藻与蕨叶留下浅色负像。用斜体学名、图版号与细线题签编排可翻阅的自然史图鉴。

## 设计理念

把界面当作一册接触印相。阳光照到的感光纸显蓝，标本挡光的部分留白；薄叶透光，重叠的枝条反而更亮。
每张图版只讲一个物种。让读者先沿着枝杈看，再读边上的学名与辨认要点，最后回到索引比较。

## 配色方案

- **主色 (Primary)**: `#083e78`
- **次色 (Secondary)**: `#f3f1de`
- **强调色 (Accent)**:
  - Accent 1: `#082b55`
  - Accent 2: `#a5d2e1`
  - Accent 3: `#d6e9e8`

## ✅ 应该做的 (Do's)

- 以 #083e78 铺满图版，用 #f3f1de 留出不透光的部分。
- 从同一附着点画出渐窄的分枝，保留枝间的蓝色空隙。
- 用浅青过渡表现薄膜透光，纸纹只落在图像层。
- 属名和种加词用斜体衬线，命名人和科名用正体。
- 以等宽图版号连接目录、图像和观察记录。
- 翻页时同步更新题签和图像，键盘焦点留在翻页键上。
- 窄屏先排整株再排题签，保留可达的局部观察入口。

## ❌ 不应该做的 (Don'ts)

- 不用蓝图网格、霓虹描边或光晕。
- 不拿色块、叶片图标或镜像花纹代替真实分枝。
- 不把文字压在标本轮廓上，不对整页文字加噪点。
- 不用悬浮卡片、胶囊标签和厚阴影。
- 不挪用馆藏图像或编造采集地、日期、比例尺。

## AI 开发规则

```
画一张蓝晒接触印相，给标本约六成版宽，其余留给题签。沿生长方向画连续的分枝与不等长末梢，以纸白叠浅青表现遮光差异，纸面有轻微不均匀的显色。学名斜体，图版号等宽，观察句指出可见特征。
用单像素线和直角组织导航。上一张、下一张及目录共用选中项，焦点清楚，切换可读屏。手机上题签下移，输入字号至少 16px。不要自动轮播、装饰色团、复刻馆藏或虚构出处。

绝对禁止：

- 不用蓝图网格、霓虹描边或光晕。
- 不拿色块、叶片图标或镜像花纹代替真实分枝。
- 不把文字压在标本轮廓上，不对整页文字加噪点。
- 不用悬浮卡片、胶囊标签和厚阴影。
- 不挪用馆藏图像或编造采集地、日期、比例尺。

必须遵守：

- 以 #083e78 铺满图版，用 #f3f1de 留出不透光的部分。
- 从同一附着点画出渐窄的分枝，保留枝间的蓝色空隙。
- 用浅青过渡表现薄膜透光，纸纹只落在图像层。
- 属名和种加词用斜体衬线，命名人和科名用正体。
- 以等宽图版号连接目录、图像和观察记录。
- 翻页时同步更新题签和图像，键盘焦点留在翻页键上。
- 窄屏先排整株再排题签，保留可达的局部观察入口。
```

## 全局 CSS

```css
:root {
  --atlas-blue: #083e78;
  --atlas-paper: #f3f1de;
  --atlas-ink: #082b55;
  --atlas-wash: #a5d2e1;
  --atlas-veil: #d6e9e8;
}
.atlas-plate { background: var(--atlas-blue); color: var(--atlas-paper); font-family: Georgia, serif; }
.atlas-plate :focus-visible { outline: 2px solid var(--atlas-paper); outline-offset: 4px; }
```

## 组件示例

### 翻页键

纸白底与深蓝字标出下一张。

```jsx
<button type="button" className="min-h-11 rounded-none border border-[#f3f1de] bg-[#f3f1de] px-5 font-mono text-sm text-[#082b55] hover:bg-[#d6e9e8] focus-visible:outline-2 focus-visible:outline-offset-4">Next plate →</button>
```

### 标本题签

直角蓝版上标注编号、学名和科名。

```jsx
<article className="rounded-none border border-[#a5d2e1] bg-[#083e78] p-5 font-serif text-[#f3f1de]">
  <p className="font-mono text-xs tracking-widest">PL. I</p>
  <h2 className="my-2 text-3xl"><i lang="la">Chondrus crispus</i></h2>
  <p>Gigartinaceae</p>
</article>
```

### 检索栏

在反白纸面按名称查找图版。

```jsx
<label className="grid gap-2 font-serif text-[#082b55]">Species
  <input type="search" className="min-h-11 rounded-none border border-[#083e78] bg-[#f3f1de] px-3 font-serif text-base text-[#082b55] focus-visible:outline-2 focus-visible:outline-offset-4" />
</label>
```

### 卷首目录

用细线分开目录与正文。

```jsx
<nav aria-label="Volume" className="flex gap-6 border-b border-[#a5d2e1] bg-[#083e78] p-4 font-serif text-[#f3f1de]"><a href="#plate">Plate</a><a href="#index">Index</a></nav>
```

### 图版卷首

整张蓝晒图版与纸质题签。

```jsx
<figure id="plate" className="bg-[#083e78] text-[#f3f1de]">
  <img src="/styles/cyanotype-atlas.svg" alt="Pale, forked blades of Irish moss on blue paper" width="1200" height="630" />
  <figcaption className="border-t border-[#a5d2e1] p-4 font-serif">I. <i lang="la">Chondrus crispus</i> Stackhouse</figcaption>
</figure>
```

### 卷尾题记

用小号正体说明图版来源。

```jsx
<footer className="border-t border-[#083e78] bg-[#f3f1de] py-4 font-serif text-sm text-[#082b55]">Volume I · Original digital studies</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#a5d2e1]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "hover:border-[#f3f1de]",
    "focus": "focus-visible:outline-2 focus-visible:outline-offset-4",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-none",
    "active": "active:bg-[#a5d2e1] active:text-[#082b55]"
  },
  "typography": {
    "heading": "font-serif font-normal italic",
    "body": "font-serif",
    "mono": "font-mono tabular-nums",
    "sizes": {
      "hero": "text-4xl md:text-6xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-base md:text-lg",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-12 md:py-16",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-4 md:p-6",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#083e78]",
      "secondary": "bg-[#082b55]",
      "accent": [
        "bg-[#124e84]"
      ]
    },
    "text": {
      "primary": "text-[#f3f1de]",
      "secondary": "text-[#d6e9e8]",
      "muted": "text-[#a5d2e1]"
    },
    "button": {
      "primary": "bg-[#f3f1de] text-[#082b55] rounded-none border border-[#f3f1de]",
      "secondary": "rounded-none border border-[#a5d2e1] bg-[#083e78] text-[#f3f1de]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-full",
      "rounded-lg",
      "shadow-lg",
      "backdrop-blur",
      "animate-pulse"
    ],
    "patterns": [
      "^rounded-(?:sm|md|xl|2xl|3xl)$",
      "^shadow-(?:md|xl|2xl)$",
      "^bg-(?:gradient|linear)-"
    ],
    "reasons": {
      "rounded-full": "A plate number belongs on a ruled margin, not a pill.",
      "rounded-lg": "Keep cut paper corners square.",
      "shadow-lg": "Separate sheets by their exposed edge, not depth.",
      "backdrop-blur": "Keep small field labels sharp.",
      "animate-pulse": "A contact print stays still during inspection."
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "border",
      "font-mono",
      "focus-visible:outline-2"
    ],
    "card": [
      "rounded-none",
      "border",
      "font-serif"
    ],
    "input": [
      "rounded-none",
      "border",
      "font-serif",
      "focus-visible:outline-2"
    ]
  }
}
```

## Component Recipes

```json
{
  "button": {
    "id": "button",
    "name": "Plate turn",
    "nameZh": "翻页键",
    "description": "Turn the folio with a cut-paper tab against the exposed field.",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "rounded-none",
        "font-mono",
        "border",
        "min-h-11",
        "focus-visible:outline-2",
        "focus-visible:outline-offset-4"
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
            "classes": "px-5 py-2 text-sm"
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
        "label": "Paper",
        "labelZh": "纸白",
        "classes": [
          "bg-[#f3f1de] text-[#082b55] border-[#f3f1de] focus-visible:outline-[#f3f1de]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Exposed",
        "labelZh": "显蓝",
        "classes": [
          "bg-[#083e78] text-[#f3f1de] border-[#a5d2e1]"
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
        "default": "Next plate →",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#d6e9e8]",
        "hover:text-[#082b55]"
      ],
      "active": [
        "active:bg-[#a5d2e1]",
        "active:text-[#082b55]"
      ],
      "disabled": [
        "disabled:cursor-not-allowed",
        "disabled:opacity-60"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Specimen label",
    "nameZh": "标本题签",
    "description": "A flat caption for the scientific name, family and plate number.",
    "skeleton": {
      "element": "section",
      "baseClasses": [
        "rounded-none",
        "font-serif",
        "border"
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
            "classes": "p-3"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Plate",
        "labelZh": "图版",
        "classes": [
          "border-[#a5d2e1] bg-[#083e78] text-[#f3f1de]"
        ]
      },
      "margin": {
        "id": "margin",
        "label": "Margin",
        "labelZh": "页边",
        "classes": [
          "border-[#083e78] bg-[#f3f1de] text-[#082b55]"
        ]
      },
      "annotation": {
        "id": "annotation",
        "label": "Observation",
        "labelZh": "观察记录",
        "classes": [
          "border-[#083e78] bg-[#d6e9e8] text-[#082b55]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Chondrus crispus",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Pl. I · Gigartinaceae",
        "type": "children"
      }
    ],
    "states": {
      "focus": [
        "focus-visible:outline-2",
        "focus-visible:outline-offset-4"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Index lookup",
    "nameZh": "检索栏",
    "description": "An uncoated strip for finding plates by family or species.",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "min-h-11",
        "rounded-none",
        "border",
        "border-[#083e78]",
        "font-serif",
        "text-[#082b55]",
        "placeholder:text-[#083e78]",
        "focus-visible:outline-2",
        "focus-visible:outline-offset-4"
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
            "classes": "px-2 py-2 text-base"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-3 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-4 text-lg"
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
        "label": "Paper",
        "labelZh": "纸白",
        "classes": [
          "bg-[#f3f1de]"
        ]
      },
      "wash": {
        "id": "wash",
        "label": "Wash",
        "labelZh": "浅青",
        "classes": [
          "bg-[#d6e9e8]"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Species or family",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#082b55]"
      ],
      "disabled": [
        "disabled:cursor-not-allowed",
        "disabled:opacity-60"
      ]
    }
  }
}
```

## 示例提示词

### 潮间带

对比两种藻体。

```
制作中英双语蓝晒海藻图册。用原创负像对比扁平分叉与成对气囊，在题签写学名和辨认线索。提供可循环翻页和放大细节的键盘控件。
```

### 蕨叶索引

从目录找到单株记录。

```
用蓝晒图鉴风格设计蕨类索引，按科名或学名查找，给无结果状态提供清除按钮。手机上在叶片下方显示题签和独立笔记。
```

