# CLI Reference

All 37 CLI commands. Birth data format: `"YYYY-MM-DD HH:MM TZ LAT LON"`

## Chart & Analysis

| Command | Description |
|---------|-------------|
| `chart` | Rasi chart with planets, houses, upagrahas, outer planets |
| `chart --chalit` | Show cusp-based (bhava) house positions |
| `navamsa` | Navamsa (D-9) chart |
| `yogas` | Detect 200+ planetary combinations |
| `kuja-dosha` | Mars affliction (Mangal Dosha) analysis |
| `shadbala` | Six-fold planetary strength |
| `shadbala --bhava` | House strength (Bhava Bala) |
| `shadbala --vimsopaka` | Varga-weighted strength |
| `ashtakavarga` | BAV, SAV, Sodhya Pinda, Kakshya |
| `varga` | Any divisional chart (D-1 through D-150) |

## Timing & Forecasting

| Command | Description |
|---------|-------------|
| `dasa` | Dasas periods for any system (seed/sesham/year options for nakshatra dasas) |
| `dasa-timeline` | Text bar chart with now-marker |
| `transit` | Current transits with SAV scores |
| `tajaka` | Solar return chart |
| `tithi-pravesha` | Annual solar-tithi ingress |
| `progression` | Secondary progressions (1 day = 1 year) |
| `conditional-dasas` | List which additional dasas apply |

`dasa` takes the birth data, a dasa `system`, and options controlling seed,
sesham, and year definition (the last three apply to the nakshatra dasas):

```bash
jhora dasa "1973-03-13 13:55 +0100" vimsottari --start lagna --sesham full --year-def tithi
jhora dasa "1973-03-13 13:55 +0100" chara
jhora dasa "1973-03-13 13:55 +0100" kalachakra
```

| Argument | Choices | Default |
|----------|---------|---------|
| `system` | `vimsottari`, `ashtottari`, `yogini`, `sudasa`, `chara`, `narayana`, `kalachakra`, `brahma`, `karaka`, `moola`, `shoola`, `trikona`, `varnada`, `sthira`, `navamsa`, `yogardha`, `niryana-shoola`, `lagna-kendradi` | `vimsottari` |

| Flag | Choices | Default |
|------|---------|---------|
| `--start` | `moon`, `lagna`, `sun`, `kshema`, `utpanna`, `adhana` | `moon` |
| `--sesham` | `moon`, `full` | `moon` |
| `--year-def` | `solar`, `savana`, `tithi` | `solar` |

Seed/sesham/year only affect the nakshatra dasas (`vimsottari`, `ashtottari`,
`yogini`).

See [Vimsottari Dasa Options](Vimsottari-Dasa-Options) for the full explanation.

`lagnas` optionally includes a **User's Special Lagna (USL)** — a configurable point
that starts at the chosen planet's rising longitude and advances at `n × 15°/hr`:

```bash
jhora lagnas "1970-04-04 17:48:20 +0530 13.08 80.27" --planet ju --factor 9
```

| Flag | Choices | Default |
|------|---------|---------|
| `--planet` / `-p` | `su`, `mo`, `ma`, `me`, `ju`, `ve`, `sa`, `ra`, `ke` | (none — USL off) |
| `--factor` / `-f` | any float (speed multiplier) | `1.0` |
| `--reverse` / `-r` | flag — reverse direction (for Rahu/Ketu) | off |

The USL is shown as the planet abbreviation + factor (+ `R` if reversed), e.g. `Ju9` or
`Ra3R`. Omitting `--planet` shows only the standard special lagnas.

## Special Topics

| Command | Description |
|---------|-------------|
| `kuta` | Marriage compatibility (Porutham + Ashta Koota) |
| `prasna` | Horary (108/249/Nadi modes) |
| `muhurta` | Electional — 11 task types |
| `choghadiya` | Day/Night Choghadiya slots (8+8) → `jhora choghadiya [date] --lat --lon --tz [--now]` |
| `mundane` | World events, eclipses, ingresses |
| `compare` | Natal vs transit or two-chart comparison |
| `panchanga` | Monthly calendar (tithi/nakshatra/rahu kalam) |
| `sphutas` | Prasna Marga auspicious-point longitudes |

`choghadiya` accepts a date like `2026-09-03` (default: today) with `--lat`, `--lon` and
`--tz` (hours east of UTC). It prints 8 day slots (sunrise→sunset) and 8 night slots
(sunset→next sunrise) with rating (Good/Neutral/Bad) and ruling graha. Add `--now` to
highlight the currently-active slot and show minutes remaining. Ratings follow the
planetary-hour convention: **Good** = Amrit/Shubh/Labh, **Neutral** = Char,
**Bad** = Rog/Kaal/Udveg.

## AI & Knowledge

| Command | Description |
|---------|-------------|
| `ai` | LLM chart reading (Ollama/LM Studio) |
| `teach` | AI Teacher — learn Vedic astrology |
| `knowledge` | Search the library: bundled books + your imports (FTS5) |
| `knowledge-import` | Import your own textbook `.txt` files into the personal library |
| `interpret` | Rule-based chart reading |

`ai` and `teach` auto-select a usable chat model when `--model` is omitted (or
left at its default): they reuse whatever chat model the server has loaded, load
the best small one automatically if possible, and otherwise print a download
suggestion (models ≤9GB) and exit.

## Export & Utilities

| Command | Description |
|---------|-------------|
| `analyze` | AI-friendly JSON — all 21 data sections |
| `export` | HTML report (printable to PDF) |
| `traditional-report` | Traditional one-page report (AstroSage-style) as PNG/JPG |
| `download-ephe` | Download Swiss precision ephemeris files (one time) |
| `ephemeris` | Daily planet table for any date range |
| `lagnas` | All special lagnas with meanings (optional User's Special Lagna) |
| `learning` | Marana karaka, KP sub-lords, vaiseshikamsas |
| `chakras` | Sarvatobhadra + Kota chakras |
| `tui` | Launch interactive terminal UI |
| `gui` | Launch desktop GUI |
