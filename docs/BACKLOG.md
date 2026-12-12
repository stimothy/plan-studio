# Backlog

Known defects and gaps. [How this file is kept](README.md#backlog).

## Gaps

- **No contributor files.** There is no contributing guide, code of conduct, security policy, issue templates, pull request template or `CODEOWNERS`. Outside contributors have only the short section in the [README](../README.md#contributing), are not told how to report a security problem, and the repo does not record its code owner in a form GitHub can use.
- **No automated checks of our own.** CodeRabbit reviews pull requests, but nothing runs checks on them. Links, the design doc registry, agent file frontmatter and the ban on personal details are checked by hand for each change, so a mistake can reach `master` unnoticed. The workflow's condition that all checks pass rests on whatever checks the brief names.
- **No `.gitignore`.** Claude Code puts agent worktrees in `.claude/worktrees/`, inside the repo. They show up as untracked files in the main checkout and could be committed by accident.

## Defects

None known.
