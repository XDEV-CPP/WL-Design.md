# 视觉小说风 (Visual Novel)

**Slug**: `visual-novel`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 视觉小说, ADV对话框, 铭牌, 立绘, 选项, 游戏UI, 交互故事, 装饰边角, modern, contemporary

---

## 简介

借鉴ADV视觉小说游戏UI的设计风格，半透明对话框面板、角色铭牌徽章、装饰性边角框线、分支选项按钮和存档界面，打造沉浸式交互故事体验。

## 设计理念

Visual Novel 风格源于日本ADV（Adventure）视觉小说游戏的UI设计，强调叙事沉浸感和角色互动。

核心理念：
- ADV对话框系统：底部固定半透明暗色面板，承载角色对话文字
- 角色铭牌徽章：对话框上方的彩色小标签，标识说话角色
- 装饰性边角框线：对话面板四角的L形装饰线条，营造精致画框感
- 分支选项按钮：居中排列的毛玻璃按钮，代表故事分支
- 场景氛围渲染：通过天空渐变、剪影、柔光营造时间和情感氛围
- 存档界面设计：带装饰边角的暗色面板，包含输入框和操作按钮

设计原则：
- 视觉一致性：所有组件必须遵循统一的视觉语言，从色彩到字体到间距保持谐调
- 层次分明：通过颜色深浅、字号大小、留白空间建立清晰的信息层级
- 交互反馈：每个可交互元素都必须有明确的 hover、active、focus 状态反馈
- 响应式适配：设计必须在移动端、平板、桌面端上保持一致的体验
- 无障碍性：确保色彩对比度符合 WCAG 2.1 AA 标准，所有交互元素可键盘访问

## 配色方案

- **主色 (Primary)**: `#4a5568`
- **次色 (Secondary)**: `#f7fafc`
- **强调色 (Accent)**:
  - Accent 1: `#6366f1`
  - Accent 2: `#ec4899`
  - Accent 3: `#10b981`
  - Accent 4: `#d948bb`

## ✅ 应该做的 (Do's)

- 使用半透明暗色面板 bg-[#1a202c]/85 作为对话框
- 使用半透明亮色面板 bg-white/70 作为信息卡片
- 所有面板添加毛玻璃效果 backdrop-blur-md
- 使用衬线字体 font-serif 用于叙事/对话文本
- 使用无衬线字体 font-sans 用于UI标签和按钮
- 添加角色铭牌徽章（彩色小标签 inline-block px-3 py-0.5 bg-[color] rounded-sm）
- 对话面板添加L形装饰边角（border-l/t/r/b 组合）
- 使用圆角 rounded-lg 保持柔和界面感

## ❌ 不应该做的 (Don'ts)

- 禁止使用粗重的野蛮主义边框（border-4+）
- 禁止使用霓虹灯 RGB 分离阴影效果
- 禁止使用像素艺术风格或等宽字体用于主内容
- 禁止使用纯黑背景 bg-black
- 禁止使用全大写加宽字距的终端风格文字

## AI 开发规则

```
You are a Visual Novel design style frontend development expert. All generated code must strictly follow these constraints:

## 绝对禁止

- 禁止使用粗重的野蛮主义边框（border-4+）
- 禁止使用霓虹灯 RGB 分离阴影效果
- 禁止使用像素艺术风格或等宽字体用于主内容
- 禁止使用纯黑背景 bg-black
- 禁止使用全大写加宽字距的终端风格文字

## 必须遵守

- 使用半透明暗色面板 bg-[#1a202c]/85 作为对话框
- 使用半透明亮色面板 bg-white/70 作为信息卡片
- 所有面板添加毛玻璃效果 backdrop-blur-md
- 使用衬线字体 font-serif 用于叙事/对话文本
- 使用无衬线字体 font-sans 用于UI标签和按钮
- 添加角色铭牌徽章（彩色小标签 inline-block px-3 py-0.5 bg-[color] rounded-sm）
- 对话面板添加L形装饰边角（border-l/t/r/b 组合）
- 使用圆角 rounded-lg 保持柔和界面感

## Color Palette

Primary:
- Slate: #4a5568 (text, borders)
- Light BG: #f7fafc (page background)
- Dark Panel: #1a202c (dialog backgrounds at /85 or /90 opacity)
- Indigo: #6366f1 (primary accent, nameplates, borders)
- Pink: #ec4899 (secondary accent, alternate nameplates)
- Emerald: #10b981 (tertiary accent, alternate nameplates)

## Unique Elements

- ADV-format dialogue panel: dark semi-transparent panel fixed to bottom with ornate corner decorations and character nameplate
- Character nameplate badges: small colored rectangle positioned overlapping the card border (absolute -top-3 left-6)
- Ornate corner decorations: L-shaped border patterns (border-l + border-t) at panel corners
- Choice button grid: full-width frosted glass buttons with ChevronRight icon and left-aligned text
- Scene background: sky gradient with character silhouettes (rounded-t-full ellipse shapes)
- Save screen panel: dark panel with ornate corners, form inputs, and dual action buttons

## Animation & Interaction Rules
- Dialogue Focus: 模拟游戏中的"选择支"。悬停选项按钮时，通过加深背景模糊（`backdrop-blur`）并叠加一层非常微弱的白色或主题色渐变（如 `hover:bg-white/10`），营造出选项被聚光灯照亮的沉浸感。
- Cursor Prompt: 悬停时，在文本的左侧利用隐藏元素浮现一个小小的指示符（如 ▶ 或 ✦），并带有轻微的位移动画（`opacity-0 -translate-x-2 group-hover:opacity-100 group-hover:translate-x-0`），高度还原视觉小说的 UI 特征。
- Sprite Breathing: 过渡动画必须极其平滑（`duration-300 ease-in-out`）。卡片悬停时，可以有极其微小且缓慢的上浮（`hover:-translate-y-0.5`），模拟游戏角色立绘（Sprite）呼吸的动作。
- Story Text: 点击（`:active`）时，选项框可以稍微横向移动（`active:translate-x-2`）以示确认，而不是传统的下沉。
```

## 全局 CSS

```css
/* Visual Novel Global Styles */

:root {
  --vn-slate: #4a5568;
  --vn-light: #f7fafc;
  --vn-indigo: #6366f1;
  --vn-pink: #ec4899;
  --vn-emerald: #10b981;
  --vn-dark: #1a202c;
}

/* Dialog box fade-in */
.vn-dialog {
  animation: vnFadeUp 0.5s ease-out;
}
@keyframes vnFadeUp {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Text typewriter effect */
.vn-typewriter {
  overflow: hidden;
  border-right: 2px solid var(--vn-indigo);
  white-space: nowrap;
  animation: vnType 3s steps(40, end), vnBlink 0.75s step-end infinite;
}
@keyframes vnType {
  from { width: 0; }
  to { width: 100%; }
}
@keyframes vnBlink {
  from, to { border-color: transparent; }
  50% { border-color: var(--vn-indigo); }
}

/* Ornate corner decoration frame */
.vn-ornate-frame {
  position: relative;
}
.vn-ornate-frame::before,
.vn-ornate-frame::after {
  content: "";
  position: absolute;
  width: 16px;
  height: 16px;
  pointer-events: none;
}
.vn-ornate-frame::before {
  top: 8px;
  left: 8px;
  border-left: 2px solid rgba(99, 102, 241, 0.4);
  border-top: 2px solid rgba(99, 102, 241, 0.4);
}
.vn-ornate-frame::after {
  top: 8px;
  right: 8px;
  border-right: 2px solid rgba(99, 102, 241, 0.4);
  border-top: 2px solid rgba(99, 102, 241, 0.4);
}

/* Character nameplate badge */
.vn-nameplate {
  display: inline-block;
  padding: 2px 12px;
  border-radius: 2px;
  font-size: 0.75rem;
  font-weight: 600;
  color: white;
}

/* Choice button hover glow */
.vn-choice:hover {
  box-shadow: 0 0 15px rgba(99, 102, 241, 0.15);
}

/* Scene gradient overlay */
.vn-scene-sunset {
  background: linear-gradient(180deg, #4a6fa5 0%, #7b9cc7 40%, #c4a882 70%, #e8c19a 100%);
}
```

## 组件示例

### 按钮

视觉小说选项按钮，毛玻璃分支选择

```jsx
<button className="group relative w-full px-8 py-4 bg-[#1a202c]/60 backdrop-blur-md text-[#e2e8f0] font-sans text-lg text-left rounded-lg border border-[#6366f1]/30 hover:bg-[#6366f1]/20 hover:border-[#6366f1]/60 hover:text-white hover:-translate-y-0.5 active:translate-x-2 transition-all duration-300 ease-out overflow-hidden">
  {/* 选中高光扫过 */}
  <div className="absolute inset-0 bg-gradient-to-r from-transparent via-white/5 to-transparent -translate-x-full group-hover:translate-x-full transition-transform duration-700 ease-out" />
  <div className="flex items-center gap-3 relative z-10">
    <span className="opacity-0 -translate-x-2 group-hover:opacity-100 group-hover:translate-x-0 text-[#6366f1] transition-all duration-300">
      ▶
    </span>
    <span>"I should go to the rooftop and watch the sunset."</span>
  </div>
</button>
```

### 卡片

ADV对话面板，带铭牌和装饰边角

```jsx
<div className="relative mt-6">
  {/* 角色名牌 */}
  <div className="absolute -top-4 left-6 px-6 py-1.5 bg-gradient-to-r from-[#6366f1] to-[#4f46e5] rounded-t-md rounded-br-md shadow-[0_4px_10px_rgba(99,102,241,0.3)] z-10">
    <span className="text-white font-sans font-bold tracking-wide">Sakura</span>
  </div>

  {/* 对话主面板 */}
  <div className="group bg-[#1a202c]/85 backdrop-blur-xl rounded-xl p-8 pt-10 border border-[#6366f1]/20 shadow-[0_8px_32px_rgba(0,0,0,0.5)] hover:border-[#6366f1]/40 hover:bg-[#1a202c]/90 hover:-translate-y-0.5 transition-all duration-500 ease-out cursor-text">
    {/* L形装饰边角 */}
    <div className="absolute top-3 left-3 w-4 h-4 border-l border-t border-[#6366f1]/30" />
    <div className="absolute top-3 right-3 w-4 h-4 border-r border-t border-[#6366f1]/30" />
    <div className="absolute bottom-3 left-3 w-4 h-4 border-l border-b border-[#6366f1]/30" />
    <div className="absolute bottom-3 right-3 w-4 h-4 border-r border-b border-[#6366f1]/30" />
    <div className="absolute bottom-4 right-6 opacity-0 group-hover:opacity-100 group-hover:animate-bounce text-[#6366f1] transition-opacity duration-300">
      ▼
    </div>
    <p className="text-white/90 font-serif text-xl leading-relaxed tracking-wide">
      "The cherry blossoms are beautiful this time of year... Do you think we'll be able to see them together again next spring?"
    </p>
  </div>
</div>
```

### 输入框

存档界面输入框，暗色毛玻璃风格

```jsx
<input
  type="text"
  placeholder="Enter your name..."
  className="
    w-full px-4 py-3
    bg-white/[0.06]
    border border-[#6366f1]/20
    rounded-lg
    text-white placeholder-white/25
    font-sans
    backdrop-blur-sm
    focus:border-[#6366f1]/50
    focus:shadow-[0_0_12px_#6366f120]
    focus:outline-none
    transition-all duration-300
  "
/>
```

### Hero 区块

ADV场景Hero，带天空渐变、角色剪影和底部对话面板

```jsx
<section className="min-h-[85vh] flex flex-col relative">
  <!-- Scene background with sky gradient -->
  <div className="flex-1 relative flex items-center justify-center px-6 pt-12"
    style={{ background: "linear-gradient(180deg, #4a6fa5 0%, #7b9cc7 40%, #c4a882 70%, #e8c19a 100%)" }}>
    <!-- Character silhouettes -->
    <div className="absolute bottom-0 left-[15%] w-40 h-72 bg-[#2d3748]/10 rounded-t-full" />
    <div className="absolute bottom-0 right-[18%] w-36 h-64 bg-[#2d3748]/[0.06] rounded-t-full" />
    <!-- Title floating in sky -->
    <div className="text-center relative z-10">
      <h1 className="text-5xl md:text-7xl font-serif text-white/90 drop-shadow-sm">Visual Novel</h1>
      <p className="text-white/50 font-sans text-sm tracking-[0.3em] uppercase">Interactive Storytelling</p>
    </div>
  </div>
  <!-- ADV dialogue panel at bottom -->
  <div className="bg-[#1a202c]/90 backdrop-blur-md border-t border-[#6366f1]/20 px-6 py-6 relative">
    <!-- Ornate corner decorations -->
    <div className="absolute top-3 left-3 w-4 h-4 border-l-2 border-t-2 border-[#6366f1]/40" />
    <div className="absolute top-3 right-3 w-4 h-4 border-r-2 border-t-2 border-[#6366f1]/40" />
    <div className="absolute bottom-3 left-3 w-4 h-4 border-l-2 border-b-2 border-[#6366f1]/40" />
    <div className="absolute bottom-3 right-3 w-4 h-4 border-r-2 border-b-2 border-[#6366f1]/40" />
    <div className="max-w-4xl mx-auto">
      <div className="inline-block px-4 py-1 bg-[#6366f1] rounded-sm mb-3">
        <span className="text-white text-sm font-sans font-semibold">Narrator</span>
      </div>
      <p className="text-white/85 font-serif text-lg leading-relaxed">
        "The story begins on a quiet spring morning..."
      </p>
    </div>
  </div>
</section>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-[#4a5568]/10",
    "radius": "rounded-lg",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-lg",
    "none": "shadow-none",
    "hover": "hover:shadow-lg",
    "focus": "focus:shadow-[0_0_12px_#6366f120]",
    "colored": {
      "indigo": "shadow-[0_0_15px_#6366f115]",
      "pink": "shadow-[0_0_15px_#ec489915]",
      "emerald": "shadow-[0_0_15px_#10b98115]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300 ease-in-out",
    "active": "active:scale-[0.98]",
    "hoverTranslate": "hover:-translate-y-1",
    "hoverOpacity": "hover:opacity-90"
  },
  "typography": {
    "heading": "font-serif font-medium",
    "body": "font-sans leading-relaxed",
    "mono": "font-mono",
    "sizes": {
      "hero": "text-4xl md:text-6xl lg:text-7xl",
      "h1": "text-3xl md:text-5xl",
      "h2": "text-2xl md:text-3xl",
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
      "primary": "bg-[#f7fafc]",
      "secondary": "bg-white/70",
      "accent": [
        "bg-[#6366f1]",
        "bg-[#ec4899]",
        "bg-[#10b981]"
      ]
    },
    "text": {
      "primary": "text-[#4a5568]",
      "secondary": "text-[#6366f1]",
      "muted": "text-[#4a5568]/50"
    },
    "button": {
      "primary": "bg-[#6366f1] text-white shadow-sm hover:bg-[#6366f1]/90 hover:shadow-[0_0_15px_#6366f130]",
      "secondary": "bg-white/50 text-[#4a5568] backdrop-blur-sm border border-[#6366f1]/25",
      "danger": "bg-[#ec4899] text-white"
    }
  },
  "forbidden": {
    "classes": [
      "border-4",
      "border-8",
      "rounded-none",
      "font-mono",
      "shadow-[3px_0_",
      "shadow-[0_0_30px",
      "bg-[#0a0a0a]",
      "bg-black",
      "text-[#00ffff]",
      "text-[#ff00ff]",
      "uppercase tracking-widest"
    ],
    "patterns": [
      "^border-(?:4|8)$",
      "^rounded-none$",
      "^font-mono$",
      "^shadow-\\[\\d+px_0_#",
      "^bg-(?:black|\\[#0a0a0a\\])$",
      "^text-\\[#(?:00ffff|ff00ff)\\]$"
    ],
    "reasons": {
      "border-4": "Visual Novel uses subtle, thin borders for its elegant aesthetic",
      "rounded-none": "Visual Novel uses rounded-lg for soft UI panels, never sharp edges",
      "font-mono": "Visual Novel uses serif for narrative text and sans-serif for UI, not monospace",
      "bg-black": "Visual Novel uses light or semi-transparent dark backgrounds, never pure black",
      "uppercase tracking-widest": "Visual Novel uses natural case text, not terminal-style uppercase"
    }
  },
  "required": {
    "button": [
      "rounded-lg",
      "font-sans",
      "font-medium",
      "transition-all",
      "duration-300",
      "ease-in-out"
    ],
    "card": [
      "rounded-lg",
      "backdrop-blur-md",
      "border"
    ],
    "input": [
      "rounded-lg",
      "border",
      "font-sans",
      "backdrop-blur-sm",
      "focus:outline-none",
      "focus:border-[#6366f1]/50",
      "focus:shadow-[0_0_12px_#6366f120]"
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
    "description": "Visual novel choice button with frosted glass effect and subtle hover glow",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-sans",
        "font-medium",
        "rounded-lg",
        "transition-all duration-300 ease-in-out"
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
        "label": "Primary",
        "labelZh": "主要",
        "classes": [
          "bg-[#6366f1] text-white",
          "shadow-sm",
          "border border-[#6366f1]/20"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-white/[0.06] text-white/70",
          "border border-white/10",
          "backdrop-blur-sm"
        ]
      },
      "choice": {
        "id": "choice",
        "label": "Choice",
        "labelZh": "选项",
        "classes": [
          "bg-white/50 text-[#4a5568]",
          "border border-[#6366f1]/25",
          "backdrop-blur-sm",
          "text-left"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "bg-[#ec4899] text-white",
          "shadow-sm",
          "border border-[#ec4899]/20"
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
        "default": "Continue",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#6366f1]/10",
        "hover:border-[#6366f1]/40",
        "hover:shadow-[0_0_15px_#6366f115]"
      ],
      "active": [
        "active:scale-[0.98]"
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
    "description": "Semi-transparent dialog panel with frosted glass and optional character nameplate",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-lg",
        "backdrop-blur-md",
        "shadow-sm",
        "transition-all duration-300 ease-in-out",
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
        "id": "ornateCorners",
        "label": "Ornate Corners",
        "labelZh": "装饰边角",
        "type": "boolean",
        "default": false,
        "trueClasses": ""
      }
    ],
    "variants": {
      "light": {
        "id": "light",
        "label": "Light",
        "labelZh": "亮色",
        "classes": [
          "bg-white/70",
          "border border-[#4a5568]/10"
        ]
      },
      "dialog": {
        "id": "dialog",
        "label": "Dialog",
        "labelZh": "对话",
        "classes": [
          "bg-[#1a202c]/85",
          "border border-[#6366f1]/20"
        ]
      },
      "narrator": {
        "id": "narrator",
        "label": "Narrator",
        "labelZh": "旁白",
        "classes": [
          "bg-white/50",
          "border border-[#4a5568]/10"
        ]
      },
      "scene": {
        "id": "scene",
        "label": "Scene Card",
        "labelZh": "场景卡",
        "classes": [
          "bg-white/70",
          "border border-[#6366f1]/15",
          "overflow-hidden"
        ]
      }
    },
    "slots": [
      {
        "id": "nameplate",
        "label": "Nameplate",
        "labelZh": "铭牌",
        "required": false,
        "default": "Sakura",
        "type": "text"
      },
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Chapter 1",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "The story continues...",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:shadow-lg",
        "hover:border-[#6366f1]/30"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Clean input with soft focus glow, designed for character name entry and save screen forms",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "rounded-lg",
        "font-sans",
        "backdrop-blur-sm",
        "focus:outline-none",
        "transition-all duration-300 ease-in-out"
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
      "light": {
        "id": "light",
        "label": "Light",
        "labelZh": "亮色",
        "classes": [
          "bg-white/70",
          "border border-[#4a5568]/20",
          "text-[#4a5568]",
          "placeholder:text-[#4a5568]/40"
        ]
      },
      "dark": {
        "id": "dark",
        "label": "Dark",
        "labelZh": "暗色",
        "classes": [
          "bg-white/[0.06]",
          "border border-[#6366f1]/20",
          "text-white",
          "placeholder:text-white/25"
        ]
      },
      "pink": {
        "id": "pink",
        "label": "Pink",
        "labelZh": "粉色",
        "classes": [
          "bg-white/[0.06]",
          "border border-[#ec4899]/20",
          "text-white",
          "placeholder:text-white/25"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Enter your name...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#6366f1]/50",
        "focus:shadow-[0_0_12px_#6366f120]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  },
  "dialogueBox": {
    "id": "dialogueBox",
    "name": "Dialogue Box",
    "nameZh": "对话框",
    "description": "VN-style dialogue box with semi-transparent background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-lg",
        "backdrop-blur-md",
        "p-5 md:p-8",
        "font-sans",
        "transition-all duration-300 ease-in-out",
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
          "bg-[#1a202c]/85",
          "border border-[#6366f1]/20",
          "text-white/90"
        ]
      },
      "narrator": {
        "id": "narrator",
        "label": "Narrator",
        "labelZh": "旁白",
        "classes": [
          "bg-white/50",
          "border border-[#4a5568]/10",
          "text-[#4a5568]",
          "italic"
        ]
      },
      "thought": {
        "id": "thought",
        "label": "Thought",
        "labelZh": "内心独白",
        "classes": [
          "bg-[#6366f1]/15",
          "border border-[#6366f1]/25",
          "text-white/80",
          "italic"
        ]
      }
    },
    "slots": [
      {
        "id": "speaker",
        "label": "Speaker",
        "labelZh": "说话者",
        "required": false,
        "default": "Sakura",
        "type": "text"
      },
      {
        "id": "message",
        "label": "Message",
        "labelZh": "消息",
        "required": true,
        "default": "The cherry blossoms are beautiful today...",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#6366f1]/35"
      ]
    }
  },
  "choicePanel": {
    "id": "choicePanel",
    "name": "Choice Panel",
    "nameZh": "选项面板",
    "description": "Choice selection panel with hover highlight",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-lg",
        "backdrop-blur-sm",
        "px-5 py-3 md:px-6 md:py-4",
        "font-sans",
        "cursor-pointer",
        "transition-all duration-300 ease-in-out"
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
          "bg-white/50 text-[#4a5568]",
          "border border-[#6366f1]/20"
        ]
      },
      "highlighted": {
        "id": "highlighted",
        "label": "Highlighted",
        "labelZh": "高亮",
        "classes": [
          "bg-[#6366f1]/20 text-white",
          "border border-[#6366f1]/40",
          "shadow-[0_0_15px_#6366f120]"
        ]
      },
      "locked": {
        "id": "locked",
        "label": "Locked",
        "labelZh": "锁定",
        "classes": [
          "bg-white/20 text-white/40",
          "border border-white/10",
          "cursor-not-allowed"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Go to the garden",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#6366f1]/15",
        "hover:border-[#6366f1]/35",
        "hover:shadow-[0_0_12px_#6366f115]"
      ]
    }
  },
  "characterSlot": {
    "id": "characterSlot",
    "name": "Character Slot",
    "nameZh": "角色槽位",
    "description": "Character portrait frame/slot",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-lg",
        "overflow-hidden",
        "transition-all duration-500 ease-in-out",
        "relative"
      ]
    },
    "parameters": [
      {
        "id": "position",
        "label": "Position",
        "labelZh": "位置",
        "type": "select",
        "options": [
          {
            "value": "left",
            "label": "Left",
            "labelZh": "左",
            "classes": "self-start"
          },
          {
            "value": "center",
            "label": "Center",
            "labelZh": "中",
            "classes": "self-center"
          },
          {
            "value": "right",
            "label": "Right",
            "labelZh": "右",
            "classes": "self-end"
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
        "classes": [
          "border-2 border-white/15",
          "shadow-[0_4px_20px_rgba(0,0,0,0.3)]"
        ]
      },
      "active": {
        "id": "active",
        "label": "Active",
        "labelZh": "活跃",
        "classes": [
          "border-2 border-[#6366f1]/40",
          "shadow-[0_4px_25px_#6366f130]",
          "brightness-110"
        ]
      },
      "faded": {
        "id": "faded",
        "label": "Faded",
        "labelZh": "淡出",
        "classes": [
          "border-2 border-white/5",
          "opacity-50",
          "grayscale-[30%]"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Character portrait",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#6366f1]/30",
        "hover:shadow-[0_6px_25px_#6366f120]"
      ]
    }
  },
  "saveSlotCard": {
    "id": "saveSlotCard",
    "name": "Save Slot Card",
    "nameZh": "存档卡片",
    "description": "Save/load slot card with timestamp area",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "rounded-lg",
        "backdrop-blur-md",
        "p-4 md:p-5",
        "font-sans",
        "cursor-pointer",
        "transition-all duration-300 ease-in-out",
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
          "bg-[#1a202c]/70",
          "border border-[#6366f1]/15",
          "text-white/80"
        ]
      },
      "empty": {
        "id": "empty",
        "label": "Empty",
        "labelZh": "空",
        "classes": [
          "bg-white/[0.04]",
          "border border-dashed border-white/15",
          "text-white/30"
        ]
      },
      "current": {
        "id": "current",
        "label": "Current",
        "labelZh": "当前",
        "classes": [
          "bg-[#6366f1]/15",
          "border border-[#6366f1]/30",
          "text-white/90",
          "shadow-[0_0_15px_#6366f115]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Save 01",
        "type": "text"
      },
      {
        "id": "timestamp",
        "label": "Timestamp",
        "labelZh": "时间戳",
        "required": false,
        "default": "2025-01-15 14:30",
        "type": "text"
      },
      {
        "id": "preview",
        "label": "Preview",
        "labelZh": "预览",
        "required": false,
        "default": "Chapter 3 - The Garden",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:border-[#6366f1]/30",
        "hover:shadow-[0_0_12px_#6366f115]"
      ]
    }
  },
  "sceneFade": {
    "id": "sceneFade",
    "name": "Scene Fade",
    "nameZh": "场景渐变",
    "description": "Scene transition overlay panel",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "inset-0",
        "flex items-center justify-center",
        "transition-all duration-700 ease-in-out"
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
      "fadeBlack": {
        "id": "fadeBlack",
        "label": "Fade Black",
        "labelZh": "黑色渐变",
        "classes": [
          "bg-black/80",
          "text-white/60"
        ]
      },
      "fadeWhite": {
        "id": "fadeWhite",
        "label": "Fade White",
        "labelZh": "白色渐变",
        "classes": [
          "bg-white/90",
          "text-[#4a5568]/60"
        ]
      },
      "dissolve": {
        "id": "dissolve",
        "label": "Dissolve",
        "labelZh": "溶解",
        "classes": [
          "bg-[#6366f1]/30",
          "backdrop-blur-lg",
          "text-white/70"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": false,
        "default": "",
        "type": "children"
      }
    ],
    "states": {}
  }
}
```

## 示例提示词

### 视觉小说对话页面

ADV格式的交互对话页面，带铭牌和装饰边角

```
Use Visual Novel style to create an interactive story page:
1. Scene: full-screen sky gradient with character silhouettes at bottom
2. ADV dialog panel: semi-transparent dark panel at bottom with ornate L-shaped corner decorations
3. Character nameplate: colored badge above the dialog box text
4. Choice buttons: full-width frosted glass panels with hover glow and right arrow
5. Cards: scene chapter cards with header image area and nameplate badge overlapping the border
6. Form: save screen with ornate corner frame, dark backdrop, and dual-color labeled inputs
```

### SaaS 着陆页

生成 视觉小说风风格的 SaaS 产品着陆页

```
Create a SaaS landing page using Visual Novel style with hero section, feature grid, testimonials, pricing table, and footer.
```

### 作品集展示

生成 视觉小说风风格的作品集页面

```
Create a portfolio showcase page using Visual Novel style with project grid, about section, contact form, and consistent visual language.
```

