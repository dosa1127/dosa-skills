---
name: cleanup-workspace
description: Clean up a workspace. Scan stale files and worktrees, consolidate project material, and safely prune approved leftovers.
---

# Cleanup Workspace

Make the workspace and project knowledge usable. Review each project or topic. Judge material by its purpose, value and dependencies. Who made it does not matter. Consolidate, reorganize and prune. Do not merely archive.

Look for test-run leftovers, redundant reports, handoffs and transcripts, obsolete scaffolding, abandoned experiments, duplicate working copies, reproducible processing material, and excess workflow output. Keep useful knowledge in concise notes, then recycle the excess. Keep cleanup paperwork minimal.

## Scope and context

Start with the requested scope, or the current repo if none is given. Include hidden, ignored and non-repo paths in inventories and citation checks. Read local instructions, relevant project notes and earlier cleanup records. Carry unresolved holds forward, but reinventory before proposing another batch. Inspect new and unclassified material.

For a Codex worktree scan, inspect `~/.codex/worktrees` and `~/.codex/worktrees-archive`. Leave chats, settings and secrets alone. Compare folders on disk with each owning repo's `git worktree list --porcelain`. Before proposing cleanup, inspect folders Git does not list for leftover files and name markers.

If project notes or notebooks show it uses Dima, read Dima's skill and notebook index. Include relevant Dima material in scope and follow its storage, coordination and review rules. Otherwise follow the project's existing documentation and storage rules.

A scan is read-only and ends with the inventory. Write a cleanup record only when the user asks or approves a batch. Use the project's notes location if it has one. Repair references when reorganizing.

## Preserve

- Explicit user intent, verbatim where useful.
- Current project state, decisions and reasons, open questions, reusable lessons, meaningful failures and limits.
- Every distinct deliverable, including ugly and rejected versions, so the project's evolution remains demonstrable.
- Keep comparison baselines, the latest kept runs per scenario, and runs a kept note cites as evidence. Treat test and eval output as reproducible only if regeneration preserves the evidence needed for review. For nondeterministic runs, retain the original inputs, outputs, judgments and execution records needed to replay or investigate meaningful results. A saved score or report alone is insufficient. Review regenerable derivatives separately for recycling.
- Creative output, including test and experimental versions, user documents, character profiles, storyboards, images, video, audio, manuscripts, editable deliverables, corresponding prompts, workflows, seeds, settings and important source text.
- Tests needed by kept software and examples that explain meaningful failures.

A correction can share a listing with its original. Retain both if the earlier result explains a decision, carries feedback or changed what someone saw. For near matches, compare the changed passage or behavior and show the kept example before proposing removal. A hidden listing grants no permission to recycle.

## Review and cleanup

First deliver a fresh grouped inventory and changes since the last audit. Include safe cleanup candidates, protected items, unresolved cases and coverage gaps. For every group, give 1 or 2 example paths and why it belongs. List read-restricted exclusions directly. Keep it fast. Get each top-level folder's size and count in 1 native pass, such as `robocopy <dir> NUL /L /S /BYTES /NJH /NFL /NDL`. Search all candidate names together. Pass permitted files explicitly to `rg -F -w -l -f names.txt`.

Before each batch, separate reproducible scratch from changes to deliverables. Offer them as independent decisions.

- Check exact targets, kept counterparts and ownership. Check what uses every path, including app or Git records and relevant link targets, even when Git is clean or text search finds nothing. Compare full bytes and relevant metadata for suspected duplicates. Never open restricted material such as blind eval cases. Inventory it by name, size and hash only.
- Separate generated media from disposable decoding or export derivatives. Check shared stores and hardlinks. Use app lifecycle tools for managed worktrees.
- Before moving a worktree, detach it from the chat and stop session processes holding it. Give an otherwise unreferenced detached tip a ref before unregistering.
- Inventory Git worktrees and their uncommitted changes, branches, backup refs and stashes. Back up the branch tip before `prepare-for-push`, squashing or reordering commits. A private-tip amend can skip this backup.
- Keep the newest 2 backup refs per branch by the dates of the commits they point to. Always keep the newest backup made before a history rewrite, even if it falls outside those 2. Other refs are candidates only when a kept ref contains their commits and no doc or skill marks them to keep. Record each ref's name and hash before removing it. An uncontained ref needs explicit inventory approval. Never discard uncommitted work. Report it.
- Record paths, hashes and reasons. Get independent review.

Use the native Windows Recycle Bin or platform recoverable trash. Never permanently delete or empty it. If no recoverable disposal exists, hold that batch. If the OS offers permanent deletion or any approved contents changed, stop that batch. Verify the actual recoverable items by original path and content, then reopen the affected work.

For scratch named at creation and covered by explicit standing cleanup approval, reuse its task note for the compact inventory and receipt. Apply the same dependency, independent-review and recovery checks. Confirm its purpose ended and useful findings remain. Standing approval covers only its stated scope. It cannot classify old folders after the fact.

Apply only the paths and groups the user approves from the inventory. Complete those without asking again. Ask about additions or reclassifications. Record unresolved items in the cleanup record.

After cleanup, update relevant notes. Report what you consolidated, reorganized and recycled, plus what remains unresolved. Qualify overlapping sizes and hardlinks. Recycling does not free disk space.
