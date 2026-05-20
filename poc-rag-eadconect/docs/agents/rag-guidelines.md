# RAG Guidelines

## Ingestion

The ingestion pipeline should:

- Read files from `data/materials/`.
- Start with PDF support through PyPDF.
- Extract page-level text.
- Split text into chunks.
- Attach metadata to every chunk.
- Generate embeddings with the Google Gemini API.
- Store chunks, embeddings, and metadata in ChromaDB.

Recommended metadata:

- `source_file`
- `page`
- `chunk_index`
- `discipline`, when known
- `topic`, when known

## Chunking

Use chunking that preserves meaning:

- Avoid tiny chunks that lose context.
- Avoid huge chunks that reduce retrieval precision.
- Keep overlap modest so concepts crossing boundaries are not lost.

For the first PoC, simple character-based chunking is acceptable if it is clear and easy to replace later.

## Retrieval

Retrieval should:

- Query ChromaDB with the student question.
- Return the most relevant chunks.
- Include source metadata in the final API response.
- Avoid using chunks with very weak similarity when possible.

## Answer Generation

The chat model should receive:

- A system instruction to answer only from retrieved context.
- The student question.
- Retrieved context blocks with source metadata.

Use the Google Gemini API as the default generation provider.

The answer should:

- Be in Portuguese by default.
- Start with the direct answer.
- Explain briefly.
- Cite source file and page when available.
- Say clearly when the answer was not found in the provided materials.

## Anti-Hallucination Rule

Do not invent facts, citations, files, pages, disciplines, or topics.

When context is insufficient, use a response like:

```text
Não encontrei essa informação nos materiais disponíveis. Posso responder melhor se você adicionar o conteúdo da disciplina ou reformular a pergunta com mais detalhes.
```

## Google Gemini API

Use the official `google-genai` Python package.

Default model variables:

- `GEMINI_EMBEDDING_MODEL`: `gemini-embedding-2`
- `GEMINI_CHAT_MODEL`: current Gemini Flash model selected for the PoC

For this PoC, keep ChromaDB as the local vector store. Google Gemini File Search can be evaluated later as an alternative managed RAG path, but do not switch to it without an explicit decision because it changes storage, ingestion, and metadata behavior.
