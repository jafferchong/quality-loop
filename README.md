# quality-loop

> 基于 PDCA 循环理论的 AI Agent 质量闭环系统。
> 让 Agent 在每次执行任务后，自动检查产出质量并采取行动。

## 解决什么问题？

AI Agent 执行任务后，谁来检查？谁来兜底？

- 早报缺了关键章节——没人知道
- PPT 生成了空文件——照样交了
- 代码生成少了一个文件——静默失败

**quality-loop** 在每个任务执行的最后一步，自动运行三层质量检查，根据检查结果决定重试、降级、报警还是提示用户。

## 核心概念

基于质量管理领域经典的 **PDCA 循环** (Plan-Do-Check-Act)：

| 阶段 | 含义 | quality-loop 实现 |
|------|------|-------------------|
| **P**lan | 定义检查标准 | JSON Task Spec，声明式定义规则 |
| **D**o | 执行并记录 | 同步记录环境、工具、步骤、输出的 Trace |
| **C**heck | 三层检查引擎 | L1 格式 → L2 逻辑 → L3 语义 |
| **A**ct | 自动响应 | 重试、降级、报警、或弹出选项 |

## 三层检查体系

| 层级 | 类型 | 自动化 | 失败响应 | 示例 |
|------|------|--------|---------|------|
| **L1** | 格式检查 | 100% | 自动重试 | 文件是否存在、章节是否齐全 |
| **L2** | 逻辑检查 | 100% | 提示用户选择 | 字数范围、内容去重、索引更新 |
| **L3** | 语义检查 | 按需 | 始终人工介入 | LLM 评分、Rubric 打分 |

## 快速开始

```bash
git clone https://github.com/jafferchong/quality-loop.git
```

将 `quality-loop/` 放入你的 AI 平台的 skills 目录。零外部依赖。

**使用方式**：对任何任务追加 "带上质评" 或 `/qa`

```
帮我写一份Python脚本做数据分析 /qa
```

## 自定义 Spec

在 `specs/` 目录下创建 JSON 文件，声明你的检查规则：

```json
{
  "task_type": "my-code-review",
  "checks": {
    "L1_format": {
      "rules": [
        {"type": "file_exists", "path": "src/output.py"},
        {"type": "file_not_empty", "path": "src/output.py"}
      ]
    },
    "L2_logic": {
      "rules": [
        {"type": "word_count_range", "min": 50, "max": 2000}
      ]
    }
  },
  "actions": {
    "on_fail": [
      {"level": "L1", "action": "retry", "max": 2}
    ]
  }
}
```

## 文件结构

```
quality-loop/
├── SKILL.md                     # 技能定义
├── schemas/
│   ├── task-spec.schema.json    # Task Spec JSON Schema
│   └── trace.schema.json        # Trace 记录格式
├── engine/
│   ├── check-engine.md          # 通用检查引擎
│   └── act-engine.md            # 通用响应引擎
└── specs/
    └── morning-brief.spec.json  # 早报示例
```

## 适用场景

- ✅ 定时自动化任务（早报、知识库同步、数据汇总）
- ✅ 代码生成质检（lint 检查、测试覆盖率、文件完整性）
- ✅ 长任务分段监督（长文档、大 PPT、批量数据处理）
- ✅ 对话式交付物检查（调研报告、数据整理、脚本生成）

## License

[MIT](LICENSE)
