# CLI Reference

All 27 CLI commands. Birth data format: `"YYYY-MM-DD HH:MM TZ LAT LON"`

## Chart & Analysis

| Command | Description |
|---------|-------------|
| `chart` | Rasi chart with planets, houses, upagrahas, outer planets |
| `chart --chalit` | Show cusp-based (bhava) house positions |
| `yogas` | Detect 200+ planetary combinations |
| `shadbala` | Six-fold planetary strength |
| `shadbala --bhava` | House strength (Bhava Bala) |
| `shadbala --vimsopaka` | Varga-weighted strength |
| `ashtakavarga` | BAV, SAV, Sodhya Pinda, Kakshya |
| `varga` | Any divisional chart (D-1 through D-150) |

## Timing & Forecasting

| Command | Description |
|---------|-------------|
| `dasa` | Vimsottari dasa periods |
| `dasa-timeline` | Text bar chart with now-marker |
| `transit` | Current transits with SAV scores |
| `tajaka` | Solar return chart |
| `tithi-pravesha` | Annual solar-tithi ingress |
| `progression` | Secondary progressions (1 day = 1 year) |
| `conditional-dasas` | List which additional dasas apply |

## Special Topics

| Command | Description |
|---------|-------------|
| `kuta` | Marriage compatibility (Porutham + Ashta Koota) |
| `prasna` | Horary (108/249/Nadi modes) |
| `muhurta` | Electional — 11 task types |
| `mundane` | World events, eclipses, ingresses |
| `compare` | Natal vs transit or two-chart comparison |
| `panchanga` | Monthly calendar (tithi/nakshatra/rahu kalam) |

## AI & Knowledge

| Command | Description |
|---------|-------------|
| `ai` | LLM chart reading (Ollama/LM Studio) |
| `teach` | AI Teacher — learn Vedic astrology |
| `knowledge` | Search 16 Vedic textbooks (FTS5) |
| `interpret` | Rule-based chart reading |

## Export & Utilities

| Command | Description |
|---------|-------------|
| `analyze` | AI-friendly JSON — all 16 data sections |
| `export` | HTML report (printable to PDF) |
| `ephemeris` | Daily planet table for any date range |
| `lagnas` | All special lagnas with meanings |
| `learning` | Marana karaka, KP sub-lords, vaiseshikamsas |
| `chakras` | Sarvatobhadra + Kota chakras |
| `tui` | Launch interactive terminal UI |
| `gui` | Launch desktop GUI |
