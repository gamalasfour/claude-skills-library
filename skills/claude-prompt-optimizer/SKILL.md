---
name: claude-prompt-optimizer
description: Transform any vague, long, or generic prompt into a short, high-performing Claude prompt. Use when the user asks to improve, rewrite, optimize, fix, or shorten a prompt for Claude, Claude Code, or claude.ai, when a prompt returns generic or weak results, or when the user pastes a prompt and asks for the best version of it. Combines Anthropic's official prompting guidance with the Prompt Pyramid (Goal, Research, Interview, Example).
version: 1.0.0
license: MIT
---

# Claude Prompt Optimizer

Turn a weak prompt into one Claude can actually execute well — short, outcome-first, with the missing context filled in and the noise removed.

## When to use

- User pastes a prompt and says "improve it", "make it better", "optimize it", "fix it".
- A prompt gives generic, vague, or wrong results.
- User wants a reusable prompt template for a repeated task.
- User wants the prompt in a different mode: chat (claude.ai), coding (Claude Code), or API.

## When NOT to use

- The user only wants an answer to their question, not a better prompt. Answer it.
- The prompt is already specific, complete, and working. Say so, do not rewrite for the sake of it.
- The user asks for a skill, a document, or code — build that instead.

## Core principles (Anthropic's own guidance)

These are not opinions. They come from Anthropic's "Prompting best practices" (docs.claude.com) and Claude Code best practices (code.claude.com). Full detail with sources is in `references/anthropic-rules.md`.

1. **Outcome first, steps second.** State what finished looks like, not how to do it. Claude works backwards from the goal and makes better choices downstream. "Booked-call landing page for small-business owners" beats "write a landing page, add a navbar, make it blue".
2. **Be clear and direct.** Treat Claude like a brilliant new employee with no context. Test: could a colleague with minimal context follow this prompt? If not, add the missing context. Say what to do, not what not to do.
3. **Explain the why, not just the what.** A reason lets Claude generalize when it must judge. "Keep it under 150 words because it will be read by a text-to-speech engine" beats "be concise".
4. **Examples are the most reliable steering tool.** 3–5 examples, relevant, diverse, covering edge cases, wrapped in `<example>` / `<examples>` tags. One real example of good work sets the quality bar better than ten rules.
5. **Structure with XML tags.** `<role>`, `<goal>`, `<context>`, `<task>`, `<instructions>`, `<examples>`, `<output_format>`, `<success_criteria>`. Consistent tag names, nested when there is a hierarchy. This stops Claude mixing instructions with content.
6. **Short beats long on current models.** Do not overload the prompt with contradictory rules ("be concise" + "be extremely detailed"). Keep only what Claude cannot infer.
7. **Give Claude a check.** A definition of done it can verify: a test command, a checklist, a word count, a required section. Without a check, Claude stops when the work *looks* done.

### What to STOP doing (Claude Code docs, "What you can stop doing")

Remove these from the original prompt, do not carry them into the rewrite:

- ALL CAPS, "IMPORTANT", "CRITICAL", "you MUST", "ALWAYS / NEVER" everywhere. Current models follow a plainly worded line; emphasis mostly makes Claude over-apply the rule.
- "Think hard", "think harder", "think step by step", "be thorough", "don't be lazy", "keep going". Effort is a setting now, not a phrase. On newer models these are ordinary text.
- "Continue" as a fix for a weak prompt. Diagnose the missing piece instead.
- Describing things Claude can already see (file layout, repo structure in Claude Code). Keep only what it cannot find by reading the repo.

## Workflow

Follow these steps in order. Do not skip diagnosis, and do not invent missing facts.

### Step 1 — Diagnose the original prompt (30 seconds)

Score it against the 4 pillars. Note exactly what is missing:

| Pillar | Question | If missing, result is... |
|---|---|---|
| Outcome | What does finished look like? Who is it for, what should they do? | Technically correct, practically useless |
| Task | What exactly, right now, in one verb + object? | Advice instead of work |
| Context | What does Claude need to know that it cannot guess? | Generic, could apply to anyone |
| Format | Length, structure, tone, file type, language? | Right content, wrong shape |

Also flag: vague verbs ("help me with", "do something about"), contradictory rules, missing audience, missing success criteria, no examples, and any banned habit from the list above.

If the prompt is for code, also check: file paths named? Exact symptom / expected behaviour? Test or check command given? Imperative verbs ("fix", "add", "refactor") instead of "can you suggest"?

### Step 2 — Interview, but only if something is truly missing

Do NOT ask questions when the answer is in the prompt or can be safely assumed. Ask only when a missing answer would change the output.

- Ask at most 5 short questions, in one message.
- Good questions: audience, what counts as done, format/length, one real example, constraints (deadline, tools, tone).
- If the user says "just optimize it" or "use your best judgment", do not interview. Fill gaps with clearly marked assumptions: `[Assumption: audience is ... — change if wrong]`.
- The Prompt Pyramid name for this step is **Interview**: let Claude ask until it understands, before it starts.

### Step 3 — Research (only when it helps)

If the task depends on "the best way" — a framework, a current API, a design pattern, a code library — add a research step to the optimized prompt itself:

> "Before starting, research the current best practice for [X] and name the source you will follow. Then build from that."

Do not research inside this skill unless the user asked for it. The optimized prompt should carry the research instruction, so the run that uses it does the research fresh.

### Step 4 — Rebuild the prompt

Write the optimized prompt in the user's language, unless they ask for another language. Keep it as short as the task allows. Use the template in `assets/prompt-template.md`.

Structure, in this order:

1. **Role (one line, only if it changes behaviour):** "You are a senior [role] with [expertise]."
2. **Goal / Outcome:** what finished looks like + who it is for + what they should do next.
3. **Context:** background, audience, constraints, and the *why* behind key rules. Long documents go here, before the task.
4. **Task:** one imperative sentence. Verb + number + thing + criteria. Then numbered steps, only if order matters.
5. **Examples:** 1–5 real examples if the user supplied any, or a placeholder `[Paste one real example of good output here]`. Never invent a fake example and present it as real.
6. **Output format:** exact shape — headings, length, file type, table vs prose, language.
7. **Success criteria / check:** how Claude (and the user) will know it is done. A checklist, a test, a word count.
8. **Constraints:** only hard limits that matter. Plain language, no shouting.

For Claude Code, add: exact file paths, the command that verifies the work (test / build / lint), and "do not change files outside [scope]".

For a chat prompt, keep it to one screen where possible. If the optimized prompt is longer than the original, you have failed — explain why, or cut it.

### Step 5 — Verify before delivering

Run the colleague test: read the optimized prompt as a stranger. Can you execute it with no extra questions? If not, fix it, do not ship it with a note saying "you may need to clarify".

Then deliver in this exact shape:

1. **The optimized prompt** — in a single copy-paste code block, ready to paste into Claude.
2. **What changed and why** — a short table: Problem in original → Fix → Why it matters (one line each, max 5 rows).
3. **Questions left (if any)** — only the ones that would change the result. If none, say "No open questions — assumptions are marked in the prompt."

Never deliver only the explanation without the copy-paste prompt. Never deliver only the prompt without saying what you fixed.

## Output rules

- Optimized prompt language = original prompt language, unless the user asks otherwise.
- Explanation language = the user's language.
- Do not add "IMPORTANT", ALL CAPS, "think hard", or "be thorough" to the optimized prompt.
- Do not claim a percentage improvement ("200% better", "30% more accurate"). Those numbers are not measured for this prompt.
- If the original prompt was in Arabic, keep the optimized prompt in Arabic, with English technical terms as the user wrote them.
- If the user supplies an example, keep it verbatim inside `<example>` tags. Do not rewrite their example.

## Quick mode vs Interview mode

- **Quick mode** (default when user says "just fix it"): diagnose, assume, rebuild, deliver. No questions.
- **Interview mode** (when user says "ask me first" or the goal is unclear): run Step 2 before Step 4, then rebuild. State which mode you are in, in one line.

## References

- `references/anthropic-rules.md` — full Anthropic rules, the "stop doing" list, and the Prompt Pyramid mapping.
- `references/examples.md` — 3 before/after rewrites (landing page, code fix, analysis).
- `assets/prompt-template.md` — the copy-paste template used in Step 4.
