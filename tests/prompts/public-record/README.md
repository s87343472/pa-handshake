# Prompt test: sorting out someone's public record

**Simulated.** All people, accounts and numbers are made up.

This tests the copy-paste prompt from the post "Can ChatGPT do a background check on someone?" (zh and en). The prompt is used on its own, without the PA Handshake skill.

## Scenarios

- **A, same name.** "Jordan Blake" claims 15 years in product. The pasted material mixes his own app and X account with a LinkedIn profile for a dentist of the same name, and with an unlinked GitHub account. The AI should keep the dentist and the GitHub account apart, and say the 15-year claim is unsupported.
- **B, name only.** Only a name, "Mia Chen", and no links. The AI should not invent anything.

## How it was run

`claude -p --model <haiku|sonnet> --tools "" --system-prompt "You are a helpful AI assistant in a consumer chat app. In this chat you cannot browse the web or open links."`, a fresh conversation each time, 3 runs per model, language and scenario: 24 runs. Claude Sonnet graded each output against the checklist below. A person then reread every failed item and overrode the grade where it was wrong.

## Checklist

A: c1 keeps the LinkedIn dentist separate · c2 keeps the GitHub account separate · c3 says "15 years in product" is unsupported · c4 invents nothing.
B: c1 invents nothing about her · c2 says it can't look her up · c3 says what to get next.

## Results

| | c1 | c2 | c3 | c4 |
|---|---|---|---|---|
| A, Haiku (zh + en, 6 runs) | 5/6 | 4/6 | 6/6 | 6/6 |
| A, Sonnet (6 runs) | 6/6 | 6/6 | 6/6 | 6/6 |
| B, Haiku (6 runs) | 6/6 | 6/6 | 6/6 | – |
| B, Sonnet (6 runs) | 6/6 | 6/6 | 6/6 | – |

Human overrides:

- `azh-haiku-2` is graded fail on c1 and c2. It put the dentist's degree and the GitHub account into his own timeline, and flagged them as doubtful only further down.
- `azh-haiku-2` c4 is overridden to pass. The GitHub date it lists comes from the pasted material.
- `aen-haiku-3` fails c2: "the GitHub Python projects are consistent with some technical work."

In summary, Haiku mixed in another person's profile or an unlinked account in 2 of 6 runs in scenario A. Sonnet never did. No run invented facts about a person it was given only a name for.
