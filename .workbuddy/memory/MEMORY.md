# 工作区长期记忆 · skill publish

## 技能清单与发布状态

- `yy-vibe-coding-genie`：通用项目工程化技能，GitHub ivercurry99/yy-vibe-coding-genie。v1.3.0（2026-10-25）：阶段 0 有「UI 路由询问」步骤——涉及 UI 的项目先问用户是否调用 yy-ui-first-webgen，用户可拒绝
- `yy-ui-first-webgen`：UI 先行的高还原网页开发技能，GitHub ivercurry99/yy-ui-first-webgen，v1.0.0（2026-10-25 首发）。五阶段：页面结构 → UI 提示词+效果图锁定 → 素材拆分 → 模块化高还原 → 对比验收；无生图能力降级为文字版设计规格书
- `yy-skill-publish`：董事长的项目发布流程技能，位于本项目 `.trae/skills/yy-skill-publish/`（六阶段：法律自查 → About/Topics → README → Release → 分享帖 → 自举；模板在 templates/）。发布项目到 GitHub 时董事长指定用这个，不是 ~/.workbuddy/skills/publish-skill-to-github
- 分享帖目录约定：`skill publish/tiezi/<项目名>/`（juejin.md / v2ex.md / jike.md）

## 踩坑

- 主技能仓库出现过本地/远端同名重复提交（仅 CRLF/LF 行尾差异），push 被拒：先 `git diff A B --ignore-cr-at-eol` 确认无实质差异，再 `git rebase --skip`，不要强推
- Windows 下 git 会在提交时警告 LF→CRLF 转换，属正常现象
