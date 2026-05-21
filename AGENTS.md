# AGENTS.md

## Purpose

This is the workspace entrypoint for agents started at the Git root.

Use progressive disclosure: read this file first, then open only the referenced context files needed for the current task.

## Workspace Shape

- `./`: Git root. Contains workspace-level context, devcontainer files, Docker ignore rules, and the PoC folder.
- `.devcontainer/`: development container configuration for the workspace.
- `.agents/`: workspace-level agent context and routing documents.
- `poc-rag-eadconect/`: Python PoC application. This folder has its own `AGENTS.md` and task-specific context in `poc-rag-eadconect/.agents/`.

## Always Follow

- Do not print, commit, or expose `.env` values.
- Do not commit user-provided materials from `poc-rag-eadconect/data/materials/`.
- Do not commit generated ChromaDB data from `poc-rag-eadconect/chroma_db/`.
- Keep user-facing product responses in Portuguese.
- Prefer small, scoped changes that match the existing project structure.
- If the task touches PoC behavior, read `poc-rag-eadconect/AGENTS.md` before editing application files.

## Progressive Context Loading

Load only the smallest useful set:

| Task Type | Read |
| --- | --- |
| How to navigate context | `.agents/onboarding.md` |
| Workspace layout and runtime architecture | `.agents/architecture.md` |
| Coding and documentation conventions | `.agents/conventions.md` |
| Test expectations and manual checks | `.agents/testing-strategy.md` |
| Git root, commits, ignores, and PR hygiene | `.agents/git-workflow.md` |
| ChromaDB and local data persistence rules | `.agents/database-rules.md` |
| PoC implementation work | `poc-rag-eadconect/AGENTS.md` |

When a task is inside `poc-rag-eadconect/`, treat that folder as the application root for commands and relative paths.

## Command Context

Use the Git root for repository operations:

```bash
git status --short
```

Use the PoC folder for Python application commands:

```bash
cd poc-rag-eadconect
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Use the Git root for devcontainer build context tasks because `.devcontainer/` lives outside the PoC folder.

