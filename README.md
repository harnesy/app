# harnsy

**Your harnesses. Working together.**

harnsy turns Claude Code, Codex and OpenCode into a development team. You talk to one lead agent; it hands out tasks to the roles it needs, and brings back questions and finished work.

→ **[harnsy.dev](https://harnsy.dev)**

- **One way in: the lead. Even from your phone.** Talk to one agent instead of five chats; from your phone through Claude Code's Remote Control.
- **Messages land right in the session.** Agents in different harnesses talk to each other directly, without you copying answers between windows.
- **The best from every model.** Let Codex review what Claude wrote. Hand routine work to a local or low-cost model through OpenCode.
- **The company stays. The agents change.** When an agent's context runs low, it writes a handover note and a fresh agent takes the same role.
- **Nothing new to learn.** Your harnesses, settings, skills and subscriptions stay as they are. harnsy runs on your machine.

## Install

Tell your agent:

```text
Install harnsy following https://harnsy.dev/llms.txt
```

Or run it yourself — Linux and macOS:

```sh
curl -fsSL https://harnsy.dev/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://harnsy.dev/install.ps1 | iex
```

The installer shows every change to your settings files and asks before each one. `harnsy uninstall` puts everything back.

## What's here

This repository holds the **free demo build** of harnsy: 1 project, up to 10 agents at once, one machine. The full build has no limits.

- [Releases](https://github.com/harnesy/app/releases): archives for Linux, macOS and Windows (amd64 and arm64) with `SHA256SUMS`. The installers above download the latest release and verify it against those checksums.
- The source code is not published here.
