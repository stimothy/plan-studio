# 0001: Architecture

Nothing described here is built. This document records the purpose and the flow the tool must support, and lists what is still undecided.

## Purpose

Plan Studio is for people who direct projects that AI agents carry out. A person in that position is the owner of those projects. Plan Studio is the tool an owner uses to act as the owner: questions and decisions are presented to the owner in it, and the owner responds to them there.

The long-term direction is that the coordinator decides for itself whatever does not need the owner and keeps projects moving, while the decisions that do need the owner are grouped and shown in the tool.

It is an open source project that anyone may use.

## Form

Plan Studio will be a web app that each owner runs on their own computer and opens in a browser. It is not hosted. Hosting could be added later.

## Who is involved

- **The owner** is a role: the person who directs the projects in their own copy of Plan Studio. The owner decides direction and answers what only the owner can answer.
- **The coordinator** is an AI agent. It plans the work, gets it done through other agents, and is the only agent that talks to the owner. This repo is built today with a Claude Code session as its coordinator; that does not settle what coordinators the tool will work with.
- **Builders, reviewers and other subagents** are AI agents that the coordinator, or another agent, starts. They never contact the owner. A question from one of them reaches the owner only through the coordinator.

**The maintainer** is the person who owns this repo and directs the building of Plan Studio. The maintainer is the owner of one project, this one. In this document "the owner" means the role, whoever holds it. Everywhere else in the repo, when a text is about building Plan Studio, it means the maintainer.

## How a decision moves

This is the intended flow once the tool exists:

1. A decision comes up while the coordinator plans, or while another agent works and reports it to the coordinator.
2. The coordinator checks whether it needs the owner, by the rules of the project it is working on. If not, the coordinator decides and the work goes on.
3. If it does, the coordinator prepares the question.
4. Plan Studio presents the question to the owner.
5. The owner responds in Plan Studio.
6. The response gets back to the coordinator, which acts on it and passes on what other agents need.

Steps 4 to 6 are what the tool has to make possible. [Connection](#connection) says how questions and answers are to travel. Until the tool exists, the coordinator asks and the owner answers in the coordinator's own session.

For the project of building Plan Studio, the rules behind steps 2 and 3 are [What needs the owner](../../CLAUDE.md#what-needs-the-owner) and [Asking the owner](../../.claude/rules/coordinator.md#asking-the-owner).

## Connection

Coordinators will connect through a small command-line tool that comes with the app. A coordinator runs one command to send a question, and another that waits in the background for the owner's answer. The aim is that the answer wakes the waiting coordinator. That wake-up step has yet to be proven with a prototype.

An MCP server could be added later alongside the command-line tool.

## Repo boundary

This repo holds only the tool. The projects an owner directs live in their own separate repos, and nothing from them belongs here.

Plan Studio is itself a project built with this flow, and eventually it will be built by using Plan Studio. The rules in this repo for coordinators, builders and reviewers are for building Plan Studio. They are not part of the tool.

## What is undecided

All of these are the maintainer's to decide. The list holds the open points known so far.

- **Stack:** the languages, frameworks and other technology it is built with.
- **Storage and data format:** what is kept, where, and in what shape.
- **Command-line tool:** its commands, and how it talks to the app.
- **Installing and running:** how an owner installs a copy and starts it.
- **Grouping:** how decisions are grouped and shown, and how that fits with this repo's current rule that the coordinator asks one question at a time.
- **Extent:** whether the tool carries anything besides questions and decisions, such as the coordinator's reports.
