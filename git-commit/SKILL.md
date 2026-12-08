---
name: git-commit
description: Create Git commits on request, including /commit. Skip for message-only requests.
license: MIT
allowed-tools: shell(git:*)
---

# Git commit

## Group and commit

- Review staged and unstaged changes together. Group by purpose, not by file or type: a bug fix and its regression test belong in the same `fix` commit; an unrelated docs edit gets a separate `docs` commit.
- Stage only the files or hunks for one group, verify the staged diff, then commit. Put prerequisites first. Report each commit hash and subject.
- Do not split or unstage changes from an in-progress Git operation. Finish a resolved merge with Git’s prepared message; stop on unresolved conflicts or other pending operations.

## Message format

Follow repository rules first. Otherwise use `<type>(<scope>): <summary>`, for example `fix(parser): accept empty input`. Scope is optional. Use an imperative summary and keep the subject to 72 characters, with no trailing period. Add a body only when the reason or impact needs explanation. Mark breaking changes with `!` before the colon or a `BREAKING CHANGE:` footer.

| Type       | Use for                                     |
| ---------- | ------------------------------------------- |
| `feat`     | New functionality                           |
| `fix`      | Bug fixes                                   |
| `docs`     | Documentation only                          |
| `style`    | Formatting only, no behavior changes        |
| `refactor` | Code restructuring without behavior changes |
| `perf`     | Performance improvements                    |
| `test`     | Standalone test changes                     |
| `build`    | Build system or dependencies                |
| `ci`       | CI configuration or scripts                 |
| `chore`    | Other maintenance                           |
| `revert`   | Reverting an earlier commit                 |
