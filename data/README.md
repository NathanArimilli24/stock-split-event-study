# Data

This project uses CRSP (Center for Research in Security Prices) data accessed
through Wharton Research Data Services (WRDS). **CRSP data is licensed and cannot
be redistributed, so no raw data files are stored in this repository.** Anyone
with an institutional WRDS subscription can reproduce every dataset by running
[`../code/event_study_stock_splits.ipynb`](../code/event_study_stock_splits.ipynb),
which pulls the data live and writes the intermediate files described below.

## Source tables

| WRDS table | What it provides | Filters applied in the pull |
|---|---|---|
| `crsp.dsedist` | Distribution events (splits, dividends, etc.) | `distcd = 5523` (pure forward stock split), `facshr > 0`, ex-date within 1970-2024 |
| `crsp.dsf` | Daily stock file: returns, prices, shares outstanding | Joined to `crsp.dsenames` for `exchcd in (1,2,3)` (NYSE, AMEX, NASDAQ) and `shrcd in (10,11)` (ordinary U.S. common shares); restricted to splitting firms |
| `crsp.dsi` | Daily market index | CRSP value-weighted return `vwretd`, used as the market return proxy |

## Key fields

| Field | Meaning |
|---|---|
| `permno` | CRSP permanent security identifier (one per share class) |
| `distcd` | Distribution code; `5523` = forward stock split |
| `facshr` | Split factor (shares added per share held); `> 0` keeps forward splits, excludes reverse splits |
| `dclrdt` | Declaration / announcement date (first event definition) |
| `exdt` | Ex-distribution date, when the split actually takes effect (second event definition) |
| `ret` | Daily holding-period return; CRSP sentinel `-99.0` is treated as missing |
| `prc` | Daily closing price; stored negative when it is a bid-ask midpoint, so `abs(prc)` is used |
| `shrout` | Shares outstanding, in thousands |
| `vwretd` | CRSP value-weighted daily market return (includes distributions) |

## Intermediate files written by the notebook (not committed)

These are produced locally when the notebook runs and are excluded by
`.gitignore`:

- `splits_raw.parquet`, `returns_raw.parquet`, `market_raw.parquet` — raw pulls
- `panel_ann_early.parquet`, `panel_ann_late.parquet`, `panel_ex_early.parquet`,
  `panel_ex_late.parquet` — the four event-time panels (announcement / ex-date
  by 1970-1999 / 2000-2024)

## Sample at a glance (from the full run)

- Raw split events pulled: **16,248**; after cleaning: **14,871**
- Daily return observations: **34.4 million** across **14,121** trading days
- Event counts feeding the four panels: 11,782 / 3,076 announcement events and
  11,750 / 3,121 ex-date events for the early / late subperiods
