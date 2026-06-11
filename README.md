<!-- Banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=CC785C&height=110&section=header&text=Awesome%20Claude%20Prompts&fontSize=34&fontColor=ffffff&fontAlignY=42&desc=专为%20Claude%20设计的提示词工程库&descAlignY=65&descSize=14&animation=fadeIn" />

<div align="center">

[![Stars](https://img.shields.io/github/stars/faruheaisha/awesome-claude-prompts?style=for-the-badge&color=CC785C)](https://github.com/faruheaisha/awesome-claude-prompts/stargazers)
[![Forks](https://img.shields.io/github/forks/faruheaisha/awesome-claude-prompts?style=for-the-badge&color=6b7280)](https://github.com/faruheaisha/awesome-claude-prompts/network)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

**Claude 不是 ChatGPT。专门为 Claude 优化的 Prompt，效果天差地别。**

[为什么要专门为 Claude 写 Prompt](#为什么要专门为-claude-写-prompt) · [分类目录](#分类目录) · [贡献](#贡献) · [关于作者](#关于作者)

</div>

---

## 为什么要专门为 Claude 写 Prompt？

很多人把 ChatGPT 的 Prompt 直接搬到 Claude 上，效果很差。

Claude 和 GPT-4 的训练方式不同（Constitutional AI vs RLHF），理解指令的方式也不同：

| 特点 | Claude | GPT-4o |
|------|--------|--------|
| 长指令理解 | ✅ 越详细越好 | 容易过载 |
| 角色扮演 | 需要明确身份声明 | 相对灵活 |
| 拒绝倾向 | 更保守，需要提供上下文 | 相对宽松 |
| 格式遵循 | 极好，严格按格式输出 | 一般 |
| 推理链 | 用 `<thinking>` 标签效果更好 | 用 chain-of-thought |
| 最大上下文 | 200K tokens | 128K tokens |

这个库专门为 Claude 的特性优化，**不是通用 Prompt 库的 Claude 翻译版**。

---

## 分类目录

| 分类 | 描述 | 收录数 |
|:-----|:-----|:------:|
| [🤖 Claude API 开发](./prompts/api-dev/) | System prompt 设计、工具调用、多轮对话 | 15 |
| [✍️ 长文写作](./prompts/writing/) | 深度文章、报告、技术文档 | 12 |
| [🔬 代码与调试](./prompts/coding/) | 利用 Claude 的长上下文做代码 Review | 10 |
| [🧠 复杂推理](./prompts/reasoning/) | 利用 `<thinking>` 标签激发深度推理 | 8 |
| [📊 数据分析](./prompts/analysis/) | 结构化分析、报告生成 | 9 |
| [🎭 角色与 Agent](./prompts/agent/) | Claude Agent 设计、人格设定 | 7 |

---

## Claude 专属技巧（其他 Prompt 库不会告诉你的）

### 1. 用 XML 标签结构化输入

Claude 对 XML 标签的理解极好，这比 GPT 强很多：

```
<task>
  分析以下代码的性能问题
</task>

<code>
{粘贴你的代码}
</code>

<constraints>
- 只关注 O(n²) 以上的复杂度问题
- 给出具体的优化建议和改后示例
</constraints>
```

### 2. 激活深度推理模式

```
请先在 <thinking> 标签内完整思考这个问题，再给出答案。

问题：{你的问题}

要求：thinking 里不要只是重复问题，而是真正的推理过程——包括考虑了哪些角度、为什么排除某些方案。
```

### 3. 长文档分析（利用 200K 上下文）

```
我会给你一份很长的文档。请你：
1. 先通读全文，不要急着回答
2. 在 <understanding> 标签里写下你的理解摘要
3. 然后回答我的问题：{问题}

[长文档内容]
```

---

## 精选 Prompt 预览

### 🤖 完美 System Prompt 模板

```xml
<identity>
你是 {角色名称}，{一句话描述核心功能}。
</identity>

<capabilities>
你能做：
- {能力1}
- {能力2}
</capabilities>

<constraints>
你不会做：
- {限制1}
- {限制2}
</constraints>

<output_format>
所有回答使用 Markdown 格式。
代码用代码块包裹并标注语言。
列表用 `-` 开头，不用数字。
</output_format>

<tone>
专业但不冷漠。直接给结论，不废话。
</tone>
```

### 🧠 Claude 专用深度分析

```
你是一位批判性思维专家。请对以下观点做深度分析：

<claim>
{待分析的观点}
</claim>

<thinking>
请在这里完整推理，包括：
1. 这个观点的核心假设是什么？
2. 支持这个观点的最强证据
3. 反对这个观点的最强证据
4. 有没有我没考虑到的角度？
</thinking>

基于以上思考，给出你的评估：赞同/反对/条件赞同，并说明理由。
```

---

## 贡献

提交你验证过的 Claude 专用 Prompt：

1. Fork 本仓库
2. 按 [CONTRIBUTING.md](CONTRIBUTING.md) 格式添加
3. 提 PR，标题格式：`feat: 添加 [类别] - [Prompt名称]`

---

## 关于作者

**Faruhe Aisha** — Claude Developer，中文 Claude 生态建设者

[![GitHub](https://img.shields.io/badge/GitHub-faruheaisha-181717?style=flat-square&logo=github)](https://github.com/faruheaisha)
[![公众号](https://img.shields.io/badge/%E5%85%AC%E4%BC%97%E5%8F%B7-faruheaisha-07C160?style=flat-square&logo=wechat&logoColor=white)](#)

<div align="center">

如果这个项目对你有帮助，请点 ⭐ Star — 这是我持续更新的动力！

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=CC785C&height=80&section=footer" />
