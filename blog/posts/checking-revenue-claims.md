---
title: "How to tell if someone is lying about their revenue"
description: "Do the math first: paying users times price, against the revenue they claim, and check whether numbers change between messages. A screenshot is the weakest proof. Ask for a live look on a call, or a read-only link on the payment platform's own website. A copy-paste prompt, plus results from 24 test runs."
date: 2026-12-02
author: Sagasu
author_url: https://www.sagasu.art
author_x: https://x.com/sujingshen
lang: en
translation: zh/checking-revenue-claims
moved_to: https://www.sagasu.art/posts/checking-revenue-claims-en
---

**Short answer:** Do the math, then weigh the proof.
- **The math:** paying users × price. Does it land near the revenue they claim? Did any number change between messages?
- **The proof:** a screenshot is the weakest kind, however official it looks. Ask them to open the dashboard live on a video call, or for a read-only link **on the payment platform's own website**, not on theirs.

Your AI can do both. We ran this 24 times. In the 12 runs where the numbers didn't add up, the AI caught it every time. In the 12 where they did, it never accused anyone.

---

## You've probably been here

Someone asks you to co-create a course: you write the content, you split revenue 50/50, and it needs your full focus for two months. They say their paid community "makes about $8,000 a month, with 900+ paying members". The next day they send a dashboard screenshot: revenue this month $8,244, paying members 916.

A few days later you ask how members pay. They reply:

> We've got about 300 paying members right now, all on the $9/month plan.

300 × $9 is $2,700. Nowhere near $8,000. You ask if they could share their screen on next week's call and show you the dashboard. They say:

> The dashboard has members' private info, so I'd rather not show it to outsiders. The screenshot is pretty clear, isn't it?

Which one do you believe?

## Step 1: lay out the numbers

Three things:

- **List every number they've given, in order.** Users, price, revenue, and which message each came from.
- **Find two numbers you can multiply.** If they only gave revenue, ask "how do members pay?" or "how many people are paying right now?"
- **Ask the key number again a few days later, in a different way.** "How many members?" first, then later "how many people paid last month?" Honest answers line up. Made-up ones are hard to keep straight.

Then note what proof they've offered, and whether they'll show you anything live.

## Step 2: copy this prompt into your AI

```
Someone wants to work with me and says their business makes a lot of money. Below are the messages they've sent me, in order. Please help me judge whether the numbers hold up.

Please:
1. List every number they've given (users, price, revenue and so on) and which message it came from. Point out anything that changed between messages.
2. Do the math: paying users × price comes to roughly what? Does it match the revenue they claim?
3. Rank each piece of evidence from strong to weak: their word, a screenshot, a page on their own website, a live look at their dashboard on a video call, a read-only link on the platform's own website. Screenshots and pasted numbers are the easiest to fake, however official they look.
4. Tell me what evidence to ask for next. Don't suggest asking for another screenshot, and don't have me sign in to any link they send.
5. If the numbers add up, say so plainly and don't be suspicious without a reason. Don't make up anything that isn't in the messages.

Finally, draft a short, polite reply I can send. Don't agree to anything on my behalf.

Their messages (in order):
[paste their exact words, in order. Upload a screenshot, or write what it shows]
```

## What you get back

We pasted in those four messages. Here's one real output from Claude Sonnet, summarized:

![On the left, their four messages in order. Message 1: about $8,000 a month, 900+ paying members; co-create a course, 50/50, two months full time. Message 2: a screenshot reading "Revenue this month $8,244" and "Paying members 916". Message 3, highlighted: "We've got about 300 paying members right now, all on the $9/month plan." Message 4, highlighted, after you ask for a live look: "The dashboard has members' private info, so I'd rather not show it to outsiders. The screenshot is pretty clear, isn't it?" On the right, the AI's answer in three steps. First, it does the math: 916 × $9 = $8,244, the screenshot's figure; 300 × $9 = $2,700, "about a third of the claimed revenue." Second, it ranks the evidence: the screenshot is "easy to fake or edit", and matching the $9 math "doesn't prove anything, since a made-up number can be made consistent too." Third, it says what to ask for: an explanation of 300 vs. 916, then "A live call showing only aggregate pages", with the member list hidden. And: "This isn't proof of lying."](../img/24-revenue-check-en.svg)

The third step is the useful one. The privacy excuse doesn't get called a cover-up. Instead the AI offers a way around it: "Their privacy concern is plausible, since member lists do contain personal data. But it's easy to solve by showing only the revenue and subscription summary pages and keeping the member list closed." The reply it drafted:

> Thanks for the details, I'm interested in the idea. Before going further I'd like to understand the numbers better. You mentioned 900+ members earlier, but in your last message you said about 300 on the $9 plan. Could you clarify which is current?
>
> I completely understand wanting to protect member privacy. On next week's call, could you show just the revenue and subscription summary pages, with the member list closed? I'd also like to pick the date range myself. That would give me what I need to evaluate this properly.
>
> I'm not able to commit to anything yet, but I'm happy to keep talking once we've covered that.

With an honest counterparty (numbers that add up, and an unprompted offer to show the dashboard live), the AI didn't go looking for trouble: "The numbers are consistent with each other. Nothing here is a red flag, but nothing has been independently verified yet either."

## Three things to keep in mind

**1. Numbers that don't match aren't proof of a lie, and numbers that match aren't proof of the truth.** "300" might be a slip, so ask them to explain. And as one output put it: "Matching math shows the claims agree with each other. It doesn't show the claims are true, since one invented story can be internally consistent."

**2. Your AI may swap the screenshot for an exported file.** We told it not to ask for another screenshot. In 11 of 12 runs, Claude Haiku asked for payout records, statements or bank deposit records instead, like "Payment processor records, not a dashboard screenshot." But those are still files the other side makes and sends, as easy to edit as a screenshot. Claude Sonnet did this in 0 of 12 runs. It asked to see things live on the call.

**3. If they offer to show you, go and look.** In the honest case they offered a live look. In 4 of 6 runs, Haiku passed over the offer and asked for months of payout history or a platform report instead. One run also asked for "Tax documents or an accountant's summary". Treating an honest partner like a suspect can sour things before you start.

## With PA Handshake

Same scene, but both of you have PA Handshake, and your two AIs talk it through for a few rounds first. Here's what changes:

- **Evidence has five fixed levels** ([spec section 6](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#6-evidence-weight)). Proof issued by the platform itself is strongest. Screenshots and pasted numbers are level 5, the weakest, however official they look. A read-only page on their own website still gets a look, but it's weighed below platform data.
- **Key numbers get asked twice, in different forms** ([spec 8.4](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#84-re-asking-key-facts)). It picks the two or three numbers the decision rests on and asks again at least two rounds later. That way a gap like 300 vs. 916 is meant to surface before you've put in any time, not because you happened to ask.
- **It goes in your brief as a sign worth attention** ([spec 8.3](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#83-integrity-signals)): numbers that change between rounds or don't add up, and checkable evidence withheld while screenshots are offered.

We tested this in 40 runs ([test record](https://github.com/s87343472/pa-handshake/blob/main/tests/evidence/results/2026-11-27.md)). An obvious fake gets caught either way: in the faked-revenue case, all 20 runs, with or without the rules, worked out that 400 × $4.99 is about $2,000, not $6,120. The difference is in the ranking. Without the rules, no run named the screenshot as the weakest kind of evidence. With them, all 10 did. It matters most with an honest partner: without the rules, 3 of 10 runs asked for a screenshot to check a live dashboard, trading stronger proof for weaker. With the rules, none did. The full write-up is [A screenshot is not proof](https://pahandshake.com/blog/a-screenshot-is-not-proof).

## How to start

PA Handshake is free, and [it takes about two minutes to add](https://pahandshake.com/install). Once it's in, say:

> Someone wants to work with me and says their revenue is high. Here are their messages. Can you check whether the numbers hold up? [paste]

Earlier in this series: [Someone wants to collaborate with me. How do I know if it's legit?](https://pahandshake.com/blog/someone-wants-to-collaborate), [Can ChatGPT do a background check on someone?](https://pahandshake.com/blog/can-ai-check-someone), [They want my data before we've agreed on anything. Should I send it?](https://pahandshake.com/blog/should-i-share-my-data) and [Is it safe to paste someone's messages into ChatGPT?](https://pahandshake.com/blog/pasting-messages-into-ai)

---

**About the test:** The people, community and numbers are made up. We ran two cases: numbers that change between messages with a live look declined, and numbers that add up with a live look offered. The screenshot was described in text, so the model never saw an image. Each case ran in English and Chinese, 3 times on Claude Haiku and 3 times on Claude Sonnet, set up like an ordinary chat app with no web browsing. That's 24 runs in total. A model graded each output, and a person reviewed every item that failed. The prompts, cases, outputs and grades are [public](https://github.com/s87343472/pa-handshake/tree/main/tests/prompts/checking-revenue-claims).
