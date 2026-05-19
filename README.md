# Cogent

> **Write down what you didn't say. So AI doesn't have to guess.**
>
> **把你没说的写下来。让 AI 不用猜。**

---

## What is Cogent?

When you tell AI "write a PDF converter," your brain has 100 details:

> Max file size? Delete original after conversion? What if the file is corrupted? Support Chinese filenames? ...

You say 10 of them. The AI guesses the other 90. Half are wrong — those become bugs.

**Cogent is a set of rules that forces you and the AI to agree on all 100 details before writing a single line of code.** It's a specification-first framework for human-AI pair programming.

## 什么是 Cogent？

你告诉 AI「写一个 PDF 转 Word」，你脑子里有 100 个细节：

> 文件上限多大？转完原文件删不删？文件坏了怎么办？文件名有中文怎么办？……

你说了 10 个，AI 猜了剩下 90 个。猜错的那 50 个就成了 bug。

**Cogent 是一套规则，要求人和 AI 在写代码之前就对全部 100 个细节达成一致。** 它是一个「先说清楚，再写代码」的人机协作框架。

---

## Two Modes / 两种模式

### 1. Starting from Scratch / 从零写代码

AI guides you through progressive questions to surface your implicit requirements, then codes against the agreed contract.

AI 通过层层提问帮你把说不清的想法表达出来，然后按约定好的合同写代码。

```
You: "写一个 PDF 转 Word"
AI:  "文件大小有限制吗？转完原文件删不删？文件名有中文怎么办？..."
You:  [回答]
AI:  "明白了。这是合同，确认无误我开始写。"
```

### 2. Inheriting Existing Code / 接手已有项目

AI audits the codebase for uncertainty gaps, produces a clean human-readable explanation, then guides constraint-aware modifications.

AI 检查代码的确定性，用大白话给你讲清楚项目结构，然后在修改时边补约束边保持对齐。

```
You: "帮我看看这个项目"
AI:  [输出「代码说明书」——每个功能是干什么的、数据怎么走的、想改哪里找哪个文件]
AI:  [内部记录确定性评分，改代码时自动补约束]
```

---

## The Five Layers of Determinism / 确定性的五个层次

Every layer you add eliminates one more thing the AI has to guess.

每多写一层，AI 就少猜一件事。

| Layer | What / 做什么 | Plain language / 大白话 |
|-------|-------------|----------------------|
| 1. Types / 类型 | Specify input & output types | 「输入是 PDF，输出是下载链接」 |
| 2. Docstrings / 说明 | One-line description of what the function does | 「这个函数做 PDF 转 Word」 |
| 3. Side effects / 副作用 | Declare what the function changes | 「会读硬盘、写文件、删原文件」 |
| 4. Errors / 错误 | Define what happens on failure | 「PDF 坏了就返回错误信息」 |
| 5. Tests / 测试 | Verify the contract automatically | 「跑测试，AI 写错了就挂」 |

---

## Quick Start / 快速开始

This is a skill for AI coding agents. Load it before starting any coding session.

这是一个给 AI 编程工具用的 skill 文件。在开始任何编程任务前加载它。

### For Hermes Agent users / Hermes Agent 用户

```bash
# Install the skill
cp SKILL.md ~/.hermes/skills/software-development/cogent/SKILL.md

# Or load it in a session
hermes skill load cogent
```

### For Claude Code / Codex / Cursor users / 其他 AI 工具用户

Provide the skill content as system instructions or project rules at the start of your session.

将 SKILL.md 的内容作为系统指令或项目规则，在会话开始时提供给 AI。

```
"请加载 Cogent 规范，按确定性优先的方式工作。"
"Load the Cogent specification and work determinism-first."
```

---

## Example / 示例

### Before Cogent / 没有 Cogent 的时候

```python
def convert(file):
    # AI has to guess: what's 'file'? what does this return?
    # AI 要猜：file 是什么？返回什么？
    ...
    return result
```

### After Cogent / 有了 Cogent 之后

```python
def convert_pdf_to_docx(
    pdf_data: bytes,         # Input: raw PDF bytes
    max_size_mb: int = 50    # Limit: max file size
) -> str:                    # Output: download URL
    """Convert PDF to Word document.
    
    Side effects: creates .docx in downloads/
    Errors: raises CorruptedFileError if PDF is damaged
    Note: supports Chinese filenames
    """
```

No guessing. No ambiguity. Human and AI agree on what this function does.

不用猜。没有歧义。人和 AI 对这个函数的理解完全一致。

---

## Philosophy / 哲学

> **If you can't specify it, the AI can't code it correctly.**
>
> **你说不清楚的东西，AI 一定写不对。**

Cogent treats ambiguity as a bug, not a style preference. Every `Any` type, every undocumented side effect, every silently swallowed exception is a crack where human and AI will form different mental models of the code.

Cogent 把「说不清楚」视为 bug，而不是代码风格问题。每一个未标注的类型、每一个未声明的副作用、每一个被静默吞掉的异常——都是人和 AI 认知分裂的裂缝。

---

## License / 许可证

MIT — Free to use, modify, and distribute.

---

## Credits / 致谢

Created through iterative refinement between a human researcher and an AI agent, with the goal of solving the fundamental problem of AI-assisted programming: **cognitive divergence between human intent and AI output.**

由人类研究员和 AI Agent 多轮迭代精炼而成，目标是解决 AI 辅助编程的根本问题：**人类意图与 AI 输出之间的认知分歧。**
