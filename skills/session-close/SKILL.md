---
name: session-close
description: Tidy session notes, clean the workspace, prepare Git history when needed, and hand off to a fresh agent.
disable-model-invocation: true
---

Run these steps in order. Carry approvals forward.

1. **Tidy.** Follow `session-tidy/SKILL.md`. Save its brief for the end.
2. **Workspace.** Follow `cleanup-workspace` for the current workspace. Keep its approved inventory.
3. **History.** If the repo has a push-prep skill such as `prepare-for-push`, follow it, including its approval rules. Include this session's doc edits. Push only if the user asks. Of the old backup refs it lists, remove only those approved for removal in step 2. Record the rest for next time.
4. **Handoff.** The user chose to close. Start `session-handoff/SKILL.md` at the kickoff. Save it in project notes. Link to the open-work record and lasting notes without repeating them. Include the current tip hash as the next session's baseline. Commit the tested kickoff and other note edits under project rules (for example, in a private tip), or report them as uncommitted.
5. **Brief.** Use `session-tidy`'s brief format. Include workspace and history changes and the kickoff path.
