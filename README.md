# Austin Animal Center Shelter Intakes & Adoption Outcomes Dataset

> Municipal animal shelter intake, breed, age, and adoption outcome records — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-240,540-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`240,540` total rows, `6.8 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/austin-animal-shelter-outcomes-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `aac_intakes_outcomes.parquet` | 79,672 | 3.09 MB | [Download Parquet](https://github.com/open-data-benchmarks/austin-animal-shelter-outcomes- |
| `aac_intakes.parquet` | 80,187 | 2.06 MB | [Download Parquet](https://github.com/open-data-benchmarks/austin-animal-shelter-outcomes- |
| `aac_outcomes.parquet` | 80,681 | 1.65 MB | [Download Parquet](https://github.com/open-data-benchmarks/austin-animal-shelter-outcomes- |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `aac_intakes_outcomes.parquet` | 79,672 | 3.09 MB | age_upon_outcome, animal_id_outcome, date_of_birth, outcome_subtype, outcome_type |
| `aac_intakes.parquet` | 80,187 | 2.06 MB | age_upon_intake, animal_id, animal_type, breed, color |
| `aac_outcomes.parquet` | 80,681 | 1.65 MB | age_upon_outcome, animal_id, animal_type, breed, color |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/austin-animal-shelter-outcomes-dataset/releases/download/v2026.12/aac_intakes_outcomes.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("aac_intakes_outcomes.parquet")
```

## Schema Preview (`aac_intakes_outcomes.parquet`)

| Column | Parquet Type |
| --- | --- |
| `age_upon_outcome` | `VARCHAR` |
| `animal_id_outcome` | `VARCHAR` |
| `date_of_birth` | `VARCHAR` |
| `outcome_subtype` | `VARCHAR` |
| `outcome_type` | `VARCHAR` |
| `sex_upon_outcome` | `VARCHAR` |
| `age_upon_outcome_(days)` | `VARCHAR` |
| `age_upon_outcome_(years)` | `VARCHAR` |
| `age_upon_outcome_age_group` | `VARCHAR` |
| `outcome_datetime` | `VARCHAR` |
| `outcome_month` | `VARCHAR` |
| `outcome_year` | `VARCHAR` |
| `outcome_monthyear` | `VARCHAR` |
| `outcome_weekday` | `VARCHAR` |
| `outcome_hour` | `VARCHAR` |
| `outcome_number` | `VARCHAR` |
| `dob_year` | `VARCHAR` |
| `dob_month` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-animal-d&utm_source=github&utm_medium=dataset&utm_campaign=austin-animal-shelter-outcomes-dataset) for structured `googlemaps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset aaronschlegel/austin-animal-center-shelter-intakes-and-outcomes and original public platform records) and enriched with reproducible refresh tooling._
