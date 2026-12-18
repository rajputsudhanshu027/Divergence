# Development Divergence Explorer

An interactive [Streamlit](https://streamlit.io) dashboard for comparing one country's development trajectory against two or three others, using observed World Bank indicators.

Pick a focus country, pick comparison countries, and see how outcomes diverge over time: trajectories, relative gaps, structural-break sensitivity tests, data coverage, and CSV export.

> **Descriptive, not causal.** Comparison countries are user-selected, not matched controls or counterfactuals. A gap does not explain *why* outcomes differ or predict what comes next.

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Data sources](#data-sources)
- [Data snapshots and refresh](#data-snapshots-and-refresh)
- [Methodology](#methodology)
- [Case studies](#case-studies)
- [Configuration](#configuration)
- [Development](#development)
- [Limitations](#limitations)
- [Project status](#project-status)

## Features

- **8 outcome indicators**: income, health, energy, education, emissions, poverty, labor, and clean cooking.
- **32-country universe** across Asia, Latin America, Africa, and the Middle East.
- **Flexible comparisons**: one focus country vs. an equal-weight mean of 2-3 comparison countries.
- **Relative-gap analysis** with change in gap over the selected period.
- **One-break sensitivity test** using a bootstrapped maximum-Chow statistic (see [Methodology](#methodology)).
- **Coverage reporting** per country, so missing data is visible rather than hidden.
- **Reproducible data**: checksum-verified local snapshots, or live World Bank API access.
- **CSV export** including how many comparison countries contribute each year.
- **No API key or account required.**

## Quick start

Requires Python 3.10+.

```bash
git clone <your-repo-url>
cd <repo-folder>

python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt

streamlit run app.py
```

By default the app uses the checksum-verified **World Bank snapshot** if one exists in `data/`, and otherwise the **World Bank API (live)**. Synthetic demo data is only used if you explicitly select it.

## Data sources

Observations come from the [World Bank Indicators API](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392), subject to World Bank definitions, reporting gaps, and revisions.

| Measure | World Bank indicator |
| --- | --- |
| GDP per capita (constant 2015 US$) | `NY.GDP.PCAP.KD` |
| Life expectancy at birth | `SP.DYN.LE00.IN` |
| Access to electricity | `EG.ELC.ACCS.ZS` |
| Secondary school enrollment, gross | `SE.SEC.ENRR` |
| CO₂ emissions excl. LULUCF (t CO₂e per capita) | `EN.GHG.CO2.PC.CE.AR5` |
| Poverty headcount ($2.15/day, 2017 PPP) | `SI.POV.DDAY` |
| Labor force participation, ages 15+ | `SL.TLF.CACT.ZS` |
| Access to clean cooking fuels and technologies | `EG.CFT.ACCS.ZS` |

**Emissions note:** the app uses the World Bank's current CO₂-equivalent series excluding land use, land-use change, and forestry ([metadata](https://data.worldbank.org/indicator/EN.GHG.CO2.PC.CE.AR5)). It is not the older fossil-only `EN.ATM.CO2E.PC` series and should not be spliced with it.

**Caching:** live responses are cached in memory for 24 hours per running app process. Restarting the app clears the cache.

## Data snapshots and refresh

Create a reproducible snapshot (1960 through the current year):

```bash
python scripts/refresh_world_bank.py
```

Custom range or destination:

```bash
python scripts/refresh_world_bank.py --start-year 1990 --end-year 2024 --output-dir data
```

**How snapshots work**

- The script writes a hash-named, immutable CSV of observed values plus a JSON manifest (retrieval time, years, series, record counts, SHA-256 checksum). The manifest atomically points to the current CSV.
- The app verifies the checksum before using snapshot values.
- Transient API/network errors are retried. Nothing is written unless **every** request succeeds and the panel is non-empty; a failed run exits non-zero and leaves the existing snapshot usable.
- The three most recent CSV versions are kept; older ones are removed locally (recoverable via Git history if committed).
- If the manifest or CSV is missing or fails the checksum, the app shows a warning and clearly labels its synthetic fallback.
- A verified snapshot older than **45 days** stays in use with a visible stale-data warning. It never silently switches to synthetic data. A missing/invalid retrieval timestamp also warns.

### Scheduled refresh: cron (local host)

Example crontab entry running every Monday at 09:47 (host local time):

```cron
47 9 * * 1 cd /path/to/project && .venv/bin/python scripts/refresh_world_bank.py >> logs/world-bank-refresh.log 2>&1
```

Make sure `logs/` exists and is writable. Then check status:

```bash
crontab -l
tail -n 50 logs/world-bank-refresh.log
grep '"retrieved_at"' data/world_bank_manifest.json
```

The log is append-only, so configure log rotation for long-term use. To disable, run `crontab -e` and delete the entry. Avoid `crontab -r`, which removes **all** of your cron jobs. Disabling leaves the snapshot and log intact; the app keeps using the last valid snapshot and warns after 45 days.

### Scheduled refresh: GitHub Actions

The workflow at [`.github/workflows/refresh-world-bank.yml`](.github/workflows/refresh-world-bank.yml) runs Mondays at 04:17 UTC and supports manual dispatch. To activate it:

1. Push it to the repository's default branch.
2. Enable GitHub Actions.
3. Allow `GITHUB_TOKEN` write access to repository contents.

If branch protection is on, the workflow may need to open a pull request instead of pushing directly. No World Bank API key is needed.

## Methodology

1. Choose an indicator, focus country, 2-3 comparison countries, data source, and period.
2. The trajectory chart plots each selected country and the **equal-weight mean of available comparison observations** per year. Missing values are excluded from the mean.
3. **Relative gap** = `(focus − comparison mean) / |comparison mean| × 100`. **Change in gap** = last observed gap minus first observed gap, in percentage points.

### One-break sensitivity test

With at least 12 observed gap values, the app tests:

- **Null:** a single linear trend.
- **Alternative:** separate intercepts and slopes on either side of one break.

It searches candidate break points (at least 5 observations per side) and takes the maximum Chow F statistic. The p-value comes from **499 bootstrap replicates** drawn from an OLS trend plus estimated AR(1) residuals (empirical innovations resampled; autocorrelation decayed across missing-year gaps). The max-over-breaks statistic is recomputed for every replicate to account for the search. A fixed seed makes results reproducible.

**Interpret with care:**

- Inference is approximate and conditional on the selected countries and gap series.
- It assumes a one-break model and an adequate AR(1)/bootstrap approximation.
- It does **not** adjust for exploring multiple indicators, countries, comparison groups, or periods.
- The reported break year is the first observed year after the candidate boundary; no confidence interval is provided.
- Treat the p-value as evidence against *this* one-trend null, not as proof of a policy effect.

## Case studies

[CASE_STUDIES.md](CASE_STUDIES.md) contains three sourced starting points:

- Bangladesh and Ethiopia: electricity access
- Viet Nam: GDP growth and poverty context

Each pairs World Bank series with official contextual sources and avoids causal attribution. The app does not generate case-study claims, because outcome indicators alone cannot establish policy mechanisms. Verify explanations against country-specific primary sources.

## Configuration

| Setting | Purpose |
| --- | --- |
| `DDE_SNAPSHOT_DIR` | Directory for snapshots (default: project `data/`) |

Use the same path for the app and the refresh script:

```bash
DDE_SNAPSHOT_DIR="/absolute/path/to/cache" streamlit run app.py
python scripts/refresh_world_bank.py --output-dir "/absolute/path/to/cache"
```

## Development

```bash
pip install -r requirements-dev.txt
pytest
```

Demo data is deterministic and generated only to exercise the interface. It is **not** real, not calibrated to any country, and must never be cited as evidence. Live mode falls back to it only with an explicit warning and source label.

## Limitations

- Descriptive comparisons only; no causal claims.
- Indicator coverage is uneven across countries and years, and the World Bank may revise values.
- Fixed 32-country universe.
- Statistical tests are exploratory and unadjusted for multiple comparisons.
- Further source validation and more case studies are future work.

## Project status

See [PROJECT_PLAN.md](PROJECT_PLAN.md) for scope and evaluation measures.

## License

Add a `LICENSE` file (for example MIT) and reference it here before publishing.
