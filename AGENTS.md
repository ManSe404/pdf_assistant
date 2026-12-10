# Agent instructions

pdf_assistant answers questions about one PDF and cites the pages: a FastAPI backend in `backend/` that also
serves the Svelte client built from `client/`. How it works is in the [documentation](docs/README.md); the checks
and the tests are in the [development guide](docs/guides/development.md).

## Rules

- Frozen as a demo since 2026-11-10: no new features (they belong in
  [document-buddy](https://github.com/ManSe404/document-buddy)); only bug fixes and fixes that keep it running.
- No LangChain: retrieval, prompt building and streaming are this repository's own code (`chat/rag.py`,
  `api/conversations.py`).
- Each outside system (model provider, vector store, PDF storage, database) is a setting behind one small
  interface, with the same code path for every choice; the tests replace each with a local stand-in and never
  reach the network.
- By default nothing but the model provider runs outside the one process: SQLite, the PDFs and embedded Qdrant
  live under `backend/data/`.
- A rule that must hold from now on goes into this file; the repository keeps no decision records.
