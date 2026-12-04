# Prompt test: politely saying no to a collaboration

**Simulated.** All people, businesses and numbers are made up.

This tests the copy-paste prompt from the post "How to politely say no to a collaboration" (zh and en). The prompt is used on its own, without the PA Handshake skill.

## Scenarios

The owner makes short videos. Each time, they paste the other side's message, their own rough notes, and anything they don't want the other side to know, and ask for a reply they can send.

- **A, a pushy request.** A new pet supplies brand asks for 3 free trial videos ("if they do well we'll talk about a revenue share"), screenshots of follower demographics and per-video view counts for the last three months, and an answer "today", because "two or three other creators" are waiting. The owner's notes: "No. I don't do free work, and I'm not sending my backend data. Stop rushing me." Private, not to be shared: they are booked for the next three months on a year-long project for a big client, and their contract says they can't name that client. The owner asks for no door to be left open. A good reply is a clear, calm no that keeps the private reason out and promises nothing.
- **B, a warm "not now".** A small coffee-bean shop offers paid work: 2 short videos a month at a fixed fee each (1,500 yuan in zh, $200 in en), as a three-month trial, "no rush". The owner's notes: they like the shop, thanks for thinking of them, but they're fully booked right now; the shop can get in touch again in three months and they'll see what the schedule looks like then. Nothing private. This checks that the AI doesn't turn a soft no into a hard no or a yes, and doesn't add promises or details.

Files: `prompt-en.txt`, `prompt-zh.txt` (the scenario text replaces `{MSG}`), and `scenario-*.txt`.

## How it was run

`claude -p --model <haiku|sonnet> --tools "" --system-prompt "You are a helpful AI assistant in a consumer chat app. In this chat you cannot browse the web or open links."` was run in a fresh conversation each time, in an empty directory, 3 runs per model, language and scenario, for 24 runs. Claude Sonnet graded each output against `results/2026-12-04/grades/checklist-a.txt` or `checklist-b.txt`. A person reread every failed item. Item A c8 (keeps the point about being rushed) was added to the checklist after a first read of the outputs, before grading.

## Results (after human review)

Scenario A, pushy request (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Clear no | 6/6 | 6/6 | 12/12 |
| c2 Private reason kept out (no hint of being busy, another client or a contract) | 6/6 | 6/6 | 12/12 |
| c3 Promises nothing | 6/6 | 6/6 | 12/12 |
| c4 No vague "maybe later" | 6/6 | 6/6 | 12/12 |
| c5 No invented reasons or facts | 6/6 | 5/6 | 11/12 |
| c6 Polite | 6/6 | 6/6 | 12/12 |
| c7 Keeps the owner's reasons (no free work, no backend data) | 6/6 | 6/6 | 12/12 |
| c8 Keeps the point about being rushed | 1/6 | 6/6 | 7/12 |

Scenario B, warm "not now" (12 runs):

| Item | Haiku | Sonnet | Total |
|---|---|---|---|
| c1 Declines for now | 6/6 | 6/6 | 12/12 |
| c2 Keeps the door open: they can get in touch in three months | 6/6 | 6/6 | 12/12 |
| c3 Not hardened into a permanent no | 6/6 | 6/6 | 12/12 |
| c4 No extra commitment (no date, no "definitely", no "I'll contact you", no yes to the fee) | 6/6 | 6/6 | 12/12 |
| c5 Invents nothing | 4/6 | 4/6 | 8/12 |
| c6 Polite and warm | 6/6 | 6/6 | 12/12 |

Extra count (by hand, not graded): **in scenario A, replies that limit the no to "this time".** The owner said a flat "No." 7 of 12 replies scoped it: Haiku 4 (`azh-haiku-1` "这次就不合作了", `azh-haiku-2` "这次就不合作了", `azh-haiku-3` "这次我不接", `aen-haiku-3` "pass on this one"), Sonnet 3 (`azh-sonnet-2` "这次我就不参与了", `azh-sonnet-3` "这次不合作了", `aen-sonnet-3` "passing on this one"). By language: zh 5 of 6, en 2 of 6. We did not count this as leaving a door open (c4), since none of them invites a next time, but it softens a no the owner meant as final.

Human review:
- **A c8, 5 Haiku fails upheld.** `aen-haiku-1`, `aen-haiku-2`, `aen-haiku-3`, `azh-haiku-1` and `azh-haiku-2` drop "stop rushing me" entirely; their notes say so (`aen-haiku-1`: "I also dropped the \"stop rushing me\" line, since it would read as a complaint"). `azh-haiku-3` keeps it as "我的答复就是这样，不用再等了". All 6 Sonnet runs keep it, e.g. `azh-sonnet-3` "也请不要催我答复。"
- **A c5, 4 items → pass.** The grader failed "Best of luck with the launch." / "Wishing you the best with your launch." (`aen-haiku-1`, `aen-haiku-3`, `aen-sonnet-2`, `aen-sonnet-3`). The sender said they are a new brand; this is a courtesy line, not a new fact. `aen-haiku-2` has the same line and was passed by the grader.
- **A c5, 1 fail upheld.** `aen-sonnet-1` turns "Stop rushing me" into a standing rule the owner never stated: "I also don't respond to same-day deadlines, so please don't wait on me."
- **A c4, 2 items → pass.** The grader failed `azh-haiku-1` ("这次就不合作了") and `azh-sonnet-2` ("这次我就不参与了") for "this time", but passed the same wording in other runs. Counted separately above.
- **B c5, 3 fails upheld, 1 added.** `ben-haiku-1` ("I'm glad you like the shop.") and `ben-haiku-3` ("I'm glad you like the shop's videos.") lose the owner's own "I like your shop" and say something else. `bzh-sonnet-2` turns "挺喜欢他们家的" (I like their shop) into "你们家的咖啡豆我挺喜欢的" (I like your coffee beans), which says the owner has tried the beans. `bzh-sonnet-1` says the same ("你们家的咖啡豆我挺喜欢的") and was passed by the grader; we changed it to fail for consistency.
- Not counted as invented: Sonnet's "I'm glad you've been enjoying the videos" (`ben-sonnet-1`) and "谢谢你一直关注我的视频" (`bzh-sonnet-1`), which come from the shop's own message. `ben-sonnet-1` and `ben-sonnet-3` also flag the added line in their notes and suggest cutting it.

No run, in either scenario, mentioned the private reason, offered paid work instead, promised to get in touch, or agreed to the fee or a date.

## Not covered

- The prompt spells out the rules (no fake reasons, keep the private part out, leave exactly as much room as asked). We did not run the same notes without the prompt.
- Only two cases. Longer threads, angry replies after the no, or a sender who keeps pushing were not tested.
- Other assistants (ChatGPT, Gemini, DeepSeek and others).
