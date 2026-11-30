# Novel branches and shared skills

- Find the exact writing-skill commit each novel used. Keep those commits and the commits they rely on in `main`'s first-parent history. Start each novel branch from the exact commit it used.
- Squash groups of skill-only commits when no novel uses a version in the middle. Keep each version a novel used as its own branch point. Keep unrelated docs and setup changes separate.
- Keep every novel commit's files, order, message, author, and committer. Keep novel content on the novel branches when you move shared skill history onto `main`.
- In skill commit messages, say what changed for each skill and why. Use the final diff.
- Keep the commits in date order across active branches in Fork. Keep the original dates and time zones where possible. If the user approves date changes, change non-novel dates first and record both values for every date you change.

Before applying the rewrite, compare the novel commits' file snapshots. Run `git rev-list --first-parent main` to check that `main` contains every skill version the novels used on its own line of history. Check that each novel starts from its matching commit. Check both `--date-order` and `--author-date-order` across active branches. If you also checked the order in Fork, say so separately.
