# 清爽电商 (Shopify Clean)

**Slug**: `shopify-clean`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 电商, 独立站, 产品展示, 购物车, DTC, Shopify, modern, contemporary, sleek, 现代

---

## 简介

面向独立电商站的干净现代风格，以产品为核心，清晰的价格层级和流畅的购物转化路径。

## 设计理念

Shopify Clean 是一种以转化为导向的电商设计语言。

核心理念：
- 产品优先：所有设计决策围绕产品展示和购买转化
- 信任感建设：通过一致的间距、清晰的层级和专业排版建立可信度
- 摩擦最小化：按钮明确、流程简短、信息层次清晰
- 留白即呼吸：给产品图片足够空间，不拥挤不杂乱

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#ffffff`
- **次色 (Secondary)**: `#f7f7f8`
- **强调色 (Accent)**:
  - Accent 1: `#008060`
  - Accent 2: `#1a1a1a`
  - Accent 3: `#e3e3e3`
  - Accent 4: `#ffd700`

## ✅ 应该做的 (Do's)

- 使用纯白背景 bg-white 或极浅灰 bg-[#f7f7f8] 作为底色
- 主按钮使用品牌绿 bg-[#008060] text-white rounded-lg
- 产品卡片使用 border border-[#e3e3e3] hover:shadow-md 过渡
- 价格使用 text-lg font-semibold text-[#1a1a1a] 加粗突出
- 划线价使用 line-through text-muted text-sm
- 图片容器统一 aspect-square 或 aspect-[3/4] 保持网格整齐
- 信任标识（免运费、退换保障）使用小图标 + text-xs 组合
- CTA 按钮始终 full-width 在移动端

## ❌ 不应该做的 (Don'ts)

- 禁止使用深色背景作为主色调（影响产品图真实色彩还原）
- 禁止在产品列表页使用大面积装饰性元素
- 禁止价格信息使用低对比度颜色
- 禁止 CTA 按钮使用低饱和度颜色
- 禁止产品图片使用滤镜或色彩叠加

## AI 开发规则

```
你是 Shopify Clean 电商设计专家。

## 绝对禁止

- 禁止使用深色背景作为主色调（影响产品图真实色彩还原）
- 禁止在产品列表页使用大面积装饰性元素
- 禁止价格信息使用低对比度颜色
- 禁止 CTA 按钮使用低饱和度颜色
- 禁止产品图片使用滤镜或色彩叠加

## 必须遵守

- 使用纯白背景 bg-white 或极浅灰 bg-[#f7f7f8] 作为底色
- 主按钮使用品牌绿 bg-[#008060] text-white rounded-lg
- 产品卡片使用 border border-[#e3e3e3] hover:shadow-md 过渡
- 价格使用 text-lg font-semibold text-[#1a1a1a] 加粗突出
- 划线价使用 line-through text-muted text-sm
- 图片容器统一 aspect-square 或 aspect-[3/4] 保持网格整齐
- 信任标识（免运费、退换保障）使用小图标 + text-xs 组合
- CTA 按钮始终 full-width 在移动端

## 绝对规则
- 产品图片绝不添加滤镜或颜色叠层
- CTA 按钮必须使用 #008060（品牌绿）或 #1a1a1a（深色）
- 产品网格必须保持统一的图片比例（正方形或 3:4）
- 产品卡片中的价格必须始终是视觉上最突出的文字
- 移动端 CTA 按钮必须占满宽度

## 响应式布局
- 移动端：单列产品网格，底部粘性定位 CTA
- 平板：2 列网格
- 桌面：3-4 列网格，带侧边筛选栏

## 布局与间距
- 区块内边距：py-16 md:py-24
- 卡片内边距：p-6 md:p-8
- 卡片间距：gap-6 md:gap-8
- 内容最大宽度：max-w-6xl mx-auto

## 响应式设计
- 采用移动优先方式，并使用 Tailwind 断点
- 元素在移动端纵向排列（flex-col），在桌面端横向排列（md:flex-row）
- 移动端缩小标题字号：text-3xl md:text-5xl
- 交互目标应适合触控，最小尺寸为 44px

## 生成后自检
生成代码后，检查以下事项：
1. 所有可交互元素都有 hover/focus/active 状态
2. 颜色对比度符合 WCAG 2.1 AA（文字对比度为 4.5:1）
3. 布局能适配不同断点
4. 字体层级清楚（h1 > h2 > h3 > body）
5. 间距统一遵循既定尺度
6. 所有动画都遵循 prefers-reduced-motion
```

## 全局 CSS

```css
.shopify-clean-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.25rem 0.5rem;
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-radius: 9999px;
}
.shopify-clean-badge--sale {
  background: #fef3c7;
  color: #92400e;
}
.shopify-clean-badge--new {
  background: #d1fae5;
  color: #065f46;
}
@keyframes shopify-clean-fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes shopify-clean-pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.shopify-clean-card {
  position: relative;
  overflow: hidden;
}

.shopify-clean-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.05), transparent);
  pointer-events: none;
}

.shopify-clean-card:hover::before {
  opacity: 1;
}

.shopify-clean-gradient {
  background: linear-gradient(135deg, #ffffff, #008060);
}

.shopify-clean-gradient-text {
  background: linear-gradient(135deg, #ffffff, #008060);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.shopify-clean-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(255, 255, 255, 0.08);
}

.shopify-clean-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.shopify-clean-animate-in {
  animation: shopify-clean-fade-in 0.5s ease-out both;
}
```

## 组件示例

### 购买按钮

电商主操作按钮，突出品牌色与可点击性

```jsx
<button className="w-full px-6 py-3 bg-[#008060] text-white text-sm font-medium rounded-lg hover:bg-[#006e52] active:bg-[#005c45] transition-colors duration-200">Add to Cart</button>
```

### 产品卡片

产品展示卡片，包含图片、标题、价格

```jsx
<div className="group border border-[#e3e3e3] rounded-lg overflow-hidden bg-white hover:shadow-md transition-shadow duration-200">
  <div className="aspect-square bg-[#f7f7f8] overflow-hidden">
    <div className="w-full h-full bg-[#f0f0f0] group-hover:scale-105 transition-transform duration-300" />
  </div>
  <div className="p-4">
    <p className="text-sm text-[#6b7280] mb-1">Brand Name</p>
    <h3 className="text-base font-medium text-[#1a1a1a] mb-2">Product Title</h3>
    <div className="flex items-baseline gap-2">
      <span className="text-lg font-semibold text-[#1a1a1a]">$49.00</span>
      <span className="text-sm text-[#9ca3af] line-through">$65.00</span>
    </div>
  </div>
</div>
```

### 搜索框

产品搜索输入框

```jsx
<input type="text" placeholder="Search products..." className="w-full px-4 py-3 border border-[#e3e3e3] rounded-lg text-sm text-[#1a1a1a] placeholder:text-[#9ca3af] focus:outline-none focus:ring-2 focus:ring-[#008060]/20 focus:border-[#008060] transition-colors bg-white" />
```

### 商店导航

电商顶部导航栏

```jsx
<nav className="flex items-center justify-between px-6 py-4 bg-white border-b border-[#e3e3e3]">
  <span className="text-lg font-semibold tracking-tight text-[#1a1a1a]">STORE</span>
  <div className="flex items-center gap-6 text-sm text-[#6b7280]">
    <span className="hover:text-[#1a1a1a] transition-colors cursor-pointer">Shop</span>
    <span className="hover:text-[#1a1a1a] transition-colors cursor-pointer">Collections</span>
    <span className="hover:text-[#1a1a1a] transition-colors cursor-pointer">About</span>
  </div>
</nav>
```

### 促销横幅

首页促销区域

```jsx
<section className="bg-[#f7f7f8] px-6 py-16 text-center">
  <p className="text-xs tracking-[0.2em] uppercase text-[#008060] mb-3">New Arrival</p>
  <h1 className="text-4xl font-semibold text-[#1a1a1a] mb-4">Spring Collection</h1>
  <p className="text-[#6b7280] mb-6 max-w-md mx-auto">Discover our latest curated pieces for the season.</p>
  <button className="px-8 py-3 bg-[#1a1a1a] text-white text-sm rounded-lg hover:bg-[#333] transition-colors">Shop Now</button>
</section>
```

### 商店页脚

电商页脚，包含链接和支付图标占位

```jsx
<footer className="bg-[#1a1a1a] text-white px-6 py-12">
  <div className="max-w-5xl mx-auto grid grid-cols-3 gap-8 text-sm">
    <div>
      <p className="font-medium mb-3">Shop</p>
      <div className="space-y-2 text-[#9ca3af]">
        <p>All Products</p><p>New Arrivals</p><p>Sale</p>
      </div>
    </div>
    <div>
      <p className="font-medium mb-3">Support</p>
      <div className="space-y-2 text-[#9ca3af]">
        <p>Contact</p><p>Shipping</p><p>Returns</p>
      </div>
    </div>
    <div>
      <p className="font-medium mb-3">Company</p>
      <div className="space-y-2 text-[#9ca3af]">
        <p>About</p><p>Blog</p><p>Careers</p>
      </div>
    </div>
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#e3e3e3]",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "shadow-md",
    "focus": "ring-2 ring-[#008060]/20",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-all duration-200",
    "active": "active:scale-95",
    "hoverScale": "hover:shadow-md"
  },
  "typography": {
    "heading": "font-semibold tracking-tight",
    "body": "font-normal",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-5xl lg:text-6xl",
      "h1": "text-3xl md:text-4xl",
      "h2": "text-2xl md:text-3xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-12 md:py-16 lg:py-20",
    "container": "px-4 md:px-6 lg:px-8",
    "card": "p-4",
    "gap": {
      "sm": "gap-4",
      "md": "gap-6",
      "lg": "gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-white",
      "secondary": "bg-[#f7f7f8]",
      "accent": [
        "bg-[#008060]",
        "bg-[#1a1a1a]"
      ]
    },
    "text": {
      "primary": "text-[#1a1a1a]",
      "secondary": "text-[#6b7280]",
      "muted": "text-[#9ca3af]"
    },
    "button": {
      "primary": "bg-[#008060] text-white hover:bg-[#006e52]",
      "secondary": "bg-white text-[#1a1a1a] border border-[#e3e3e3]",
      "danger": "bg-red-600 text-white hover:bg-red-700"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-2xl",
      "shadow-2xl",
      "bg-gradient-to-r",
      "border-4"
    ],
    "patterns": [
      "^shadow-2xl",
      "^bg-gradient-",
      "^border-[48]",
      "^rounded-(2xl|3xl|full)"
    ],
    "reasons": {
      "rounded-2xl": "Shopify Clean uses rounded-lg maximum on cards",
      "shadow-2xl": "Shadows should be subtle (shadow-sm to shadow-md)",
      "bg-gradient-to-r": "Use solid colors for clean product display"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-medium",
      "transition-colors",
      "duration-200"
    ],
    "card": [
      "bg-white",
      "rounded-lg",
      "border",
      "border-[#e3e3e3]"
    ],
    "input": [
      "border",
      "border-[#e3e3e3]",
      "rounded-lg",
      "focus:ring-2",
      "focus:ring-[#008060]/20",
      "focus:border-[#008060]"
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
    "description": "E-commerce CTA button with brand green and clear affordance",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-medium",
        "rounded-lg",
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
            "classes": "px-4 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-6 py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-8 py-3.5 text-base md:text-lg"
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
          "bg-[#008060] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-white text-[#1a1a1a]",
          "border border-[#e3e3e3]"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "深色",
        "classes": [
          "bg-[#1a1a1a] text-white"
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
        "default": "Add to Cart",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#006e52]"
      ],
      "active": [
        "active:bg-[#005c45]"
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
    "description": "Product card with image area, title, and pricing",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "rounded-lg",
        "border border-[#e3e3e3]",
        "overflow-hidden",
        "transition-shadow duration-200"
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
            "classes": "p-5 md:p-6"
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
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "elevated": {
        "id": "elevated",
        "label": "Elevated",
        "labelZh": "悬浮",
        "classes": [
          "shadow-sm border-transparent"
        ]
      },
      "minimal": {
        "id": "minimal",
        "label": "Minimal",
        "labelZh": "极简",
        "classes": [
          "border-transparent shadow-none"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Product Title",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Product details",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-md"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Search or form input with green focus ring",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-white",
        "rounded-lg",
        "border border-[#e3e3e3]",
        "text-[#1a1a1a]",
        "placeholder:text-[#9ca3af]",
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
            "classes": "px-3 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3.5 text-base md:text-lg"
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
      "filled": {
        "id": "filled",
        "label": "Filled",
        "labelZh": "填充",
        "classes": [
          "bg-[#f7f7f8] border-[#e3e3e3]"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Search products...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:ring-2 focus:ring-[#008060]/20",
        "focus:border-[#008060]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed bg-[#f7f7f8]"
      ]
    }
  }
}
```

## 示例提示词

### 独立电商首页

包含促销横幅、产品网格、信任标识的电商首页

```
Build a Shopify-style e-commerce homepage with hero banner promoting a new collection, 8-product grid with hover effects, trust badges (free shipping, 30-day returns), and newsletter signup.
```

### SaaS 着陆页

生成 清爽电商风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Shopify Clean style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 清爽电商风格的作品集页面

```
Create a portfolio showcase page using Shopify Clean style with project grid, about section, contact form, and consistent visual language.
```

