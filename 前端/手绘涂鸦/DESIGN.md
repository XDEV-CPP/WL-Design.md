# 手绘涂鸦风 (Hand-Drawn Doodle)

**Slug**: `hand-drawn-doodle`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 手绘, 涂鸦, 笔记本, 虚线, 标记笔, 胶带, 图钉, expressive, bold, vibrant

---

## 简介

手绘线条、涂鸦插画、不规则形状和手写字体。像在笔记本上随手画出的设计，充满创意和趣味性，传达温暖亲切的手工感。

## 设计理念

Hand-Drawn Doodle 风格模拟手工绘制的质感，营造温暖、亲切、创意十足的视觉体验。

核心理念：
- 笔记本纸张：奶白色背景模拟真实笔记本，带有蓝色横线和红色页边线
- 手绘线条：使用虚线边框模拟手绘笔触，避免精确几何
- 不规则形态：微妙的旋转和偏移营造手工感
- 标记笔配色：红、蓝绿、黄三色标记笔点缀
- 装饰元素：胶带、图钉、回形针、咖啡渍等纸张装饰
- 涂鸦点缀：随手画的星星、波浪线、箭头等装饰

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#2c2c2c`
- **次色 (Secondary)**: `#fffef5`
- **强调色 (Accent)**:
  - Accent 1: `#ff6b6b`
  - Accent 2: `#4ecdc4`
  - Accent 3: `#ffd93d`
  - Accent 4: `#a98d16`

## ✅ 应该做的 (Do's)

- 使用虚线边框（border-dashed）模拟手绘线条
- 使用奶白纸张色 #fffef5 背景
- 使用墨黑 #2c2c2c 作为主色
- 添加微妙旋转（rotate）模拟手绘不规则感
- 使用标记笔配色：红 #ff6b6b、蓝绿 #4ecdc4、黄 #ffd93d
- 使用无衬线字体，保持随意感
- 添加笔记本横线背景
- 使用胶带/图钉/回形针等装饰元素

## ❌ 不应该做的 (Don'ts)

- 禁止使用精确的几何形状和直角（rounded-none）
- 禁止使用渐变效果
- 禁止使用精确阴影（shadow-md 等）
- 禁止使用等宽字体
- 禁止使用实线边框（border-solid）
- 禁止使用大圆角（rounded-lg 及以上）

## AI 开发规则

```
You are a Hand-Drawn Doodle design style frontend development expert. All generated code must strictly follow these constraints:

## 绝对禁止

- 禁止使用精确的几何形状和直角（rounded-none）
- 禁止使用渐变效果
- 禁止使用精确阴影（shadow-md 等）
- 禁止使用等宽字体
- 禁止使用实线边框（border-solid）
- 禁止使用大圆角（rounded-lg 及以上）

## 必须遵守

- 使用虚线边框（border-dashed）模拟手绘线条
- 使用奶白纸张色 #fffef5 背景
- 使用墨黑 #2c2c2c 作为主色
- 添加微妙旋转（rotate）模拟手绘不规则感
- 使用标记笔配色：红 #ff6b6b、蓝绿 #4ecdc4、黄 #ffd93d
- 使用无衬线字体，保持随意感
- 添加笔记本横线背景
- 使用胶带/图钉/回形针等装饰元素

## Color Palette

Primary:
- Ink Black: #2c2c2c (text, borders)
- Paper White: #fffef5 (backgrounds)
- Red Marker: #ff6b6b (accents, highlights)
- Teal Marker: #4ecdc4 (shadows, accents)
- Yellow Marker: #ffd93d (highlights, tape)

## Special Elements

- Notebook line backgrounds (repeating-linear-gradient)
- Red margin line decorations
- Wavy underlines (text-decoration-style: wavy)
- Marker highlight effects
- Tape, pushpin, and paperclip decorations on cards
- Subtle element rotations for sketchy feel
- Spiral binding holes on left edge
- Coffee stain ring decorations
- Hand-drawn stars and squiggles via SVG

## Animation & Interaction Rules

- Stop-Motion Jitter: hover 通过微小旋转与位移制造手绘颤动感，避免平滑机械运动。
- Ink Filling: 可增强边框粗细或颜色对比来模拟“补笔”，但仍保持 border-dashed 手绘语义。
- Offset Smudge: 仅使用硬边偏移阴影，hover 时改变偏移量与标记笔颜色，像二次描边。
- Paper Press: active 状态压平阴影并轻微缩放（如 scale-[0.98]），呈现手指按纸反馈。
```

## 全局 CSS

```css
/* Hand-Drawn Doodle Global Styles */

:root {
  --doodle-ink: #2c2c2c;
  --doodle-paper: #fffef5;
  --doodle-red: #ff6b6b;
  --doodle-teal: #4ecdc4;
  --doodle-yellow: #ffd93d;
}

/* Notebook lines background */
.doodle-lines {
  background-image: repeating-linear-gradient(
    transparent,
    transparent 31px,
    rgba(168, 200, 232, 0.35) 31px,
    rgba(168, 200, 232, 0.35) 32px
  );
}

/* Red margin line */
.doodle-margin::before {
  content: "";
  position: absolute;
  left: 120px;
  top: 0;
  bottom: 0;
  width: 1px;
  background-color: rgba(255, 107, 107, 0.2);
}

/* Squiggly underline */
.doodle-underline {
  text-decoration: underline;
  text-decoration-style: wavy;
  text-decoration-color: var(--doodle-red);
  text-underline-offset: 4px;
}

/* Marker highlight */
.doodle-highlight {
  background: linear-gradient(
    104deg,
    transparent 0.9%,
    rgba(255, 217, 61, 0.3) 2.4%,
    rgba(255, 217, 61, 0.2) 97.1%,
    transparent 98.2%
  );
  padding: 0 4px;
}

/* Tape decoration */
.doodle-tape {
  position: relative;
}
.doodle-tape::before {
  content: "";
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%) rotate(-3deg);
  width: 60px;
  height: 20px;
  background-color: rgba(255, 217, 61, 0.4);
  border-radius: 1px;
}

/* Sketchy rotation */
.doodle-tilt-left { transform: rotate(-1.5deg); }
.doodle-tilt-right { transform: rotate(1.5deg); }

/* Spiral binding holes */
.doodle-binding-holes::before {
  content: "";
  position: absolute;
  left: 50px;
  top: 0;
  bottom: 0;
  width: 16px;
  background-image: radial-gradient(circle, transparent 5px, transparent 5px),
    repeating-linear-gradient(
      transparent,
      transparent 60px,
      rgba(44, 44, 44, 0.08) 60px,
      rgba(44, 44, 44, 0.08) 76px,
      transparent 76px
    );
}
```

## 组件示例

### 按钮

Hand-Drawn Doodle 风格按钮 - 虚线边框标记笔阴影

```jsx
<button className="
  px-6 py-3
  bg-[#fffef5] text-[#2c2c2c]
  font-sans font-bold tracking-widest uppercase
  rounded-sm
  border-2 border-dashed border-[#2c2c2c]
  shadow-[4px_4px_0px_#ff6b6b]
  hover:bg-[#2c2c2c] hover:text-[#fffef5]
  hover:-translate-y-1 hover:translate-x-[1px]
  hover:rotate-[1deg]
  hover:shadow-[6px_6px_0px_#4ecdc4]
  active:translate-x-[3px] active:translate-y-[3px]
  active:shadow-none active:scale-[0.98] active:rotate-0
  transition-all duration-150 ease-linear
">
  Doodle!
</button>
```

### 卡片

Hand-Drawn Doodle 风格卡片 - 笔记本纸张虚线边框

```jsx
<div className="
  group
  p-8
  bg-[#fffef5]
  border-[3px] border-dashed border-[#2c2c2c]
  rounded-sm
  shadow-[5px_5px_0px_#ffd93d]
  hover:-translate-y-1 hover:rotate-[-1deg]
  hover:shadow-[8px_8px_0px_#ff6b6b]
  transition-all duration-150 ease-linear
">
  <h3 className="text-3xl font-sans font-black text-[#2c2c2c] mb-3 transform -skew-x-3 group-hover:skew-x-0 transition-transform duration-150">
    Sketch Note
  </h3>
  <p className="text-[#2c2c2c]/70 font-sans font-semibold leading-relaxed group-hover:text-[#2c2c2c] transition-colors duration-150">
    Scribbled with love, coffee, and a perfectly imperfect process.
  </p>
  <div className="mt-4 h-1 w-1/2 bg-[#4ecdc4] transform -rotate-1 transition-all duration-200 group-hover:w-full group-hover:bg-[#ff6b6b]" />
</div>
```

### 输入框

Hand-Drawn Doodle 风格输入框 - 虚线边框纸张背景

```jsx
<input
  type="text"
  placeholder="Scribble here..."
  className="
    w-full px-4 py-3
    bg-[#fffef5]
    border-2 border-dashed border-[#2c2c2c]
    rounded-sm
    text-[#2c2c2c] placeholder-[#2c2c2c]/30
    font-sans
    focus:border-[#ff6b6b]
    focus:shadow-[2px_2px_0px_#ffd93d]
    focus:outline-none
    transition-all duration-200
  "
/>
```

### Hero 区块

Hand-Drawn Doodle 风格 Hero - 笔记本背景涂鸦装饰

```jsx
<section className="
  min-h-screen
  flex items-center justify-center
  bg-[#fffef5]
  relative overflow-hidden
" style={{
  backgroundImage: 'repeating-linear-gradient(transparent, transparent 31px, rgba(168,200,232,0.35) 31px, rgba(168,200,232,0.35) 32px)'
}}>
  {/* Red margin line */}
  <div className="absolute left-[120px] top-0 bottom-0 w-px bg-[#ff6b6b]/20" />
  <div className="relative z-10 text-center px-6">
    <h1 className="text-6xl md:text-8xl font-sans font-black text-[#2c2c2c] mb-2 rotate-[-1.5deg]">
      Doodle
    </h1>
    <h2 className="text-4xl md:text-6xl font-sans font-bold text-[#ff6b6b] -mt-2 mb-6 rotate-[1deg]">
      & Sketch
    </h2>
    <p className="text-lg text-[#2c2c2c]/50 font-sans mb-8">
      Hand-crafted interfaces with creative charm
    </p>
    <button className="
      px-10 py-4
      bg-[#2c2c2c] text-[#fffef5]
      font-sans font-semibold tracking-wide
      rounded-sm
      border-2 border-dashed border-[#2c2c2c]
      shadow-[4px_4px_0px_#4ecdc4]
      hover:translate-x-[1px] hover:translate-y-[1px]
      hover:shadow-[2px_2px_0px_#4ecdc4]
      hover:rotate-[-0.5deg]
      transition-all duration-200
    ">
      Start Drawing
    </button>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-[#2c2c2c]",
    "radius": "rounded-sm",
    "style": "border-dashed"
  },
  "shadow": {
    "sm": "shadow-[2px_2px_0px_#4ecdc4]",
    "md": "shadow-[3px_3px_0px_#4ecdc4]",
    "lg": "shadow-[4px_4px_0px_#4ecdc4]",
    "none": "shadow-none",
    "hover": "hover:shadow-[6px_6px_0px_#4ecdc4]",
    "focus": "focus:shadow-[2px_2px_0px_#ffd93d]",
    "colored": {
      "red": "shadow-[4px_4px_0px_#ff6b6b]",
      "teal": "shadow-[4px_4px_0px_#4ecdc4]",
      "yellow": "shadow-[4px_4px_0px_#ffd93d]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-200 ease-in-out",
    "active": "active:translate-x-[2px] active:translate-y-[2px] active:shadow-none",
    "hoverTranslate": "hover:translate-x-[1px] hover:translate-y-[1px]"
  },
  "typography": {
    "heading": "font-sans font-bold",
    "body": "font-sans",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl lg:text-8xl",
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
      "primary": "bg-[#fffef5]",
      "secondary": "bg-[#f8f7f0]",
      "accent": [
        "bg-[#ff6b6b]",
        "bg-[#4ecdc4]",
        "bg-[#ffd93d]"
      ]
    },
    "text": {
      "primary": "text-[#2c2c2c]",
      "secondary": "text-[#ff6b6b]",
      "muted": "text-[#2c2c2c]/45"
    },
    "button": {
      "primary": "bg-[#2c2c2c] text-[#fffef5] shadow-[3px_3px_0px_#ff6b6b]",
      "secondary": "bg-[#ff6b6b] text-[#fffef5] shadow-[3px_3px_0px_#4ecdc4]",
      "danger": "bg-[#ff6b6b] text-[#fffef5]"
    }
  },
  "forbidden": {
    "classes": [
      "bg-gradient-to-r",
      "bg-gradient-to-b",
      "bg-gradient-to-br",
      "shadow-md",
      "shadow-lg",
      "shadow-xl",
      "font-mono",
      "backdrop-blur",
      "backdrop-blur-sm",
      "rounded-none",
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-full",
      "border-solid"
    ],
    "patterns": [
      "^bg-gradient-",
      "^shadow-(?:sm|md|lg|xl|2xl)$",
      "^font-mono$",
      "^backdrop-blur",
      "^rounded-(?:none|lg|xl|2xl|full)$"
    ],
    "reasons": {
      "bg-gradient-to-r": "Hand-Drawn Doodle uses flat marker colors only, no gradients",
      "shadow-md": "Hand-Drawn Doodle uses hard offset shadows (shadow-[Npx_Npx_0px_color]) to mimic marker strokes",
      "font-mono": "Hand-Drawn Doodle uses casual sans-serif fonts, never technical monospace",
      "backdrop-blur": "Hand-Drawn Doodle is opaque notebook paper, no blur or glass effects",
      "rounded-none": "Hand-Drawn Doodle uses rounded-sm for a slightly imprecise hand-drawn feel",
      "rounded-lg": "Hand-Drawn Doodle uses rounded-sm only - larger radii look too polished",
      "border-solid": "Hand-Drawn Doodle uses border-dashed to simulate hand-drawn line strokes"
    }
  },
  "required": {
    "button": [
      "rounded-sm",
      "font-sans",
      "font-semibold",
      "border-2",
      "border-dashed",
      "transition-all",
      "duration-200",
      "ease-in-out"
    ],
    "card": [
      "rounded-sm",
      "bg-[#fffef5]",
      "border-2",
      "border-dashed",
      "border-[#2c2c2c]",
      "shadow-[4px_4px_0px_#4ecdc4]"
    ],
    "input": [
      "rounded-sm",
      "border-2",
      "border-dashed",
      "border-[#2c2c2c]",
      "bg-[#fffef5]",
      "font-sans",
      "focus:outline-none",
      "focus:border-[#ff6b6b]",
      "focus:shadow-[2px_2px_0px_#ffd93d]"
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
    "description": "Hand-drawn button with dashed border, marker-color shadow, and slight tilt on hover",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-semibold",
        "tracking-wide",
        "rounded-sm",
        "border-2 border-dashed",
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
            "classes": "px-3 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2 md:px-6 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-6 py-3 md:px-8 md:py-4 text-base md:text-lg"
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
        "label": "Ink",
        "labelZh": "墨色",
        "classes": [
          "bg-[#2c2c2c] text-[#fffef5]",
          "border-[#2c2c2c]",
          "shadow-[3px_3px_0px_#ff6b6b]"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Red Marker",
        "labelZh": "红色标记",
        "classes": [
          "bg-[#ff6b6b] text-[#fffef5]",
          "border-[#2c2c2c]",
          "shadow-[3px_3px_0px_#4ecdc4]"
        ]
      },
      "teal": {
        "id": "teal",
        "label": "Teal Marker",
        "labelZh": "蓝绿标记",
        "classes": [
          "bg-[#4ecdc4] text-[#fffef5]",
          "border-[#2c2c2c]",
          "shadow-[3px_3px_0px_#ffd93d]"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Sketch",
        "labelZh": "素描",
        "classes": [
          "bg-transparent text-[#2c2c2c]",
          "border-[#2c2c2c]",
          "shadow-[2px_2px_0px_#ffd93d]"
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
        "default": "Doodle!",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:translate-x-[1px] hover:translate-y-[1px]",
        "hover:shadow-[2px_2px_0px_#ff6b6b]",
        "hover:rotate-[-0.5deg]"
      ],
      "active": [
        "active:translate-x-[2px] active:translate-y-[2px] active:shadow-none"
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
    "description": "Notebook-paper card with dashed border, marker shadow, and pushpin/tape decorations",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fffef5]",
        "rounded-sm",
        "border-2 border-dashed border-[#2c2c2c]",
        "shadow-[4px_4px_0px_#4ecdc4]",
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
            "classes": "p-3 md:p-5"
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
        "trueClasses": "hover:-translate-y-1 cursor-pointer"
      },
      {
        "id": "tilted",
        "label": "Tilted",
        "labelZh": "倾斜",
        "type": "boolean",
        "default": false,
        "trueClasses": "rotate-[1deg]"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "red": {
        "id": "red",
        "label": "Red Marker",
        "labelZh": "红色标记",
        "classes": [
          "shadow-[4px_4px_0px_#ff6b6b]"
        ]
      },
      "yellow": {
        "id": "yellow",
        "label": "Yellow Marker",
        "labelZh": "黄色标记",
        "classes": [
          "shadow-[4px_4px_0px_#ffd93d]"
        ]
      },
      "teal": {
        "id": "teal",
        "label": "Teal Marker",
        "labelZh": "蓝绿标记",
        "classes": [
          "shadow-[4px_4px_0px_#4ecdc4]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Sketch Note",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Scribbled with love and creativity",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[6px_6px_0px_#4ecdc4]",
        "hover:rotate-[0.5deg]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Notebook-style input with dashed border on paper background",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-sm",
        "border-2 border-dashed border-[#2c2c2c]",
        "bg-[#fffef5]",
        "text-[#2c2c2c]",
        "placeholder:text-[#2c2c2c]/30",
        "font-sans",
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
            "classes": "px-2 py-1.5 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-3 py-2 md:px-4 md:py-3 text-sm md:text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-3 md:px-5 md:py-4 text-base md:text-lg"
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
      "teal": {
        "id": "teal",
        "label": "Teal",
        "labelZh": "蓝绿",
        "classes": [
          "border-[#4ecdc4]",
          "placeholder:text-[#4ecdc4]/30"
        ]
      },
      "red": {
        "id": "red",
        "label": "Red",
        "labelZh": "红色",
        "classes": [
          "border-[#ff6b6b]",
          "placeholder:text-[#ff6b6b]/30"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Scribble here...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#ff6b6b]",
        "focus:shadow-[2px_2px_0px_#ffd93d]",
        "focus:rotate-[-0.3deg]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "stickyNote": {
    "id": "stickyNote",
    "name": "Sticky Note",
    "nameZh": "便利贴",
    "description": "Sticky note card with slight rotation and shadow",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-sm",
        "font-sans",
        "shadow-[3px_3px_8px_rgba(0,0,0,0.15)]",
        "transition-all duration-200 ease-in-out",
        "relative"
      ]
    },
    "parameters": [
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
            "value": "slight",
            "label": "Slight",
            "labelZh": "微旋",
            "classes": "rotate-[1.5deg]"
          },
          {
            "value": "more",
            "label": "More",
            "labelZh": "更多",
            "classes": "rotate-[3deg]"
          }
        ],
        "default": "slight"
      }
    ],
    "variants": {
      "yellow": {
        "id": "yellow",
        "label": "Yellow",
        "labelZh": "黄色",
        "classes": [
          "bg-[#ffd93d] text-[#2c2c2c]",
          "p-4 md:p-6"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "bg-[#ff6b6b]/80 text-[#fffef5]",
          "p-4 md:p-6"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "bg-[#4ecdc4]/80 text-[#fffef5]",
          "p-4 md:p-6"
        ]
      },
      "green": {
        "id": "green",
        "label": "Green",
        "labelZh": "绿色",
        "classes": [
          "bg-[#a8e6cf] text-[#2c2c2c]",
          "p-4 md:p-6"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Remember this!",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:rotate-0",
        "hover:shadow-[4px_4px_12px_rgba(0,0,0,0.2)]",
        "hover:-translate-y-1"
      ]
    }
  },
  "doodleBorder": {
    "id": "doodleBorder",
    "name": "Doodle Border",
    "nameZh": "涂鸦边框",
    "description": "Container with hand-drawn wavy border effect",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fffef5]",
        "rounded-sm",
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
            "classes": "p-3 md:p-5"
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
          "border-2 border-dashed border-[#2c2c2c]",
          "shadow-[3px_3px_0px_#4ecdc4]"
        ]
      },
      "thick": {
        "id": "thick",
        "label": "Thick",
        "labelZh": "粗线",
        "classes": [
          "border-4 border-dashed border-[#2c2c2c]",
          "shadow-[4px_4px_0px_#ff6b6b]"
        ]
      },
      "dotted": {
        "id": "dotted",
        "label": "Dotted",
        "labelZh": "点线",
        "classes": [
          "border-2 border-dotted border-[#2c2c2c]",
          "shadow-[3px_3px_0px_#ffd93d]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Inside the doodle border",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[5px_5px_0px_#4ecdc4]",
        "hover:rotate-[0.3deg]"
      ]
    }
  },
  "pencilDivider": {
    "id": "pencilDivider",
    "name": "Pencil Divider",
    "nameZh": "铅笔分割线",
    "description": "Horizontal divider with pencil-drawn line aesthetic",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "w-full",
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
          "h-0.5",
          "bg-[#2c2c2c]/60",
          "rotate-[-0.3deg]"
        ]
      },
      "wavy": {
        "id": "wavy",
        "label": "Wavy",
        "labelZh": "波浪",
        "classes": [
          "border-b-2 border-dashed border-[#2c2c2c]/50",
          "rotate-[0.2deg]"
        ]
      },
      "dashed": {
        "id": "dashed",
        "label": "Dashed",
        "labelZh": "虚线",
        "classes": [
          "border-b-2 border-dotted border-[#ff6b6b]/60",
          "rotate-[-0.5deg]"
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
  "sketchBadge": {
    "id": "sketchBadge",
    "name": "Sketch Badge",
    "nameZh": "素描徽章",
    "description": "Badge with hand-drawn dashed border",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inline-flex items-center justify-center",
        "rounded-sm",
        "border-2 border-dashed",
        "font-sans font-bold",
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
            "classes": "w-8 h-8 text-xs"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "w-10 h-10 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "w-14 h-14 text-base"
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
          "bg-[#ff6b6b] text-[#fffef5]",
          "border-[#2c2c2c]",
          "shadow-[2px_2px_0px_#2c2c2c]"
        ]
      },
      "blue": {
        "id": "blue",
        "label": "Blue",
        "labelZh": "蓝色",
        "classes": [
          "bg-[#4ecdc4] text-[#fffef5]",
          "border-[#2c2c2c]",
          "shadow-[2px_2px_0px_#2c2c2c]"
        ]
      },
      "green": {
        "id": "green",
        "label": "Green",
        "labelZh": "绿色",
        "classes": [
          "bg-[#a8e6cf] text-[#2c2c2c]",
          "border-[#2c2c2c]",
          "shadow-[2px_2px_0px_#2c2c2c]"
        ]
      },
      "orange": {
        "id": "orange",
        "label": "Orange",
        "labelZh": "橙色",
        "classes": [
          "bg-[#ffd93d] text-[#2c2c2c]",
          "border-[#2c2c2c]",
          "shadow-[2px_2px_0px_#2c2c2c]"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文字",
        "required": true,
        "default": "!",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:rotate-[-3deg]",
        "hover:scale-110"
      ]
    }
  },
  "notebookList": {
    "id": "notebookList",
    "name": "Notebook List",
    "nameZh": "笔记本列表",
    "description": "List container styled like notebook paper with lines",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#fffef5]",
        "rounded-sm",
        "border-2 border-dashed border-[#2c2c2c]",
        "p-5 md:p-8",
        "font-sans",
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
          "shadow-[3px_3px_0px_#4ecdc4]",
          "border-l-[6px] border-l-[#ff6b6b]"
        ]
      },
      "grid": {
        "id": "grid",
        "label": "Grid",
        "labelZh": "网格",
        "classes": [
          "shadow-[3px_3px_0px_#ffd93d]",
          "border-l-[6px] border-l-[#4ecdc4]"
        ]
      },
      "dotted": {
        "id": "dotted",
        "label": "Dotted",
        "labelZh": "点线",
        "classes": [
          "shadow-[3px_3px_0px_#ff6b6b]",
          "border-dotted",
          "border-l-[6px] border-l-[#ffd93d]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "List items here...",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-[5px_5px_0px_#4ecdc4]"
      ]
    }
  }
}
```

## 示例提示词

### 手绘涂鸦着陆页

笔记本风格的创意着陆页，带涂鸦装饰

```
Use Hand-Drawn Doodle style to create a landing page:
1. Background: paper-white with notebook lines and red margin
2. Title: bold sans-serif with subtle rotation like handwriting
3. Cards: dashed borders with marker-color shadows, tape/pin decorations
4. Use only marker colors (red, teal, yellow) for accents
5. Add notebook elements: spiral holes, coffee stains, tape strips
6. Overall hand-crafted, sketchy, creative notebook feel
```

### SaaS 着陆页

生成 手绘涂鸦风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Hand-Drawn Doodle style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 手绘涂鸦风风格的作品集页面

```
Create a portfolio showcase page using Hand-Drawn Doodle style with project grid, about section, contact form, and consistent visual language.
```

