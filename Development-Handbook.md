# Development Handbook

Project-wide engineering invariants. Any new calculation or feature that violates these ships an inconsistent tool where one surface silently disagrees with the rest — treat violations as release-blocking bugs.

## 1. The AI system must always be aware of new calculations

When a calculation is added, changed, or given new options, the AI pipeline **must** consume it too. Do not leave the AI reading only defaults while the GUI/CLI offer the full option set.

Checklist:

- Feed new/updated data into all AI context builders:
  - `src/jhora/ai/analysis.py` — `full_analysis()`, `dasa_snapshot()`, section builders
  - `src/jhora/ai/json_export.py` — `result["dasa"]`, `sahamas`, `lagnas`, `sphutas`, …
  - `src/jhora/ai/prompts.py` — the prompt inventory of what the model can see
  - `src/jhora/ai/teacher.py` — lesson data
- When a computation gains a new `DasaOptions`/config dimension (seed, sesham, year, method, variant, …), the AI must either honor the explicit choice **or document which default it uses in the prompt context** so the model knows. Never silently compute with a stale default while the UI offers a choice.
- After touching `calc/**` or `dasas/**`, grep the AI modules for the feature name and verify it flows through `analysis.py` / `json_export.py`.
- Add or extend AI tests so drift is caught automatically.

### Example — the Vimsottari options feature

The AI (`dasa_snapshot`, `json_export`) evaluates Vimsottari with its standard defaults (Moon seed, Moon sesham, solar year). Those defaults are documented in the `dasa_snapshot` docstring **and** match the default state of the CLI/GUI/TUI controls — so there is no silent disagreement.

## 2. GUI and TUI must expose the same capabilities

Every option/calculation reachable in the GUI **should** be reachable in the TUI and the CLI, modulo the TUI's inherent limits (no rich interactive charts, no mouse, simpler widgets). "TUI limitation" is an acceptable reason for a *pared-back presentation* — not for a *missing capability*.

Checklist:

- For every GUI control (combo, checkbox, button, tab), add the equivalent:
  - **CLI flag** in `src/jhora/cli/main.py`
  - **TUI menu item / settings action** in `src/jhora/tui/main.py`
- Show the selected option value in the TUI output header so the result is unambiguous
- If a capability genuinely cannot work in the TUI, document the reason in the menu label or a comment — do not silently omit it
- Verify with `tests/test_gui_populate.py` and `tests/test_cli.py`

## What "done" means

A feature is complete only when it ships **together**: engine, CLI, GUI, TUI, AI, and tests. If a surface is missing, the feature is not complete — take it back before committing/merging.

See [Vimsottari Dasa Options](Vimsottari-Dasa-Options.md) for a concrete example that satisfied every surface.
