# Public Transit Ridership & Bottleneck Monitor

Station managers can compare forecast demand and unusual ridership spikes across four NYC station complexes.

**Release:** verified historical replay on real public data, not a live deployment. Open [the static dashboard](site/index.html) after cloning or serve it below. The [metrics](site/metrics.json) identify the training/test dates, baseline, evaluation, and source hashes. [Download the segment results](site/segments.csv).

## Run the project

```bash
python -m pip install -r requirements.txt
python run.py
python verify.py
python -m http.server 8000 --directory site
```

The pipeline downloads and caches source data on first use. Set `PORTFOLIO_DATA` to use an existing local cache. Run the last command and open localhost:8000, or build this repository's Docker image to host the published report.

## Data and evaluation

[MTA Subway Hourly Ridership, sourced from NY Open Data. Only aggregate counts are emitted.](https://data.ny.gov/Transportation/MTA-Subway-Hourly-Ridership-2020-2024/wujg-7c2s) Raw data is downloaded at runtime and not republished here. Model is histogram gradient boosting. The training-to-test split is chronological; tuning was not performed on the test set.

* Full 2024, four station complex IDs (602, 607, 610, 611), local clock as published. Data cover counted or estimated entries, not platforms, crowding or train capacity.
* Quarter 4 is held out. Local-clock repeated fall-back hour is combined by the aggregate source query; spring-forward creates a gap. Missing lag timestamps are never imputed as zero.
* Training station 90th-percentile predictions flag peak review. The largest positive residual flags a candidate anomaly, not confirmed disruption; use turnstile and operations logs before action.

## Monitoring and limits

Watch missing or duplicate timestamps, missing features, and changes in the scoring population. When outcomes arrive, track performance by month and operating segment against the baseline. Use a prospective replay before replacing the reference with the learned model. The reports do not execute operational actions.

## Repository contents

- `ingest.py`: source retrieval, validation and feature input preparation.
- `run.py`: model training, baseline, holdout scoring and report generation.
- `site/`: versioned report, aggregates and held-out metrics.
- `verify.py`: output contract and chronology checks; can run without external data.
- `Dockerfile`: optionally serve the static report in a container.
