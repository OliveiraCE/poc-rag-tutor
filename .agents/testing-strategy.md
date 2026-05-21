# Testing Strategy

## Current Baseline

The PoC does not currently contain application source files or automated tests.

When tests are added, keep them under the PoC application folder and run them from `poc-rag-eadconect/` unless a root-level tooling task requires otherwise.

## Quality Gates

Before considering implementation work complete:

- Run available automated tests when they exist.
- If no tests exist, perform the smallest relevant manual verification.
- For API work, verify `GET /health` when implemented.
- For RAG work, verify one supported question and one unsupported question.
- For environment or devcontainer work, verify dependency and path behavior without exposing secrets.

## Suggested Coverage

Add tests around:

- Settings loading and missing configuration.
- PDF text extraction.
- Chunking boundaries and overlap.
- Metadata preservation.
- ChromaDB collection helpers.
- Retrieval behavior when no materials are indexed.
- `/chat` request and response validation.

## Manual RAG Checks

Use at least:

- One question directly answered by indexed material.
- One question requiring a source page reference.
- One question unrelated to the indexed materials.

Expected behavior:

- Supported questions receive grounded answers.
- Sources are returned only when grounded in retrieved material.
- Unsupported questions clearly say the information was not found in the materials.

