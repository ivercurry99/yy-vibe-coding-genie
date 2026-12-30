# yy-vibe-coding-genie

<p align="center">
  <img src="assets/readme/hero.svg" width="900" alt="终端窗口：用户输入一句话需求，技能判定智能默认并输出需求确认单；右侧为 skills 目录三层模块结构——核心层门禁与记忆、步骤层澄清实施打磨、插件层按项目自动开关">
</p>

<p align="center">
  <a href="https://github.com/ivercurry99/yy-vibe-coding-genie/actions/workflows/ci.yml"><img src="https://github.com/ivercurry99/yy-vibe-coding-genie/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
  <img src="https://img.shields.io/badge/platform-win%20%7C%20mac%20%7C%20linux-lightgrey" alt="跨平台">
</p>

把一句「帮我做个 XX」变成一个管得住的项目：先聊清需求，再去 GitHub 找能复用的方案，然后一个功能一个功能地做，每个功能过五道门禁。进度写在 PROGRESS.md 里，换个会话能接着做。

可以装进编程助手当技能用，也可以直接跑命令行脚本。脚本只依赖 Python 标准库。

不熟悉工程流程的人说一句想法就行，全程自动。熟悉 AI 的人可以自己点名阶段、调强度、把某个环节换成自己的技能（见下文「熟悉 AI 的用户怎么用」）。

<p align="center">
  <img src="assets/readme/panorama.svg" width="900" alt="技能全景：一句话需求进入后，经过核心层、步骤层、插件层三层模块和七个阶段，输出可上线的成品；标出用户需要确认的三个环节">
</p>

- 写代码的和测试的不是同一个角色，审查员另查越界改动和五类失控
- 同一个 bug 连修两次没修好就停下重估，不做第三次同样的尝试
- 改文案、调样式这类小改动直接改；碰到数据、鉴权、支付就升级成全流程
- 宿主缺少某项能力时换等价做法，并在回复里写明

## 实际运行效果

```text
$ python scripts/scaffold_project.py scaffold --name my-notes \
    --brief "做个读书笔记工具" \
    --modules "笔记列表,标签筛选,导出 Markdown" --output ../workspace

创建：12 项
  + docs/planning/01-project-charter.md      立项说明
  + docs/planning/02-feature-list.md         功能清单
  + docs/planning/03-project-dossier.md      项目管理档案
  + docs/planning/04-roadmap.md              推进计划
  + docs/planning/05-tech-stack.md           技术栈选型
  + docs/planning/06-architecture.md         项目架构
  + docs/planning/07-engineering-norms.md    工程规范
  + phases/01-design.md                      架构师交接
  + phases/02-impl.md                        开发者交接
  + phases/03-test.md                        测试员交接
  + phases/04-review.md                      审查员交接
  + PROGRESS.md                              进度记录

$ python scripts/scaffold_project.py validate ../workspace/my-notes

校验 → PASS
  ✅ 7 份立项文档齐全 — OK
  ✅ phases/ 交接文件齐全 — OK
  ✅ PROGRESS.md 存在（记忆兜底）
  ✅ PROGRESS.md 含续做锚点 — 含
```

重复运行 scaffold 不会覆盖已有文件，只补缺失项；需要覆盖时显式加 `--force`。

## 为什么需要它

用 AI 做项目常见三类问题，每类对应一个机制：

| 问题 | 对应机制 |
|---|---|
| 需求没说清就开始写代码，越写越偏 | 立项阶段先产出 7 份文档；信息不全时用默认值补齐并说明假设，不反复追问 |
| AI 自己写的代码自己测，问题发现不了 | 五个角色分开：架构师 / 开发者 / 测试员 / 审查员 / 调度员，测试员不兼开发者 |
| 换个会话就忘了之前做到哪 | 进度写入 PROGRESS.md，任何会话先读这个文件再继续，不依赖聊天记录 |
| 项目越写越乱：样式各写各的、重复造轮、参数写死、文档过期 | 审查员逐类查五类失控；打磨阶段盘点设计清单统一样式；功能变化后文档巡检同步 |

## 工作方式

改文案、调样式这类小改动，说明改法后直接改，跑一次相关快测就结束。新项目和新功能才走七阶段。小改动做到一半碰到数据、鉴权、支付、删文件这类逻辑，会停下来升级成全流程。

主技能文件只放导航。七个阶段各配一份子技能文档，做到哪一阶段读哪一份，不一次全读。

阶段 0 在计划模式下做，只聊需求、不动手：

1. 进入计划模式，说明需求确认后才开始写
2. 调用 `brainstorming` 或 `grill me` 技能澄清需求；宿主没有就先安装（`npx skills add obra/superpowers`）再调用
3. 按核心模块在 GitHub 找 2-3 个能复用的开源项目，结果写进技术选型文档的「复用参考」节
4. 输出《需求确认单》：目标用户、核心价值、功能边界、风格偏好
5. 用户确认后退出计划模式，进入实施

澄清技能装不上、或者宿主没有网络时，会在回复里写明用了哪种替代做法，不会跳过不提。

立项 → 骨架 → 迭代。每个功能过五道门禁：

| 闸 | 谁查 | 查什么 |
|---|---|---|
| Gate 0 | 架构师 | 需求说清楚了吗？有明确的完成标准吗？ |
| Gate 1 | 调度员 | 设计文档完整吗？ |
| Gate 2 | 开发者 | 代码可运行？smoke case 跑过了？ |
| Gate 3 | 测试员（≠ 开发者） | 测试全过？覆盖主路径 + 至少 2 条边界？ |
| Gate 4 | 审查员（≠ 架构师） | 架构合规？文案无 AI 模板痕迹？ |

调度员在 `phases/` 末尾签字，签完才能进入下一个功能。每次只做一个功能，做完一个再下一个。

## 使用

### 方式 A · 命令行（不需要 Agent）

```bash
git clone https://github.com/ivercurry99/yy-vibe-coding-genie.git
cd yy-vibe-coding-genie
python scripts/scaffold_project.py scaffold \
  --name "my-notes" \
  --brief "做个读书笔记工具" \
  --modules "笔记列表, 标签筛选, 导出 Markdown" \
  --output ../workspace
python scripts/scaffold_project.py validate ../workspace/my-notes
```

### 方式 B · 装进编程助手

```text
帮我安装「https://github.com/ivercurry99/yy-vibe-coding-genie」这个技能。
```

### 方式 C · 不装技能

把 [SKILL.md](./SKILL.md) 交给任意支持读文件的 Agent，按文档执行即可。

## 三层模块

| 层 | 内容 | 何时启用 |
|---|---|---|
| 核心层 | 五角色门禁、进度记忆 | 始终启用 |
| 步骤层 | 需求澄清、实施与收尾、打磨 | 做到该阶段才读对应文档 |
| 插件层 | UI 视觉定稿（yy-ui-webgen）、UX 体检（yy-ux-review）、部署托管、发版评审 | 按项目类型判断，可手动关 |

判断规则：需求里提到网页或界面就开 UI 模块，提到上线或服务器就开部署模块，纯命令行工具不开 UI。结果会写进需求确认单，想改说一句话就行。

## 熟悉 AI 的用户怎么用

- **手动姿态**：直接下指令，不用填项目信息表。可以只跑某一段（「只做需求澄清」「只跑阶段 3 的门禁」），也可以跳步。门禁和越界检查不会因为手动而跳过。
- **调强度**：快速档（一人兼任角色，测试和越界检查保留）/ 标准档（五角色，默认）/ 严格档（加发版评审会和全量回归）。
- **换环节**：需求澄清、代码审查、修 bug、收尾治理四个环节可以说「这一环用我的 XX 技能」，证据标准不变，仍要拿到测试结论、diff 或审查报告。
- **只装一个子技能**：七个子技能各有独立的 frontmatter，只要其中一个环节就用宿主技能市场单独安装，或把 `skills/yy-*/` 对应目录放进技能目录。

## 多模型 / 多 Agent

核心流程只依赖读写文件、提问、执行命令。其余能力缺失时按等价方案降级，不卡死：

| 缺少的能力 | 降级方案 |
|---|---|
| 子智能体 | 单人按角色串行切换，门禁一项不少 |
| 宿主记忆系统 | 用 PROGRESS.md 作为唯一事实来源 |
| superpowers 头脑风暴 / grill me 技能 | 先安装再调用；装不上才改用等价开放式提问，并声明原因 |
| 去 AI 味技能 | 按 6 项 checklist 逐条人工检查 |
| 联网能力 | 无法做 GitHub 调研时声明「选型基于本地常识，需人工核对」 |

完整适配矩阵与常见故障修复见 [references/model-agent-matrix.md](references/model-agent-matrix.md)，降级细节见 [references/fallback-strategy.md](references/fallback-strategy.md)。

## 质量保障

39 个单元测试（含技能结构 lint 校验），CI 在 Python 3.10 / 3.11 / 3.12 上自动运行（语法检查、脚手架冒烟、幂等性、结构完整性、覆盖率门槛）。顶部 CI 徽章绿即表示当前版本通过全部检查。

## 文档索引

| 文档 | 内容 |
|---|---|
| [SKILL.md](./SKILL.md) | 主导航：定位、任务分级、七阶段路由、衔接表、鲁棒性规则 |
| [skills/yy-clarify/SKILL.md](skills/yy-clarify/SKILL.md) | 阶段 0 子技能：计划模式需求澄清、brainstorming 调用、GitHub 调研、需求确认单 |
| [skills/yy-harness/SKILL.md](skills/yy-harness/SKILL.md) | 阶段 1/3/5 子技能：五角色 / 五道门禁 / 测试节奏 / 修 bug 路径 / 发版四卡点 |
| [skills/yy-memory/SKILL.md](skills/yy-memory/SKILL.md) | 阶段 2 子技能：进度记忆纪律——同步、恢复、压缩 |
| [skills/yy-dev/SKILL.md](skills/yy-dev/SKILL.md) | 阶段 3/6 子技能：开发思维、版本管理、部署、重要操作前三问 |
| [skills/yy-polish/SKILL.md](skills/yy-polish/SKILL.md) | 阶段 4 子技能：去 AI 味 6 项清单、交互品质 8 条、设计一致性盘点 |
| [skills/yy-ui-webgen/SKILL.md](skills/yy-ui-webgen/SKILL.md) | 插件层子技能：UI 先行视觉定稿（设计体系锚定生成 DESIGN.md → 效果图锁定 → 素材拆分 → 高还原 → 动效按状态变化找点 → 量化验收），用户同意才加载 |
| [skills/yy-ux-review/SKILL.md](skills/yy-ux-review/SKILL.md) | 插件层子技能：UX 体检（沿任务流 10 维度诊断，输出带评级的 HTML 报告），用户同意才加载；也可独立用于审查任意已有产品 |
| [references/power-user.md](references/power-user.md) | 进阶：手动姿态、强度三档、环节槽位（用户点名时才读） |
| [references/harness-extra.md](references/harness-extra.md) | 发版：评审会、四卡点、多模型交叉评审（阶段 5 才读） |
| [references/fallback-strategy.md](references/fallback-strategy.md) | 全局：能力降级策略 |
| [references/prompt-engineering.md](references/prompt-engineering.md) | 全局：各阶段结构化 Prompt 模板 |
| [references/model-agent-matrix.md](references/model-agent-matrix.md) | 全局：模型档位适配矩阵 + 回归红线 + 故障修复 |
| [evals/evals.json](evals/evals.json) | 10 条核心评估用例 |

## License

[MIT](./LICENSE) © ivercurry99
