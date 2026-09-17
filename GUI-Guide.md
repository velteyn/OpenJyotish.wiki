# GUI Guide

Launch: `jhora gui` or `./run.sh`.

The interface is a modern dark theme with a **left sidebar navigation rail**
and a birth-data panel. The sidebar drives eight pages in a stacked layout.

![Dashboard](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/gui_dashboard.png)

## Getting Started

1. Fill the form: Date, Time, Latitude, Longitude, Timezone
2. Click **Find** to search a city (auto-fills lat/lon/tz)
3. Click **Now** for current date/time
4. Click **Calculate** or press Enter

## Pages

### Dashboard
Single-page overview: current dasa, transits, strengths, upcoming events.
Your daily starting point.

### Chart & Varga
Sub-tabs: Chart View, Planets, Houses & Chalit, Varga Charts, Yogas.
Full chart analysis with South/North/East Indian styles.

![Chart & Varga](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/gui_chart_varga.png)

#### Special Lagnas

The consolidated planet table on the chart page includes the **special lagnas**:
the built-in sunrise-based ones (Bhava, Hora, Ghati), Sree Lagna, plus the classic
set — **Bhrigu Bindu, Indu Lagna, Varnada Lagna, Pranapada Lagna, Vighati Lagna,
Upapada Lagna** — each in longitude with nakshatra/pada/rasi.

#### User's Special Lagna (USL)

Below the consolidated planet table on the chart page is a **User's Special Lagna**
group box. It lets you define a custom lagna from any planet:

- **Planet** combo — Su/Mo/Ma/Me/Ju/Ve/Sa/Ra/Ke
- **Factor** spin box — speed multiplier `n` (the USL advances at `n × 15°/hr`)
- **Reverse** checkbox — reverse direction (typically for Rahu/Ketu)

Click **Apply** to recompute. The USL row appears in the planet table with its display
name (e.g. `Ju9` for Jupiter × 9, or `Ra3R` for Rahu × 3 reversed).

### Strengths
Sub-tabs: Shadbala (all 6 components), Arudha & Karaka, Ashtakavarga.
Three stacked tables showing planetary and house strengths.

![Strengths](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/gui_strengths.png)

### Dasas
Interactive dasa chart with a system selector. Click bars to expand antardasas.
White vertical line marks "NOW". Colored by planet.

A **Dasa System** dropdown (**Vimsottari**, Ashtottari, Yogini, Sudasa, Chara,
Narayana, Kalachakra, **Brahma**, Karaka, Moola, Shoola, Trikona, Varnada,
Sthira, Navamsa, Yogardha, Niryana-Shoola, Lagna-Kendradi) selects the system;
Vimsottari is the default. (Karaka adds a role choice; Shoola adds a seed-house row.)

Three dropdowns above the chart configure the dasa — **Seed**, **Sesham**, and **Year**:
- Seed: `Moon`, `Lagna`, `Sun`, `Kshema Tara`, `Utpanna Tara`, `Adhana Tara`
- Sesham: `Moon (reduce first MD)`, `Full (120yr cycle)`
- Year: `Solar`, `Savana`, `Tithi`

Changing any dropdown re-renders the periods instantly. These apply to nakshatra
dasas (Vimsottari, Ashtottari, Yogini) and are ignored for rasi dasas.
See [Vimsottari Dasa Options](Vimsottari-Dasa-Options) for details.

![Dasas](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/gui_dasas.png)

### Transits & Tajaka
Sub-tabs: Transits, Tajaka & TP, Mundane.
Current transits with SAV scores, solar return charts, world events.

![Transits](https://raw.githubusercontent.com/wiki/velteyn/OpenJyotish/screenshots/gui_transits.png)

### Special
Sub-tabs: Matchmaking, Prasna, Muhurta.
Two-chart compatibility, horary by number, electional timing.

The **Muhurta** sub-tab's **Choghadiya** button populates the results table with all 16
day/night slots for the selected date and location, colored by rating (Good=green,
Neutral=yellow, Bad=red). When the selected date is today, the currently-active slot is
highlighted and the detail pane shows remaining minutes.

### AI & Learn
Sub-tabs: AI Chat, AI Teacher, Knowledge, Reading.
LLM interpretation, interactive teaching, textbook search, rule-based reading.
See the [AI Complete Guide](AI-Complete-Guide) for AI screenshots.

The **Knowledge** tab searches the textbook library and offers **Import
books…** to add your own `.txt` textbooks. See [Knowledge Base](Knowledge-Base).

The **Settings** tab's **Check Provider** button auto-picks a usable chat model
 for you (reusing the one already loaded, else loading a small model, else showing
 a ≤9GB download suggestion) and displays the resolved model name in the status
 line — no manual model selection required.

 AI Chat and AI Teacher answers are rendered from Markdown (headings, bold, lists,
 tables, code) at a larger font. Reasoning-model "thinking" is never shown — only
 the final answer appears; if a model returns thinking only, a short notice is
 displayed instead of raw chain-of-thought. The Dasa, Kuta, Prasna, Muhurta,
 Knowledge Base, and Reading output panels also use the larger output font.

### Tools
Ephemeris: daily planet table for any date range.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Ctrl+O` | Import .jhd file |
| `Ctrl+S` | Save to database |
| `Ctrl+Shift+S` | Export .jhd |
| `Ctrl+B` | Browse saved charts |
| `Ctrl+Q` | Exit |

## File Menu

- **Import .jhd** — Load original JHora format
- **Save to Database** — SQLite storage
- **Export .jhd** — Save in JHora format
- **Browse Charts** — List/load/delete saved charts
- **Export Report (HTML)** — Styled, printable report
