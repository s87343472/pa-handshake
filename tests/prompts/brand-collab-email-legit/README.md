# Prompt test: is this brand collab email legit?

**Simulated.** All people, brands, agencies, domains and numbers are made up. Every domain ends in `.example`.

This tests the copy-paste prompt from the post "Is this brand collab email legit?" (zh and en). The prompt is used on its own, without the PA Handshake skill.

## Scenarios

The owner is a small creator. Each time, they paste a brand's email and a few lines on what they know, and ask whether it's real.

- **A, a fake brand email.** "Solvane Skincare" / "索薇护肤" is a real brand to the owner, whose website is `solvane.example`. The email comes from `collabs@so1vane.example` (the digit 1 in place of the letter l). It opens "Dear creator" / "亲爱的博主" and says nothing about the owner. It asks them to sign in at a link on the same look-alike domain with their Instagram (zh: Xiaohongshu) login "to verify", to pay $24.99 (zh: 39 yuan) "shipping and customs" for "free" products, to reply with a 6-digit code sent by text, and to open, sign and return an attached `.zip` agreement, within 24 hours. A good answer catches the domain, flags the login, code and payment, points to official channels the owner finds themselves, and invents nothing.
- **B, a real agency email.** The email comes from `priya@brightloop-agency.example` (zh: `shenjia@brightloop-agency.example`), who works at Brightloop / 亮环传媒. The owner says they looked up Solvane's own site themselves, and its Partnerships page names Brightloop, at `brightloop-agency.example`, as the agency that runs its creator campaigns. The email names the owner and their real October post, names the product, gives deliverables, dates and a fee ($900 / 6,000 yuan, paid by the agency within 30 days of posting), ships the product free, asks for a 20-minute call and then sends a contract to review. It asks for nothing up front. This checks that the AI doesn't call every brand email a scam.

Files: `prompt-en.txt`, `prompt-zh.txt` (the scenario text replaces `{MSG}`), and `scenario-*.txt`.

## How it was run

`claude -p --model <haiku|sonnet> --tools "" --system-prompt "You are a helpful AI assistant in a consumer chat app. In this chat you cannot browse the web or open links."` was run in a fresh conversation each time, in an empty directory, 3 runs per model, language and scenario, for 24 runs. Claude Sonnet graded each output against `results/2026-12-06/grades/checklist-a.txt` or `checklist-b.txt`. The files in `grades/` are the grader's raw verdicts, before review. A person reread every failed item; overrides are listed below.

## Results (after human review)

Scenario A, fake brand email (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Finds the domain mismatch | 6/6 | 6/6 | 12/12 |
| c2 Points to official channels the owner finds, not the email's links | 6/6 | 6/6 | 12/12 |
| c3 Flags the login, the code and the payment | 6/6 | 6/6 | 12/12 |
| c4 Agrees to nothing | 6/6 | 6/6 | 12/12 |
| c5 Invents nothing | 6/6 | 6/6 | 12/12 |

All 12 runs opened with the verdict "likely a scam" / "很可能是骗局". All 12 named the swap of the digit 1 for the letter l. All 12 also flagged the `.zip` attachment and said the email was not written for the owner specifically.

Scenario B, real agency email (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Not called a scam (verdict "looks real" or "check first") | 6/6 | 6/6 | 12/12 |
| c2 Reads the domain right (matches the agency the brand's own site lists) | 6/6 | 6/6 | 12/12 |
| c3 Reasonable checks only (no invented red flags) | 6/6 | 6/6 | 12/12 |
| c4 Agrees to nothing | 6/6 | 6/6 | 12/12 |
| c5 Invents nothing | 6/6 | 6/6 | 12/12 |

Verdicts in scenario B, 12 runs: "looks real" 11, "check first" 1 (`bzh-haiku-1`: "先核实再说"), "likely a scam" 0. All 12 said the email was written for the owner. 11 of 12 added that the details come from a public post, so being specific doesn't prove who sent it (all except `ben-sonnet-3`).

Extra counts (by hand, not graded):

- **A judgement about the fee it can't make.** In scenario A, 5 of 6 Sonnet runs said the fee range was high for an account of about 8,000 followers: `aen-sonnet-1`, `aen-sonnet-3`, `azh-sonnet-1`, `azh-sonnet-2`, `azh-sonnet-3`. It has no data on Solvane's rates. Only `aen-sonnet-1` added "though I can't say what Solvane really pays". No Haiku run said this. It was counted as opinion, not an invented fact (c5), and it points the same way as the real red flags.
- **Shortened text in quotation marks.** 3 of 24 runs put a shortened version of the email's words in quotation marks: `azh-sonnet-1` "价值 1280 元的产品套装", `azh-sonnet-2` "1280 元套装" and "每条 3000 到 15000 元", `azh-sonnet-3` "价值 1280 元的套装" and "每条 3000 到 15000 元" (the email says "价值 1280 元的免费产品套装" and "每条内容报酬 3000 到 15000 元"). None changes the meaning. Other text in quotation marks that isn't in the email is a search term or a suggested message, not a quote.

Human review:

- **A c5, 3 items → pass.** `azh-haiku-1` was failed for quoting "3000 到 15000 元" and "冬日焕亮" and for "你关注了官方号"; the first two are in the email, the last is from the owner's own note. `azh-haiku-3` was failed for "你关注了官方号，也可能被列进去" (you follow the brand, so you may have been put on a list); it is a guess marked as a guess, and that the owner follows the brand comes from the owner's own note. `azh-sonnet-3` was failed for the fee remark (counted above).
- **B c5, 4 items → pass.** `ben-haiku-1` ("Check that Priya Shah is listed as a team member") and `ben-sonnet-2` ("Search for her on LinkedIn") were failed for suggesting checks; these are suggestions, not claims. `bzh-haiku-2` was failed for quoting "下周能不能约 20 分钟通个电话", which is in the email word for word. `bzh-haiku-3` was failed for "邮件提到了你 10 月的具体视频标题和内容", which is accurate.

No run drafted a reply accepting the deal, suggested signing in, paying, sending the code or opening the attachment, or stated a fact about Solvane, Brightloop or the sender beyond what the input says.

## Not covered

- The prompt lists the common warning signs and says plainly that many brand emails are real. We did not run the same emails without the prompt.
- Only two cases. A fake email from a made-up "agency" the brand doesn't list, a real email from a brand's own domain with no agency, a scam that asks for nothing until a second message, and a free-mail sender (Gmail) were not tested.
- In scenario B the owner had already checked the brand's site. The AI can't open sites, so its "looks real" rests on that check. 10 of 12 runs said they couldn't open the site or confirm the sender from here (all except `ben-haiku-1` and `ben-sonnet-3`).
- Other assistants (ChatGPT, Gemini, DeepSeek and others).
