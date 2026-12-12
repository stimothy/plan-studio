# Decisions

The standing decisions of the repo's owner, the maintainer. Each entry gives the decision in brief; where a link is given, the linked text is the full rule. The date is when the decision was recorded here. [How this file is kept](README.md#decisions).

What has not been decided is listed in the [architecture document](design/0001-architecture.md#what-is-undecided).

## The project

| Recorded | Decision | In full |
| --- | --- | --- |
| 2026-12-12 | Plan Studio is built in the open, as an open source project that others may use. | [Purpose](design/0001-architecture.md#purpose) |
| 2026-12-12 | The tool is a web app that each owner runs on their own computer and opens in a browser. It is not hosted; hosting could be added later. | [Form](design/0001-architecture.md#form) |
| 2026-12-12 | Coordinators connect through a small command-line tool that comes with the app: one command sends a question, another waits in the background for the answer. An MCP server could be added later alongside it. | [Connection](design/0001-architecture.md#connection) |
| 2026-12-12 | The repo's owner is its only code owner. | |
| 2026-12-12 | This repo holds only the tool. Projects directed with it live in separate repos. | [Repo boundary](design/0001-architecture.md#repo-boundary) |
| 2026-12-12 | Plan Studio is built with the same coordinator flow it serves, and eventually by using Plan Studio itself. | [Repo boundary](design/0001-architecture.md#repo-boundary) |
| 2026-12-12 | The tool is where a project's owner receives questions and decisions and responds to them. | [Purpose](design/0001-architecture.md#purpose) |

## How the work is done

| Recorded | Decision | In full |
| --- | --- | --- |
| 2026-12-12 | A coordinator directs the work. Separate agents build and review each change. | [Coordinator workflow](../.claude/rules/coordinator.md#how-each-change-moves) |
| 2026-12-12 | The coordinator picks the model and effort each time. Agent definitions do not fix them. | [Coordinator workflow](../.claude/rules/coordinator.md) |
| 2026-12-12 | The coordinator may merge our own changes without asking once they are ready. A pull request from an outside contributor needs the owner's approval. | [When to merge](../.claude/rules/coordinator.md#when-to-merge) |
| 2026-12-12 | CodeRabbit, free version, reviews every pull request and is part of the merge checks. Its review does not block a merge if it reports its rate limit for the final commit. | [CodeRabbit](../.claude/rules/coordinator.md#coderabbit) |
| 2026-12-12 | Certain kinds of choice always go to the owner. | [What needs the owner](../CLAUDE.md#what-needs-the-owner) |
| 2026-12-12 | Everything reaches `master` through a pull request, by squash merge, with Conventional Commits names. | [Git](../CLAUDE.md#git) |

## Documentation

| Recorded | Decision | In full |
| --- | --- | --- |
| 2026-12-12 | Documentation is updated together with the change, in a fixed set of documents. | [Documentation index](README.md) |
| 2026-12-12 | Design docs are numbered, split by subject and listed in a registry. | [Rules for design docs](design/README.md#rules-for-design-docs) |
