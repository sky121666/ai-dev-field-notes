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
| 需求分析 | [先给模糊需求命名，再决定项目怎么做](notes/lauren/reframe-vague-project-briefs.md) | 同一条歧义得到不同验收结果；交给另一个人，他不看讨论也能判断该做哪个。 | Lauren Tan · 作者公开配套文档已核 |
| 状态机验证 | [用状态图和反例验收重试逻辑](notes/lauren/model-retries-and-state-transitions.md) | 演示一个故意删除保护的版本如何失败；通过结果写明模型范围和未覆盖的外部行为。 | Lauren Tan · 作者公开配套文档已核 |
| 形式化验证 | [形式化验证先挑一个会伤到用户的不变量](notes/lauren/choose-one-formal-invariant.md) | 报告具体性质、模型边界、绑定的代码位置、故意破坏的失败结果；能用几句业务语言解释反例。 | Lauren Tan · 作者公开配套文档已核 |
| 实证验证 | [用可核对产物替代 Agent 的口头验收](notes/lauren/require-inspectable-verification.md) | 至少能指出可重跑的入口、原失败、修后观察结果。只编译过不能声称用户路径已验收。 | Lauren Tan · 作者公开配套文档已核 |
| 交互动效 | [移植参考动效时先复现交互，再融入项目](notes/vaneailab/port-motion-as-interaction-states.md) | 快速往返操作不跳帧到旧状态；指针离开与键盘路径都有正确结果；减少动态效果时依然可用；帧率以目标设备实测。 | 不叫韦恩 · 作者公开配套文档已核 |
| 产品制作 | [把产品卖点写成摄影能拍出来的分镜](notes/vaneailab/proof-product-claims-storyboard.md) | 现场人员拿到分镜能拍摄；每句具体主张对应画面或获授权证据，拍不到的提前备选，不用视频特效假装检测。 | 不叫韦恩 · 作者公开配套文档已核 |
| 视频工作流 | [不露脸口播先验三秒样片，再渲整条](notes/vaneailab/approve-a-three-second-video-sample.md) | 在实际目标尺寸试听并检查文字有没有裁切，字幕与停顿是否吻合；明确全片哪些是实景、哪些只是示意。 | 不叫韦恩 · 作者公开配套文档已核 |
| 图片交付 | [把原图、模拟预览和发布素材分开验收](notes/vaneailab/proof-preview-before-export.md) | 区分三类文件；固定一组输入跑导出并查看最终文件而不是只看预览；主体、文字、透明/裁切边缘可逐项查。 | 不叫韦恩 · 作者公开配套文档已核 |
| 角色一致性 | [做动态表情包先锁角色，再批量生成动作](notes/vaneailab/validate-sticker-identity-before-batching.md) | 两个动作都能辨认出同一个角色；循环末尾不突跳；背景与主体分离；输出文件能在目标会话里播放。 | 不叫韦恩 · 作者公开配套文档已核 |
| UI 交互验收 | [把“做得高级一点”改写为可验收的交互要求](notes/vaneailab/write-testable-ui-interaction-briefs.md) | 把“跟手”变成可复现的动作、状态和反例，再校验改前改后。 | 不叫韦恩 · 作者配套指南已核 |
| 回归测试 | [把偶发故障变成可回放的回归测试](notes/lauren/turn-rare-failures-into-replayable-tests.md) | 把一次偶发故障固定成改前失败、改后通过的回放。 | Lauren · X 公开索引正文已核，练习未实跑 |
| 阅读体验 | [给文章加脚注和目录时，别让读者丢了正在读的位置](notes/vaneailab/preserve-reading-position-in-article-interactions.md) | 验收脚注开关、目录跳转及键盘焦点是否保住阅读位置 | 不叫韦恩 · 原帖可见正文已核，练习未实跑 · 来源 ID：x:2132326279630438408 |
| 视频时间轴 | [让视频预览和导出共用同一个时间轴](notes/vaneailab/render-video-from-timeline-time.md) | 用乱序取帧和短片抽查检验预览、导出是否一致 | 不叫韦恩 · 文章正文已核，练习未实跑 · 来源 ID：x:2132842704702935358 |
| Agent 交接 | [恢复搁置的 Agent 任务前，先验证它还值不值得做](notes/theo/check-stale-agent-work-before-resuming.md) | 核对默认分支和原问题，再决定继续、等待还是建议结束 | Theo · 作者技能已核，练习未实跑 · 来源 ID：yt:oOSVfJ3PUIs |
| 发布工作流 | [跨平台同步文章时，先验证素材，再写入草稿箱](notes/vaneailab/verify-media-before-draft-sync.md) | 按原文顺序核对素材，缺图先拦截，草稿与发布分开 | 不叫韦恩 · 原文和配套仓库已核，练习未实跑 · 来源 ID：x:2133902298627666349 |
- [并行 Agent 攒出一批 PR 后，分开评估收益和上线风险](notes/theo/review-parallel-agent-prs-by-benefit-and-risk.md)：独立判断候选改动的收益与上线风险，避免把绿灯或票数当上线证据。
- [用历史失败样本验证 Agent 配置减负是否真的有效](notes/theo/evaluate-agent-settings-from-past-failures.md)：用正负样本和保留样本比较配置，独立记录质量、时间与 token。Theo · 公开视频转写已核，练习未实跑 · 来源 ID：yt:vndWIXZtD1A。
- [Agent 历史太占空间：先测旧工具输出是否还有人用，再设计清理](notes/theo/measure-tool-output-reuse-before-pruning.md)：先记录旧输出访问与实际依赖，再在副本测试保留规则、恢复和回收空间。Theo · 作者实现 PR 已核；视频字幕与原创练习未核/未实跑 · 来源 ID：yt:y5oHwVreTn8。
- [给热点代码算带宽预算：先判断该少搬数据，还是继续调循环](notes/lauren/budget-hot-path-memory-traffic.md)：估算整帧读写量，判断是否值得消除中间缓冲。Lauren · 公开索引交叉核对，像素运算已核，性能未实测 · 来源 ID：x:2139142978375463208。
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
