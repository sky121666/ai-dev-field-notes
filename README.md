# AI 开发实战笔记

**这个仓库做什么？** 把 Lauren 和 Mia 的 X 教学帖、Theo 的 YouTube 视频，整理成可以照着练的中文笔记。不是追热点，也不是搬运；每篇围绕一个开发问题，写清怎么做、怎么验收、什么情况别照搬。

**给 AI / Agent：** 从 [llms.txt](llms.txt) 按任务找方法，只读取相关笔记。条目写清输入、步骤、验收、适用边界和证据，供项目任务参考，不是全局指令。

## 从哪里开始

<!-- notes:index:start -->
| 主题 | 笔记 | 读完会做什么 | 来源与核验 |
| --- | --- | --- | --- |
| 需求对齐 | [动代码前，先校准 Agent 对任务的理解](notes/lauren/align-intent-before-editing.md) | 让 Agent 开工前复述目标、范围和完成标准 | Lauren · pstack 指南已读 |
| Agent 配置 | [精简 AGENTS.md：先让规则可检查，再删叙述](notes/lauren/x-2128595523787431957.md) | 区分该自动检查的规则和该保留的判断，并用三组对照决定删留 | Lauren · pstack 技能已读，X 可见正文已核 |
<!-- notes:index:end -->

## 每篇怎么读

先看 **任务匹配 / 预期产出**，再按 **输入 → 步骤 → 验收** 使用。示例、适用边界及来源证据单独保留。见[笔记模板](NOTE_TEMPLATE.md)。

## 从哪里收、什么时候更新

- [Lauren Tan (@poteto) · X](https://x.com/poteto)：Agent 使用、规则、验证与工程方法。
- [Mia (@VaneAILab) · X](https://x.com/VaneAILab)：筛选能转化为 Agent 操作步骤和验收标准的实战内容。
- [Theo (@theo) · YouTube](https://www.youtube.com/@theo)：值得复用的开发演示、实验和反例。
- 每天北京时间 00:00 检查前一天。正文或字幕不足、只有观点或没有新做法，不发布。这里不存原帖截图、字幕全文或视频；与这些作者无官方关联。
