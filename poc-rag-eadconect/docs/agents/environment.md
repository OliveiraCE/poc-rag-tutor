# Environment

## Environment Variables

The project expects:

- `GEMINI_API_KEY`
- `GEMINI_EMBEDDING_MODEL`
- `GEMINI_CHAT_MODEL`
- `CHROMA_PATH`
- `COLLECTION_NAME`
- `MATERIALS_DIR`

`OPENAI_API_KEY`, `OPENAI_EMBEDDING_MODEL`, and `OPENAI_CHAT_MODEL` are legacy names from the first draft and should not be used for new code.

Keep real values only in `.env`.

Use `.env.example` for documentation with placeholders.

## Secrets

Never:

- Print `.env` values.
- Commit `.env`.
- Copy API keys into documentation.
- Include secrets in logs or error responses.

## Local Paths

Expected local paths:

- `data/materials/`: user-provided materials.
- `chroma_db/`: local vector database files.

Both directories may contain sensitive or generated data. Their contents should stay out of Git.

## Devcontainer Note

The devcontainer configuration is one level above this project folder.

If the workspace opens at `dev_conteiner`, install commands must reference:

```bash
pip install -r poc-rag-eadconect/requirements.txt
```

If the workspace opens at `poc-rag-eadconect`, use:

```bash
pip install -r requirements.txt
```
