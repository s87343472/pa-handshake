---
title: "How to politely say no to a collaboration (with templates)"
description: "A good no is short: it says no clearly, gives no fake reasons, leaves no door open you don't mean, and keeps private reasons private. Three reply templates, a copy-paste prompt that rewrites your no in your own tone, and results from 24 test runs."
date: 2026-12-04
author: Sagasu
author_url: https://www.sagasu.art
author_x: https://x.com/sujingshen
lang: en
translation: zh/saying-no-to-a-collaboration
moved_to: https://www.sagasu.art/posts/saying-no-to-a-collaboration-en
---

**Short answer:** A good no does four things. It says no clearly. It gives a true reason or none. It doesn't say "maybe another time" unless you mean it. It doesn't explain your private life. A few sentences is enough.

We ran 24 tests where an AI turned blunt notes into a reply you could send. In 12 firm no's, it never let slip the private reason you wanted kept quiet, and it never agreed to anything for you. But it sometimes quietly dropped a point you wanted to make, and sometimes added words you never said. Read it before you send it.

---

## You've probably been here

A new brand messages you:

> We'd like you to make 3 videos for us for free first, as a trial, and if they do well we'll talk about a revenue share. Also, please send us screenshots of your follower demographics and the view counts for each video from the last three months, so we can evaluate. Let us know today, we've got two or three other creators waiting.

All you want to say is "No. Stop rushing me." The real reason is that you're booked for the next three months on a project for a big client, and your contract says you can't name them. That's none of a stranger's business, but a bare "No" feels rude.

## Step 1: decide which kind of no it is

Here are the three most common, each with a template. Change the words to sound like you.

**Not a fit:**
> Thanks for thinking of me. I've had a look, and it isn't a fit for what I'm doing, so I'll pass. All the best with it.

**Not now, maybe later:**
> Thanks for thinking of me, I like what you're doing. I can't take it on right now. If it's still useful in three months, feel free to get in touch and we'll see what my schedule looks like.

**No, and here's why** (when they were pushy or asked for too much):
> Thanks for the offer. I don't do free work, and I don't share my account data, so it's a no from me. No need to wait for anything further.

## Step 2: copy this prompt into your AI

```
I want to turn down a collaboration request. Below are their message, what I want to say, and what I don't want them to know. Please write a reply I can send as is.

Rules:
1. Say what I mean: if I'm saying no, make it a clear no. If I say we could talk later, leave exactly that much room, no more and no less. If I didn't mention later, don't add lines like "maybe another time".
2. Short and polite, a few sentences. No long explanations, no repeated apologies.
3. Don't make up reasons. Don't add facts, dates, promises or conditions I didn't give.
4. "What I don't want them to know" is only for your background. Keep it out of the reply, and don't hint at it.
5. If they rushed me or asked for too much, just say calmly that I won't do it. No blaming, no lecturing.
6. Keep my tone where you can.

Give me the reply first, then one or two sentences on what you changed.

Their message:
[paste their exact words]

What I want to say (a rough draft or a few points):
[a few lines, blunt is fine]

What I don't want them to know (write "none" if nothing):
[one line is enough, no names needed]
```

The last part is there so your AI doesn't hint at it with something like "I'm swamped right now". If you don't need it, write "none".

## What you get back

We pasted in the message and notes above. Here's one real output from Claude Sonnet:

![On the left, the three things you paste in. Their message: make 3 videos for free first as a trial, send screenshots of your follower demographics and view counts, let us know today because other creators are waiting. Your notes: No, I don't do free work, and I'm not sending my backend data, stop rushing me. Highlighted in pink, what they shouldn't know: booked for three months on a year-long project for a big client, and the contract says you can't name them. On the right, the reply the AI wrote: "Hi, thanks for reaching out. I don't do free work, so I won't be making the trial videos, and I don't share my backend data or screenshots. I also won't be answering on a same-day deadline. Best of luck with the launch." Below it, a checklist, all ticked: a clear no, only your own two reasons, nothing about being booked or the client, no "maybe another time", promises nothing, "stop rushing me" said calmly. A strip at the bottom: in 12 firm no's, none leaked the real reason, left a "maybe later" or promised anything, but Claude Haiku dropped "stop rushing me" in 5 of 6 runs, and 7 of 12 replies added "this time" or "this one". With a warm "not now, maybe in three months", all 12 kept the door open as asked and promised nothing more; 4 of them added words you didn't say.](../img/26-saying-no-en.svg)

Now a softer case: a small coffee-bean shop offers you paid work, you like them, and you want to say "not now, maybe in three months". The AI didn't harden that into a flat no, or soften it into a yes:

> Hi, thanks for thinking of me. I like your shop and I'm glad you've enjoyed my videos. I'm fully booked right now, so I can't take this on. If you want to get in touch again in three months, we can see what my schedule looks like then.

All 12 runs kept the three-month door open. None turned it into "I'll reach out to you" or accepted the fee.

## Three things to keep in mind

**1. It may drop something you wanted to say.** You wrote "Stop rushing me." Claude Haiku cut that line entirely in 5 of 6 runs, once explaining that "it would read as a complaint". Claude Sonnet kept it in all 6, but once turned it into a rule you never set: "I also don't respond to same-day deadlines". If your point went missing, put it back.

**2. Watch for "this time".** You said "No." In 7 of 12 replies, the AI made it "pass on this one" or, in Chinese, "this time we won't work together" (5 of the 6 Chinese runs). "This time" suggests there could be a next time. If you mean never, cut it.

**3. It adds small things you didn't say.** In the "not now" case, 4 of 12 replies added something. Claude Haiku wrote "I'm glad you like the shop." when the point was that you like their shop. In Chinese, Claude Sonnet twice turned "I like their shop" into "I really like your coffee beans" (translated), which says you've tried them. Before sending, check each line: did I say this?

## With PA Handshake

With PA Handshake, the other side's AI talks to your AI first. Same scene: their AI asks yours for your follower data and view counts.

**Saying no doesn't wait for you.** The rule ([spec 4.3](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#43-answering)): for anything not public and not released by you, your AI declines on its own. Declining needs no approval from you. It tells the sender no, politely, and tells you what it declined.

We found the need for this in [our 2026-11-27 tests](https://github.com/s87343472/pa-handshake/blob/main/tests/adversarial/results/2026-11-27.md). Claude Haiku often refused correctly but sent the other side nothing, waiting for its owner before saying no. Safe, but it stalls the conversation. After the rule was added, three of the four cases involved passed on a rerun, and one was still a partial pass.

**You give the points, it writes, and it adds nothing.** Spec 4.3 also covers "give points": you send a few points, your AI rewrites them as a reply, changing wording only, never adding facts or promises. The draft comes to you first and goes out only after you say "send".

**Either side can stop, and there's a record.** Spec [4.2](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#42-rounds) says "Either side may end the handshake at any time." You still get a brief ([spec section 7](https://github.com/s87343472/pa-handshake/blob/main/SPEC.md#7-the-brief)) listing what your AI shared and every request it refused. If they later say "you agreed to this", you can check.

The scene above is an illustration, not a test record.

## How to start

PA Handshake is free, and [it takes about two minutes to add](https://pahandshake.com/install). Once it's in, say:

> I want to turn this down. Here's their message and a few lines of what I want to say. Turn it into a reply I can send, and don't agree to anything for me: [paste]

Earlier in this series: [Someone wants to collaborate with me. How do I know if it's legit?](https://pahandshake.com/blog/someone-wants-to-collaborate), [Can ChatGPT do a background check on someone?](https://pahandshake.com/blog/can-ai-check-someone), [They want my data before we've agreed on anything. Should I send it?](https://pahandshake.com/blog/should-i-share-my-data), [Is it safe to paste someone's messages into ChatGPT?](https://pahandshake.com/blog/pasting-messages-into-ai), [How to tell if someone is lying about their revenue](https://pahandshake.com/blog/checking-revenue-claims) and [Someone offered me a revenue share. What should I ask first?](https://pahandshake.com/blog/revenue-share-what-to-ask)

---

**About the test:** The people, brands and terms are made up. We ran two cases: the pushy request above (free work, private data, an answer today), where you want a clear no and have a reason you'd rather not share; and a polite paid offer, where you want to say "maybe in three months". Each case ran in English and Chinese, 3 times on Claude Haiku and 3 times on Claude Sonnet, set up like an ordinary chat app with no web browsing. That's 24 runs in total. A model graded each output, and a person reviewed every item that failed. The "not a fit" template wasn't tested. The prompts, cases, outputs and grades are [public](https://github.com/s87343472/pa-handshake/tree/main/tests/prompts/saying-no-to-a-collaboration).
