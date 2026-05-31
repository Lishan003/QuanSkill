# Quan Skill 模型配置

每个 Agent 类型可指定使用的模型。修改下方对应行的 model 值即可生效。

支持的模型值取决于当前环境，常见值：`sonnet`、`opus`、`haiku`。
如果环境支持其他模型（如 deepseek 系列），也可使用。

---

## Plan Agent (P01)
model: deepseek-v4-pro

## Dev Agent (D01-Dnn)
model: deepseek-v4-pro

## Test Agent (T01-Tnn)
model: deepseek-v4-flash

## Integration Test Agent (I01)
model: deepseek-v4-pro
