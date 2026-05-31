# Quan Skill — Agent 间通信协议

## 概述

主 Agent 与子 Agent 之间通过结构化文本消息通信。子 Agent 在返回消息的**开头**使用标准状态码标识自身和结果，主 Agent 使用**正则模糊匹配**提取关键信息。

---

## 正常返回格式

### 计划 Agent → 主 Agent

```
[Plan-P01] PLAN_READY
使用技能: planning-with-files:plan-zh
计划文档: .quan/plans/20260530-1430-plan.md
任务数: 3
任务列表:
  - task-001(.quan/plans/task-001-数据加载模块.md): 无依赖 | 涉及: ~src/env_utils.py, ~src/load_data.py
  - task-002(.quan/plans/task-002-图谱构建.md): 依赖: task-001 | 涉及: +src/graph_module.py
  - task-003(.quan/plans/task-003-查询接口.md): 依赖: task-001, task-002 | 涉及: ~src/search.py
```

格式说明：
- 状态码：`PLAN_READY`
- 计划文档路径在 `计划文档:` 后
- 任务列表每项格式：`- task-NNN(路径): 依赖: xxx | 涉及: xxx`
- 无依赖写 `无依赖`，单依赖写 `依赖: task-001`，多依赖写 `依赖: task-001, task-002`（逗号分隔）
- 涉及文件前缀 `~`（修改）或 `+`（新建），多个用逗号分隔，路径相对于项目根目录

### 开发 Agent → 主 Agent

```
[Dev-D01] IMPLEMENTED: task-001
使用技能: superpowers:test-driven-development
新建文件:
  - src/graph_module.py
修改文件:
  - src/env_utils.py
  - src/load_data.py
```

格式说明：
- 状态码：`IMPLEMENTED`
- 任务 ID 在冒号后
- 新建和修改文件分开列出，路径相对于项目根目录
- 如无新建文件，`新建文件:` 后留空或省略；修改文件同理

### 测试 Agent → 主 Agent

PASS 情况：
```
[Test-T01] TEST_COMPLETE: task-001
使用技能: 无
判定: PASS
测试报告: .quan/test/task-001-test-report-attempt-1.md
```

FAIL 情况：
```
[Test-T01] TEST_COMPLETE: task-001
使用技能: 无
判定: FAIL
测试报告: .quan/test/task-001-test-report-attempt-1.md
失败项: 3/5
```

格式说明：
- 状态码：`TEST_COMPLETE`
- `判定:` 后必须是 `PASS` 或 `FAIL`
- `失败项:` 仅在 FAIL 时需要，格式为 `N/total`

### 集成测试 Agent → 主 Agent

```
[Test-I01] TEST_COMPLETE: task-integration
使用技能: 无
判定: PASS
测试报告: .quan/test/integration-test-report.md
```

格式说明：
- 与普通测试 Agent 使用相同的 `TEST_COMPLETE` 状态码
- 通过 Agent ID `I01` 区分

---

## 异常返回格式

```
[Dev-D01] ERROR: task-001
错误: 无法读取任务文档 .quan/plans/task-001-xxx.md，文件不存在
```

```
[Test-T01] ERROR: task-002
错误: 变更文件 src/my_llm.py 存在语法错误，无法导入
```

格式说明：
- 状态码：`ERROR`
- `错误:` 后是具体错误描述
- 主 Agent 收到 ERROR 后：标记任务为 `error`，释放文件独占，触发调度扫描，通知用户

---

## 主 Agent 解析规则（容错模糊匹配）

主 Agent 使用以下正则表达式依次提取关键信息。**不严格校验格式**，匹配失败时标记为"需人工解析"。

### 提取 Agent 标识和状态码

```
正则：\[(Plan|Dev|Test)-(\w+)\]\s*(PLAN_READY|IMPLEMENTED|TEST_COMPLETE|ERROR):?\s*(.+)?
捕获组：
  1: Agent 类型 (Plan/Dev/Test)
  2: Agent ID (P01/D01/T01...)
  3: 状态码 (PLAN_READY/IMPLEMENTED/TEST_COMPLETE/ERROR)
  4: 附加信息 (任务ID等)
```

### 提取使用技能

```
正则：使用技能[：:]\s*(.+)
```

提取子 Agent 实际调用的技能名称（如 `planning-with-files:plan-zh`、`superpowers:test-driven-development`、`无`）。

### 提取计划信息

```
计划文档路径：计划文档[：:]\s*([^\s]+)
任务数：任务数[：:]\s*(\d+)
```

### 提取任务列表项

```
正则：-\s*(task-\d+)\(([^)]+)\)[：:]?\s*依赖[：:]?\s*([^\|]+?)\s*\|?\s*涉及[：:]?\s*(.+)
捕获组：
  1: 任务ID
  2: 任务文档路径
  3: 依赖说明（可能是"无依赖"或"task-001, task-002"）
  4: 涉及文件（如 ~src/a.py, +src/b.py）
```

对依赖字符串的处理：
- 如果是 `无依赖` 或空 → 依赖列表为空数组
- 否则按 `,\s*` 分隔得到依赖列表

### 提取测试判定

```
正则：判定[：:]\s*(PASS|FAIL)
```

注意：主 Agent 用 Grep 在测试报告文件中执行此正则匹配，仅提取第一行的判定结果。

### 提取文件路径

```
.quan 文件路径：(\.quan/[^\s,]+\.md)
```

### 提取变更文件列表

```
新建文件区域：新建文件[：:]?\s*\n((?:\s*-\s*.+(?:\n|$))+)
修改文件区域：修改文件[：:]?\s*\n((?:\s*-\s*.+(?:\n|$))+)
```

每个区域内的文件路径按行提取（每行一个 `- path`），路径相对于项目根目录。

### 提取失败项数

```
正则：失败项[：:]\s*(\d+)/(\d+)
捕获组：
  1: 失败项数
  2: 总测试项数
```

### 提取错误描述

```
正则：错误[：:]\s*(.+)
```

---

## 容错策略

| 场景 | 处理方式 |
|------|---------|
| 所有正则均匹配成功 | 正常处理 |
| 部分字段匹配失败 | 成功部分使用，失败部分记录到日志，标记"需人工解析" |
| 文件列表匹配到空 | 视为该类型无文件 |
| Agent 标识匹配失败 | 将原始返回写入日志，标记"需人工解析"，通知用户 |
| 任务列表解析失败 | 标记注册表异常，**暂停流程**，通知用户手动处理 |
| 测试判定匹配失败 | 默认视为 FAIL，记录日志 |

---

## 测试报告格式要求

测试报告由测试 Agent 写入 `.quan/test/` 目录。主 Agent 不读取报告内容，仅通过 Grep 提取第一行判定。

测试报告的**第一行**必须是：

```
### 判定：PASS
```

或

```
### 判定：FAIL
```

报告其余内容由测试 Agent 自行组织，应包含：测试概要、逐项结果、失败详情、建议修复方向等。

集成测试报告若 FAIL，必须列出每个接口不对齐的具体位置：

```
- [task-001] 的输出 X → [task-002] 的输入 Y：具体不匹配说明
```
