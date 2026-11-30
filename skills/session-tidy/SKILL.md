---
name: session-tidy
description: Record in-flight work, refine session notes, and consolidate memory so work can continue.
disable-model-invocation: true
---

Run these steps in order. Skip empty steps and unavailable skills. Carry approvals forward.

0. **Rules.** Read project instructions (`AGENTS.md`, `CLAUDE.md`), memory and rule notes. Follow standing rules, approvals and read limits. Pass all three to every subagent. Never open restricted material such as blind eval cases.
1. **Open work.** List what only this session knows. Include running processes (port, PID, how they started), uncommitted or unmerged work in every worktree, experiments mid-measurement, approved tasks still to build, unanswered questions and anything left to the user. Finish quick tasks only. Stop the rest or record them in project notes.
2. **Docs.** Use the tree diff to find notes changed this session. Work from those notes, not from recall. Start at the hash in the last kickoff, or the newest pre-session backup ref if the hash is missing. Without Git, use modification times. Follow `refine-docs` to fold in lasting findings. Prune closed cases. A case is closed when the user or a recorded result closed it. Keep work waiting on the user open, including unheard clips in a parked project.
3. **Memory.** If memory persists across sessions, back up its folder to a dated copy in project notes or scratch. Use `consolidate-memory` or prune by hand. Fix stale facts, merge duplicates, and drop what the docs cover. When merging user rules, keep the user's words, ruling dates and **Why:** lines.
4. **Brief.** Use 1 line per kind of change, with a count and 1 plain example: **Cleared** (resolved items), **Pruned** (text cut), **Tightened** (text shortened or corrected), **Added/moved**, **Left for the user** (name each decision). Have every subagent report its changes in this format. Build the brief from their reports. Skip unrequested upkeep unless the user would notice the change.
