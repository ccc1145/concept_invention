# concept-invention

> 概念发明法 —— 从零重建知识生成过程的操作工艺，带着你亲手重新发明抽象概念。

[![Type: Methodological Skill](https://img.shields.io/badge/Type-Methodology-blue.svg)](https://skills.sh/search?q=methodology)
[![Compatible with: Claude Code](https://img.shields.io/badge/Compatible-Claude%20Code-purple.svg)](https://code.claude.com)
[![Compatible with: Trae AI](https://img.shields.io/badge/Compatible-Trae%20AI-orange.svg)](https://trae.ai)

## 你什么时候需要它？

当用户表现出对抽象概念、公式推导、定理证明的困惑：
- "不理解这个概念是什么意思"
- "这个公式是怎么来的？"
- "从零开始讲一遍，当我是傻子"
- "这一步为什么要这么做？"
- "讲得详细一点，慢一点"

这个 Skill 会**把课本砍掉的发明过程，一帧一帧补回去**——不是"讲给你听"，是带着你从具体实例开始，亲手把概念重新发明出来。

## 它会交付什么？

一份连续叙事的完整讲解 markdown 文件：
- 从具体问题开始，一步步推导
- 每一步动机清晰，不跳逻辑
- 最终你得到的不只是"知道结论"，是真的理解这个概念从哪来

## 快速开始

```bash
# 在 Trae AI / Claude Code 中安装
npx skills install concept-invention
```

## 触发方式

说这些话就能触发：
- "不理解"、"从零开始"、"为什么这样做"
- "当傻子教"、"这一步怎么来的"、"讲清楚"
- "科普一下"、"帮我理解"、"怎么推导"
- "详细解释"、"慢一点"

## 示例

完整的[哈夫曼编码讲解示例](./SKILL.md#讲解示例最小前缀码哈夫曼编码)已经放在 SKILL.md 里，你可以看到完整的走流程方式。

## 它和常规讲解有什么不同？

| 常规讲解 | 概念发明法 |
|---|---|
| 先给定义，再补例子 | 先算实例，最后才命名 |
| 追求简洁，砍掉过程 | 补全过程，让你看见发明 |
| 告诉你结论 | 带你亲手造结论 |

## 安全边界

- 只做深度理解，不做广度覆盖（不会给你整门课的大纲）
- 不回答简单事实问答（"Python 是什么"这类直接查百科问题不适用）
- 不生成可运行代码（代码生成请用专门 Skill）
- 如果用户只想要结果不需要理解过程，不适用

## 不适用场景

- 简单事实问答
- 用户只需要结果、不需要理解过程
- 覆盖多知识点的课程大纲

## 文件结构

- `SKILL.md` —— 完整的方法论和操作工艺，包含示例
- `README.md` —— 你现在读的这个，公共安装说明
- `test-prompts.json` —— 测试用例，可直接测试效果

## 验证与测试

拷贝以下任意一个 prompt 测试效果：
```
帮我用概念发明法讲解一下什么是导数，从零开始，当我没学过。
```

或者：
```
我看不懂哈夫曼编码，用概念发明法带我重新发明一遍。
```

## 作者

概念发明法 · 认知建构工艺
