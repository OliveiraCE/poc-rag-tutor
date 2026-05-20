# Project Context

## Goal

Build a PoC chatbot for college students. The chatbot should answer questions using course materials added by the user.

The first useful version should prove that the application can:

- Load course materials.
- Index them locally.
- Answer questions based on those materials.
- Return source references so the student can verify the answer.

## Audience

The main users are students. They may ask direct, incomplete, or informal questions in Portuguese.

The assistant should be clear, practical, and study-oriented. It should not sound like a generic search engine.

## MVP Scope

For the first version, prioritize:

- PDF ingestion.
- Local ChromaDB persistence.
- Google Gemini embeddings.
- A FastAPI `/health` endpoint.
- A FastAPI `/chat` endpoint.
- Grounded responses with source references.

## Non-Goals For Now

Do not prioritize these until the API and RAG flow are reliable:

- Full frontend.
- Multi-user authentication.
- Admin dashboard.
- Automatic web crawling.
- Complex analytics.
- Fine-tuning.

## Product Behavior

The chatbot should:

- Answer in Portuguese by default.
- Use simple explanations suitable for students.
- Cite source file and page when available.
- Admit when content was not found in the materials.
- Avoid unsupported claims.
