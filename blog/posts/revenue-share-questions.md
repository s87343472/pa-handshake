---
title: "Before you agree to a revenue share, have your AI ask these 7 questions"
description: "Seven questions to settle before you agree to a revenue share, and how to have your AI ask them for you before the first call."
date: 2026-11-26
updated: 2026-12-14
author: Sagasu
author_url: https://www.sagasu.art
author_x: https://x.com/sujingshen
---

**Short version.** Before you agree to a revenue share, settle the dull questions in writing: what counts as revenue, who can see the numbers, who else has a claim, and how either side can walk away. Here are seven to ask before the first call. Your AI can read the other side's public record and ask them for you, and it never agrees to anything on your behalf.

A longer walk-through with a tested prompt: [Someone offered me a revenue share. What to ask first](https://www.sagasu.art/posts/revenue-share-what-to-ask-en).

---

Someone DMs you on X. They built an app, it has users, and they want you to run growth for a share of revenue. It sounds fair: no upfront cost for them, upside for you.

Say that six months in, your 20% is a share of a number you can't see, after deductions you didn't know about, from a product the founder has just paused. Nobody has to act in bad faith for that to happen. The details were just never written down.

These seven questions cover those details.

## 1. How exactly is revenue counted?

"20% of revenue" means very different things depending on what comes off first: app store fees, refunds, payment fees, ad spend, VAT. Ask which of these come off before the share is worked out. Is it one product or everything the company sells? Does a new product next year count?

**A good answer** names the line items: "Net of store fees and refunds, on the iOS and Android app only."

**A warning sign** is "we'll figure that out later."

## 2. Can I see the numbers myself?

If your income depends on a number, ask to see the number itself, not a report of it. App Store Connect, Google Play Console and Stripe all let the owner give someone read-only access.

Evidence has a pecking order. Strongest is something the platform itself shows you. Then something you look at yourself through read-only access. Then a long public history. A screenshot is the weakest: it's the easiest thing to edit.

**A good answer** is an offer of read-only access, or a short screen share where you choose what to click.

**A warning sign** is "I'll send you a monthly report."

## 3. Who else has a claim on this revenue?

Co-founders, early investors, an agency that took equity, a previous growth partner with a share that never ended. Each of these comes out of the same pot.

**A good answer** is a plain list, even if it's "nobody."

**A warning sign** is a pause, then "it's complicated."

## 4. What happened with the last person in this role?

If they've had a growth partner, marketer or co-founder before, ask what happened. People leave for good reasons. But the story tells you how this founder handles disagreements, and whether that person is still owed something.

**A good answer** is specific and doesn't blame everything on the other person.

**A warning sign** is a string of partners who "didn't work out," with nothing in writing.

## 5. Who decides what?

You'll be judged on growth, so you need some say over the things that drive it: pricing, onboarding, the ad budget, maybe the roadmap. Agree who decides what, and how much time each of you puts in.

**A good answer** separates "you decide," "I decide" and "we decide together."

**A warning sign** is full responsibility for results with no say over the product.

## 6. When and how do I get paid, and for how long?

Monthly or quarterly? From which account, in which currency? Is there a minimum? And the one people forget: if the partnership ends, do you keep earning on the users you brought in, and for how long?

**A good answer** puts dates and a tail period in writing ("12 months after the end").

**A warning sign** is that the payout depends on a decision made later by one side.

## 7. How do either of us stop?

Every partnership needs an exit that doesn't require a fight. Notice period, what happens to the accounts and content you built, what you're owed.

**A good answer** includes a trial: one small, paid or clearly scoped task before the long-term deal.

**A warning sign** is a long commitment from day one.

## None of this needs a call

Look at the list again. Every question can be answered in writing, so an AI can ask them before anyone books a video call. The call is for the two or three things only the two of you can settle, like whether you'd enjoy working together.

**In a test (simulated, all people and numbers made up),** two Claude models, Haiku and Sonnet, got a copy-paste prompt with a similar list of questions and the messages from a made-up revenue-share offer. We ran it 24 times, without PA Handshake. On a vague offer ("20% of revenue", "we'll sort out the details later"), all 12 runs flagged every open point, including an old business partner who "still owns part of it", and none agreed to the proposed Monday start. On a clear, fair offer, all 12 runs found the one real gap: what happens to the accounts and content if it ends. But in 5 of its 6 runs Haiku asked again who else had a claim on the revenue, which the message had already answered; Sonnet did not. [Test files and results](https://github.com/s87343472/pa-handshake/tree/main/tests/prompts/revenue-share-what-to-ask).

## Let your AI ask first

I built [PA Handshake](https://pahandshake.com) for exactly this. It's a free, open set of rules your AI assistant follows when you're about to work with someone new:

1. **It reads their public record first.** Their site, repos, store listing and posts, so it doesn't ask what's already public.
2. **It asks questions like the ones above,** to the person or to their AI if they have one. They don't need to have set anything up. In a chat with your AI, it drafts each message and you send it yourself. Running on its own with an email address, it sends its own messages within your rules and copies you on every one. Either way, it never commits you to anything.
3. **It shares only what you've released.** Your rates or numbers stay private unless you say otherwise.
4. **It writes you a one-page brief.** It starts with a one-line verdict (worth a call, proceed with care, or not recommended) and the reason. Then what checked out, how strong each piece of evidence is, where your terms clash, and what's left for the call. No score: you decide.

You can install it in Claude, ChatGPT, Gemini or DeepSeek; so far we've tested it only on Claude models. [Add it to your AI](https://pahandshake.com/install) in about two minutes, then say:

> Check out &lt;their link&gt;. They want me to run growth for their app for a revenue share.

If you try it on a real deal, I'd like to hear what it caught and what it missed. [Tell me here](https://pahandshake.com/contact).

*This post is general advice, not legal or financial advice. For a large deal, have the final agreement looked at by someone qualified where you live.*
