# AGENTS.md

## Purpose

This file is the entrypoint for agents working on this PoC application.

Use progressive documentation loading: read this file first, then open only the referenced Markdown files that are relevant to the current task. Do not load every document by default.

The Git root is one level above this folder. For workspace-level context, devcontainer work, or Git workflow, read `../AGENTS.md` first.

## Project Summary

This project is a proof of concept for a chatbot that helps college students answer questions using course materials provided by the user.

The intended architecture is RAG:

- Ingest materials from `data/materials/`.
- Extract and chunk text from course files, starting with PDFs.
- Generate embeddings with the Google Gemini API.
- Store vectors locally with ChromaDB.
- Retrieve relevant chunks for a student question.
- Generate a grounded answer with the Google Gemini API in Portuguese with source references.

## Always Follow

- Do not print, commit, or expose values from `.env`.
- Do not commit `chroma_db/` contents or user-provided materials in `data/materials/`.
- Keep Portuguese as the default user-facing language.
- Use Spec-Driven Development for meaningful behavior changes: write or update a small spec before changing code.
- Keep the PoC simple and working before adding abstractions.
- For RAG answers, use retrieved course context. If the material does not support the answer, say that the content was not found.
- Preserve source metadata during ingestion: file name, page number, chunk index, and any known discipline or topic.
- Use Google Gemini API as the default model provider for chat and embeddings.

## Progressive Documentation Loading

Load these files only when the task needs them:

| Task Type | Read |
| --- | --- |
| Project overview, goals, non-goals, MVP scope | `.agents/project-context.md` |
| SDD workflow, acceptance criteria, safe implementation rules | `.agents/sdd-guidelines.md` |
| Python, FastAPI, module layout, coding style | `.agents/backend-guidelines.md` |
| Ingestion, embeddings, ChromaDB, retrieval, citations | `.agents/rag-guidelines.md` |
| Google Gemini API usage, models, File Search tradeoffs | `.agents/google-gemini.md` |
| Environment variables, secrets, local setup, devcontainer notes | `.agents/environment.md` |
| Tests, manual verification, quality gates | `.agents/testing.md` |
| Future frontend or student-facing UI decisions | `.agents/frontend-guidelines.md` |

If a task touches multiple areas, read the smallest set of files needed. Example: for a change to PDF ingestion with Gemini embeddings, read `project-context.md`, `backend-guidelines.md`, `rag-guidelines.md`, and `google-gemini.md`.

## Expected Structure

Use this structure as the default target:

- `app/`: application code.
- `app/main.py`: FastAPI entrypoint.
- `app/config.py`: environment and settings loading.
- `app/ingest.py`: material ingestion pipeline.
- `app/rag.py`: retrieval and answer generation logic.
- `app/schemas.py`: request and response models.
- `docs/specs/`: SDD specifications for meaningful behavior changes.
- `data/materials/`: source materials added by the user.
- `chroma_db/`: local ChromaDB persistence.
- `.agents/`: additional agent instructions loaded on demand.

## Baseline Commands

Run application commands from this folder, `poc-rag-eadconect/`:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

When ingestion is implemented, prefer:

```bash
python -m app.ingest
```
