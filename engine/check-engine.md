# check-engine — 通用检查引擎（任务无关）

**定位**: 读取 task spec → 执行检查规则 → 输出结果。不关心检查"什么"，只关心"怎么检查"。

---

## 输入

```json
{
  "task_type": "morning-brief",
  "outputs": {
    "files_created": ["path/to/file.md"],
    "word_count": 3240,
    "external_actions": ["飞书推送: 2/2 chunks"]
  },
  "trace": { /* 完整的 trace JSON */ },
  "yesterday_outputs": { /* 昨日同任务的 outputs，用于去重比较 */ }
}
```

## 输出

```json
{
  "L1_format": {
    "total": 5,
    "passed": 4,
    "failed": 1,
    "rules": [
      {"rule_id": "file_exists", "passed": true, "detail": "brief.md 存在", "evidence": {"path": "morning-briefs/2026-05-27/brief.md"}},
      {"rule_id": "sections_present", "passed": false, "detail": "缺少章节: AI论文", "evidence": {"missing": ["AI论文"]}}
    ]
  },
  "L2_logic": { /* 同上结构 */ },
  "L3_semantic": null
}
```

## 规则类型定义

### L1 格式规则（100% 自动化，无外部依赖）

| 规则类型 | 参数 | 执行方式 |
|---------|------|---------|
| `file_exists` | `path` 相对路径 | 检查文件是否存在 |
| `files_exist` | `paths[]` 路径列表 | 逐一检查每个文件是否存在 |
| `sections_present` | `required[]` 章节标题列表 | 读文件内容，检查每个标题是否出现 |
| `json_valid` | `path` | 检查文件是否为合法 JSON |
| `file_not_empty` | `path` | 检查文件大小 > 0 |

### L2 逻辑规则（100% 自动化，可能有外部依赖）

| 规则类型 | 参数 | 执行方式 |
|---------|------|---------|
| `word_count_range` | `min`, `max` | 统计文件字数，检查范围 |
| `overlap_with_yesterday` | `max` 0-1 | 对比昨日同一文件，计算文本相似度 |
| `section_min_words` | `section` 章节名, `min` 最小字数 | 提取指定章节，统计字数 |
| `contains_pattern` | `file`, `pattern` 正则 | 检查文件是否包含特定模式 |
| `index_updated` | `index_file` | 检查索引文件 mtime > 任务开始时间 |
| `no_duplicate_source` | `source_field` | 检查信息来源是否有重复 |

### L3 语义规则（需 LLM-as-Judge）

| 规则类型 | 参数 | 执行方式 |
|---------|------|---------|
| `semantic_score` | `rubric`, `threshold` | 调用 LLM-as-Judge 评分 |

## 执行流程

```
1. 读取 task spec (specs/{task_type}.spec.json)
2. 检查 spec.checks.L1_format.rules
   ├── 无 L1 规则 → 跳过
   └── 有规则 → 逐条执行 → 记录结果
3. 检查 spec.checks.L2_logic.rules
   ├── 无 L2 规则 → 跳过
   └── 有规则 → 逐条执行 → 记录结果
4. 检查 spec.checks.L3_semantic.rules
   ├── 无 L3 规则 → 跳过
   └── 有规则 → 调用 LLM-as-Judge → 记录结果
5. 汇总所有结果 → 返回 checks 对象
```

## 特殊处理

### overlap_with_yesterday 的实现

```
1. 读取昨日文件（需传入 yesterday_outputs 或从路径推断）
2. 分词（按句切分）
3. 计算 Jaccard 相似度: |交集| / |并集|
4. 返回: { passed: similarity <= max, detail: "重叠度 42% > 30%" }
```

### sections_present 的实现

```
1. 读取文件全文
2. 对每个 required 章节标题：
   - 搜索 "## {section}" 或 "# {section}" 或 "{section}" 在行首
   - 找到 → passed
   - 未找到 → failed
3. 返回缺失列表
```
