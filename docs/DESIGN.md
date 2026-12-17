# AI Development Ecosystem — Long-Term Architecture

Version: V1.2 | Freeze recommended | 非当前实施范围

本文件按对话中 V1.2 DESIGN.md 的内容整合重建，不作为逐字历史原件。长期目标是多项目独立运行、共享能力、模型可替换和持续演进。

## Principles

Stable Core; Replaceable Intelligence; Global Coordination; Local Execution; Persistent State; Independent Evolution; Evidence Before Abstraction; Governed Automation.

## Three operational planes

```text
Human Governance
  → Control Plane (项目选择、优先级、协调)
  → Platform Plane (协议、共享工具、支持能力、模型适配)
  → Execution Plane (独立项目、独立任务)
  → GitHub / Local Workspace (代码、任务、交付证据)
  → Feedback to platform and governance
```

三个平面为逻辑职责，不要求部署三个服务。Human 决策、Chat 规划及辅助审查、Agent 实现测试、Issue 保存契约、PR 保存交付、GitHub 保存共享状态；本地会话不是权威状态。

## Project classification and workspace

| 类别 | 职责 |
|---|---|
| Governance | 全局治理 |
| Infrastructure | AI Dev OS 与工程设施 |
| Capability | 模型、Agent、工具适配 |
| Support | 可复用组件和服务 |
| Business | 产品、应用、研究 |
| Evolution | 实验、评估、方法改进 |

初期一个仓库可承担多个逻辑职责，有独立维护、发布或权限需求才拆分。各项目独立 Git 历史；Workspace 根目录不作为巨型仓库。任务只加载当前项目相关信息。Worktree 可用于 Git 修改隔离，但不是安全隔离。

```text
workspace/
  platform/ai-dev-os/
  business/<project>/
  support/<project>/
  experiments/
  isolated-execution/
  runtime/
```

目录为长期示意，不必预先创建。当前只有协议、模板、试点证据、设计及审查历史。未来按实测摩擦考虑初始化、上下文、任务、恢复、协议版本工具和共享 Skills。

## Project execution and dependencies

选择项目 → 恢复上下文 → 讨论批准任务 → 隔离实现 → 验证 → 审查发布 → 持久化 → 继续或切换。新项目从真实需求和 Project Brief 开始；已有项目接入不顺便重构。支持能力由真实重复需求提炼，独立 Issue、PR、测试和版本发布，消费者独立采用并集成验证。跨仓库变更需要协调任务、各仓库授权、发布顺序及回滚安排。业务 Agent 不擅自跨项目修改。

实际依赖以包管理器/Lockfile/部署配置为准，任务阻塞以 Issue 为准。未来 Registry 仅为汇总；如建设，中央 ai-dev-os/registry.yaml 为项目清单权威来源，本地路径另存，实际依赖不重复维护。

## Context and knowledge

优先直接 GitHub 访问；不足则手工精简导出，反复出现有成本的缺口才考虑 Context Compiler。全局管理只需项目摘要；规划加载项目目标、架构、任务；执行加载规则、代码及范围；审查加载 Diff、证据。项目知识与 ADR 保留在项目内，通用方法沉淀至 AI Dev OS，敏感信息不自动传播。

## Independent evolution

新模型先评估代表性任务、质量、成本、协议和权限兼容性，再有限采用；记录可获取版本和日期，不能保证托管模型完全可复现。当前由 Human 选择，不建自动路由或能力注册表。

AI Dev OS 自身也是普通项目：观察 → 提案 → 授权 → 候选实现 → 评估 → 发布 → 试点采用 → 复测。用当前稳定协议开发下一版；候选不能自行修改有效规则。项目、支持组件、协议、工具、Skill、适配器可以独立版本化，不强制同步升级。生态兼容基线与自动升级均暂缓。正在运行任务保持已批准规则，紧急安全问题除外。

| Loop | Trigger | Outcome |
|---|---|---|
| Business | 真实需求 | 产品改进 |
| Support | 重复需求 | 可复用能力 |
| Workflow | 运行摩擦 | 协议工具改进 |
| Intelligence | 模型变化 | 能力采用决策 |
| Governance | 风险资源变化 | 治理调整 |

## Future Mode B

只有人工发布实测成为瓶颈才独立设计。独立身份、无 Human 凭据、可信批准、默认分支更新限制、禁止 Agent 在 Human 批准后自行 Merge、可信状态检查来源及验证完整性均须负向测试。不等于发一个 Token。

## Growth gates

Workflow Validation → Minimum Runtime（真实净收益）→ Multi-Project Operations（管理摩擦）→ Shared Support Governance（真实共享依赖）→ Capability Evolution（真实模型选择成本）→ Mature Ecosystem（实际反馈闭环）。可停在任意阶段，不承诺依次实现。只有实际证据与核心假设冲突、关键安全问题无法局部解决、平台变化使方式失效或真实业务需要新设施时重开架构。
