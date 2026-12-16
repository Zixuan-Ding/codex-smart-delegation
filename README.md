![Codex Smart Delegation](assets/banner.svg)

<p align="center"><b>English</b>　 /　 <a href="README.zh-CN.md">简体中文</a></p>

<p align="center"><strong>Give Codex one task. Let the lead agent decide what to handle directly, what to delegate, and how to check the combined result.</strong></p>

<p align="center"><sub>Codex prompt　·　English + Chinese　·　MIT</sub></p>

## When should the work split?

A typo needs one edit. A feature that spans the client and server can benefit from parallel work. First agree on the API, then give each agent its own files and test the two sides together.

![Agree on the API, split the work, build in parallel and test together](assets/workflow.svg)

## Try it on one task

Paste this before your request. It applies to this task only.

```text
For this task only, decide whether to use subagents, how to split the work,
how many to run in parallel, and which models and reasoning levels to use.
Weigh difficulty, risk, and coordination costs. Handle simple work directly.
Prefer GPT-6.2 Sol at High when available. Use GPT-6.3 Astra at XHigh or a
higher supported level when warranted. Coordinate edits, integrate and verify
results, and report what you did, what you checked, and any remaining risks.
If one task is blocked, continue other authorized work. Follow platform
limits, higher-priority instructions, and existing project rules. Keep
permissions, spending authorization, acceptance criteria, and stopping
conditions unchanged.
```

## Choose the scope

| Scope | How to use it |
|---|---|
| One task | Copy the block above. |
| One repository | Change “all my projects” to “this project” in the [example](examples/en/AGENTS.md) and merge the section into the repository’s `AGENTS.md`. |
| All projects | Merge the [original section](examples/en/AGENTS.md) into `~/.codex/AGENTS.md`. It replaces earlier delegation limits you set. |

Keep existing project rules. Start a fresh session and check which instructions loaded. For the cross-project wording in chat, choose [Compact](prompts/compact.md) or [Full](prompts/full.md). See the [Chinese originals](README.zh-CN.md).

## Models and usage

I set **GPT-6.2 Sol at High** as my default preference and leave room for **GPT-6.3 Astra at XHigh** or above when the task calls for it. Feel free to swap in the combinations you normally use.

> One line worth looking at closely is “I set no fixed cap on the number of subagents.” Each subagent spends tokens reading context and using tools. Having several agents read the same files can eat into your allowance. If you already have a concurrency limit you like, keep it and remove the lines that replace earlier limits and lift the cap.

**Does it save tokens?** My allowance seemed to last longer. I started paying attention to this around the time included usage went up for GPT-6.3 Astra. I haven't run the same tasks with and without the prompt, so I can't tell how much of the difference came from the prompt or put a percentage on it. I'm sharing the wording here so you can try it yourself.

The model names and reasoning levels reflect my preferences. Available options and delegation behavior depend on your client, account, and higher-priority instructions. See the official Codex guides to [subagents](https://developers.openai.com/codex/subagents/) and [AGENTS.md](https://developers.openai.com/codex/guides/agents-md/).

## How did it work for you?

If you try this, I'd love to hear about it in [Issues](https://github.com/Zixuan-Ding/codex-smart-delegation/issues). Which tasks seemed to use less of your allowance? Which used more? It helps to know the task, the models involved, and whether you had to redo any work.

[MIT](LICENSE) · [Changelog](CHANGELOG.md)

---

<p align="center"><a href="https://github.com/Zixuan-Ding"><img src="assets/footer.svg" alt="Voidling" width="100%"></a></p>
