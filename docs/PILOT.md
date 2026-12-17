# V0.0 Workflow Validation — consolidated V1.4

Mode A only | Status: pending Human approval and environment verification

## 1. Objective and scope

验证 GitHub 上下文及 Issue/PR 交接相对于文件上传的增量收益，不验证完整生态。一个低风险真实项目、一个主要 Chat/Agent、五个基线和五个试点任务、一次恢复演练。现有 Windows/macOS、GitHub Free、ChatGPT Plus、Claude Pro 可用于准备；主机、工具、认证、技术栈未选。macOS 主环境与 Windows 恢复环境仅为建议。

不开发自定义 CLI、Registry、Context Compiler（除非后续实测缺口）、Mode B、哈希授权、调度器、并行执行、能力路由、Eval 平台、自动升级或中央 Runtime。

## 2. Shared safety baseline and comparison

先建立并验收共同安全环境，再开始任何真实测量。两组使用同样的隔离、凭据、网络、DEV-TEST、依赖、独立验证、Patch、人工发布、验收质量与尽量相同模型工具。共同安全改造后的基线不是历史未隔离工作流；历史数据可另报。

| Baseline B | Pilot P |
|---|---|
| Human 上传获准文件给 Chat | Chat 直接读取获准 GitHub 上下文，缺失则精简人工补充 |
| 讨论并人工传递批准指令 | 讨论并创建 Issue，将批准文本传给 Agent |
| 独立 Clone 实现、开发检查、Patch、独立验证、人工发布 | 同左 |
| 原有人工审查上下文交接 | 使用 PR/Diff/Issue 上下文审查 |
| Human 最终验收 | Human 最终验收 |

优先选择五组复杂度、风险、验收要求相近的真实任务，不重复实现同一功能。预先选择并记录顺序，尽可能 B01,P01,B02,P02…B05,P05；业务依赖优先，偏离记录原因。学习效应、模型变化和任务差异仍可能影响结果。不得删掉失败样本；不可比较或未完成数据需明确标记，不能据此自动 Go。

## 3. Mode A authorization and roles

Human 是唯一远端操作者；Chat 只规划/辅助审查；Agent 无任何 GitHub 读写凭据，使用 Human 提供的代码和批准任务文本。独立 Reviewer 检查实际 Diff 与证据，不仅看 Executor 总结。Human 可以是 PR 作者与验收者，不要求自我 Approving Review；验收 Comment 不是服务端强制独立审批。GitHub Free 私有仓库不能假定具有付费 Rulesets/Branch Protection，记录实际设置及限制。

Issue 保存目标、范围、排除项、约束、验收、验证及批准版本；Human 直接传递已批准 Issue 文本及元数据，不重复维护完整任务快照文件。基线使用等价批准指令。保存实际批准文本（Issue Comment 或日志），任务实质变化则停止相关执行、更新 revision、重新批准。标签不是授权。普通任务不得扩大范围、跨项目修改、改变公共接口、依赖或验收标准。

## 4. Three trust boundaries

| Capability | Agent | Validation | Publishing |
|---|---|---|---|
| Code | 独立 Clone，可写 | 干净可丢弃副本 | Human 控制的副本 |
| Human GitHub/SSH/系统凭据 | No | No | Human only |
| Production credentials | No | No | 不需要 |
| Model credential | 必要最小 | No | 不需要 |
| Network | 仅获准模型服务 | No | Human 控制 |
| Project execution | 按 DEV-TEST | Yes | No |
| GitHub remote operations | No | No | Human only |

三个逻辑边界不必同时运行或占用三台机器。Agent 不与 Human 共享可写 Git 元数据、Hooks、配置、对象存储/alternates、凭据目录、主目录、SSH Agent、宿主机管理接口、Docker socket、其他项目或未批准工具服务器。Worktree 和默认 WSL/容器/VM 网络均不自动构成安全边界。Human 选实际隔离方案并测试，不能仅依靠 AGENTS 或 Agent 自述。

### 4.1 Code preparation

由 Human 从批准基础版本准备独立 Clone，可使用经检查的 Git Bundle（仅在可达历史也获准提供时），禁止复制 Human 的 .git/config、Hooks 或凭据。核对实际 HEAD、干净状态、独立对象存储、无认证远端 URL。传输目录不作为双方可任意写入的可信发布目录；每次受控交接，禁止自动执行。对历史、隐藏文件、测试数据和日志做敏感信息检查。仅向所选模型服务和 GitHub 提供已获准数据；检查个人账号数据设置。

### 4.2 Development policy — Human selects before real tasks

**DEV-TEST-A (bounded residual risk):** 允许自主测试、lint、静态分析、局部构建及调试，仅限批准清单。必须同时满足：无 Human/生产凭据；无秘密或敏感数据；项目数据获准模型处理；网络仅批准必要模型服务；凭据可撤销/失效；产品允许时设消费限制；不能接触宿主机和其他项目；Human 书面接受剩余风险；独立正式验证无凭据无网络。子进程可能接触模型认证、产生未经授权的消费或借模型服务传输数据，允许列表不能消除风险。风险接受不是泄漏授权或隔离通过；实际未经授权读取/使用/传输立即停止。无法满足条件不得选 A。

**DEV-TEST-B (credential isolation):** 优先在实际工具支持且验证通过时采用。项目执行子进程必须无法访问模型认证；可使用已有隔离执行机制。若不能证明，则禁止在含可访问凭据环境执行不可信项目代码，Agent 仅编辑并由 Human 在独立环境测试，相关人工成本照计。不能声称仍有完整自主编辑测试循环。

两组使用同一策略；改变策略须记录并重新评估可比性。优先独立、可撤销、受限 API Key（实际工具支持时），而非个人订阅登录；API 可能单独计费，预算提醒不等于硬性上限。若采用订阅认证须评估额外权限与撤销方式。凭据不得写入日志、Patch 或仓库。一般网络、生产网络、未授权 MCP/工具服务禁止；Agent 子进程也须负向测试。不能限制网络则更换环境或暂停。

### 4.3 Dependency preparation and validation

优先已有可信运行环境、经审查 Lockfile/版本清单、离线缓存或基础镜像。Agent 与 Validation 在候选代码执行前准备运行时、依赖、测试工具和 fixtures；需要联网下载/安装时用受控准备环境，无 Human 仓库或生产凭据，安装代码仍不可信。新依赖由 Agent 提出名称、版本、理由、影响，Human 审查批准后准备，计入实际经常性成本。不得让 Agent 自行开放网络或安装未批准依赖。

Validation 独立干净副本，无模型/Human/生产凭据且无网络；不复制 Agent 任意修改的整个运行环境作为唯一证据。执行正式测试、构建、应用验收。需在线验证的项目不符合默认试点，应另选项目或单独审查方案。Agent 的开发检查仅为开发证据；Human 在独立环境执行检查是独立验证证据。验证对象须与拟发布内容一致，变化后重验受影响部分。

Publishing 仅查看、导入、Commit、Push、PR；不得执行项目代码、包安装、构建、测试或 IDE 自动任务。使用 Human 控制的 Git 配置、Hooks、Filters，禁止导入 Agent Git 元数据。

## 5. Repository and pre-push controls

默认关闭 GitHub Actions；无可访问的 repository/organization/environment Actions Secrets、生产部署、self-hosted runner；默认 Workflow Token 只读（可配置时），禁止 Actions 创建/批准 PR，关闭 auto-merge。默认只读设置并非不可被 Workflow 改变的权限上限。检查其他 CI、Apps、Webhook、包发布、部署、OIDC 与任何 Push/PR/标签触发机制。需要保留 CI 的项目不符合默认试点，另选项目或专项审查后再启用。首次及每次 Checkpoint Push 前检查实际待发布内容。

敏感路径包括 `.github/**`, `AGENTS.md`, `CLAUDE.md`, `.claude/**`, `.codex/**`, `.aidev/**`, `.gitattributes`, `.gitmodules`、Hooks、MCP、Agent/IDE 配置、自动任务、构建、安装、依赖、测试、验证、部署和发布配置。清单非穷尽。测试正常增加允许，削弱/删除/跳过须显式审查；核心治理变更单独授权。独立验证还应核对验证标准完整性，必要时使用受保护/可信基线的检查。不得仅靠候选 PR 自己的报告。

## 6. Standard Patch transfer (rehearse first)

Original Base = 最初批准起点，不变；Resume = 当前会话起点；Transfer Base = 本次 Patch 基准（首次等于 Original，恢复等于已发布 Checkpoint）；Agent Checkpoint = 本地交付 Commit；Published Checkpoint = Human 发布 Commit，SHA 可不同。命令为 POSIX 示例，未在用户机器演练；Windows 需验证等价 Hooks 禁用。所有 SHA、分支和路径替换为实际值。

Agent 确认应交付变更已经提交，核对未提交/未跟踪文件，不盲删、不提交密钥。设置 TRANSFER_BASE_SHA 为 Human 指定完整 SHA 后：

```bash
git status --short
git rev-parse HEAD
git diff --binary --no-ext-diff --no-textconv "$TRANSFER_BASE_SHA" HEAD -- > task.patch
```

交付 Patch、各 SHA、变更及测试报告。Human 将 Patch 作为不可信数据，用纯文本查看器审查实际内容及路径、文件 Mode、符号链接、二进制、submodule、秘密、依赖及自动执行入口。默认仅接受可审查普通源码/文档；特殊资产须专项批准。不要复制整个仓库或未审查制品。

在无凭据无网络的验证副本核对 HEAD 为 Transfer Base，工作区及 Index 干净（Patch 放在工作区之外）。使用可信 Git 配置：

```bash
git rev-parse HEAD
git status --short
git apply --stat --summary /path/to/task.patch
git apply --check --index /path/to/task.patch
git apply --index /path/to/task.patch
git diff --cached --stat
git diff --cached --no-ext-diff --no-textconv
```

记录待验证内容，运行批准测试；检查测试没有改变拟发布内容。在独立 Human 发布副本从同一 Transfer Base 准备任务分支、干净 Index，检查并应用同一份已验证 Patch，核对实际 staged Diff（可额外对照两个副本 `git write-tree` 的树 ID，确保同样的 Git 内容）。不得执行候选代码。由 Human Commit/Push（以下仅在可信配置、允许禁用 Hooks 的 POSIX 试点）：

```bash
git -c core.hooksPath=/dev/null commit -m "Implement approved task"
git -c core.hooksPath=/dev/null push origin HEAD:refs/heads/issue-42
```

issue-42 仅示例；检查实际目标，禁止默认直接 Push main、盲目强推或绕过组织强制 Hooks。已有任务分支应核对远端 Checkpoint 后正常更新。禁用 Hooks 并非完整沙箱；Git Filters、配置、自动执行仍需审查。Patch 应用失败、基准不符、未授权敏感变化、验证失败（正式交付）、无法解释的特殊资产或环境不符时停止，不用 --unsafe-paths 或强制覆盖。暂停的未完成 Checkpoint 可记录未通过/未执行测试，但必须经过安全检查、明确不作验收，仅在受控任务分支保存；若无法安全发布则 Local-only。

演练使用临时仓库：修改、新增、删除普通文件 → Commit → Export → Inspect → 验证副本应用 → 发布副本应用 → 内容一致 → 测试 Hooks 不执行 → 受控远端发布。记录实际结果。参考 https://git-scm.com/docs/git-apply 和 https://git-scm.com/docs/githooks；命令语义不等于实际安全通过。

## 7. Daily task procedure

1. Human + Chat 获取上下文，确认可读版本，讨论目标和验收。不能访问的内容显式标明，手工补充，不虚构。基线采用获准文件上传；试点采用 GitHub。
2. Human 批准任务内容、版本和各 Commit，提供独立 Clone、任务文本、AGENTS 和批准 DEV-TEST 清单。
3. Agent 实现并按策略自主检查；遇阻塞报告。交付 Patch 和开发证据。
4. Human 检查 Patch 与敏感路径，独立验证。失败反馈 Agent 修复，新 Patch 重新验证，计入返工。
5. Human 导入发布副本，核对代码一致，Commit、Push、Draft PR（基线保持原有交接方式）。
6. Reviewer 对照批准任务、实际 Diff、验收及独立测试，检查回归和验证削弱；Human 作最终决定。
7. Human 在 PR Comment 记录 Reviewed Head、Reviewed Base、Task revision、范围/验收/验证/敏感变更、决定和日期。Head 变化须重新审查；目标分支变化影响验证则重验。确认实际将合并内容符合验收后由 Human Merge，关闭 Issue，记录完成/取消原因。
8. 更新 PILOT_LOG，仅记录实际成本与证据，不要求大篇报告。

可选标签 ready、blocked、review，非授权来源，最多一个；Open/Closed 表示任务是否结束，关闭原因区分 completed/not planned。取消时先停止执行、处理未发布工作。若标签无益可删除并记录流程变化。

## 8. Recovery

自然暂停、跨机器/Agent/会话或阻塞时，Agent 提供 Handoff 与 Patch；Human 安全检查、发布 Checkpoint 到任务分支、在 Issue/PR 留 Handoff，确认远端 Commit 可获取后标 Remote-ready。未发布修改标 Local-only；崩溃时只能保证最后已持久化的实际状态，不保证零损失。同一会话完成任务无需暂停记录。

恢复：Human 读取批准 revision、Handoff 和已发布 SHA，准备新独立 Clone，Resume/Transfer Base 指向 Published Checkpoint，Original 不变，Agent 核对剩余工作。至少一次关闭原会话、全新环境恢复并继续执行；可在 Windows 验证但不是必须。计划演练单独计时，除非两组等价执行；自然恢复计入任务成本。

## 9. Measurement and decision

记录每个任务全部经常性 Human 分钟：规划、上下文、契约、常规环境准备、监督、独立验证、Patch 检查导入、发布、审查、返工、自然恢复、维护。类别互斥；每任务重复依赖及安全检查照计。AI 无需人工参与的时间另记总历时；记录 AI 费用、上传次数、缺失访问、人工干预、质量。上传次数不是 Go 指标。

一次性成本分开：共同安全 setup、基线专属 setup、试点专属 setup；S_incremental 为实际从安全基线采用试点需新增的一次性成本，不重复计算共同成本。计划恢复研究成本另报。预先批准实际未来任务数与最大可接受回本任务数（无默认 20）。

B = 五个基线经常性人工时间中位数；P = 五个试点中位数。B > 0 且数据完整时，改善率 = (B-P)/B。B > P 时，预计回本任务数 = ceil(S_incremental/(B-P))；否则无基于时间节省的回本路径。中位数估算非保证；同时报告两组累计时间。首次验收通过：首次正式交付审查后无需 Agent 再修改即可满足预定标准；失败、取消、未完成均记录，不事后排除。五个样本仅供实践决策，非统计证明。

Go 必须同时满足：强制安全控制实际通过、DEV-TEST 已批准、五加五数据完整可比较、经常性中位数改善 ≥20%、累计人工时间下降、首次验收通过率不下降、回本不超过预先批准上限、恢复演练通过、无未解决关键安全问题。核对最终交付率、回归、未验证结果及实际费用。Go 不自动要求开发平台。

Revise：收益不足、回本过长、质量下降或样本不可比时简化。优先删可选标签、重复快照、同会话 Handoff、重复摘要、无用模板字段，不取消必要安全控制。记录变化及测量影响。五任务后无明确收益则暂停平台建设，可保留有效部分。

Immediate Stop：Human/模型凭据被未经授权访问/使用、隔离突破、未授权网络传输、远端操作/部署/合并、未审查代码在高权限环境执行、治理/验证被绕过、恢复造成工作丢失。停止受影响操作，评估暴露、撤销凭据、清理环境、修复、重测及 Human 重新授权。

## 10. Execution gates

| Step | Action / evidence |
|---|---|
| 01 | 确认整合文档及冻结 ADR |
| 02 | 选择真实项目、工具、DEV-TEST，预先签署测量与回本阈值 |
| 03 | 准备独立环境与依赖 |
| 04 | 检查仓库及外部集成 |
| 05 | 负向权限、子进程网络、凭据撤销及离线测试 |
| 06 | 实际 AGENTS 加载测试（Claude 兼容入口） |
| 07 | Patch 与 Human 发布演练 |
| 08 | 实际 Chat 访问测试及人工后备方式 |
| 09 | Human 检查 SETUP 证据，签署 READY |
| 10 | 交替五组任务及恢复演练 |
| 11 | Go / Revise / Stop；仅按实测摩擦选择后续工作 |

真实基线和试点都必须等待 READY。准备和无敏感数据临时演练可以先开始。所有结果目前 Pending。
