# Customization

How to make Claude, ChatGPT, Gemini and coding agents behave the way you want, plus a ready-to-copy set of preferences you can adopt or fork.

## The idea

Models start every chat knowing nothing about you. Instead of correcting the same habits over and over, write your preferences down once and let the tool load them. There are four layers, and each tool names them differently.

| Layer | What it holds | Scope |
| --- | --- | --- |
| **Global instructions** | Tone, format, how you want answers delivered | Every chat |
| **Memory** | Facts about you that accumulate over time | Every chat, tool-managed |
| **Project / Gem / GPT instructions** | Rules for one body of work | Inside that container |
| **Repo instruction files** | Coding conventions, build and test commands | Inside that repository |

Put **style and format** in global instructions. Put **facts and context** in memory or projects. Put **code conventions** in repo files.

## Where to paste it

| Tool | Global instructions | Reusable container | Coding agents |
| --- | --- | --- | --- |
| **Claude** | Settings, Profile preferences (labels shift between web and mobile) | Projects, Skills | `CLAUDE.md` |
| **ChatGPT** | Settings, Personalization, Custom Instructions. Turn on **Enable customization**. On iOS and Android the entry is **Customize ChatGPT**. | Projects, custom GPTs | `AGENTS.md` (Codex) |
| **Gemini** | Settings & help, then the **Instructions for Gemini** or **Personal context** entry. Google has renamed this area more than once, so look for those names. | Gems | `GEMINI.md` |
| **Cursor, Copilot, others** | Their own settings | n/a | `AGENTS.md`, `.cursorrules`, `.github/copilot-instructions.md` |

Notes:

1. In ChatGPT, instruction scope can be set at the user level, inside a project, inside a custom GPT, or in a single chat.
2. In Gemini, Gems load a set of instructions before every conversation that uses them, which makes them the right place for role-specific setups.
3. For coding agents, put shared rules in `AGENTS.md`, the cross-tool file, and keep tool-specific files (`CLAUDE.md`, `GEMINI.md`) thin. Symlinking `CLAUDE.md` to `AGENTS.md` is a common way to avoid drift.

## What's in this folder

| File | Use it for |
| --- | --- |
| [`preferences.md`](preferences.md) | The full preference set with a short version for tight character limits |
| [`AGENTS.md`](AGENTS.md) | A starter instruction file for coding agents |

## Writing your own

1. Start from [`preferences.md`](preferences.md), delete what you don't want, and add what you keep correcting.
2. Write rules as behavior ("skip the intro, give the script"), not as identity ("be a genius").
3. Keep each rule testable. If you can't tell whether the model followed it, rewrite it.
4. Ask the model to restate your instructions back to you in a fresh chat. If it gets them wrong, they're too vague.
5. Don't write rules that tell the model to stop pushing back, stop checking claims, or agree by default. You lose the corrections you most need.
6. Keep personal and client details out of anything you publish.
7. Instructions are not permanent truth. Review them every few months, because models change.
