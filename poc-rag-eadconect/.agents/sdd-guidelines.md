# SDD Guidelines

## Meaning

For this project, SDD means Spec-Driven Development.

Every meaningful behavior change should start with a small written specification before code is changed. The spec can be lightweight, but it must make the expected behavior, constraints, and verification path explicit.

## Product Workflow

Use this product workflow for changes that affect product behavior, RAG behavior, APIs, commands, persistence, configuration, or student-facing output:

```text
PRD -> Small specs -> Implementation -> Verification -> Result record
```

- The PRD in `docs/prd/` is the source for product vision, audience, MVP scope, non-goals, and success criteria.
- Specs in `docs/specs/` translate the PRD into small, implementable deliveries.
- Each spec should cover one relevant behavior change.
- Implementation should start only after the problem, intended behavior, acceptance criteria, and verification path are clear.
- Implementation must follow only the scope described in the spec.
- If technical discovery changes the initial understanding, update the spec before continuing.
- For RAG changes, always verify one question supported by the material, one unsupported question, and the returned sources.
- Before finishing, record the verification performed, any skipped tests, known gaps, and recommended next steps.
- Never commit `.env`, user-provided materials in `data/materials/`, or generated ChromaDB data in `chroma_db/`.
- Keep student-facing responses and messages in Portuguese.

## When SDD Is Required

Use the SDD flow for:

- New endpoints, commands, or user-facing behavior.
- RAG ingestion, retrieval, answer generation, or citation changes.
- Changes to persistence, environment variables, model providers, or file handling.
- Security-sensitive work involving secrets, uploaded materials, logs, or generated data.
- Bug fixes where the expected behavior is unclear or easy to regress.

For tiny mechanical edits, formatting, dependency comments, or documentation-only clarifications, a full spec is not required.

## Required Flow

Before implementation:

1. Define the problem in one or two paragraphs.
2. State the intended behavior and non-goals.
3. List acceptance criteria that can be manually verified or tested.
4. Identify affected files, modules, data, and environment variables.
5. Call out security and privacy risks, especially around `.env`, `data/materials/`, `chroma_db/`, and model prompts.
6. Choose the smallest implementation that satisfies the spec.

During implementation:

- Keep changes scoped to the written spec.
- Update the spec if discovery proves the original expectation wrong.
- Preserve existing behavior unless the spec explicitly changes it.
- Prefer simple code and existing project patterns over new abstractions.
- Keep student-facing responses in Portuguese.
- Do not expose secrets, raw materials, vector database contents, or prompt internals in logs or API responses.

Before completion:

- Run available automated tests when they exist.
- If tests do not exist, perform the manual checks listed in the spec.
- For RAG changes, verify one supported question and one unsupported question.
- Confirm sources are returned only when grounded in retrieved material.
- Document any known gap, skipped test, or manual verification result.

## Spec Location

Persistent specs should live in:

```text
docs/specs/
```

Use a short kebab-case filename, for example:

```text
docs/specs/chat-endpoint.md
docs/specs/pdf-ingestion.md
docs/specs/rag-source-citations.md
```

If the change is very small, the spec may live in the issue, pull request, or task description instead of a new file. The implementation must still follow the same SDD checks.

## Spec Template

Use this structure for persistent specs:

```markdown
# Feature or Change Name

## Problem

Describe the user or system problem.

## Intended Behavior

Describe what should happen after the change.

## Non-Goals

List what is intentionally out of scope.

## Acceptance Criteria

- Criterion that can be tested or manually checked.
- Criterion that covers an important edge case.

## Data, Security, and Privacy

- Secrets involved:
- User-provided materials involved:
- Generated data involved:
- Logging restrictions:

## Implementation Notes

Mention likely files, modules, or existing patterns to use.

## Verification

List tests or manual commands/checks to run.
```

## Safe Defaults

- Fail closed when configuration is missing or retrieval context is weak.
- Do not answer from model knowledge when the RAG context is insufficient.
- Do not commit `.env`, user materials, or ChromaDB generated files.
- Do not add broad logging around prompts, document text, embeddings, API keys, or generated answers without a clear debugging need.
- Do not switch model providers, vector stores, or file storage behavior without an explicit spec decision.
- Do not add authentication, frontend, analytics, crawling, or fine-tuning work unless the current spec includes it.
