---
name: session-recap
description: Recap the session by the user's requests, with goals, results, surprises and pending work. Use for a recap, summary, "what did we do", or catch-up.
---

# Session recap

Assume the reader forgot the session. Write plainly from the user's side. Name changes by what the user sees or hears, not by internal labels or code names. If a term is unavoidable, explain it in a few plain words.

Cover the whole session, including work before any context summary. If the summary is thin, read the transcript. Check repo facts against the Git log and files rather than relying on memory. Call work merged, live or passing only with direct evidence of that result.

## Format

**【Tasks】** Give each distinct user request 1 numbered entry in the user's words. Combine similar housekeeping requests across turns into 1 entry. For example, group splitting commits, pushing and tagging a release and a later hotfix, and investigating release delays. Keep the product changes separate and give each release's result in the grouped entry.

Put 1 status icon after each title, with no text: ✅ done, 🏃 running, ❌ failed or rejected, ⏳ needs the user's decision, 👀 needs the user's attention. Start with the main ask, then order by user importance. Leave out upkeep they did not ask for, such as merges, restarts, cleanup or worktree removal. Mention it under Might surprise you only if it changed something they would notice. For each:
- **TLDR:** 1 line on what the user wanted and why.
- **Before:** starting situation or problem.
- **Done:** main actions, briefly.
- **Result:** current state, numbers where available (scores, timings, test counts, sizes), commits or branches, and file locations. Put to-dos only in Pending.

State every failed or rejected request's verdict, including within grouped entries. Drop chatter.

**【Might surprise you】**: number facts the user may not expect, such as side effects, moved files, regressions, default decisions or unasked work. Omit this if empty. Put related questions and to-dos only in Pending.

**【Pending】**: build from the session, memory notes, backlog or roadmap such as a "Waiting on you" list, and trials or review index such as "Open for the owner". Keep every open item. Omit empty groups and number the items in each group:
- **🏃 Running:** work in progress and what happens when it finishes.
- **⏳ Needs your decision:** include only decisions that move the user's goals forward. Check earlier user decisions before raising a question. State what the workflow does today and any limits that affect the options. Use 1 concrete example to show what the user would see under each option. Ask the question and give your pick. A test or helper's side question belongs here only if it blocks a goal. Usually skip app settings and small choices the user hasn't had time to try, such as who else gets a feature or how often it runs. Raise at most one occasionally.
- **👀 Needs your attention:** things to watch, listen to, test or clear, with paths.
- **🎯 Next:** current stage and remaining steps, then future roadmap stages, 1 line each. Name each state briefly. Do not repeat other items.

Put each open item in 1 place. A combined ask such as "try a group call and judge the subtitles" is 1 item, not a decision plus an attention item. Before sending, merge repeats.

Use the 3 headings exactly as shown, brackets included. Use tables for metrics, links for files (`[name](path)`), and digits. Keep each task to a few lines and the recap readable in minutes.
