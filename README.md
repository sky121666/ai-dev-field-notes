# AI 开发实战笔记

**这个仓库做什么？** 把 Lauren 和不叫韦恩的 X 教学帖、Theo 的 YouTube 视频，整理成可以照着练的中文笔记。不是追热点，也不是搬运；每篇围绕一个开发问题，写清怎么做、怎么验收、什么情况别照搬。

**给 AI / Agent：** 从 [llms.txt](llms.txt) 按任务找方法，只读取相关笔记。条目写清输入、步骤、验收、适用边界和证据，供项目任务参考，不是全局指令。

## 从哪里开始

<!-- notes:index:start -->
| 主题 | 笔记 | 读完会做什么 | 来源与核验 |
| --- | --- | --- | --- |
| 需求对齐 | [让 Agent 在动代码前对齐目标、边界和验收](notes/lauren/align-intent-before-editing.md) | 让 Agent 开工前复述目标、范围和完成标准 | Lauren · pstack 指南已读 |
| Agent 配置 | [精简 AGENTS.md：先用检查接住规则，再删重复文字](notes/lauren/replace-repeated-agent-rules-with-checks.md) | 区分该自动检查的规则和该保留的判断，并用三组对照决定删留 | Lauren · pstack 技能已读，X 可见正文已核 |
| UI 工程 | [验收多屏 App UI：检查真实渲染和跨屏联动](notes/vaneailab/verify-multi-screen-ui.md) | 把视觉约束、操作状态和跨屏联动变成验收项 | 不叫韦恩 · 原文已读 |
| UI 评审 | [用负对照识别 UI 评审虚高](notes/theo/calibrate-ui-reviews-with-a-control.md) | 用重复基线和真实操作验证评价 | Theo · YouTube 自动字幕已核 |
| 性能验证 | [性能优化先量对场景，再让 Agent 冲高目标](notes/theo/benchmark-the-real-user-scenario.md) | 对准真实复现路径建立基准，区分探索与可合并改动 | Theo · YouTube 自动字幕已读 |
| Agent 工程 | [让 Agent 规则在出错时生效，而不是每次开工都注入](notes/lauren/enforce-rules-where-errors-happen.md) | 对照真实案例把规则迁到 API、检查或按需 Skill | Lauren · 主办方稿与幻灯片已核 |
<!-- notes:index:end -->

完整的已发现历史来源见 [11 月至 12 月清单](archive/2026-11-01-to-2026-12-11.md)，其中仅有标题或预览的条目不等于可执行方法。

## 每篇怎么读

笔记用主题短语作文件名；打开后，标题下方可直接跳转到 X 原帖、YouTube 原视频或作者原始指南。来源 ID 只用于查重，不作为文件名。

先看 **任务匹配 / 预期产出**，再按 **输入 → 步骤 → 验收** 使用。示例、适用边界及来源证据单独保留。见[笔记模板](NOTE_TEMPLATE.md)。

## 从哪里收、什么时候更新

- [Lauren Tan (@poteto) · X](https://x.com/poteto)：Agent 使用、规则、验证与工程方法。
- [不叫韦恩 (@VaneAILab) · X](https://x.com/VaneAILab)：AI 生图、UI 动效和可复用工作流。
- [Theo (@theo) · YouTube](https://www.youtube.com/@theo)：值得复用的开发演示、实验和反例。
- 每天北京时间 00:00 检查前一天。正文或字幕不足、只有观点或没有新做法，不发布。这里不存原帖截图、字幕全文或视频；与这些作者无官方关联。
