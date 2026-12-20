<div align="center">

<img src="assets/banner.svg" alt="Development Divergence Explorer: comparing development trajectories" width="100%">

<br>

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io)
[![Data](https://img.shields.io/badge/Data-World%20Bank%20API-009FDA)](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392)
[![No API key](https://img.shields.io/badge/API%20key-not%20required-2ea44f)](#-quick-start)

**Compare one country's development trajectory against two or three others, using observed World Bank indicators.**

[Features](#-features) · [Quick start](#-quick-start) · [Data](#-data-sources) · [Snapshots](#-data-snapshots-and-refresh) · [Methodology](#-methodology) · [Limitations](#-limitations)

</div>

> **Descriptive, not causal.** Comparison countries are user-selected, not matched controls or counterfactuals. A gap does not explain *why* outcomes differ or predict what comes next.

## ✨ Features

| | Capability | Details |
| --- | --- | --- |
| 📈 | **8 outcome indicators** | Income, health, energy, education, emissions, poverty, labor, clean cooking |
| 🌍 | **32-country universe** | Asia, Latin America, Africa, and the Middle East |
| ⚖️ | **Flexible comparisons** | One focus country vs. the equal-weight mean of 2-3 comparison countries |
| 📐 | **Relative-gap analysis** | Gap per year plus change in gap over the selected period |
| 🔍 | **Break sensitivity test** | Bootstrapped maximum-Chow statistic for a single structural break |
| 🧾 | **Coverage reporting** | Per-country coverage, so missing data is visible, not hidden |
| 🔒 | **Reproducible data** | Checksum-verified snapshots or live World Bank API |
| ⬇️ | **CSV export** | Includes how many comparison countries contribute each year |

No API key or account is required.

## 🔄 How it works

```mermaid
flowchart LR
    A[World Bank API] --> B[Snapshot script<br/>SHA-256 manifest]
    A --> C[Live mode<br/>24h cache]
    B --> D[Streamlit app]
    C --> D
    D --> E[Trajectories<br/>+ comparison mean]
    E --> F[Relative gap]
    F --> G[One-break test]
    F --> H[CSV export]
```

## 🚀 Quick start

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

## 📊 Data sources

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

## 🗄️ Data snapshots and refresh

Create a reproducible snapshot (1960 through the current year):

```bash
python scripts/refresh_world_bank.py
```

Custom range or destination:

```bash
python scripts/refresh_world_bank.py --start-year 1990 --end-year 2024 --output-dir data
```

<details>
<summary><b>How snapshots work</b></summary>

- The script writes a hash-named, immutable CSV of observed values plus a JSON manifest (retrieval time, years, series, record counts, SHA-256 checksum). The manifest atomically points to the current CSV.
- The app verifies the checksum before using snapshot values.
- Transient API/network errors are retried. Nothing is written unless **every** request succeeds and the panel is non-empty; a failed run exits non-zero and leaves the existing snapshot usable.
- The three most recent CSV versions are kept; older ones are removed locally (recoverable via Git history if committed).
- If the manifest or CSV is missing or fails the checksum, the app shows a warning and clearly labels its synthetic fallback.
- A verified snapshot older than **45 days** stays in use with a visible stale-data warning. It never silently switches to synthetic data. A missing or invalid retrieval timestamp also warns.

</details>

<details>
<summary><b>Scheduled refresh: cron (local host)</b></summary>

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

</details>

<details>
<summary><b>Scheduled refresh: GitHub Actions</b></summary>

The workflow at [`.github/workflows/refresh-world-bank.yml`](.github/workflows/refresh-world-bank.yml) runs Mondays at 04:17 UTC and supports manual dispatch. To activate it:

1. Push it to the repository's default branch.
2. Enable GitHub Actions.
3. Allow `GITHUB_TOKEN` write access to repository contents.

If branch protection is on, the workflow may need to open a pull request instead of pushing directly. No World Bank API key is needed.

</details>

## 🧪 Methodology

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

## 📚 Case studies

[CASE_STUDIES.md](CASE_STUDIES.md) contains three sourced starting points:

- Bangladesh and Ethiopia: electricity access
- Viet Nam: GDP growth and poverty context

Each pairs World Bank series with official contextual sources and avoids causal attribution. The app does not generate case-study claims, because outcome indicators alone cannot establish policy mechanisms. Verify explanations against country-specific primary sources.

## ⚙️ Configuration

| Setting | Purpose |
| --- | --- |
| `DDE_SNAPSHOT_DIR` | Directory for snapshots (default: project `data/`) |

Use the same path for the app and the refresh script:

```bash
DDE_SNAPSHOT_DIR="/absolute/path/to/cache" streamlit run app.py
python scripts/refresh_world_bank.py --output-dir "/absolute/path/to/cache"
```

## 🛠️ Development

```bash
pip install -r requirements-dev.txt
pytest
```

Demo data is deterministic and generated only to exercise the interface. It is **not** real, not calibrated to any country, and must never be cited as evidence. Live mode falls back to it only with an explicit warning and source label.

## ⚠️ Limitations

- Descriptive comparisons only; no causal claims.
- Indicator coverage is uneven across countries and years, and the World Bank may revise values.
- Fixed 32-country universe.
- Statistical tests are exploratory and unadjusted for multiple comparisons.
- Further source validation and more case studies are future work.

## 🗺️ Project status

See [PROJECT_PLAN.md](PROJECT_PLAN.md) for scope and evaluation measures.

## 📄 License

Add a `LICENSE` file (for example MIT) and reference it here before publishing.
