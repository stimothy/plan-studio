# Design docs

Design docs explain what the tool is and how it works, so that both people and AI agents can understand it and find their way around.

## Registry

| Document | What it covers |
| --- | --- |
| [0001-architecture.md](0001-architecture.md) | What Plan Studio is for, its form, who is involved, how a decision reaches the owner and returns, how coordinators connect, the repo's boundary, and what is undecided |

## Rules for design docs

- Name each one `docs/design/####-<kebab>.md`: a four-digit number, then a short kebab-case name. Take the next unused number.
- Start a new one when the subject changes in a major way.
- When one grows too big, split it along its sub-topics.
- List every one in the registry above, in the same pull request that adds it.
