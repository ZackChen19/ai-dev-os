# Pilot Log — V1.4 consolidated

Status: no measurements collected. 不存放秘密。所有示例 ID 是计划，不代表任务已经创建或执行。

## Setup costs

| Date | Activity | Shared / Baseline / Pilot | Human minutes | Evidence |
|---|---|---|---:|---|
| | | | | |

```yaml
shared_safety_setup_minutes: null
baseline_specific_setup_minutes: null
pilot_specific_setup_minutes: null
incremental_adoption_setup_minutes: null
planned_recovery_drill_minutes: null
```

## Task order and outcomes

| Planned order | Task | Actual order | Pair | Complexity | Human min | First pass | Final outcome |
|---:|---|---|---|---|---:|---|---|
| 1 | B01 | | 1 | | | | |
| 2 | P01 | | 1 | | | | |
| 3 | B02 | | 2 | | | | |
| 4 | P02 | | 2 | | | | |
| 5 | B03 | | 3 | | | | |
| 6 | P03 | | 3 | | | | |
| 7 | B04 | | 4 | | | | |
| 8 | P04 | | 4 | | | | |
| 9 | B05 | | 5 | | | | |
| 10 | P05 | | 5 | | | | |

## Per-task record (copy as needed)

```yaml
task:
  id:
  repository:
  workflow: # baseline / pilot
  issue_or_task_reference:
  approved_revision:
  original_base:
  resume_commit:
  published_commit:
  date:
  type:
  complexity:
  actual_order:
models:
  planner:
  executor_version_and_model:
  reviewer:
development_checks:
  policy:
  autonomous_checks_enabled:
  executed:
  passed:
  failed:
  not_executed:
  human_interventions:
  dependency_preparation:
independent_validation:
  evidence:
  result:
human_minutes:
  planning:
  context_preparation:
  task_contract:
  environment_preparation:
  execution_supervision:
  validation:
  patch_inspection_and_import:
  publishing:
  review:
  rework:
  natural_recovery:
  recurring_maintenance:
  total:
outcomes:
  first_pass_acceptance:
  final_acceptance:
  regressions:
  security_incidents:
secondary:
  elapsed_task_minutes:
  ai_cost:
  full_project_uploads:
  context_access_failures:
  human_interventions:
  dependency_related_minutes_already_in_total:
notes:
```

类别互斥，重复成本不能作为 setup 或重复计时。未完成/取消也保留记录。

## Friction and changes

| ID | Task | Observation | Category | Human min | Candidate simplification |
|---|---|---|---|---:|---|
| | | | | | |

| Date | Prior → revised procedure | Reason | Affected tasks | Safety / comparability impact | Human decision |
|---|---|---|---|---|---|
| | | | | | |

## Recovery drill

```yaml
recovery:
  task:
  original_base:
  published_checkpoint:
  resumed_commit:
  original_session_closed:
  new_environment_used:
  task_context_restored:
  completed_work_preserved:
  remaining_work_understood:
  execution_resumed:
  human_minutes:
  included_in_primary_metric: false
  result:
  evidence:
```

## Security incidents

| ID/date | Environment | Event | Stop action | Potential exposure | Remediation | Retest | Human restart authorization |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

没有记录不代表已证明安全。

## Final evaluation

```yaml
baseline:
  median_recurring_minutes:
  total_recurring_minutes:
  first_pass_rate:
  final_acceptance_rate:
pilot:
  median_recurring_minutes:
  total_recurring_minutes:
  first_pass_rate:
  final_acceptance_rate:
comparison:
  improvement_percentage:
  savings_per_task:
  incremental_setup_minutes:
  estimated_break_even_tasks:
  approved_maximum_break_even_tasks:
  expected_future_tasks:
  same_safety_and_dev_test_policy:
  order_deviations:
  model_or_environment_changes:
  learning_effect_and_sample_limitations:
verification:
  recovery_passed:
  unresolved_security_issues:
  quality_and_regressions:
  actual_costs:
decision:
  result: # Go / Revise / Stop
  rationale:
  approved_by:
  date:
  next_action:
```

使用 PILOT.md 的全部 Go 条件。仅在真实重复摩擦证明值得时开发工具；可长期保留人工流程。安全失败立即停止受影响操作。
