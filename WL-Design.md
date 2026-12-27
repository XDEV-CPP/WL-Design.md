---
name: WL-Design
description: 本仓库的文档路由表。任务涉及 2D 网页视频、3D 资产、3D 视频、前端界面、中文写作或界面动效（CSS / SVG / Canvas / JS 动画）时，先读本文档，再按路由读取对应的基础方法论文档与风格 DESIGN.md；禁止凭记忆或自行编造风格参数。
---

# 设计文档路由

本仓库是**双层结构**：每个领域一份基础方法论文档（思维方式、工作流程、自我批判），外加每个风格一份 `DESIGN.md`（可执行参数）。任何设计或写作输出都要同时读这两层，少一层就算没读规范。前端例外，是四级：基础文档再按场景拆了一层（见第一节）。动效也是四级，且每个动效目录里 `DESIGN.md` 与 `example.html` 必须同读（见第一节末）。

不要凭记忆作答，也不要自行发明色值、字体、时长、面数或风格编号。所有参数都必须能追回某份 `DESIGN.md` 的具体条目。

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
| 网页/App 界面、落地页、组件、游戏 UI | 前端 | `前端/Frontend-design.md` → `前端/场景/<场景>.md` | `前端/<风格名>/DESIGN.md` |
| 中文文本改写、润色、风格仿写 | 写作 | `写作/Humanizer-zh.md` | `写作/<风格名>/DESIGN.md` |
| 界面动效、交互反馈、加载/滚动/悬停/转场微动效（CSS / SVG / Canvas / JS / Web Animations / Lottie） | 动效 | `动效/Animation_Effect_Design.MD` | `动效/<动效英文slug>/DESIGN.md` + `example.html` |

领域必须先定，再找风格。同名风格在不同领域下并存（`包豪斯`、`赛博朋克` 同时存在于 `2D视频/` 与 `前端/`），选错领域等于选错整套规范。

`2D 视频` 与 `动效` 的边界：网页里的 2D 动态视频、动效排版、Canvas/SVG 动画走 `2D视频/`；界面里的微交互、组件状态变化、按钮/菜单/卡片/图表/滚动/文字动效走 `动效/`。拿不准时把需求里的关键词与两边目录各查一次，再定。

前端比其他领域多一级：`前端/Frontend-design.md`（协议与唯一规范值）先按任务指向 `前端/场景/` 下四份之一（营销落地页 / 应用界面 / 内容与文档站 / 游戏界面），再进 `前端/<风格名>/DESIGN.md` 取参数。只读当前场景那一份，不要把四份都加载。跨场景的工艺文档按需读三份：`前端/设计观念.md`（底线、拒绝清单、评审与收尾）、`前端/工艺规范.md`（系统 token 与组件工艺）、`前端/评审与概念.md`（概念法、美术方向、评分与盲评）。

基础文档正文里有旧文件名（`Skill.md`、`2D-video-design.md`、`3D-design.md`），实际路径以上表为准。

写作是个例外：`Humanizer-zh.md` 不依赖任何 `DESIGN.md`。纯润色任务只读它；要做风格仿写，再加读对应 `写作/<风格名>/DESIGN.md`。

动效也是四级：`动效/Animation_Effect_Design.MD`（路径基准 + 选型协议 + 动效设计原则）→ `动效/<动效英文slug>/DESIGN.md`（参数与禁用）→ `动效/<动效英文slug>/example.html`（结构与手感）。后两份**缺一不可**，不只读一份。`DESIGN.md` 与 `example.html` 都没覆盖的决策（该不该动、用哪个工具、曲线、时长、退场、编排、手势）按需读 `动效/动效原则.md`。动效目录名是英文 slug（如 `Account_menu`、`Activity_rings_that_lap`），先列目录，再按 `ID` / `Category` / `Tags` 反查，不要猜。`example.html` 依赖 `--ux-*` 主题变量与 `.ux` 基础类，落地前先映射到项目变量。找不到对应目录时按 `Animation_Effect_Design.MD` 第二节**暂停并询问用户**，不要自造参数。动效参数必须能追回某个动效目录的 `DESIGN.md` 数值或 `example.html` 实现。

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
| 前端 | YAML design tokens + 正文表格 | 先读 `场景/` 对应文档，再看 front matter 的 `name` `description` 与正文 `定位`；工艺底线与拒绝清单见 `前端/设计观念.md` | front matter：`colors` `typography` `rounded` `spacing` `components`；正文表格已把 token 展开成具体值 |
| 写作 | 中文规则卡 | `一句话内核` | 全文即规则：`必须` `禁止` `要点` `注意事项` `结构统一`，无量化参数 |
| 动效 | HTML 注释头 + `<style>` / `<div>` / `<script>` 三段式 | 注释头 `Element` `ID` `Category` `Tags`；再读 CSS 的 `transition` / `animation` / `cubic-bezier` | 无独立参数表，时长、缓动、位移幅度、颜色、延迟和 JS 时序常数散在内联 CSS / JS；两份文件同读 |

3D 视频和前端两类的规范书都很长（前者十四节，后者正文四百行以上）。按需跳章节，不要整份塞进上下文。

动效的 `DESIGN.md` 平均约 40 行、`example.html` 平均约 95 行，体量小，两份通读即可；重点看 `transition` / `animation` 声明、JS 里的计时与事件绑定、`prefers-reduced-motion` 分支，以及 `var(--ux-*)` 变量是否需要映射。

## 四、冲突、缺失、越界

`DESIGN.md` 的硬性规定优先于基础方法论；基础方法论只兜住 `DESIGN.md` 没覆盖的决策点（比如入场的情绪张力、转场的逻辑隐喻、文案语气）。2D 视频、3D 资产、3D 视频、前端四份基础文档的「冲突处理」都是这个口径；写作没有这层关系，`Humanizer-zh.md` 的编辑约束本身就是最高优先级。动效以 `DESIGN.md` 的数值为准、`example.html` 的编排逻辑为默认结构，两者冲突时取 `DESIGN.md`；都没覆盖的按 `Animation_Effect_Design.MD` 第三节「动效设计原则」兜底。

找不到 `DESIGN.md` 时停下问用户，不要自己编一套视觉系统。2D 视频、3D 视频的基础文档和 `Animation_Effect_Design.MD` 明确要求暂停并告知用户；用户同意后才可依据基础方法论临时建规范，并且要说明这是临时方案。动效临时新建时按 `Animation_Effect_Design.MD` 第六节产出 `DESIGN.md` + `example.html` 一对文件。

不改任何 `DESIGN.md` 或基础文档。它们是规范源，不是待编辑的文件。

## 五、命中多个候选

一到两个候选：直接选最贴近简报的那套，并说明理由和风格编号。

三到五个候选：列出编号、名称、一句话定位，让用户挑。不要把两套风格揉成一套。

零个候选：说明该风格未收录，问用户是换风格，还是按基础方法论临时建立视觉系统。

## 六、交付前自查

- 基础文档和 `DESIGN.md` 两份都读了？
- 领域和风格是查出来的，不是猜的？同名风格的领域核对过？
- 读的是库根（`$LIB`）下的文件，不是用户项目里的同名目录？
- 动效任务是否同时读了 `DESIGN.md` 与 `example.html` 两份，且按 `ID` / `Category` / `Tags` 定位过？
- 输出里每个色值、字体、时长、面数、材质参数都能指到 `DESIGN.md` 的具体条目？
- 禁用清单上的项全部清掉了？
- 没有编造规范里不存在的编号、参数或风格名？
- 四条通用理念（栅格间距 / 视觉降噪 / 无 emoji / 真实文案）落实了？
- 前端任务改稿、评审或收尾时，按需读了 `前端/设计观念.md` 对应节？落地完整页面时读了 `前端/工艺规范.md`？做概念/评分时读了 `前端/评审与概念.md`？
- 动效是否过了「该不该动」门控：键盘触发或 100+ 次/天的动作没加动画？没有 `transition: all`、`scale(0)`、`ease-in`、无门控的 `:hover` 位移？`prefers-reduced-motion` 随动效一起写了？

## 七、通用设计理念（所有领域适用）

1. **统一间距**：用栅格规范页面布局和间距，间距取刻度值，不临时凑数。
2. **视觉降噪**：减少页面中的颜色，去掉多余描边，用间距和卡片区分层级。
3. **优化图标和图表**：不用 emoji，改用极简的单色线性图标和图形；图表细化呈现方式（坐标、标注、对比关系）。
4. **优化字体和文案**：去掉 AI 生成的废话文案，换成真实业务文案与数据对比；字体指定干净的无衬线英文字体，数字用等宽字体。
5. **工艺底线**：对比度、间距节奏、字体行宽、状态完整、动效克制、文案说人话；拒绝等大卡片网格、渐变文字、装饰玻璃、单边竖条、emoji 当图标等默认套路（完整清单与评审标准见 `前端/设计观念.md`）。
6. **动效节制**：高频或键盘触发的动作不动画；动效必须能说出目的（反馈 / 空间一致 / 状态可读 / 防突兀 / 解释 / 惊喜）；只动 `transform` 与 `opacity`；UI 时长 <300ms，不用 `ease-in`、`scale(0)`、`transition: all`；`prefers-reduced-motion` 与 `hover` 门控随动效一起写（细则见 `动效/动效原则.md`）。

---

致谢：四条通用设计理念来自 [tinydesign-wq/chris-skills](https://github.com/tinydesign-wq/chris-skills)；前端工艺标准（访客模式、工艺底线、拒绝清单、评审与收尾）提炼自 [pbakaus/impeccable](https://github.com/pbakaus/impeccable)（Apache-2.0）；系统级工艺规范（节奏 token、组件、表单、门控）提炼自 [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)；概念法、美术方向与 Awwwards 式评分/盲评提炼自 [juliobsz/skills](https://github.com/juliobsz/skills)（MIT，作者 Julio）；动效决策链、曲线时长、编排与手势规则提炼自 [emilkowalski/skills](https://github.com/emilkowalski/skills)（MIT，作者 Emil Kowalski）。
