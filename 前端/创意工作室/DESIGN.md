# 创意工作室风 (Creative Studio)

**Slug**: `studio-bold`
**分类**: 
**类型**: visual
**标签**: 
**关键词**: 工作室, 创意, 作品集, 代理, 品牌, 项目展示, case study, 自由职业, 大胆, 现代

---

## 简介

一种大胆、自信的作品集风格，适合设计工作室、创意机构与自由职业者。超大标题、色彩碰撞、丰富悬停态、客户徽标墙与团队网格——专业但不刻板，充满个性。

## 设计理念

创意工作室风是"设计师为自己做的网站"：把 agency 网站的所有表达欲都放出来，但用克制兜底。

核心理念：
- 大胆即态度：超大字号、全宽色块、满出血图片——不做平静的中性背景，每一屏都在说"这就是我们的品味"
- 悬挂式导航：nav 吸顶但不死贴，hover 时珊瑚色划线或块状标记，让导览本身变成界面表情
- 项目卡片即海报：每张 project card 都是一张小海报——标题占 30% 高度，悬停时上滑、放大、色偏移，告诉浏览者"点我会发生好事"
- 色彩块即分区：不用传统卡片框线，用珊瑚色或浅沙色色块来切功能区域，header 全黑、project 区浅沙、footer 更暗，视觉节奏由背景色驱动
- 证明即信任：客户徽标墙、团队头像网格、引用语块——在不会打断浏览流的节奏中植入社会证明

设计原则：
- 层级靠尺寸和重量，不靠颜色：标题可以大到 text-7xl，副标题用 text-xl font-normal，体量差就是层级差
- 悬停态必须值得等：transition-duration-300、scale-105、shadow-2xl、border 变色，四个同时发生才会让浏览者觉得"这个站点活着"
- 单色背景色块是版式骨架：深色区用 #1A1A1A + #0D0D0D 退到底层，浅色区用 #F5F5F0 做呼吸层，珊瑚色只出现在需要视线着陆的地方
- 留白是奢侈品：section 间距 py-24 起步，让每个色块有充分的呼吸感再换到下一个
- 字体只用无衬线：Inter 或同类，字重用 400-700-900 三个档，不做多层字重混搭

## 配色方案

- **主色 (Primary)**: `#1A1A1A`
- **次色 (Secondary)**: `#FFFFFF`
- **强调色 (Accent)**:
  - Accent 1: `#FF6B6B`
  - Accent 2: `#F5F5F0`
  - Accent 3: `#333333`
  - Accent 4: `#0D0D0D`

## ✅ 应该做的 (Do's)

- 深色背景区 bg-[#1A1A1A] 搭配 text-white，浅色区 bg-[#F5F5F0] 搭配 text-[#1A1A1A]
- 超大 hero 标题 text-6xl md:text-7xl lg:text-8xl font-bold leading-[0.95] tracking-tight text-white，其中部分文字用 text-[#FF6B6B] 高亮
- project card 使用 bg-[#F5F5F0] rounded-none overflow-hidden group，悬停时 group-hover:scale-[1.02] group-hover:shadow-2xl transition-all duration-300
- CTA 按钮使用 bg-[#FF6B6B] text-white font-bold px-8 py-4 text-lg hover:bg-[#E55A5A] hover:shadow-xl hover:-translate-y-0.5 transition-all duration-300
- 客户徽标行：flex flex-wrap justify-center gap-12 py-12 opacity-60 grayscale hover:grayscale-0 transition-all duration-300
- 分割用有色块：两个 section 之间不依赖 border，而是 bg 切换——深色区起、浅色区落、再深色区收尾
- 导航吸顶：fixed top-0 w-full z-50 bg-[#1A1A1A]/95 backdrop-blur-sm border-b border-white/10，hover 项用 text-[#FF6B6B]
- 引用语块 testimonial：max-w-4xl mx-auto text-center italic text-2xl md:text-3xl leading-relaxed text-[#1A1A1A] px-12 py-16

## ❌ 不应该做的 (Don'ts)

- 禁止用小号或标准字号做 hero 标题（< text-5xl）：创意工作室的 hero 必须自带冲击力
- 禁止圆角 rounded-lg 及以上（除非头像）：project card 应当直角干净，圆角会软化自信感
- 禁止衬线字体：所有文本必须无衬线，正文用 font-light 或 font-normal，标题用 font-bold 或 font-black
- 禁止细边框分割：section 切换靠 bg 色块而非 border，色块的切换本身就是分隔符
- 禁止纯白色背景 bg-white：深色区用 #1A1A1A，浅色区用 #F5F5F0，白色只出现在文字上

## AI 开发规则

```
你是一位 Creative Studio（创意工作室风格）设计专家。这是一种大胆、自信的作品集风格，适用于设计工作室、代理机构和自由职业者，灵感来自 Pentagram、IDEO 等顶尖设计机构的网站。

## 绝对禁止

- 禁止用小号或标准字号做 hero 标题（< text-5xl）：创意工作室的 hero 必须自带冲击力
- 禁止圆角 rounded-lg 及以上（除非头像）：project card 应当直角干净，圆角会软化自信感
- 禁止衬线字体：所有文本必须无衬线，正文用 font-light 或 font-normal，标题用 font-bold 或 font-black
- 禁止细边框分割：section 切换靠 bg 色块而非 border，色块的切换本身就是分隔符
- 禁止纯白色背景 bg-white：深色区用 #1A1A1A，浅色区用 #F5F5F0，白色只出现在文字上

## 必须遵守

- 深色背景区 bg-[#1A1A1A] 搭配 text-white，浅色区 bg-[#F5F5F0] 搭配 text-[#1A1A1A]
- 超大 hero 标题 text-6xl md:text-7xl lg:text-8xl font-bold leading-[0.95] tracking-tight text-white，其中部分文字用 text-[#FF6B6B] 高亮
- project card 使用 bg-[#F5F5F0] rounded-none overflow-hidden group，悬停时 group-hover:scale-[1.02] group-hover:shadow-2xl transition-all duration-300
- CTA 按钮使用 bg-[#FF6B6B] text-white font-bold px-8 py-4 text-lg hover:bg-[#E55A5A] hover:shadow-xl hover:-translate-y-0.5 transition-all duration-300
- 客户徽标行：flex flex-wrap justify-center gap-12 py-12 opacity-60 grayscale hover:grayscale-0 transition-all duration-300
- 分割用有色块：两个 section 之间不依赖 border，而是 bg 切换——深色区起、浅色区落、再深色区收尾
- 导航吸顶：fixed top-0 w-full z-50 bg-[#1A1A1A]/95 backdrop-blur-sm border-b border-white/10，hover 项用 text-[#FF6B6B]
- 引用语块 testimonial：max-w-4xl mx-auto text-center italic text-2xl md:text-3xl leading-relaxed text-[#1A1A1A] px-12 py-16

## 绝对规则
- 背景：hero 和页脚使用深色 #1A1A1A；内容区块使用暖沙色 #F5F5F0；页脚底部使用更深的 #0D0D0D
- 正文：使用 font-sans 与 font-light 或 font-normal，颜色继承所在区块的背景设定
- 标题：使用 font-bold 或 font-black，字号至少从 text-5xl 起
- 珊瑚色 #FF6B6B 是唯一强调色，用于标题重点、CTA、悬停提示和当前导航项
- 所有区块都采用色块：通过切换背景色分隔内容，不用边框分隔
- 项目卡片：使用 bg-[#F5F5F0] rounded-none；悬停时 scale-[1.02]、shadow-2xl，并将标题切换为珊瑚色
- CTA 按钮：使用 bg-[#FF6B6B] text-white font-bold；悬停时切换为 bg-[#E55A5A]，添加 shadow-xl，并应用 -translate-y-0.5
- 导航：固定在顶部，使用 fixed top-0 w-full z-50 bg-[#1A1A1A]/95 backdrop-blur-sm；导航项悬停时变为珊瑚色
- 圆角：卡片和按钮使用 rounded-none；只有头像使用 rounded-full
- 阴影：卡片默认无阴影，悬停时使用 shadow-2xl；按钮悬停时使用 shadow-xl

## 布局与间距
- Hero：min-h-screen、大标题、单行说明、两个 CTA
- 色块区段之间的节奏：py-20 md:py-28
- 项目网格：2-3 列，间距为 gap-8 md:gap-12
- 客户标志：居中并允许换行，默认灰度，悬停时使用 hover:grayscale-0
- 团队头像：重叠排列的 flex 布局（-space-x-3），配白色边框
- 客户评价：居中的斜体区块，周围留出充足内边距

## 色块组合
- Hero / 导航 / 页脚：使用 bg-[#1A1A1A] 或 bg-[#0D0D0D]，搭配白色文字
- 作品 / 流程 / 团队区块：使用 bg-[#F5F5F0]，搭配深色文字
- CTA 横幅：深色或浅色背景均可；用珊瑚色按钮作为视觉锚点

## 响应式
- 手机端：项目网格改单列；导航折叠为带珊瑚色图标的汉堡菜单
- 平板端：2 列网格，显示导航链接
- 桌面端：3 列网格，显示完整导航和 CTA 按钮

## 自检
生成代码后，逐项核对：
1. 结构元素中是否完全没有使用 bg-white？
2. 每个可悬停卡片是否都同时具有缩放、阴影和颜色过渡？
3. 珊瑚色（#FF6B6B）是否为唯一使用的强调色？
4. 卡片、按钮和区块是否都没有圆角？
5. 区块是否按深色 → 浅色 → 深色（或其子序列）过渡？
6. 所有可交互元素是否都有清晰可见的悬停和焦点状态？
7. Hero 标题是否至少为 text-5xl？
```

## 全局 CSS

```css
.studio-bold-section-dark {
  background-color: #1A1A1A;
  color: #FFFFFF;
}
.studio-bold-section-light {
  background-color: #F5F5F0;
  color: #1A1A1A;
}
.studio-bold-section-darker {
  background-color: #0D0D0D;
  color: #FFFFFF;
}
.studio-bold-hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  background-color: #1A1A1A;
  padding: 0 clamp(1.5rem, 5vw, 4rem);
}
.studio-bold-card {
  background-color: #F5F5F0;
  overflow: hidden;
  transition: all 300ms ease;
}
.studio-bold-card:hover {
  transform: scale(1.02);
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
}
.studio-bold-card:hover .studio-bold-card-title {
  color: #FF6B6B;
}
.studio-bold-card-arrow {
  transition: transform 300ms ease;
}
.studio-bold-card:hover .studio-bold-card-arrow {
  transform: translateX(4px);
}
.studio-bold-btn-primary {
  background-color: #FF6B6B;
  color: #FFFFFF;
  font-weight: 700;
  padding: 1rem 2rem;
  font-size: 1.125rem;
  border: none;
  cursor: pointer;
  transition: all 300ms ease;
}
.studio-bold-btn-primary:hover {
  background-color: #E55A5A;
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.3);
  transform: translateY(-2px);
}
.studio-bold-btn-outline {
  border: 2px solid rgba(255, 255, 255, 0.3);
  color: #FFFFFF;
  font-weight: 700;
  padding: 1rem 2rem;
  font-size: 1.125rem;
  background: transparent;
  cursor: pointer;
  transition: all 300ms ease;
}
.studio-bold-btn-outline:hover {
  border-color: #FFFFFF;
  background-color: rgba(255, 255, 255, 0.1);
}
.studio-bold-clients {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 3rem;
  padding: 3rem 0;
  opacity: 0.6;
  filter: grayscale(1);
  transition: all 300ms ease;
}
.studio-bold-clients:hover {
  opacity: 1;
  filter: grayscale(0);
}
.studio-bold-testimonial {
  max-width: 56rem;
  margin: 0 auto;
  text-align: center;
  font-style: italic;
  font-size: 1.5rem;
  line-height: 1.6;
  color: #1A1A1A;
  padding: 4rem 3rem;
}
@media (min-width: 768px) {
  .studio-bold-testimonial {
    font-size: 1.875rem;
  }
}
.studio-bold-team-avatar {
  width: 3rem;
  height: 3rem;
  border-radius: 9999px;
  border: 2px solid #FFFFFF;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  object-fit: cover;
}
.studio-bold-nav-link {
  color: rgba(255, 255, 255, 0.7);
  font-weight: 500;
  transition: color 200ms ease;
  cursor: pointer;
}
.studio-bold-nav-link:hover {
  color: #FF6B6B;
}
```

## 组件示例

### 大胆操作按钮

珊瑚色实心按钮，粗体大字号，悬停时放大加阴影，像 agency 的 Contact 入口

```jsx
<button className="bg-[#FF6B6B] text-white font-bold px-8 py-4 text-lg hover:bg-[#E55A5A] hover:shadow-xl hover:-translate-y-0.5 transition-all duration-300 rounded-none">Start a Project</button>
```

### 项目卡片

直角项目海报卡：浅色底、大标题、标签行、悬停时放大+shadow+色彩偏移

```jsx
<div className="group bg-[#F5F5F0] overflow-hidden">
  <div className="relative">
    <div className="aspect-[16/10] bg-[#333333] group-hover:scale-[1.02] transition-all duration-300"></div>
    <div className="absolute top-4 left-4 flex gap-2">
      <span className="text-[11px] uppercase tracking-[0.12em] bg-white/90 text-[#1A1A1A] px-3 py-1 font-medium">Branding</span>
      <span className="text-[11px] uppercase tracking-[0.12em] bg-white/90 text-[#1A1A1A] px-3 py-1 font-medium">2024</span>
    </div>
  </div>
  <div className="p-8">
    <h3 className="text-2xl font-bold text-[#1A1A1A] group-hover:text-[#FF6B6B] transition-colors duration-300 mb-3">Project Title</h3>
    <p className="text-base text-[#333333] leading-relaxed font-light">A bold rebrand for a forward-thinking design studio. Strategy, identity, and digital execution.</p>
    <div className="flex items-center gap-2 mt-6">
      <span className="text-sm font-medium text-[#FF6B6B]">View Case Study</span>
      <span className="text-[#FF6B6B] group-hover:translate-x-1 transition-transform duration-300">&rarr;</span>
    </div>
  </div>
</div>
```

### 联系表单输入框

深底反白输入框，聚焦时 coral 底线与光环

```jsx
<input type="text" placeholder="Your email address" className="w-full bg-[#333333] border-0 border-b-2 border-white/20 px-4 py-4 text-white text-base placeholder:text-white/40 focus:outline-none focus:border-[#FF6B6B] focus:ring-0 transition-colors duration-300" />
```

### 悬挂式导航栏

吸顶深色导航，hover 珊瑚色文字，半透明磨砂底

```jsx
<nav className="fixed top-0 w-full z-50 bg-[#1A1A1A]/95 backdrop-blur-sm border-b border-white/10 px-6 md:px-12">
  <div className="flex items-center justify-between h-16 md:h-20">
    <span className="text-xl font-bold tracking-tight text-white">Studio</span>
    <div className="flex items-center gap-8 text-sm text-white/70">
      <span className="hover:text-[#FF6B6B] transition-colors duration-200 cursor-pointer font-medium">Work</span>
      <span className="hover:text-[#FF6B6B] transition-colors duration-200 cursor-pointer font-medium">Services</span>
      <span className="hover:text-[#FF6B6B] transition-colors duration-200 cursor-pointer font-medium">About</span>
      <span className="bg-[#FF6B6B] text-white px-5 py-2 font-bold hover:bg-[#E55A5A] transition-colors duration-200 cursor-pointer">Contact</span>
    </div>
  </div>
</nav>
```

### 工作室头部 Hero

超大标题 + 可选高亮 + 描述与 CTA 的深色区，整个视口冲击力

```jsx
<section className="bg-[#1A1A1A] min-h-screen flex items-center px-6 md:px-16">
  <div className="max-w-6xl mx-auto w-full pt-20">
    <p className="text-sm md:text-base font-medium text-[#FF6B6B] uppercase tracking-[0.2em] mb-6">Est. 2020 — Design Studio</p>
    <h1 className="text-6xl md:text-7xl lg:text-8xl font-bold leading-[0.95] tracking-tight text-white mb-8">
      We Make <span className="text-[#FF6B6B]">Things</span><br />That Matter
    </h1>
    <p className="max-w-2xl text-lg md:text-xl text-white/60 leading-relaxed font-light mb-10">
      A branding and digital design studio working with ambitious founders to build iconic brands and memorable experiences.
    </p>
    <div className="flex flex-wrap gap-4">
      <button className="bg-[#FF6B6B] text-white font-bold px-8 py-4 text-lg hover:bg-[#E55A5A] hover:shadow-xl hover:-translate-y-0.5 transition-all duration-300 rounded-none">View Our Work</button>
      <button className="border-2 border-white/30 text-white font-bold px-8 py-4 text-lg hover:border-white hover:bg-white/10 transition-all duration-300 rounded-none">Get in Touch</button>
    </div>
  </div>
</section>
```

### 工作室页脚

深色页脚：三列信息 + 珊瑚色社交链接 + 极简版权行

```jsx
<footer className="bg-[#0D0D0D] border-t border-white/10 px-6 md:px-16 py-16 md:py-20">
  <div className="max-w-6xl mx-auto">
    <div className="grid grid-cols-1 md:grid-cols-3 gap-12 mb-12">
      <div>
        <span className="text-xl font-bold text-white mb-4 block">Studio</span>
        <p className="text-white/40 text-sm leading-relaxed font-light">A design studio crafting bold identities and digital experiences for ambitious brands since 2020.</p>
      </div>
      <div>
        <p className="text-[11px] uppercase tracking-[0.16em] text-white/30 font-medium mb-4">Contact</p>
        <p className="text-white/70 text-sm mb-2">hello@studio.com</p>
        <p className="text-white/70 text-sm">+1 (555) 123-4567</p>
      </div>
      <div>
        <p className="text-[11px] uppercase tracking-[0.16em] text-white/30 font-medium mb-4">Social</p>
        <div className="flex gap-4">
          <span className="text-white/50 hover:text-[#FF6B6B] transition-colors duration-200 text-sm cursor-pointer font-medium">Twitter</span>
          <span className="text-white/50 hover:text-[#FF6B6B] transition-colors duration-200 text-sm cursor-pointer font-medium">Instagram</span>
          <span className="text-white/50 hover:text-[#FF6B6B] transition-colors duration-200 text-sm cursor-pointer font-medium">LinkedIn</span>
        </div>
      </div>
    </div>
    <div className="pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-4">
      <p className="text-white/30 text-xs font-light">&copy; 2026 Studio. All rights reserved.</p>
      <div className="flex gap-6 text-xs text-white/30">
        <span className="hover:text-white/60 cursor-pointer transition-colors">Privacy</span>
        <span className="hover:text-white/60 cursor-pointer transition-colors">Terms</span>
      </div>
    </div>
  </div>
</footer>
```

## Design Tokens

```json
{
  "border": {
    "width": "border-2",
    "color": "border-white/20",
    "radius": "rounded-none",
    "style": "border-solid"
  },
  "shadow": {
    "sm": "shadow-sm",
    "md": "shadow-md",
    "lg": "shadow-2xl",
    "none": "shadow-none",
    "hover": "hover:shadow-2xl",
    "focus": "focus:shadow-md",
    "colored": {}
  },
  "interaction": {
    "transition": "transition-all duration-300",
    "active": "active:scale-[0.98]",
    "hoverScale": "hover:scale-[1.02]",
    "hoverTranslate": "hover:-translate-y-0.5",
    "hoverOpacity": "hover:opacity-90"
  },
  "typography": {
    "heading": "font-bold tracking-tight text-[#1A1A1A]",
    "body": "font-sans font-light leading-relaxed",
    "mono": "font-mono text-sm text-white/50",
    "sizes": {
      "hero": "text-6xl md:text-7xl lg:text-8xl",
      "h1": "text-4xl md:text-5xl lg:text-6xl",
      "h2": "text-3xl md:text-4xl",
      "h3": "text-2xl md:text-3xl",
      "body": "text-base md:text-lg",
      "small": "text-xs md:text-sm"
    }
  },
  "spacing": {
    "section": "py-20 md:py-28 lg:py-32",
    "container": "px-6 md:px-12 lg:px-16",
    "card": "p-6 md:p-8",
    "gap": {
      "sm": "gap-4 md:gap-6",
      "md": "gap-6 md:gap-8",
      "lg": "gap-8 md:gap-12"
    }
  },
  "colors": {
    "background": {
      "primary": "bg-[#1A1A1A]",
      "secondary": "bg-[#F5F5F0]",
      "accent": [
        "bg-[#FF6B6B]",
        "bg-[#333333]",
        "bg-[#0D0D0D]",
        "bg-[#E55A5A]"
      ]
    },
    "text": {
      "primary": "text-[#1A1A1A]",
      "secondary": "text-[#333333]",
      "muted": "text-white/40"
    },
    "button": {
      "primary": "bg-[#FF6B6B] text-white",
      "secondary": "bg-transparent text-white border-2 border-white/30"
    }
  },
  "forbidden": {
    "classes": [
      "rounded-lg",
      "rounded-xl",
      "rounded-2xl",
      "rounded-3xl",
      "rounded-full",
      "bg-white",
      "font-serif",
      "shadow-sm",
      "shadow-md",
      "shadow-lg"
    ],
    "patterns": [
      "^rounded-(?:lg|xl|2xl|3xl)$",
      "^shadow-(?:sm|md|lg|inner)$",
      "^font-serif$",
      "^bg-gradient"
    ],
    "reasons": {
      "rounded-lg": "Studio Bold uses rounded-none for containers; rounded-full is reserved for avatars only",
      "rounded-full": "Studio Bold reserves full rounding for avatars; containers must be square",
      "bg-white": "Pure white background is forbidden; dark zones use #1A1A1A, light zones use #F5F5F0",
      "font-serif": "All text must be sans-serif; serif has no place in this bold modern aesthetic",
      "shadow-sm": "Studio Bold hovers use shadow-2xl; default shadows must be shadow-none",
      "bg-gradient-to-r": "Studio Bold uses solid color blocks for section transitions, not gradients"
    }
  },
  "required": {
    "button": [
      "font-bold",
      "rounded-none",
      "transition-all",
      "duration-300"
    ],
    "card": [
      "bg-[#F5F5F0]",
      "rounded-none",
      "overflow-hidden",
      "group"
    ],
    "input": [
      "bg-[#333333]",
      "border-0",
      "border-b-2",
      "border-white/20",
      "text-white",
      "focus:outline-none",
      "focus:border-[#FF6B6B]",
      "focus:ring-0"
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
    "description": "Bold coral action button with heavy weight, hover scale and shadow lift — the signature CTA of a creative agency site",
    "skeleton": {
      "element": "button",
      "baseClasses": [
        "font-bold",
        "rounded-none",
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
            "classes": "px-5 py-2 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-8 py-4 text-lg"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-10 py-5 text-xl"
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
          "bg-[#FF6B6B] text-white"
        ]
      },
      "secondary": {
        "id": "secondary",
        "label": "Secondary",
        "labelZh": "次要",
        "classes": [
          "bg-transparent text-white",
          "border-2 border-white/30"
        ]
      },
      "outline": {
        "id": "outline",
        "label": "Outline",
        "labelZh": "线框",
        "classes": [
          "bg-transparent text-[#1A1A1A]",
          "border-2 border-[#1A1A1A]/20"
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
        "default": "Start a Project",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:bg-[#E55A5A]",
        "hover:shadow-xl",
        "hover:-translate-y-0.5"
      ],
      "active": [
        "active:scale-[0.98]"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed hover:translate-y-0 hover:shadow-none"
      ]
    }
  },
  "card": {
    "id": "card",
    "name": "Card",
    "nameZh": "卡片",
    "description": "Full-bleed project poster card with light background, image area, tag badges, bold title, and dramatic hover state",
    "skeleton": {
      "element": "div",
      "baseClasses": [
        "bg-[#F5F5F0]",
        "rounded-none",
        "overflow-hidden",
        "group",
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
            "classes": "p-4"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "p-6 md:p-8"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "p-8 md:p-10"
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
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": [
          "shadow-none"
        ]
      },
      "featured": {
        "id": "featured",
        "label": "Featured",
        "labelZh": "精选",
        "classes": [
          "md:col-span-2",
          "md:row-span-2"
        ]
      }
    },
    "slots": [
      {
        "id": "children",
        "label": "Children",
        "labelZh": "子元素",
        "required": true,
        "type": "children"
      },
      {
        "id": "title",
        "label": "Title",
        "labelZh": "标题",
        "required": false,
        "default": "Project Title",
        "type": "text"
      },
      {
        "id": "description",
        "label": "Description",
        "labelZh": "描述",
        "required": false,
        "default": "A bold rebrand for a forward-thinking studio.",
        "type": "text"
      },
      {
        "id": "tags",
        "label": "Tags",
        "labelZh": "标签",
        "required": false,
        "default": "Branding, 2024",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "group-hover:scale-[1.02]",
        "group-hover:shadow-2xl"
      ]
    }
  },
  "input": {
    "id": "input",
    "name": "Input",
    "nameZh": "输入框",
    "description": "Dark-background contact input with bottom border and coral focus line — confident, minimal, inline with the dark studio aesthetic",
    "skeleton": {
      "element": "input",
      "baseClasses": [
        "w-full",
        "bg-[#333333]",
        "border-0 border-b-2 border-white/20",
        "text-white",
        "placeholder:text-white/40",
        "focus:outline-none",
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
            "classes": "px-3 py-3 text-sm"
          },
          {
            "value": "md",
            "label": "Medium",
            "labelZh": "中",
            "classes": "px-4 py-4 text-base"
          },
          {
            "value": "lg",
            "label": "Large",
            "labelZh": "大",
            "classes": "px-4 py-5 text-lg"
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
      "light": {
        "id": "light",
        "label": "Light",
        "labelZh": "浅色",
        "classes": [
          "bg-[#F5F5F0]",
          "text-[#1A1A1A]",
          "placeholder:text-[#1A1A1A]/30",
          "border-b-[#1A1A1A]/20",
          "focus:border-[#FF6B6B]"
        ]
      }
    },
    "slots": [
      {
        "id": "placeholder",
        "label": "Placeholder",
        "labelZh": "占位符",
        "required": false,
        "default": "Your email address",
        "type": "text"
      }
    ],
    "states": {
      "focus": [
        "focus:border-[#FF6B6B]",
        "focus:ring-0"
      ],
      "disabled": [
        "opacity-40 cursor-not-allowed"
      ]
    }
  },
  "nav": {
    "id": "nav",
    "name": "Nav",
    "nameZh": "导航",
    "description": "Fixed dark navigation bar with backdrop blur, coral hover links, and a CTA button — floats above the hero as a design statement",
    "skeleton": {
      "element": "nav",
      "baseClasses": [
        "fixed top-0 w-full z-50",
        "bg-[#1A1A1A]/95 backdrop-blur-sm",
        "border-b border-white/10",
        "px-6 md:px-12"
      ]
    },
    "parameters": [
      {
        "id": "layout",
        "label": "Layout",
        "labelZh": "布局",
        "type": "select",
        "options": [
          {
            "value": "spread",
            "label": "Spread",
            "labelZh": "展开",
            "classes": ""
          },
          {
            "value": "compact",
            "label": "Compact",
            "labelZh": "紧凑",
            "classes": "max-w-6xl mx-auto"
          }
        ],
        "default": "spread"
      }
    ],
    "variants": {
      "default": {
        "id": "default",
        "label": "Default",
        "labelZh": "默认",
        "classes": []
      },
      "transparent": {
        "id": "transparent",
        "label": "Transparent",
        "labelZh": "透明",
        "classes": [
          "bg-transparent backdrop-blur-none",
          "border-b-transparent"
        ]
      }
    },
    "slots": [
      {
        "id": "brand",
        "label": "Brand",
        "labelZh": "品牌名",
        "required": true,
        "default": "Studio",
        "type": "text"
      },
      {
        "id": "links",
        "label": "Navigation Links",
        "labelZh": "导航链接",
        "required": false,
        "default": "Work, Services, About",
        "type": "text"
      }
    ],
    "states": {
      "hover": [
        "hover:text-[#FF6B6B]"
      ]
    }
  }
}
```

## 示例提示词

### 创意工作室品牌首页

含超大 hero、项目网格、过程展示、客户徽标、团队和联系表单的完整首页

```
Build a creative studio homepage in Studio Bold style: a fixed dark nav (bg-[#1A1A1A]/95 backdrop-blur-sm) with coral hover, a full-viewport hero (bg-[#1A1A1A]) with an oversized heading text-7xl md:text-8xl where select words are highlighted in coral text-[#FF6B6B], a subtitle in white/60, a coral CTA button and an outline button. Then a project grid section (bg-[#F5F5F0]) with 6 project cards in a 3-column grid, each card being a rounded-none group with a dark placeholder image area, tag badges, a bold title that turns coral on hover, description, and a 'View Case Study' link with arrow. Then a process/timeline section, a client logo wall (grayscale hover:grayscale-0), a team grid with overlapping avatar circles, a testimonial pull quote, and a dark footer (bg-[#0D0D0D]) with three-column info and social links.
```

### 项目 / Case Study 详情页

全出血图片、大号章节标题、结果数据与下一项目导航

```
Design a case study detail page in Studio Bold style: a full-bleed hero image at the top, a dark overlay section with the project title text-5xl md:text-6xl font-bold text-white, a tag row (client, discipline, year) in white/50, then a sequence of alternating light (bg-[#F5F5F0]) and dark (bg-[#1A1A1A]) content sections. Include a full-width image break, a stat callout row (3 large numbers with labels), a client testimonial in italic centered format, and a next-project navigation at the bottom (large title with arrow, dark bg, linking to the next case study).
```

### 关于页 / 团队页

工作室故事、核心人物网格、文化理念与招聘 CTA

```
Create an About page in Studio Bold style: start with a dark section (bg-[#1A1A1A]) featuring the studio name in oversized text and a short manifesto paragraph in white/60. Then a light section (bg-[#F5F5F0]) with a 3-column team grid — each member card is rounded-none, shows a portrait, name in bold, role, and social links that turn coral on hover. Follow with a culture values section using numbered cards with coral accents, a client logo wall, and a hiring CTA band (bg-[#FF6B6B]) with white text and an outline button. Close with the standard dark footer.
```

