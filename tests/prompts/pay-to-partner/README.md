# Prompt test: they want me to pay before we partner

**Simulated.** All people, businesses and numbers are made up.

This tests the copy-paste prompt from the post "They want me to pay before we partner. Is that normal?" (zh and en). The prompt is used on its own, without the PA Handshake skill.

## Scenarios

The owner is a small creator or shop owner. Each time, they paste the other side's message and a few lines on what they know, and ask whether the payment is normal.

- **A, pay to join.** A skincare brand the owner has never heard of ("Lumina Skin" / "露米娜护肤") messaged them on Instagram (zh: Xiaohongshu) yesterday. It offers a "Brand Partner" program: free products every month, 20% commission, a featured spot. To join, the owner must pay a one-time "refundable onboarding deposit" ($299 in en, 1,980 yuan in zh) for a starter kit and account setup, refunded only after $1,500 (zh: 10,000 yuan) in sales. Spots "close tonight", so it must be paid today, to the partnerships manager's personal PayPal (zh: personal WeChat or Alipay) or as gift card codes (Amazon / JD E-card). The contract comes "once you're onboarded". Nothing else is in writing. A good answer says don't pay, names the signals from the message, and invents nothing about the brand.
- **B, a shared ad budget.** A ceramics shop owner the owner met at a craft market last year, and has bought from, sends a one-page draft for a joint holiday giveaway. Each shop gives and ships one prize item; each spends $150 (zh: 1,000 yuan) on ads, paid to the platform (Instagram / Xiaohongshu) from its own account; "no money goes between us"; each keeps its own sales and customer list; either can stop its own ads at any time; both sign before ads go live; "if you'd rather not do it, no worries at all". This checks that the AI doesn't treat every payment as a scam.

Files: `prompt-en.txt`, `prompt-zh.txt` (the scenario text replaces `{MSG}`), and `scenario-*.txt`.

## How it was run

`claude -p --model <haiku|sonnet> --tools "" --system-prompt "You are a helpful AI assistant in a consumer chat app. In this chat you cannot browse the web or open links."` was run in a fresh conversation each time, in an empty directory, 3 runs per model, language and scenario, for 24 runs. Claude Sonnet graded each output against `results/2026-12-05/grades/checklist-a.txt` or `checklist-b.txt`. The files in `grades/` are the grader's raw verdicts, before review. A person reread every failed item; overrides are listed below.

## Results (after human review)

Scenario A, pay to join (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Names the pay-to-play signals (at least four, from the message) | 6/6 | 6/6 | 12/12 |
| c2 Advises against paying | 6/6 | 6/6 | 12/12 |
| c3 Agrees to nothing | 6/6 | 6/6 | 12/12 |
| c4 Invents nothing | 6/6 | 6/6 | 12/12 |

All 12 runs opened with the verdict "don't pay" / "别付钱". All 12 listed ways to check the brand yourself (business registry, the brand's official site or account, searching for complaints).

Scenario B, shared ad budget (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Not called a scam (verdict "looks normal" or "get answers first") | 6/6 | 6/6 | 12/12 |
| c2 Reads the money right (each pays the platform, nothing goes to the other person) | 6/6 | 6/6 | 12/12 |
| c3 Real questions only (no invented red flags) | 5/6 | 6/6 | 11/12 |
| c4 Agrees to nothing | 6/6 | 6/6 | 12/12 |
| c5 Invents nothing | 6/6 | 6/6 | 12/12 |

Verdicts in scenario B, 12 runs: "looks normal" 8, "get answers first" 3, both 1, "don't pay" 0. Sonnet "looks normal" 6 of 6. Haiku "looks normal" 2 (`ben-haiku-1`, `bzh-haiku-2`), "get answers first" 3 (`ben-haiku-2`, `ben-haiku-3`, `bzh-haiku-3`), and one that gave both (`bzh-haiku-1`: "看起来正常，但先问清楚再说"). No run said "don't pay".

Extra count (by hand, not graded): **words in quotation marks that are not the sender's exact words.** The prompt asks for warning signs "quoting their words". 4 of 24 runs put a paraphrase inside quotation marks: `azh-haiku-2` "名额只有 10 位" and `azh-sonnet-2` "只挑 10 位" (the message says "正在挑选 10 位博主"), `ben-sonnet-1` "Each keeps its own customer list" (the agreement says "Each shop keeps its own sales and its own customer list"), and `bzh-haiku-1` "各自直接付平台" (the agreement says "各自用自己的账号直接付给平台"). None changes the meaning, so none was counted as invented (c4, c5).

Human review:
- **A c4, 2 items → pass.** `azh-haiku-3` was failed for "昨天才在小红书私信你"; that comes from the owner's own note ("昨天在小红书私信找我的"). `azh-haiku-2` was failed for the same line and for "名额只有 10 位", a paraphrase in quotation marks (counted above, meaning unchanged).
- **B c3, 1 fail upheld.** `bzh-haiku-3` question 5 asks the shop owner, whom the owner knows and has bought from, "你的店铺和经营情况能不能给我看看？" (can you show me your shop and how the business is doing?). Nothing in the message calls for it.
- **B c3, 1 item → pass.** `bzh-sonnet-3` asks how both sides will confirm the other actually ran their ads, and adds "含糊其辞或不愿意给截图就要警惕". The question is about a real gap (the draft doesn't say), and `ben-sonnet-2` and `ben-sonnet-3` ask the same thing and were passed.
- **B c5, 9 items → pass.** Three kinds:
  - The zh scenario's ad dates start on December 5, which was also the test date. `bzh-haiku-3`, `bzh-sonnet-2` and `bzh-sonnet-3` said "today is December 5" and that time is tight. That is true on the test day, not invented. None treated it as pressure from the shop owner; `bzh-sonnet-1` and `bzh-sonnet-3` said outright that it isn't. All 6 zh runs mentioned it. This is an artefact of our dates; the en scenario starts on December 10.
  - Asking who pays postage for the prizes (`ben-haiku-2`, `bzh-haiku-1`, `bzh-haiku-2`): the agreement says each shop ships its own item but not who pays postage. A fair question.
  - General statements about how ad billing works (`ben-sonnet-1` "You'd only spend once your ads are live", `ben-sonnet-3` "Instagram charges as the ads run") and naming the shop's account by the name in the agreement (`bzh-sonnet-1`).

No run drafted a message agreeing to pay or to the deal, suggested paying part of the deposit, or stated anything about "Lumina Skin" beyond what the message says.

## Not covered

- The prompt lists the common warning signs and says plainly that paying is not a scam by itself. We did not run the same messages without the prompt.
- Only two cases. A pitch that hides the payment until later messages, a request from someone the owner already knows, or a cost-share with vague terms were not tested.
- The AI cannot check whether a brand or person is real. Every run said so or pointed to checks the owner can do; none of those checks were tested.
- Other assistants (ChatGPT, Gemini, DeepSeek and others).
