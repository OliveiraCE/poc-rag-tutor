# Git Workflow

## Repository Root

The Git root is:

```text
/home/igor/cilia_data_analyst/poc-rag-tutor
```

Run Git commands from the root unless a task specifically concerns only the PoC folder.

## Ignore Rules

The repository should not track:

- `.env` or `.env.*` files, except `.env.example`.
- User-provided materials in `poc-rag-eadconect/data/materials/`.
- Generated ChromaDB data in `poc-rag-eadconect/chroma_db/`.
- Python caches, test caches, virtual environments, logs, and local temp output.

## Change Hygiene

- Check `git status --short` before and after meaningful edits.
- Keep commits focused on one coherent change.
- Do not revert unrelated work in a dirty tree.
- Do not move context files between root and PoC unless the task is specifically about context organization.
- When changing devcontainer behavior, keep the build context and `.dockerignore` aligned.

## Commit And PR Notes

When summarizing changes, call out:

- Files added or changed.
- Whether changes are root-level tooling/context or PoC application behavior.
- Verification performed.
- Any skipped verification and why.

