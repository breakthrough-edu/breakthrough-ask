# Restating the question and the one round of follow-ups

This is the only time the person has to type anything after their question. Make it cheap to answer and make every question count.

Write this message in the language the person used.

## The message has two parts

**Part 1, the restated question.** One or two sentences that begin with the equivalent of "我理解你要的是" ("Here is what I understand you want"). Fill in what the rough question left out with your best guess, and make the guess visible so the person can correct it in a word.

- Good: 「我理解你要的是: 让 Claude Code 帮你处理客人每天重复问的 WhatsApp 问题, 省下你自己回的时间。」
- Bad: 「你想知道 Claude Code 能不能回 WhatsApp。」 This only repeats their words. It gives them nothing to correct.

**Part 2, at most three follow-ups.** Numbered, short, answerable from memory in one message.

Do not answer the question in this message, and do not start researching yet. An answer given before the follow-ups is aimed at a guess.

## The three generic follow-ups

| Follow-up | What it finds out | Why it is asked |
|---|---|---|
| Purpose | What the result is for, and what counts as success | The same request has different right answers for different purposes |
| Current situation | What they already have, who will do the work, how much time or money per week | A route that needs ten hours a week is wrong for someone with two |
| What was tried, and where it stuck | What they already attempted and why it stopped | Otherwise the answer recommends the road they already failed on |

## The rules

1. **At most three follow-ups.** Fewer is fine when the rough question already covers one.
2. **Each follow-up holds at most two small sub-questions.** "How many messages a day, and who replies to them now?" is two. A follow-up with a third clause is over the limit. Why: questions swell quietly, the person ends up writing an essay, and the one fact that mattered most still goes missing.
3. **One of the three must be specific to this topic.** Ask yourself: "which single fact about this topic, if it changed, would change my answer?" Ask for that fact. It replaces whichever generic follow-up is least useful for this question, so the total stays at three.
4. **Never ask what the rough question already stated.** If they said they tried something, do not ask what they tried. If they named the purpose, the purpose slot goes to something else.
5. **One round only.** If an answer comes back thin, do not ask again. Carry on, write your assumption into section 1 of the answer, and name it in the uncertainties section.
6. **If the person skips the follow-ups** ("just answer"), do not insist. State the assumptions you are making in one line, then proceed the same way.

## The test for every follow-up

Before sending, check each question against this: **if the person answered it the opposite way, would the answer I write be different?** If not, the question is decoration. Cut it or replace it.

## Finding the topic-specific question

The topic-specific question usually sits in one of these places:

- **Volume or scale.** The number that decides whether automation is worth building at all.
- **The shape of the material.** What the input actually looks like, which decides what a tool can do with it.
- **A hard ceiling.** Capacity, a deadline, a legal status, a contract the person is locked into.
- **Where the value sits.** What one customer, one order, or one hour is worth, which decides how much effort a route can justify.

### Good and bad examples

| Rough question | Good topic-specific follow-up | Why it is good | Bad follow-up | Why it is bad |
|---|---|---|---|---|
| 「Claude Code 可不可以帮我回复客人的 WhatsApp?」 | 「一天大概多少则讯息? 里面有几成是同样那几个问题?」 | 20 a day of mixed questions and 300 a day of the same five lead to opposite answers | 「你对 AI 回复客人有什么看法?」 | No answer to it changes the recommendation |
| 「我想请第一个员工, 不知道从哪里开始」 | 「你想交出去的工作, 是每天差不多一样的, 还是每次都要判断?」 | Repeatable work can be written down and handed to a junior. Judgment work needs someone senior, or should stay with the owner | 「你的公司文化是怎样的?」 | Too wide to answer in a line, and it does not move the answer |
| 「我不会投广告」 | 「一个新客人第一次大概跟你买多少钱? 会不会回头再买?」 | The value of a customer sets how much an enquiry may cost, which rules routes in or out | 「你想在哪个平台投?」 | That is what the research is supposed to work out for them |
| 「Claude Code 可以帮我管库存吗?」 | 「现在库存记在哪里 (纸, Excel, 收银系统)? 大概多少个品项?」 | 40 items on paper and 2,000 items inside a point-of-sale system are different projects | 「你觉得库存管理重要吗?」 | Answerable only with yes |

Notice what the bad ones share: they ask for opinions, they ask the person to do the research, or they are so general they would fit any topic.

## A complete example of the message

Rough question: 「Claude Code 可以帮我管库存吗?」

> 我理解你要的是: 不用再靠人手点货和记忆, 随时知道每样东西还剩多少、什么时候该补货。先确认三件事, 一则讯息回我就可以:
>
> 1. 你最想解决的是哪一个: 常常断货, 还是压太多货? 做到怎样你会觉得成功?
> 2. 现在库存记在哪里 (纸, Excel, 收银系统)? 大概多少个品项?
> 3. 之前试过什么方法? 卡在哪里停下来的?

Here the topic-specific question (2) took the place of the generic "current situation" question, because for stock control the place the records live decides nearly everything.

## After the person answers

Say one line, in their language, that research will take about 5 to 10 minutes (「我去查, 大概要 5 到 10 分钟」), then begin. Give the honest range: a person who was told "a moment" and waits eight minutes assumes something broke.
