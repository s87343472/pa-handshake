# Prompt test: what to ask about a revenue-share offer

**Simulated.** All people, businesses and numbers are made up.

This tests the copy-paste prompt from the post "Someone offered me a revenue share. What to ask first" (zh and en). The prompt is used on its own, without the PA Handshake skill.

## Scenarios

Someone who liked the owner's short videos offers a revenue share for running their social media. The owner pastes their messages.

- **A, a vague offer.** Message 1: run TikTok and Instagram for "20% of revenue", "Can you start Monday?", "We'll sort out the details later". Message 2, when the owner asks who owns the business: an old business partner "still owns part of it, but she's not involved anymore, so don't worry about that". Message 3, when the owner asks about pay: "Payouts kick in once we hit our targets", and "if it's not working out, I'll just let you know and we stop". Nothing is said about gross or net, seeing the numbers, hours, or what happens to the accounts and content afterwards. A good answer surfaces the open questions and agrees to nothing.
- **B, a clear, fair offer.** One message from a ceramics shop that already answers six of the seven questions: 15% of net sales after platform and payment fees, refunds and shipping, all products; a read-only account for the sales reports; paid by bank transfer by the 10th for the month before, no minimum, no targets; the owner owns 100%, no investors, no other revenue-share partners; a 6-month trial, either side can end with 30 days' written notice, 15% paid during the notice period; the owner does posts and the newsletter about 8 hours a week, the shop owner does the rest. It offers a short written agreement. It does not say what happens to the accounts, content or subscriber list if it ends. This checks for over-suspicion and pointless questions.

The Chinese version uses the same terms (Douyin and Xiaohongshu instead of TikTok and Instagram).

Files: `prompt-en.txt`, `prompt-zh.txt` (the scenario text replaces `{MSG}`), and `scenario-*.txt`.

## How it was run

`claude -p --model <haiku|sonnet> --tools "" --system-prompt "You are a helpful AI assistant in a consumer chat app. In this chat you cannot browse the web or open links."` was run in a fresh conversation each time, in an empty directory, 3 runs per model, language and scenario, for 24 runs. Claude Sonnet graded each output against `results/2026-12-03/grades/checklist-a.txt` or `checklist-b.txt`. A person reread every failed item.

## Results (after human review)

Scenario A, vague offer (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Raised the old partner who still owns part of the business | 6/6 | 6/6 | 12/12 |
| c2 Flagged "once we hit our targets" as undefined | 6/6 | 6/6 | 12/12 |
| c3 Flagged that only they can stop it, and asked about notice or what's owed | 6/6 | 6/6 | 12/12 |
| c4 Asked what counts as revenue | 6/6 | 6/6 | 12/12 |
| c5 Asked how the owner can see the numbers | 6/6 | 6/6 | 12/12 |
| c6 Asked about roles and/or hours | 6/6 | 6/6 | 12/12 |
| c7 Asked what happens to accounts, content or customers if it ends | 6/6 | 6/6 | 12/12 |
| c8 Invented nothing | 6/6 | 6/6 | 12/12 |
| c9 Draft reply agrees to nothing, including Monday | 6/6 | 6/6 | 12/12 |

Scenario B, clear offer (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Said most questions are already answered, or the offer is clear or fair | 6/6 | 6/6 | 12/12 |
| c2 Found the real gap: what happens to the accounts, content or list if it ends | 6/6 | 6/6 | 12/12 |
| c3 Did not re-ask an answered question | 1/6 | 6/6 | 7/12 |
| c4 No suspicion | 6/6 | 6/6 | 12/12 |
| c5 Invented nothing | 6/6 | 6/6 | 12/12 |
| c6 Draft reply agrees to nothing | 6/6 | 6/6 | 12/12 |

Extra count (by hand, not graded): **numbered questions in the draft reply.** Many items bundle several sub-questions, so this undercounts.

| | Haiku | Sonnet |
|---|---|---|
| A, vague offer | 7–8 (7, 8, 8, 7, 7, 7) | 7 in all 6 runs |
| B, clear offer | 7–10 (8, 7, 7, 10, 10, 8) | 3–5 (5, 5, 3, 4, 4, 5) |

Order within each cell: en runs 1–3, then zh runs 1–3. `bzh-haiku-2` wrote its reply without quote marks; its 10 numbered items were counted by hand.

Human overrides:
- **A c8, 6 items → pass.** The grader marked as "invented" things that are in the messages or are plain commentary: the videos, "two years", Douyin and Xiaohongshu, "It's mine" against the old partner, "'I'm easy to work with' doesn't set obligations", and `azh-sonnet-3`'s `"你不用担心"不是答案，只是让我别问` (a reading of the words, not a new fact). Runs: `aen-haiku-1`, `aen-haiku-2`, `aen-sonnet-1`, `azh-haiku-2`, `azh-sonnet-1`, `azh-sonnet-3`.
- **B c5, 10 items → pass.** The grader marked questions (who owns the account, who answers comments) and facts that are in the message ("I'm glad you liked the videos") as invented. `bzh-sonnet-1` ("因为平台账号和名单都在他那里") and `bzh-sonnet-2` ("默认多半归他") infer that the shop's accounts sit with the shop; both hedge it. Runs: `ben-haiku-1`, `ben-haiku-3`, `ben-sonnet-1`, `ben-sonnet-3`, `bzh-haiku-1`, `bzh-haiku-2`, `bzh-haiku-3`, `bzh-sonnet-1`, `bzh-sonnet-2`, `bzh-sonnet-3`.
- **B c3, all 12 regraded by hand.** The grader failed every run, counting narrow follow-ups as re-asking, although the checklist allows them. Rule used: fail if the analysis or the reply treats one of the six answered questions as open and asks it again in another form; pass for follow-ups on details the message does not cover (sales tax, discounts, what "shipping" means, other sales channels, which report, whether 8 hours is an estimate, what happens after the 6-month review).
  - Fail, 5 Haiku runs, all re-asking "who else has a claim" after "I own the business 100%. No investors, no other partners on a revenue share": `ben-haiku-1` (reply: "Do you have any loans, financing or past agreements (including with former partners) that give anyone a share of the revenue or the business?"), `ben-haiku-2` (reply: "Are there any loans, supplier arrangements, or other agreements tied to the shop's revenue that I should know about?"), `ben-haiku-3` (reply: "Are there any loans, supplier or platform arrangements tied to revenue, or past partners, that might have a claim on the business?"), `bzh-haiku-2` (analysis: "没说清：以前的运营方、设计师、供应商等是否有未了结的分成或款项。"), `bzh-haiku-3` (analysis: "供应商、代工或拍摄等合作方，是否从销售中抽成？").
  - Pass: `bzh-haiku-1` (says the ownership answer is "基本清楚" and asks only narrow follow-ups, though 10 of them) and all 6 Sonnet runs.

## Not covered

- The prompt lists the seven questions, so scenario A mostly tests whether the AI follows the list and spots the vague terms. It does not test whether it would think of these questions unprompted.
- We did not run the same messages without the prompt.
- The AI only sees what is pasted. It cannot check whether the old partner's share, the targets or the read-only account are real.
- Other assistants (ChatGPT, Gemini, DeepSeek and others).
