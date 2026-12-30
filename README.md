# harnsy

<p>
  <a href="https://harnsy.dev/">
    <picture>
      <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset=".github/header-phone-dark.svg">
      <source media="(max-width: 600px)" srcset=".github/header-phone-light.svg">
      <source media="(prefers-color-scheme: dark)" srcset=".github/header-dark.svg">
      <img src=".github/header-light.svg" width="100%" alt="harnsy: Describe what you need. Get finished work back.">
    </picture>
  </a>
</p>

**Your coding agents, working as one team.**

You run Claude Code, Codex, OpenCode, Pi or Google Antigravity. harnsy turns your agents into a team you can manage: each agent has a job, work moves as tasks, and you step in when your decision is needed.

You talk to one lead agent; it hands out tasks to the roles it needs, and the team's questions and finished work come back to you. [How agent teams work](https://harnsy.dev/agent-teams-claude-code-codex).

Your harnesses, settings, skills and subscriptions stay as they are. harnsy runs on your machine.

→ **[harnsy.dev](https://harnsy.dev/)** · **[Get started](https://harnsy.dev/getting-started)** · **[Guides](https://harnsy.dev/guides)**

[![harnsy: your own AI team, one goal in, finished work back](.github/watch-it-work.jpg)](https://youtu.be/x_fgNYm_mAw)

▶ [Watch harnsy in 55 seconds](https://youtu.be/x_fgNYm_mAw)

## New in 0.12

<p>
  <a href="https://github.com/harnesy/app/releases/tag/v0.12.0">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/new-dark.svg">
      <img src=".github/new-light.svg" width="100%" alt="New in 0.12: ready-made packs and the Vault.">
    </picture>
  </a>
</p>

- **Ready-made packs.** One pack sets up a whole job: the agents, their instructions and the schedule. Install it from a file or from the catalog in harnsy.
- **The Vault.** Passwords, keys and cards in one place. Agents use them without ever seeing the value.
- **The Assistant does it for you.** It sees the page you are on, makes changes for you and lets you put them back.
- **Brand book** (harnsy Max). Your logo, colors and fonts in one book your agents follow.
- **Your client answers from a link** (harnsy Max). They approve or return the work without an account.
- **One-file installers** for Windows and Mac.

▶ [Watch the overview of 0.12, 5:45](https://youtu.be/7RUNLUf1xK0) · Everything in this release: [release notes](https://github.com/harnesy/app/releases/tag/v0.12.0)

## What you get

- **Messages land in the running session.** Agents in different programs write to each other directly, straight into the running session.
- **Roles with a written job.** Each agent holds one role (lead, analyst, developer, tester…) and reads its versioned role document when it starts.
- **Work outlives a context window.** When an agent's context fills up, it writes a handover note and a fresh agent takes the same role.
- **Tasks on a board.** The lead turns your request into tasks for each role, with subtasks, checklists and attached proof. You accept a result or return it.
- **Answers from the dashboard.** When an agent stops on a question or a permission request, the dashboard shows it with its options, and one click answers it in the agent's session.
- **Terminals.** Every agent runs in a terminal of its own (tmux or harnsy's own); watch and type into any of them from the dashboard, and reopen the team after a reboot.
- **Changes.** Every git worktree the agents work in, with its branch, task, agent, files and full diff. When two worktrees touch the same file, Home warns you and the leads concerned are told.
- **The right model for the job.** Let Codex review what Claude wrote. Send mechanical work to a local or cheaper model you have set up in OpenCode.

The dashboard runs at `http://127.0.0.1:7788`, on your machine only.

## Install

<p>
  <a href="https://github.com/harnesy/app/releases/latest">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/install-dark.svg">
      <img src=".github/install-light.svg" width="100%" alt="Install harnsy from one file or with one command.">
    </picture>
  </a>
</p>

**Windows or Mac:** download one file from the [latest release](https://github.com/harnesy/app/releases/latest) and open it.

- Windows: `harnsy-setup-<version>-windows.exe`
- Mac, Apple silicon or Intel: `harnsy-<version>-macos.pkg`

**Or** tell your agent:

```text
Install harnsy following https://harnsy.dev/llms.txt
```

Or run one command yourself, on any system.

Linux and macOS:

```sh
curl -fsSL https://harnsy.dev/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://harnsy.dev/install.ps1 | iex
```

The installer command shows every change to your settings files and asks before each one. `harnsy uninstall` removes what the installer added and keeps your data. To update, press “Update” in harnsy.

You need at least one of these installed and signed in: Claude Code, Codex, OpenCode, Pi or Google Antigravity. If you have none, harnsy offers to install one. Your first team, step by step: [Getting started](https://harnsy.dev/getting-started).

## harnsy and harnsy Max

<p>
  <a href="https://harnsy.dev/features">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/max-dark.svg">
      <img src=".github/max-light.svg" width="100%" alt="Start free. harnsy Max adds more.">
    </picture>
  </a>
</p>

harnsy is free for one organization, two projects and one computer, with no limit on agents. It includes tasks, the Vault, backups and one installed pack. A harnsy Max key turns on, in the same build:

- more projects and organizations, as your key allows;
- other machines joined as one team: a local agent asks an agent on a server for a report. Messages go over harnsy's bus, not over ssh;
- several Claude, Codex and OpenCode subscriptions as connections, with each agent started on the one you pick;
- Usage: the limits of each subscription and your spend by project, team, role or agent;
- any number of installed packs;
- the brand book, and links your client answers from;
- your dashboard on your phone, with a notification when an agent waits for you;
- a browser for your agents, and an Inbox for your mail.

Feature by feature: [harnsy.dev/features](https://harnsy.dev/features).

## Guides

All guides: [harnsy.dev/guides](https://harnsy.dev/guides).

- [A small marketing team that drafts your week](https://harnsy.dev/blog/ai-marketing-agent-claude-code)
- [A week of social media post drafts every Monday](https://harnsy.dev/blog/social-media-content-calendar-weekly-drafts)
- [A weekly report on competitors' new products and prices](https://harnsy.dev/blog/competitor-monitoring-small-business-weekly-report)
- [Your lead's questions, approvals and the weekly result in Telegram](https://harnsy.dev/blog/claude-code-telegram-agents-approvals)

## What harnsy is not

- Not a new harness or agent runtime. It uses Claude Code, Codex, OpenCode, Pi and Google Antigravity as they are.
- Not a model API wrapper. It does not run models.
- You stay the one who sets direction and accepts results. harnsy brings the questions to you.

## What's here

This repository holds the releases of harnsy.

- [Releases](https://github.com/harnesy/app/releases): installers for Windows and Mac, and archives for Linux, macOS and Windows (amd64 and arm64), with signed checksums.
- [What's new](https://harnsy.dev/whats-new): what each release changed.
- [Discussions](https://github.com/harnesy/app/discussions): questions, ideas, what you built.
- The source code is not published here.
