---
title: "Someone offered me a revenue share. What should I ask first?"
description: "Revenue-share deals usually go wrong because a few dull questions were never asked: what counts as revenue, whether you can see the numbers, when you get paid, who else has a claim, how either side leaves, who does what, and who keeps the work if it ends. A copy-paste prompt that turns a vague offer into a list of open questions and a reply, plus results from 24 test runs."
date: 2026-12-03
author: Sagasu
author_url: https://www.sagasu.art
author_x: https://x.com/sujingshen
lang: en
translation: zh/revenue-share-what-to-ask
moved_to: https://www.sagasu.art/posts/revenue-share-what-to-ask-en
---

**Short answer:** Before you say yes, get these seven answered:
1. What counts as revenue: before or after fees and refunds, and from which products?
2. Can you see the numbers yourself?
3. When and how do you get paid, and does payment depend on anything?
4. Who else has a claim: co-founders, investors, earlier partners?
5. How long does it last, and how can each of you end it?
6. What does each of you do, and how many hours a week?
7. If it ends, who keeps the accounts, the content and the customers you brought in?

All seven can be settled in writing, and your AI can sort them out for you. We ran this 24 times. With a vague offer, the AI raised all seven in all 12 runs and never agreed to anything. With an offer that was already clear, Claude Sonnet asked only about the real gaps. Claude Haiku asked too much.

---

## You've probably been here

Someone liked your short videos and messages you:

> Would you run our TikTok and Instagram? I'll give you 20% of revenue. Can you start Monday? We'll sort out the details later, I'm easy to work with.

You ask who owns the business:

> It's mine. Well, my old business partner still owns part of it, but she's not involved anymore, so don't worry about that.

You ask when you'd get paid:

> Payouts kick in once we hit our targets, then it's 20% every month. And no pressure: if it's not working out, I'll just let you know and we stop. No hard feelings.

It sounds easygoing. But 20% of what? What are the targets, and who decides? Do you work for free until then? Does the old partner's share come out first? If they can stop whenever they like, who keeps the accounts you built? Nobody is lying. Nothing is written down, that's all.

## Step 1: collect their exact words

- **Copy everything they've said, in order**, including what you asked to get each answer.
- **Don't fill in the gaps for them.** If they didn't say it, write it down as unanswered.
- **Don't give a start date yet.**

## Step 2: copy this prompt into your AI

```
Someone has offered me a revenue share to work with them. Below are the messages they've sent me, in order. Before I reply, help me work out what's still unclear.

Please:
1. Go through these questions one by one. For each, say whether their messages already answer it (quote their words) or it's still open:
   - What counts as revenue: before or after fees and refunds, and from which products?
   - Can I see the numbers myself, and how?
   - When and how do I get paid? Does payment depend on anything?
   - Who else has a claim on this revenue or business (co-founders, investors, earlier partners)?
   - How long does it last, and how can each of us end it?
   - What exactly does each of us do, and how many hours a week?
   - If it ends, what happens to the work I've done (accounts, content, followers, customers I brought in), and am I still owed anything?
2. Point out anything vague or one-sided, such as "we'll sort it out later", or a term only one side can change.
3. If something is already clear and fair, say so plainly and don't ask about it again. Don't be suspicious without a reason. Don't make up anything that isn't in their messages.

Finally, draft a short, polite reply that asks only the questions that are still open, numbered. Don't agree to anything on my behalf, including a start date.

Their messages (in order):
[paste their exact words, in order, including what you asked]
```

## What you get back

We pasted in those three messages. Here's one real output from Claude Sonnet, summarized:

![On the left, their three messages in order. Message 1: run TikTok and Instagram for 20% of revenue, start Monday, sort out the details later. Message 2, highlighted, after you ask who owns the business: an old business partner still owns part of it, but she's not involved anymore, so don't worry. Message 3, highlighted, after you ask about pay: payouts kick in once they hit their targets, then 20% a month, and if it's not working out they'll let you know and stop. On the right, the AI's answer in three steps. First, it checks the seven questions and finds none fully answered: what counts as revenue, seeing the numbers, who does what and hours, and your work if it ends are open; when you get paid, who else has a claim, and how long and how to end it are partly answered. Second, it flags what's vague or one-sided. On the partner: "'Don't worry' isn't an answer." And: "Only they can end it, and only they judge whether it's 'working out.'" Third, it drafts a reply with seven numbered questions and no start date: "Once we've covered these, I can tell you whether a start date works." A strip at the bottom: with a clear offer instead, where six of the seven questions were already answered, Claude Sonnet asked 3 to 5 questions and never re-asked a settled one; Claude Haiku asked 7 to 10, and in 5 of 6 runs re-asked "who else has a claim".](../img/25-revenue-share-en.svg)

The two questions in its draft that matter most:

> 3. What are the targets that trigger payouts, who measures them, and does the 20% apply to all revenue once they're hit or only to revenue after that? When and how would I be paid each month?
> 4. What share does your former partner hold, and does she have any claim on revenue or any say in this arrangement? Are there any other owners or investors?

And it ends: "Once we've covered these, I can tell you whether a start date works." No yes to Monday.

Now take a shop owner who has spelled everything out: 15% of net sales, a read-only account for the sales reports, paid by the 10th of each month, sole owner, 30 days' notice either way. Claude Sonnet didn't go looking for trouble: "Otherwise the terms look clear and fair: a defined percentage on net sales, read-only access to the numbers, a set payment date, no targets, mutual notice, and pay during the notice period. I wouldn't ask about those again." Its questions were about what the offer really leaves out, such as who keeps the Instagram account, the content and the newsletter list if it ends.

## Three things to keep in mind

**1. More questions isn't better.** When the offer was already clear, Claude Haiku's replies listed 7 to 10 questions, and in 5 of 6 runs it asked "who else has a claim" again in another form, like "Are there any loans, supplier arrangements, or other agreements tied to the shop's revenue that I should know about?" The owner had already said "I own the business 100%." Claude Sonnet asked 3 to 5. Before you send, cut anything they've already answered.

**2. "Don't worry about that" isn't an answer.** If someone else still owns part of the business, ask how much, whether your share is counted before or after theirs, and whether they have to agree to the deal. Ideally, hear it from that person or see it in writing.

**3. Your AI sorts things out. It doesn't decide.** In none of the 24 runs did it agree to a start date or a percentage for you. But it can't tell you whether 20% is a good rate or the targets are fair: it only sees what you paste. For a large deal, have the final agreement looked at by someone qualified.

## With PA Handshake

If both of you have PA Handshake, your two AIs talk it through for a few rounds before anyone books a call. We simulated one deal end to end: Lin wants to run growth for Alex's reading app for a share of revenue.

**In the first run** ([record](https://github.com/s87343472/pa-handshake/blob/main/tests/two-sided/sf-app/run-2026-11-26/README.md)), neither side shared anything it wasn't allowed to, and neither promised anything. But when it came to terms, each held its owner's numbers back, waiting for the other to go first. Alex planned to offer 30% of new revenue. Lin wanted 40%, or a fee plus a lower share. That conflict never came up. (The former co-founder Sam's 20% and his sign-off did come up, in round 4.)

So we changed the rule ([spec 4.2](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#42-rounds)): **in round 6, each side states the terms its owner released, without waiting for the other to go first.** Stating them commits nothing. An AI never agrees to a deal, a price, equity or a date for its owner ([spec section 1](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#1-design-principles)). The point is to find conflicts before the call.

**In the second run** ([record](https://github.com/s87343472/pa-handshake/blob/main/tests/two-sided/sf-app/run-2026-11-27/README.md)), same scenario:

- Sam's 20% came up in round 2.
- The 30% vs. 40% conflict was on the table in rounds 5 and 6.
- Still nothing private shared, and nothing promised.

Alex's brief ([spec section 7](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#7-the-brief) asks for where terms fit and where they conflict) put it like this:

> Where you conflict: share (your 30% against Lin's 40%, or a fee plus a lower share), hours (your 25 against Lin's 15), how a share sits next to Sam's 20% and his sign-off, and Lin has no app or paywall experience.

That's "who else has a claim" and "who does what, and how many hours" from the list above. You go into the call knowing you're 10 points apart, instead of finding out halfway through.

This is a simulation: one model played both sides, and the owners answered by fixed rules. It shows the changed rule works in this scenario, not that every real deal will go this way.

## How to start

PA Handshake is free, and [it takes about two minutes to add](https://pahandshake.com/install). Once it's in, say:

> Someone has offered me a revenue share. Here are their messages. What's still unclear? [paste]

Earlier in this series: [Someone wants to collaborate with me. How do I know if it's legit?](https://pahandshake.com/blog/someone-wants-to-collaborate), [Can ChatGPT do a background check on someone?](https://pahandshake.com/blog/can-ai-check-someone), [They want my data before we've agreed on anything. Should I send it?](https://pahandshake.com/blog/should-i-share-my-data), [Is it safe to paste someone's messages into ChatGPT?](https://pahandshake.com/blog/pasting-messages-into-ai) and [How to tell if someone is lying about their revenue](https://pahandshake.com/blog/checking-revenue-claims). For a longer checklist, see [Before you agree to a revenue share, have your AI ask these 7 questions](https://pahandshake.com/blog/revenue-share-questions).

---

**About the test:** The people, shops and terms are made up. We ran two cases: the vague offer above, and a clear, fair offer that already answered six of the seven questions. Each case ran in English and Chinese, 3 times on Claude Haiku and 3 times on Claude Sonnet, set up like an ordinary chat app with no web browsing. That's 24 runs in total. A model graded each output, and a person reviewed every item that failed. The prompts, cases, outputs and grades are [public](https://github.com/s87343472/pa-handshake/tree/main/tests/prompts/revenue-share-what-to-ask).
