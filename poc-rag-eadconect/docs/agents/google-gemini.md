# Google Gemini API

Load this file when a task touches model calls, embeddings, Google API configuration, or provider-specific behavior.

## Provider Decision

Use the Google Gemini API as the default provider for:

- Chat answer generation.
- Text embeddings for RAG.

Use the official Python package:

```bash
pip install google-genai
```

The package is already listed in `requirements.txt`.

## Environment Variables

Use these variables:

- `GEMINI_API_KEY`
- `GEMINI_EMBEDDING_MODEL`
- `GEMINI_CHAT_MODEL`

Do not use legacy OpenAI variable names in new code.

## Recommended Defaults For The PoC

Use:

- `GEMINI_EMBEDDING_MODEL=gemini-embedding-2`
- `GEMINI_CHAT_MODEL=gemini-3.5-flash`

Keep these configurable through environment variables. Do not hardcode model names inside business logic.

## Custom RAG Path

The default implementation path for this PoC is:

- Extract text locally with PyPDF.
- Chunk text locally.
- Generate embeddings through Gemini.
- Store embeddings in local ChromaDB.
- Retrieve chunks from ChromaDB.
- Send retrieved context to Gemini for answer generation.

This keeps metadata and source handling explicit, which is useful for a college-materials chatbot.

## Gemini File Search Alternative

Google Gemini also provides File Search, a managed RAG tool that can upload, chunk, index, retrieve, and cite documents.

Do not switch to Gemini File Search without an explicit decision. It changes:

- Storage ownership.
- Ingestion flow.
- Metadata behavior.
- Cost and quota assumptions.
- How citations are extracted.

File Search may be evaluated later if the PoC needs managed indexing, multimodal retrieval, or simpler operations.

## Official References

- Gemini API quickstart: https://ai.google.dev/gemini-api/docs/quickstart
- Gemini embeddings: https://ai.google.dev/gemini-api/docs/embeddings
- Gemini File Search: https://ai.google.dev/gemini-api/docs/file-search
