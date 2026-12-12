# WL-DESIGN.md · 视觉与写作风格规范库

一套可直接执行的风格规格书：**2048 份**，覆盖 2D 网页视频、3D 资产、3D 视频、前端界面、中文写作五个领域。

每份规格书给的是数值，不是形容词——具体色值、字体与字号、动效时长与缓动曲线、面数与纹理分辨率、剪辑节奏与材质参数，外加一份禁用清单。拿到一份规格书，实现者不需要再猜设计师的口味。

## 规模

| 领域 | 风格规格书 | 数量 | 编号 | 规格书总行数 |
| --- | --- | --- | --- | --- |
| 2D 视频 | `2D视频/<风格名>/DESIGN.md` | 200 | `2DV-001` – `2DV-200` | 59,516 |
| 3D 资产 | `3D/<英文slug>/DESIGN.md` | 100 | `M001` – `M100` | 13,045 |
| 3D 视频 | `3D视频/<风格名>/DESIGN.md` | 396 | `ST-001` – `ST-200`，另有 196 份纯数字编号 | 126,796 |
| 前端 | `前端/<风格名>/DESIGN.md` | 1302 | 无统一编号，靠 `name` 字段识别 | 256,330 |
| 写作 | `写作/<风格名>/DESIGN.md` | 50 | 无编号 | 2,451 |
| 合计 | | **2048** | | **458,138** |

约 22 MB，五份基础方法论文档不计入上表。

每份规格书结构统一，便于小模型直接读取：front matter 放全部 token（色值、字号、圆角、间距、组件），正文只保留表格、规则与禁用清单。正文放不下的零散数值收在末尾「其他参数」，3D 资产规格书在 YAML 之后附一节「速读」。

## 目录结构

```
/
├── SKILL.md                    # 路由表，先读这个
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
│   ├── 场景/
│   │   ├── 营销落地页.md
│   │   ├── 应用界面.md
│   │   ├── 内容与文档站.md
│   │   └── 游戏界面.md
│   └── 包豪斯/DESIGN.md
└── 写作/
    ├── Humanizer-zh.md
    └── 鲁迅风格/DESIGN.md
```

双层：每个领域一份**基础方法论文档**（思维方式、工作流程、自我批判），每个风格一份 **`DESIGN.md`**（可执行参数）。

前端多一级（四级）：`SKILL.md` → `前端/Frontend-design.md` → `前端/场景/<场景>.md` → `前端/<风格名>/DESIGN.md`。原 418 行的基础文档按场景拆开，做落地页不必读游戏手感，做后台不必读营销节奏。

## 怎么用

**人**：读 [SKILL.md](SKILL.md) 第一节的领域表，确定领域；读基础方法论拿到判断框架，再打开具体风格的 `DESIGN.md` 取参数。两者都要。

**AI**：把 `SKILL.md` 当入口。它规定了领域判定、风格定位命令、五类规格书各自的读法、冲突与缺失处理，以及交付前自查。不要跳过它直接读风格文档——同名风格跨领域重复，选错领域会套错整套参数。前端按四级走：先读 `Frontend-design.md` 的规范值，再按任务读一份 `场景/` 文档，最后只取 `DESIGN.md` 里该场景用得到的字段。

两条通用规则：

1. **规范书优先。** `DESIGN.md` 的硬性规定高于基础方法论；方法论只兜住规格书没覆盖的决策点，比如入场的情绪张力、转场的逻辑隐喻、文案语气。写作是例外：`Humanizer-zh.md` 不依赖任何 `DESIGN.md`，纯润色任务只读它，风格仿写才加读风格卡。
2. **缺规格就停下。** 目标风格没有 `DESIGN.md` 时先问用户，不要自创一套视觉系统。

## 五类规格书格式不同

同样的文件名，内部结构完全不同，读法也不同。

| 领域 | 格式 | 参数在哪 |
| --- | --- | --- |
| 2D 视频 | 中文 Markdown + 表格 | `文档信息` 表（编号、风格分组、关键词、基准帧率），色彩、动效时长、字体、间距各章 |
| 3D 资产 | YAML front matter + 速读 | `model` `geometry` `materials` `dimensions` `animation` `export` `constraints`；文末 `速读` 是同一批参数的中文摘要 |
| 3D 视频 | 中文规格书，十四节 | ST 编号的一代汇总在 `10. 参数速查`，禁用项在 `12. 禁止事项`；纯数字编号的一代参数散在 `0. 风格速览` 与各章，禁用项在 `11. 禁忌与常见误区` |
| 前端 | YAML design tokens + 正文表格 | front matter 的 `colors` `typography` `rounded` `spacing` `components`；正文按 token 列成表，末尾是 `必须` / `禁止` / `其他参数` |
| 写作 | 中文规则卡 | `必须` `禁止` `要点` `注意事项` `结构统一`，无量化参数 |

## 检索

目录名靠不住：3D 全用英文 slug，前端中英混排还带编号后缀（`蒸汽波（314）`），2D 视频、3D 视频、写作用中文名。按三级兜底查，命令都实测过。

```bash
# 1. 按目录名
ls "前端" | grep -F "包豪斯"

# 2. 按正文关键词（英文名、中文译名、描述词都能命中）
grep -rl --include=DESIGN.md "Bauhaus" "前端" | head -5

# 3. 按编号反查，一条命中
grep -rl --include=DESIGN.md "ST-104" "3D视频" | head -5
```

检索限定在单个领域目录下，跨领域查会把其他领域的同名风格一起命中。某个领域现在收录了多少套：

```bash
for d in 2D视频 3D 3D视频 前端 写作; do echo "$d $(find "$d" -mindepth 2 -name DESIGN.md | wc -l)"; done
```

## 已知不一致

这些是现状，不是笔误，读的时候留个心：

- **3D 视频有两代模板。** 200 份用 `ST-001`–`ST-200` 编号、带 `家族` 字段，章节是 `0. 概览` / `1. 风格定位` / `8. 拍摄与镜头语言` / `9. 分镜示例` / `10. 参数速查` / `12. 禁止事项`；另外 196 份用纯数字编号（如 `178`）、标注 `统一模板：3D-VIDEO-DESIGN-v1`，章节是 `0. 风格速览` / `1. 视觉风格` / `8. 分镜节奏模板（8 秒闭环）` / `9. AI 视频提示词模板` / `10. 质量验收清单` / `11. 禁忌与常见误区`。两代都是十四节，编号体系和章节名都不同，参数位置也随之变化，按编号找风格时两种都要能读。
- **基础文档正文自引旧文件名。** `2D-Video-Design.md` 自称 `2D-video-design.md`，`3D-Design.md` 自称 `3D-design.md`，`3D-Video-Design.md` 自称 `Skill.md`。实际路径以 `SKILL.md` 的表为准。
- **前端 `version` 字段混用。** 832 份 `"alpha"`、470 份 `1.0`；`name` 字段现已全部补齐。
- **同名风格跨领域并存。** `包豪斯`、`赛博朋克` 在 `2D视频/` 和 `前端/` 下各有一套，参数并不相同。`蒸汽波` 在前端还有 `蒸汽波（314）` 这样的编号后缀版本。

## 新增一套风格

放在 `<领域>/<风格名>/DESIGN.md`，目录名跟随该领域现有习惯：3D 资产用英文 slug，其余用中文风格名。编号取该领域当前最大值加一（前端和写作不编号）。

一份规格书至少要有四样东西：编号与名称、一句话定位、量化参数、禁用清单。缺量化参数的规格书没法执行——形容词交给基础方法论，规格书只放能被检查的数字。

## 文档版本

本 README 的统计基于 2026-12-05 的文件状态。目录会增长，数量以 `find` 实测为准。

## 效果截图

**测试环境：WorkBuddy+Agnes 3.0 Flash**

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

间接使用（提炼其设计原理）：

Open-Design:[仓库链接](https://github.com/nexu-io/open-design).

Taste-Skill:[仓库链接](https://github.com/Leonxlnx/taste-skill).

Ui-Ux-Pro-Max-Skill:[仓库链接](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill).

## 联系方式

邮箱：3751385729@qq.com
