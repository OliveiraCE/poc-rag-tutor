# Testing

## Baseline Verification

Before considering work complete:

- Run available tests if they exist.
- If tests do not exist, manually verify `GET /health`.
- For RAG work, test with at least one real material in `data/materials/`.
- Confirm that unsupported questions are not answered as if they were in the material.

## Suggested Test Coverage

Add tests when implementing:

- Settings loading.
- PDF text extraction.
- Chunking.
- Metadata preservation.
- Retrieval behavior.
- `/chat` request and response validation.

## Manual RAG Checks

Use a small set of questions:

- One question directly answered by a material.
- One question that requires information from a specific page.
- One question unrelated to the indexed materials.

Expected behavior:

- Supported questions get grounded answers.
- Sources are returned.
- Unsupported questions produce a clear "not found in materials" response.

