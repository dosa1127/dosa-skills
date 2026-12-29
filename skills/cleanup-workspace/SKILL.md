---
name: cleanup-workspace
description: Clean up a workspace. Scan stale files and worktrees, consolidate project material, and safely prune approved leftovers.
---

# Cleanup Workspace

Make the workspace and project knowledge usable. Review each project or topic. Judge material by its purpose, value and dependencies. Who made it does not matter. Consolidate, reorganize and prune. Do not merely archive.

Look for test-run leftovers, redundant reports, handoffs and transcripts, obsolete scaffolding, abandoned experiments, duplicate working copies, reproducible processing material, and excess workflow output. Keep useful knowledge in concise notes, then recycle the excess. Keep cleanup paperwork minimal.

## Scope and context

Start with the requested scope, or the current repo if none is given. Include hidden, ignored and non-repo paths in inventories and citation checks. Read local instructions, relevant project notes and earlier cleanup records. Carry unresolved holds forward, but reinventory before proposing another batch.

For a Codex worktree scan, inspect `~/.codex/worktrees` and `~/.codex/worktrees-archive`. Leave chats, settings and secrets alone. Compare folders on disk with each owning repo's `git worktree list --porcelain`. Before proposing cleanup, inspect folders Git does not list for leftover files and name markers.

Also check the OS temp folder for names this project's scripts create. List test browsers and servers whose parent process has exited, with their PIDs. Stop only those you started.

If project notes or notebooks show it uses Dima, read Dima's skill and notebook index. Include relevant Dima material in scope and follow its storage, coordination and review rules.

A scan is read-only and ends with the inventory. If the user asked only for a scan, list the proven junk there and stop. Write a cleanup record only when the user asks or approves a batch. Use the project's notes location if it has one. Repair references when reorganizing.

## Preserve

- Explicit user intent, verbatim where useful.
- Current project state, decisions and reasons, open questions, reusable lessons, meaningful failures and limits.
- Every distinct deliverable, including ugly and rejected versions, so the project's evolution remains demonstrable.
- Keep comparison baselines, the latest kept runs per scenario, and runs a kept note cites as evidence. Test and eval output is reproducible only if a rerun gives the evidence review needs. For nondeterministic runs, keep the inputs, outputs, judgments and run records behind meaningful results. A saved score alone is not enough. Review regenerable derivatives separately for recycling.
- Creative output and what made it: test and experimental versions, user documents, editable media and manuscripts, prompts, workflows, seeds, settings and source text.
- Tests needed by kept software and examples that explain meaningful failures.

A correction can share a listing with its original. Retain both if the earlier result explains a decision, carries feedback or changed what someone saw. For near matches, compare the changed passage or behavior and show the kept example before proposing removal. A hidden listing grants no permission to recycle.

## Proven junk

A project can carry the user's standing yes to clear proven junk. Look for it in its instructions and decision record. With it, clear these 3 kinds right after the scan, without asking, and report each path. Without it, offer them as 1 batch. Send files to the trash, not to a project's staging folder.

1. **Empty test folders:** a whole folder directly inside a scratch or temp folder, named for a test, check or smoke run, with no files at any depth. List with errors on: a folder you can't read is locked, not empty.
2. **Files of a passed run:** the run's saved result names this folder, says it passed, and is kept elsewhere.
3. **Finished worktrees:** the tip is an ancestor of the main branch, and `git status --porcelain --ignored` shows only what a tool rebuilds, such as `node_modules`, `.venv` or caches. Any other ignored file is unsaved work. Use the project's removal tool, even if it deletes for good; otherwise recycle the folder and run `git worktree prune`.

Each item must also pass all of these, which replace the independent review:

- Neither it nor anything inside it changed in the last day.
- No code, doc or trial note uses it or anything inside it. Cleanup notes, handoffs and archives that only list it don't count.
- No running program's command line points into it, and no lock, agent or chat claims it. A locked worktree, or one in an app's own folder (`~/.codex/worktrees`, `.claude/worktrees`), goes in the inventory unless a project rule covers it.

A check that fails or can't run puts the item in the inventory. The item itself must be fully readable. When searching for what uses it, private folders and other accounts' processes that you can't read don't fail the check: name them in the report.

## Review and cleanup

First deliver a fresh grouped inventory and changes since the last audit. Include safe cleanup candidates, protected items, unresolved cases and coverage gaps. For every group, give 1 or 2 example paths, why it belongs and what produces it if it recurs. Propose the fix at that source, such as a test that deletes its own files when it passes. List read-restricted exclusions directly. Size each top-level folder in 1 pass without following junctions or symlinks. Search all candidate names together, ignored and hidden files included: `rg -F -w -l --no-ignore --hidden -f names.txt <permitted paths>`.

Before each batch, separate reproducible scratch from changes to deliverables. Offer them as independent decisions.

- Check exact targets, kept counterparts and ownership. Check what uses every path, including app or Git records and relevant link targets, even when Git is clean or text search finds nothing. Compare full bytes and relevant metadata for suspected duplicates. Never open restricted material such as blind eval cases. Inventory it by name, size and hash only.
- Separate generated media from disposable decoding or export derivatives. Check shared stores and hardlinks. Use app lifecycle tools for managed worktrees.
- Before moving a worktree, detach it from the chat and stop session processes holding it. Give an otherwise unreferenced detached tip a ref before unregistering.
- Inventory Git worktrees, branches, backup refs and stashes. Report and preserve all uncommitted work. Back up the branch tip before rewriting its history. A private-tip amend can skip this backup.
- For completed trials, verify every change landed on the intended target. Compare patches and resulting files after a squash or rebase. Check the whole removal batch for commits losing their last reference. Keep active dependencies, unique evidence and unresolved changes. Once verified and approved, delete the local trial branches directly without creating recovery refs. Apply the same checks to existing trial recovery refs named for removal.
- Record each ref's full name and hash. Require explicit approval for any uncontained tip. Delete only if the tip still matches, then verify the retained work.
- Keep the newest 2 backup refs per branch by commit date and the newest pre-rewrite backup. Remove older backups or other non-trial refs only when a kept ref contains their commits and no doc or skill protects them.
- Keep the newest 2 backups of each app database or folder. Offer the older ones once you have checked that no doc protects them and nothing in them is the only copy.
- Record paths, hashes and reasons. Get independent review.

For files, use recoverable trash (Recycle Bin, Trash) or the user's chosen recovery method. Never permanently delete files or empty the trash. The 1 exception is a finished worktree. If no recoverable disposal exists, hold that batch. Size each batch to the trash's free room on that drive: overflow silently purges its oldest items. On Windows, read the limit live (`MaxCapacity`, in MB per volume, under `HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\BitBucket\Volume`). Windows can also report success and permanently delete a whole folder because 1 path inside it is 260 characters or longer, so measure the longest path in each target first and hold those. Probe targets for access first and list denied paths with the command that restores it. Databases, container volumes and other stores have no trash: drop only what a documented recipe rebuilds, and dump the rest first and ask. If the OS offers permanent deletion or any approved contents changed, stop that batch. Verify the actual recoverable items by original path and content, then reopen the affected work.

Scratch named at creation under explicit standing cleanup approval can reuse its task note as inventory and receipt. The same checks apply: purpose ended, findings kept, dependencies, independent review and recovery. Apart from proven junk, standing approval covers only its stated scope, never old folders.

Beyond proven junk, apply only the paths and groups the user approves from the inventory. Complete those without asking again. Ask about additions or reclassifications. Record unresolved items in the cleanup record.

After cleanup, update relevant notes. Report what you consolidated, reorganized and recycled, plus what remains unresolved. Qualify overlapping sizes and hardlinks. Give free space before and after: recycling, or staging on the same drive, frees nothing until emptied.
