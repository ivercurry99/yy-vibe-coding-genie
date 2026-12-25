# 设计体系速查表（阶段 B 第 1 步：锚定用）

> 何时读：阶段 B 第 1 步「设计体系锚定」执行时。
> 产出：项目根目录 DESIGN.md（体系 tokens + 断点 + 组件规格）。
> 停止点：DESIGN.md 写完并有来源标注，UI 提示词从它出发。

Apple、Google、微软等大厂把审美写成了公开的设计说明书——从两个按钮隔几个像素，到整页布局、视觉层级、多端断点，全有现成标准。锚定它们，AI 就不用凭感觉设计。

## 纪律（先读这个再动手）

1. **现场读官方文档为准**：不凭训练记忆复述规范，打开下表 URL 读当前版；DESIGN.md 里标注来源与读取日期
2. **只提取规则值，不复制原文**：DESIGN.md 是「当前代码的设计目录」，不是规范全文镜像；每条写成可执行的数值/规则
3. **主体系优先**：选了两套时定一个主体系，第二套只取与主体系不冲突的部分（如 Carbon 的间距刻度 + Ant 的栅格），冲突时以主体系裁决并在 DESIGN.md 写明裁决
4. **无网络降级**：读不了官方文档时，用本地常识建立轻量 tokens（4px 基准刻度、8 的倍数间距、24 栏栅格），并在 DESIGN.md 顶部写明「未锚定官方规范，需人工核对」——降级必须声明

## 智能默认映射

| 项目类型 | 默认体系 | 理由 |
|---|---|---|
| 个人网站、移动端应用 | Apple HIG + Material Design 3 | HIG 管留白与视觉层级，MD3 管多端响应式 |
| SaaS 产品、数据看板 | IBM Carbon + Ant Design | Carbon 的 2-64px 刻度适合信息密集型，Ant 的 24 栏栅格适合后台 |
| 效率工具、团队协作软件 | Microsoft Fluent 2 + Atlassian | Fluent 的 4px 体系管组件关系，Atlassian 管几十个页面的全局统一 |

用户想换随时可换；用户没提 → 按上表默认并告知一句，不追问。

## 六家速查表

| 体系 | 一句话定位 | 核心规则 | 官方文档 |
|---|---|---|---|
| 🍎 Apple HIG | 苹果人机界面指南 | 布局、留白、视觉层级、不同设备适配规则 | developer.apple.com/design/human-interface-guidelines |
| 🔵 Material Design 3 | 谷歌设计系统 | 响应式布局、手机/平板/桌面断点 | m3.material.io/foundations/layout |
| 🟦 Microsoft Fluent 2 | 微软设计体系 | 4px 间距体系，统一间距规则控制组件关系 | fluent2.microsoft.design/layout |
| 🖥️ IBM Carbon | 企业级设计系统 | 2px 到 64px 标准间距刻度，适合信息密集型页面 | carbondesignsystem.com/building-blocks/spacing |
| 🔷 Atlassian DS | 复杂项目全局间距管理 | 大规模页面的统一视觉风格 | atlassian.design/foundations/spacing |
| 🐜 Ant Design | 经典 24 栏栅格 | 管理后台、数据看板、SaaS 布局 | ant.design/docs/spec/layout-cn |

## DESIGN.md 模板（写到项目根目录）

```markdown
# DESIGN.md — 本项目设计体系
> 来源：<体系名> 官方规范（<URL>），读取于 <日期>；主体系 X，辅体系 Y（冲突以 X 为准）

## 1. 间距刻度
<如 4 / 8 / 12 / 16 / 24 / 32 / 48（Carbon），组件内 padding、组件间距、区块间距各用哪档>

## 2. 栅格与布局
<如 24 栏、内容区最大宽、边距（Ant），页面分栏规则>

## 3. 响应式断点
<如 MD3 的 compact / medium / expanded 对应像素值，各断点布局变化>

## 4. 字号层级
<标题 h1-h4 / 正文 / 辅助文字的字号、行高、字重>

## 5. 圆角 / 阴影
<按钮、卡片、弹层的圆角档位与阴影层级>

## 6. 组件规格
<按钮、卡片、表单控件、导航的尺寸与状态；本项目实际用到的组件逐个列>

## 7. Design Tokens 表
<颜色/间距/字号/圆角以 token 名: 值 列表，开发直接引用>
```

## 每次改前端页面时的强制动作

新建或修改前端页面前**必须先读 DESIGN.md**；完成后实际渲染截图（桌面 + 375px 移动端各一张），对照检查对齐、留白、视觉层级、移动端适配——间距不在刻度上、字号不在层级里、组件尺寸不在规格内，按 DESIGN.md 修正后才算完成。验收细则与判定表见 [ui-acceptance.md](ui-acceptance.md)。
