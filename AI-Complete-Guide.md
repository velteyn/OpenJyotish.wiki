# AI Guide — Chart Readings, Teaching, and Predictions

OpenJyotish integrates with local LLMs (Ollama / LM Studio) for Vedic astrology
readings, interactive teaching, and predictions. All computation happens locally —
your chart data never leaves your machine.

## Setup

### 1. Install an AI Server

**LM Studio** (recommended):
- Download from https://lmstudio.ai
- Load any model (Gemma, Llama, Mistral, Qwen...)
- Server mode → Start Server

**Ollama**:
```bash
ollama serve
ollama pull llama3.2    # or mistral, qwen2.5:14b, gemma3:12b
```

OpenJyotish auto-detects both. No config needed.

**Model auto-selection (no manual picking needed):** OpenJyotish enumerates the
models available on your server and automatically uses a usable *chat* model —
even if you left the model field on its default (`loaded`). It:

1. Skips embedding/vision-only models (they have no chat endpoint),
2. Uses the chat model that is already loaded, if any,
3. If none is loaded, tries to load the best small chat model automatically
   (LM Studio), and
4. If no chat model exists at all, tells you exactly which one to download
   (always ≤9GB, e.g. `Qwen 3 8B` ~4.9GB or `Llama 3.2 3B` ~2GB).

Reasoning models (Qwen3, DeepSeek) are supported: their internal "thinking" is
never shown — only the final answer is streamed into the output windows. Answers
are rendered from Markdown (headings, bold, lists, tables, code) and shown at a
larger font on all output panels. If a model spends its budget thinking and
produces no answer, a short notice is shown instead of raw chain-of-thought.

### 2. Test Connection

In the GUI: **AI and Learn → Settings** tab:
1. Select provider (LM Studio / Ollama)
2. Enter model name (auto-detected on first check — or leave the default)
3. Click **Check Provider**
4. Green = connected. All AI features unlock. "Check Provider" also reports
   which chat model was resolved and, if none is usable, what to download.

### 3. Build Vector Database (Recommended)

The vector DB enables textbook-backed readings. Without it, the AI works but
lacks textbook authority.

In **Settings** tab:
1. Click **Build Vector DB** (after provider is verified)
2. Wait 5-10 minutes (shows live progress per textbook)
3. Green "READY" message when complete

This chunks the whole library — 14 bundled books (our 10-chapter Primer plus
4 public-domain classics, ~3.2M chars) plus any books you imported — and
indexes them for semantic search. See [Knowledge Base](Knowledge-Base) for
the bundled list, personal imports, and troubleshooting.

## AI Features

OpenJyotish has three AI modes. All require a chart to be computed first.

### Mode 1: Chart Interpretation (`jhora ai`)

Generates a full Vedic reading of your chart. The AI receives:
- All 9 planets with signs, houses, nakshatras, dignities
- Shadbala, Bhava Bala, Vimsopaka Bala strengths
- All detected yogas with planet lists
- Current dasa periods with upcoming transitions. The detailed snapshot is the
  Vimsottari Mahadasha/Antardasha (Moon seed, Moon sesham, solar year); the
  context also reports the **current Mahadasha ruler in every other system**
  (Ashtottari, Yogini, Sudasa, Chara, Narayana, Kalachakra, Brahma) so the model knows
  which is active in each.
- Current transits with SAV scores
- Ashtakavarga bindus per sign
- Upagrahas, special lagnas (incl. optional User's Special Lagna), chara karakas
- Choghadiya — the 8 day + 8 night slots for the chart date/location and, at runtime, the
  currently-active slot (with minutes remaining) and the next Good slot; the AI answers
  "is this a good time?" questions from this context, consistent with the CLI/TUI/GUI tables
- KP sub-lords, marana karaka, vaiseshikamsas
- Textbook citations via FTS5 or vector search

**CLI:**
```bash
# Full reading
jhora ai "1973-03-13 13:55 +0100 45.41 11.88"

# Professional style (more detail)
jhora ai --style professional "birthdata"

# Career focus
jhora ai --topic career "birthdata"

# Relationship focus
jhora ai --topic relationship "birthdata"

# Smaller context for weaker GPUs
jhora ai --context 2048 "birthdata"
```

**Topics**: general, relationship, career, health, spirituality, children, finance, mundane

**GUI**: **AI and Learn → AI Chat** tab. Select topic, click **Interpret**.

**Example output:**
```
***Vedic Astrological Analysis (Parasara School)***

**Lagna and Core Personality**
Your Ascendant (Lagna) is in Libra (Li), ruled by Venus (Ve). This places
a foundational emphasis on balance, harmony, and relationship dynamics.
The strongest planetary strength (Shadbala) belongs to Jupiter (530 virupas),
indicating that wisdom and moral guidance are central themes...

**Career and Professional Life**
The 10th House (Cn) relates to career. Multiple Dhana Yogas, including
Mercury (L9 in H7), indicate professional success linked to partnerships.
The Raja Yoga: Kendra lord Venus and kona lord Mars in conjunction suggests
high achievement through creative action...
```

### Mode 2: AI Q&A (`jhora ai --mode ask`)

Ask specific questions about your chart. The AI answers with references to
your computed data.

```bash
# Any question about your chart
jhora ai --mode ask -q "When will I get married?" "birthdata"
jhora ai --mode ask -q "What career suits me?" "birthdata"
jhora ai --mode ask -q "Explain my Saturn placement" "birthdata"
jhora ai --mode ask -q "What do my yogas mean for wealth?" "birthdata"
```

**GUI**: AI Chat tab → type in the question box → click "Ask"

### Mode 3: Remedial Measures (`jhora ai --mode remedies`)

Suggest Vedic remedies (upayas) based on chart weaknesses.

```bash
jhora ai --mode remedies "birthdata"
```

Output includes:
- Afflicted planets and their effects
- Recommended gemstones (with metal, weight, finger, day)
- Mantras (with count and timing)
- Rituals or charitable acts (daan)

## AI Teacher (`jhora teach`)

Interactive Vedic astrology instructor. Ask any question about astrology theory,
chart interpretation, or prediction techniques.

```bash
# General questions (no chart needed)
jhora teach "What is Vimsopaka Bala?"
jhora teach "How do I predict career from a chart?"
jhora teach "Explain the difference between Shadbala and Bhava Bala"

# With your chart — contextual learning
jhora teach "Explain my 7th house" --chart "birthdata"
jhora teach "What does Jupiter in my chart indicate?" --chart "birthdata"
jhora teach "How do I predict marriage timing?" --chart "birthdata"
```

**GUI**: **AI and Learn → AI Teacher** tab. Type question, click "Ask Guru".

The Teacher searches the whole library (bundled books + your imports) for relevant passages and explains
concepts step by step with references.

## JSON API for AI Agents

For programmatic use, get all computed data as structured JSON:

```bash
jhora analyze "birthdata"
# → 21-section JSON, ready for AI tool-calling
```

```python
import json, subprocess
data = json.loads(subprocess.run(
    ["jhora", "analyze", birthdata], capture_output=True, text=True
).stdout)

# Access specific data
current_md = next(md for md in data["dasa"]["mahadashas"] if md["current"])
strongest_planet = max(data["shadbala"].items(), key=lambda x: x[1]["total_virupas"])
# User's Special Lagna appears in data["special_lagnas"] under its display name
# (e.g. "Ju9") when a USL config is provided to the pipeline.
```

See [CLI Reference](CLI-Reference) for all 37 commands.

## Tips for Better Readings

1. **Use a good model** — 7B+ models (Llama 3.2, Mistral, Gemma) produce professional readings. 3B models work but may be less detailed.

2. **Build the vector DB** — readings gain textbook authority. Without it, the AI relies only on its training data.

3. **Choose the right topic** — `--topic career` focuses the reading on 10H, Sun, Saturn, rajayogas. `--topic relationship` focuses on 7H, Venus.

4. **Use `--style professional`** for the most detail. `--style concise` for quick overview.

5. **Ask follow-up questions** — after a reading, use `--mode ask` to drill deeper.

6. **Check the data** — all AI claims reference computed data. If something seems off, verify with `jhora chart "birthdata"`.

7. **LM Studio preferred** — embedding generation is faster and more reliable than Ollama for the vector DB build.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "AI not connected" | Check server is running. Settings → Check Provider |
| "No usable chat model" | Load the suggested model (≤9GB) and retry. Check Provider shows download instructions |
| Empty reading | Model may be too small. Try 7B+ model, or a reasoning model (Qwen3) |
| Ask returns a "planning" essay instead of a reading | Reasonable model over-deliberated. The app now instructs reasoning models to answer directly and increases the token budget, so a fresh attempt returns the answer. Regenerate if you hit an outdated cached prompt |
| Garbled text | Clear `__pycache__` directories and restart |
| "Embedding failed" | Load nomic-embed-text model in your AI server |
| Build finishes with 0 chunks (v1.6.1 and earlier) | Fixed on current main (PR #112). Workaround: open the Knowledge tab (or import any book) once first, then Build. See [Knowledge Base](Knowledge-Base) |
| Build hangs | Use batch_size=5, throttle=1s. Check LM Studio logs |
| PC freezes during build | The build runs in background. Wait for progress updates. |

## GUI Workflow — AI Predictions Step by Step

The GUI provides the same AI features with a visual interface. All computation
happens locally — your chart data never leaves your machine.

> Screenshots below reflect the current v1.5.0 UI (Ollama provider, rendered
> Markdown output, larger output fonts). The live **⏳ Thinking…** indicator is
> shown while reasoning models prepare their answer.

### Step 1: Enter Birth Data

Fill the form with date, time, latitude, longitude, timezone.
Use the **Find** button to search a city (auto-fills coordinates).
Click **Calculate** to compute your chart.

![AI Main Tab — Birth Data Form](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/ai_01_birth_data.png)

### Step 2: Configure AI Provider

Open **AI and Learn → Settings** tab:
1. Select provider (LM Studio / Ollama)
2. Model name auto-detected on first check
3. Click **Check Provider** — green status means connected

![AI Settings Tab — Provider Config](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/ai_02_settings_provider.png)

### Step 3: Build Vector Database (Recommended)

In the same **Settings** tab:
1. Click **Build Vector DB**
2. Wait 5-10 minutes — shows live progress per textbook
3. Green "READY" when complete

The build loads the 14 bundled books automatically on a fresh install.
To add your own textbooks first, see [Knowledge Base](Knowledge-Base).

![AI Settings Tab — Vector DB Build](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/ai_03_vdb_build.png)

### Step 4: Generate a Reading

Open **AI and Learn → AI Chat** tab:
1. Select a topic (general, career, relationship, health, etc.)
2. Choose style (concise, detailed, professional)
3. Click **Interpret**
4. The reading streams live with bold formatting

![AI Chat Tab — Chart Interpretation](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/ai_04_chat_interpret.png)

### Step 5: Ask Specific Questions

In the same **AI Chat** tab:
1. Type a question in the input box
2. Click **Ask**
3. The AI answers with references to your chart data

![AI Chat Tab — Q&A](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/ai_05_chat_ask.png)

### Step 6: Get Remedial Suggestions

Click **Remedies** for gemstone, mantra, and ritual recommendations
based on your chart's weakest areas.

![AI Chat Tab — Remedies](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/ai_06_chat_remedies.png)

### Step 7: Learn with the AI Teacher

Open **AI and Learn → AI Teacher** tab:
1. Type any astrology question
2. Click **Ask Guru**
3. The Teacher searches the library and explains step by step

![AI Teacher Tab](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/ai_07_teacher.png)

---

## Live Updates During Generation

Reasoning models (Qwen3, DeepSeek) spend time deliberating before answering.
While they think the window shows a live **⏳ Thinking…** indicator, so the app
never looks frozen; it is replaced the moment the answer starts streaming.
The chain-of-thought itself is never shown.

LM Studio generation caps the reasoning phase at 1024 thinking tokens so a
complete answer always fits in the output budget. **Ollama** controls thinking
differently: with a thinking model (Qwen3-class etc.) OpenJyotish sends
`reasoning_effort="low"`, which bounds hidden deliberation so the answer still has
output budget; plain chat models (e.g. `gemma3`) are left untouched. This is the
difference between "a full reading" and "no visible answer" on long questions.

> Note: on current Ollama builds the OpenAI-compatible `/v1` endpoint only streams
> the answer (`content`), never `reasoning_content`, so there is nothing to hide —
> the chain-of-thought is never shown in any provider.
