# QuanSkill

根据需求文档自动完成项目代码开发的全流程编排 Claude Code Skill。

## 快速开始

### 安装

将本仓库克隆到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/Lishan003/QuanSkill.git ~/.claude/skills/quan
```

### 使用

在任意项目目录中输入：

```
/quan <需求文档路径>
```

例如：

```
/quan requirements.md
```

Skill 将自动完成：初始化 → 计划 → 开发 → 测试 → 修复 → 集成验证 → 完成。

### 模型配置（可选）

编辑 `references/model-config.md` 为不同 Agent 类型指定模型：

| Agent 类型 | 默认模型 | 说明 |
|-----------|---------|------|
| Plan (P01) | sonnet | 计划制定 |
| Dev (D01-Dnn) | sonnet | 代码开发 |
| Test (T01-Tnn) | haiku | 测试验证 |
| Integration (I01) | sonnet | 集成测试 |

---

## 架构设计

### 1 个主 Agent + 3 类子 Agent

```
用户 /quan 需求文档
      ↓
┌──────────────────────────────┐
│         主 Agent             │
│  纯编排，不读代码/报告内容    │
│  维护 task-registry.md 状态   │
└──────────────────────────────┘
      ↓        ↓        ↓
   Plan     Dev x N   Test x N
   (P01)   (D01-Dnn) (T01-Tnn)
                         ↓
                   Integration (I01)
```

### 核心设计原则

- **主 Agent 纯编排**：不读代码、计划、测试报告内容，只收发结构化消息和文件路径
- **任务归属制**：每个任务由指定的子 Agent 负责到底（计划→开发→测试→修复，同一 Agent ID）
- **文件驱动状态**：所有状态持久化到 `.quan/` 目录，主 Agent 通过 `task-registry.md` 掌握全局
- **上下文隔离**：子 Agent 无状态，通过文件路径重建上下文
- **文件独占**：防止多任务修改同一文件导致逻辑覆盖

### 完整工作流（7 步）

```
初始化 → 计划 → 用户确认 → 开发 → 测试 → 修复循环 → 集成验证 → 完成
  Step1   Step2   Step2.5   Step3   Step4     Step5       Step6    Step7
```

| 步骤 | 说明 | Agent |
|------|------|-------|
| Step 1 | 初始化 `.quan/` 目录结构 | 主 Agent |
| Step 2 | 扫描项目 + 分析需求 → 制定任务计划 | P01 |
| Step 2.5 | 展示任务摘要，等待用户确认 | 暂停 |
| Step 3 | 按依赖关系 + 文件冲突检测分配任务 | D01-Dnn |
| Step 4 | 冒烟测试 + 功能测试 | T01-Tnn |
| Step 5 | 测试失败 → 同一 Dev 修复 → 重测（最多 3 次） | Dxx + Txx |
| Step 6 | 所有任务完成后集成验证 | I01 |
| Step 7 | 输出最终报告 | 主 Agent |

### 状态流转

```
wait → in_progress → testing → completed
                 ↓          ↓
             timeout/    fixing → testing → completed
              error         ↓        (最多3次测试)
                         failed
```

### 运行时目录

```
.quan/
  .gitignore                       # 自动生成
  main-log.md                      # 主日志
  task-registry.md                 # 任务注册表
  plans/                           # 计划文档
  dev/task-{NNN}/changes.md        # 变更记录
  test/task-{NNN}-test-report-{N}.md  # 测试报告
```

---

## 文件结构

```
~/.claude/skills/quan/
├── SKILL.md                         # 主编排指令
└── references/
    ├── model-config.md              # Agent 模型配置
    ├── plan-agent-prompt.md         # 计划 Agent Prompt 模板
    ├── dev-agent-prompt.md          # 开发 Agent Prompt 模板（含修复变体）
    ├── test-agent-prompt.md         # 测试 Agent Prompt 模板
    ├── integration-test-prompt.md   # 集成验证 Agent Prompt 模板
    ├── communication-protocol.md    # Agent 间通信协议（含容错正则）
    └── file-structure.md            # 目录结构与命名规范
```

---

## 关键特性

- **文件独占原则**：每个文件同时只能被一个任务持有，防止逻辑覆盖
- **Agent ID 终生绑定**：D01/T01→task-001, D02/T02→task-002，修复时复用同一 ID
- **最多 3 次测试**：初始 1 次 + 最多 2 次修复，超过标记 failed
- **容错通信**：正则模糊匹配，匹配失败标记"需人工解析"
- **模型可配置**：每个 Agent 类型独立设置模型，测试 Agent 默认用 haiku 降低成本
- **用户确认节点**：计划完成后暂停，支持调整后重新确认
- **异常自动释放**：error/timeout 立即释放文件独占，不阻塞其他任务

---

## License

MIT
