# Anthropic Rules — Sources and Detail

Read this when you need the reasoning behind a rule in SKILL.md, or when the user challenges a choice.

Sources (checked Dec 2026):
- Anthropic, "Prompting best practices" — docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview
  (the consolidated living reference; the old per-technique pages now redirect here)
- Anthropic, Claude Code best practices — code.claude.com/docs (section: "What you can stop doing")
- Anthropic, "Prompt Engineering for Business Performance" — anthropic.com/news
- Community field reports that match the docs: the Prompt Pyramid reels (Mohamed Nabil @mnabilai66, Dec 2026; Omkar Satpute, Jack Roberts, Nishant Chahar, Nov 2026) and the Outcome-Task-Context-Format framework.

## 1. Be clear and direct

Anthropic: "Claude responds well to clear, explicit instructions. Being specific about the output you want can help enhance results. If you want Claude to do more than the task strictly requires, explicitly request it rather than relying on the model to infer this from vague prompts."

Practical test from the docs: show the prompt to a colleague with minimal context and ask them to follow it. If they cannot, the prompt is not clear enough.

Example from the docs:
- Less effective: "Create an analytics dashboard"
- More effective: "Create an analytics dashboard. Include as many relevant features and interactions as possible. Go beyond the basic requirements."

## 2. Add context, and explain the why

Context is what Claude cannot guess: audience, purpose, where the output will be used, constraints, background documents.

Explaining the *reason* behind an instruction matters because Claude generalizes from the motivation. Example: "Keep it under 150 words because it will be read aloud by a text-to-speech engine" works better than "be concise", because Claude understands *why* brevity matters and applies it consistently.

For long inputs (20k+ tokens), Anthropic's tests found putting documents at the top and the query at the end improved quality by up to 30%. Ask Claude to extract relevant quotes first, before answering from long context.

## 3. Use examples — 3 to 5, relevant, diverse, structured

Anthropic: "Examples are one of the most reliable ways to steer Claude's output format, tone, and structure."

- **Relevant:** mirror the actual use case closely.
- **Diverse:** cover edge cases and vary enough that Claude does not pick up unintended patterns.
- **Structured:** wrap in `<example>` tags, several inside `<examples>`, so Claude can distinguish examples from instructions.
- Quantity: 3–5 for best results. One real example is far better than zero; ten near-identical examples are worse than three diverse ones.

Anthropic also suggests asking Claude to evaluate your examples for relevance and diversity, or to generate more from your initial set.

## 4. Structure with XML tags

"XML tags help Claude parse complex prompts unambiguously, especially when your prompt mixes instructions, context, examples, and variable inputs."

- Use consistent, descriptive tag names across prompts.
- Nest tags when content has a natural hierarchy (documents inside `<documents>`, each inside `<document index="n">` with `<source>` and `<document_content>`).
- Named tags in the docs: `<instructions>`, `<context>`, `<input>`, `<example>` / `<examples>`, `<documents>` / `<document>`, `<quotes>`, `<thinking>` / `<answer>`.

## 5. Give Claude a role

A role in the system prompt focuses behaviour and tone. Even one sentence helps: "You are a senior security engineer reviewing code for vulnerabilities."

Do not write a paragraph of role backstory. One line of role + what to focus on is enough.

## 6. Say what to do, not what not to do

Positive instructions are followed more reliably than lists of prohibitions. If something must be avoided, state it once, plainly, with the reason — then move on to what *should* happen.

## 7. Avoid over-prescriptive / aggressive language

ALWAYS, NEVER, CRITICAL, IMPORTANT in caps, and "you MUST" are old-model habits. On current models they mostly cause over-application of a rule. If a rule keeps getting missed, the fix is usually a shorter prompt, a check, or (in Claude Code) a hook / deny rule — not louder text.

## 8. Thinking and effort (current models)

Newer Claude models use adaptive thinking: Claude decides how much to think based on the effort setting and the complexity of the question. General instructions ("think thoroughly") often beat hand-written step plans. Multishot examples shape the model's thinking.

Manual chain-of-thought ("reason, then answer in `<answer>` tags") is a fallback when thinking is off. On the newest models a prompt asking for visible reasoning in `<thinking>` tags may be declined.

Prefilling the last assistant turn is unsupported from Claude 4.6 onward (400 error). Replacements named in the docs: structured outputs, tool enums for classification, explicit "no preamble" instructions, moving continuations into the user turn.

## 9. Claude Code specifics

From Anthropic's Claude Code best practices page:

- **Tell Claude what it cannot see.** It reads the repo. Write down only what it cannot find there: exact test/lint commands, misleading code, decisions made outside the repo, things corrected twice. Keep CLAUDE.md under ~200 lines.
- **Give it a check to run.** A test command, a build exit code, a linter, a script that diffs output against a fixture. Without a check, Claude stops when the work looks done.
- **Hard rules belong in enforcement, not in prose.** Deny rules and hooks hold in every permission mode; a prompt line does not.
- **When you do not know what you want, interview first.** "Interview me until you could write the spec, then write it to SPEC.md." Then start a fresh session to build from that file.
- **"Be ambitious" still earns its place.** It tells Claude you want empty states, error states, and follow-on work, not the smallest thing that passes.
- **Action, not suggestion.** "Fix", "add", "change", "refactor", "implement" get work done. "Can you suggest" gets suggestions.
- **Decompose large tasks.** Break them into steps, verify each step, and use plan mode for complex work.

## 10. The Prompt Pyramid (community synthesis, matches the docs)

From the Dec 2026 reels (Mohamed Nabil, Omkar Satpute, Jack Roberts, Nishant Chahar). Four layers, in order:

1. **GOAL / Outcome** — state what finished looks like, not the steps. Audience + action they should take.
2. **RESEARCH** — have Claude find the best way before starting (best practice, best framework, best examples in the field).
3. **INTERVIEW** — let Claude ask questions ("Who is it for?", "What counts as done?") until it truly understands.
4. **EXAMPLE** — paste one real example of good work, so Claude knows the quality bar.

This skill implements the Pyramid as Steps 2–4 of its workflow (Goal in the rebuild, Research as an instruction inside the optimized prompt, Interview as Step 2, Example as part of the rebuild). The Pyramid is a teaching shorthand, not an Anthropic publication — say so if the user asks.

A related community framework, Outcome–Task–Context–Format, says the same thing in four pillars and is used for the diagnosis table in SKILL.md.

## 11. Prompt chaining

Break complex tasks into sequential prompts, each building on the previous response. The common pattern in the docs: draft → review against criteria → refine, each as its own step. Use this when one prompt would have to do three different jobs.

## 12. What the numbers in other guides mean

Some prompt-improvement guides quote "30% accuracy increase on classification" or "40% fewer iteration cycles". Those are illustrative figures from Anthropic's testing at time of publication, for specific tasks. They are NOT a promise for any given prompt. This skill never quotes a percentage improvement for a rewritten prompt.
