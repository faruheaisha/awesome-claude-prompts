# 复杂推理 Prompts（Claude 专属）

## 激活 Extended Thinking 模式

**适用场景**：需要 Claude 深度推理的复杂问题，Claude 3.7+ 的 thinking 功能  
**推荐模型**：Claude 3.7 Sonnet（支持原生 extended thinking）  
**难度**：⭐ 入门

### 背景

Claude 3.7 支持原生 Extended Thinking——在给出答案前，模型会在内部进行更长时间的推理。在 API 中通过 `thinking` 参数开启：

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-3-7-sonnet-20250219",
    max_tokens=16000,
    thinking={
        "type": "enabled",
        "budget_tokens": 10000  # 给推理的 token 预算
    },
    messages=[{
        "role": "user",
        "content": "你的复杂问题"
    }]
)

# 分离 thinking 内容和最终答案
for block in response.content:
    if block.type == "thinking":
        print("推理过程：", block.thinking)
    elif block.type == "text":
        print("最终答案：", block.text)
```

### 适合开启 Extended Thinking 的场景

- 数学/逻辑推理题
- 复杂的决策分析
- 多步骤规划
- 代码 Bug 排查（需要追踪多个可能原因）

---

## 手动 Thinking 标签（所有 Claude 版本可用）

**适用场景**：不用 Extended Thinking API，但想让 Claude 展示推理过程  
**推荐模型**：通用  
**难度**：⭐ 入门

### Prompt 正文

```
请先在 <thinking> 标签内完整推理，再给出答案。

<thinking> 里需要包含：
- 问题的核心是什么？
- 有哪几种解决思路？
- 每种思路的优缺点
- 为什么选择这个方向

问题：{你的问题}
```

### 与普通 CoT 的区别

普通 Chain-of-Thought："请一步步思考..."
Claude 的 `<thinking>` 方式：Claude 受过专门训练，在 `<thinking>` 标签内会更诚实地暴露不确定性，而不只是给"看起来在思考"的表演。

---

## 批判性分析框架

**适用场景**：分析一个观点、方案或决策是否可靠  
**推荐模型**：Claude 3.5 Sonnet  
**难度**：⭐⭐ 进阶

### Prompt 正文

```xml
<task>
对以下内容进行批判性分析：
{待分析内容}
</task>

<thinking>
按顺序思考：
1. 核心主张是什么？（用一句话概括）
2. 这个主张依赖哪些前提假设？（至少找3个）
3. 哪个假设最脆弱？为什么？
4. 如果这个假设是错的，结论会怎么变？
5. 有没有支持这个主张的强有力证据？
6. 有没有反驳这个主张的强有力证据？
7. 什么条件下这个主张成立？什么条件下不成立？
</thinking>

基于以上分析，给出评估：
- 主张的可信度（1-10）
- 最需要核实的一个点
- 你的最终判断
```
