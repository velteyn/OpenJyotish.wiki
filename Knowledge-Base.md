# Knowledge Base — Textbooks, Personal Library, Vector DB

OpenJyotish backs its AI readings with a real textbook library: keyword search
(FTS5, always available) plus semantic vector search (needs a one-time build
with an embedding model). The Guru and Learn cite these books instead of
relying only on the model's training data.

## The bundled library (works out of the box)

Every install ships 14 books (~3.2M chars) under `src/jhora/data/books/`:

- **Our 10-chapter OpenJyotish Primer** (foundations, dashas, yogas, strengths,
  ashtakavarga, afflictions, muhurta, remedies, matchmaking, synthesis) —
  authored for this project, always distributable.
- **Four public-domain classics** — Iyer's Brihat Jataka (1885) and Brihat
  Samhita (1884), Burgess's Surya Siddhanta (1860), Sastri's Siddhanta
  Siromani (1861). Provenance in `src/jhora/data/books/SOURCES-PD.md`.

The shipped database carries **no book texts** (your library stays yours) —
the app loads the bundled books into it automatically on first use.

## Your personal library

Add your own `.txt` textbooks — they are searched and cited alongside the
bundled books:

- **GUI**: Knowledge tab → **Import books…** (copies the files into the books
  folder inside your per-user data directory).
- **CLI**: `jhora knowledge-import mybook.txt` (repeat per file).
- **Search**: `jhora knowledge "query"` or the Knowledge tab search box.

Only plain `.txt` is accepted. Your files never leave your machine.

## Building the vector database

Keyword (FTS5) search works immediately with zero setup. **Vector/semantic
search** needs one build:

1. AI and Learn → Settings: verify the provider (**Check Provider**).
2. Load an embedding model on your server (`nomic-embed-text` / `nomic-embed-text-v1.5`).
3. Click **Build Vector DB** (or **Rebuild** to redo it) — progress shows per book.
4. Green "READY" when complete.

The build loads the bundled library automatically on a fresh install, then
chunks and embeds everything (bundled + your imports).

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Rebuild finishes with **0 chunks** (v1.6.1 and earlier) | Fixed on current main (PR #112). On older builds: open the Knowledge tab (or import any book) once first — that loads the books — then Build. Or upgrade. |
| "Embedding failed" | Load `nomic-embed-text` (Ollama) or `text-embedding-nomic-embed-text-v1.5` (LM Studio) on your AI server. |
| Build is slow / PC busy | Normal: several thousand chunks embed in batches. Leave it running; progress updates per book. |
| Learn answers with no citations | Build the vector DB; without it answers fall back to keyword search, and with neither they rely on training data only. |
