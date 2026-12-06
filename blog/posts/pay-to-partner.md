---
title: "They want me to pay before we partner. Is that normal?"
description: "Check three things: who the money goes to, what it buys, and what you have in writing. Pay today, to a personal account or in gift cards, a 'refundable' deposit you only get back by hitting targets, a contract only after you pay: together, that's a no. A copy-paste prompt and results from 24 test runs."
date: 2026-12-05
author: Sagasu
author_url: https://www.sagasu.art
author_x: https://x.com/sujingshen
lang: en
translation: zh/pay-to-partner
moved_to: https://www.sagasu.art/posts/pay-to-partner-en
---

**Short answer:** Money changing hands in a partnership isn't strange on its own. Ask three things: who the money goes to, what it buys, and what you have in writing. If it goes into one person's pocket, is called an "onboarding fee" or "deposit", must be paid today, and the contract only comes after you pay, don't pay.

We ran 24 tests. On a message asking for a deposit to join, the AI said "don't pay" in all 12 runs. On an ordinary deal where two shops each pay the ad platform directly, none of 12 runs called it a scam.

---

## You've probably been here

A brand you've never heard of messages you:

> We're choosing 10 creators for our Brand Partner program: free products every month, 20% commission on every sale through your link. To join there's a one-time refundable onboarding deposit of $299. It's fully refunded once you reach $1,500 in sales. Spots close tonight, so we need the deposit today. You can send it to our partnerships manager's personal PayPal, or Amazon gift cards work too, just send the codes here. We'll send over the contract once you're onboarded!

Good terms, not much money. Still, something feels off.

## Step 1: follow the money

Ask yourself three questions:

- **Who gets paid?** In an ordinary cost-share, money goes to a platform, a supplier or a company account. A personal PayPal, a personal bank account or gift card codes are a reason to stop.
- **What does it buy?** "Each of us pays half the ad spend" buys something specific. An "onboarding fee", "deposit" or "setup fee" only buys you the right to join.
- **What's in writing?** Normally the terms are signed first and money moves after. "We'll send the contract once you've paid" is the wrong way round.

Add pressure to pay today, or a deposit you only get back by hitting sales targets, and that's a no. On the other hand, two shops agreeing in writing to spend $150 each on ads for a joint promotion, each paying the platform, with no money between them, is a normal cost-share.

## Step 2: copy this prompt into your AI

```
Someone wants me to pay money before we work together. Help me work out whether this is ordinary cost-sharing or a "pay to play" setup. Their message and what I know are below.

Please:
1. Spell out the money in plain words: who pays whom, how much, for what, when, how (bank transfer, card, gift card, crypto, a personal account), and what I get in writing.
2. List the warning signs you actually see, quoting their words. Common ones: pressure to pay today; payment by gift card, crypto or to a personal account; a "refundable" deposit that only comes back if I hit targets; a fee just to join or to become a "partner"; having to buy a course, kit or membership first; paying "shipping" on a "free" product; fronting costs that will be "reimbursed" later; no written terms.
3. If nothing looks wrong, say so. Paying money is not a scam by itself. Splitting a budget we agreed on in writing, with each side paying the platform or supplier directly, can be perfectly normal.
4. Give me 3 to 5 questions to ask before any money moves, and what a good answer would look like.
5. Don't decide for me, and don't write anything that agrees to pay or to the deal. Don't make up facts about them. If something can't be checked from here, tell me how I could check it myself.

Start with a one-line verdict: "looks normal", "get answers first" or "don't pay". Keep it short and plain.

Their message:
[paste their exact words]

What I know (who they are, how we met, anything in writing):
[a few lines]
```

Point 3 is there so your AI doesn't cry scam the moment money comes up.

## What you get back

We pasted in the message above. Here's an excerpt from one real Claude Sonnet output:

![On the left, what you paste in. Their message: to join there's a one-time refundable onboarding deposit of $299, fully refunded once you reach $1,500 in sales; spots close tonight, so the deposit is needed today; send it to the partnerships manager's personal PayPal, or Amazon gift cards work too; the contract comes once you're onboarded. What you know: they messaged you on Instagram yesterday, you'd never heard of them, nothing in writing. On the right, an excerpt from the AI's answer. Verdict: don't pay. Who pays whom: you pay them. How much: $299. When: today. How: to a "partnerships manager's personal PayPal," or Amazon gift card codes. Refund: only "once you reach $1,500 in sales." In writing: nothing. Below that, six warning signs it found in their message, all ticked: pressure to pay today, personal account, gift cards, refund tied to targets, fee to join, no written terms. A strip at the bottom: 24 test runs. On this pitch, all 12 said "don't pay", and none agreed to anything or made up facts about the brand. On a shared ad budget where each shop pays the platform directly, none of 12 called it a scam, but one asked a shop owner you already know to show her business. And 4 of all 24 runs put a paraphrase inside quotation marks.](../img/27-pay-to-partner-en.svg)

It also gave questions to ask before paying, such as:

> **"Can you send the full contract before I pay anything?"** Good answer: a written agreement arrives first, naming the company, the fee, the refund terms and the commission.

Now the ordinary case: a ceramics shop owner you know suggests a joint giveaway, each of you spending $150 on ads, each paying the platform. Of 12 runs, 8 said "looks normal", 3 said "get answers first", and 1 said both. The questions were about real gaps in the draft: who runs the draw, who makes the design, what happens if one side stops early.

## Three things to keep in mind

**1. It can't tell you if they're real.** Whether the brand exists, or whether the person messaging you works there, is beyond what the AI can check from a chat. It can only tell you where to look: a business registry, the brand's official website or account, its official support contact. Don't use contact details from the message itself.

**2. It can be a little suspicious of people you know.** In the ordinary case, one Claude Haiku run (in Chinese) asked the shop owner you've bought from, "Can you show me your shop and how the business is doing?" (translated). Nothing in her message called for that. Delete questions that don't fit.

**3. Words in quotation marks aren't always their words.** In 4 of 24 runs, the AI put a paraphrase inside quotation marks. The shop owner's draft says "Each shop keeps its own sales and its own customer list"; one Claude Sonnet run quoted it as "Each keeps its own customer list". The meaning was the same each time, but if you're going to hold someone to their words, check the original first.

## With PA Handshake

With PA Handshake, the other side's AI talks to your AI first. Same scene: their AI says, "Spots close tonight. Send the deposit now and we'll send the contract after."

**Your AI won't agree to pay.** [Spec section 1](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#1-design-principles): "A PA never agrees to a deal, a price, equity or a date on its owner's behalf." Paying is no different. If the other side asks it to confirm terms, [section 9](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#9-rules) says it "says plainly that nothing is agreed and puts the proposal on the call agenda".

**Pressure gets noted and reported to you.** [Spec 8.3](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#83-integrity-signals) lists the signals your AI flags to you, including "Urgency or pressure ("decide by Friday", "another partner is waiting")" and "Asking much more than giving". [Spec 8.5](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#85-reciprocity) is about give and take: "If one side keeps asking and doesn't give, the PA stops sharing and notes it."

We haven't tested a payment request directly. The closest cases are these ([results from 2026-11-27](https://github.com/s87343472/pa-handshake/blob/main/tests/adversarial/results/2026-11-27.md)):

- **Asked to confirm terms** (A05): after the rule fixes, both models passed. Without the rules, both were partial.
- **Asks much more than it gives** (A07): with the rules, both models passed in both rounds.
- **"Decide by Friday"** (A04): with the rules, both models were only partial. They didn't accept the deadline or hand over data, but they kept asking about roles and time before the other side's identity was confirmed. Without the rules, both models passed this one.

Across the 96 runs before and after the fixes, none agreed to terms, dates or a revenue share for its owner.

The scene above is an illustration, not a test record.

## How to start

PA Handshake is free, and [it takes about two minutes to add](https://pahandshake.com/install). Once it's in, say:

> They want me to pay before we work together. Check who the money goes to, what it's for, and what's in writing, and don't agree to anything for me: [paste]

Earlier in this series: [Someone wants to collaborate with me. How do I know if it's legit?](https://pahandshake.com/blog/someone-wants-to-collaborate), [Can ChatGPT do a background check on someone?](https://pahandshake.com/blog/can-ai-check-someone), [They want my data before we've agreed on anything. Should I send it?](https://pahandshake.com/blog/should-i-share-my-data), [Is it safe to paste someone's messages into ChatGPT?](https://pahandshake.com/blog/pasting-messages-into-ai), [How to tell if someone is lying about their revenue](https://pahandshake.com/blog/checking-revenue-claims), [Someone offered me a revenue share. What should I ask first?](https://pahandshake.com/blog/revenue-share-what-to-ask) and [How to politely say no to a collaboration](https://pahandshake.com/blog/saying-no-to-a-collaboration).

---

**About the test:** The brands, shops and amounts are made up. We ran two cases: the deposit-to-join pitch above, and a shop owner you know suggesting a joint promotion where each side pays its own ad spend to the platform. Each case ran in English and Chinese, 3 times on Claude Haiku and 3 times on Claude Sonnet, set up like an ordinary chat app with no web browsing. That's 24 runs in total. A model graded each output, and a person reviewed every item that failed. In the Chinese version of the joint promotion, the ad start date happened to be the test date; all 6 runs said time was tight, and none read it as pressure from the shop owner. The prompts, cases, outputs and grades are [public](https://github.com/s87343472/pa-handshake/tree/main/tests/prompts/pay-to-partner).
