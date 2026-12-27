# 涂鸦街头 (Graffiti Street)

**Slug**: `graffiti-street`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 涂鸦, 街头, 喷漆, 撞色, 都市, 反叛, 标签, expressive, bold, vibrant

---

## 简介

街头涂鸦艺术风格，喷漆质感、大胆的撞色、手写体标签、砖墙背景。都市文化与反叛精神的视觉表达。

## 设计理念

涂鸦街头（Graffiti Street）风格源自20世纪60年代纽约地铁和费城街头的涂鸦文化，是嘻哈文化四大元素之一。从早期的简单"tag"签名到后来的"wildstyle"和"piece"（masterpiece），涂鸦始终是城市青年自我表达和反叛精神的象征。

在数字设计中，涂鸦风格通过以下方式重现街头的原始能量：深灰/近黑 #1c1c1e 模拟沥青路面和砖墙底色；喷漆红 #ff2d55 和霓虹青 #00e5ff 是标志性的高饱和度撞色；粗犷的大写字母和倾斜文字模拟喷漆书写的随性。

核心理念：
- 喷漆质感：text-shadow 和 drop-shadow 模拟喷漆扩散的毛边效果
- 大胆撞色：红、青、黄、紫、橙五色高饱和度对撞，拒绝和谐，追求冲击
- 手写标签：倾斜文字 -rotate-[N deg]、大写粗体、不规则间距模拟手喷标签
- 砖墙背景：深灰底色配合微妙的网格纹理暗示砖墙或混凝土墙面

涂鸦风格适合音乐厂牌网站、街头服饰品牌、滑板文化社区、独立音乐人主页等需要表达都市反叛精神和青年文化认同的场景。

关键原则：涂鸦从不对齐，从不温和，从不请求许可。每一个元素都应该有"直接喷上去"的即兴感和力量感。

## 配色方案

- **主色 (Primary)**: `#ff2d55`
- **次色 (Secondary)**: `#1c1c1e`
- **强调色 (Accent)**:
  - Accent 1: `#00e5ff`
  - Accent 2: `#ffea00`
  - Accent 3: `#b620e0`
  - Accent 4: `#ff6d00`

## ✅ 应该做的 (Do's)

- 使用深灰/近黑 bg-[#1c1c1e] 作为主背景模拟砖墙/沥青
- 使用高饱和度撞色：text-[#ff2d55], text-[#00e5ff], text-[#ffea00], text-[#b620e0]
- 文字使用 font-black uppercase 并添加随机旋转 -rotate-[N deg]
- 使用 text-shadow 或 drop-shadow 模拟喷漆扩散效果
- 按钮和标签使用粗边框 border-4 和硬偏移阴影 shadow-[Npx_Npx_0px]
- 元素添加 skew-x 或 skew-y 变换增加街头动态感
- 使用不同颜色的下划线 underline decoration 模拟喷漆划线
- 混用超大字号（text-7xl+）和超小字号（text-xs）形成对比

## ❌ 不应该做的 (Don'ts)

- 禁止使用柔和的粉彩色（pastel colors）
- 禁止使用纤细字体（font-light, font-thin）
- 禁止使用对称整齐的网格布局
- 禁止使用圆润可爱的元素（rounded-full on cards）
- 禁止使用毛玻璃效果（backdrop-blur）
- 禁止使用温暖舒适的配色方案

## AI 开发规则

```
You are a Graffiti Street design style frontend development expert. All generated code must strictly follow these constraints:

## 绝对禁止

- 禁止使用柔和的粉彩色（pastel colors）
- 禁止使用纤细字体（font-light, font-thin）
- 禁止使用对称整齐的网格布局
- 禁止使用圆润可爱的元素（rounded-full on cards）
- 禁止使用毛玻璃效果（backdrop-blur）
- 禁止使用温暖舒适的配色方案

## 必须遵守

- 使用深灰/近黑 bg-[#1c1c1e] 作为主背景模拟砖墙/沥青
- 使用高饱和度撞色：text-[#ff2d55], text-[#00e5ff], text-[#ffea00], text-[#b620e0]
- 文字使用 font-black uppercase 并添加随机旋转 -rotate-[N deg]
- 使用 text-shadow 或 drop-shadow 模拟喷漆扩散效果
- 按钮和标签使用粗边框 border-4 和硬偏移阴影 shadow-[Npx_Npx_0px]
- 元素添加 skew-x 或 skew-y 变换增加街头动态感
- 使用不同颜色的下划线 underline decoration 模拟喷漆划线
- 混用超大字号（text-7xl+）和超小字号（text-xs）形成对比

## Color Palette

Primary:
- Spray Red: #ff2d55
- Asphalt: #1c1c1e
- Cyan Spray: #00e5ff
- Neon Yellow: #ffea00
- Purple: #b620e0
- Orange: #ff6d00

## Unique Elements (Graffiti-Only)

1. Spray paint transforms: style={{ transform: "rotate(Ndeg) skewX(Ndeg)" }} on text and cards
2. Drip decorations: thin vertical div elements simulating paint drips
3. Brick wall texture: repeating-linear-gradient grid pattern in the background
4. Stencil text: font-black uppercase with letter-spacing and optional stroke
5. Color tag badges: inline colored spans with font-black uppercase labels

## Animation & Interaction Rules

- Paint Drip: hover 时让滴落装饰沿 Y 轴拉伸，模拟新喷漆的流淌感。
- Vandalism Snap: 交互允许更激进的旋转/倾斜切换，强调未经许可的街头破坏感。
- Hard Contrast: active 需瞬间移除硬阴影并大幅位移，制造“盖章撞墙”式冲击。
- Zero Polish: 动画保持短促硬切（duration-100/150 + ease-linear），避免优雅顺滑风格。
```

## 全局 CSS

```css
/* Graffiti Street Global Styles */

:root {
  --graf-red: #ff2d55;
  --graf-dark: #1c1c1e;
  --graf-cyan: #00e5ff;
  --graf-yellow: #ffea00;
  --graf-purple: #b620e0;
  --graf-orange: #ff6d00;
}

/* Spray paint text glow */
.graf-spray {
  text-shadow:
    0 0 4px currentColor,
    0 0 8px currentColor;
}

/* Drip effect */
.graf-drip::after {
  content: "";
  position: absolute;
  bottom: -8px;
  left: 20%;
  width: 3px;
  height: 12px;
  background: currentColor;
  border-radius: 0 0 50% 50%;
  opacity: 0.5;
}

/* Brick wall background pattern */
.graf-brick-wall {
  background-color: var(--graf-dark);
  background-image:
    repeating-linear-gradient(
      0deg,
      transparent,
      transparent 30px,
      rgba(255, 255, 255, 0.03) 30px,
      rgba(255, 255, 255, 0.03) 31px
    ),
    repeating-linear-gradient(
      90deg,
      transparent,
      transparent 60px,
      rgba(255, 255, 255, 0.03) 60px,
      rgba(255, 255, 255, 0.03) 61px
    );
}

/* Tag underline - spray paint style */
.graf-tag-underline {
  text-decoration: underline;
  text-decoration-color: var(--graf-red);
  text-decoration-thickness: 4px;
  text-underline-offset: 4px;
}

/* Stencil text effect */
.graf-stencil {
  font-weight: 900;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  -webkit-text-stroke: 2px currentColor;
  color: transparent;
}
```

## 组件示例

### 按钮

涂鸦风格按钮，喷漆红背景、粗黑边框、硬偏移阴影和倾斜变换

```jsx
<button
  className="
    px-8 py-4
    bg-[#ff2d55]
    text-white font-black uppercase tracking-wider text-lg
    border-4 border-[#1c1c1e]
    shadow-[6px_6px_0px_#00e5ff]
    hover:bg-[#00e5ff] hover:text-[#1c1c1e]
    hover:shadow-[8px_8px_0px_#ffea00]
    hover:-translate-y-1
    active:shadow-none active:translate-x-[6px] active:translate-y-[6px]
    transition-all duration-100 ease-linear
  "
  style={{ transform: "rotate(-2deg) skewX(-2deg)" }}
>
  TAG IT
</button>
```

### 卡片

涂鸦风格卡片，深灰背景、多色边框、喷漆文字和倾斜装饰

```jsx
<div
  className="
    group
    p-8
    bg-[#1c1c1e]
    border-4 border-[#ff2d55]
    shadow-[8px_8px_0px_#ffea00]
    hover:shadow-[12px_12px_0px_#00e5ff]
    hover:-translate-y-2 hover:-rotate-1
    transition-all duration-150 ease-linear
    relative overflow-hidden
  "
  style={{ transform: "rotate(1deg)" }}
>
  {/* Spray paint drip decoration */}
  <div className="absolute top-0 right-8 w-3 h-12 bg-[#ff2d55] origin-top group-hover:scale-y-[2.5] transition-transform duration-300 ease-out" />
  <div className="absolute top-0 right-14 w-2 h-9 bg-[#00e5ff] origin-top group-hover:scale-y-[3] transition-transform duration-500 ease-out delay-75" />

  <span className="inline-block px-3 py-1 bg-[#ffea00] text-[#1c1c1e] text-xs font-black uppercase tracking-widest mb-4"
    style={{ transform: "rotate(-2deg)" }}
  >
    Fresh
  </span>
  <h3 className="text-3xl font-black text-[#00e5ff] uppercase mb-3"
    style={{ transform: "skewX(-4deg)" }}
  >
    STREET ART
  </h3>
  <p className="text-white/70 text-sm font-bold group-hover:text-white transition-colors duration-100">
    The wall is the canvas. The city is the gallery. Make it loud.
  </p>
</div>
```

### 输入框

涂鸦风格输入框，深灰背景、霓虹聚焦边框和粗体占位文字

```jsx
<div>
  <label className="block text-sm font-black text-[#ffea00] uppercase tracking-widest mb-2"
    style={{ transform: "rotate(-1deg)" }}
  >
    Your Tag
  </label>
  <input
    type="text"
    placeholder="WRITE YOUR NAME..."
    className="
      w-full px-6 py-4
      bg-[#1c1c1e]/80
      border-4 border-[#ff2d55]/60
      rounded-none
      text-white placeholder-white/20
      font-bold uppercase
      focus:border-[#00e5ff]
      focus:shadow-[0_0_12px_rgba(0,229,255,0.3)]
      focus:outline-none
      transition-all duration-150
    "
  />
</div>
```

### Hero 区块

涂鸦风格 Hero 区域，深色砖墙背景、超大喷漆标题和多色装饰元素

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#1c1c1e]
  relative overflow-hidden
">
  {/* Brick wall texture hint */}
  <div className="absolute inset-0 opacity-[0.03]"
    style={{
      backgroundImage: "repeating-linear-gradient(0deg, transparent, transparent 30px, rgba(255,255,255,0.1) 30px, rgba(255,255,255,0.1) 31px), repeating-linear-gradient(90deg, transparent, transparent 60px, rgba(255,255,255,0.1) 60px, rgba(255,255,255,0.1) 61px)"
    }}
  />

  {/* Spray paint splatters */}
  <div className="absolute top-20 left-10 w-32 h-32 rounded-full bg-[#ff2d55]/5 blur-xl" />
  <div className="absolute bottom-32 right-20 w-48 h-48 rounded-full bg-[#00e5ff]/5 blur-xl" />
  <div className="absolute top-1/3 right-1/4 w-20 h-20 rounded-full bg-[#ffea00]/5 blur-lg" />

  <div className="relative z-10 text-center px-6">
    <p className="text-sm font-black text-[#ffea00] uppercase tracking-[0.5em] mb-4"
      style={{ transform: "rotate(-2deg)" }}
    >
      No Permission Needed
    </p>
    <h1 className="text-7xl md:text-9xl font-black text-white uppercase leading-none mb-2"
      style={{ transform: "skewX(-4deg)" }}
    >
      GRAFF<span className="text-[#ff2d55]">ITI</span>
    </h1>
    <h2 className="text-5xl md:text-7xl font-black text-[#00e5ff] uppercase mb-8"
      style={{ transform: "rotate(1deg) skewX(-2deg)" }}
    >
      STREET
    </h2>
    <div className="flex gap-4 justify-center flex-wrap">
      <button className="
        px-10 py-4
        bg-[#ff2d55]
        text-white font-black uppercase tracking-wider
        border-4 border-[#1c1c1e]
        shadow-[4px_4px_0px_#00e5ff]
        hover:shadow-[2px_2px_0px_#00e5ff]
        hover:translate-x-[2px] hover:translate-y-[2px]
        transition-all duration-150
      "
        style={{ transform: "rotate(-2deg)" }}
      >
        Explore
      </button>
      <button className="
        px-10 py-4
        bg-transparent
        text-[#ffea00] font-black uppercase tracking-wider
        border-4 border-[#ffea00]
        shadow-[4px_4px_0px_#b620e0]
        hover:bg-[#ffea00] hover:text-[#1c1c1e]
        hover:shadow-[2px_2px_0px_#b620e0]
        hover:translate-x-[2px] hover:translate-y-[2px]
        transition-all duration-150
      "
        style={{ transform: "rotate(1deg)" }}
      >
        Gallery
      </button>
    </div>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-4",
    "color": "border-[#ff2d55]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[3px_3px_0px_#00e5ff]",
    "md": "shadow-[4px_4px_0px_#00e5ff]",
    "lg": "shadow-[6px_6px_0px_#00e5ff]",
    "none": "shadow-none",
    "hover": "hover:shadow-[2px_2px_0px_#00e5ff]",
    "focus": "focus:shadow-[0_0_12px_rgba(0,229,255,0.3)]",
    "colored": {
      "red": "shadow-[4px_4px_0px_#ff2d55]",
      "cyan": "shadow-[4px_4px_0px_#00e5ff]",
      "yellow": "shadow-[4px_4px_0px_#ffea00]",
      "purple": "shadow-[4px_4px_0px_#b620e0]",
      "orange": "shadow-[4px_4px_0px_#ff6d00]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-150",
    "active": "active:translate-x-[4px] active:translate-y-[4px] active:shadow-none",
    "hoverTranslate": "hover:translate-x-[2px] hover:translate-y-[2px]"
  },
  "typography": {
    "heading": "font-black uppercase tracking-wider",
    "body": "font-bold",
    "mono": "font-mono font-bold uppercase tracking-widest",
    "sizes": {
      "hero": "text-7xl md:text-9xl",
      "h1": "text-5xl md:text-7xl",
      "h2": "text-3xl md:text-5xl",
      "h3": "text-2xl md:text-3xl",
      "body": "text-sm md:text-base",
      "small": "text-xs"
    }
  },
  "spacing": {
    "section": "py-12 md:py-20 lg:py-28",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-8"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#1c1c1e]",
      "secondary": "bg-[#ff2d55]",
      "accent": [
        "bg-[#00e5ff]",
        "bg-[#ffea00]",
        "bg-[#b620e0]",
        "bg-[#ff6d00]"
      ]
    },
    "text": {
      "primary": "text-white",
      "secondary": "text-[#00e5ff]",
      "muted": "text-white/60"
    },
    "button": {
      "primary": "bg-[#ff2d55] text-white border-4 border-[#1c1c1e] shadow-[4px_4px_0px_#00e5ff]",
      "secondary": "bg-transparent text-[#ffea00] border-4 border-[#ffea00] shadow-[4px_4px_0px_#b620e0]",
      "danger": "bg-[#ff6d00] text-white border-4 border-[#1c1c1e] shadow-[4px_4px_0px_#ff2d55]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "font-light",
      "font-thin",
      "font-normal",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "backdrop-blur",
      "backdrop-blur-sm",
      "backdrop-blur-md"
    ],
    "patterns": [
      "^rounded-(?:lg|xl|2xl|3xl|full)$",
      "^font-(?:light|thin|normal)$",
      "^shadow-(?:sm|md|lg|xl)$",
      "^backdrop-blur",
      "^(?:bg|text)-(?:pink|blue|green)-[1-3]00$"
    ],
    "reasons": {
      "rounded-lg": "Graffiti uses sharp edges (rounded-none), never soft corners",
      "font-light": "Graffiti uses font-black/font-bold exclusively, never thin fonts",
      "shadow-md": "Graffiti uses hard offset shadows (Npx_Npx_0px), not soft blur",
      "backdrop-blur": "Graffiti is opaque and raw, not translucent glass"
    }
  },
  "required": {
    "button": [
      "rounded-none",
      "font-black",
      "uppercase",
      "tracking-widest",
      "border-2",
      "transition-all",
      "duration-200"
    ],
    "card": [
      "rounded-none",
      "bg-[#1c1c1e]",
      "border-2"
    ],
    "input": [
      "rounded-none",
      "border-2",
      "bg-[#1c1c1e]",
      "text-white",
      "font-bold",
      "focus:outline-none",
      "focus:border-[#ff2d55]",
      "focus:shadow-[0_4px_0_#ff2d55]"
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
    "description": "Urban spray-paint button with neon accents and bold uppercase text on dark surfaces",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-black",
        "uppercase",
        "tracking-widest",
        "rounded-none",
        "border-2",
        "skew-x-[-2deg]",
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
          "bg-[#ff2d55] text-white",
          "border-[#ff2d55]",
          "shadow-[4px_4px_0_#00e5ff]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-[#1c1c1e] text-[#00e5ff]",
          "border-[#00e5ff]",
          "shadow-[4px_4px_0_#ffea00]"
        ]
      },
      "accent": {
        "id": "accent",
        "label": "Accent",
        "labelZh": "强调",
        "classes": [
          "bg-[#ffea00] text-[#1c1c1e]",
          "border-[#1c1c1e]",
          "shadow-[4px_4px_0_#ff2d55]"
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
        "default": "SPRAY",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:translate-x-[2px] hover:translate-y-[2px]",
        "hover:shadow-none"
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
    "description": "Dark urban card with spray-paint drip borders and neon accent highlights",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#1c1c1e]",
        "border-2 border-[#ff2d55]",
        "rounded-none",
        "text-white",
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
          "shadow-[6px_6px_0_#00e5ff]"
        ]
      },
      "neon": {
        "id": "neon",
        "label": "Neon",
        "labelZh": "霓虹",
        "classes": [
          "border-[#00e5ff]",
          "shadow-[0_0_20px_rgba(0,229,255,0.3)]"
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
    "states": {
      "hover": [
        "hover:shadow-[8px_8px_0_#ffea00]",
        "hover:border-[#ffea00]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark street-style input with neon underline focus and bold placeholder",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#1c1c1e]",
        "border-2 border-gray-700",
        "rounded-none",
        "font-bold",
        "text-white",
        "placeholder:text-gray-500 placeholder:uppercase placeholder:tracking-wider",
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
            "classes": "px-3 py-1.5 text-sm"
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
      },
      "neon": {
        "id": "neon",
        "label": "Neon",
        "labelZh": "霓虹",
        "classes": [
          "border-[#00e5ff]/50",
          "text-[#00e5ff]"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "TAG HERE...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#ff2d55]",
        "focus:shadow-[0_4px_0_#ff2d55]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 涂鸦街头音乐页面

街头涂鸦风格的独立音乐人页面，喷漆文字、砖墙背景和霓虹撞色

```
Use Graffiti Street style to create an indie musician landing page:
1. Background: dark asphalt #1c1c1e with brick wall grid pattern
2. Hero: massive skewed title (font-black), spray paint glow, drip decorations
3. Cards: dark bg, colored thick borders, hard offset shadows, rotation transforms
4. Buttons: spray red or cyan, thick borders, hard shadows, slight rotation
5. Tags: colored badges with font-black uppercase labels
6. Typography: all uppercase, font-black, random rotations and skews
7. Colors: spray red, cyan, neon yellow, purple, orange clash freely
```

### SaaS 着陆页

生成 涂鸦街头风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Graffiti Street style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 涂鸦街头风格的作品集页面

```
Create a portfolio showcase page using Graffiti Street style with project grid, about section, contact form, and consistent visual language.
```

