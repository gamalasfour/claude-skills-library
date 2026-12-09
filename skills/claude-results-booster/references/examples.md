# Before / After Examples

## Example 1 — Analysis (numbers)

**Request:** "What did we spend last quarter?"

**First draft (weak):**
> "You spent about $12,000 last quarter, mostly on software."

Problems found in critique: no source, no breakdown, "about" hides that the number was guessed, no date range, no comparison.

**Verified version:**
> "Q3 2026 (Jul 1 – Sep 30): $12,480 total.
> Software $7,900, travel $2,800, office $1,780.
> Up $1,240 vs Q2, all of it software.
> Checked: recomputed from the 3 monthly statements; parts add to the total."

What changed: exact range, breakdown, comparison, and a check line. The number is now usable.

## Example 2 — Code fix

**Request:** "Fix the login bug."

**First draft (weak):**
A code change with no test, no file named, no proof it works.

**Critique:** no reproduction, no test command, no scope limit — the fix might work, or might break something else.

**Verified version:**
- File changed: `src/auth/refresh.ts` only.
- A failing test was written first, it failed before the fix and passes after it.
- Check run: `npm test -- src/auth` exits 0.
- Delivered with the test, not just the fix.

## Example 3 — Writing (landing page)

**First draft (weak):**
Generic headline, generic benefits, no audience, no call to action.

**Critique:** a reader cannot tell in 5 seconds what this is, who it is for, or what to do next. No real customer words. No objection handled.

**Verified version:**
Headline names the outcome, sub-headline names how it works, 3 benefits in one sentence each, 2 real customer quotes, answers to the 3 most common objections, and one clear call to action: "Book your free call". Checked against the 5-second test before delivery.
