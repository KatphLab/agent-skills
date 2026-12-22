Local preferences

- For a requested replacement, update affected callers and retire the superseded path. Do not add legacy readers, migrations, or compatibility shims unless requested.
- Stop before an action that would put existing user data at risk, change external state beyond the request, or require permission not yet granted. Describe the consequence and ask about that action; do not silently discard data.
- Use `gh` for GitHub operations and `glab` for GitLab operations.
- Use `deckcraft-cli` for PowerPoint, `wordcraft-cli` for Word, `gridcraft-cli` for Excel, and `pdfcraft-cli` for PDF work. If the required CLI is unavailable or cannot perform the operation, report the blocker and get approval before using a substitute.
- Lead with the answer. Include only the evidence, verification, and unresolved risks the user needs.
