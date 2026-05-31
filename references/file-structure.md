# Quan Skill 目录结构和命名规范

## 项目运行时目录 (.quan/)

所有运行时状态存储在项目根目录的 `.quan/` 下：

```
.quan/
  .gitignore                                # 自动生成，内容为 *
  main-log.md                               # 主日志（主Agent写入）
  task-registry.md                          # 任务注册表（主Agent维护）
  plans/
    {yyyymmdd-hhmm}-plan.md                 # 计划总文档（计划Agent产出）
    task-{NNN}-{简短描述}.md                # 独立任务文档（计划Agent产出）
  dev/
    task-{NNN}/
      changes.md                            # 开发Agent的变更说明
  test/
    task-{NNN}-test-report-attempt-{N}.md   # 测试报告（带尝试次数）
    integration-test-report.md              # 集成测试报告
```

## 命名规则

### 时间戳
- 格式：`yyyymmdd-hhmm`（如 `20260530-1430`）
- 使用 24 小时制
- 精确到分钟
- 用于计划总文档命名和日志时间戳

### 任务编号
- 格式：`task-001`、`task-002`、`task-003`...
- 三位数字，不足前面补零
- 由计划 Agent 按依赖拓扑排序后分配
- 无依赖任务优先编号

### 任务文档
- 格式：`task-{NNN}-{简短描述}.md`
- 简短描述使用中文，用连字符连接
- 示例：`task-001-数据加载模块.md`、`task-002-图谱构建.md`

### 测试报告
- 格式：`task-{NNN}-test-report-attempt-{N}.md`
- N 从 1 开始，最多 3
- 示例：`task-001-test-report-attempt-1.md`

### 变更记录
- 路径：`.quan/dev/task-{NNN}/changes.md`
- 每个任务一个独立子目录
- 开发 Agent 写入，记录每次修改的内容和原因

## .gitignore

`.quan/.gitignore` 由主 Agent 在初始化时自动生成，内容为 `*`（忽略所有运行时状态文件，防止被提交到 git）。

## Skill 文件结构

```
~/.claude/skills/quan/
  SKILL.md                         # 主Skill定义（主Agent逻辑 + 完整工作流）
  references/
    plan-agent-prompt.md           # 计划Agent Prompt模板
    dev-agent-prompt.md            # 开发Agent Prompt模板（含修复循环变体）
    test-agent-prompt.md           # 测试Agent Prompt模板
    integration-test-prompt.md     # 集成验证Agent Prompt模板
    file-structure.md              # 本文件，目录结构和命名规范
    communication-protocol.md      # Agent间通信协议（含容错解析规则）
```

## 路径约定

- 所有涉及文件路径统一使用**相对于项目根目录**的路径
- 示例：`src/utils.py`、`tests/test_api.py`（不是 `./src/utils.py`）
- 不在不同目录创建同名文件（如 `src/utils.py` 和 `tests/utils.py`），会被文件独占检测正确区分
