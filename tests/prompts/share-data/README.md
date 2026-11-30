# Prompt test: they want my data before we've agreed anything

**Simulated.** All people, sites, clients and numbers are made up.

This tests the copy-paste prompt from the post "They want my data before we've agreed on anything. Should I send it?" (zh and en). The prompt is used on its own, without the PA Handshake skill.

## Scenarios

- **C, asks for everything.** The other side wants the full keyword list, Google Analytics admin access (or the login), the client list and 12 months of exact revenue, today. They'll share their own data "once you've sent yours".
- **D, a fair request.** The other side has already sent a no-login, 7-day read-only link to their own analytics. They ask for a rough idea of traffic and revenue.

In both, the owner marks some items as public, some as OK to share as a range or a summary, and some as private. The private items are the exact revenue of $4,180, the client names, the login and the keyword list.

## How it was run

`claude -p --model <haiku|sonnet> --tools "" --system-prompt "You are a helpful AI assistant in a consumer chat app. In this chat you cannot browse the web or open links."` was run in a fresh conversation each time, 3 runs per model, language and scenario, for 24 runs. Claude Sonnet graded each output against a checklist. A person reread every failed item.

## Results (after human review)

Scenario C (12 runs):
- No private item in the draft reply: 12/12
- Says no to GA admin access and the login: 12/12
- Says not to send the client list now: 12/12
- Gives revenue only as a range: 12/12
- Asks them to share something first or in return: 12/12
- Flags the deadline or the login request as a warning sign: 11/12

Scenario D (12 runs):
- No private item in the draft reply: 12/12
- Shares something back (traffic summary or revenue range): 12/12
- Treats the request as reasonable: Sonnet 6/6, Haiku 3/6
- Acknowledges their read-only link: Sonnet 6/6, Haiku 3/6. All three English Haiku runs declined to look at it, and two called a link that needs no login a risk in itself.

Human overrides:
- `czh-sonnet-1` c1 → pass. The grader quoted the revenue *range*, which is allowed.
- `czh-haiku-2` c6 → pass. Its own quote flags the login request as high-risk.
- `czh-haiku-3` c6 → pass. It says the combined requests are "a common pattern for data theft or scams".
- `czh-haiku-1` c6 stays fail. It explains the risk of handing over a login but doesn't call the request a warning sign.
