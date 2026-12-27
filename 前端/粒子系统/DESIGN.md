# 粒子系统 (Particle System)

**Slug**: `particle`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: particles, network, connections, floating, tech, nodes, constellation, modern, contemporary, sleek

---

## 简介

深色科技背景上漂浮的粒子网络，以连线、脉冲和轨迹营造数据流动感。适合科技公司、数据可视化、创意作品集。

## 设计理念

A living network of floating particles and connection lines creates a sense of data flowing through space — tech-forward yet organic and mesmerizing.

Core principles:
- Deep dark backgrounds provide the canvas for luminous particle effects
- Particles drift slowly and randomly, forming organic constellations
- Connection lines appear between nearby particles at low opacity
- Foreground content stays clean, readable, and unobstructed
- Cool-toned accents (blue, teal, violet) reinforce the tech atmosphere

## 配色方案

- **主色 (Primary)**: `#0a0e1a`
- **次色 (Secondary)**: `#0f1419`
- **强调色 (Accent)**:
  - Accent 1: `#e0e8ff`
  - Accent 2: `#64c8ff`
  - Accent 3: `#64ffc8`
  - Accent 4: `#a78bfa`

## ✅ 应该做的 (Do's)

- Use deep dark backgrounds (blue-black #0a0e1a or #0f1419)
- Add floating particle elements as background decoration
- Show connection lines between nearby particles at low opacity
- Keep foreground content clean and highly readable
- Use cool-toned accent colors (blue, teal, violet)
- Apply subtle glow effects to particles and key UI elements
- Use backdrop-blur for glass-like card surfaces
- Hover 时强化节点激活感（角落亮点、细边框高光、局部电流光）
- 阴影保持低不透明度大范围扩散，营造星云式幽灵光晕
- 前景组件响应要快（duration-150~200），与背景慢速粒子形成反差

## ❌ 不应该做的 (Don'ts)

- Don't let particles obscure content readability
- Don't use warm or earthy colors for primary palette
- Don't use heavy borders or thick outlines
- Don't use patterns that compete with particle animation
- Don't use light backgrounds
- Don't use conventional box shadows (use glow effects instead)
- Don't let hover glow become solid opaque blocks (must stay airy and translucent)
- Don't apply long bouncy easing to controls (particle UI should feel precise)

## AI 开发规则

```
STYLE: Particle System
TYPE: Deep dark tech aesthetic with floating particle network

## 必须遵守

- Use deep dark backgrounds (blue-black #0a0e1a or #0f1419)
- Add floating particle elements as background decoration
- Show connection lines between nearby particles at low opacity
- Keep foreground content clean and highly readable
- Use cool-toned accent colors (blue, teal, violet)
- Apply subtle glow effects to particles and key UI elements
- Use backdrop-blur for glass-like card surfaces
- Hover 时强化节点激活感（角落亮点、细边框高光、局部电流光）
- 阴影保持低不透明度大范围扩散，营造星云式幽灵光晕
- 前景组件响应要快（duration-150~200），与背景慢速粒子形成反差

## 绝对禁止

- Don't let particles obscure content readability
- Don't use warm or earthy colors for primary palette
- Don't use heavy borders or thick outlines
- Don't use patterns that compete with particle animation
- Don't use light backgrounds
- Don't use conventional box shadows (use glow effects instead)
- Don't let hover glow become solid opaque blocks (must stay airy and translucent)
- Don't apply long bouncy easing to controls (particle UI should feel precise)

COLOR HIERARCHY:
- Background: #0a0e1a (deepest)
- Surface: #0f1419/80 with backdrop-blur
- Border: white/5 or white/10
- Text primary: #e0e8ff
- Text secondary: white/50
- Accent: blue-500, teal-500, violet-500

PARTICLE LAYER:
- Purely decorative, never blocks content
- 50-150 particles, 1-6px size
- Slow random drift animation
- Connection lines at very low opacity

## Animation & Interaction Rules
- Node Excitation: hover 时用细边框高光和角落微亮点表现节点激活与能量注入。
- Nebula Glow: 阴影采用低不透明度大范围蓝青扩散，避免厚重实体阴影。
- Quantum Snap: 前景控件交互用 duration-150~200，保持精确快速反馈。
- Text Illumination: 卡片 hover 时次要文本可从 white/50 提升到 white/70 或亮蓝色。
```

## 全局 CSS

```css
/* Particle System Global Styles */
@keyframes particle-float {
  0%, 100% { transform: translate(0, 0); }
  25% { transform: translate(10px, -15px); }
  50% { transform: translate(-5px, 10px); }
  75% { transform: translate(-10px, -5px); }
}
@keyframes particle-pulse {
  0%, 100% { opacity: 0.3; transform: scale(1); }
  50% { opacity: 0.7; transform: scale(1.5); }
}
@keyframes particle-connect {
  0%, 100% { opacity: 0.1; }
  50% { opacity: 0.3; }
}
/* Particle System Design Tokens */
:root {
  --particle-primary: #0a0e1a;
  --particle-secondary: #0f1419;
  --particle-accent: #e0e8ff;
  --particle-glow: rgba(10, 14, 26, 0.3);
}

.particle-card {
  position: relative;
  overflow: hidden;
}

.particle-card::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.3s ease;
  background: linear-gradient(135deg, rgba(10, 14, 26, 0.05), transparent);
  pointer-events: none;
}

.particle-card:hover::before {
  opacity: 1;
}

.particle-gradient {
  background: linear-gradient(135deg, #0a0e1a, #e0e8ff);
}

.particle-gradient-text {
  background: linear-gradient(135deg, #0a0e1a, #e0e8ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.particle-frosted {
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
  background: rgba(10, 14, 26, 0.08);
}

.particle-accent-corner {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 2rem), calc(100% - 2rem) 100%, 0 100%);
}

.particle-animate-in {
  animation: particle-fade-in 0.5s ease-out both;
}

.particle-focus { outline: 2px solid var(--particle-primary, currentColor); outline-offset: 2px; }

/* Responsive utilities */
@media (prefers-reduced-motion: reduce) {
  .particle-animate-in {
    animation: none;
  }
}

@media (min-width: 768px) {
  .particle-card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }
}

/* Print styles */
@media print {
  .particle-gradient,
  .particle-frosted {
    background: none;
    backdrop-filter: none;
  }
}
```

## 组件示例

### Button

Particle UI 按钮，快速响应并带节点扫光激活

```jsx
// Primary Button
<button className="group relative px-8 py-3 rounded-lg font-mono text-sm uppercase tracking-widest bg-blue-600/10 border border-blue-500/30 text-blue-400 transition-all duration-200 hover:bg-blue-600 hover:text-white hover:shadow-[0_0_20px_rgba(59,130,246,0.4),inset_0_0_10px_rgba(255,255,255,0.2)] active:scale-95 overflow-hidden">
  <span className="absolute inset-0 bg-gradient-to-r from-transparent via-white/20 to-transparent -translate-x-full group-hover:translate-x-full transition-transform duration-500 ease-linear" />
  <span className="relative z-10">Get Started</span>
</button>

// Secondary Button
<button className="px-6 py-3 rounded-lg font-medium text-sm bg-white/5 backdrop-blur border border-white/10 text-white/80 transition-all duration-200 hover:bg-white/10 hover:border-blue-400/30 hover:text-white">
  Learn More
</button>

// Ghost Button
<button className="px-6 py-3 rounded-lg font-medium text-sm text-white/60 transition-all duration-200 hover:text-white hover:bg-white/5">
  View Docs
</button>

```

### Card

深色玻璃卡片，hover 时节点高亮与星云式边缘发光

```jsx
<div className="group relative bg-[#0f1419]/80 backdrop-blur-xl rounded-xl p-8 border border-white/5 transition-all duration-300 hover:border-blue-500/40 hover:bg-[#151b22] hover:shadow-[0_0_40px_rgba(59,130,246,0.1)] overflow-hidden">
  <div className="absolute top-0 right-0 w-2 h-2 bg-blue-400 rounded-full opacity-0 group-hover:opacity-100 group-hover:shadow-[0_0_10px_#60a5fa] transition-opacity duration-300" />
  <div className="absolute bottom-0 left-0 w-2 h-2 bg-teal-400 rounded-full opacity-0 group-hover:opacity-100 group-hover:shadow-[0_0_10px_#2dd4bf] transition-opacity duration-300 delay-75" />
  <div className="flex items-center gap-3 mb-4">
    <div className="w-10 h-10 bg-blue-500/10 border border-blue-500/20 rounded-lg flex items-center justify-center group-hover:bg-blue-500 group-hover:scale-110 transition-all duration-300">
      <span className="text-blue-400 group-hover:text-white transition-colors duration-300">N</span>
    </div>
    <h3 className="text-lg font-semibold text-[#e0e8ff] group-hover:text-white transition-colors duration-200">Feature Title</h3>
  </div>
  <p className="text-white/50 leading-relaxed group-hover:text-white/70 transition-colors duration-200">
    Description with clean readability on deep dark background.
  </p>
</div>
```

### Input

Dark input fields with blue focus glow

```jsx
<div className="space-y-1.5">
  <label className="block text-sm font-medium text-white/60">Email</label>
  <input
    type="email"
    className="w-full px-4 py-3 bg-[#0a0e1a] border border-white/10 rounded-lg text-[#e0e8ff] placeholder:text-white/20 focus:outline-none focus:border-blue-500/50 focus:shadow-[0_0_10px_rgba(59,130,246,0.2)] transition-all duration-300"
    placeholder="you@example.com"
  />
</div>
```

### Navigation

Ultra-minimal dark glass navigation bar

```jsx
<nav className="bg-[#0a0e1a]/90 backdrop-blur-xl border-b border-white/5 px-6 py-4">
  <div className="max-w-7xl mx-auto flex justify-between items-center">
    <span className="text-[#e0e8ff] font-semibold">Brand</span>
    <div className="flex items-center gap-6 text-sm text-white/50">
      <a href="#" className="hover:text-white transition-colors">Features</a>
      <a href="#" className="hover:text-white transition-colors">Pricing</a>
      <button className="px-4 py-2 bg-blue-600 text-white rounded-lg text-sm hover:bg-blue-500 transition-colors">
        Sign Up
      </button>
    </div>
  </div>
</nav>
```

### Hero

Deep dark hero section with particle-friendly background

```jsx
<section className="relative bg-[#0a0e1a] overflow-hidden py-24 px-6">
  {/* Particle layer goes here as absolute-positioned background */}
  <div className="relative z-10 max-w-4xl mx-auto text-center">
    <h1 className="text-4xl md:text-6xl font-semibold text-[#e0e8ff] mb-6">
      Particle System
    </h1>
    <p className="text-lg text-white/50 max-w-2xl mx-auto">
      A living network of floating particles and connection lines.
    </p>
  </div>
</section>
```

### Footer

Minimal dark footer with subtle top border

```jsx
<footer className="bg-[#0a0e1a] border-t border-white/5 py-8 px-6">
  <div className="max-w-6xl mx-auto flex justify-between items-center">
    <span className="text-white/30 text-sm">Brand</span>
    <span className="text-white/20 text-xs">Built with particles</span>
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border",
    "color": "border-white/5",
    "radius": "rounded-xl",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-[0_0_10px_rgba(59,130,246,0.1)]",
    "md": "shadow-[0_0_20px_rgba(59,130,246,0.2)]",
    "lg": "shadow-[0_0_40px_rgba(59,130,246,0.3)]",
    "none": "shadow-none",
    "hover": "hover:shadow-[0_0_20px_rgba(59,130,246,0.15)]",
    "focus": "focus:shadow-[0_0_15px_rgba(59,130,246,0.25)]",
    "colored": {
      "blue": "shadow-[0_0_20px_rgba(59,130,246,0.3)]",
      "teal": "shadow-[0_0_20px_rgba(20,184,166,0.3)]",
      "violet": "shadow-[0_0_20px_rgba(167,139,250,0.3)]"
    }
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:scale-[0.98]",
    "hoverScale": "hover:scale-[1.02]",
    "hoverOpacity": "hover:border-blue-500/20"
  },
  "typography": {
    "heading": "font-sans font-semibold",
    "body": "font-sans text-sm",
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
    "section": "py-16 md:py-24 lg:py-32",
    "container": "px-6 md:px-8 lg:px-12",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-3 md:gap-4",
      "md": "gap-4 md:gap-6",
      "lg": "gap-6 md:gap-10"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#0a0e1a]",
      "secondary": "bg-[#0f1419]",
      "accent": [
        "bg-blue-500/5",
        "bg-teal-500/5",
        "bg-violet-500/5"
      ]
    },
    "text": {
      "primary": "text-[#e0e8ff]",
      "secondary": "text-white/50",
      "muted": "text-white/25"
    },
    "button": {
      "primary": "bg-blue-600 text-white hover:bg-blue-500",
      "secondary": "bg-white/5 text-white/80 border border-white/10 hover:bg-white/10",
      "danger": "bg-red-600/20 text-red-400 border border-red-500/30"
    }
  },
  "forbidden": {
    "classes": [
      "bg-white",
      "bg-gray-50",
      "bg-gray-100",
      "border-black",
      "border-gray-900",
      "shadow-sm",
      "shadow-md",
      "shadow-lg",
      "text-gray-900",
      "text-black"
    ],
    "patterns": [
      "^bg-gray-[1-3]00",
      "^shadow-(sm|md|lg|xl)$",
      "^text-gray-[8-9]00",
      "^text-black"
    ],
    "reasons": {
      "bg-white": "Particle system uses deep dark backgrounds only",
      "bg-gray-50": "Light backgrounds break the particle aesthetic",
      "shadow-sm": "Use glow effects (shadow-[...]) instead of conventional shadows",
      "text-gray-900": "Use light text (#e0e8ff or white/50) on dark backgrounds",
      "text-black": "Dark text is unreadable on dark particle backgrounds"
    }
  },
  "required": {
    "button": [
      "transition-all",
      "duration-200"
    ],
    "card": [
      "rounded-lg",
      "border",
      "border-cyan-500/25"
    ],
    "input": [
      "bg-[#020617]/90",
      "border",
      "border-cyan-500/35",
      "rounded-md",
      "text-cyan-100",
      "focus:border-cyan-300"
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
    "description": "Tech button with neon outline and subtle glow",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-mono uppercase tracking-widest",
        "border transition-all duration-200",
        "focus:outline-none"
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
            "classes": "px-3 py-1.5 text-[11px]"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-2 text-xs"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-2.5 text-sm"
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
        "trueClasses": "w-full justify-center"
      }
    ],
    "variants": {
      "primary": {
        "id": "primary",
        "label": "Primary",
        "labelZh": "主要",
        "classes": [
          "text-cyan-300 border-cyan-400/60 bg-cyan-500/10",
          "shadow-[0_0_12px_rgba(34,211,238,0.22)]"
        ]
      },
      "ghost": {
        "id": "ghost",
        "label": "Ghost",
        "labelZh": "幽灵",
        "classes": [
          "text-cyan-200 border-cyan-500/30 bg-transparent"
        ]
      }
    },
    "slots": [
      {
        "id": "label",
        "label": "Label",
        "labelZh": "文本",
        "required": true,
        "default": "Engage",
        "type": "text"
      },
      {
        "id": "icon",
        "label": "Icon",
        "labelZh": "图标",
        "required": false,
        "type": "icon"
      }
    ],
    "states": {
      "hover": [
        "hover:border-cyan-300 hover:bg-cyan-400/15 hover:shadow-[0_0_20px_rgba(34,211,238,0.3)]"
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
    "description": "Dark data card layered above particle background",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#0b1222]/90 border border-cyan-500/25",
        "rounded-lg p-5",
        "shadow-[0_0_20px_rgba(34,211,238,0.08)]"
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
            "classes": "p-4"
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
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "elevated": {
        "id": "elevated",
        "label": "Elevated",
        "labelZh": "强调",
        "classes": [
          "border-cyan-400/40 shadow-[0_0_24px_rgba(34,211,238,0.16)]"
        ]
      }
    },
    "slots": [
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Particle Node",
        "type": "text"
      },
      {
        "id": "children",
        "label": "Content",
        "labelZh": "内容",
        "required": true,
        "default": "Network connection stable",
        "type": "children"
      }
    ],
    "states": {
      "hover": [
        "hover:border-cyan-400/45 hover:shadow-[0_0_24px_rgba(34,211,238,0.18)]"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark command input with cyan focus state",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full bg-[#020617]/90 border border-cyan-500/35",
        "text-cyan-100 placeholder:text-cyan-400/45",
        "rounded-md focus:outline-none transition-all duration-200"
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
            "classes": "px-4 py-2.5 text-sm"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-5 py-3 text-base"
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
        "labelZh": "占位文本",
        "required": false,
        "default": "Search node...",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-cyan-300 focus:shadow-[0_0_12px_rgba(34,211,238,0.25)]"
      ],
      "disabled": [
        "opacity-50 cursor-not-allowed"
      ]
    }
  }
}
```

## 示例提示词

### 科技公司着陆页

深色背景上粒子网络装饰的科技着陆页

```
Create a tech company landing page using Particle System style:
- Deep blue-black background with floating particles
- Glass-effect navigation bar
- Hero section with large title over particle field
- Feature cards with dark glass surfaces and blue glow hover
- Stats section with glowing numbers
- CTA section with primary blue and secondary glass buttons
```

### 数据可视化面板

带粒子装饰的数据可视化仪表板

```
Create a data visualization dashboard using Particle System style:
- Dark background with subtle particle animation
- Sidebar navigation with glass effect
- Metric cards showing key data points
- Network graph visualization section
- Activity timeline with glowing nodes
```

### 作品集展示页

星座风格粒子连线的个人作品集

```
Create a portfolio page using Particle System style:
- Deep dark background with constellation particle field
- Minimal navigation
- Project cards with dark glass surface and glow hover
- Skills section with node-and-line visualization
- Contact section with blue accent buttons
```

