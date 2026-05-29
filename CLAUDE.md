# Smart Prompting — Project Rules

These rules apply to **every** user message in this repository. No exceptions, no shortcuts.

## The Rule

When the user asks a question or makes a request, **do not answer it directly**. Instead, invoke the `/smart-prompt` slash command with the user's exact message. That command handles the full refinement-and-answer flow and returns the final answer to present.

## Why

This repo enforces a two-stage flow:

1. The raw question is first refined by an SME sub-agent (acts like a senior professor in the relevant field) into the prompt the user *should* have asked.
2. The refined prompt is then answered by a **separate, fresh** sub-agent — isolated from stage 1 so the refinement context can't pollute the answer.

## Procedure

1. Read the user's latest message verbatim.
2. Invoke `/smart-prompt` with that message as the argument.
3. Present the command's result to the user verbatim. Do not add your own commentary, summary, or answer.

The command itself lives at `.claude/commands/smart-prompt.md`.

## Forbidden

- Answering the user's question directly without going through `/smart-prompt`.
- Skipping stage 1 ("the question seems clear enough").
- Skipping stage 2 by inlining the answer in the main conversation context.
- Editing, summarizing, or "improving" the stage 2 answer before returning it.
