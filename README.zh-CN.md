![Codex Smart Delegation](assets/banner.svg)

<p align="center"><a href="README.md">English</a>　 /　 <b>简体中文</b></p>

<p align="center"><strong>把任务交给 Codex，让主智能体判断哪些工作自己做、哪些可以分头做，最后由它整合并验证结果。</strong></p>

<p align="center"><sub>Codex 提示词　·　中英双语　·　MIT</sub></p>

## 什么时候值得分工？

改一行报错文案，主智能体直接处理就好。如果一个功能同时涉及前端和后端，先约定接口，再分头修改各自的文件，最后一起跑集成测试。

![确定接口、拆分任务、并行实现、整合验证](assets/workflow.zh-CN.svg)

## 先在一个任务里试试

把下面这段放在任务描述之前，只对这次任务生效。

```text
仅针对本次任务，请主智能体根据任务难度、风险和协作成本，自主决定是否使用子智能体、如何分工、并发数量、模型和推理档位。
简单任务直接完成。
可选时优先用 GPT-6.2 Sol High，按需使用 GPT-6.3 Astra XHigh 或更高的可用档位。
协调文件修改，整合并验证结果，如实说明做了什么、验证了什么、还有哪些风险。
单项受阻时继续其他已授权工作。
遵守平台限制、上级指令及现有项目规则，保持原有权限、费用授权、验收和停止条件不变。
```

## 选择生效范围

| 范围 | 使用方法 |
|---|---|
| 单次任务 | 直接复制上面的提示词。 |
| 单个项目 | 将[示例](examples/zh-CN/AGENTS.md)中的“所有项目”改为“本项目”，把调度段落合并到仓库根目录的 `AGENTS.md`。 |
| 全部项目 | 把[原版调度段落](examples/zh-CN/AGENTS.md)合并到 `~/.codex/AGENTS.md`。它会替换你之前设置的调度限制。 |

保留现有业务规则。新开会话，检查实际加载的指令。要在对话里使用跨项目原稿，可选[一段式](prompts/compact.zh-CN.md)或[完整版](prompts/full.zh-CN.md)。另有[英文译版](README.md)。

## 模型选择与额度

我把 **GPT-6.2 Sol High** 写成默认偏好，给主智能体留了按需使用 **GPT-6.3 Astra XHigh** 或更高档位的空间。你可以把这两处换成自己常用的组合。

> 「我不设子智能体数量上限」是原稿里我会特别提醒大家留意的一句。每个子智能体都要读上下文、调用工具，重复读同一批文件也会消耗额度。如果你已经设了并发上限，建议保留它，删掉原稿里取消旧限制和不设上限的句子。

**会节省额度吗？** 我个人感觉额度更经用了。我开始留意这件事时，刚好赶上 GPT-6.3 Astra 的套餐内可用量增加。我没做过同一批任务的对照测试，所以说不清有多少变化来自提示词，也给不出节省比例。把原文放在这里，方便大家拿去试试。

模型和档位都是个人偏好，实际能选什么、是否可以委派，取决于你的客户端、账号和上级指令。具体可以看 Codex 官方的 [子智能体说明](https://developers.openai.com/codex/subagents/) 和 [AGENTS.md 指南](https://developers.openai.com/codex/guides/agents-md/)。

## 你的体验如何？

如果你也试了，欢迎在 [Issues](https://github.com/Zixuan-Ding/codex-smart-delegation/issues) 里聊聊。尤其想知道，哪些任务你觉得省了额度，哪些反而花得更多？能附上任务类型、用的模型和有没有返工就更好了。

[MIT](LICENSE) · [更新记录](CHANGELOG.md)

---

<p align="center"><a href="https://github.com/Zixuan-Ding"><img src="assets/footer.svg" alt="Voidling" width="100%"></a></p>
