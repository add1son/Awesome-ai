# AGENTS.md

Starter instruction file for coding agents. Drop it in a repo root, edit the bracketed parts, delete what you don't need.
Claude Code reads `CLAUDE.md`, so either rename a copy or symlink: `ln -s AGENTS.md CLAUDE.md`.

## Project

- Purpose: [one line]
- Stack: [languages, frameworks]
- Run: `[command]`
- Test: `[command]`

## How to work

1. Be direct and concise. Report what changed, not a play-by-play.
2. Don't echo the request back. Don't apologize for routine corrections.
3. Prefer small, reviewable changes over sweeping rewrites.
4. Ask before anything destructive or hard to undo.

## Code style

- Clean, modular, commented where the intent isn't obvious.
- Match the existing conventions in the file you are editing.
- Scripts: variables at the top, short usage note in a header comment.

## Writing (docs, commit messages, comments)

- Plain, human wording. No filler, no robotic transitions.
- No em dashes.

## Do not

- Commit secrets, keys, or `.env` files.
- Paste client or personal data into code, tests or docs.
