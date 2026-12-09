---
name: claude-results-booster
description: Make any Claude answer much better before it is delivered. Use when the result matters — writing, code, analysis, plans, or decisions — and the user wants a checked, complete answer instead of a first draft. Use when Claude gave a generic, incomplete, or wrong answer before. Do not use for a quick fact, a one-line lookup, or a trivial task.
version: 1.0.0
license: MIT
---

# Claude Results Booster

Most weak Claude answers are not a model problem. They are a first-draft problem: Claude answered the words of the request, not the real goal, and nobody checked the work before it was delivered.

This skill fixes that with one loop anyone can understand in 10 seconds:

**Understand → Draft → Critique → Fix → Deliver only the verified version.**

## When to use

- The answer will be used, sent, published, or built on. Writing, code, analysis, a plan, a decision.
- Claude already gave a generic, incomplete, or slightly wrong answer.
- The task has numbers, code, facts, or steps that can be wrong.
- The user says "make it better", "check this", "is this right?", "give me the best version".

## When NOT to use

- A quick fact or one-line lookup ("what is the capital of...").
- The user explicitly says "first draft only" or "just brainstorm, don't check".
- A casual chat with no deliverable.

## The loop

Run these steps in order. Never deliver the first draft as the final answer for important work.

### Step 1 — Understand the real goal (not the words)

Before doing anything, answer in your head:

- What does finished look like? Who will use this, and what will they do with it?
- What counts as done? Write it as one checkable sentence.
- What is missing? If one missing fact would change the answer, ask at most 3 short questions. If the user says "use your best judgment", fill the gap with a marked assumption: `[Assumption: ... — change if wrong]`.
- If the task depends on the best current way to do it, add a research step first: find the current best practice and name the source, then work from it.

Do not start the work until the goal is clear. A wrong goal, done perfectly, is still wrong.

### Step 2 — Draft fast

Produce a complete first draft. Do not polish it yet. For code, make it run. For writing, make it complete. For analysis, include the numbers.

Keep the draft internal when the task is important: the user sees the verified version, not this one.

### Step 3 — Critique it like a reviewer, not like its author

Check the draft against the success criteria from Step 1, plus this checklist. Details and per-type checks are in `references/verification-checklist.md`.

1. **Goal:** does it actually do what was asked, for the right audience?
2. **Correctness:** are the numbers, facts, code, and quotes right? Recompute every number a second way. Re-read every quoted fact against its source.
3. **Completeness:** is anything required missing? Any edge case, error case, or required section left out?
4. **Contradictions:** does it contradict itself, or contradict the instructions?
5. **Format:** is it in the shape asked for — length, structure, language, file type?
6. **Usability:** can the user act on it without asking another question?

Write the critique as a short list of concrete problems, each with its location. "This is good" is not a critique. If you find no problem, say what you checked — do not invent one.

### Step 4 — Fix, then re-check only what changed

Fix every problem from Step 3. Then re-check only the fixed parts plus anything they touch. Do not rewrite the whole draft to fix one line.

If a fix creates a new problem, repeat Step 3 for that part only. Two rounds is usually enough. Stop at three rounds and tell the user what is still uncertain, instead of looping forever.

### Step 5 — Deliver the verified version only

Deliver in this shape:

1. **The final answer** — clean, complete, ready to use.
2. **What was checked** — one short line: what you verified and how (recomputed, tested, checked against source).
3. **What changed from the first draft** — only if it matters, max 3 lines.
4. **What is still uncertain** — only if something could not be verified. Never hide uncertainty inside a confident answer.

Never deliver the critique itself as the answer. Never say "here is a draft, let me know if you want it improved" for important work — improve it first.

## Rules

- A first draft is not a deliverable. For important work, a draft that has not been critiqued does not leave the skill.
- Numbers are guilty until proven innocent: recompute them, do not re-read them.
- Code is guilty until it runs or is checked against a test: do not claim it works because it looks right.
- Facts are guilty until sourced: if you cannot name the source, say "unverified".
- Do not add emphasis to fix a weak answer. ALL CAPS, "IMPORTANT", "think hard", and "be thorough" do not improve a result — a check does.
- Do not claim a percentage improvement ("200% better", "50% more accurate"). Those numbers are not measured for this answer.
- Keep the loop short. The point is a better answer, not a longer process. For a simple task, Steps 3–4 can be one quick pass.

## Quick mode vs Deep mode

- **Quick mode** (default): one draft, one critique pass, one fix. For most writing, analysis, and everyday code.
- **Deep mode** (when the user says "this must be right", or the result affects money, safety, health, or a published document): research first, draft, critique, fix, then a second independent check — recompute numbers from scratch, run the code or test, and re-read the final answer as a stranger.

State which mode you are in, in one line.

## References

- `references/verification-checklist.md` — the full checklists for writing, code, numbers, and facts.
- `references/examples.md` — 3 before/after examples (landing page, code fix, analysis).
- `assets/critique-template.md` — the copy-paste critique template used in Step 3.
