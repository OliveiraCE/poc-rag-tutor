# Conventions

## Language

- Keep user-facing product behavior in Portuguese.
- Agent context files may be in English when they are primarily operational instructions.
- API error messages shown to students should be clear and actionable in Portuguese.

## Documentation

- Use progressive disclosure. Do not duplicate every rule in every file.
- Root `.agents/` files describe workspace-wide context.
- `poc-rag-eadconect/.agents/` files describe PoC-specific implementation context.
- Persistent specs for meaningful behavior changes live in `poc-rag-eadconect/docs/specs/`.

## Python Code

- Prefer explicit function names and type hints for public functions.
- Keep modules small and focused.
- Use Pydantic models for API request and response shapes.
- Prefer structured metadata over encoded strings.
- Avoid broad exception handling unless the response remains actionable.
- Add short comments only where they clarify non-obvious behavior.

## RAG Behavior

- Use retrieved course context for answers.
- Do not answer from model knowledge when retrieved context is insufficient.
- Preserve source metadata during ingestion.
- Do not invent files, pages, citations, disciplines, topics, or sources.

## Environment And Secrets

- Keep real secrets only in `poc-rag-eadconect/.env`.
- Document placeholders in `poc-rag-eadconect/.env.example`.
- Do not print `.env`, API keys, raw materials, prompts, embeddings, or ChromaDB contents in logs.

