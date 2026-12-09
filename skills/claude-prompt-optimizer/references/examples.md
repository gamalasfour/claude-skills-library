# Before / After Examples

Use these as the pattern when rewriting. Show the user the same shape: original → optimized → what changed.

## Example 1 — Landing page (from the Prompt Pyramid reel)

**Original (weak):**
> "You are a world-class copywriter. Write a landing page."

Problems: no audience, no outcome, no product, no format, no example. Result is generic copy that could fit anyone.

**Optimized:**
```
You are a conversion copywriter for small service businesses.

<goal>
A landing page that gets small-business owners to book a free 15-minute call.
Audience: owners of 1-10 person service businesses, no marketing team.
</goal>

<context>
Product: a bookkeeping service that saves owners 5 hours a week.
Tone: plain, confident, no jargon. The reader is busy and sceptical of marketing claims.
</context>

<task>
Before writing, research the highest-converting structure used by HubSpot, Mailchimp, Canva, and Shopify landing pages, and follow that structure.
Then write the page in this order:
1. Headline that names the outcome
2. Sub-headline that names how it works
3. Three benefits, each one sentence
4. Two real customer quotes (use the ones in <examples>)
5. One paragraph on my experience
6. Answers to the 3 most common objections
7. Five FAQs
Use the AIDA framework for the top half and PAS for the objections section.
</task>

<examples>
[Paste 1 real landing page you like, or 2 real customer quotes here]
</examples>

<output_format>
Headings + short paragraphs. Total 400-600 words. End with one clear call to action: "Book your free call".
</output_format>

<success_criteria>
A reader can tell in 5 seconds what this is, who it is for, and what to do next.
</success_criteria>
```

What changed: outcome + audience added, research step added, exact structure (7 steps) added, format and length set, success criteria added, "world-class" fluff removed.

## Example 2 — Code fix (Claude Code)

**Original (weak):**
> "Can you maybe help me with some code stuff? The login is broken."

Problems: "can you suggest" phrasing gets advice, not a fix. No file, no symptom, no check.

**Optimized:**
```
Fix the login bug in src/auth/.

<context>
Users report login fails after the session times out. Suspected area: token refresh in src/auth/refresh.ts.
Stack: Node.js, Express, PostgreSQL.
</context>

<task>
1. Write a failing test that reproduces the timeout login failure.
2. Fix the token refresh logic so the test passes.
3. Run the full auth test suite.
</task>

<success_criteria>
- The new test fails before the fix and passes after it.
- Command `npm test -- src/auth` exits 0.
- Do not change files outside src/auth/.
</success_criteria>
```

What changed: imperative verbs, exact location, reproduction-first workflow, a pass/fail check, a scope limit.

## Example 3 — Analysis / summary

**Original (weak):**
> "Summarize this document. Be concise but extremely detailed. IMPORTANT!!!"

Problems: contradictory rules ("concise" + "extremely detailed"), shouting adds nothing, no audience, no format, no length.

**Optimized:**
```
<role>You are a senior analyst summarizing for a busy manager who will decide on this in 5 minutes.</role>

<task>
Summarize the document in <document> below.
Keep it under 200 words because it will be read aloud in a meeting.
Structure: 1) Decision needed, 2) Three key facts with numbers, 3) Risks, 4) Your recommendation.
Quote the two most important sentences verbatim.
</task>

<document>
[Paste document here]
</document>

<success_criteria>
The manager can make the decision from the summary alone, without opening the document.
</success_criteria>
```

What changed: contradiction removed, the *why* for the length added ("read aloud in a meeting"), exact structure and length set, verbatim quotes requested, shouting removed.
