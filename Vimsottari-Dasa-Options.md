# Vimsottari Dasa Options

Professional Vimsottari Dasa configuration, available identically across the CLI, GUI, and TUI (see [Cross-Surface Consistency](#cross-surface-consistency) below).

Vimsottari is the most widely used Nakshatra dasa — the one working astrologers rely on for most timing work. Historically OpenJyotish computed it with a single fixed default; the original JHora exposes several seed / sesham / year-definition choices that materially change the resulting periods. This page documents those choices and how to set them in each interface.

## The three dimensions

### 1. Seed (`start` / seed)

The dasa always starts from a Nakshatra dasa. The **seed** determines *which* nakshatra the cycle begins from. The nakshatra lord of that seed becomes the **first Mahadasha lord**.

| Seed | Meaning |
|------|---------|
| `moon` (default) | Start from the Moon's nakshatra |
| `lagna` | Start from the Ascendant's nakshatra |
| `sun` | Start from the Sun's nakshatra |
| `kshema` | 4th tara nakshatra from the Moon |
| `utpanna` | 5th tara nakshatra from the Moon |
| `adhana` | 8th tara nakshatra from the Moon |

The tara offsets (`kshema` = +3, `utpanna` = +4, `adhana` = +7 nakshatras from the Moon) follow the classical Nakshatra Tara scheme. The seed establishes a different first lord as well as a different nakshatra fraction balance.

### 2. Sesham (`sesham`)

Controls how the remaining fraction of the first nakshatra is handled.

| Value | Meaning |
|-------|---------|
| `moon` (default) | The first Mahadasha is reduced by the fraction of the Moon's nakshatra already elapsed (standard practice) |
| `full` | No reduction — a clean 120-year Vimsottari cycle |

### 3. Year definition (`year` / year-def)

Determines how dasa periods are measured.

| Value | Meaning |
|-------|---------|
| `solar` (default) | Year = 365.25 days |
| `savana` | Savana (360-day) year |
| `tithi` | Year based on lunar tithi count |

## Setting the options per interface

### CLI

```bash
jhora dasa "1973-03-13 13:55 +0100" vimsottari --start lagna --sesham full --year-def tithi
```

The `system` positional (`vimsottari`, `ashtottari`, `yogini`, `sudasa`, `chara`,
`narayana`, `kalachakra`, `brahma`, `karaka`, `moola`, `shoola`, `trikona`,
`varnada`, `sthira`, `navamsa`, `yogardha`, `niryana-shoola`, `lagna-kendradi`)
selects the dasa; the seed/sesham/year flags below apply
to the nakshatra dasas (Vimsottari, Ashtottari, Yogini).

Flags:

| Flag | Choices | Default |
|------|---------|---------|
| `--start` | `moon`, `lagna`, `sun`, `kshema`, `utpanna`, `adhana` | `moon` |
| `--sesham` | `moon`, `full` | `moon` |
| `--year-def` | `solar`, `savana`, `tithi` | `solar` |

The table title and a subtitle line echo the active seed/sesham/year so the result is unambiguous.

### GUI

On the **Dasa** tab, three dropdowns sit above the chart:

- **Seed**: `Moon`, `Lagna`, `Sun`, `Kshema Tara`, `Utpanna Tara`, `Adhana Tara`
- **Sesham**: `Moon (reduce first MD)`, `Full (120yr cycle)`
- **Year**: `Solar`, `Savana`, `Tithi`

Changing any dropdown re-renders the periods instantly. (These options apply to nakshatra dasas — Vimsottari, Ashtottari, Yogini — and are ignored for the rasi dasas.)

### TUI

Open **Dasas & Timing** and choose the **Dasa Settings (seed/sesham/year)** item. It prompts for each value, then echoes the current selection:

```
Dasa settings: seed=lagna sesham=full year=tithi
```

The dasa table header also shows the active seed/sesham.

## Example

For `1973-03-13 13:55 +0100`:

- **Moon seed** → first lord **Jupiter**
- **Lagna seed** → first lord **Saturn**
- **Sun seed** → first lord **Jupiter**
- **Kshema** → first lord **Ketu**
- **Utpanna** → first lord **Venus**
- **Adhana** → first lord **Mars**

Each produces a different sequence of Mahadashas — always verify the seed matches your intent.

## AI awareness

The AI pipeline (`dasa_snapshot` in `analysis.py`, `result["dasa"]` in `json_export.py`) evaluates Vimsottari with the standard defaults (Moon seed, Moon sesham, solar year), which match the default state of all three interfaces. See [Development Handbook](Development-Handbook.md) for the invariant that keeps AI and UI in agreement.

## Cross-Surface Consistency

This feature is shipped identically across every user-facing surface, per the [Development Handbook](Development-Handbook.md) invariants:

- Engine → `DasaOptions` in `dasas/base.py`, honored in `dasas/vimsottari.py`
- CLI → `dasa --start --sesham --year-def`
- GUI → Dasa tab Seed/Sesham/Year dropdowns
- TUI → Dasa Settings menu + header echo
- AI → documents which defaults it uses
- Tests → engine + GUI coverage
