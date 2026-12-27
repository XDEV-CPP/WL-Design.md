# 移动编辑风 (Mobile Editorial)

**Slug**: `mobile-editorial`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 移动编辑, 手机应用, 杂志排版, 内容社区, 衬线标题, 暖纸张

---

## 简介

把杂志排版的节奏压缩进手机屏幕，用衬线标题、暖纸张背景和模块化内容卡片打造有内容感的 App。

## 设计理念

Mobile Editorial 把手机 App 当作一本可以被滑动阅读的袖珍杂志。内容不是堆在卡片里，而是通过标题、图片、摘要和留白建立节奏。

核心原则：
- 标题负责个性，正文负责阅读
- 一屏只突出一个主要故事或行动
- 颜色克制，珊瑚色只用于动作和强调
- 评论与收藏作为内容旁注出现
- 用稳定的底部导航保持方向感

## 配色方案

- **主色 (Primary)**: `#24211f`
- **次色 (Secondary)**: `#fffdf8`
- **强调色 (Accent)**:
  - Accent 1: `#e97b61`
  - Accent 2: `#c5d8c1`
  - Accent 3: `#e9d7a9`
  - Accent 4: `#d7c4e8`

## ✅ 应该做的 (Do's)

- 使用有性格的衬线标题与清晰的无衬线正文搭配
- 采用暖白纸张背景和细线分割内容层级
- 移动端使用单列流、横向专题卡和底部导航
- 使用珊瑚色作为唯一强行动色
- 让评论、作者和发布时间成为内容旁注
- 为长内容提供清晰的阅读进度和折叠层级

## ❌ 不应该做的 (Don'ts)

- 不要使用过多强调色破坏编辑节奏
- 不要让标题、按钮和标签争夺同一视觉焦点
- 不要用大面积渐变替代内容层级
- 不要在手机端强行塞入桌面多列布局
- 不要让正文小于 15px 或行高过紧

## AI 开发规则

```
风格：Mobile Editorial

必须使用：
- 暖纸白背景 #fffdf8 搭配墨色文字 #24211f
- 有辨识度的衬线展示大标题，搭配易读的无衬线正文
- 单列的移动端阅读流，标题、摘要、元信息与操作顺序清晰
- 细线分隔、宽裕的垂直节奏，以及唯一的珊瑚色行动色
- 评论、作者与收藏操作以内容旁注的形式呈现
- 稳定的底部导航，保持方向感

必须避免：
- 多种强调色相互竞争
- 把桌面端的多列布局硬塞进手机
- 过小的正文字号或过紧的行高
- 用装饰性渐变取代编辑层级

交互：
- 链接使用克制的过渡效果，通过下划线或颜色变化表达
- 展开评论或详情时保留原有的阅读位置
- 触屏设备上的操作区域至少保持 44px 高

配色角色：
- 纸色：#fffdf8
- 墨色：#24211f
- 行动色：#e97b61
- 辅助强调色：#c5d8c1, #e9d7a9, #d7c4e8

绝对禁止：

- 不要使用过多强调色破坏编辑节奏
- 不要让标题、按钮和标签争夺同一视觉焦点
- 不要用大面积渐变替代内容层级
- 不要在手机端强行塞入桌面多列布局
- 不要让正文小于 15px 或行高过紧

必须遵守：

- 使用有性格的衬线标题与清晰的无衬线正文搭配
- 采用暖白纸张背景和细线分割内容层级
- 移动端使用单列流、横向专题卡和底部导航
- 使用珊瑚色作为唯一强行动色
- 让评论、作者和发布时间成为内容旁注
- 为长内容提供清晰的阅读进度和折叠层级
```

## 全局 CSS

```css
:root { --editorial-paper: #fffdf8; --editorial-ink: #24211f; --editorial-coral: #e97b61; --editorial-line: rgba(36,33,31,0.16); }
.editorial-reading { text-wrap: balance; }
.editorial-bottom-nav { padding-bottom: max(0.75rem, env(safe-area-inset-bottom)); border-top: 1px solid var(--editorial-line); }
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } }
```

## 组件示例

### Button

Button component in this style.

```jsx
<button className="px-5 py-3 rounded-full bg-[#e97b61] text-white font-medium hover:bg-[#d9644e] active:scale-[0.98] transition-colors">Read the story</button>
```

### Card

Card component in this style.

```jsx
<article className="bg-[#fffdf8] border-y border-[#24211f]/15 py-5"><p className="text-xs uppercase tracking-[0.18em] text-[#e97b61] mb-3">Field note · 06 min</p><h3 className="font-serif text-2xl text-[#24211f] mb-2">The quiet power of a good palette</h3><p className="text-sm leading-7 text-[#24211f]/65">A modular story card designed for reading, saving, and returning later.</p></article>
```

### Input

Input component in this style.

```jsx
<input className="w-full bg-[#fffdf8] border-b border-[#24211f]/25 px-1 py-3 text-[#24211f] placeholder:text-[#24211f]/45 focus:outline-none focus:border-[#e97b61]" placeholder="Search the archive" />
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#24211f]",
    "radius": "rounded-md",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "hover:shadow-md",
    "focus": "focus:shadow-md"
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "hoverOpacity": "hover:opacity-90",
    "active": "active:scale-[0.98]"
  },
  "typography": {
    "heading": "font-semibold tracking-tight",
    "body": "font-sans",
    "sizes": {
      "hero": "text-4xl md:text-6xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-10 md:py-20",
    "container": "px-4 md:px-8",
    "card": "p-5 md:p-6",
    "gap": {
      "sm": "gap-2 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#fffdf8]",
      "secondary": "bg-[#24211f]",
      "accent": [
        "bg-[#e97b61]",
        "bg-[#c5d8c1]",
        "bg-[#e9d7a9]",
        "bg-[#d7c4e8]"
      ]
    },
    "text": {
      "primary": "text-[#24211f]",
      "secondary": "text-[#e97b61]",
      "muted": "text-zinc-500"
    },
    "button": {
      "primary": "bg-[#24211f] text-white",
      "secondary": "bg-[#fffdf8] text-[#24211f]",
      "danger": "bg-red-500 text-white"
    }
  },
  "forbidden": {
    "classes": [],
    "patterns": [],
    "reasons": {}
  },
  "required": {
    "button": [
      "rounded-lg",
      "border",
      "font-medium"
    ],
    "card": [
      "rounded-lg",
      "border",
      "bg-[#fffdf8]"
    ],
    "input": [
      "rounded-lg",
      "border",
      "bg-[#fffdf8]",
      "focus:outline-none",
      "focus:border-[#24211f]",
      "focus:ring-1",
      "focus:ring-[#24211f]/30"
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
    "description": "Mobile Editorial style button",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "rounded-lg",
        "border border-[#24211f]",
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
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-7 py-3.5 text-lg"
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
          "bg-[#24211f] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#fffdf8] text-[#24211f]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-[#24211f]"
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
        "hover:opacity-90"
      ],
      "active": [
        "active:scale-[0.97]"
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
    "description": "Mobile Editorial style card",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fffdf8]",
        "border border-[#24211f]/20",
        "rounded-lg",
        "overflow-hidden",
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
        "classes": [
          "shadow-md"
        ]
      },
      "outlined": {
        "id": "outlined",
        "label": "Outlined",
        "labelZh": "描边",
        "classes": [
          "border-[#24211f]/40"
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
        "default": "Card content goes here.",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-lg"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Mobile Editorial style input",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#fffdf8]",
        "border border-[#24211f]/30",
        "rounded-lg",
        "text-[#24211f]",
        "font-normal",
        "placeholder:text-[#24211f]/40",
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
            "classes": "px-3 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2.5 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3.5 text-lg"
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
        "focus:border-[#24211f]",
        "focus:ring-1 focus:ring-[#24211f]/30"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

