# Reddit r/dankmemes Top Viral Memes Engagement Dataset

> Top viral Reddit meme posts with upvotes, awards, timestamps, and metadata — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-961-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`961` total rows, `0.1 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/reddit-top-memes-engagement-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `dankmemes_top_1000.parquet` | 961 | 0.08 MB | [Download Parquet](https://github.com/everyinfra/reddit-top-memes-engagement-dataset/relea |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `dankmemes_top_1000.parquet` | 961 | 0.08 MB | created_utc, distinguished, edited, id, is_original_content |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/reddit-top-memes-engagement-dataset/releases/download/v2026.12/dankmemes_top_1000.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("dankmemes_top_1000.parquet")
```

## Schema Preview (`dankmemes_top_1000.parquet`)

| Column | Parquet Type |
| --- | --- |
| `created_utc` | `VARCHAR` |
| `distinguished` | `VARCHAR` |
| `edited` | `VARCHAR` |
| `id` | `VARCHAR` |
| `is_original_content` | `VARCHAR` |
| `link_flair_text` | `VARCHAR` |
| `locked` | `VARCHAR` |
| `num_comments` | `VARCHAR` |
| `over_18` | `VARCHAR` |
| `permalink` | `VARCHAR` |
| `score` | `VARCHAR` |
| `spoiler` | `VARCHAR` |
| `stickied` | `VARCHAR` |
| `title` | `VARCHAR` |
| `upvote_ratio` | `VARCHAR` |
| `url` | `VARCHAR` |
| `username` | `VARCHAR` |
| `comment_karma` | `VARCHAR` |

## Weekly Rolling Snapshots & Live API Extension

We refresh this repository on a recurring schedule via GitHub Actions. If your pipeline needs real-time or custom-filtered records beyond the static release, run `scripts/fetch_latest.py` with an [EveryInfra API key](https://everyinfra.com/?ref=g3-gh-memes-c&utm_source=github&utm_medium=dataset&utm_campaign=reddit-top-memes-engagement-dataset) (Track live viral social posts across Reddit, TikTok, Instagram, and X via EveryInfra.).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset maxspunnring/reddit-rdankmemes-top-1000-memes and original public platform records) and enriched with reproducible refresh tooling._
