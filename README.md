![Codex Smart Delegation](assets/banner.svg)

**English** · [简体中文](README.zh-CN.md)　·　[Compact](prompts/compact.md)　·　[Full](prompts/full.md)　·　[AGENTS.md](examples/en/AGENTS.md)　·　[Changelog](CHANGELOG.md)　·　[MIT](LICENSE)

This is the prompt I use in Codex to let the lead agent decide when to delegate, how to split the work, and which model and reasoning level to give each subagent. **My allowance seems to go further with this setup.**

> [!NOTE]
> I started paying attention to this around the time included usage went up for GPT-6.3 Astra. I haven't run the same tasks with and without the prompt, so I can't tell how much of the difference came from the prompt or put a percentage on it. I'm sharing the wording here so you can try it yourself.

## Try it on one task

My original prompt applies across all my projects and replaces earlier delegation limits I set. For a quick trial, paste this narrower version before your task description.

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

## How I think about delegation

I set **GPT-6.2 Sol at High** as my default preference and leave room for **GPT-6.3 Astra at XHigh** or above when the task calls for it. Feel free to swap in the combinations you normally use.

For a one-line change to an error message, I'd like the lead agent to just make the edit. For a change that touches the frontend, backend, and tests, I'd like it to look for independent pieces first. If both sides need to change the same API contract, I'd want them to settle that contract before splitting up.

> [!TIP]
> One line worth looking at closely is “I set no fixed cap on the number of subagents.” Each subagent spends tokens reading context and using tools. Having several agents read the same files can eat into your allowance. If you already have a concurrency limit you like, keep it and remove the lines that replace earlier limits and lift the cap.

## My original cross-project prompts

Pick one version. I wrote the originals in Chinese and included English translations alongside them.

| When to use it | English | 中文 |
| --- | --- | --- |
| Paste into a conversation | [Compact](prompts/compact.md) | [一段式](prompts/compact.zh-CN.md) |
| Give a complex task explicit handoff, review, and verification instructions | [Full](prompts/full.md) | [完整版](prompts/full.zh-CN.md) |
| Merge into your existing instructions for reuse | [AGENTS.md example](examples/en/AGENTS.md) | [AGENTS.md 示例](examples/zh-CN/AGENTS.md) |

For ongoing use, merge just the delegation section and keep your existing project rules. For one repository, change “all my projects” to “this project” and merge the example into the root `AGENTS.md`. For cross-project use, merge it into `~/.codex/AGENTS.md`. Start a new session and check which instructions Codex picked up.

The model names and reasoning levels reflect my preferences. Available options and delegation behavior depend on your client, account, and higher-priority instructions. See the official Codex guides to [subagents](https://developers.openai.com/codex/subagents/) and [AGENTS.md](https://developers.openai.com/codex/guides/agents-md/).

## How did it work for you?

If you try this, I'd love to hear about it in [Issues](https://github.com/Zixuan-Ding/codex-smart-delegation/issues). Which tasks seemed to use less of your allowance? Which used more? It helps to know the task, the models involved, and whether you had to redo any work.
