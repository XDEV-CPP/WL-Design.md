# 黑胶唱片封套 (Record Sleeve)

**Slug**: `record-sleeve`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 黑胶唱片, 唱片封套, 爵士乐, 双色套印, 剪纸, 超大字体, 曲目手记

---

## 简介

暖纸上只印炭黑与朱红。巨幅字母切入封套边缘，剪纸扇面与唱片沟纹相接，曲序和内页手记沿另一侧排开。

## 设计理念

远看先认出扇形与五个粗字母，近看才发现纸缝里伸出一只鸟。让封套和内页分工：图形可以被裁，曲序和故事必须完整。

## 配色方案

- **主色 (Primary)**: `#161510`
- **次色 (Secondary)**: `#f6edcf`
- **强调色 (Accent)**:
  - Accent 1: `#ff5026`

## ✅ 应该做的 (Do's)

- 让方封套占据主位，露出半张带槽纹的黑胶。
- 用炭黑排正文，朱红印扇面和选中签，暖纸留白。
- 把标题当成剪纸，越过裁线后再用正文写全唱片名。
- 把网点和偏版十字留在图版内。
- 以面号、曲序、曲名和等宽时长排出曲表。
- 切面时同步圆标和手记，键盘焦点留在原控件上。

## ❌ 不应该做的 (Don'ts)

- 不用第三种油墨或渐变模拟反光。
- 不要用网点覆盖小字或焦点框。
- 不裁切曲名，不把操作文字烘进图像。
- 没有音源就不摆播放键、进度条或旋转唱片。
- 不用历史封套、厂牌商标或乐手照片作底稿。

## AI 开发规则

```
先确定唱片、演奏者、片号和两面曲序，再画一张原创方封套。
- 暖纸 #f6edcf 不算油墨；只用炭黑 #161510 和朱红 #ff5026。小字用炭黑，纸色反字仅放在炭黑上。
- 大字出血、剪纸露白、扇形只占半版。偏版十字、磨痕和网点不要穿过正文。
- 唱片露出圆标，封套之外用可选文本重排唱片名。窄屏将曲表移到封套下方。
- 选面和选曲用至少 44px 高的按钮、可见焦点和按下语义；同步圆标、时长与手记。无音频不模拟播放。标明虚构内容。

绝对禁止：

- 不用第三种油墨或渐变模拟反光。
- 不要用网点覆盖小字或焦点框。
- 不裁切曲名，不把操作文字烘进图像。
- 没有音源就不摆播放键、进度条或旋转唱片。
- 不用历史封套、厂牌商标或乐手照片作底稿。

必须遵守：

- 让方封套占据主位，露出半张带槽纹的黑胶。
- 用炭黑排正文，朱红印扇面和选中签，暖纸留白。
- 把标题当成剪纸，越过裁线后再用正文写全唱片名。
- 把网点和偏版十字留在图版内。
- 以面号、曲序、曲名和等宽时长排出曲表。
- 切面时同步圆标和手记，键盘焦点留在原控件上。
```

## 全局 CSS

```css
:root {
  --sleeve-ink: #161510;
  --sleeve-stock: #f6edcf;
  --sleeve-spot: #ff5026;
}
.sleeve-cut { font-variant-numeric: tabular-nums; border-bottom: 1px solid var(--sleeve-ink); }
.sleeve-cut[aria-pressed="true"] { background: var(--sleeve-spot); color: var(--sleeve-ink); text-decoration: underline; }
```

## 组件示例

### 曲目签

朱红底炭黑字，跳至手记。

```jsx
<a className="inline-flex items-center min-h-11 rounded-none border-2 border-[#161510] font-mono font-bold focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#161510] bg-[#ff5026] px-5 py-3 text-sm text-[#161510] hover:underline" href="#a2">A2 / North Stair</a>
```

### 曲目手记

粗线围住标题与短评。

```jsx
<article id="a2" className="rounded-none border-2 border-[#161510] bg-[#f6edcf] p-4 text-[#161510]">
  <p className="font-mono text-xs font-bold">OF–037 / A2 / 5:03</p>
  <h3 className="my-2 text-3xl font-black tracking-tighter">North Stair</h3>
  <p>The stairwell echo takes the second saxophone part.</p>
</article>
```

### 署名线

等宽签名落在墨线上。

```jsx
<label className="grid gap-2 bg-[#f6edcf] p-3 text-[#161510]">Insert byline
  <input maxLength={36} className="min-h-11 rounded-none border-b-2 border-[#161510] bg-[#f6edcf] px-2 font-mono text-[#161510] placeholder:text-[#161510]/75 focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#161510] w-full py-2 text-base" />
</label>
```

### 曲序索引

面号引向内页。

```jsx
<nav aria-label="Track notes" className="flex border-y-2 border-[#161510] bg-[#f6edcf] font-mono text-[#161510]">
  <a href="#a2" className="p-3 underline focus-visible:outline-2">A2 / North Stair</a>
</nav>
```

### 封面字样

大字出血，演奏者留在裁线内。

```jsx
<header className="overflow-hidden bg-[#ff5026] text-[#161510]">
  <p className="p-3 font-bold">NERA VALE TRIO</p>
  <h1 className="-ml-[.045em] text-[27vw] font-black leading-none tracking-tighter">SPLAY</h1>
</header>
```

### 版记

以双线和片号收尾。

```jsx
<footer className="border-t-4 border-double border-[#161510] bg-[#f6edcf] py-3 font-mono text-sm text-[#161510]">Odd Fold / OF–037 / 33⅓ RPM</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#161510]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "hover:underline",
    "focus": "focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#161510]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-none",
    "active": "active:underline active:decoration-2"
  },
  "typography": {
    "heading": "font-sans font-black tracking-tighter leading-none",
    "body": "font-sans",
    "mono": "font-mono tabular-nums",
    "sizes": {
      "hero": "text-6xl md:text-8xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-12",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-4",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f6edcf]",
      "secondary": "bg-[#ede1bd]",
      "accent": [
        "bg-[#ff5026]"
      ]
    },
    "text": {
      "primary": "text-[#161510]",
      "secondary": "text-[#161510]",
      "muted": "text-[#161510]/75"
    },
    "button": {
      "primary": "bg-[#ff5026] text-[#161510]",
      "secondary": "bg-[#f6edcf] text-[#161510]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-full",
      "shadow-lg",
      "animate-spin",
      "backdrop-blur",
      "bg-white"
    ],
    "patterns": [
      "^rounded-(?:sm|md|lg|xl|2xl|3xl)$",
      "^bg-(?:gradient|linear|radial)-",
      "^shadow-(?:md|xl|2xl)$"
    ],
    "reasons": {
      "rounded-full": "Cut controls square. Keep the circle for the disc itself.",
      "shadow-lg": "Only physical sheets cast a short contact shadow.",
      "animate-spin": "The record is an illustration, not a playback indicator.",
      "backdrop-blur": "Print on opaque paper.",
      "bg-white": "Leave unprinted areas the color of the stock."
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "border-2",
      "font-mono",
      "focus-visible:ring-2"
    ],
    "card": [
      "rounded-none",
      "border-2"
    ],
    "input": [
      "rounded-none",
      "border-b-2",
      "font-mono",
      "focus-visible:ring-2"
    ]
  }
}
```

## Component Recipes

```json
{
  "button": {
    "id": "button",
    "name": "Side selector",
    "nameZh": "唱片选面键",
    "description": "A square tab printed in one solid pass with a mono legend.",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "min-h-11",
        "rounded-none",
        "border-2",
        "border-[#161510]",
        "font-mono",
        "font-bold",
        "focus-visible:ring-2",
        "focus-visible:ring-offset-2",
        "focus-visible:ring-[#161510]"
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
            "classes": "px-5 py-3 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-4 text-base"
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
        "label": "Vermilion",
        "labelZh": "朱红",
        "classes": [
          "bg-[#ff5026]",
          "text-[#161510]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Stock",
        "labelZh": "纸色",
        "classes": [
          "bg-[#f6edcf]",
          "text-[#161510]"
        ]
      },
      "inverse": {
        "id": "inverse",
        "label": "Knockout",
        "labelZh": "反白",
        "classes": [
          "bg-[#161510]",
          "text-[#f6edcf]"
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
        "default": "Side A",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:underline"
      ],
      "active": [
        "active:underline",
        "active:decoration-2"
      ],
      "disabled": [
        "disabled:cursor-not-allowed",
        "disabled:line-through"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Liner insert",
    "nameZh": "内页插纸",
    "description": "Printed title and listening note inside a square-cut keyline.",
    "skeleton": {
      "element": "section",
      "baseClasses": [
        "rounded-none",
        "border-2",
        "border-[#161510]"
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
            "classes": "p-4"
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
        "label": "Insert",
        "labelZh": "内页",
        "classes": [
          "bg-[#f6edcf]",
          "text-[#161510]"
        ]
      },
      "stamp": {
        "id": "stamp",
        "label": "Press slip",
        "labelZh": "印签",
        "classes": [
          "bg-[#ff5026]",
          "text-[#161510]"
        ]
      },
      "inverse": {
        "id": "inverse",
        "label": "Reverse",
        "labelZh": "反色",
        "classes": [
          "bg-[#161510]",
          "text-[#f6edcf]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "A2 / North Stair",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "The stairwell echo takes the second saxophone part.",
        "type": "children"
      }
    ]
  },
  "input": {
    "id": "input",
    "name": "Byline rule",
    "nameZh": "署名横线",
    "description": "A typewritten credit above a double-weight baseline.",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "min-h-11",
        "rounded-none",
        "border-b-2",
        "border-[#161510]",
        "bg-[#f6edcf]",
        "px-2",
        "font-mono",
        "text-[#161510]",
        "placeholder:text-[#161510]/75",
        "focus-visible:ring-2",
        "focus-visible:ring-offset-2",
        "focus-visible:ring-[#161510]"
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
            "classes": "py-1 text-base"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "py-2 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "py-3 text-lg"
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
        "label": "Signature",
        "labelZh": "署名",
        "classes": []
      },
      "code": {
        "id": "code",
        "label": "Catalogue number",
        "labelZh": "唱片编号",
        "classes": [
          "tracking-wider",
          "tabular-nums"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "N. Vale",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-dashed"
      ],
      "disabled": [
        "disabled:cursor-not-allowed",
        "disabled:opacity-75"
      ]
    }
  }
}
```

## 示例提示词

### 曲目手记

让读者翻面、逐曲读录音轶事。

```
为虚构三重奏画一张双色封套。方形图版里用超粗裁边字、朱红剪纸和一枚偏版十字。右栏按 A/B 面列曲目、时长，选曲即显示一条录音手记。手机先看封套再看曲表。不要播放键。
```

### 内页校样

把署名和短评排成一张插页。

```
按黑胶唱片封套风格排一张内页。上方标曲序，横线上填署名和短评，可切换纸底或朱红底。预览须保留换行，能清空，说明只在当前页面显示。
```

