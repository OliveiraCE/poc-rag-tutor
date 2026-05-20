# Backend Guidelines

## Stack

The current backend stack is:

- Python
- FastAPI
- Uvicorn
- Google Gemini API
- Google GenAI SDK
- ChromaDB
- PyPDF
- python-dotenv

Dependencies are listed in `requirements.txt`.

## Module Layout

Prefer this structure:

- `app/main.py`: creates the FastAPI app and registers routes.
- `app/config.py`: loads and validates settings from environment variables.
- `app/schemas.py`: Pydantic request and response models.
- `app/ingest.py`: ingestion command and material parsing.
- `app/rag.py`: vector search and answer generation.
- `app/chroma_store.py`: ChromaDB client and collection helpers, if needed.
- `app/gemini_client.py`: Google Gemini API client helpers, if needed.

Keep modules small. Add helper modules only when they remove real duplication or make the flow easier to test.

## API Guidelines

Start with:

- `GET /health`: returns basic service status.
- `POST /chat`: receives a student question and returns an answer with sources.

Suggested `/chat` response shape:

```json
{
  "answer": "string",
  "sources": [
    {
      "file": "string",
      "page": 1,
      "chunk_id": "string"
    }
  ]
}
```

## Coding Style

- Use explicit function names.
- Use type hints for public functions.
- Prefer structured metadata objects over encoded strings.
- Keep comments short and useful.
- Avoid broad exception handling unless the response remains actionable.
- Keep user-facing messages in Portuguese.

## Error Handling

- If configuration is missing, fail early with a clear error.
- If no materials are indexed, return a clear message instead of pretending to answer.
- If retrieval returns weak context, explain that the answer was not found in the materials.
