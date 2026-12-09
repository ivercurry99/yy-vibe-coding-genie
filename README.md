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

说一句「我想做 XX」，它替你把需求聊清、调研开源方案、按五道门禁逐个功能开发，进度可跨会话续做。可装进编程助手，也可命令行运行；脚本只依赖 Python 标准库。

- **从一句话到上线**：需求澄清 → GitHub 调研 → 7 份立项文档 → 逐功能过五道门禁 → 部署收尾
- **智能默认**：做网站自动开 UI 模块，做命令行工具自动关；小白全程无感，进阶一句话自定义
- **跨会话续做**：进度写进 PROGRESS.md，换个会话说「接着做」就能续
- **零依赖**：只依赖 Python 标准库，Windows / macOS / Linux 通用

## 实际运行效果

```text
$ python scripts/scaffold_project.py scaffold --name my-site \
    --brief "做个人网站，作为别人了解我的入口" \
    --modules "文章列表,生活记录,社交按钮" --output ../workspace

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

$ python scripts/scaffold_project.py validate ../workspace/my-site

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

不是每个请求都走全流程：改文案、调样式这类小改动，说明改法后直接改、跑一次相关快测就完事；新项目和正经功能才走完整七阶段。小改动做到一半碰到高风险逻辑（数据、鉴权、支付、删文件）会自动升级走全流程。

主技能是一张导航表：七个阶段各配一个子技能文档，做到哪一阶段才读哪一份，不全量加载——弱模型读得动，token 也省。

**先聊清需求，再写代码。** 阶段 0 默认在计划模式下进行，不动手实施：

1. 进入计划模式，说明「需求确认后才开始写」
2. 主动调用 `brainstorming` 或 `grill me` 技能澄清需求；宿主没有就**先安装**（`npx skills add obra/superpowers`）再调用
3. 按核心模块在 GitHub 检索 2-3 个可复用开源项目，结果写进技术选型文档的「复用参考」节
4. 输出《需求确认单》：目标用户、核心价值、功能边界、风格偏好
5. 用户确认后退出计划模式，进入实施

澄清技能实在装不上、或宿主没有网络能力时，会明确写出降级声明，不会静默跳过。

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
  --name "my-personal-site" \
  --brief "做个人网站，作为别人了解我的入口" \
  --modules "文章列表, 生活记录, 社交按钮" \
  --output ../workspace
python scripts/scaffold_project.py validate ../workspace/my-personal-site
```

### 方式 B · 装进编程助手

```text
帮我安装「https://github.com/ivercurry99/yy-vibe-coding-genie」这个技能。
```

### 方式 C · 不装技能

把 [SKILL.md](./SKILL.md) 交给任意支持读文件的 Agent，按文档执行即可。

## 按需组合（三层模块）

技能分三层装载，轻量不浪费：**核心层**（五角色门禁 + 进度记忆）任何项目都启用；**步骤层**（澄清 / 实施 / 打磨）做到哪个阶段读哪份；**插件层**（UI 视觉定稿、部署托管、发版评审）按项目类型自动开关——做命令行小工具就自动不开 UI 模块，小白全程无感，进阶用户一句话即可自定义启停。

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
| [skills/yy-polish/SKILL.md](skills/yy-polish/SKILL.md) | 阶段 4 子技能：去 AI 味 6 项清单与设计一致性盘点 |
| [references/fallback-strategy.md](references/fallback-strategy.md) | 全局：能力降级策略 |
| [references/prompt-engineering.md](references/prompt-engineering.md) | 全局：各阶段结构化 Prompt 模板 |
| [references/model-agent-matrix.md](references/model-agent-matrix.md) | 全局：模型档位适配矩阵 + 回归红线 + 故障修复 |
| [evals/evals.json](evals/evals.json) | 6 条核心评估用例 |

## License

[MIT](./LICENSE) © ivercurry99
