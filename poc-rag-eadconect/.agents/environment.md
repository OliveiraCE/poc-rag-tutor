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

The Git root contains:

```text
.devcontainer/
poc-rag-eadconect/
```

The devcontainer is configured to open the workspace inside the application folder:

```text
/workspaces/${localWorkspaceFolderBasename}/poc-rag-eadconect
```

When running application commands from the PoC folder, use:

```bash
pip install -r requirements.txt
```

When running dependency or Docker build commands from the Git root, reference the PoC path explicitly:

```bash
pip install -r poc-rag-eadconect/requirements.txt
```
