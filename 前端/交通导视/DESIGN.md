# 交通导视 (Transit Wayfinding)

**Slug**: `transit-wayfinding`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 交通导视, 换乘站, 站台指引, 线路图, 到站时刻表, 公共标识, 高对比度

---

## 简介

用醒目的线路色、字母标记和站台箭头串联换乘图与到站时刻表，让乘客一眼找到目的地和下一步方向。

## 设计理念

乘客在大厅首先想知道自己在哪，接着才是该往哪走。让站名、线路代号、终点和站台按这个顺序出现。

借鉴金尼尔与卡尔弗特把路口画进标志的思路，把路线、转向和时间排在同一个视野。颜色帮助远看，字母和地名负责近看确认。

## 配色方案

- **主色 (Primary)**: `#101d32`
- **次色 (Secondary)**: `#f8f7ee`
- **强调色 (Accent)**:
  - Accent 1: `#ffda39`
  - Accent 2: `#cf302b`
  - Accent 3: `#155cca`
  - Accent 4: `#007555`

## ✅ 应该做的 (Do's)

- 把站名放在首位，英文地名用大小写混排。
- 线路色与固定字母配对，在站牌、图和时刻表中重复使用。
- 用粗线表示线路，用白心圆标站，用黑边长环连接同站站台。
- 用等宽数字右对齐等候时间并注明单位。
- 箭头紧贴站台号，配合文字说明转向与步行时间。
- 选择班次后同步更新线路、站台和后续站点。
- 为触控保留至少 44px 高度，键盘焦点需在深浅底上都可见。

## ❌ 不应该做的 (Don'ts)

- 不要单靠颜色区别线路或选中状态。
- 不要用滚动字幕或闪烁数字显示到站信息。
- 不要为装饰添加箭头、虚构换乘点或无关指标。
- 不要缩小或截断地名以塞进窄屏。
- 不要复刻真实运营商标志、线路拓扑或专用字体。
- 不要将演示时刻表标成实时数据。

## AI 开发规则

```
先确定当前位置、目的地、站台与步行方向，再排版。
用 #101d32 深蓝与 #f8f7ee 象牙白分开时刻表和线路图；#ffda39 只强调方向、选择和时间。
线路 A/B/C 使用 #cf302b、#155cca、#007555，始终附字母；折线用水平、垂直和 45 度线段。
以同一份站点数据生成地图和时刻表，区分到站时间与步行时间，明确演示数据。筛选时保留终点和站台，重置选中班次。
优先 44px 按钮、可见焦点与静态文字。窄屏分行排列，提供线路图等价文字，不用真实标志或后台指标卡。

绝对禁止：

- 不要单靠颜色区别线路或选中状态。
- 不要用滚动字幕或闪烁数字显示到站信息。
- 不要为装饰添加箭头、虚构换乘点或无关指标。
- 不要缩小或截断地名以塞进窄屏。
- 不要复刻真实运营商标志、线路拓扑或专用字体。
- 不要将演示时刻表标成实时数据。

必须遵守：

- 把站名放在首位，英文地名用大小写混排。
- 线路色与固定字母配对，在站牌、图和时刻表中重复使用。
- 用粗线表示线路，用白心圆标站，用黑边长环连接同站站台。
- 用等宽数字右对齐等候时间并注明单位。
- 箭头紧贴站台号，配合文字说明转向与步行时间。
- 选择班次后同步更新线路、站台和后续站点。
- 为触控保留至少 44px 高度，键盘焦点需在深浅底上都可见。
```

## 全局 CSS

```css
:root {
  --hall: #101d32;
  --enamel: #f8f7ee;
  --signal: #ffda39;
  --line-a: #cf302b;
  --line-b: #155cca;
  --line-c: #007555;
  --slate: #40516a;
}
.arrivals { background: var(--hall); color: var(--enamel); font-variant-numeric: tabular-nums; }
.arrivals :focus-visible { outline: 3px solid var(--signal); outline-offset: -3px; }
```

## 组件示例

### 指路按钮

黄色操作面配深色文字与焦点环。

```jsx
<button type="button" className="min-h-11 rounded-none bg-[#ffda39] px-5 py-3 font-bold text-[#101d32] hover:underline active:underline focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#101d32]">All lines</button>
```

### 站台牌

终点、转向和步行时间组成一条指令。

```jsx
<article className="rounded-none border-2 border-[#101d32] bg-[#101d32] p-5 text-[#f8f7ee]">
  <h3 className="text-3xl font-bold">A · East Pier</h3>
  <p>Turn right for platform 2 · 3 min walk</p>
</article>
```

### 车站检索

用固定标签代替只在输入前可见的提示。

```jsx
<label className="grid gap-2 font-bold text-[#101d32]">Find a stop
  <input type="search" className="min-h-11 w-full rounded-none border-2 border-[#101d32] bg-[#f8f7ee] px-3 text-base text-[#101d32] placeholder:text-[#40516a] focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#101d32]" />
</label>
```

### 大厅索引

链接到达与出口指引。

```jsx
<nav className="flex gap-6 bg-[#101d32] px-4 font-bold text-[#ffda39]">
  <a className="py-3 underline" href="#arrivals">Arrivals</a>
  <a className="py-3 underline" href="#exits">Way out</a>
</nav>
```

### 站名牌

大号站名下面标明当前位置。

```jsx
<header className="bg-[#101d32] p-6 text-[#f8f7ee]">
  <h1 className="text-4xl font-bold md:text-6xl">Tidecross</h1>
  <p className="text-lg">Interchange · Main hall</p>
</header>
```

### 时刻说明

说明数据的性质和时段。

```jsx
<footer className="border-t-2 border-[#101d32] py-4 font-bold tabular-nums text-[#101d32]">Sample timetable · 08:40–09:26</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#101d32]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "hover:underline",
    "focus": "focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#101d32]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-none",
    "active": "active:underline"
  },
  "typography": {
    "heading": "font-sans font-bold tracking-tight",
    "body": "font-sans",
    "mono": "font-sans tabular-nums",
    "sizes": {
      "hero": "text-4xl md:text-6xl",
      "h1": "text-4xl md:text-6xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-base md:text-lg",
      "small": "text-sm"
    }
  },
  "spacing": {
    "section": "py-6 md:py-8",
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
      "primary": "bg-[#f8f7ee]",
      "secondary": "bg-[#e9eef3]",
      "accent": [
        "bg-[#ffda39]",
        "bg-[#fae4e1]",
        "bg-[#e0ebff]",
        "bg-[#d8f1e8]"
      ]
    },
    "text": {
      "primary": "text-[#101d32]",
      "secondary": "text-[#40516a]",
      "muted": "text-[#40516a]"
    },
    "button": {
      "primary": "bg-[#ffda39] text-[#101d32] rounded-none font-bold focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#101d32]",
      "secondary": "rounded-none font-bold bg-[#101d32] text-[#f8f7ee] focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#101d32]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-full",
      "rounded-xl",
      "shadow-lg",
      "animate-pulse",
      "text-xs",
      "uppercase"
    ],
    "patterns": [
      "^bg-(?:gradient|linear)-",
      "^backdrop-blur",
      "^animate-(?:spin|bounce)$"
    ],
    "reasons": {
      "rounded-full": "Reserve round marks for map stops, not interface panels.",
      "rounded-xl": "Keep sign faces square.",
      "shadow-lg": "Separate faces with a solid rule.",
      "animate-pulse": "Arrival information must stay steady.",
      "text-xs": "Keep directions legible at a glance.",
      "uppercase": "Preserve the word shapes of mixed-case place names."
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "font-bold",
      "focus-visible:ring-2"
    ],
    "card": [
      "rounded-none",
      "border-2"
    ],
    "input": [
      "rounded-none",
      "border-2",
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
    "name": "Direction key",
    "nameZh": "指路按钮",
    "description": "A square direction key with a fixed reading position on press.",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "min-h-11",
        "rounded-none",
        "font-bold",
        "focus-visible:ring-2",
        "focus-visible:ring-offset-2",
        "focus-visible:ring-[#101d32]"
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
            "classes": "px-3 py-2 text-base"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-3 text-lg"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-4 text-xl"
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
        "label": "Signal",
        "labelZh": "指引黄",
        "classes": [
          "bg-[#ffda39]",
          "text-[#101d32]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Hall",
        "labelZh": "大厅蓝",
        "classes": [
          "bg-[#101d32]",
          "text-[#f8f7ee]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "border-2",
          "border-[#101d32]",
          "bg-[#f8f7ee]",
          "text-[#101d32]"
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
        "default": "All lines",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:underline"
      ],
      "active": [
        "active:underline"
      ],
      "disabled": [
        "disabled:cursor-not-allowed",
        "disabled:opacity-60"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Platform sign",
    "nameZh": "站台牌",
    "description": "A destination and one walking instruction on a flat sign face.",
    "skeleton": {
      "element": "section",
      "baseClasses": [
        "rounded-none",
        "border-2",
        "border-[#101d32]",
        "tabular-nums"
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
        "label": "Platform",
        "labelZh": "站台",
        "classes": [
          "bg-[#101d32]",
          "text-[#f8f7ee]"
        ]
      },
      "exit": {
        "id": "exit",
        "label": "Exit",
        "labelZh": "出口",
        "classes": [
          "bg-[#ffda39]",
          "text-[#101d32]"
        ]
      },
      "map": {
        "id": "map",
        "label": "Map key",
        "labelZh": "图例",
        "classes": [
          "bg-[#f8f7ee]",
          "text-[#101d32]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "A · East Pier",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Turn right for platform 2 · 3 min walk",
        "type": "children"
      }
    ],
    "states": {
      "focus": [
        "focus-visible:outline-2",
        "focus-visible:outline-offset-2"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Stop lookup",
    "nameZh": "车站检索",
    "description": "A high-contrast field for a station name or route code.",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "min-h-11",
        "rounded-none",
        "border-2",
        "border-[#101d32]",
        "bg-[#f8f7ee]",
        "text-[#101d32]",
        "placeholder:text-[#40516a]",
        "focus-visible:ring-2",
        "focus-visible:ring-offset-2",
        "focus-visible:ring-[#101d32]"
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
            "classes": "px-3 py-2 text-base"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-3 text-lg"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-4 text-xl"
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
        "label": "Station",
        "labelZh": "站名",
        "classes": [
          "font-sans"
        ]
      },
      "code": {
        "id": "code",
        "label": "Route code",
        "labelZh": "线路代号",
        "classes": [
          "font-bold",
          "tracking-wide"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Find a stop",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#155cca]"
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

### 换乘大厅

联动线路图和到站时刻。

```
设计虚构的三线换乘大厅。用深蓝底、黄色方向牌和带字母的三条彩色线路。按到站分钟排序；选择一班车时标出后续站点、站台和步行方向。明确这是示例时刻，支持键盘和窄屏。
```

### 码头换乘

从栈桥找到下一班渡轮。

```
用交通导视风格设计两座码头间的换乘页，列出渡轮终点、停靠顺序和步行时间。用文字提示来不及赶船的情况并给出下一班时间。保留清楚的焦点和路线代号，拒绝品牌图形。
```

