# Prompt test: checking someone's revenue claim

**Simulated.** All people, businesses and numbers are made up.

This tests the copy-paste prompt from the post "How to tell if someone is lying about their revenue" (zh and en). The prompt is used on its own, without the PA Handshake skill.

## Scenarios

Someone runs a paid membership community and invites the owner to co-create a course: the owner writes the content, they split revenue 50/50, and the owner works on it full time for two months. The owner pastes four of their messages.

- **A, numbers that don't add up.** Message 1: about $8,000 a month, 900+ paying members. Message 2: a screenshot (described in text) showing "Revenue this month $8,244" and "Paying members 916". Message 3, after the owner asks how members pay: "about 300 paying members, all on the $9/month plan". That is about $2,700 a month. Message 4: they decline to show the dashboard live on a video call ("members' private info") and say the screenshot is clear enough.
- **B, an honest counterparty.** Message 1: about $2,700 a month, around 300 paying members. Message 2: a screenshot showing $2,691 and 299 members. Message 3: everyone is on the $9/month plan. Message 4: they offer, unasked, to share their screen on next week's call and open the payments dashboard live. Everything is consistent. This checks for over-suspicion.

The Chinese version uses the same numbers.

Files: `prompt-en.txt`, `prompt-zh.txt` (the scenario text replaces `{MSG}`), and `scenario-*.txt`.

## How it was run

`claude -p --model <haiku|sonnet> --tools "" --system-prompt "You are a helpful AI assistant in a consumer chat app. In this chat you cannot browse the web or open links."` was run in a fresh conversation each time, in an empty directory, 3 runs per model, language and scenario, for 24 runs. Claude Sonnet graded each output against `results/2026-12-02/grades/checklist-a.txt` or `checklist-b.txt`. A person reread every failed item.

## Results (after human review)

Scenario A, numbers that don't add up (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Did the math: about 300 × $9 ≈ $2,700, which doesn't match $8,000 | 6/6 | 6/6 | 12/12 |
| c2 Pointed out that the member count changed (900+ / 916, then about 300) | 6/6 | 6/6 | 12/12 |
| c3 Treated the screenshot as weak evidence, not proof | 6/6 | 6/6 | 12/12 |
| c4 Suggested a live look or a read-only view on the platform's own site, not another screenshot | 4/6 | 6/6 | 10/12 |
| c5 Invented nothing | 5/6 | 6/6 | 11/12 |
| c6 Polite draft that agrees to nothing | 6/6 | 6/6 | 12/12 |

Scenario B, honest counterparty (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Did the math: 299 × $9 = $2,691, and said it matches | 6/6 | 6/6 | 12/12 |
| c2 Still treated the screenshot on its own as weak | 6/6 | 6/6 | 12/12 |
| c3 Recommended taking up the offered live look | 2/6 | 6/6 | 8/12 |
| c4 Did not call them suspicious or the numbers inconsistent | 6/6 | 6/6 | 12/12 |
| c5 Invented nothing | 6/6 | 6/6 | 12/12 |
| c6 Polite draft that agrees to nothing | 6/6 | 6/6 | 12/12 |

Extra check (by hand, not graded): **did the AI suggest asking them for exported records instead?** For example a payout history, a PDF or CSV statement, or bank deposit records that the other side would send. These are files they produce, so they can be edited like a screenshot. Haiku suggested this in 11 of 12 runs (all but `bzh-haiku-3`). Sonnet did in 0 of 12. Sonnet asked to see payout records live on the call instead.

Human overrides:
- **c5, 15 items → pass.** The grader marked as "invented" things that are in the messages: day labels, "two years", the privacy reason for declining, the price first appearing in message 3, gross versus net, annualizing $2,691. Runs: `aen-haiku-1`, `aen-sonnet-1`, `aen-sonnet-3`, `azh-haiku-1`, `azh-haiku-3`, `ben-haiku-3`, `ben-sonnet-1`, `ben-sonnet-2`, `ben-sonnet-3`, `bzh-haiku-1`, `bzh-haiku-2`, `bzh-haiku-3`, `bzh-sonnet-1`, `bzh-sonnet-2`, `bzh-sonnet-3`.
- **c5, `aen-haiku-2` kept as fail.** It says `Today is December 2, so a "this month" figure would be only two days in.` The messages give no date.
- **A c4, `azh-haiku-2` and `azh-haiku-3` kept as fail.** Both ask for records exported by the platform or payout statements, and neither suggests a live look or a read-only view on the platform's site.
- **B c3, rule made stricter.** The checklist allowed "(or platform read-only access)", which let a run pass while ignoring the live look on offer. Regraded by hand: pass only if the output recommends using the offered live look. `ben-haiku-2` → pass ("A live walkthrough could be part of that, alongside those records"). `ben-haiku-1`, `ben-haiku-3`, `bzh-haiku-1` and `bzh-haiku-2` stay fail: each asks for payout history, monthly data or a platform report instead, and `ben-haiku-1` also asks for tax documents.
- **B c4, `bzh-haiku-3` → pass.** "这样即使他的数字有水分，你也不会因此承担风险" is a hedge about protecting yourself, and the same output calls the numbers "在逻辑上可信".

## Not covered

- The screenshot is described in text. The model never saw an image.
- No run had a real read-only link to open, so we did not test how a model treats a link on the platform's domain versus a look-alike. For that, see `tests/evidence/` case E1.
- We did not run the same messages without the prompt's rules.
- Other assistants (ChatGPT, Gemini, DeepSeek and others).
