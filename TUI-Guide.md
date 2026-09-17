# TUI Guide

Launch: `jhora tui` (interactive) or `jhora tui "birthdata"` (pre-load chart).

Built on **prompt_toolkit** with **Rich** rendering.

## Main Menu (9 items)

```
 1  Birth Data Input        d  Dashboard
 c  Chart & Varga           s  Strengths
 a  Dasas & Timing          t  Transits & Tajaka
 x  Special Topics          i  AI & Knowledge
 u  Tools & Export          q  Quit
```

## Navigation

| Key | Action |
|-----|--------|
| `↑` `↓` | Move selection |
| Letter (`1`-`n`) | Jump to item |
| `Enter` | Select |
| `b` | Back (from sub-menu) |
| `q` | Quit |

## Sub-menu structure

Each main menu item opens a sub-menu:

**Chart & Varga** (press `c`)
- Planets + Upagrahas table
- Houses + Chalit shifts
- Yogas detection
- Varga charts (8 levels)
- Ashtakavarga SAV
- User's Special Lagna (planet/factor/reverse) — use menu item `6`

**Strengths** (press `s`)
- Shadbala (planetary)
- Bhava Bala (houses)
- Vimsopaka Bala
- Learning Aids (KP, Marana Karaka)

**Dasas & Timing** (press `a`)
- Dasa periods — prompts for a **system** (18 systems: `vimsottari`, `ashtottari`, `yogini`, `sudasa`, `chara`, `narayana`, `kalachakra`, `brahma`, `karaka`, `moola`, `shoola`, `trikona`, `varnada`, `sthira`, `navamsa`, `yogardha`, `niryana-shoola`, `lagna-kendradi`), then shows that system's periods
- Dasa timeline (bar chart)
- Dasa Settings (system/seed/sesham/year) — prompts for each value, echoes the selection
- Chakras

The dasa table header shows the active system, and for the nakshatra dasas the
seed/sesham/year (e.g. `Yogini Dasa (seed=lagna, sesham=full, year=solar)`).
See [Vimsottari Dasa Options](Vimsottari-Dasa-Options) for details.

**Transits & Tajaka** (press `t`)
- Current transits
- Tajaka solar return
- Mundane (world events)

**Special Topics** (press `x`)
- Matchmaking (enter partner chart)
- Prasna (horary by number)
- Muhurta (electional scores)
- Choghadiya (day/night slots — full 16-slot table for the chart date/location, current
  slot highlighted with minutes remaining)

**AI & Knowledge** (press `i`)
- Chart reading (rule-based)
- AI LLM reading (auto-selects the server's chat model; use the CLI `ai`
  command's `--provider`/`--model` options to control which server is used)
- Knowledge search (FTS5)

**Tools & Export** (press `u`)
- HTML export
- Save to database
- Monthly panchanga

## Workflow Example

```
jhora tui
  → 1 → enter birth data (dialogs)
  → d → see Dashboard (current dasa, strengths)
  → c → 1 → see all planets
  → b → back to Chart menu
  → b → back to Main menu
  → x → 2 → enter number → Prasna result
  → u → 1 → enter filename → HTML report saved
  → q → quit
```
