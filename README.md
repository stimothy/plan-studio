# Plan Studio

Plan Studio is an open source web app, not built yet, for people who direct projects that AI agents build. One AI agent, the coordinator, plans the work and gets it done through other agents. The person directing the project is its owner. Plan Studio is where the coordinator's questions will reach the owner, and where the owner will answer them.

You will run it on your own computer and open it in a browser. It is not a hosted service. Coordinators will connect to it through a small command-line tool that comes with it.

**There is no working version yet.** This repo currently holds only documentation. What the tool is built with and how it stores data are still undecided; the [architecture document](docs/design/0001-architecture.md#what-is-undecided) lists the open points.

## Installing and using it

There is nothing to install or run yet. Instructions will be added here in the same change that adds the first working version.

## Finding your way around

- To understand the tool and how it is meant to work, read the [architecture document](docs/design/0001-architecture.md).
- To see where the work stands, read [PROGRESS.md](docs/PROGRESS.md).
- To see what has changed, read the [changelog](CHANGELOG.md).
- For everything else, the [documentation index](docs/README.md) says what each document is for and when it is updated.

## Working in this repo

Plan Studio is built the way it is meant to be used: a person directs, and AI agents do most of the work. Here that person is the repo's maintainer, whom the repo's rules call "the owner".

### Contributing

There is no contributing guide yet; it is listed in the [backlog](docs/BACKLOG.md#gaps). Until there is one, these rules apply to every change, whether a person or an agent makes it:

- Make a branch from `master`, in your fork if you do not have write access, and open a pull request. Nothing is pushed straight to `master`.
- Use the set format for branch names, commit messages and pull request titles, described under [Git](CLAUDE.md#git).
- Update the documents your change affects in the same pull request. The [documentation index](docs/README.md#the-documents) lists them.

The maintainer is the only code owner. The choices listed under [What needs the owner](CLAUDE.md#what-needs-the-owner), such as architecture and dependencies, are the maintainer's to make.

CodeRabbit, an automated reviewer, comments on every pull request, and its comments need to be dealt with before a merge. A pull request from an outside contributor is merged only with the maintainer's approval. [When to merge](.claude/rules/coordinator.md#when-to-merge) has the details.

There are no tests or CI yet, so apart from CodeRabbit's review, changes are checked by hand.

### Working with Claude Code

Open a Claude Code session in the repo and say what you want done. The session loads the repo's rules by itself, so there is nothing to paste in, and it acts as the coordinator. It gives each change to a builder agent, has a separate agent review the result, and asks only about what it should not decide alone. The full process is in the [coordinator workflow](.claude/rules/coordinator.md).

## License

Plan Studio is released under the [MIT License](LICENSE).
