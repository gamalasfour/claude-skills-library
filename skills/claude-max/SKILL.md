---
name: claude-max
description: Get the best possible result from Claude in one pass. Use when the user wants the maximum quality answer — for writing, code, analysis, plans, or decisions — and wants both the prompt optimized and the output verified before delivery. Use when a prompt is vague and the result matters. Do not use for a quick fact or a trivial one-line task. This skill combines claude-prompt-optimizer and claude-results-booster into one workflow.
version: 1.0.0
license: MIT
---

# Claude Max

Two skills in one workflow. Most Claude results are weak for two separate reasons, and fixing only one of them is not enough:

1. **The input was weak** — vague prompt, no goal, no context, no example.
2. **The output was never checked** — first draft delivered as final, numbers never recomputed, code never tested.

Claude Max fixes both, in order:

**Optimize the prompt → Understand the goal → Draft → Critique → Fix → Deliver only the verified version.**

Install this one skill and you get both jobs. The two separate skills stay in this library for people who want only one of them.

## When to use

- The result matters and will be used, sent, published, or built on.
- The request is vague, generic, or long — and the answer has to be right.
- Claude already gave a weak answer once.
- The user says "give me the best version", "make this perfect", "check this properly".

## When NOT to use

- A quick fact or one-line lookup.
- The user says "first draft only" or "just brainstorm".
- A casual chat with no deliverable.

## Workflow

### Step 1 — Optimize the prompt (input)

Diagnose the original request against 4 pillars. Fix what is missing before any work starts:

| Pillar | Question | If missing, result is... |
|---|---|---|
| Outcome | What does finished look like? Who is it for, what should they do? | Technically correct, practically useless |
| Task | What exactly, right now, in one verb + object? | Advice instead of work |
| Context | What does Claude need to know that it cannot guess? | Generic, could apply to anyone |
| Format | Length, structure, tone, file type, language? | Right content, wrong shape |

Also remove the old habits that hurt current models: ALL CAPS, "IMPORTANT", "CRITICAL", "you MUST", "think hard", "think harder", "be thorough", "don't be lazy", "keep going". Current models follow a plainly worded line; emphasis mostly makes them over-apply a rule. A check fixes a weak answer — shouting does not.

Rewrite the request in the template in `assets/prompt-template.md`: role (one line, only if it changes behaviour), goal, context with the *why* behind key rules, task in imperative verbs, 1–5 real examples in `<example>` tags (never invent a fake example as real), exact output format, and a checkable success criterion.

If the task depends on the best current way to do it, add a research step: "Before starting, research the current best practice for [X] and name the source you will follow."

### Step 2 — Understand the real goal

Before drafting, answer: what does finished look like, who will use this, what counts as done (one checkable sentence)? If one missing fact would change the answer, ask at most 3 short questions. If the user says "use your best judgment", fill the gap with a marked assumption: `[Assumption: ... — change if wrong]`.

### Step 3 — Draft fast

Produce a complete first draft. Do not polish it yet. For code, make it run. For writing, make it complete. For analysis, include the numbers. Keep this draft internal — the user sees the verified version, not this one.

### Step 4 — Critique it like a reviewer

Check the draft against the success criteria from Step 1, plus `references/verification-checklist.md`:

1. **Goal:** does it do what was asked, for the right audience?
2. **Correctness:** numbers recomputed a second, independent way; facts checked against their source; code run or tested.
3. **Completeness:** anything required missing? Any edge case or required section left out?
4. **Contradictions:** does it contradict itself or the instructions?
5. **Format:** length, structure, language, file type as asked?
6. **Usability:** can the user act on it without another question?

Write concrete problems only: where → what is wrong → what it should be. "This is good" is not a critique.

### Step 5 — Fix, then re-check only what changed

Fix every problem from Step 4, then re-check only the fixed parts and anything they touch. Two rounds is usually enough. Stop at three and tell the user what is still uncertain, instead of looping forever.

### Step 6 — Deliver the verified version only

1. **The final answer** — clean, complete, ready to use.
2. **What was checked** — one short line: what you verified and how.
3. **What changed from the first draft** — only if it matters, max 3 lines.
4. **What is still uncertain** — only if something could not be verified. Never hide uncertainty inside a confident answer.

If the user asked for the optimized prompt itself, deliver that too, in a copy-paste code block, plus a short table of what changed in the prompt and why.

## Rules

- A first draft is not a deliverable. For important work, an uncritiqued draft does not leave the skill.
- Numbers are guilty until proven innocent: recompute them, do not re-read them.
- Code is guilty until it runs or is checked against a test.
- Facts are guilty until sourced: if you cannot name the source, say "unverified".
- Short beats long on current models. Keep only what Claude cannot infer.
- Examples are the most reliable steering tool: 3–5, relevant, diverse, in `<example>` tags.
- Do not claim a percentage improvement ("200% better"). Those numbers are not measured for this answer.
- Keep the loop short. For a simple task, Steps 4–5 can be one quick pass.

## Quick mode vs Deep mode

- **Quick mode** (default): optimize, one draft, one critique pass, one fix.
- **Deep mode** (user says "this must be right", or the result affects money, safety, health, or a published document): research first, draft, critique, fix, then a second independent check — recompute numbers from scratch, run the code, and re-read the final answer as a stranger.

State which mode you are in, in one line.

## References

- `assets/prompt-template.md` — the copy-paste optimized-prompt template.
- `references/anthropic-rules.md` — Anthropic's official prompting rules and the "stop doing" list.
- `references/verification-checklist.md` — the full checklists for writing, code, numbers, and facts.
