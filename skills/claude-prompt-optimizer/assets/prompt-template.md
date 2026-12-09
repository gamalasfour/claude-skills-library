# Optimized Prompt Template

Copy this, fill the brackets, delete the sections you do not need. Keep the final prompt as short as the task allows.

```
You are a [role — one line, only if it changes behaviour].

<goal>
[What does finished look like? Who is it for, and what should they do next?]
</goal>

<context>
[Background Claude cannot guess. Audience, constraints, and the WHY behind key rules.
Long documents go here, before the task.]
</context>

<task>
[One imperative sentence: verb + number + thing + criteria.]
[Numbered steps only if order matters.]
[If the best way is not obvious: "Before starting, research the current best practice for X and name the source you will follow."]
</task>

<examples>
[Paste 1-5 real examples of good output here, each in <example> tags.
If you have none, write: "No example available — follow the format in <output_format> exactly."]
</examples>

<output_format>
[Exact shape: headings, length, file type, table vs prose, language, tone.]
</output_format>

<success_criteria>
[How will you know it is done? A checklist, a test command, a word count, a required section.]
</success_criteria>
```

## Short version (chat, one screen)

Use this when the task is simple and XML would be overkill:

```
Goal: [finished result + audience + action]
Task: [verb + what + criteria]
Context: [what Claude needs to know, and why]
Format: [length, structure, tone]
Done when: [one checkable sentence]
Example: [paste one real example, or "none"]
```

## Claude Code version (add these lines)

```
Files: [exact paths, e.g. src/auth/refresh.ts]
Verify with: [exact command, e.g. npm test -- src/auth]
Do not change files outside: [scope]
```
