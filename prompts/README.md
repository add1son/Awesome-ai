# Prompts

Copy-paste prompts, grouped by job. Replace the bracketed fields.

Every prompt follows the same shape: **task, inputs, constraints, output format**. When a prompt isn't working, the missing piece is usually constraints or output format.

## Contents

- [Scripting](#scripting)
- [Troubleshooting](#troubleshooting)
- [Writing that sounds like you](#writing-that-sounds-like-you)
- [Work summaries and time tracking](#work-summaries-and-time-tracking)
- [Choosing models and plans](#choosing-models-and-plans)

---

## Scripting

Pair these with the preferences in [`customization/`](../customization/README.md) so you don't have to repeat style rules.

### New script

```text
Write a [PowerShell / Python / AutoHotkey] script that [WHAT IT DOES].
Environment: [OS, versions, admin or user context, internet access or not].
Constraints: [e.g. read-only, must run unattended, no external modules, fall back to CSV if a module can't install].
Output: [file type and columns, console summary, log file].
Give me the script and a brief note on how to run it. No long introduction.
```

### Adapt an existing script

```text
Here's my existing script: [SCRIPT]
Change it so that [WHAT TO CHANGE]. Leave everything else exactly as it is.
Add a config block at the top for the values that change between environments.
Keep any existing test or dry-run mode working with the new code.
List anything you changed that I should double check.
```

### One-liner for a batch file or deployment tool

```text
Give me a single command I can embed in a batch file (or paste into [TOOL]) that does [WHAT IT DOES].
Silent, no prompts, and check the exit code so a failure is visible.
```

### Read-only inventory or audit

```text
Write a read-only script that inventories [WHAT, e.g. scheduled tasks, installed software, local admins] and exports it to a spreadsheet.
Include [COLUMNS]. Exclude [WHAT TO SKIP].
Blank out placeholder values so they don't look like real data (for example "never ran" dates).
If the spreadsheet module isn't available, fall back to CSV.
```

### Make a script read like a person wrote it

```text
Rewrite the comments and console output so it reads like a developer wrote it for personal use.
Short, plain comments. No banners or formal section headers.
Do not change any logic, values or parameters.
```

### Set-and-forget machine setup

```text
Write a script that configures this Windows machine to [GOAL, e.g. stay on 24/7 with the lid closed].
Requires admin. Apply to both AC and battery. Make every change reversible or logged.
Then list the manual steps the script can't do (BIOS settings, hardware notes).
```

---

## Troubleshooting

### Error plus screenshot

```text
Here's the error and a screenshot: [ATTACH]
Product and version: [PRODUCT, VERSION].
What I already tried: [LIST].
Give me ordered steps, safest first, and say what each step changes. Check the vendor docs for exact wording where you can.
```

### Something changed and I don't know who did it

```text
Something changed on [SYSTEM] around [TIME]. I suspect [WHAT].
Write a read-only script that gathers evidence from every source that would show it: logs, history tables, scheduled jobs, event logs.
Merge everything into one time-sorted timeline and flag anything suspicious.
Note which evidence rolls over quickly so I know how fast to run it.
```

### Verify before I run it

```text
Before I run this on [ENVIRONMENT]: what could go wrong, what does it touch, and how do I undo it?
Flag anything that behaves differently on 32-bit versus 64-bit, per-user versus per-machine, or interactive versus scheduled runs.
```

---

## Writing that sounds like you

```text
Rewrite this so it reads like I wrote it. Same facts, same meaning.
Cut the AI-sounding vocabulary and the tidy three-part structures. No em dashes.
Keep the tone [professional / casual / somewhere in between].
```

If the result is wrong in a specific way, say how: "too many commas", "too casual", "too stiff". That tells the model more than "make it better".

---

## Work summaries and time tracking

```text
Summarize my calendar events and sent emails for [DATE RANGE], one section per day.
Group each day's items by client, inferring the client from names and subjects.
Format for entering into a time card: client, short description, estimated duration.
Mark anything you had to guess so I can correct it.
```

---

## Choosing models and plans

```text
I use AI for [LIST OF TASKS]. I do roughly [N] sessions a day, some scheduled or unattended.
Compare staying on a flat subscription with paying per token through an API. Show me where the break-even is and what usage numbers I should track to decide.
Include any tools in my workflow that require an API key rather than a subscription login.
```

See [Model access: subscriptions vs API](../README.md#model-access-subscriptions-vs-api).
