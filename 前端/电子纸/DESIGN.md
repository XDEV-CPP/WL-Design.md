# 电子纸 (E-Ink)

**Slug**: `e-ink`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 电子纸, 灰阶界面, 点阵纹理, 数据面板, 纸张白, 墨色排版, 低干扰

---

## 简介

以暖纸白、墨色字级和克制的点阵纹理整理信息密度。保留纸张式的安静节奏，同时让数字、状态和导航在低色阶下仍然清楚。

## 设计理念

电子纸风格以有限灰阶和纸张底色安排可读的信息，而不是把网页伪装成某一台电子设备。

颜色、边框和点阵负责分组；文本标签、字重、顺序和图形形状共同表达状态。屏幕分辨率、刷新率或色阶能力没有被检测时，不要声称真实硬件兼容，也不要用闪烁、连续动效或只有颜色的状态提示。

## 配色方案

- **主色 (Primary)**: `#20211e`
- **次色 (Secondary)**: `#f5f3ea`
- **强调色 (Accent)**:
  - Accent 1: `#555750`
  - Accent 2: `#bab9b0`
  - Accent 3: `#e6e4da`

## ✅ 应该做的 (Do's)

- 用纸色 #f5f3ea 作背景、墨色 #20211e 作主文本。
- 用规范中定义的灰阶承担层级与状态，并检查实际文字配对的对比度。
- 用数字列、短标签和清楚单位表达设备或列表数据。
- 将点阵限制在背景纹理、图表填充或选中区域。
- 为筛选、标签和状态同时提供文字或形状线索。
- 在窄屏上按阅读顺序折叠网格，并保留键盘焦点提示。

## ❌ 不应该做的 (Don'ts)

- 不要声称已经适配某种电子纸硬件、刷新率或灰阶能力。
- 不要用闪烁、连续刷新式动效或大范围渐变营造屏幕效果。
- 不要让低对比度灰字、极细文字或密集列承担关键数据。
- 不要仅用颜色表达错误、警告、选择或进度。
- 不要把点阵铺满正文、图标和每张卡片。
- 不要为了设备外观添加没有内容依据的外框、按键或贝壳。

## AI 开发规则

```
你是电子纸风格的界面实现助手。先读取项目结构与完整 design.md，按用户指定范围实现。
- 背景使用暖纸色 #f5f3ea，主文字使用墨色 #20211e，辅助文字使用 #555750；面板为 #e6e4da，分隔线为 #bab9b0。
- 使用矩形边缘、清楚的数字列、单位和阅读顺序；点阵只用于装饰或图表填充，不覆盖文字。
- 状态同时使用文字或形状；主按钮变浅的悬停/按下状态必须同步切换为墨色文字。
- 为按钮和输入框提供 focus-visible:ring-2；触控目标至少 44px，窄屏按阅读顺序折叠网格。
- 使用项目已有组件与依赖；避免发光、玻璃模糊、彩色渐变、连续闪烁和夸张动画。
- 展示数据时说明真实来源或示例身份。只有经过真实设备验证，才可以声明电子纸硬件或刷新能力。
- 验证手机与桌面的内容溢出、键盘操作和相关交互状态；只报告实际执行的检查。

绝对禁止：

- 不要声称已经适配某种电子纸硬件、刷新率或灰阶能力。
- 不要用闪烁、连续刷新式动效或大范围渐变营造屏幕效果。
- 不要让低对比度灰字、极细文字或密集列承担关键数据。
- 不要仅用颜色表达错误、警告、选择或进度。
- 不要把点阵铺满正文、图标和每张卡片。
- 不要为了设备外观添加没有内容依据的外框、按键或贝壳。

必须遵守：

- 用纸色 #f5f3ea 作背景、墨色 #20211e 作主文本。
- 用规范中定义的灰阶承担层级与状态，并检查实际文字配对的对比度。
- 用数字列、短标签和清楚单位表达设备或列表数据。
- 将点阵限制在背景纹理、图表填充或选中区域。
- 为筛选、标签和状态同时提供文字或形状线索。
- 在窄屏上按阅读顺序折叠网格，并保留键盘焦点提示。
```

## 全局 CSS

```css
/* E-Ink: optional, decorative paper grain; content remains legible without it. */
:root {
  --e-ink-paper: #f5f3ea;
  --e-ink-text: #20211e;
  --e-ink-muted: #555750;
  --e-ink-rule: #bab9b0;
  --e-ink-panel: #e6e4da;
}
[data-eink-grain="true"] {
  background-image: radial-gradient(#555750 0.55px, transparent 0.65px);
  background-size: 5px 5px;
}
```

## 组件示例

### 墨面按钮

高对比的主操作，矩形边缘，焦点始终可见。

```jsx
<button className="rounded-none border border-[#20211e] bg-[#20211e] px-4 py-3 font-mono text-sm font-semibold text-[#f5f3ea] focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#20211e]">
  Open reading list
</button>
```

### 信息栏

暖灰表面、单线边框，用小标题和数字建立层级。

```jsx
<article className="rounded-none border border-[#bab9b0] bg-[#e6e4da] p-5">
  <p className="text-xs font-semibold uppercase tracking-wide text-[#555750]">Page</p>
  <p className="mt-2 text-2xl font-semibold tabular-nums text-[#20211e]">04 / 12</p>
</article>
```

### 纸面输入框

纸色填充、单线边框；键盘焦点使用墨色轮廓。

```jsx
<label className="grid gap-2 text-sm text-[#20211e]">
  Search the archive
  <input className="min-h-11 rounded-none border border-[#77786f] bg-[#f5f3ea] px-3 text-[#20211e] placeholder:text-[#555750] focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-[#20211e]" />
</label>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#bab9b0]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-none",
    "md": "shadow-none",
    "lg": "shadow-none",
    "none": "shadow-none",
    "hover": "hover:bg-[#e6e4da] hover:text-[#20211e]",
    "focus": "focus-visible:ring-2 focus-visible:ring-[#20211e]",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-none motion-reduce:transition-none",
    "active": "active:bg-[#e6e4da] active:text-[#20211e]"
  },
  "typography": {
    "heading": "font-semibold tracking-tight",
    "body": "font-sans",
    "mono": "font-mono tabular-nums",
    "sizes": {
      "hero": "text-3xl md:text-5xl",
      "h1": "text-2xl md:text-4xl",
      "h2": "text-xl md:text-2xl",
      "h3": "text-base md:text-lg",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-10 md:py-16",
    "container": "px-4 md:px-8",
    "card": "p-4 md:p-5",
    "gap": {
      "sm": "gap-2",
      "md": "gap-4",
      "lg": "gap-6"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f5f3ea]",
      "secondary": "bg-[#e6e4da]",
      "accent": [
        "bg-[#bab9b0]",
        "bg-[#555750]",
        "bg-[#20211e]"
      ]
    },
    "text": {
      "primary": "text-[#20211e]",
      "secondary": "text-[#44453f]",
      "muted": "text-[#555750]"
    },
    "button": {
      "primary": "rounded-none border border-[#20211e] bg-[#20211e] text-[#f5f3ea]",
      "secondary": "rounded-none border border-[#555750] bg-[#f5f3ea] text-[#20211e]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-full",
      "shadow-lg",
      "shadow-xl",
      "shadow-2xl",
      "animate-pulse",
      "animate-bounce",
      "backdrop-blur",
      "bg-gradient-to-r",
      "bg-gradient-to-l",
      "bg-gradient-to-t",
      "bg-gradient-to-b"
    ],
    "patterns": [
      "^bg-(?:red|blue|green|yellow|orange|purple|pink|indigo|cyan|teal|lime|violet|fuchsia|emerald|rose)-",
      "^text-(?:red|blue|green|yellow|orange|purple|pink|indigo|cyan|teal|lime|violet|fuchsia|emerald|rose)-",
      "^border-(?:red|blue|green|yellow|orange|purple|pink|indigo|cyan|teal|lime|violet|fuchsia|emerald|rose)-",
      "^rounded-full$",
      "^shadow-(?:lg|xl|2xl)$",
      "^animate-(?:pulse|bounce|spin)$",
      "^bg-gradient-"
    ],
    "reasons": {
      "rounded-full": "E-Ink uses square interfaces, not hardware-shaped pills.",
      "shadow-lg": "Strong shadows lower contrast in limited grayscale.",
      "animate-pulse": "Continuous motion creates an unsettled reading surface.",
      "bg-gradient-to-r": "Use flat paper and ink values; broad gradients are not reliable across display tiers.",
      "bg-red-500": "State colors need explicit labels and grayscale-safe contrast."
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "font-mono",
      "focus-visible:ring-2"
    ],
    "card": [
      "rounded-none",
      "border"
    ],
    "input": [
      "rounded-none",
      "border",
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
    "name": "Ink Action",
    "nameZh": "墨面操作",
    "description": "High-contrast square action for a limited grayscale surface.",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "min-h-11",
        "rounded-none",
        "font-mono",
        "font-semibold",
        "tracking-wide",
        "focus-visible:ring-2",
        "focus-visible:ring-offset-2",
        "focus-visible:ring-[#20211e]"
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
        "label": "Primary",
        "labelZh": "主要",
        "classes": [
          "border border-[#20211e] bg-[#20211e] text-[#f5f3ea"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "border border-[#555750] bg-[#f5f3ea] text-[#20211e"
        ]
      },
      "outlined": {
        "id": "outlined",
        "label": "Outlined",
        "labelZh": "线框",
        "classes": [
          "border border-[#555750] bg-transparent text-[#20211e"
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
        "default": "Open item",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#e6e4da]",
        "hover:text-[#20211e]",
        "hover:border-[#20211e]"
      ],
      "active": [
        "active:bg-[#bab9b0]",
        "active:text-[#20211e]"
      ],
      "disabled": [
        "disabled:cursor-not-allowed",
        "disabled:opacity-60"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Information Panel",
    "nameZh": "信息面板",
    "description": "A quiet paper panel separated with one structural rule.",
    "skeleton": {
      "element": "section",
      "baseClasses": [
        "rounded-none",
        "border",
        "border-[#bab9b0]",
        "bg-[#e6e4da]",
        "text-[#20211e]"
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
        "label": "Paper",
        "labelZh": "纸面",
        "classes": [
          "bg-[#e6e4da]"
        ]
      },
      "selected": {
        "id": "selected",
        "label": "Selected",
        "labelZh": "选中",
        "classes": [
          "border-l-4",
          "border-l-[#20211e]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Room sensor",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "21.4 °C · Sample data",
        "type": "children"
      }
    ],
    "states": {
      "focus": [
        "focus-visible:outline",
        "focus-visible:outline-2",
        "focus-visible:outline-offset-2",
        "focus-visible:outline-[#20211e]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Paper Field",
    "nameZh": "纸面输入框",
    "description": "A high-contrast text field with a visible keyboard focus outline.",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "min-h-11",
        "rounded-none",
        "border",
        "border-[#77786f]",
        "bg-[#f5f3ea]",
        "px-3",
        "py-2.5",
        "text-[#20211e]",
        "placeholder:text-[#555750]",
        "focus-visible:ring-2",
        "focus-visible:ring-offset-2",
        "focus-visible:ring-[#20211e]"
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
            "classes": "text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "text-base"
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
        "labelZh": "纸面",
        "classes": []
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Search the sample archive",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#20211e]"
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

### 阅读清单

用有限灰阶呈现阅读进度和下一步动作。

```
用电子纸风格制作中文阅读清单：包含标题、四个编号条目、阅读进度和一个明确的下一步操作。用暖纸色与墨色、等宽数字和细分隔线，选中行可带局部点阵。800px参考布局在390px窄屏按阅读顺序折叠，保留可读字号，并用文字和形状说明选中状态。不声明未经测试的电子纸硬件支持。
```

### 房间环境摘要

把示例传感器数据放进易扫描的设备列表。

```
用电子纸风格制作房间状态摘要，清楚标注示例数据。将三项读数与单位对齐，用分隔线区分条目，用文字和形状共同表达状态；加入一张单色趋势图与一个可操作控件。保持克制的视觉层级、键盘可达性、窄屏可读性和减少动态效果支持。
```

