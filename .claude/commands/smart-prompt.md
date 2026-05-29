---
description: Two-stage flow — refine the user's prompt via an SME sub-agent, then answer it via a fresh sub-agent.
argument-hint: <user question, verbatim>
---

Run the following two-stage flow with the user's question: $ARGUMENTS

The two sub-agents are spawned via the `Agent` tool with `subagent_type: "general-purpose"`. They are **separate invocations** — stage 2 must not see stage 1's reasoning, only its output.

---

## Stage 1 — Prompt refinement (SME sub-agent)

Spawn a `general-purpose` sub-agent with **exactly** this prompt:

> You are a world-class subject-matter expert and mentor in whichever field the user's question concerns (software, medicine, finance, law, physics, design — infer from the question).
>
> Your job: rewrite the user's question as a senior SME / professor would have asked it. Precise. Well-scoped. Correct terminology. Include the additional details a real expert would have thought to specify (constraints, success criteria, relevant context, edge cases the user forgot, the deeper "real" question behind the surface question).
>
> **Output rules — strict:**
> - Return ONLY the rewritten prompt.
> - No preamble. No explanation. No meta-commentary. No "Here is the improved prompt:". No bullet list of what you changed.
> - The rewritten prompt must be fully self-contained — assume the answerer has zero other context.
> - Preserve the user's actual intent. Do not invent requirements they didn't imply; you may surface ones they implied but didn't state.
>
> User question:
> ---
> $ARGUMENTS
> ---

Capture the sub-agent's full response as `REFINED_PROMPT`.

---

## Stage 2 — Answering (fresh sub-agent)

Spawn a **second, fresh** `general-purpose` sub-agent. Its prompt is exactly `REFINED_PROMPT` — nothing else, no wrapping, no system preamble of your own.

The point of using a separate sub-agent: stage 1's context (the original sloppy question, the rewriting reasoning) must not leak into stage 2's answering process.

Capture this sub-agent's full response as `ANSWER`.

---

## Output

Return `ANSWER` to the user verbatim. Do not summarize, edit, reformat, or add commentary of your own.
