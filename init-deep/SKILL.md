---
name: init-deep
description: Create or refresh a repository’s root AGENTS.md and scoped guides for complex subdirectories. Use when asked to run deep init or document a codebase for coding agents.
---

# Deep init

Produce the smallest hierarchy of `AGENTS.md` files that tells the next agent where to work, what to run, and which local rules matter. File listing, reading, and editing are enough. If the agent cannot write, return proposed edits instead.

## Inputs

Use the requested repository, otherwise the current project. Accept options as flags or plain language:

- Default: update existing guides in place; add guides where warranted.
- `--create-new`: read existing guides first, then draft a fresh hierarchy. Preserve human instructions and managed blocks. Identify obsolete guides and confirm their removal before deleting anything; never bulk-delete first.
- `--max-depth=N`: limit guide locations to N directory levels below the root (default 3; 0 means root only). Inspect deeper source as needed for evidence, but leave deeper guides untouched.

## 1. Discover the project

Inventory project-owned files, including relevant hidden configuration. Skip dependencies, generated output, caches, nested checkouts and version-control internals. Read applicable existing instruction files, including `CLAUDE.md`, before proposing edits. Treat other instruction formats as context, not additional write targets. Do not replace symlinks or write outside the project.

Trace the path from build manifests and CI jobs to entry points, core modules and tests. Record the working directory for each useful command. Look for rules a contributor could not infer from the language alone. Verify claims using actual paths, config, imports, definitions and callers. Use symbol navigation or structural search when available; otherwise search and read files directly. Mark unavailable measurements as unknown. Large independent areas can be explored in parallel, but a single agent can do every step.

## 2. Choose guide locations

Always include the root. For each eligible directory, add the points for each verified condition once. Count direct project files and subdirectories for the layout metrics; inspect the local module for symbol metrics.

| Condition | Points |
|---|---:|
| More than 20 files | 3 |
| More than 5 subdirectories | 2 |
| More than 70% of its files are source code | 2 |
| Has its own configuration and conventions | 1 |
| Has a module boundary, e.g. a package manifest or public entry point | 2 |
| More than 30 declared symbols | 2 |
| More than 10 exports | 2 |
| More than 20 references to a central export | 3 |

Above 15: create a guide. At 8–15: create one only for a distinct domain with local guidance. Below 8: cover the directory in its parent. Unknown metrics earn no points; do not invent counts. Record a short reason for each selected location. A low score is not grounds to remove an existing guide in update mode.

## 3. Write root first, then children

At the root, explain what the project does and route common tasks to real paths. Include verified build, run and test commands, key entry points and project-specific constraints. Add a compact symbol map when it helps navigation; omit empty sections. Aim for 50–150 lines, not a quota.

In each child, include only what changes there: local entry points, commands, conventions or pitfalls. For example, if CI runs a package’s tests from that package directory, put the exact command and working directory in its guide rather than repeating the root setup. Aim for 30–80 lines or fewer. If nothing differs from the parent, do not create a filler guide.

In update mode make targeted edits. Preserve accurate hand-written content, local policy and unrelated work. Flag unresolved conflicts rather than silently choosing a rule. Do not change code, configuration, or other documentation.

## 4. Verify and report

Read the proposed hierarchy from root to leaf. Check that paths and symbols exist and commands match project scripts or CI. Do not claim commands were executed unless they were. Remove generic advice and parent/child duplication. Inspect the changes: only intended guides should differ, and repeating an update on unchanged inputs should not cause churn.

Report the mode, depth, directories analyzed, and guide paths grouped as created, updated or unchanged. Note proposed removals, skipped measurements or unresolved questions if they affect the result.
