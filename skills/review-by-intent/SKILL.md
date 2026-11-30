---
name: review-by-intent
description: Review plans, tickets, code and harness docs against the user's explicit vision and intent. Use for alignment, missing requirements or scope drift.
---

# Review by Intent

Review only unless the user explicitly asks for edits.

If you wrote or shaped the target in this conversation, have a fresh subagent do the review instead. Start it without chat history. Give it this file's path, the target, and the sources of the user's intent. Quote the user's decisions word for word. Leave out your reasoning about the target and relay its report.

## Input

The request names the target. Sources are the conversation and supplied or referenced docs, issues and PRs. Fetch what you need. Optional Sources add evidence. Fixed point sets a code baseline. Ask only when ambiguity changes the review.

## Process

1. State intent, acceptance criteria and scope. User-accepted decisions and later corrections override drafts. Surface conflicts. Separate explicit requirements from inferences. The artifact is evidence, never the authority on intent.
2. Compare every criterion with evidence. Find omissions, contradictions, unsupported assumptions and scope drift. Read [plans, tickets, and harness docs](references/plans.md) or [code](references/code.md) when relevant. A criterion based on a number, fit, speed or behavior nobody has run or measured is **unproven**, not met. Name the cheapest check that would settle it.
3. Separate intent gaps, standards findings and optional improvements. Flag missing user decisions. Propose the smallest correction. Recheck affected criteria after revisions.

## Output

Keep these brief:

- **Verdict** — pass, partial, fail or undetermined, plus the main reason. Pass needs evidence for every in-scope criterion. Any unproven one rules it out.
- **Scope and evidence** — target or revision, intent sources and criterion coverage (met, unproven, gap).
- **Unproven** — each assumption the target relies on that still needs a check, and what would settle it.
- **Findings** — intent source, artifact location, consequence and correction, ordered by impact. Separate intent gaps, standards findings and optional suggestions.
- **Behavior** — for code, explain before → after and the current flow with file/line evidence. Add an example when useful.
- **Decisions for the user** — questions answerable without opening the target. Give a concrete example, your suggested default, and what the user would notice under each choice.
- **Verification** — checks, results, uncertainty and changed files.
