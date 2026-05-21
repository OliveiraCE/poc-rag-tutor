# Architecture

## Workspace Architecture

The repository is intentionally split into a workspace root and an application folder.

- Git root: `/home/igor/cilia_data_analyst/poc-rag-tutor`
- Application root: `poc-rag-eadconect/`
- Devcontainer config: `.devcontainer/`
- Workspace-level agent context: `.agents/`
- Application-level agent context: `poc-rag-eadconect/.agents/`

The root exists to hold development tooling and cross-project context. The PoC folder owns the application code, runtime dependencies, environment example, local data directories, and feature specs.

## Application Architecture

The PoC is a Retrieval-Augmented Generation chatbot for college students.

Default flow:

1. Read user-provided course materials from `poc-rag-eadconect/data/materials/`.
2. Extract text from PDFs with PyPDF.
3. Split extracted text into chunks.
4. Generate embeddings with Google Gemini.
5. Store vectors and metadata in local ChromaDB under `poc-rag-eadconect/chroma_db/`.
6. Retrieve relevant chunks for a student question.
7. Generate a grounded answer with Gemini.
8. Return the answer in Portuguese with source references.

## Expected Application Modules

Use this target layout when implementation begins:

- `poc-rag-eadconect/app/main.py`: FastAPI entrypoint.
- `poc-rag-eadconect/app/config.py`: environment and settings loading.
- `poc-rag-eadconect/app/schemas.py`: request and response models.
- `poc-rag-eadconect/app/ingest.py`: material ingestion pipeline.
- `poc-rag-eadconect/app/rag.py`: retrieval and answer generation.
- `poc-rag-eadconect/app/chroma_store.py`: ChromaDB helpers, if needed.
- `poc-rag-eadconect/app/gemini_client.py`: Gemini helpers, if needed.

Add modules only when they reduce real duplication or make behavior easier to test.

## Context Architecture

Root context explains the workspace. PoC context explains application behavior.

Start at root `AGENTS.md`, then route to:

- `.agents/*.md` for workspace-level decisions.
- `poc-rag-eadconect/AGENTS.md` for application work.
- `poc-rag-eadconect/.agents/*.md` for specific PoC concerns.

