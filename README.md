# WL-DESIGN.md · 视觉与写作风格规范库

一套可直接执行的风格规格书：**2653 份**，覆盖 2D 网页视频、3D 资产、3D 视频、前端界面、中文写作、动效六个领域。

每份规格书给的是数值，不是形容词——具体色值、字体与字号、动效时长与缓动曲线、面数与纹理分辨率、剪辑节奏与材质参数，外加一份禁用清单。拿到一份规格书，实现者不需要再猜设计师的口味。

## 规模

| 领域 | 风格规格书 | 数量 | 编号 | 规格书总行数 |
| --- | --- | --- | --- | --- |
| 2D 视频 | `2D视频/<风格名>/DESIGN.md` | 200 | `2DV-001` – `2DV-200` | 59,316 |
| 3D 资产 | `3D/<英文slug>/DESIGN.md` | 100 | `M001` – `M100` | 12,945 |
| 3D 视频 | `3D视频/<风格名>/DESIGN.md` | 396 | `ST-001` – `ST-200`，另有 196 份纯数字编号 | 126,400 |
| 前端 | `前端/<风格名>/DESIGN.md` | 1427 | 无统一编号，靠 `name` 字段识别 | 388,251 |
| 写作 | `写作/<风格名>/DESIGN.md` | 50 | 无编号 | 2,401 |
| 动效 | `动效/<动效英文slug>/DESIGN.md` + `example.html` | 480 | `ID: 001` – `ID: 480`（Lucian UX/UI Prompt 编号） | 43,802（不含示例） |
| 合计 | | **2653** | | **633,115** |

规格书本身约 24.6 MB；动效目录另含 480 份 `example.html` 参考实现（45,999 行），整个 `动效/` 约 7.8 MB。各领域的基础方法论文档不计入上表。

前五个领域的规格书结构统一，便于小模型直接读取：front matter 放全部 token（色值、字号、圆角、间距、组件），正文只保留表格、规则与禁用清单。正文放不下的零散数值收在末尾「其他参数」，3D 资产规格书在 YAML 之后附一节「速读」。

动效规格书格式不同：每套动效目录里有一份 `DESIGN.md` 和一份 `example.html`，两份都是原始 HTML 注释头（`Element` / `ID` / `Category` / `Tags` / `Needs` 等元信息）+ `<style>` / `<div>` / `<script>` 三段式实现，内容互为对应，**两份都要读**。480 套覆盖 28 个分类（Workflow & Systems、Layout, Schedule & Design、Document & Data Editing、Analytics & Data、Sections & Content、Commerce & Pricing、Navigation、Forms & Input、Inputs & Search、Hero & Backgrounds、App Screens、Toggles & Pickers、Text Motion、Data Motion、Buttons、Sign-in & Sign-up、Scroll Motion、Cards & Content、Site Builder Tools、Menus & Tabs、Loading & Progress、Alerts & Feedback、Social Proof、Promos & Rewards、Widgets & Charts、Cursor & Hover、Empty & Error States 等）。`example.html` 依赖 `--ux-*` 主题变量与 `.ux` 基础类（`tokens.css`），接入时需映射到项目变量。

## 目录结构

```
/
├── WL-Design.md                # 路由表，先读这个
├── 2D视频/
│   ├── 2D-Video-Design.md      # 基础方法论
│   ├── 包豪斯/DESIGN.md
│   └── 剪纸窗花/DESIGN.md
├── 3D/
│   ├── 3D-Design.md
│   └── additive_vfx_energy_shield/DESIGN.md
├── 3D视频/
│   ├── 3D-Video-Design.md
│   └── DNA双螺旋/DESIGN.md
├── 前端/
│   ├── Frontend-design.md      # 入口：协议 + 唯一规范值 + 场景路由
│   ├── 去AI味UI.md              # 必读：去 AI 味四步流程 + 六条禁用红线（chris-skills 原文）
│   ├── 后台布局.md              # 必读（后台）：3 套 Dashboard 骨架 + 双主题 token
│   ├── 胶片渐变.md              # 10 组 35mm 胶片级渐变参考（色值 + CSS）
│   ├── Impeccable/              # 必读：Impeccable.md + reference/*.md（impeccable 原文）
│   ├── Taste-Skill/             # 必读：Taste-Skill.md + references/*.md（taste-skill 原文）
│   ├── Awwwards/                # 必读：Awwwards.md + references/*.md（juliobsz 原文）
│   ├── Jury/                    # 必读：Jury.md + references/*.md（juliobsz 原文）
│   ├── Emil/                    # 必读（动效）：设计工程/ 等 17 个技能原文
│   ├── UIUX-Pro-Max/            # 必读（选型）：UIUX-Pro-Max.md + data/ + scripts/
│   ├── OpenDesign/              # 必读：OpenDesign.md + craft/*.md（open-design 原文）
│   ├── Lucian/                  # 参考：Lucian-UXUI.md + api/v1/
│   ├── 场景/
│   │   ├── 营销落地页.md
│   │   ├── 应用界面.md
│   │   ├── 内容与文档站.md
│   │   └── 游戏界面.md
│   └── 包豪斯/DESIGN.md
├── 写作/
│   ├── Humanizer-zh.md
│   └── 鲁迅风格/DESIGN.md
└── 动效/
    ├── Animation_Effect_Design.MD   # 入口：动效路由 + 设计原则
    ├── Account_menu/
    │   ├── DESIGN.md
    │   └── example.html             # 参考实现（须与 DESIGN.md 同读）
    └── AI_voice_orb/
        ├── DESIGN.md
        └── example.html
```

双层：每个领域一份**基础方法论文档**（思维方式、工作流程、自我批判），每个风格一份 **`DESIGN.md`**（可执行参数）。

前端多一级（四级）：`WL-Design.md` → `前端/Frontend-design.md` → `前端/场景/<场景>.md` → `前端/<风格名>/DESIGN.md`。原 418 行的基础文档按场景拆开，做落地页不必读游戏手感，做后台不必读营销节奏。跨场景的规范原文收录在同级目录：`Impeccable/`（pbakaus/impeccable）、`Taste-Skill/`（Leonxlnx/taste-skill）、`Awwwards/` 与 `Jury/`（juliobsz/skills）、`去AI味UI.md`（chris-skills）、`UIUX-Pro-Max/`（ui-ux-pro-max-skill）、`OpenDesign/`（open-design）、`Emil/`（emilkowalski/skills）、`Lucian/`（lucian-uxui-prompt），以及 `后台布局.md`、`胶片渐变.md`。

动效是另一套入口：`WL-Design.md` → `动效/Animation_Effect_Design.MD` → `动效/<动效名>/DESIGN.md` + `example.html`。目录名用英文 slug（如 `Account_menu`、`Activity_rings_that_lap`），中英文混杂时可先按目录名、再按 `ID` / `Category` / `Tags` 正文反查。`前端/Emil/设计工程/设计工程.md` 为必读硬约束（该不该动、工具、曲线、时长、退场、编排、手势）。

## 必读前置：原文规范库（硬性）

这些文档是硬约束，不是参考资料：开始任务前先读，输出前逐条对照，违反任一条视为未完成。`DESIGN.md` 决定「长什么样」，这些文档决定「什么不能做」。全部为上游 `SKILL.md` 原文收录（去掉 frontmatter 与 SKILL 描述，保留正文），`SKILL.md` 已改名，相关 reference / data / scripts 一并收录。

| 文档 | 来源 | 适用范围 |
| --- | --- | --- |
| `前端/Impeccable/Impeccable.md` | pbakaus/impeccable | 所有前端任务必读（访客模式、工艺底线、拒绝清单、评审与收尾；细则在 `reference/`） |
| `前端/Taste-Skill/Taste-Skill.md` | Leonxlnx/taste-skill | 所有前端任务必读（节奏 token、排印、颜色、组件、表单、无障碍、门控；细则在 `references/`） |
| `前端/去AI味UI.md` | tinydesign-wq/chris-skills | 所有前端任务必读（去 AI 味四步 + 六条禁用红线） |
| `前端/Awwwards/Awwwards.md`、`前端/Jury/Jury.md` | juliobsz/skills | 品牌/作品集/发布页必读；评审打分必读 Jury |
| `前端/Emil/设计工程/设计工程.md`（+ `Emil/` 其余 16 技能） | emilkowalski/skills | 所有动效任务必读；前端涉及动效也必读 |
| `前端/后台布局.md` | tinydesign-wq/dashboard-layout-skill | Dashboard / 数据大盘 / 后台页面必读 |
| `前端/UIUX-Pro-Max/UIUX-Pro-Max.md` | nextlevelbuilder/ui-ux-pro-max-skill | 选风格、配色、字体、UX 规则前必读并检索（`scripts/search.py`） |
| `前端/OpenDesign/OpenDesign.md` | nexu-io/open-design | 新建界面、定美术方向前必读；craft 规则按需读 `OpenDesign/craft/` |

参考：`前端/胶片渐变.md`（10 组 35mm 电影胶片级渐变，需渐变背景时查）；`前端/Lucian/Lucian-UXUI.md`（480 个交互元素提示词库索引，需现成组件结构时查）。

## 怎么用

**人**：读 [WL-Design.md](WL-Design.md) 第一节的领域表，确定领域；读基础方法论拿到判断框架，再打开具体风格的 `DESIGN.md` 取参数。两者都要。

**AI**：把 `WL-Design.md` 当入口。它规定了领域判定、风格定位命令、六类规格书各自的读法、冲突与缺失处理，以及交付前自查。不要跳过它直接读风格文档——同名风格跨领域重复，选错领域会套错整套参数。前端按四级走：先读 `Frontend-design.md` 的规范值，再按任务读一份 `场景/` 文档，最后只取 `DESIGN.md` 里该场景用得到的字段。动效按 `Animation_Effect_Design.MD` 走：先确认动效名、列目录定位，再同读 `DESIGN.md`（参数规格）与 `example.html`（结构与手感基准）。

两条通用规则：

1. **规范书优先。** `DESIGN.md` 的硬性规定高于基础方法论；方法论只兜住规格书没覆盖的决策点，比如入场的情绪张力、转场的逻辑隐喻、文案语气。写作是例外：`Humanizer-zh.md` 不依赖任何 `DESIGN.md`，纯润色任务只读它，风格仿写才加读风格卡。
2. **缺规格就停下。** 目标风格没有 `DESIGN.md` 时先问用户，不要自创一套视觉系统。

## 六类规格书格式不同

同样的文件名，内部结构完全不同，读法也不同。

| 领域 | 格式 | 参数在哪 |
| --- | --- | --- |
| 2D 视频 | 中文 Markdown + 表格 | `文档信息` 表（编号、风格分组、关键词、基准帧率），色彩、动效时长、字体、间距各章 |
| 3D 资产 | YAML front matter + 速读 | `model` `geometry` `materials` `dimensions` `animation` `export` `constraints`；文末 `速读` 是同一批参数的中文摘要 |
| 3D 视频 | 中文规格书，十四节 | ST 编号的一代汇总在 `10. 参数速查`，禁用项在 `12. 禁止事项`；纯数字编号的一代参数散在 `0. 风格速览` 与各章，禁用项在 `11. 禁忌与常见误区` |
| 前端 | YAML design tokens + 正文表格 | front matter 的 `colors` `typography` `rounded` `spacing` `components`；正文按 token 列成表，末尾是 `必须` / `禁止` / `其他参数` |
| 写作 | 中文规则卡 | `必须` `禁止` `要点` `注意事项` `结构统一`，无量化参数 |
| 动效 | HTML 注释头（元信息）+ `<style>` / `<div>` / `<script>` 三段式实例 | 注释头 `Element` `ID` `Category` `Tags` `What it does` `How to use it` `Footprint` `Needs`；无独立参数表，时长、缓动、幅度散在 CSS / JS（`transition`、`animation`、`cubic-bezier`、`var(--ux-*)`、时间常数） |

## 检索

目录名靠不住：3D 和动效用英文 slug，前端中英混排还带编号后缀（`蒸汽波（314）`），2D 视频、3D 视频、写作用中文名。按三级兜底查，命令都实测过。

```bash
# 1. 按目录名
ls "前端" | grep -F "包豪斯"

# 2. 按正文关键词（英文名、中文译名、描述词都能命中）
grep -rl --include=DESIGN.md "Bauhaus" "前端" | head -5

# 3. 按编号反查，一条命中
grep -rl --include=DESIGN.md "ST-104" "3D视频" | head -5

# 动效（目录名英文 slug，统一在 动效/ 下）
ls "动效" | grep -iE "account|menu"
grep -rl --include=DESIGN.md "Category: Menus & Tabs" "动效" | head -10
grep -rl --include=DESIGN.md "ID: 408" "动效" | head -5
```

检索限定在单个领域目录下，跨领域查会把其他领域的同名风格一起命中。某个领域现在收录了多少套：

```bash
for d in 2D视频 3D 3D视频 前端 写作 动效; do echo "$d $(find "$d" -mindepth 2 -name DESIGN.md | wc -l)"; done
```

## 已知不一致

这些是现状，不是笔误，读的时候留个心：

- **3D 视频有两代模板。** 200 份用 `ST-001`–`ST-200` 编号、带 `家族` 字段，章节是 `0. 概览` / `1. 风格定位` / `8. 拍摄与镜头语言` / `9. 分镜示例` / `10. 参数速查` / `12. 禁止事项`；另外 196 份用纯数字编号（如 `178`）、标注 `统一模板：3D-VIDEO-DESIGN-v1`，章节是 `0. 风格速览` / `1. 视觉风格` / `8. 分镜节奏模板（8 秒闭环）` / `9. AI 视频提示词模板` / `10. 质量验收清单` / `11. 禁忌与常见误区`。两代都是十四节，编号体系和章节名都不同，参数位置也随之变化，按编号找风格时两种都要能读。
- **基础文档正文自引旧文件名。** `2D-Video-Design.md` 自称 `2D-video-design.md`，`3D-Design.md` 自称 `3D-design.md`，`3D-Video-Design.md` 自称 `Skill.md`。实际路径以 `WL-Design.md` 的表为准。
- **前端 `version` 字段混用。** 832 份 `"alpha"`、470 份 `1.0`；`name` 字段现已全部补齐。
- **同名风格跨领域并存。** `包豪斯`、`赛博朋克` 在 `2D视频/` 和 `前端/` 下各有一套，参数并不相同。`蒸汽波` 在前端还有 `蒸汽波（314）` 这样的编号后缀版本。
- **前端 154 份视觉风格手册由 `MD/` 迁入。** 目录名译为中文；与既有风格重名的 29 套按「新优先」覆盖原目录。内容为视觉风格手册（含 Do's/Don'ts、Design Tokens、Component Recipes），格式与其余 YAML+表格规格书不同。
- **动效规格书没有 YAML 参数表。** 它沿用 Lucian UX/UI Prompt 的原始 HTML 注释头，时长、缓动、幅度等数值只存在于 `DESIGN.md` / `example.html` 的 CSS 与 JS 里，且依赖 `--ux-*` 变量（`tokens.css`），直接拷贝前需先把变量映射到项目主题。

## 新增一套风格

放在 `<领域>/<风格名>/DESIGN.md`，目录名跟随该领域现有习惯：3D 资产、动效用英文 slug，其余用中文风格名。编号取该领域当前最大值加一（前端、写作、动效按上游 `ID` 不另行编号）。

一份规格书至少要有四样东西：编号与名称、一句话定位、量化参数、禁用清单。缺量化参数的规格书没法执行——形容词交给基础方法论，规格书只放能被检查的数字。

动效目录额外要求一个 `example.html`，与 `DESIGN.md` 同目录配对；新增时按 `动效/Animation_Effect_Design.MD` 第六节的约定产出，并保持两份文件数值一致。

## 文档版本

本 README 的统计基于 2026-12-19 的文件状态（含新增 `动效/` 目录 480 套）。2026-12 至 2027-01 在 `前端/` 下收录了 9 个上游规范库的原文（Impeccable、Taste-Skill、Awwwards、Jury、Emil、UIUX-Pro-Max、OpenDesign、Lucian、chris-skills 去AI味UI）与后台布局、胶片渐变，均不计入上表规格书数量。目录会增长，数量以 `find` 实测为准。

## 效果截图

**测试环境：WorkBuddy+Qwen3.8 Flash Next**

### 使用前

![加载中](https://github.com/XDEV-CPP/WL-Design.md/blob/master/Example/Before_Use.png "使用前")

### 使用后

![加载中](https://github.com/XDEV-CPP/WL-Design.md/blob/master/Example/Used.png "使用后")

## 感谢说明

使用了以下开源仓库：

Awesome-Design-Md:[仓库链接](https://github.com/VoltAgent/awesome-design-md).

Design-Md:[仓库链接](https://github.com/VoltAgent/awesome-design-md).

Humanizer-Zh:[仓库链接](https://github.com/op7418/Humanizer-zh).

Frontend-Design:[仓库链接](https://github.com/anthropics/claude-plugins-official/tree/0fbfda5a91f4adc311daca25acc99132f40f0b6e/plugins/frontend-design).

原文收录（上游 `SKILL.md` 去 frontmatter 后收进 `前端/`，`SKILL.md` 改名，附 reference / data / scripts）：

Open-Design:[仓库链接](https://github.com/nexu-io/open-design).（`前端/OpenDesign/`：frontend-design 技能 + `craft/` 13 份通用工艺规则；Apache-2.0）

Ui-Ux-Pro-Max-Skill:[仓库链接](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill).（`前端/UIUX-Pro-Max/`：SKILL 正文 + `references/` + `data/` + `scripts/`）

Lucian UX/UI Prompt:[仓库链接](https://github.com/Seokwoooo/lucian-uxui-prompt).（`前端/Lucian/` 与 `动效/` 480 套动效规格书与示例；MIT，作者 Seokwoooo）

Chris-Skills:[仓库链接](https://github.com/tinydesign-wq/chris-skills).（`前端/去AI味UI.md`：去 AI 味四步工作流、六条禁用红线、交付自检；作者吴哲轩Chris）

Dashboard-Layout-Skill:[仓库链接](https://github.com/tinydesign-wq/dashboard-layout-skill).（`前端/后台布局.md`：三套 B 端后台布局范式、暗/浅双主题 token、图表质感、响应式降级与自检；作者吴哲轩Chris）

Impeccable:[仓库链接](https://github.com/pbakaus/impeccable).（`前端/Impeccable/`：SKILL 正文 + `reference/` 50 份；Apache-2.0，作者 pbakaus）

Taste-Skill:[仓库链接](https://github.com/Leonxlnx/taste-skill).（`前端/Taste-Skill/`：SKILL 正文 + `references/` + `subskills/`；Taste-Skill 2.6）

juliobsz/skills:[仓库链接](https://github.com/juliobsz/skills).（`前端/Awwwards/`、`前端/Jury/`：两套 SKILL 正文 + `references/` + `scripts/`；MIT，作者 Julio）

emilkowalski/skills:[仓库链接](https://github.com/emilkowalski/skills).（`前端/Emil/`：17 个技能 SKILL 正文与配套 `RECIPES.md` / `RULES.md` 等；MIT，作者 Emil Kowalski）

## 联系方式

邮箱：3751385729@qq.com
