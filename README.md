# breakthrough-ask

**You do not have to know how to ask. Drop the rough question and get the whole answer back.**

A Claude Code skill that works like a research desk. You ask something half-formed, it works out what you are really trying to do, goes and researches it on the web, and hands back one complete answer with sources: what decides the result, how people who do it well actually do it, which route fits you, and what to do today.

## Install

```bash
npx skills add breakthrough-edu/breakthrough-ask
```

Then open Claude Code and ask the way you would ask a friend:

> Claude Code 可不可以帮我回复客人的 WhatsApp?

Or call it by name: `/breakthrough-ask`, then your question. It answers in the language you write in.

## What happens in one session

1. **You ask.** One rough sentence is enough.
2. **It asks back, once.** It tells you how it understood the question, then asks at most three short things it cannot guess. You answer in one message.
3. **It researches, about 5 to 10 minutes.** Several researchers search and read the web at the same time. If your question is about what AI can do, it also looks at what is already on your computer. It only looks: nothing gets installed without your yes.
4. **It checks its own numbers.** Every price, rule, and tool limit is matched against the original sentence it came from before it reaches you.
5. **You get the full answer.** On screen, and saved as one markdown file you can come back to.

The whole session takes about 10 to 15 minutes, most of it waiting.

## What the answer contains

| # | Section | What it tells you |
|---|---|---|
| 0 | 一句话答案 (Bottom line) | The answer to what you asked, and what to do |
| 1 | 题目 (The real question) | How it understood you: purpose, conditions, where you are stuck |
| 2 | 第一性原理 (First principles) | What actually decides the result |
| 3 | 认知地图 (Concept map) | The few ideas you need in order to judge for yourself |
| 4 | 市场做法 (Market best practice) | What people who do this well do today, with sources |
| 5 | 成败因素, 所以我们 (Why it works or fails) | Why some succeed and some quit, and three rules for you |
| 6 | AI 能接手哪几段 (What AI can take over) | What Claude Code can do, does only passably, and cannot do here. Appears only when the question involves AI |
| 7 | 解法比较与选择 (Options and the pick) | The routes side by side, one clear pick, and when to switch |
| 8 | 怎么开始 (How to start) | A first step you can finish in 30 minutes, this week, and how to know it is working |
| 9 | 还不确定的, 与保质期 (Uncertainties and shelf life) | Which claims not to trust fully, and when to recheck |

It closes with a list of what was researched and every source, so you can check anything yourself.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- **Web search and web fetch allowed.** The first search may bring up a permission prompt. Allow both web search and web fetch, otherwise the research cannot run.
- If your account or environment cannot search the web at all, the skill tells you so in plain words and answers from what the model already knows, clearly labelled. It never pretends to have searched.
- Nothing else. No setup, no note system, no other skill needed.

## Good to know

- Research is only as fresh as the day it ran. Every answer carries its research date, and its last section names what will go stale first.
- The saved file goes where your own workspace rules say notes go. With no such rules, it lands in the folder you are working in.
- Want to turn an answer into a real project? Hand the saved file to `breakthrough-project-consultant` if you have it installed.

## License

MIT. Built and maintained by [Breakthrough EDU](https://github.com/breakthrough-edu).

This skill directs an AI agent running on your machine to search the web, run read-only checks on your computer, and write a file into your folder. Review what it proposes before approving it, check the sources before acting on anything that involves money or regulation, and note that everything here is provided as is, without warranty of any kind (see LICENSE).
