---
name: rewrite-git-history
description: Rewrite Git history safely. Use to edit messages, squash or reorder commits, or move a branch start.
---

# Rewrite Git History

## 1. Show the plan

Read the user's request and repo rules. List local and remote branches, worktrees, merges and uncommitted work. If novel branches depend on shared writing skills, read [Novel branches and shared skills](references/novel-branches.md) before planning.

Show what will change. Include the proposed commit order, messages, squash groups, branch points and dates where relevant. If the user asked only for analysis or a plan, stop there. Build and apply the rewrite only with the user's approval.

## 2. Back up and build a copy

Back up original history, refs, metadata and uncommitted work outside the working tree. Test that the backup restores, including symbolic refs such as `HEAD`. Keep original Git objects. Do not prune.

Build in a separate repo. Save the old-to-new commit map and undo steps.

## 3. Check the rewrite

- Keep branch names, branch-tip files, feature branches and archive refs unless the plan changes them. Keep staged, unstaged and untracked work in every worktree.
- For a message edit, use the map to compare each commit's files and parents. Confirm only the requested message text changed.
- Read every commit in a squash. The final diff can hide a change a later commit undid. Squash commits that together deliver one logical outcome. Keep independent outcomes in separate commits. Check each squash ends with the expected files. Explain planned changes to intermediate versions. Keep the original commits recoverable from the backup.
- Write messages from final diffs in repo style. After moving commits, remove claims that are wrong or redundant.
- Check new branch points and commit details that should carry over. Keep author and committer dates and time zones unless the user approves a date change. Record old and new values for every changed date.

## 4. Apply and report

Check that refs, worktree files and indexes still match the backup. Move only approved refs and make Git check their old IDs. If anything moved, stop and recheck the plan. Leave worktree files and indexes intact.

Push only with user permission. Use an atomic push with explicit leases for expected old remote IDs. If a lease fails, stop. Check remote branch tips after pushing. Keep local-only branches local unless the user asks to publish them.

Report branch-layout changes, changed commit IDs and dates, checks, push status, and paths to the backup, map and undo steps.
