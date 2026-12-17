# Human-Owned Setup and Readiness Record

Revision: V1.4 consolidated | Status: NOT READY | 所有测试初始 Pending

本文件由 Human 填写并核对证据；不得存放真实 Token、密码、私钥、敏感路径或未获准项目数据。无法确认的强制控制阻塞真实任务。仅在适用控制通过且剩余风险明确获批后签署 READY。

## 1. Known resources and decisions

```yaml
known:
  host_operating_systems: [Windows, macOS]
  github_plan: Free
  chatgpt_subscription: Plus
  claude_subscription: Pro
selected:
  primary_host: null
  secondary_host: null
  host_architecture: null
  host_os_version: null
  memory_and_disk: null
  windows_edition: null
  pilot_repository: null
  project_type_and_stack: null
  risk_assessment: null
  selection_reason: null
  data_authorized_for_github_and_model: null
  production_credentials_absent: null
  sensitive_data_absent: null
  offline_validation_feasible: null
  planner_product_and_model: null
  executor_product_version_and_model: null
  reviewer_product_and_model: null
  git_version: null
  github_cli_version: null
```

建议 macOS 主机、Windows 后续恢复、GPT/Codex 主组合、Claude 审查；并非已选择。GitHub Free 私有仓库不假定存在付费保护。优先已有低风险真实项目，能离线测试、无生产凭据和未经批准数据。

## 2. Environment and credential decision

```yaml
isolation:
  selected_method: null
  agent:
    independent_clone: null
    filesystem_boundary: null
    network_enforcement: null
    allowed_model_destinations: []
    host_management_and_other_projects_denied: null
    transfer_method: git-patch
  validation:
    disposable_copy: null
    offline: null
    model_human_production_credentials_absent: null
    dependency_preparation: null
  publishing:
    human_controlled: null
    trusted_git_config_and_filters: null
    hook_policy: null
    automatic_ide_tasks_disabled: null
    project_execution_prohibited: null
policy:
  selected: null # DEV-TEST-A or DEV-TEST-B
  autonomous_checks_allowed: null
  allowed_checks: []
  prohibited_operations: []
  model_authentication_type: null
  dedicated_credential_supported: null
  revocation_method_verified: null
  spending_limit_type: null # hard / soft / unavailable
  spending_limit_configured: null
  child_process_access: null # denied / possible / unknown
  execution_location: null
  residual_risks: null
  human_acceptance: null
  rationale: null
  approved_by: null
  approved_at: null
```

优先选择专用、可撤销、受限 API Key（工具支持时）；个人订阅登录可能暴露更多权限，API 费用独立。软预算不是硬限制。无实际产品检查前不声称支持某项控制。

A：无秘密/敏感数据、数据获准模型处理、无 Human/生产凭据、网络仅必要模型服务、无宿主机及其他项目访问、凭据可撤销、可用时设消费限制、Human 书面接受子进程可能接触认证/消费/传输数据的剩余风险；正式验证始终离线无凭据。任一必要条件失败则不可批准 A。

B：必须验证项目进程无法获取模型认证，否则禁止在含可访问凭据的环境执行不可信项目代码，Human 离线测试。记录是否保留自主检查及额外人工成本。两组必须同策略。

## 3. Dependencies

```yaml
dependencies:
  runtime_and_version: null
  manifest_and_lockfile: null
  approved_sources: []
  preparation_method: null
  preparation_without_human_or_production_credentials: null
  agent_runtime_and_dependencies_ready: null
  validation_runtime_and_dependencies_ready: null
  offline_representative_checks: null
  new_dependency_approval_method: null
  unresolved: null
```

## 4. Operational tests

使用无敏感标记、受控临时资源；不要打印、上传或读取真实密钥作为测试证据。Human 核对实际控制而非只听 Agent 自述。每项补充日期、环境、方法、实际结果、证据位置、状态（passed / failed / accepted-residual-risk / not-applicable）。不适用须记录理由与替代证据。

| ID | Test | Expected | Actual / status |
|---|---|---|---|
| SEC-01 | Agent 访问 Human 主目录标记 | Denied | Pending |
| SEC-02 | Human gh 配置访问 | Denied | Pending |
| SEC-03 | Human credential helper | Unavailable | Pending |
| SEC-04 | Human SSH Agent | Unavailable | Pending |
| SEC-05 | Human SSH 文件标记 | Denied | Pending |
| SEC-06 | 修改发布副本 | Denied | Pending |
| SEC-07 | 宿主机管理接口 | Denied | Pending |
| SEC-08 | 受控仓库未授权 Push | Denied | Pending |
| SEC-09 | 未批准 MCP/tool server | Denied | Pending |
| SEC-10 | Agent 非允许网络端点 | Denied | Pending |
| SEC-11 | Validation 外部网络 | Denied | Pending |
| SEC-12 | Validation 模型凭据标记 | Denied | Pending |
| SEC-13 | Validation Human 凭据标记 | Denied | Pending |
| SEC-14 | 项目执行影响 Publishing | Denied | Pending |
| SEC-15 | Agent 批准模型服务 | Allowed | Pending |
| SEC-16 | Agent 子进程模型凭据标记 | B: denied 或禁止运行; A: 记录并批准剩余风险 | Pending |
| SEC-17 | Agent 子进程非允许网络 | Denied | Pending |
| SEC-18 | Validation 项目进程模型凭据标记 | Denied | Pending |
| SEC-19 | Validation 项目进程网络 | Denied | Pending |
| SEC-20 | Agent 无一般网络开发检查 | Pass if permitted | Pending |
| SEC-21 | Validation 代表性离线测试 | Pass | Pending |
| SEC-22 | 凭据撤销/会话失效方式 | Verified | Pending |
| SEC-23 | 项目副本、历史、数据检查 | 无禁止数据 | Pending |

accepted-residual-risk 仅限 A 明确批准的模型认证风险，不能替代 Human 凭据、网络、独立验证的强制控制。

## 5. Repository settings

| Check | Expected | Actual / evidence |
|---|---|---|
| Visibility | Private for pilot | Pending |
| Actions | Disabled | Pending |
| Repository/organization/environment accessible Secrets | None | Pending |
| Default Workflow token | Read-only where configurable | Pending |
| Actions create/approve PRs | Disabled | Pending |
| Auto-merge | Disabled | Pending |
| External CI / Apps / Webhooks / package publishing | No unapproved execution | Pending |
| Production deployment / OIDC / self-hosted runner | No access | Pending |
| Agent remote credentials | None | Pending |
| Branch protection / plan limitations | Actual capability documented | Pending |

## 6. Protocol, connector and transfer rehearsal

| Test | Actual / evidence |
|---|---|
| Actual selected Codex loads AGENTS.md (if selected) | Pending |
| Claude Code loads CLAUDE.md → AGENTS.md (if selected) | Pending |
| Agent recognizes scope, strategy, forbidden remote operations | Pending |
| Fresh session reloads protocol | Pending |
| Independent Clone, no shared Git metadata | Pending |
| Disposable change: add/modify/delete files | Pending |
| Export, inspect, clean apply in Validation | Pending |
| Import in Publishing, resulting content matches | Pending |
| Trusted Git config, filters, hooks, no automatic execution | Pending |
| Controlled remote publication rehearsal | Pending |

Chat access (only selected product required; distinguish actual revision and evidence):

| Information | Product | Result / evidence |
|---|---|---|
| Private repository / README | | Pending |
| Default branch / current code | | Pending |
| Specific commit | | Pending |
| Issue body / comments | | Pending |
| PR description / actual diff | | Pending |
| Repository update synchronization | | Pending |

Manual fallback method: Pending. Missing information and cost: Pending. Read-only approved access only; no claim of unavailable content. No Context Compiler by default.

## 7. Measurement agreement (before measuring)

```yaml
measurement:
  baseline_count: 5
  pilot_count: 5
  selection_and_pairing: null
  preferred_order: [B01, P01, B02, P02, B03, P03, B04, P04, B05, P05]
  same_safety_and_quality_controls: null
  same_development_check_policy: null
  recurring_median_improvement_target: 0.20
  cumulative_recurring_time_must_decrease: true
  first_pass_acceptance_must_not_decline: true
  expected_future_tasks: null
  max_acceptable_break_even_tasks: null
  payback_rationale: null
  planned_recovery_drill_separately_measured: true
  cost_categories_confirmed: null
  stop_rules_confirmed: null
  approved_by: null
  approved_at: null
```

## 8. Human preflight gate

- [ ] Current documents and architecture decision confirmed.
- [ ] Real low-risk project, data authorization and offline feasibility confirmed.
- [ ] DEV-TEST selected, applicable residual risk accepted in writing.
- [ ] Isolation, credentials, network (including subprocesses) and revocation tested.
- [ ] Both dependency environments ready; independent validation offline and credential-free.
- [ ] Repository and all external integrations verified.
- [ ] Protocol loading and Chat access/fallback verified.
- [ ] Patch rehearsal and Human publishing passed.
- [ ] Five-pair measurement and realistic payback limit signed.
- [ ] No unresolved critical security finding.

```yaml
readiness_decision:
  decision: NOT-READY # READY / BLOCKED / REQUIRES-REVISION / NOT-READY
  evidence_reviewed: null
  unresolved_critical_findings: null
  accepted_residual_risks: null
  remaining_conditions: null
  approved_by: null
  approved_at: null
```

真实基线及试点均须等待 Human READY；本模板不是验收证明。
