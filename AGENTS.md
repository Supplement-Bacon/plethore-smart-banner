# AGENTS.md

Single source of truth for any AI coding agent (Claude Code, Cursor, Codex, Gemini CLI, Copilot, …) working in this repository. `CLAUDE.md` only imports this file (`@AGENTS.md`); edit only `AGENTS.md`.

This repository does not mount the shared `.aidd` context submodule: everything an agent needs is in this file, `aidd_docs/memory/` and `.claude/delivery.md`.

This repository is **public**: never write an infrastructure identifier (AWS account, role, bucket, distribution) in any file.

## Project context

All project docs, memory, and plans live in `aidd_docs/`. How a ticket is delivered here (checks, review points, what is out of bounds) is in `.claude/delivery.md`. Plans under `aidd_docs/tasks/` are historical records.

## Memory Management

Project docs, memory, specs, and plans live in `aidd_docs/`.

### Project memory

<aidd_project_memory>
@aidd_docs/memory/architecture.md
@aidd_docs/memory/codebase-map.md
@aidd_docs/memory/coding-assertions.md
@aidd_docs/memory/deployment.md
@aidd_docs/memory/project-brief.md
@aidd_docs/memory/vcs.md
</aidd_project_memory>

- If the block above is empty, run `ls -1tr aidd_docs/memory/` and read each file.
