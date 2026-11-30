---
name: refine-docs
description: Review or tighten skills, prompts, coding docs, guides, references, prose, and project notebooks. Distill useful findings from project records.
---

# Refine Docs

`{target}` is the user's text, file, or directory. Read applicable `AGENTS.md`. For skills, also read `skill-creator` if available. For a review, report findings only. For a refinement, edit.

## Objective

Use the fewest words a fresh agent needs to understand the intent and do the work. Preserve explicit instructions, outcomes, constraints, project details, and the user's voice. For human readers, keep the tone, explanations, and examples the audience needs.

## Preserve value

Before cutting history, keep what helps someone resume the work or make a future decision. Record what worked or failed, why, when it applies, and what remains uncertain. Credit the source. Label suspected causes.

| Keep | Cut once you've kept the findings |
| --- | --- |
| Current state, decisions and reasons, open questions, migrations still in scope | Outdated status, repeated handoffs, review paperwork |
| Reusable lessons and limits | Run narratives and transcripts |
| Prompts, settings, and source text needed to reproduce a result | Duplicate passages |
| Examples or evidence that explain a failure or support a conclusion | Near-identical examples, logs, diagnostic output |
| Checks that catch a relevant regression | One-off checks that no longer serve a purpose |

Once you've kept the findings, remove stale guidance and superseded history. Keep history when it's the point of the document or still supports a decision, question, or lesson.

## Refine

- Infer intent from the request and context. If it's unclear, state your reading. Ask only when the answer changes the work.
- Fix the existing rule first. Add instructions only for a real ambiguity, contradiction, or gap. Keep required interfaces and options. Resolve conflicting requirements against the evidence. Clarify how to pass existing checks. Keep the workflow in scope and skip exhaustive option lists. Add no new gates.
- Lead with the goal and constraints. Use plain words and one term per concept. Cut filler, obvious advice, repetition, and examples that add nothing. Keep clear original wording on close calls.
- Say what to do. Keep explicit limits and warnings that prevent likely mistakes. Preserve unrelated choices and conventions.
- Default to in-place edits. Reorder, merge, or split where it helps. Number steps that must run in order. Move detail to a reference only if that makes it easier to use.
- Give exact steps where mistakes are costly or consistency matters. Leave room for judgment elsewhere.
- Across files, check who owns each rule, where callers find it, and whether both sides expect the same inputs and results. Keep deliberate differences between roles and documents. Merge duplicates only if every agent still gets what its role needs.

## Verify

- Compare the edit with the original and the user's request. Check for lost meaning or changed behavior, even when a requirement still appears. Restore missing requirements. Cut invented scope and additions the reader can infer.
- Check that each agent can find the references and act from its own context. After cutting history, check that a fresh reader can resume the work and use its lessons.
- Run applicable checks. For complex restructuring, get an independent review if available. Fix material issues. Stop once a fresh reader can do the intended task accurately and consistently.
- For each file, say what you cut, tightened, or moved and give 1 example. Briefly report checks, open issues, and behavior changes. If the text grew, say what problem the extra words solve.
