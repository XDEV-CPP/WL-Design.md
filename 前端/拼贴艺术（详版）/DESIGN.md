# 拼贴艺术风 (Collage Art)

**Slug**: `collage-art`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 拼贴, 剪贴, 混合材质, 多层, 杂志, 撕纸, 混搭, washi, expressive, bold

---

## 简介

杂志拼贴和混合材料美学，纸片剪切、多层叠加、撕纸边缘和混搭字体，营造充满创意和手工感的视觉冲击。

## 设计理念

拼贴艺术风格源于达达主义和波普艺术的混合媒材传统，强调不同材料、字体和图像的碰撞与融合。

核心理念：
- 随机旋转：每个元素都有细微的 rotate transform（0.5-2deg），模拟手工粘贴的不精确感
- 和纸胶带装饰：使用 repeating-linear-gradient 条纹伪元素模拟半透明和纸胶带
- 混搭字体：同一页面交替使用 font-serif、font-sans、font-mono 营造杂志剪报感
- 撕纸边缘：polygon clip-path 创造不规则的锯齿状撕纸边缘
- 硬偏移阴影：shadow-[Npx_Npx_0px] 纯色偏移阴影创造纸片层叠的物理深度
- 纸张物理感：hover 时纸片被掀起（scale-105 + 旋转微调），active 时被按压在桌面（阴影骤减）

## 配色方案

- **主色 (Primary)**: `#2d2d2d`
- **次色 (Secondary)**: `#f5f0e8`
- **强调色 (Accent)**:
  - Accent 1: `#e74c3c`
  - Accent 2: `#3498db`
  - Accent 3: `#f39c12`
  - Accent 4: `#9b59b6`

## ✅ 应该做的 (Do's)

- 使用混合字体（衬线 font-serif + 无衬线 font-sans + 等宽 font-mono 交替）
- 元素使用 Tailwind 任意值旋转 rotate-[Ndeg] 而非内联 style transform（避免与 hover 冲突）
- 使用硬偏移阴影 shadow-[Npx_Npx_0px_color] 营造层叠深度
- 添加 washi tape 装饰：repeating-linear-gradient 条纹色块
- 使用 polygon clip-path 创造撕纸边缘效果
- 保持陈旧纸张色 bg-[#f5f0e8] 作为底色
- 大胆使用对比色块（红/蓝/黄/紫）
- 使用实线和虚线边框模拟剪切痕迹
- hover 时纸片上浮 -translate-y-2 + 旋转变化 + 阴影扩张，active 时阴影骤减模拟按压
- 使用 group + group-hover:* 让胶带装饰响应卡片悬停，产生视差效果

## ❌ 不应该做的 (Don'ts)

- 禁止使用平滑渐变（bg-gradient-to-*）
- 禁止使用柔和圆角（rounded-lg 以上）
- 禁止使用毛玻璃效果（backdrop-blur）
- 禁止使用统一整齐的对齐方式
- 禁止对有 hover/group-hover Tailwind 变换的元素使用 style={{ transform }} 内联属性（会导致 transform 冲突）

## AI 开发规则

```
你是一位专精于拼贴艺术风格（Collage Art）的前端开发专家。生成的所有代码都必须严格遵循以下规范：

## 绝对禁止

- 禁止使用平滑渐变（bg-gradient-to-*）
- 禁止使用柔和圆角（rounded-lg 以上）
- 禁止使用毛玻璃效果（backdrop-blur）
- 禁止使用统一整齐的对齐方式
- 禁止对有 hover/group-hover Tailwind 变换的元素使用 style={{ transform }} 内联属性（会导致 transform 冲突）

## 必须遵守

- 使用混合字体（衬线 font-serif + 无衬线 font-sans + 等宽 font-mono 交替）
- 元素使用 Tailwind 任意值旋转 rotate-[Ndeg] 而非内联 style transform（避免与 hover 冲突）
- 使用硬偏移阴影 shadow-[Npx_Npx_0px_color] 营造层叠深度
- 添加 washi tape 装饰：repeating-linear-gradient 条纹色块
- 使用 polygon clip-path 创造撕纸边缘效果
- 保持陈旧纸张色 bg-[#f5f0e8] 作为底色
- 大胆使用对比色块（红/蓝/黄/紫）
- 使用实线和虚线边框模拟剪切痕迹
- hover 时纸片上浮 -translate-y-2 + 旋转变化 + 阴影扩张，active 时阴影骤减模拟按压
- 使用 group + group-hover:* 让胶带装饰响应卡片悬停，产生视差效果

## 配色方案

主色：
- 深炭灰：#2d2d2d
- 陈旧纸张：#f5f0e8
- 剪切红：#e74c3c
- 杂志蓝：#3498db
- 粘贴黄：#f39c12
- 碎片紫：#9b59b6

## 动效与交互规则

- 纸片掀起（Paper Lift）：hover 时元素应带有被实际掀起的物理感。使用 hover:scale-[1.02]，配合旋转角度变化（例如从 rotate-[1.5deg] 变为 group-hover:-rotate-[1deg]）和阴影扩张（shadow-[5px_5px] → shadow-[12px_12px]）。这模拟了一张纸片被从桌面上捏起的效果。
- 胶带视差（Tape Parallax）：卡片上的和纸胶带装饰应与卡片本身产生略微不同的反应。将整个组件包裹在 group 容器中：胶带 div 使用 group-hover:-translate-y-1 group-hover:rotate-[6deg]，卡片则使用 group-hover:-translate-y-2 group-hover:-rotate-[1deg]。胶带看起来是独立移动的，从而强化多层纸片叠加的物理错觉。
- 按压桌面（Desk Press）：:active 状态下阴影必须骤然收缩（shadow-[12px_12px] → shadow-[2px_2px]），元素同时略微下移（active:translate-y-1），模拟把纸片牢牢按压到软木板上的动作。
- 干脆缓动（Snappy Easing）：所有纸片交互都使用 duration-200 ease-out 或 duration-300 ease-out。纸张很轻，动作要干净利落。
- 变换规则（Transform Rules）：初始旋转必须始终使用 Tailwind 的 rotate-[Xdeg] 任意值类。凡是同时使用了 Tailwind hover/group-hover transform 的元素，禁止再用 style={{ transform: "rotate(Xdeg)" }}——两者会产生冲突。

## 独特元素（拼贴专属）

1. 随机旋转：rotate-[0.7deg]、-rotate-[1.5deg]、rotate-[2deg] 等（使用 Tailwind 任意值，而非内联样式）
2. 和纸胶带：repeating-linear-gradient(90deg, color 0px, color 3px, rgba(255,255,255,0.3) 3px, rgba(255,255,255,0.3) 6px) 条纹，置于响应 group-hover 的 div 中
3. 混搭字体：标题、标签、正文交替使用 font-serif、font-sans、font-mono
4. 撕纸边缘：使用带不规则锯齿点的 polygon clip-path
5. 虚线边框：用 border-dashed 表现邮戳/剪切线效果

## 自检清单

生成代码后请确认：
1. 所有初始旋转都使用 rotate-[Xdeg] 这个 Tailwind 类，而非内联样式（当存在 hover transform 时）
2. 可交互卡片已包裹在 group 容器中，以实现胶带视差
3. hover 状态：scale-105 + 旋转变化 + 阴影扩张
4. active 状态：阴影收缩 + 轻微下移
5. 时长为 200-300ms ease-out
```

## 全局 CSS

```css
/* Collage Art Global Styles */

:root {
  --col-dark: #2d2d2d;
  --col-paper: #f5f0e8;
  --col-red: #e74c3c;
  --col-blue: #3498db;
  --col-yellow: #f39c12;
  --col-purple: #9b59b6;
}

/* Torn paper edge clip-path */
.col-torn {
  clip-path: polygon(
    0% 3%, 5% 0%, 12% 4%, 20% 1%, 28% 3%, 35% 0%, 42% 2%, 50% 0%,
    58% 3%, 65% 1%, 72% 4%, 80% 0%, 88% 2%, 95% 0%, 100% 3%,
    100% 97%, 95% 100%, 88% 98%, 80% 100%, 72% 97%, 65% 100%,
    58% 98%, 50% 100%, 42% 97%, 35% 100%, 28% 98%, 20% 100%,
    12% 97%, 5% 100%, 0% 98%
  );
}

/* Washi tape decoration - striped repeating-linear-gradient */
.col-tape {
  position: relative;
}
.col-tape::before {
  content: "";
  position: absolute;
  top: -10px;
  left: 20%;
  width: 80px;
  height: 20px;
  background: repeating-linear-gradient(
    90deg,
    var(--col-yellow) 0px,
    var(--col-yellow) 3px,
    rgba(255,255,255,0.3) 3px,
    rgba(255,255,255,0.3) 6px
  );
  opacity: 0.7;
  transform: rotate(2deg);
}

/* Paper lift — hover 时上浮，active 时按压 */
.col-paper-lift {
  transition: all 0.2s ease-out;
}

.col-paper-lift:hover {
  transform: translateY(-8px) scale(1.02) rotate(-1deg);
  box-shadow: 12px 12px 0 var(--col-red);
}

.col-paper-lift:active {
  transform: translateY(2px) scale(0.98) rotate(1deg);
  box-shadow: 2px 2px 0 var(--col-red);
}

/* Stamp/postal mark decoration */
.col-stamp {
  border: 3px dashed var(--col-dark);
  padding: 8px;
  position: relative;
}
.col-stamp::after {
  content: "APPROVED";
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(12deg);
  font-family: 'Courier New', monospace;
  font-size: 12px;
  font-weight: 700;
  color: var(--col-red);
  opacity: 0.3;
}

/* Newspaper column text */
.col-newspaper {
  font-family: 'Times New Roman', serif;
  line-height: 1.2;
  columns: 2;
  column-gap: 20px;
  column-rule: 1px solid var(--col-dark);
}
```

## 组件示例

### 按钮

纸片剪切按钮：hover 时纸片掀起（scale-105 + 旋转变化 + 阴影扩张），active 时被按压桌面（缩小 + 阴影骤减）

```jsx
<button className="
  px-7 py-3
  bg-[#e74c3c] text-white
  font-bold uppercase tracking-wider
  rounded-sm
  border-2 border-[#2d2d2d]
  shadow-[4px_4px_0px_#2d2d2d]
  rotate-[-0.7deg]
  hover:scale-105 hover:-rotate-[2deg] hover:-translate-y-1
  hover:shadow-[8px_8px_0px_#2d2d2d]
  active:scale-95 active:rotate-[1deg] active:translate-y-1
  active:shadow-[2px_2px_0px_#2d2d2d]
  transition-all duration-200 ease-out
">
  Cut & Paste
</button>
```

### 卡片

多层纸片卡片：group-hover 时胶带产生视差偏移，卡片整体掀起（translate-y + 旋转变化 + 阴影扩张），active 时被按下

```jsx
<div className="group relative z-0">
  {/* Washi tape — group-hover 产生视差，旋转更大，稍微上移 */}
  <div
    className="
      absolute -top-3 left-8 w-20 h-5 z-20
      rotate-[3deg]
      group-hover:-translate-y-1 group-hover:rotate-[6deg]
      transition-all duration-300
    "
    style={{
      background: "repeating-linear-gradient(90deg, #f39c12 0px, #f39c12 3px, rgba(255,255,255,0.3) 3px, rgba(255,255,255,0.3) 6px)",
      opacity: 0.9
    }}
  />

  {/* 纸片卡片主体 — hover 时被掀起，active 时被按下 */}
  <div className="
    p-8
    bg-[#f5f0e8]
    border-2 border-[#2d2d2d]
    rounded-none
    shadow-[5px_5px_0px_#e74c3c]
    rotate-[1.5deg]
    group-hover:-translate-y-2 group-hover:rotate-[-1deg]
    group-hover:shadow-[12px_12px_0px_#e74c3c]
    group-hover:scale-[1.02]
    active:translate-y-1 active:shadow-[2px_2px_0px_#e74c3c]
    transition-all duration-300 ease-out
    relative z-10
  ">
    <h3 className="text-2xl font-serif font-bold text-[#2d2d2d] uppercase mb-3">
      COLLAGE
    </h3>
    <p className="text-[#2d2d2d]/70 font-sans text-sm font-bold">
      Cut, tear, paste, and layer
    </p>
  </div>
</div>
```

### 输入框

杂志剪报输入框，混合字体标签和硬阴影聚焦效果

```jsx
<div>
  <label className="block text-xs font-mono font-bold text-[#e74c3c] uppercase tracking-wider mb-2">
    FIELD NAME
  </label>
  <input
    type="text"
    placeholder="TYPE HERE..."
    className="
      w-full px-5 py-3
      bg-[#f5f0e8]
      border-2 border-[#2d2d2d]
      rounded-none
      text-[#2d2d2d] placeholder-[#2d2d2d]/30
      font-serif
      focus:border-[#e74c3c]
      focus:shadow-[3px_3px_0px_#e74c3c]
      focus:outline-none
      transition-all duration-200
    "
  />
</div>
```

### Hero 区块

拼贴布告板英雄区域，撕纸背景、图钉装饰和混搭字体

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#f5f0e8]
  relative overflow-hidden
">
  {/* Scattered paper scraps */}
  <div className="absolute top-8 right-16 w-44 h-32 bg-[#e74c3c]/8 pointer-events-none"
    style={{ transform: "rotate(5deg)", clipPath: "polygon(0% 3%, 8% 0%, 20% 4%, 35% 1%, 50% 3%, 65% 0%, 80% 4%, 92% 0%, 100% 2%, 100% 97%, 92% 100%, 80% 96%, 65% 100%, 50% 98%, 35% 100%, 20% 96%, 8% 100%, 0% 97%)" }}
  />
  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-serif font-bold text-[#2d2d2d] mb-2 -rotate-[1.5deg]">
      COLLAGE
    </h1>
    <h2 className="text-4xl md:text-6xl font-sans font-black text-[#e74c3c] uppercase mb-6 rotate-[0.5deg]">
      ART
    </h2>
    <p className="text-sm text-[#2d2d2d]/50 font-mono tracking-wider mb-10 max-w-md mx-auto">
      CUT / TEAR / PASTE / LAYER
    </p>
    <button className="
      px-10 py-4
      bg-[#e74c3c] text-white
      font-bold uppercase tracking-wider
      rounded-sm
      border-2 border-[#2d2d2d]
      shadow-[4px_4px_0px_#2d2d2d]
      rotate-[-0.5deg]
      hover:scale-105 hover:-rotate-[2deg] hover:-translate-y-1
      hover:shadow-[8px_8px_0px_#2d2d2d]
      active:scale-95 active:rotate-[1deg] active:translate-y-1
      active:shadow-[2px_2px_0px_#2d2d2d]
      transition-all duration-200 ease-out
    ">
      Explore
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#2d2d2d]",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[3px_3px_0px_#2d2d2d]",
    "md": "shadow-[5px_5px_0px_#2d2d2d]",
    "lg": "shadow-[7px_7px_0px_#2d2d2d]",
    "none": "shadow-none",
    "hover": "hover:shadow-[7px_7px_0px_#2d2d2d]",
    "focus": "focus:shadow-[3px_3px_0px_#2d2d2d]",
    "colored": {
      "red": "shadow-[5px_5px_0px_#e74c3c]",
      "blue": "shadow-[5px_5px_0px_#3498db]",
      "yellow": "shadow-[5px_5px_0px_#f39c12]",
      "purple": "shadow-[5px_5px_0px_#9b59b6]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-200 ease-in-out",
    "active": "active:translate-x-[3px] active:translate-y-[3px] active:shadow-none",
    "hoverTranslate": "hover:translate-x-[1px] hover:translate-y-[1px]"
  },
  "typography": {
    "heading": "font-serif font-bold uppercase tracking-wider",
    "body": "font-sans",
    "mono": "font-mono text-xs uppercase tracking-[0.2em]",
    "sizes": {
      "hero": "text-5xl md:text-7xl lg:text-8xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-4xl",
      "h3": "text-xl md:text-2xl",
      "body": "text-sm md:text-base",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-12 md:py-20 lg:py-28",
    "container": "px-4 md:px-8 lg:px-12",
    "card": "p-5 md:p-8",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#f5f0e8]",
      "secondary": "bg-[#ebe4d8]",
      "accent": [
        "bg-[#e74c3c]",
        "bg-[#3498db]",
        "bg-[#f39c12]",
        "bg-[#9b59b6]"
      ]
    },
    "text": {
      "primary": "text-[#2d2d2d]",
      "secondary": "text-[#e74c3c]",
      "muted": "text-[#2d2d2d]/50"
    },
    "button": {
      "primary": "bg-[#e74c3c] text-white border-2 border-[#2d2d2d] shadow-[4px_4px_0px_#2d2d2d]",
      "secondary": "bg-[#3498db] text-white border-2 border-[#2d2d2d] shadow-[4px_4px_0px_#2d2d2d]",
      "danger": "bg-[#f39c12] text-[#2d2d2d] border-2 border-[#2d2d2d] shadow-[4px_4px_0px_#9b59b6]"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "bg-gradient-to-r",
      "bg-gradient-to-b",
      "bg-gradient-to-br",
      "backdrop-blur",
      "backdrop-blur-sm",
      "backdrop-blur-md",
      "shadow-[0_"
    ],
    "patterns": [
      "^rounded-(?:lg|xl|2xl|3xl|full)$",
      "^bg-gradient-",
      "^backdrop-blur",
      "^shadow-\\[0_"
    ],
    "reasons": {
      "rounded-full": "Collage Art uses sharp corners (rounded-sm/rounded-none) for cut-paper feel",
      "rounded-lg": "Collage Art uses rounded-sm or rounded-none, never soft corners",
      "bg-gradient-to-r": "Collage Art uses flat solid color blocks, not smooth gradients",
      "backdrop-blur": "Collage Art is opaque and layered paper, not translucent glass",
      "shadow-[0_": "Collage Art uses hard offset shadows (Npx_Npx_0px), not soft blur shadows"
    }
  },
  "required": {
    "button": [
      "rounded-sm",
      "font-bold",
      "uppercase",
      "border-2",
      "border-[#2d2d2d]",
      "transition-all",
      "duration-200",
      "ease-in-out"
    ],
    "card": [
      "rounded-none",
      "bg-[#f5f0e8]",
      "border-2",
      "border-[#2d2d2d]"
    ],
    "input": [
      "rounded-none",
      "border-2",
      "border-[#2d2d2d]",
      "bg-[#f5f0e8]",
      "focus:outline-none",
      "focus:border-[#e74c3c]",
      "focus:shadow-[3px_3px_0px_#2d2d2d]"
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
    "description": "Paper cutout button with random rotation transform, hard offset shadow, thick border, and mixed-font uppercase text for zine aesthetic",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-bold",
        "uppercase",
        "tracking-wider",
        "rounded-sm",
        "border-2 border-[#2d2d2d]",
        "transition-all duration-200 ease-in-out"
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
            "classes": "px-4 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-5 py-2.5 md:px-7 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-7 py-3 md:px-9 md:py-4 text-base md:text-lg"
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
      },
      {
        "id": "rotation",
        "label": "Rotation",
        "labelZh": "旋转",
        "type": "select",
        "options": [
          {
            "value": "none",
            "label": "None",
            "labelZh": "无",
            "classes": ""
          },
          {
            "value": "ccw",
            "label": "Counter-clockwise",
            "labelZh": "逆时针",
            "classes": "rotate-[-0.7deg]"
          },
          {
            "value": "cw",
            "label": "Clockwise",
            "labelZh": "顺时针",
            "classes": "rotate-[0.5deg]"
          }
        ],
        "default": "ccw"
      }
    ],
    "variants": {
      "primary": {
        "id": "primary",
        "label": "Red Cut",
        "labelZh": "红色剪切",
        "classes": [
          "bg-[#e74c3c] text-white",
          "shadow-[4px_4px_0px_#2d2d2d]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Blue Cut",
        "labelZh": "蓝色剪切",
        "classes": [
          "bg-[#3498db] text-white",
          "shadow-[4px_4px_0px_#2d2d2d]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow Cut",
        "labelZh": "黄色剪切",
        "classes": [
          "bg-[#f39c12] text-[#2d2d2d]",
          "shadow-[4px_4px_0px_#9b59b6]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Dashed",
        "labelZh": "虚线",
        "classes": [
          "bg-[#f5f0e8] text-[#2d2d2d]",
          "border-dashed"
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
        "default": "Cut & Paste",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:rotate-0",
        "hover:translate-x-[1px] hover:translate-y-[1px]",
        "hover:shadow-[2px_2px_0px_#2d2d2d]"
      ],
      "active": [
        "active:translate-x-[3px] active:translate-y-[3px] active:shadow-none"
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
    "description": "Layered paper cutout card with random rotation, colored hard offset shadow, washi tape decoration pseudo-element, and torn-edge clip-path option",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e8]",
        "rounded-none",
        "border-2 border-[#2d2d2d]",
        "transition-all duration-200 ease-in-out"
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
            "classes": "p-4 md:p-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-10"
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
        "trueClasses": "cursor-pointer"
      },
      {
        "id": "rotation",
        "label": "Rotation",
        "labelZh": "旋转",
        "type": "select",
        "options": [
          {
            "value": "none",
            "label": "None",
            "labelZh": "无",
            "classes": ""
          },
          {
            "value": "slight-cw",
            "label": "Slight CW",
            "labelZh": "微顺时针",
            "classes": "rotate-[0.5deg]"
          },
          {
            "value": "slight-ccw",
            "label": "Slight CCW",
            "labelZh": "微逆时针",
            "classes": "rotate-[-1deg]"
          },
          {
            "value": "medium-cw",
            "label": "Medium CW",
            "labelZh": "顺时针",
            "classes": "rotate-[1.5deg]"
          }
        ],
        "default": "slight-cw"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-[5px_5px_0px_#2d2d2d]"
        ]
      },
      "red": {
        "id": "red",
        "label": "Red",
        "labelZh": "红色",
        "classes": [
          "border-[#e74c3c]",
          "shadow-[5px_5px_0px_#e74c3c]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "border-[#3498db]",
          "shadow-[5px_5px_0px_#3498db]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow",
        "labelZh": "黄色",
        "classes": [
          "border-[#f39c12]",
          "shadow-[5px_5px_0px_#f39c12]"
        ]
      },
      "purple": {
        "id": "purple",
        "label": "Purple",
        "labelZh": "紫色",
        "classes": [
          "border-[#9b59b6]",
          "shadow-[5px_5px_0px_#9b59b6]"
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
        "hover:-translate-y-1",
        "hover:shadow-[7px_7px_0px_#2d2d2d]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Newspaper cutout input with sharp corners, thick border, mixed-font labels across serif/sans/mono, and hard shadow focus state",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-none",
        "border-2 border-[#2d2d2d]",
        "bg-[#f5f0e8]",
        "text-[#2d2d2d]",
        "placeholder:text-[#2d2d2d]/30",
        "focus:outline-none",
        "transition-all duration-200 ease-in-out"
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
            "classes": "px-4 py-2.5 md:px-5 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3 md:px-6 md:py-4 text-base md:text-lg"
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
          "font-serif"
        ]
      },
      "sans": {
        "id": "sans",
        "label": "Sans",
        "labelZh": "无衬线",
        "classes": [
          "font-sans"
        ]
      },
      "mono": {
        "id": "mono",
        "label": "Mono",
        "labelZh": "等宽",
        "classes": [
          "font-mono text-sm"
        ]
      },
      "dashed": {
        "id": "dashed",
        "label": "Dashed",
        "labelZh": "虚线",
        "classes": [
          "font-mono text-sm",
          "border-dashed",
          "border-[#2d2d2d]/60"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "TYPE HERE...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#e74c3c]",
        "focus:shadow-[3px_3px_0px_#2d2d2d]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "tornPaperCard": {
    "id": "tornPaperCard",
    "name": "Torn Paper Card",
    "nameZh": "撕纸卡片",
    "description": "Card with torn/ripped paper edge effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e8]",
        "rounded-none",
        "border-2 border-[#2d2d2d]",
        "transition-all duration-200 ease-in-out",
        "relative"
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
            "classes": "p-4 md:p-5"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-5 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-6 md:p-10"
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
          "shadow-[5px_5px_0px_#2d2d2d]",
          "rotate-[0.3deg]"
        ]
      },
      "vintage": {
        "id": "vintage",
        "label": "Vintage",
        "labelZh": "复古",
        "classes": [
          "bg-[#f5f0e8]/90",
          "border-[#2d2d2d]/60",
          "shadow-[4px_4px_0px_#9b59b6]",
          "rotate-[-0.5deg]"
        ]
      },
      "colorful": {
        "id": "colorful",
        "label": "Colorful",
        "labelZh": "彩色",
        "classes": [
          "border-[#e74c3c]",
          "shadow-[5px_5px_0px_#3498db]",
          "rotate-[0.7deg]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Torn paper content",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:rotate-0",
        "hover:-translate-y-1",
        "hover:shadow-[7px_7px_0px_#2d2d2d]"
      ]
    }
  },
  "layeredStack": {
    "id": "layeredStack",
    "name": "Layered Stack",
    "nameZh": "层叠堆栈",
    "description": "Stacked layers with slight offset for depth",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#f5f0e8]",
        "rounded-none",
        "border-2 border-[#2d2d2d]",
        "p-5 md:p-8",
        "transition-all duration-200 ease-in-out",
        "relative"
      ]
    },
    "parameters": [
      {
        "id": "visible",
        "label": "Visible",
        "labelZh": "可见",
        "type": "boolean",
        "default": true,
        "trueClasses": "opacity-100",
        "falseClasses": "opacity-0"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-[4px_4px_0px_#2d2d2d,8px_8px_0px_#e74c3c,12px_12px_0px_#2d2d2d]"
        ]
      },
      "scattered": {
        "id": "scattered",
        "label": "Scattered",
        "labelZh": "散落",
        "classes": [
          "rotate-[1deg]",
          "shadow-[5px_3px_0px_#3498db,10px_7px_0px_#f39c12,15px_10px_0px_#2d2d2d]"
        ]
      },
      "neat": {
        "id": "neat",
        "label": "Neat",
        "labelZh": "整齐",
        "classes": [
          "shadow-[3px_3px_0px_#2d2d2d,6px_6px_0px_#2d2d2d,9px_9px_0px_#2d2d2d]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Stacked layers",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:-translate-y-1",
        "hover:shadow-[6px_6px_0px_#2d2d2d,10px_10px_0px_#e74c3c,14px_14px_0px_#2d2d2d]"
      ]
    }
  },
  "cutoutBadge": {
    "id": "cutoutBadge",
    "name": "Cutout Badge",
    "nameZh": "剪切徽章",
    "description": "Badge styled like a magazine cutout",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "font-bold uppercase tracking-wider",
        "border-2 border-[#2d2d2d]",
        "rounded-none",
        "transition-all duration-200 ease-in-out"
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
            "classes": "px-2 py-0.5 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-1 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-1.5 text-base"
          }
        ],
        "default": "md"
      }
    ],
    "variants": {
      "red": {
        "id": "red",
        "label": "Red",
        "labelZh": "红色",
        "classes": [
          "bg-[#e74c3c] text-white",
          "shadow-[3px_3px_0px_#2d2d2d]",
          "rotate-[-1deg]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "bg-[#3498db] text-white",
          "shadow-[3px_3px_0px_#2d2d2d]",
          "rotate-[0.5deg]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow",
        "labelZh": "黄色",
        "classes": [
          "bg-[#f39c12] text-[#2d2d2d]",
          "shadow-[3px_3px_0px_#9b59b6]",
          "rotate-[-0.5deg]"
        ]
      },
      "mixed": {
        "id": "mixed",
        "label": "Mixed",
        "labelZh": "混合",
        "classes": [
          "bg-[#f5f0e8] text-[#2d2d2d]",
          "border-dashed",
          "shadow-[3px_3px_0px_#e74c3c]",
          "rotate-[1deg]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "NEW",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:rotate-0",
        "hover:scale-105"
      ]
    }
  },
  "maskingTapeDivider": {
    "id": "maskingTapeDivider",
    "name": "Masking Tape Divider",
    "nameZh": "纸胶带分割线",
    "description": "Divider styled like masking/washi tape",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "w-full",
        "h-6 md:h-8",
        "my-4",
        "transition-all duration-200 ease-in-out"
      ]
    },
    "parameters": [
      {
        "id": "visible",
        "label": "Visible",
        "labelZh": "可见",
        "type": "boolean",
        "default": true,
        "trueClasses": "opacity-100",
        "falseClasses": "opacity-0"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "bg-[#f39c12]/60",
          "rotate-[-0.5deg]",
          "shadow-[2px_2px_0px_rgba(0,0,0,0.2)]"
        ]
      },
      "colorful": {
        "id": "colorful",
        "label": "Colorful",
        "labelZh": "彩色",
        "classes": [
          "bg-[#3498db]/50",
          "rotate-[0.3deg]",
          "shadow-[2px_2px_0px_rgba(0,0,0,0.2)]"
        ]
      },
      "vintage": {
        "id": "vintage",
        "label": "Vintage",
        "labelZh": "复古",
        "classes": [
          "bg-[#2d2d2d]/20",
          "rotate-[-0.3deg]",
          "border-y border-dashed border-[#2d2d2d]/30"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": false,
        "type": "children"
      }
    ],
    "states": {}
  },
  "scrapbookFrame": {
    "id": "scrapbookFrame",
    "name": "Scrapbook Frame",
    "nameZh": "剪贴簿相框",
    "description": "Photo frame with scrapbook decoration",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-white",
        "border-2 border-[#2d2d2d]",
        "transition-all duration-200 ease-in-out",
        "relative"
      ]
    },
    "parameters": [
      {
        "id": "visible",
        "label": "Visible",
        "labelZh": "可见",
        "type": "boolean",
        "default": true,
        "trueClasses": "opacity-100",
        "falseClasses": "opacity-0"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "p-3 md:p-4",
          "shadow-[5px_5px_0px_#2d2d2d]",
          "rotate-[0.5deg]"
        ]
      },
      "polaroid": {
        "id": "polaroid",
        "label": "Polaroid",
        "labelZh": "拍立得",
        "classes": [
          "p-3 pb-12 md:p-4 md:pb-16",
          "shadow-[4px_4px_0px_#2d2d2d]",
          "rotate-[-1deg]"
        ]
      },
      "vintage": {
        "id": "vintage",
        "label": "Vintage",
        "labelZh": "复古",
        "classes": [
          "p-4 md:p-5",
          "border-[#2d2d2d]/60",
          "bg-[#f5f0e8]",
          "shadow-[4px_4px_0px_#9b59b6]",
          "rotate-[1deg]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Photo here",
        "type": "children"
      },
      {
        "id": "caption",
        "label": "Caption",
        "labelZh": "标题",
        "required": false,
        "default": "Summer 2024",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:rotate-0",
        "hover:-translate-y-1",
        "hover:shadow-[7px_7px_0px_#2d2d2d]"
      ]
    }
  }
}
```

## 示例提示词

### 拼贴艺术杂志页面

杂志拼贴风格的创意页面，带有旋转卡片、和纸胶带装饰和混搭字体

```
Use Collage Art style to create a zine-style page:
1. Background: aged paper #f5f0e8 with torn paper scrap decorations (clip-path polygon)
2. Hero: mixed fonts (serif title + sans subtitle + mono caption), random rotations on each line using rotate-[Xdeg] Tailwind class
3. Cards: hard offset shadows in different colors, each card rotated differently with rotate-[Xdeg]
4. Washi tape: repeating-linear-gradient stripe decorations, wrapped in group div for parallax effect
5. Buttons: rotated via rotate-[Xdeg], hover paper-lift effect (scale-105 + rotation change + shadow expand)
6. Form: mixed font labels (serif/sans/mono), dashed border textarea
7. Typography mixes serif, sans-serif, and monospace throughout
```

### SaaS 着陆页

生成 拼贴艺术风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Collage Art style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 拼贴艺术风风格的作品集页面

```
Create a portfolio showcase page using Collage Art style with project grid, about section, contact form, and consistent visual language.
```

