# 视差滚动 (Parallax Sections)

**Slug**: `parallax-sections`
**分类**: 
**类型**: layout
**标签**: 
**关键词**: 视差, 滚动, 深度, 层次, 沉浸, 固定背景, 全屏, modern, contemporary, sleek

---

## 简介

通过固定背景和滚动内容创造深度视差效果的沉浸式布局，每个全屏区块都有独立的背景层，适合品牌故事、产品展示和沉浸式体验页面。

## 设计理念

Parallax Sections 通过背景与前景的差速滚动创造深度感，让用户在滚动中体验层次分明的视觉旅程。

核心理念：
- 深度层次：背景固定，内容滚动，创造三维空间感
- 沉浸体验：每个区块独立成景，像翻阅画册
- 节奏控制：通过全屏区块控制用户的浏览节奏
- 视觉焦点：每个区块突出一个主要信息点

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#1e3a5f`
- **次色 (Secondary)**: `#f8fafc`
- **强调色 (Accent)**:
  - Accent 1: `#3b82f6`
  - Accent 2: `#93c5fd`
  - Accent 3: `#0ea5e9`
  - Accent 4: `#c559f0`

## ✅ 应该做的 (Do's)

- 使用 bg-fixed 创造固定背景视差效果
- 每个区块使用 min-h-screen 全屏高度
- 内容区使用半透明背景 bg-white/90 增强可读性
- 使用 sticky top-0 创造粘性滚动效果
- 背景图片使用 bg-cover bg-center 保证比例
- 过渡区块使用渐变或模糊效果
- 交互优先通过透明度和 blur 变化表达景深，避免大位移动画引发眩晕
- 卡片可加入缓慢扫光层（Glass Glare）增强镜头反光感
- 统一使用较长缓动 duration-500/700 营造电影式叙事节奏

## ❌ 不应该做的 (Don'ts)

- 禁止背景图片和内容对比度不足
- 禁止区块高度不一致破坏节奏
- 禁止过多视差层级造成性能问题
- 禁止忽略移动端的视差降级处理
- 禁止内容过于密集破坏焦点
- 禁止卡片 hover 大幅上下跳动（背景已有位移，前景应克制）
- 禁止短促急促动画（会破坏沉浸叙事）

## AI 开发规则

```
你是 Parallax Sections 布局专家。生成代码必须遵守：

## 绝对禁止

- 禁止背景图片和内容对比度不足
- 禁止区块高度不一致破坏节奏
- 禁止过多视差层级造成性能问题
- 禁止忽略移动端的视差降级处理
- 禁止内容过于密集破坏焦点
- 禁止卡片 hover 大幅上下跳动（背景已有位移，前景应克制）
- 禁止短促急促动画（会破坏沉浸叙事）

## 必须遵守

- 使用 bg-fixed 创造固定背景视差效果
- 每个区块使用 min-h-screen 全屏高度
- 内容区使用半透明背景 bg-white/90 增强可读性
- 使用 sticky top-0 创造粘性滚动效果
- 背景图片使用 bg-cover bg-center 保证比例
- 过渡区块使用渐变或模糊效果
- 交互优先通过透明度和 blur 变化表达景深，避免大位移动画引发眩晕
- 卡片可加入缓慢扫光层（Glass Glare）增强镜头反光感
- 统一使用较长缓动 duration-500/700 营造电影式叙事节奏

## 布局规则
- 每个区块使用 min-h-screen 全屏高度
- 背景使用 bg-fixed bg-cover bg-center
- 内容使用半透明背景（场景可选 bg-white/90 或 bg-black/40）并配合 backdrop-blur
- 导航使用 fixed + backdrop-blur-lg

## Animation & Interaction Rules
- Decoupled Depth: 前景卡片避免大幅 Y 轴浮动，优先用透明度与 blur 强化景深反馈。
- Glass Glare: 可使用渐变扫光层在 hover 时缓慢浮现，模拟镜头反光。
- Cinematic Slowness: 交互节奏使用 duration-500 到 700，保持叙事连贯和沉浸感。
- Immersive Focus: active 反馈优先背景明暗变化，避免明显缩放破坏排版稳定。

## Layout & Spacing
- Section padding: py-16 md:py-24
- Card padding: p-6 md:p-8
- Gap between cards: gap-6 md:gap-8
- Max content width: max-w-6xl mx-auto

## Responsive Design
- Mobile-first approach with Tailwind breakpoints
- Stack elements vertically on mobile (flex-col), row on desktop (md:flex-row)
- Reduce font sizes on mobile: text-3xl md:text-5xl for headings
- Touch-friendly targets: min 44px for interactive elements

## Self-Check Verification
After generating code, verify:
1. All interactive elements have hover/focus/active states
2. Color contrast meets WCAG 2.1 AA (4.5:1 for text)
3. Layout is responsive across breakpoints
4. Typography hierarchy is clear (h1 > h2 > h3 > body)
5. Spacing is consistent using the defined scale
6. All animations respect prefers-reduced-motion
```

## 全局 CSS

```css
/* Parallax Sections 全局样式 */
.parallax-sections {
  --ps-primary: #1e3a5f;
  --ps-light: #93c5fd;
  --ps-accent: #3b82f6;
}

.parallax-section {
  background-attachment: fixed;
  background-size: cover;
  background-position: center;
}
@keyframes parallax-sections-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes parallax-sections-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.parallax-sections-card {
  position: relative;
  overflow: hidden;
}

.parallax-sections-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(30, 58, 95, 0.05), transparent);
  pointer-events: none;
}

.parallax-sections-card:hover::before {
  opacity: 1;
}

.parallax-sections-gradient {
  background: linear-gradient(135deg, #1e3a5f, #3b82f6);
}

.parallax-sections-gradient-text {
  background: linear-gradient(135deg, #1e3a5f, #3b82f6);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.parallax-sections-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(30, 58, 95, 0.08);
}

.parallax-sections-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.parallax-sections-animate-in {
  animation: parallax-sections-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 按钮

带模糊背景的沉浸式按钮，强调玻璃态光学变化

```jsx
<button className="
  px-10 py-4
  bg-white/10 backdrop-blur-md
  text-white
  uppercase tracking-widest
  rounded-full
  font-medium
  border border-white/20
  hover:bg-white/30 hover:border-white/50
  hover:shadow-[0_0_30px_rgba(255,255,255,0.2)]
  active:bg-white/5
  transition-all duration-500 ease-out
">
  Explore Story
</button>
```

### 内容卡片

半透明背景内容卡片，强调景深与玻璃反光层

```jsx
<div className="
  group relative p-10 md:p-14
  bg-black/40 backdrop-blur-md
  rounded-2xl
  border border-white/10
  hover:bg-black/60 hover:border-white/30 hover:backdrop-blur-xl
  transition-all duration-700 ease-out
  max-w-2xl
  overflow-hidden
">
  <div className="absolute inset-0 bg-gradient-to-br from-white/10 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-700 pointer-events-none" />
  <h3 className="text-4xl font-light text-white mb-6 tracking-wide group-hover:drop-shadow-[0_0_10px_rgba(255,255,255,0.4)] transition-all duration-500">The Parallax View</h3>
  <p className="text-white/70 leading-relaxed text-lg font-light group-hover:text-white/90 transition-colors duration-500">
    Scroll to reveal layered storytelling. Foreground stays calm while background depth keeps moving.
  </p>
</div>
```

### 输入框

模糊背景的输入框

```jsx
<input
  type="email"
  className="
    w-full px-6 py-4
    bg-white/20 backdrop-blur-md
    text-white placeholder-white/60
    rounded-full
    border border-white/30
    focus:border-white/60 focus:outline-none
    transition-colors
  "
  placeholder="Enter your email"
/>
```

### 浮动导航

透明模糊背景的固定导航

```jsx
<nav className="
  fixed top-0 left-0 right-0 z-50
  px-8 py-4
  bg-white/10 backdrop-blur-lg
  border-b border-white/10
">
  <div className="flex items-center justify-between max-w-7xl mx-auto">
    <span className="text-xl font-bold text-white">PARALLAX</span>
    <div className="flex gap-8">
      <a href="#" className="text-white/80 hover:text-white transition-colors">Story</a>
      <a href="#" className="text-white/80 hover:text-white transition-colors">Features</a>
      <a href="#" className="text-white/80 hover:text-white transition-colors">Contact</a>
    </div>
  </div>
</nav>
```

### 视差 Hero

全屏固定背景的主视觉

```jsx
<div className="
  relative
  min-h-screen
  bg-fixed bg-cover bg-center
  flex flex-col items-center justify-center
" style={{ backgroundImage: 'url(/images/parallax-hero.jpg)' }}>
  <div className="absolute inset-0 bg-gradient-to-b from-[#1e3a5f]/80 via-[#1e3a5f]/40 to-transparent" />
  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-bold text-white mb-6">
      Immersive<br/>Experience
    </h1>
    <p className="text-xl text-white/80 mb-8 max-w-xl mx-auto">
      Scroll down to explore the depth of parallax
    </p>
    <div className="animate-bounce mt-12">
      <svg className="w-8 h-8 text-white mx-auto" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M19 14l-7 7m0 0l-7-7m7 7V3" />
      </svg>
    </div>
  </div>
</div>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-white/20",
    "radius": "rounded-2xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-lg",
    "md": "shadow-xl",
    "lg": "shadow-2xl",
    "none": "shadow-none",
    "hover": "hover:shadow-2xl",
    "focus": "focus:shadow-xl",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:scale-95",
    "hoverOpacity": "hover:opacity-100"
  },
  "typography": {
    "heading": "font-bold tracking-tight",
    "body": "font-sans leading-relaxed",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-6xl md:text-8xl",
      "h1": "text-5xl md:text-7xl",
      "h2": "text-4xl md:text-5xl",
      "h3": "text-2xl md:text-3xl",
      "body": "text-lg md:text-xl",
      "small": "text-sm"
    }
  },
  "spacing": {
    "section": "py-0",
    "container": "px-6 md:px-12",
    "card": "p-8 md:p-12",
    "gap": {
      "sm": "gap-4",
      "md": "gap-8",
      "lg": "gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#1e3a5f]",
      "secondary": "bg-white/90",
      "accent": [
        "bg-[#3b82f6]",
        "bg-[#93c5fd]",
        "bg-[#0ea5e9]"
      ]
    },
    "text": {
      "primary": "text-white",
      "secondary": "text-[#1e3a5f]",
      "muted": "text-white/60"
    },
    "button": {
      "primary": "bg-white/20 backdrop-blur-md text-white border border-white/30",
      "secondary": "bg-[#1e3a5f] text-white",
      "danger": "bg-red-500/80 backdrop-blur-md text-white"
    }
  },
  "forbidden": {
    "classes": [
      "bg-scroll",
      "rounded-none",
      "shadow-none"
    ],
    "patterns": [
      "^bg-scroll"
    ],
    "reasons": {
      "bg-scroll": "Parallax Sections requires fixed backgrounds for depth effect"
    }
  },
  "required": {
    "button": [
      "backdrop-blur-md",
      "rounded-full"
    ],
    "card": [
      "backdrop-blur-sm",
      "rounded-2xl"
    ],
    "input": [
      "backdrop-blur-md",
      "rounded-full"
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
    "description": "Floating button with blur background for parallax sections",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "rounded-full",
        "backdrop-blur-md",
        "transition-all duration-300"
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
            "classes": "px-6 py-3 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-8 py-4 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-10 py-5 text-lg"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "glass": {
        "id": "glass",
        "label": "Glass",
        "labelZh": "玻璃",
        "classes": [
          "bg-white/20 text-white",
          "border border-white/30",
          "hover:bg-white/30"
        ]
      },
      "solid": {
        "id": "solid",
        "label": "Solid",
        "labelZh": "实心",
        "classes": [
          "bg-white text-[#1e3a5f]",
          "hover:bg-white/90"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "轮廓",
        "classes": [
          "bg-transparent text-white",
          "border-2 border-white",
          "hover:bg-white/10"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "Explore More",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:scale-105"
      ],
      "active": [
        "active:scale-95"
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
    "description": "Semi-transparent content card with blur effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "backdrop-blur-sm",
        "rounded-2xl",
        "shadow-xl",
        "transition-all duration-300"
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
            "classes": "p-6 md:p-8"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-8 md:p-12"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-10 md:p-16"
          }
        ],
        "default": "md"
      },
      {
        "id": "width",
        "label": "Width",
        "labelZh": "宽度",
        "type": "select",
        "options": [
          {
            "value": "sm",
            "label": "Small",
            "labelZh": "小",
            "classes": "max-w-md"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "max-w-2xl"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "max-w-4xl"
          },
          {
            "value": "full",
            "label": "Full",
            "labelZh": "全宽",
            "classes": "w-full"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "light": {
        "id": "light",
        "label": "Light",
        "labelZh": "浅色",
        "classes": [
          "bg-white/90 text-[#1e3a5f]"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#1e3a5f]/90 text-white"
        ]
      },
      "glass": {
        "id": "glass",
        "label": "Glass",
        "labelZh": "玻璃",
        "classes": [
          "bg-white/20 text-white border border-white/20"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Section Title",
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
    "states": {
      "hover": [
        "hover:shadow-2xl"
      ],
      "active": [],
      "disabled": [
        "opacity-50"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Glass input for immersive parallax sections",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white/20",
        "backdrop-blur-md",
        "text-white",
        "placeholder:text-white/60",
        "rounded-full",
        "border border-white/30",
        "focus:outline-none",
        "focus:border-white/60",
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
            "classes": "px-4 py-3 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-4 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-5 text-lg"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "glass": {
        "id": "glass",
        "label": "Glass",
        "labelZh": "玻璃",
        "classes": []
      },
      "solid": {
        "id": "solid",
        "label": "Solid",
        "labelZh": "实心",
        "classes": [
          "bg-white text-[#1e3a5f] placeholder:text-slate-400",
          "border-white/0"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#1e3a5f]/80 text-white",
          "border-white/10"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Enter your email",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:ring-2 focus:ring-white/20"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "section": {
    "id": "section",
    "name": "Parallax Section",
    "nameZh": "视差区块",
    "description": "Full-screen section with fixed background for parallax effect",
    "skeleton": {
      "element": "section",
      "baseClasses": [
        "relative",
        "min-h-screen",
        "bg-fixed bg-cover bg-center",
        "flex items-center justify-center"
      ]
    },
    "parameters": [
      {
        "id": "overlay",
        "label": "Overlay",
        "labelZh": "遮罩",
        "type": "select",
        "options": [
          {
            "value": "none",
            "label": "None",
            "labelZh": "无",
            "classes": ""
          },
          {
            "value": "light",
            "label": "Light",
            "labelZh": "浅",
            "classes": "has-overlay-light"
          },
          {
            "value": "dark",
            "label": "Dark",
            "labelZh": "深",
            "classes": "has-overlay-dark"
          },
          {
            "value": "gradient",
            "label": "Gradient",
            "labelZh": "渐变",
            "classes": "has-overlay-gradient"
          }
        ],
        "default": "dark"
      },
      {
        "id": "contentAlign",
        "label": "Content Alignment",
        "labelZh": "内容对齐",
        "type": "select",
        "options": [
          {
            "value": "center",
            "label": "Center",
            "labelZh": "居中",
            "classes": "items-center justify-center"
          },
          {
            "value": "start",
            "label": "Start",
            "labelZh": "顶部",
            "classes": "items-start justify-center pt-32"
          },
          {
            "value": "end",
            "label": "End",
            "labelZh": "底部",
            "classes": "items-end justify-center pb-32"
          }
        ],
        "default": "center"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "sticky": {
        "id": "sticky",
        "label": "Sticky",
        "labelZh": "粘性",
        "classes": [
          "sticky top-0"
        ]
      }
    },
    "slots": [
      {
        "id": "background",
        "label": "Background Image",
        "labelZh": "背景图片",
        "required": true,
        "type": "text"
      },
      {
        "id": "content",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "type": "element"
      }
    ],
    "states": {
      "hover": [],
      "active": [],
      "disabled": []
    }
  },
  "nav": {
    "id": "nav",
    "name": "Navigation",
    "nameZh": "导航",
    "description": "Fixed floating navigation with blur background",
    "skeleton": {
      "element": "nav",
      "baseClasses": [
        "fixed top-0 left-0 right-0 z-50",
        "px-8",
        "backdrop-blur-lg",
        "border-b border-white/10"
      ]
    },
    "parameters": [
      {
        "id": "density",
        "label": "Density",
        "labelZh": "密度",
        "type": "select",
        "options": [
          {
            "value": "compact",
            "label": "Compact",
            "labelZh": "紧凑",
            "classes": "py-3"
          },
          {
            "value": "comfortable",
            "label": "Comfortable",
            "labelZh": "舒适",
            "classes": "py-4"
          },
          {
            "value": "spacious",
            "label": "Spacious",
            "labelZh": "宽松",
            "classes": "py-6"
          }
        ],
        "default": "comfortable"
      }
    ],
    "variants": {
      "glass": {
        "id": "glass",
        "label": "Glass",
        "labelZh": "玻璃",
        "classes": [
          "bg-white/10 text-white"
        ]
      },
      "solid": {
        "id": "solid",
        "label": "Solid",
        "labelZh": "实心",
        "classes": [
          "bg-[#1e3a5f] text-white"
        ]
      }
    },
    "slots": [
      {
        "id": "logo",
        "label": "Logo",
        "labelZh": "标志",
        "required": true,
        "type": "text"
      },
      {
        "id": "links",
        "label": "Links",
        "labelZh": "链接",
        "required": true,
        "type": "element"
      }
    ],
    "states": {
      "hover": [],
      "active": [],
      "disabled": []
    }
  },
  "divider": {
    "id": "divider",
    "name": "Transition Divider",
    "nameZh": "过渡分隔",
    "description": "Gradient divider between parallax sections",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "flex items-center justify-center"
      ]
    },
    "parameters": [
      {
        "id": "height",
        "label": "Height",
        "labelZh": "高度",
        "type": "select",
        "options": [
          {
            "value": "sm",
            "label": "Small",
            "labelZh": "小",
            "classes": "h-32"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "h-64"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "h-96"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "gradient": {
        "id": "gradient",
        "label": "Gradient",
        "labelZh": "渐变",
        "classes": [
          "bg-gradient-to-b from-[#1e3a5f] via-[#3b82f6] to-[#93c5fd]"
        ]
      },
      "solid": {
        "id": "solid",
        "label": "Solid",
        "labelZh": "纯色",
        "classes": [
          "bg-[#1e3a5f]"
        ]
      },
      "fade": {
        "id": "fade",
        "label": "Fade",
        "labelZh": "淡出",
        "classes": [
          "bg-gradient-to-b from-transparent via-[#1e3a5f]/50 to-[#1e3a5f]"
        ]
      }
    },
    "slots": [
      {
        "id": "text",
        "label": "Text",
        "labelZh": "文字",
        "required": false,
        "type": "text"
      }
    ],
    "states": {
      "hover": [],
      "active": [],
      "disabled": []
    }
  }
}
```

## 示例提示词

### SaaS 着陆页

生成 视差滚动风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Parallax Sections style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 视差滚动风格的作品集页面

```
Create a portfolio showcase page using Parallax Sections style with project grid, about section, contact form, and consistent visual language.
```

