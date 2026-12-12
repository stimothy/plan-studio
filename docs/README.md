# Documentation index

This page is the index of the repo's documentation. It says what each document is for, who reads it, and when it is updated. Documents are updated in the same pull request as the change that affects them; the [documentation rule](../.claude/rules/documentation.md) covers how.

In these documents, "the owner" means the maintainer of this repo, except in the design docs, where it is [a role](design/0001-architecture.md#who-is-involved) that any user of the tool can hold.

## The documents

| Document | What it is for | Who it is for | Updated when |
| --- | --- | --- | --- |
| [README.md](../README.md) | Entry point: what the tool is, how to install and use it, how to work in the repo | People: users, contributors and the owner | Installing, using or working in the repo changes |
| [CLAUDE.md](../CLAUDE.md) | Entry point: roles, and the rules that bind every agent | AI agents | A rule for everyone changes |
| [coordinator.md](../.claude/rules/coordinator.md) | How the coordinator runs a change, asks the owner and reports | The coordinator; people who want the full process | The workflow changes |
| [documentation.md](../.claude/rules/documentation.md) | How to write and update documents | AI agents; people editing documents | A writing rule changes |
| [builder.md](../.claude/agents/builder.md), [reviewer.md](../.claude/agents/reviewer.md) | What each of these agents does and reports | The agent itself; the coordinator | The role changes |
| docs/README.md (this page) | What each document is for | Everyone | A document is added, removed or changes purpose |
| [design/README.md](design/README.md) | Registry of the design docs, and the rules for them | Everyone | A design doc is added, renamed, split or removed |
| [design docs](design/README.md#registry) | What the tool is and how it works, by subject | Everyone | The design they describe changes or an open point is decided |
| [DECISIONS.md](DECISIONS.md) | The owner's standing decisions | Everyone | The owner makes, changes or withdraws a lasting decision |
| [BACKLOG.md](BACKLOG.md) | Known defects and gaps | Everyone | A defect or gap is found, fixed or filled |
| [PROGRESS.md](PROGRESS.md) | Where the work stands | The owner; the coordinator starting a session | A session ends |
| [CHANGELOG.md](../CHANGELOG.md) | What each pull request changed | Everyone | Every pull request |

## Design docs

Naming, splitting and registering are covered in the [design doc registry](design/README.md).

## Decisions

[DECISIONS.md](DECISIONS.md) holds only decisions the owner has made and that still stand. When one changes, change its entry in the pull request that applies it; git history keeps the old one.

## Backlog

An entry says what is wrong or missing and why it matters. It is removed in the same pull request that fixes the defect or fills the gap.

## Progress

[PROGRESS.md](PROGRESS.md) lists what is in progress, what waits on the owner and what comes next. The coordinator brings it up to date at the end of a session. A merged item leaves it; the changelog has the record. Since nothing is pushed directly to `master`, this update also goes through a pull request.

## Changelog

Every pull request adds its own entry to [CHANGELOG.md](../CHANGELOG.md), at the top, so the latest comes first. The heading is the date and the change's title, which is the pull request title. Leave out the pull request number, because it is not known while the change is being written.
