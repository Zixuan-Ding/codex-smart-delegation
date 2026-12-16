![Codex Smart Delegation](assets/banner.svg)

[English](README.md) · **简体中文**　·　[一段式](prompts/compact.zh-CN.md)　·　[完整版](prompts/full.zh-CN.md)　·　[AGENTS.md](examples/zh-CN/AGENTS.md)　·　[更新记录](CHANGELOG.md)　·　[MIT](LICENSE)

这是我自己在 Codex 里用的一段提示词。我把分工、模型选择和推理档位交给主智能体决定。用下来，我的感觉是 **额度更经用了**。

> [!NOTE]
> 我开始留意这件事时，刚好赶上 GPT-6.3 Astra 的套餐内可用量增加。我没做过同一批任务的对照测试，所以说不清有多少变化来自提示词，也给不出节省比例。把原文放在这里，方便大家拿去试试。

## 先在一个对话里试试

我的原稿写的是「所有项目」，还会取代我以前设的调度限制。如果你只想试一次，可以把下面这段放在任务前面。我把它的范围缩小到了本次任务。

```text
仅针对本次任务，请主智能体根据任务难度、风险和协作成本，自主决定是否使用子智能体、如何分工、并发数量、模型和推理档位。
简单任务直接完成。
可选时优先用 GPT-6.2 Sol High，按需使用 GPT-6.3 Astra XHigh 或更高的可用档位。
协调文件修改，整合并验证结果，如实说明做了什么、验证了什么、还有哪些风险。
单项受阻时继续其他已授权工作。
遵守平台限制、上级指令及现有项目规则，保持原有权限、费用授权、验收和停止条件不变。
```

## 我平时怎么选

我把 **GPT-6.2 Sol High** 写成默认偏好，给主智能体留了按需使用 **GPT-6.3 Astra XHigh** 或更高档位的空间。你可以把这两处换成自己常用的组合。

比如改一处报错文案，我希望主智能体直接改完。如果一个改动牵涉前端、后端和测试，我希望它先看看哪些工作能独立进行。要是两边都得改同一份接口定义，就先把接口定下来，再分头做。

> [!TIP]
> 「我不设子智能体数量上限」是原稿里我会特别提醒大家留意的一句。每个子智能体都要读上下文、调用工具，重复读同一批文件也会消耗额度。如果你已经设了并发上限，建议保留它，删掉原稿里取消旧限制和不设上限的句子。

## 我的跨项目原稿

三个版本选一个就好。中文保留了我的原文，英文是对应翻译。

| 用法 | 中文 | English |
| --- | --- | --- |
| 在对话里快速粘贴 | [一段式](prompts/compact.zh-CN.md) | [Compact](prompts/compact.md) |
| 放在复杂任务说明前，写清分工、复核和验收 | [完整版](prompts/full.zh-CN.md) | [Full](prompts/full.md) |
| 长期复用，合并到已有指令里 | [AGENTS.md 示例](examples/zh-CN/AGENTS.md) | [AGENTS.md example](examples/en/AGENTS.md) |

长期使用时，我建议只合并调度部分，保留自己的项目规则。如果只想用于一个仓库，把「所有项目」改成「本项目」，再合并到项目根目录的 `AGENTS.md`。想跨项目使用，可以合并到 `~/.codex/AGENTS.md`。修改后新开一个会话，检查 Codex 读到了哪些规则。

模型和档位都是个人偏好，实际能选什么、是否可以委派，取决于你的客户端、账号和上级指令。具体可以看 Codex 官方的 [子智能体说明](https://developers.openai.com/codex/subagents/) 和 [AGENTS.md 指南](https://developers.openai.com/codex/guides/agents-md/)。

## 你的体验如何？

如果你也试了，欢迎在 [Issues](https://github.com/Zixuan-Ding/codex-smart-delegation/issues) 里聊聊。尤其想知道，哪些任务你觉得省了额度，哪些反而花得更多？能附上任务类型、用的模型和有没有返工就更好了。
