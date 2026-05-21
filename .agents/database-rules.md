# Database Rules

## Storage Choice

The PoC uses local ChromaDB as the vector store.

Default location:

```text
poc-rag-eadconect/chroma_db/
```

Default collection name is configured by:

```text
COLLECTION_NAME
```

## Data Ownership

ChromaDB data is generated local state. It may contain embeddings and metadata derived from user-provided course materials.

Do not:

- Commit ChromaDB generated files.
- Print ChromaDB contents by default.
- Treat generated vector data as disposable without explicit user intent.
- Change vector store provider without an explicit spec decision.

## Metadata Requirements

Every stored chunk should preserve:

- Source file.
- Page number when available.
- Chunk index.
- Discipline when known.
- Topic when known.

Do not invent metadata when it is unavailable.

## Reset And Migration Rules

Deleting, rebuilding, or migrating `chroma_db/` can discard local indexed material state.

Only reset it when:

- The user explicitly asks for a reset, or
- A written spec says rebuilding the local index is required, and
- The final response clearly states the impact.

