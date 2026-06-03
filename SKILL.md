# quality-loop — Agent 任务质量闭环技能

**创建**: 2026-05-26
**定位**: 为重要任务提供 P→D→C→A 完整质量闭环：定义检查标准 → 执行+Trace记录 → 自动审查 → 纠偏或人工决策
**触发词**: "质量闭环"、"带上质评"、"qa-"前缀、"/qa"

---

## 一、适用场景

不是所有任务都需要质量闭环。以下任务建议启用：

- **自动化产出任务**：早报、知识库同步、晚间检查
- **输出物任务**：PPT生成、文档撰写、代码生成
- **需要事后追溯的任务**：任何需要证明"这次和上次哪里不同"的任务

---

## 二、五步工作流

### Step 1: 加载或创建 Task Spec（P）

```
检查 specs/{task_type}.spec.json 是否存在
  ├── 存在 → 读取 spec
  └── 不存在 → 引导创建：
        "这个任务检查什么？(Tab补全: 文件存在/章节齐全/字数范围/去重/时效性/...) 
         失败时如何响应？(Tab补全: retry/degrade/flag_for_review)"
        → 生成 spec JSON → 保存到 specs/
```

### Step 2: 执行任务 + 记录 Trace（D）

按正常流程执行任务，同步记录：
- 采集 environment 快照（Python/Node版本、Git HEAD、API Key可用性）
- 记录 tools（使用的工具、Skill、模型）
- 逐步记录 steps（动作、目标、结果、耗时）
- 汇总 outputs（创建的文件、字数、外部动作）
- 存入 `memory/traces/YYYY-MM-DD_{task_type}.json`

### Step 3: 运行检查引擎（C）

```
加载 task spec → 依次执行 L1→L2→L3 规则
  ↓
每条规则返回: { rule_id, passed, detail, evidence }
  ↓
汇总写入 trace.checks
```

检查引擎逻辑见 `engine/check-engine.md`。

### Step 4: 分析结果 → 决定响应（A）

```
全部通过 → Step 5
仅 L1 失败 → 自动重试（max=spec中声明的次数，默认3次）
  ├── 重试通过 → Step 5
  └── 重试耗尽 → Step 5（展示失败+建议）
含 L2 失败 → Step 5（展示审查结果+方案选择）
```

响应引擎逻辑见 `engine/act-engine.md`。

### Step 5: 交付审查报告

**全部通过时**:
```
✅ 质量闭环通过
   · L1 格式检查: 5/5 通过
   · L2 逻辑检查: 3/3 通过
   · Trace 已存档: memory/traces/YYYY-MM-DD_{type}.json
   产物就绪: {文件列表}
```

**有问题时**:
```
⚠️ 质量闭环发现问题

   L1 格式检查: 4/5 通过 (1项失败)
   ┌─ [FAIL] 缺少章节"AI论文"
   │  原因: step 3 搜索"AI news"返回0结果
   │  建议: ① 换搜索词重试 ② 跳过错失章节 ③ 手动补充
   └─ 请选择: [1] 换搜索词重试  [2] 跳过此章节  [3] 手动介入

   L2 逻辑检查: 2/3 通过 (1项问题)
   ┌─ [FAIL] 与昨日重叠度 42% > 30%
   │  原因: step 2 搜索结果与前一日主题高度重复
   │  建议: ① 追加一轮新关键词搜索 ② 增加行业应用扩展 ③ 接受当前版本
   └─ 请选择: [1] 追加搜索  [2] 跳过  [3] 接受
```

---

## 三、LLM-as-Judge Prompt 模板（L3 阶段预留）

```
你是一个严格的 Agent 输出质量评审员。请按以下 Rubric 对输出评分：

输出内容: {output}
任务要求: {task.prompt}
评判标准: {spec.checks.L3.rubric}

评分标准 (1-5):
1 = 不可用，严重错误或完全偏离
2 = 有框架但内容空洞，缺关键信息
3 = 内容合格，无重大错误
4 = 内容准确，有一定深度
5 = 专业水准，内容精准，有独到见解

请返回 JSON:
{
  "score": 3,
  "reason": "评分理由，引用输出中的具体内容",
  "strengths": ["优点1", "优点2"],
  "weaknesses": ["不足1"],
  "suggestions": ["改进建议1"]
}
```

---

## 四、交互模式

| 失败层级 | 默认行为 | 用户可见 |
|---------|---------|---------|
| L1 硬失败（文件不存在等） | 自动重试3次 | 重试耗尽后: 问题+建议+选项 |
| L2 软退化（字数/质量等） | 展示审查结果 | 问题+方案+选项 |
| L3 语义退化（L3启用后） | 展示评分+建议 | 问题+方案+选项 |

用户可通过 task spec 中 `actions.on_fail` 调整默认行为。

---

## 五、文件结构

```
quality-loop/
├── SKILL.md                     # 本文件
├── schemas/
│   ├── task-spec.schema.json    # Task Spec 声明格式
│   └── trace.schema.json        # Trace 记录格式
├── engine/
│   ├── check-engine.md          # 通用检查引擎
│   └── act-engine.md            # 通用响应引擎
└── specs/
    └── morning-brief.spec.json  # 早报示例
```
