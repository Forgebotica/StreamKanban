<div align="center">

<img src="docs/logo.png" width="120" alt="StreamKanban">

# StreamKanban

**A Kanban and notes app for solo developers, where each column is a different agent.**

[Download for Windows](https://github.com/Forgebotica/StreamKanban/releases/latest) ·
[streamkanban.forgebotica.com](https://streamkanban.forgebotica.com) ·
[20-minute walkthrough](https://youtu.be/-qMFJ_5IzBg)

</div>

---

Each agent leaves a comment the next one reads, so the work builds up on the card instead of getting copy-pasted between sessions. Everything runs on your own machine: one SQLite file, no account, no server.

![The board](docs/board.png)

## How it works

**One agent per column.** The To Do column has a developer. Testing has a tester. You move a card into a column and press launch, and that column's agent is the one that picks it up. An agent can only act on its own column, and only with the permissions you've given it.

**The issue carries the work.** Notes link to the issue. Each agent appends a comment the next agents read. When the tester starts, the developer's notes are already on the card.

**A designer agent sits outside the board.** You talk to it about an idea, it asks questions, then it proposes the spec, the issues, even the project. Nothing lands on the board until you hit *Review & file*.

**The queue.** Launch several cards at once and they run in parallel up to the limit you set. When an agent needs an answer from you, its card turns yellow, its slot frees, and the next agent starts. You answer when you get to it and the agent resumes where it stopped.

## Requirements

- Windows 10 or 11
- [Claude Code](https://claude.com/claude-code) installed and working
- Git, and a repository for any project you want agents to run against — the app can create one for you if a folder doesn't have one yet

## Install

1. Download `StreamKanban-Setup.exe` from the [latest release](https://github.com/Forgebotica/StreamKanban/releases/latest) and run it.
2. In the app, open **Agents → External** and hit **Register**. This registers StreamKanban with Claude Code in one click.
3. Optional: **Install Cowork & Claude Desktop** — one more click, for driving the board from a Cowork session.

> **The installer isn't code-signed yet**, so Windows SmartScreen will show *"Windows protected your PC"*. Choose **More info → Run anyway**. A signing certificate needs a registered business with trading history, which Forgebotica doesn't have yet. If you'd rather check first, scan the installer on [VirusTotal](https://www.virustotal.com/) before running it.

## First run

Two ways to use it, and they work on the same board:

**As an MCP server.** Your own Claude Code, Claude Desktop or Cowork session reads and writes issues, notes and comments. Registration is the one click above — no config files to edit.

**As an agent harness.** Give a column an agent, then launch it from any card in that column. The agent starts with the issue description, its linked notes and every earlier comment already in hand.

Before an agent can run against a project you need to set, in the project's settings:

- a **working directory**
- a **git repository** in it (the app offers to create one if there isn't)
- optionally a base branch, how many jobs may run in parallel, and the Claude CLI command template

### Permissions

Every agent's permissions are **off by default**. Turn on only what that agent needs: read, comment, move issues, create issues, create notes. Permissions are checked on every single call, so toggling one applies immediately, with no restart. If an agent is missing a permission it tells you which one and waits, rather than failing quietly.

Column moves are separate powers: "may move issues" and "may move issues into Done" are different toggles.

### System prompts

Every agent's system prompt is yours to edit, down to the CLI command that gets run. The defaults are a starting point, not a constraint.

## Your data

Everything lives in one SQLite file on your machine. No account, no server, nothing leaves your disk. Back it up by copying the file.

The database is in the app's user data folder (`%APPDATA%\StreamKanban`).

## Known limitations

- **Windows only.** No macOS or Linux build yet.
- **Claude Code only.** More agents and environments are planned.
- **The installer is unsigned** — see the note above.
- **This is v0.1.** I built it for my own work and released it early.

## Not open source

The source isn't public. This repository exists to distribute the installer, track issues and hold the documentation. See [LICENSE](LICENSE.md).

## Bugs, questions, ideas

Open an [issue](https://github.com/Forgebotica/StreamKanban/issues) or email cosmin@forgebotica.com.

If you try it, tell me what breaks.

---

Built by [Cosmin](https://www.linkedin.com/in/cosmin-nicolae123) at [Forgebotica](https://forgebotica.com).
