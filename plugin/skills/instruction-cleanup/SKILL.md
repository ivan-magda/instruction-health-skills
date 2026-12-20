---
name: instruction-cleanup
description: Audit a project's oversized instruction files and propose a smaller set of rules. Use for a requested cleanup across CLAUDE.md, AGENTS.md or project rules, especially when instructions repeat or exceed the project budget.
---

# Instruction Cleanup

Work in three phases. Use only the repository scope the user supplied. Do not inspect private memory, user profiles or chat history. Keep the user's edits intact. This edition operates on request without automatic reminders or temporary flags.

## 1. Audit

Inventory the relevant root and nested project instructions, scoped rules, imports and project skill descriptions. Count lines and characters per file. Distinguish content that loads each session from content read for a specific path or task. Count shared imports once and flag cycles. If the tool's loading behavior is unclear, mark the estimate and its assumptions.

Report a table with path, line count, character count and loading conditions. Give a total for the always-loaded portion. Identify duplicate rules and contradictions. Treat 200 lines per root file as a planning target, not a hard limit. Present the audit before proposing changes. Stop here for an audit-only request.

## 2. Plan

For each section, ask what concrete mistake its removal could cause.

- Keep essential commands, project-wide constraints and costly pitfalls in the root file. Check what a fresh session could miss after context compaction.
- Scope local conventions by directory or file type. Put procedures in skills and reference material in docs.
- Replace large imports with a short pointer that says when to read the target. For example, “Before changing a migration, read `docs/migrations.md`.”
- Keep one owner for each rule. Propose deleting obsolete content only when you can explain why it is safe.

Show the source section, proposed action, destination, replacement wording and expected savings. Choose five to ten distinctive terms from the original as verification probes, or fewer for a small project. Include a build command, a critical warning and an example of a moved topic when available.

Wait for approval of the plan before editing. Treat partial approval as permission for the named items alone. Ask about conflicting rules rather than guessing which should survive.

## 3. Implement and verify

Create the approved destination files first. Move content, shorten the original instructions and add the planned pointers. Only change agreed files. Apply the guardian checklist to any deviation and get approval before expanding the plan.

Look up each probe in the edited project. A moved topic passes when both the destination and a discoverable pointer or skill description exist. A search hit in an orphaned file fails. Check critical warnings inline, resolve broken links and restore anything lost before reporting completion.

Report the before and after budgets using the same counting rules. Include each probe, where a new session will find it, unresolved questions and the list of changed files. Do not claim a reduction for files you could not measure.
