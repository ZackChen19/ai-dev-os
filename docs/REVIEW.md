# Review Decisions — Final consolidation

2026-12-16 review history; consolidation prepared 2026-12-17. 下列为决议摘要，不冒充 Reviewer 原文。

| Round | Finding | Current disposition |
|---|---|---|
| R1 V1.0 | 人与 Agent 共用凭据、自我批准、可修改验证、协议未加载、远端恢复缺失、状态重复、过度建设 | Mode A 无远端凭据；可信独立验证；短 AGENTS；人工远端 checkpoint；最小状态；先试点 |
| R2 V1.1 | Worktree 共享配置/Hooks、候选代码在高权限运行、Actions 风险、Agent 配置路径遗漏、Mode A 不完整、指标与文档问题 | 独立 Clone 和信任边界、默认关闭 Actions、敏感路径检查、Human 发布与验收、五加五、独立文档 |
| R3 V1.2 | 基线不公平、setup 主导、模型凭据与网络风险、传输未选、resume 不明确 | 共同安全基线、经常性 20% 与单独回本、离线验证、Patch 演练、独立 Commit 定义、SETUP/LOG |
| R4 V1.3 | Agent 自主测试与模型凭据规则冲突、依赖准备、学习效应 | DEV-TEST-A/B、Human 风险接受、独立验收、双方同策略、依赖预准备、交替任务 |
| Final V1.4 | Approved for environment setup; real tasks after READY | 接受全部意见；独立专用凭据优先；合并唯一工作文件；不再完整架构 Review |

## Decisions and outstanding conditions

- 长期 DESIGN V1.2 冻结建议；Human 正式批准尚未记录。当前运行 V1.4 consolidated，Executor 0.0-draft.4，Mode A。
- DEV-TEST-A 可用于低风险、无敏感数据、受限网络且可撤销凭据的试点，须 Human 书面接受风险；B 优先在可验证时采用。尚未选择。
- GitHub Free、Windows、macOS、GPT Plus、Claude Pro 已由用户提供；实际工具版本、权限、认证、项目和隔离未验证。
- 回本上限由 Human 根据未来任务数预先确认，不采用默认 20；未确认。
- 协议加载、隔离及子进程网络、凭据撤销、依赖、Patch、仓库设置、Chat 访问、恢复及测量仍须实际证据。
- 最终 Review 是设计层面许可，非安全 sign-off；Reviewer 自述五轮均由同一人/模型完成，没有独立确认、实际仓库检查或本地测试。后续优先独立检查实际配置与证据。

## Consolidation decisions

本包将 V1.3 与 V1.4 合并，不新增架构版本；旧分摊 setup、完整状态机、强制独立 PR 审批、共享 Worktree、强制独立快照、禁止所有 Agent 开发检查等已替代条款不具当前效力。历史 V1.0 原始文件归档，仅供参考。V1.2 DESIGN 从会话重建为语义一致的精简版，不声称逐字复制。其他历史版本和 Review 原文未另存；保留会话或自行导出作为原始记录。

## Next review

先轻量核对文件一致性；随后 Environment Readiness Review、First Task Review、Pilot Evaluation Review。只有实际证据冲突、关键安全问题无法局部解决、外部变化使运行失效或真实业务需要新设施时重开架构。

## References for implementation checks

- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- https://git-scm.com/docs/git-apply
- https://git-scm.com/docs/git-diff
- https://git-scm.com/docs/githooks
- https://git-scm.com/docs/git-worktree
- https://code.claude.com/docs/en/memory
- https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt
- https://developers.openai.com/codex/

本次文件整合未重新在线核查产品能力，实施时核实实际版本及设置。
