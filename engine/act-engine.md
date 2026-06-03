# act-engine — 通用响应引擎（任务无关）

**定位**: 读取 task spec + checks 结果 → 执行响应动作 → 反馈用户。不关心响应"什么"，只关心"怎么响应"。

---

## 输入

```json
{
  "task_type": "morning-brief",
  "spec": { /* 完整的 task spec */ },
  "checks": { /* check-engine 的输出 */ },
  "trace": { /* 完整的 trace JSON */ }
}
```

## 动作类型定义

| 动作 | 含义 | 参数 | 默认值 |
|------|------|------|--------|
| `retry` | 重新执行整个任务（P→D→C） | `max`, `interval_ms` | max=3, interval=30000 |
| `retry_step` | 重新执行指定步骤 | `step_ids[]`, `max` | max=1 |
| `degrade` | 执行降级策略 | `degrade_script`（shell命令） | 无 |
| `alert` | 推送到飞书 | `message_template` | 无 |
| `flag_for_review` | 标记需人工复核 | `reason` | 无 |
| `prompt_user` | 在对话中展示选项 | `options[]` | 无 |
| `accept` | 接受当前结果（已知可容忍） | `note` | 无 |
| `suppress` | 抑制此规则（不再检查） | `rule_id`, `until_date` | 无 |

## 执行流程

```
1. 读取 task spec 的 actions.on_fail
2. 从 checks 中提取所有 failed 规则
3. 按优先级排序: L1 failed > L2 failed > L3 failed
4. 对每个 failed 规则:
   ├── 匹配 spec 中声明的 on_fail 动作
   ├── 执行动作
   ├── 如果动作是 retry/degrade → 重新执行 C（检查）
   └── 如果重试后仍失败 → 进入下一动作或 escalate
5. 所有 failed 规则处理完毕 → 返回最终状态
```

## 自动 vs 手动分流

```
L1 失败
  ├── spec 声明了 retry → 自动重试（max 次）
  │   ├── 重试通过 → 不打扰用户
  │   └── 重试耗尽 → 展示检查结果 + prompt_user("重试X次后仍失败，请选择处理方式")
  └── spec 未声明 retry → 展示检查结果 + prompt_user

L2 失败
  ├── spec 声明了 degrade → 自动降级
  │   ├── 降级通过 → 告知用户"已自动降级处理"
  │   └── 降级失败 → prompt_user
  └── spec 未声明 degrade → prompt_user（展示问题+建议+选项）

L3 失败
  └── 始终 prompt_user（语义评判结果不可自动纠偏）
```

## prompt_user 输出格式

当需要用户决策时，输出以下格式：

```
⚠️ 质量闭环: {passed}/{total} 通过

   [FAIL] L{n}: {rule_id} — {detail}
   原因: {trace 定位到的根因}
   建议方案:
     [1] {action_1_description}
     [2] {action_2_description}
     [3] 手动介入
   
   请选择 (1/2/3):
```

## 重试逻辑

```
retry(task, max=3, interval=30000):
  attempt = 0
  while attempt < max:
    sleep(interval)
    re-run D (执行任务)
    re-run C (检查引擎)
    if all passed:
      return success
    attempt += 1
  
  // 重试耗尽
  prompt_user("已自动重试 {max} 次仍未通过")
```

## 降级逻辑

```
degrade(script):
  执行 script
  re-run C (仅检查本条规则)
  if passed:
    告知用户: "已通过降级策略修复"
  else:
    prompt_user("降级策略未能修复")
```
