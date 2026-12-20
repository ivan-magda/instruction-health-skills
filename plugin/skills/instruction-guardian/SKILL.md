---
name: instruction-guardian
description: Review a proposed change to a project instruction file such as CLAUDE.md, AGENTS.md or a scoped rule. Use when the user asks whether a new instruction belongs in the project or where to put it.
---

# Instruction Guardian

Review one proposed edit before writing it. Use the project files the user identified. Keep private memory, conversation history, user profiles and unrelated directories out of the review. Never change instructions for future sessions on your own initiative.

## Six checks

1. **Measure the file.** Count its lines and estimate the space the change adds. Treat 200 lines as a working budget for a root guide. If the file is near that budget, suggest what to condense before adding more.
2. **Find the existing owner.** Compare the proposed text with the relevant project rules, parent and nested instruction files, code, configuration and docs. If a rule exists, point to it or update its single authoritative copy.
3. **Name the mistake.** Describe a specific error someone would make without the instruction. Keep an essential build command or a data-loss warning visible. Skip information a reader can recover from the code without risk.
4. **Choose the destination.** Keep short project-wide constraints in the root file. Put local conventions in the nearest relevant guide or a path-scoped rule. Give a repeated procedure its own skill. Move long examples, tables and background to a document.
5. **Write a small change.** Show the exact wording, target path and reason. Give each instruction one or two lines. A link should say when to follow it, for example “Before adding a route, read `docs/routes.md`.”
6. **Check loading cost.** A file import may load the entire document on each session. Prefer a plain pointer for occasional use. Check that the target exists and critical warnings remain visible without following it.

## Return a decision

Recommend keeping, shortening, moving or skipping the text. Include the line count, the mistake to prevent and the proposed edit. If the user asked for advice, stop there. Make only requested edits and report the resulting diff. For bulk work, propose an instruction-cleanup audit.

If the user approved a cleanup plan in this conversation, apply the checklist to deviations from that plan. Stop before expanding the agreed scope. This edition has no automatic reminders or flag files.
