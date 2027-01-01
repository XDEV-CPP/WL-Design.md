---
name: WL-Design
description: 本仓库的文档路由表。任务涉及 2D 网页视频、3D 资产、3D 视频、前端界面、中文写作或界面动效（CSS / SVG / Canvas / JS 动画）时，先读本文档，再按路由读取对应的基础方法论文档与风格 DESIGN.md，并必须读取与遵循「必读前置」中的原文规范库（Impeccable / Taste-Skill / Awwwards / Jury / 去AI味UI / Emil / UIUX-Pro-Max / OpenDesign）；禁止凭记忆或自行编造风格参数。
---

# 设计文档路由

本仓库是**双层结构**：每个领域一份基础方法论文档（思维方式、工作流程、自我批判），外加每个风格一份 `DESIGN.md`（可执行参数）。任何设计或写作输出都要同时读这两层，少一层就算没读规范。前端例外，是四级：基础文档再按场景拆了一层（见第一节）。动效也是四级，且每个动效目录里 `DESIGN.md` 与 `example.html` 必须同读（见第一节末）。

不要凭记忆作答，也不要自行发明色值、字体、时长、面数或风格编号。所有参数都必须能追回某份 `DESIGN.md` 的具体条目。

## 必读前置：原文规范库（硬性，不可跳过）

**下列文档是硬约束，不是参考资料。** 全部为上游 `SKILL.md` 原文收录（已去掉 frontmatter 与 SKILL 描述，保留正文），并附其 reference / data / scripts；`SKILL.md` 均已改名为对应文档名。开始任何任务前先读，读完再动手；输出前逐条对照，违反任何一条视为未完成。不得以「按需」「可选」「太长了」为由跳过，也不得凭记忆复述代替阅读。

### 前端必读

| 文档（路径相对 `$LIB`） | 来源 | 覆盖内容 | 什么时候必须读 |
| --- | --- | --- | --- |
| `前端/Impeccable/Impeccable.md` | pbakaus/impeccable | 访客模式、工艺底线、拒绝清单、九个调整方向、评审、收尾加固；细则在 `Impeccable/reference/*.md` | **所有前端任务**必读；改稿/评审/收尾读对应 reference |
| `前端/Taste-Skill/Taste-Skill.md` | Leonxlnx/taste-skill | 节奏 token、排印、颜色、圆角、按钮/导航/页脚/卡片/表单、无障碍、`<head>`、文案、门控；细则在 `Taste-Skill/references/*.md` | **所有前端任务**必读；交付前过 `references/gate.md` |
| `前端/去AI味UI.md` | tinydesign-wq/chris-skills | 四步工作流（间距栅格、视觉降噪、图标图表、文案排版）、六条禁用红线、交付自检 | **所有前端任务**必读 |
| `前端/Awwwards/Awwwards.md` | juliobsz/skills | 概念法、美术方向、画板/字体/布局家族、动效编排、内容规则、QA；细则在 `Awwwards/references/*.md` | 做品牌/作品集/发布页前必读 |
| `前端/Jury/Jury.md` | juliobsz/skills | `/jury` 盲评流程、评分尺、取证与复评；细则在 `Jury/references/*.md` | 改稿评审、打分前必读 |

### 动效必读

| 文档（路径相对 `$LIB`） | 来源 | 覆盖内容 | 什么时候必须读 |
| --- | --- | --- | --- |
| `前端/Emil/设计工程/设计工程.md` | emilkowalski/skills | 该不该动、目的、工具阶梯、属性、缓动/时长 token、退场与中断、reduced motion、Never Ship | **所有动效任务**必读；前端任务涉及动效也必读 |
| `前端/Emil/动效审查/动效审查.md` | emilkowalski/skills | 8 类审查规则、`RULES.md`、audit / find / remove / interrupt / performance | 审查已有动效必读 |
| `前端/Emil/手势/手势.md`、`前端/Emil/编排/编排.md`、`前端/Emil/Apple设计/Apple设计.md` | emilkowalski/skills | 手势两阶段与 rubber-band、多元素编排、Apple 流体参数 | 涉及手势 / 多元素编排 / 弹簧时读；其余 12 个技能见 `前端/Emil/` |

### 场景必读

| 文档（路径相对 `$LIB`） | 来源 | 覆盖内容 | 什么时候必须读 |
| --- | --- | --- | --- |
| `前端/后台布局.md` | tinydesign-wq/dashboard-layout-skill | 3 套 Dashboard 骨架、双主题 token、图表质感、响应式降级、自检 | Dashboard / 数据大盘 / 后台页面必读 |
| `前端/UIUX-Pro-Max/UIUX-Pro-Max.md` | nextlevelbuilder/ui-ux-pro-max-skill | 80 风格 / 194 产品配色 / 74 字体配对 / 141 UX 准则 / 23 栈，本地检索 `scripts/search.py`，数据在 `data/` | 选风格、配色、字体、UX 规则前必读并检索 |
| `前端/OpenDesign/OpenDesign.md` | nexu-io/open-design | frontend-design 工作流；通用工艺规则在 `OpenDesign/craft/*.md`（anti-ai-slop、typography、color、motion 等 13 份） | 新建界面、定美术方向前必读；craft 按需读 |

### 参考（非必读）

- `前端/胶片渐变.md`：10 组 35mm 电影胶片级渐变（4 停靠点色值 + CSS），用于首屏、封面、卡片底；不得用来做渐变文字。
- `前端/Lucian/Lucian-UXUI.md` + `api/v1/`：480 个交互元素的提示词库索引（对应示例已收在 `动效/`），需要现成组件结构时查。

执行规则：

1. **先读后做**：动手前用 `Read` 打开上表对应文档，读完规定内容再开始；没读不得交付。
2. **硬约束优先**：`DESIGN.md` 决定「长什么样」（色值、字体、时长等数值）；上表文档决定「什么不能做」（底线、拒绝清单、门控、Never Ship）。数值可被风格覆盖，底线与禁令不可。
3. **交付前对照**：逐条过拒绝清单、门控清单、Never Ship 表；命中任一条就改，改完再交。
4. **交付时声明**：在结果末尾用一行写明「已读并遵循：文档名 + 自查通过项」，未通过项要列出并说明原因。
5. **不确定就查**：拿不准某做法是否违规，回查上表文档，不靠猜。

## 〇、路径基准（先看这条）

本文所有路径都相对**本规范库根目录**，即 `WL-Design.md` 所在的那一层，例如：

```
<库根>/WL-Design.md
<库根>/前端/包豪斯/DESIGN.md
```

**不是**用户项目的根目录。用户项目里可能也有 `前端/`、`3D/`，那是业务代码，里面没有本库的 `DESIGN.md`，不要去那里找。

执行命令前先把库根固定下来，后续都用绝对路径：

```bash
LIB="<WL-Design.md 所在目录的绝对路径>"
ls "$LIB/前端"
```

## 一、先定领域，再找风格

下表路径均相对库根（`$LIB`）。

| 用户要的东西 | 领域 | 基础方法论（必读） | 风格库 |
| --- | --- | --- | --- |
| 网页里的 2D 动态视频、动效排版、Canvas/SVG 动画 | 2D 视频 | `2D视频/2D-Video-Design.md` | `2D视频/<风格名>/DESIGN.md` |
| 3D 模型、材质、灯光、资产 | 3D 资产 | `3D/3D-Design.md` | `3D/<英文slug>/DESIGN.md` |
| 3D 视频、分镜、剪辑、声音 | 3D 视频 | `3D视频/3D-Video-Design.md` | `3D视频/<风格名>/DESIGN.md` |
| 网页/App 界面、落地页、组件、游戏 UI | 前端 | `前端/Frontend-design.md` → `前端/场景/<场景>.md` + 必读 `前端/Impeccable/Impeccable.md`、`前端/Taste-Skill/Taste-Skill.md` | `前端/<风格名>/DESIGN.md` |
| 中文文本改写、润色、风格仿写 | 写作 | `写作/Humanizer-zh.md` | `写作/<风格名>/DESIGN.md` |
| 界面动效、交互反馈、加载/滚动/悬停/转场微动效（CSS / SVG / Canvas / JS / Web Animations / Lottie） | 动效 | `动效/Animation_Effect_Design.MD` + 必读 `前端/Emil/设计工程/设计工程.md` | `动效/<动效英文slug>/DESIGN.md` + `example.html` |

领域必须先定，再找风格。同名风格在不同领域下并存（`包豪斯`、`赛博朋克` 同时存在于 `2D视频/` 与 `前端/`），选错领域等于选错整套规范。

`2D 视频` 与 `动效` 的边界：网页里的 2D 动态视频、动效排版、Canvas/SVG 动画走 `2D视频/`；界面里的微交互、组件状态变化、按钮/菜单/卡片/图表/滚动/文字动效走 `动效/`。拿不准时把需求里的关键词与两边目录各查一次，再定。

前端比其他领域多一级：`前端/Frontend-design.md`（协议与唯一规范值）先按任务指向 `前端/场景/` 下四份之一（营销落地页 / 应用界面 / 内容与文档站 / 游戏界面），再进 `前端/<风格名>/DESIGN.md` 取参数。只读当前场景那一份，不要把四份都加载。跨场景的原文规范**必读**（见「必读前置」）：`前端/Impeccable/Impeccable.md`（底线、拒绝清单、评审与收尾）、`前端/Taste-Skill/Taste-Skill.md`（系统 token 与组件工艺）、`前端/Awwwards/Awwwards.md` 与 `前端/Jury/Jury.md`（概念法、美术方向、盲评）、`前端/去AI味UI.md`（去 AI 味四步与红线）。

基础文档正文里有旧文件名（`Skill.md`、`2D-video-design.md`、`3D-design.md`），实际路径以上表为准。

写作是个例外：`Humanizer-zh.md` 不依赖任何 `DESIGN.md`。纯润色任务只读它；要做风格仿写，再加读对应 `写作/<风格名>/DESIGN.md`。

动效也是四级：`动效/Animation_Effect_Design.MD`（路径基准 + 选型协议 + 动效设计原则）→ `动效/<动效英文slug>/DESIGN.md`（参数与禁用）→ `动效/<动效英文slug>/example.html`（结构与手感）。后两份**缺一不可**，不只读一份。`前端/Emil/设计工程/设计工程.md`（及 `前端/Emil/` 下 16 个同源技能）同样**必读**，规定该不该动、用哪个工具、曲线、时长、退场、编排、手势；与 `DESIGN.md` 数值冲突时取 `DESIGN.md`，其余按 Emil 规范执行。动效目录名是英文 slug（如 `Account_menu`、`Activity_rings_that_lap`），先列目录，再按 `ID` / `Category` / `Tags` 反查，不要猜。`example.html` 依赖 `--ux-*` 主题变量与 `.ux` 基础类，落地前先映射到项目变量。找不到对应目录时按 `Animation_Effect_Design.MD` 第二节**暂停并询问用户**，不要自造参数。动效参数必须能追回某个动效目录的 `DESIGN.md` 数值或 `example.html` 实现。

## 二、定位风格文档

不要猜路径。风格目录命名不统一：3D 与动效全用英文 slug（`stylized_low_poly_robot_character`、`Account_menu`），2D 视频、3D 视频、写作用中文名，前端中英混排，还带编号后缀（`蒸汽波（314）`）。

先按目录名查（都在 `$LIB` 下）：

```bash
ls "$LIB/前端" | grep -F "包豪斯"
ls "$LIB/3D视频" | grep -E "螺旋|科幻"
ls "$LIB/动效" | grep -iE "account|menu"
```

目录名查不到，再查文档正文——正文里有英文名、风格编号和关键词，比目录名可靠：

```bash
grep -rl --include=DESIGN.md "Bauhaus" "$LIB/前端" | head -5
grep -rl --include=DESIGN.md "ST-104" "$LIB/3D视频" | head -5
grep -rl --include=DESIGN.md "Category: Menus & Tabs" "$LIB/动效" | head -10
grep -rl --include=DESIGN.md "ID: 408" "$LIB/动效" | head -5
```

全文检索要限定在单个领域目录下，跨领域检索会把其他领域里的同名风格一起命中，还得再筛一遍才敢用。用户给了风格编号（`2DV-044`、`ST-104`、`M099`）就直接按编号反查，一条就命中。

看某个领域现在到底收录了多少套，别信文档里的旧数字：

```bash
cd "$LIB" && for d in 2D视频 3D 3D视频 前端 写作 动效; do echo "$d $(find "$d" -mindepth 2 -name DESIGN.md | wc -l)"; done
```

## 三、怎么读，不是从头读到尾

基础文档先读 `核心指令`、`关键操作协议`、`工作流程`、`关于 DESIGN.md 的依赖说明`。风格文档先读元信息和禁用清单，再取参数。六类的 `DESIGN.md` 结构完全不同：

| 领域 | 格式 | 先读 | 参数在哪 |
| --- | --- | --- | --- |
| 2D 视频 | 中文 Markdown + 表格 | `文档信息` 表（编号 `2DV-xxx`、风格分组、关键词、基准帧率） | 色彩系统、动效时长、字体、间距各章 |
| 3D 资产 | YAML front matter + 速读 | 文末 `速读`（中文摘要，7 行内看完） | `geometry` `materials` `dimensions` `animation` `export` `constraints` |
| 3D 视频 | 中文规格书，十四节 | ST 组：`0. 概览` 表 + 一句话定位；纯数字组：`0. 风格速览` | ST 组汇总在 `10. 参数速查`、禁用项在 `12. 禁止事项`；纯数字组参数散在 `0. 风格速览` 与各章、禁用项在 `11. 禁忌与常见误区` |
| 前端 | YAML design tokens + 正文表格 | 先读 `场景/` 对应文档与 `Impeccable/Impeccable.md`、`Taste-Skill/Taste-Skill.md`、`去AI味UI.md`；再看 front matter 的 `name` `description` 与正文 `定位` | front matter：`colors` `typography` `rounded` `spacing` `components`；正文表格已把 token 展开成具体值 |
| 写作 | 中文规则卡 | `一句话内核` | 全文即规则：`必须` `禁止` `要点` `注意事项` `结构统一`，无量化参数 |
| 动效 | HTML 注释头 + `<style>` / `<div>` / `<script>` 三段式 | 先读 `Emil/设计工程/设计工程.md`；再读注释头 `Element` `ID` `Category` `Tags` 与 CSS 的 `transition` / `animation` / `cubic-bezier` | 无独立参数表，时长、缓动、位移幅度、颜色、延迟和 JS 时序常数散在内联 CSS / JS；两份文件同读 |

3D 视频和前端两类的规范书都很长（前者十四节，后者正文四百行以上）。按需跳章节，不要整份塞进上下文。

动效的 `DESIGN.md` 平均约 40 行、`example.html` 平均约 95 行，体量小，两份通读即可；重点看 `transition` / `animation` 声明、JS 里的计时与事件绑定、`prefers-reduced-motion` 分支，以及 `var(--ux-*)` 变量是否需要映射。

## 四、冲突、缺失、越界

`DESIGN.md` 的硬性规定优先于基础方法论；基础方法论只兜住 `DESIGN.md` 没覆盖的决策点（比如入场的情绪张力、转场的逻辑隐喻、文案语气）。2D 视频、3D 资产、3D 视频、前端四份基础文档的「冲突处理」都是这个口径；写作没有这层关系，`Humanizer-zh.md` 的编辑约束本身就是最高优先级。动效以 `DESIGN.md` 的数值为准、`example.html` 的编排逻辑为默认结构，两者冲突时取 `DESIGN.md`；都没覆盖的按 `Emil/设计工程/设计工程.md` 执行。

「必读前置」各原文规范库的**底线、拒绝清单、门控、Never Ship 是硬约束**：任何 `DESIGN.md` 的数值、任何风格特征都不能用来违反它们；若某个风格的参数本身命中拒绝清单（如默认紫、渐变文字），以底线为准并换用同风格内的合规替代值，同时在交付说明里写明。

找不到 `DESIGN.md` 时停下问用户，不要自己编一套视觉系统。2D 视频、3D 视频的基础文档和 `Animation_Effect_Design.MD` 明确要求暂停并告知用户；用户同意后才可依据基础方法论临时建规范，并且要说明这是临时方案。动效临时新建时按 `Animation_Effect_Design.MD` 第六节产出 `DESIGN.md` + `example.html` 一对文件。

不改任何 `DESIGN.md` 或基础文档。它们是规范源，不是待编辑的文件。

## 五、命中多个候选

一到两个候选：直接选最贴近简报的那套，并说明理由和风格编号。

三到五个候选：列出编号、名称、一句话定位，让用户挑。不要把两套风格揉成一套。

零个候选：说明该风格未收录，问用户是换风格，还是按基础方法论临时建立视觉系统。

## 六、交付前自查（不通过不得交付）

**读取合规**

- [ ] 已打开并读完「必读前置」表中对应任务的全部文档（前端：Impeccable + Taste-Skill + 去AI味UI + Awwwards/Jury；动效：Emil 设计工程 + 动效审查；涉及动效的前端任务两组都读；后台加后台布局；选型加 UIUX-Pro-Max + OpenDesign）？
- [ ] 基础文档和 `DESIGN.md` 两份都读了？领域和风格是查出来的，不是猜的？同名风格的领域核对过？
- [ ] 读的是库根（`$LIB`）下的文件，不是用户项目里的同名目录？
- [ ] 动效任务同时读了 `DESIGN.md` 与 `example.html`，且按 `ID` / `Category` / `Tags` 定位过？

**原文规范合规（逐份对照，命中即改）**

- [ ] `Impeccable.md`：访客模式定对？拒绝清单（等大卡片网格 / 渐变文字 / 装饰玻璃 / 单边竖条 / emoji 当图标 / 通用默认值）一条不犯？工艺底线全过？
- [ ] `Taste-Skill.md`：间距落刻度？行宽 ≤64ch？颜色 ≥90% 中性且只有一个强调色、无默认紫？每屏一个填充按钮？表单 ≤6 字段且提交时校验？文案无禁用词、无 em/en dash、无假数据？§12 门控清单全过？
- [ ] `Awwwards.md` / `Jury.md`：静态帧单看成立？只有一个签名时刻？3 秒内知道「是什么、给谁、下一步」？手机 390 重新设计过？有设计的 404 与空/错/加载态？评审有证据、从 6 起给分？
- [ ] `设计工程.md`：过了「该不该动」门控（键盘触发或 100+ 次/天的动作不动画）？能说出目的？用最便宜的工具？只动 `transform` / `opacity`？没有 `transition: all`、`scale(0)`、`ease-in`、无门控的 `:hover` 位移、超 300ms 的无理由 UI 时长？`prefers-reduced-motion` 与 hover 门控随动效一起写了？
- [ ] `去AI味UI.md`：8px 栅格与并列等宽？纯中性灰阶 + 单主色（90/8/2）？无多余描边、圆角 ≤24px？0 装饰 emoji、线性图标线宽统一、图表去默认皮肤？无 AI 废话与感叹号？现代无衬线 + `tabular-nums`？六条禁用红线一条不犯？
- [ ] `WL-Design.md` §七：工艺底线与动效节制落实？

**参数与交付**

- [ ] 输出里每个色值、字体、时长、面数、材质参数都能指到 `DESIGN.md` 的具体条目？
- [ ] 禁用清单上的项全部清掉了？没有编造规范里不存在的编号、参数或风格名？
- [ ] 结果末尾已写一行「已读并遵循：文档名 + 自查通过项」，未通过项列出原因？

## 七、通用设计理念（所有领域适用，硬性）

> 原「统一间距 / 视觉降噪 / 图标与图表 / 字体与文案」四条已升级为完整文档 `前端/去AI味UI.md`（chris-skills `SKILL.md` 正文，含四步流程、六条禁用红线、交付自检），与「必读前置」其余文档同级，违反即不合规。

1. **去 AI 味四步**：按 `前端/去AI味UI.md` 执行——Step 1 统一间距与栅格（8px 基准、由外向内递减、并列等宽）、Step 2 视觉降噪（中性灰阶、去多余描边、单主色 90/8/2、圆角阶梯）、Step 3 图标去 emoji 与图表精细化、Step 4 文案提纯与字体排版（现代无衬线 + `tabular-nums`）；六条禁用红线不可犯，交付前过其自检清单。
2. **工艺底线**：对比度、间距节奏、字体行宽、状态完整、动效克制、文案说人话；拒绝等大卡片网格、渐变文字、装饰玻璃、单边竖条、emoji 当图标等默认套路（完整清单与评审标准见 `前端/Impeccable/Impeccable.md` 与 `前端/去AI味UI.md`）。
3. **动效节制**：高频或键盘触发的动作不动画；动效必须能说出目的（反馈 / 空间一致 / 状态可读 / 防突兀 / 解释 / 惊喜）；只动 `transform` 与 `opacity`；UI 时长 <300ms，不用 `ease-in`、`scale(0)`、`transition: all`；`prefers-reduced-motion` 与 `hover` 门控随动效一起写（细则见 `前端/Emil/设计工程/设计工程.md`）。

---

致谢：以下原文规范均收录自对应上游仓库，版权归原作者所有：
- `前端/去AI味UI.md`：[tinydesign-wq/chris-skills](https://github.com/tinydesign-wq/chris-skills)（作者吴哲轩Chris）
- `前端/后台布局.md`：[tinydesign-wq/dashboard-layout-skill](https://github.com/tinydesign-wq/dashboard-layout-skill)（作者吴哲轩Chris）
- `前端/Impeccable/`：[pbakaus/impeccable](https://github.com/pbakaus/impeccable)（Apache-2.0，作者 pbakaus）
- `前端/Taste-Skill/`：[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)（Taste-Skill 2.6）
- `前端/Awwwards/`、`前端/Jury/`：[juliobsz/skills](https://github.com/juliobsz/skills)（MIT，作者 Julio）
- `前端/Emil/`：[emilkowalski/skills](https://github.com/emilkowalski/skills)（MIT，作者 Emil Kowalski）
- `前端/UIUX-Pro-Max/`：[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- `前端/OpenDesign/`：[nexu-io/open-design](https://github.com/nexu-io/open-design)（Apache-2.0；craft 规则与 frontend-design 技能）
- `前端/Lucian/`：[Seokwoooo/lucian-uxui-prompt](https://github.com/Seokwoooo/lucian-uxui-prompt)（`动效/` 480 套动效规格书与示例亦来源于此，MIT，作者 Seokwoooo）
