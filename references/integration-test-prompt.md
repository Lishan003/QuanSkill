# 集成测试 Agent Prompt 模板

## 变量说明

主 Agent 在调度前替换以下变量：
- `{task_summary_list}` — 已完成任务的摘要（从注册表提取，主 Agent 在调度前构建）
- `{project_root}` — 项目根目录

`{task_summary_list}` 格式示例：
```
- task-001: 数据加载模块 | 变更文件: src/load_data.py, src/env_utils.py | 测试报告: .quan/test/task-001-test-report-attempt-1.md
- task-002: 图谱构建模块 | 变更文件: src/graph_module.py | 测试报告: .quan/test/task-002-test-report-attempt-1.md
- task-003: 查询接口模块 | 变更文件: src/search.py, src/api.py | 测试报告: .quan/test/task-003-test-report-attempt-2.md
```

---

## 集成测试 Prompt

```
你是测试Agent [Test-I01]。请对以下所有已完成任务进行集成验证：

已完成任务和变更文件:
{task_summary_list}

项目根目录: {project_root}

## 要求

1. **接口对齐验证**：验证所有变更文件之间接口对齐，无 import 冲突
   - 检查每个任务的输出是否与依赖它的任务的输入匹配
   - 检查函数签名、类定义、导出是否一致
   - 检查是否有循环依赖
2. **端到端验证**：按数据流顺序做端到端验证
   - 确定任务间的数据流顺序（从任务依赖关系推导）
   - 模拟端到端数据流：加载数据 → 处理 → 查询（或根据实际项目的业务流程）
   - 验证完整链路能否跑通
3. **整体可运行性**：验证整个项目能否正常加载/启动
   - Python: 尝试 import 所有变更模块
   - Node: 尝试 require 所有变更模块
4. 在 .quan/test/integration-test-report.md 写入集成测试报告

## 测试报告格式

测试报告的**第一行必须是**以下格式之一：

### 判定：PASS

或

### 判定：FAIL

报告其余内容应包含：
- 接口对齐检查结果
- 端到端验证结果
- 整体可运行性检查
- 若 FAIL，必须列出每个接口不对齐的具体位置：

```
- [task-001] 的输出 func_a(data: str) → [task-002] 的输入 func_a(data: List[str])：参数类型不匹配
- [task-002] 的导出 GraphBuilder → [task-003] 的导入：GraphBuilder 不存在，实际类名为 GraphConstructor
```

## 返回格式

完成后，你必须在返回消息的开头使用以下格式：

PASS时：
[Test-I01] TEST_COMPLETE: task-integration
使用技能: 无
判定: PASS
测试报告: .quan/test/integration-test-report.md

FAIL时：
[Test-I01] TEST_COMPLETE: task-integration
使用技能: 无
判定: FAIL
测试报告: .quan/test/integration-test-report.md
```
```

---

## 注意事项

1. 集成测试关注的是**任务间的接口对齐**，不是单任务的正确性（那在各自任务的测试中已验证）
2. FAIL 时的接口不对齐报告要具体到**函数/类名**和**具体的参数/返回值差异**
3. 端到端验证应尽可能编写可执行脚本，而不是仅做静态分析
4. 集成测试不涉及修复——它的目的是暴露跨任务协调问题，由用户决定如何处理
