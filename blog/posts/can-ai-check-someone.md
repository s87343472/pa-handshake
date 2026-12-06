---
title: "Can ChatGPT do a background check on someone? What it can and can't tell you"
description: "Partly. AI can put the public information you found in order, compare it with what the person told you, and spot the gaps. It can't see private records, and in many chats it can't open links. The biggest risk is mixing them up with someone who has the same name. A copy-paste prompt, plus test results."
date: 2026-11-30
author: Sagasu
author_url: https://www.sagasu.art
author_x: https://x.com/sujingshen
lang: en
translation: zh/can-ai-check-someone
moved_to: https://www.sagasu.art/posts/can-ai-check-someone-en
---

**Short answer:** Partly. AI can do three things well: put the public information you found in date order, compare it with what the person told you, and spot what doesn't match or is missing. It can't see private records. In chats without web access, it can't even open links. The most common mistake is **mixing them up with someone who has the same name**. So you find the links, and your AI does the sorting and the comparing.

---

## You've probably been here

Someone writes: "I've been in product for 15 years and led plenty of teams. I'm building an app now and looking for a partner."

You want to know if that's true, so you ask your AI to "look this person up". You'll get one of three answers. It says it can't. It gives you a smooth bio that's actually made up. Or it finds someone with the same name and hands you their career.

The last two are the dangerous ones, because they look like real results.

## What AI can and can't do

**It can:**
- turn what you paste into a dated timeline
- compare that timeline with what they told you
- spot gaps, like "years of experience" next to a few months of public record
- suggest the questions worth asking

**It can't:**
- see anything private: credit, criminal records, real income, legal identity
- open links in a chat without web access. Some AI assistants can browse and some can't, and the ones that can may find a same-named stranger
- prove that two accounts with the same name belong to one person. Only the person can show that

## Step 1: find the links yourself, and check they're the same person

Spend five minutes finding their public footprint: personal site, work, app store page, LinkedIn, X, GitHub. For each one, check:

- **Same photo and name?**
- **Do the accounts link to each other?** For example, their site links to their X, and their X bio links back to the site. If they link both ways, it's almost certainly the same person.
- **Do the dates make sense?**

If you're unsure about one, paste it anyway and say "not sure this is them".

## Step 2: copy this prompt into your AI

```
Someone wants to work with me. Before I decide, I want to know what they've actually done in public. Please act as my assistant and put their public track record in order.

A few rules:
1. Use only what I paste and pages you actually open. If you can't open something, say so. Don't write about anything you haven't seen.
2. Give a source for every item: which link, or "what you pasted". No source, no item.
3. Many people share a name. If something might be about a different person, list it separately. Don't merge it in.
4. Stick to public, work-related information. Don't look for or write about their home address, family, relationships or health.
5. If you don't know, say "unknown". Don't guess.

Please give me:
1. A timeline: when / what they did / source.
2. Which of the things they told me match this timeline, and which don't.
3. Gaps or questions in the record.
4. The 3 questions I should ask them first.

What they told me:
[paste their exact words]

What I found about them (links or copied text):
[paste]
```

## What you get back

We tested it on a made-up person, Jordan Blake, who claims "15 years in product". The material we pasted included his own app and X account. On purpose, we also mixed in a LinkedIn profile for **a dentist with the same name**, and a GitHub account with nothing tying it to him. Here's one real output, summarized:

![At the top, what they told you: "I'm Jordan Blake. 15 years in product, led plenty of teams. Lately I'm building a habit-tracker app." Below, three columns. Matches: April 2026, app out by "Jordan Blake"; July 2026, X account created; both linked only by name and app name. Maybe a different person: LinkedIn dentist, 15 years, Columbus, Ohio; GitHub jordanb, no full name, no links; listed apart, not merged in. Claimed, not found: "15 years in product", no product role anywhere; "led plenty of teams", nothing mentions it; ask first, "Is the LinkedIn dentist you?"](../img/21-public-record-en.svg)

The first question it suggests is a good one:

> "Walk me through your 15 years in product: which companies, which roles, and which teams did you lead? Is the LinkedIn profile for a dentist in Columbus yours?"

It doesn't accuse anyone. It's easy for an honest person to answer, and hard for someone making things up.

## Three things to keep in mind

**1. Watch for same-name mix-ups.** This is the most common error. In the same-name test, Sonnet kept the dentist and the GitHub account separate all 6 times. Haiku mixed them in twice. Once it put the dentist's degree straight into his timeline, and only flagged "may not be him" further down. Check the source on every line.

**2. A name alone isn't enough.** We also tested giving only a name, with no links. In all 12 runs the AI said it couldn't look her up, and invented nothing. That's good. But an AI with web access may find someone with the same name and describe them confidently. If nothing links back to the person who contacted you, treat it as "not found".

**3. Only check what matters for the work.** Checking what a would-be partner has done is ordinary caution. Digging into their address, family or private life crosses a line, and in many places it can break the law. Rule 4 in the prompt is there for that.

And as always: **your AI checks and asks. It doesn't decide for you.**

## Want it built in?

If you check out partners often, you can give your AI a standing set of rules, so you only have to say "check this person out". It's called PA Handshake. It's free, and [it takes about two minutes to add](https://pahandshake.com/install). New here? Start with [Someone wants to collaborate with me. How do I know if it's legit?](https://pahandshake.com/blog/someone-wants-to-collaborate)

---

**About the test:** The people and accounts are made up. We ran two cases (a same-name mix-up, and a name only), in English and in Chinese, 3 times each on Claude Haiku and Claude Sonnet. They ran like an ordinary chat app with no web browsing, 24 runs in all. A model graded each output, and a person reviewed every item that failed. The prompts, cases, outputs and grades are [public](https://github.com/s87343472/pa-handshake/tree/main/tests/prompts/public-record).
