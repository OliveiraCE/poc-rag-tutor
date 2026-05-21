# Onboarding

## Principle

Use progressive disclosure. Start with the smallest useful context, then load only the files needed for the current task.

Do not read every project document by default.

## Entry Point

Always start with:

- `AGENTS.md`

That file is the routing layer for workspace-level context.

Then, for application work, read:

- `poc-rag-eadconect/AGENTS.md`

Detailed task-specific context is split between:

- `.agents/` for workspace, Git, devcontainer, and cross-cutting rules.
- `poc-rag-eadconect/.agents/` for PoC application behavior.

## Context Loading Flow

1. Read the user request.
2. Identify the task type.
3. Open only the matching context files.
4. Stop loading context once you can act safely.
5. If implementation details are still unclear, load the next most specific document.

## Task Routing

| Task | Load |
| --- | --- |
| Workspace structure and context routing | `.agents/architecture.md` |
| Coding, documentation, and RAG conventions | `.agents/conventions.md` |
| Git root, ignored data, commit hygiene | `.agents/git-workflow.md` |
| Test expectations across the workspace | `.agents/testing-strategy.md` |
| ChromaDB and local persistence rules | `.agents/database-rules.md` |
| Project goal, MVP, non-goals | `poc-rag-eadconect/.agents/project-context.md` |
| Behavior changes or feature planning | `poc-rag-eadconect/.agents/sdd-guidelines.md` |
| FastAPI, Python modules, API shape | `poc-rag-eadconect/.agents/backend-guidelines.md` |
| PDF ingestion, chunks, retrieval, citations | `poc-rag-eadconect/.agents/rag-guidelines.md` |
| Gemini chat or embeddings | `poc-rag-eadconect/.agents/google-gemini.md` |
| Env vars, secrets, local setup | `poc-rag-eadconect/.agents/environment.md` |
| Tests and manual checks | `poc-rag-eadconect/.agents/testing.md` |
| Future UI work | `poc-rag-eadconect/.agents/frontend-guidelines.md` |

## Stop Rules

Stop loading more files when:

- The relevant constraints are clear.
- The files to edit are identifiable.
- Verification steps are known.
- No provider, security, or data-handling decision is ambiguous.

## Escalation Rules

Load additional context only when the task touches:

- Secrets or `.env`.
- User materials in `poc-rag-eadconect/data/materials/`.
- ChromaDB persistence in `poc-rag-eadconect/chroma_db/`.
- Gemini model behavior.
- RAG grounding or citations.
- Public API behavior.
- Test strategy.

## Default Assumptions

- Git root is the workspace root.
- Application code lives in `poc-rag-eadconect/`.
- `.devcontainer/` lives at the Git root, not inside the PoC folder.
- User-facing responses should be in Portuguese.
- Gemini is the default provider for chat and embeddings.
- RAG answers must be grounded in retrieved materials.
- If the materials do not support an answer, say the information was not found.
