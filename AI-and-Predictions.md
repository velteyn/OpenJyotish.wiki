# AI & Predictions

OpenJyotish integrates with local LLMs for chart interpretation, teaching,
and predictions.

## Setup

```bash
# Ollama
ollama pull llama3.2          # or mistral, qwen2.5:14b
ollama pull nomic-embed-text  # for vector search
ollama serve

# LM Studio
# Load a model (llama3.2, mistral, etc.)
# Load nomic-embed-text-v1.5 for embeddings
```

Auto-detection: OpenJyotish probes LM Studio (port 1234) first, then Ollama (11434).

## RAG Pipeline

The AI receives a comprehensive prompt containing:
- **Chart data** — all 9 planets with signs, houses, nakshatras
- **Strengths** — Shadbala, Bhava Bala, Vimsopaka Bala
- **Yogas** — all detected combinations
- **Dasa periods** — current MD/AD with upcoming transitions
- **Transits** — current positions with SAV scores
- **Ashtakavarga** — SAV bindus per sign
- **Chalit shifts** — cusp-based house changes
- **Special points** — upagrahas, lagnas, karakas
- **Learning data** — KP sub-lords, marana karaka, vaiseshikamsas
- **Textbook citations** — FTS5 or vector search results

## Commands

```bash
# Full chart reading
jhora ai "birthdata"

# Topic-specific
jhora ai --topic career "birthdata"
jhora ai --topic relationship "birthdata"
jhora ai --topic health "birthdata"

# Question answering
jhora ai --mode ask -q "When will I marry?" "birthdata"

# Remedial measures
jhora ai --mode remedies "birthdata"

# AI Teacher (learn Vedic astrology)
jhora teach "What is Shadbala?" --chart "birthdata"
jhora teach "How do I predict career?" --chart "birthdata"
```

## JSON API (AI Tool-Calling)

```bash
jhora analyze "birthdata"
# → 21-section JSON, pipe to AI agents
```

## Third-party coding agents (Claude Code, opencode, …)

You don't need the built-in AI. Export once, ask anywhere:

```bash
openjyotish analyze "1990-01-15 17:30 +0530 12.9716 77.5946" > chart.json
```

```bash
opencode "Read chart.json. Using only its dates and positions, tell me
about career in the next 6 months: current Mahadasha/Antardasha lords,
their house lordships from lagna, Jupiter/Saturn transits, and one
concrete caution. Quote engine dates verbatim, invent nothing."
```

Same prompt works in Claude Code (`claude "Read chart.json …"`) or any
LLM chat with `chart.json` attached. The engine owns facts, the agent
owns wording. See `docs/AI-AGENT-FORTUNE.md` for rules and examples.

```python
import json, subprocess
data = json.loads(subprocess.run(
    ["jhora", "analyze", birthdata], capture_output=True, text=True
).stdout)
```

## Vector Database

The bundled library (14 books: our 10-chapter Primer + 4 public-domain
classics) plus your own imports are chunked and stored in SQLite.
FTS5 keyword search works immediately. Vector/semantic search
requires Ollama or LM Studio with an embedding model.

```bash
# Import your own textbooks (repeat per file)
jhora knowledge-import mybook.txt

# Search the library
jhora knowledge "dasa effects"
```

Build the vector DB from the GUI (AI and Learn → Settings → **Build
Vector DB**). See [Knowledge Base](Knowledge-Base) for the bundled list,
personal library, and troubleshooting.

## Context Budgeting

For small local models, the prompt auto-truncates:

| Budget | What fits | For which models |
|--------|-----------|-----------------|
| 2048 | Compact chart + analysis | 3B-7B quantized |
| 4096 | Full chart + analysis + textbook | 7B-13B |
| 8192 | Everything (default) | 13B+ |

```bash
jhora ai --context 4096 "birthdata"  # for small models
```
