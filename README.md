# AI Dev OS

跨项目 Chat / Coding Agent 协作的最小运行协议与逐步演进的工具集合。

- 长期架构：V1.2（冻结建议已通过设计审查，待 Human 正式确认）。
- 当前运行方案：V1.4 consolidated；协议：0.0-draft.4；Mode A。
- 当前阶段：V0.0 Workflow Validation；允许准备环境，真实任务尚未获准。
- 已知资源：Windows、macOS、GitHub Free、ChatGPT Plus、Claude Pro。其余待选。

## 从这里开始

1. 阅读 [PILOT.md](docs/PILOT.md)，确认 [架构冻结 ADR](docs/adr/019-architecture-freeze.md)。
2. 选择低风险真实项目、工具、隔离方式与测试策略，填写 [SETUP.md](docs/SETUP.md)。
3. 完成负向权限测试、依赖准备、协议加载、Patch 与发布演练、Chat 访问验证。
4. Human 确认测量协议及 READY 后，交替执行五个基线与五个试点任务。
5. 在 [PILOT_LOG.md](docs/PILOT_LOG.md) 记录数据与恢复演练，决定 Go / Revise / Stop。

## 文档入口

| 文件 | 用途 |
|---|---|
| [AGENTS.md](AGENTS.md) | Executor 唯一通用行为协议，复制到试点仓库后补充项目规则 |
| [CLAUDE.md](CLAUDE.md) | Claude Code 兼容入口，实际加载须测试 |
| [DESIGN.md](docs/DESIGN.md) | V1.2 长期架构，不属于当前建设清单 |
| [PILOT.md](docs/PILOT.md) | 唯一有效的 V1.4 运行方案 |
| [SETUP.md](docs/SETUP.md) | Human 所有的实际验收记录，不保存真实凭据 |
| [PILOT_LOG.md](docs/PILOT_LOG.md) | 测量、事件、恢复与复盘 |
| [REVIEW.md](docs/REVIEW.md) | 五轮审查决议及未验证事项 |
| [CHANGELOG.md](CHANGELOG.md) | 版本历史 |
| [templates/](templates/) | Issue、PR、Handoff 与常用 Prompt |

历史资料不构成运行指令。运行以当前 PILOT 和 Human 已批准的 SETUP 为准；AGENTS 是其行为层，不替代外部技术控制。若发生冲突，停止相关操作，不自行扩大权限。

当前不开发 CLI、Registry、Context Compiler、调度器、自动模型路由或中央服务。GitHub Free 私有仓库不得假定存在付费分支保护能力；Mode A 依赖人工发布，不声称具有强制独立审批。无需为准备阶段升级订阅；API 认证可能额外计费。

本包仅包含文档，不包含已配置环境、实际 GitHub 仓库或已验证测试结果。建议先在可信本地目录解压并审查，确认后再由 Human 初始化 Git。
