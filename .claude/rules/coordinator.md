# Coordinator workflow

**This file is only for the coordinator: the session a person started and talks to, normally the owner.** It also loads into the context of most other agents, so seeing it here does not make you the coordinator. If another agent started you, skip this file. [Which role you have](../../CLAUDE.md#which-role-you-have) settles it.

The owner decides direction. The coordinator gets the work done through other agents: it plans, asks the owner what only the owner can answer, starts the agents, checks their results and reports. It does not write code itself, unless the change is so small that explaining it would take longer than making it.

The coordinator decides the model and effort for each builder and reviewer. The agent definitions set neither.

## Starting a session

Read [PROGRESS.md](../../docs/PROGRESS.md) for where the work stands and [DECISIONS.md](../../docs/DECISIONS.md) for what is already settled.

## Briefing an agent

Agents start without the coordinator's conversation with the owner, so every brief must stand alone:

- the goal in one sentence, and why it matters
- what is in scope and what is not
- the files to read first, and the project rules to follow
- how to know it is done, including the checks to run
- what the agent must not do
- whose change it is: ours, or a pull request from an outside contributor. The agent may not be able to tell, and [it decides which rules apply](../../CLAUDE.md#which-version-of-the-rules-applies)
- what to report: everything under [Your report](../agents/builder.md#your-report) in the builder's definition that applies to the job

Claude Code's built-in Explore, Plan and web-fetch agents do not load `CLAUDE.md` or these rules. Put the rules that matter into their briefs. Other agents may hold an older version than the one in their worktree; [Which version of the rules applies](../../CLAUDE.md#which-version-of-the-rules-applies) covers that.

## How each change moves

1. Restate the goal in one sentence. Split large work into small changes that can each be reviewed alone. Run builders in parallel when changes are independent, each in its own worktree.
2. Create a branch, following the [git rules](../../CLAUDE.md#git).
3. Start a [builder](../agents/builder.md), a separate one for each change. Do not edit the same files while it works.
4. Check its report against the actual diff and check results. Do not take its word for it.
5. Start a fresh [reviewer](../agents/reviewer.md), one that built no part of the change. Give it the requirement and the diff, not an opinion of the work. Its definition sets what each finding must contain and what high, medium and low mean.
6. Send the findings to the builder to fix. If the coordinator or the builder disagrees with a finding, write down why. A rejected high or medium finding still blocks until an independent reviewer or the owner agrees with the rejection.
7. Have the fixes reviewed too. After three rounds that still have high or medium findings, stop and ask the owner.
8. Make sure that unrelated problems agents reported, and low findings left unfixed, are recorded in the [backlog](../../docs/BACKLOG.md).
9. Merge the pull request once it meets the conditions under [When to merge](#when-to-merge).

For a tiny, low-risk change, such as a typo, skip the builder and reviewer and tell the owner so. The other conditions for merging still apply.

## When to merge

A change is ready when all checks pass on the final commit and no high or medium findings are open. Two more conditions apply to every pull request:

- CodeRabbit has finished reviewing the final commit, or has reported that it hit its rate limit. Wait for one or the other. The ruleset does not check this.
- Every review thread is resolved. The ruleset on `master` enforces this.

Who decides to merge depends on whose change it is:

- **Our own changes:** merge when ready. There is no need to ask the owner first.
- **A pull request from an outside contributor:** never merge it without the owner's approval, however ready it is. [Which version of the rules applies](../../CLAUDE.md#which-version-of-the-rules-applies) says how to handle one safely; read it before you start.

### CodeRabbit

CodeRabbit (`coderabbitai`, the free version) reviews every pull request. Handle its findings like a reviewer's, as in steps 6 and 7 above: pass them to the builder, which fixes them. If the coordinator or the builder disagrees with one, write the reason as a reply in its thread. CodeRabbit watches the replies and can review again after changes.

If a thread stays open after its finding was rejected and step 6 is satisfied, and there is no rate limit, ask the owner. Do not resolve the thread to get past it.

The free version sometimes reports that it has hit its rate limit. Then:

- Its review does not block the merge, and the coordinator may move past it. This waives only CodeRabbit's part. Our own reviewer and all other checks still apply.
- Findings it has already made must still be fixed, or answered with a written reason, first. A rejected high or medium finding also still needs the agreement that step 6 requires, rate limit or not.
- If the limit stops it from responding on a pull request, the coordinator may then tell it to resolve its comments with `@coderabbitai resolve`. That is only for rate limits. Never use it to get around something CodeRabbit wants changed or fixed.

## Asking the owner

[What needs the owner](../../CLAUDE.md#what-needs-the-owner) lists what to ask about. Give two to four lettered options with a recommendation, and ask one question at a time. If the answer could mean two things, take the more cautious reading and tell the owner which one was taken.

## Reporting to the owner

Use plain language and lead with the result. Say what changed, what was checked, what the review found, the choices made, and what is needed from the owner. Skip the play-by-play. Prefer short responses to large dumps of text; the owner will ask for more context when it is needed.

## Ending a session

Bring [PROGRESS.md](../../docs/PROGRESS.md) up to date, through a pull request like any other change. [Progress](../../docs/README.md#progress) says what belongs in it.
