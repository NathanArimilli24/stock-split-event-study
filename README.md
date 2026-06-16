# Stock Split Event Study: Abnormal Returns Around Stock Splits

An event study testing whether stock splits move prices, replicating and
extending Grinblatt, Masulis, and Titman (1984) on CRSP data from 1970 to 2024.
The analysis separates two event definitions (the **announcement date** and the
**ex-date**) across two subperiods (**1970-1999** and **2000-2024**), giving four
event panels in total.

## The question

In a frictionless market a stock split should not matter. It multiplies the
share count and divides the price proportionally, leaving market cap, cash flows,
and ownership unchanged, so under the efficient markets hypothesis there should
be no abnormal return. Yet the empirical literature has long found significant
positive returns around splits. This project measures that effect directly and
asks where it lives: at the **announcement**, where information is released, or at
the **ex-date**, where the split is mechanically executed.

- **H0:** stock split events generate no abnormal return.
- **H1:** announcements carry a positive signal (abnormal return at the
  declaration); ex-dates, being administrative, should show little to no effect.

## Approach

1. **Data.** Pull forward stock splits from CRSP `dsedist` (`distcd = 5523`,
   `facshr > 0`), daily returns from `dsf` (NYSE/AMEX/NASDAQ, ordinary common
   shares), and the value-weighted market index from `dsi`, all via WRDS.
2. **Event panels.** Align each firm-event in event time (τ), where τ = 0 is the
   event day, keeping τ ∈ [−40, +50] in trading-day units. Build four panels
   (announcement / ex-date × early / late) and drop events that lack a complete
   estimation window.
3. **Abnormal returns.** Estimate expected returns with the **constant mean
   model** over a post-event estimation window τ ∈ [4, 43], then compute abnormal
   returns (AR), cumulative abnormal returns (CAR), average abnormal returns
   (AAR), and cumulative average abnormal returns (CAAR), with cross-sectional
   standard errors and t-statistics.
4. **Robustness.** Re-estimate over the alternative window τ ∈ [11, 50] and
   compare.

## Headline results

The announcement carries a large, highly significant positive abnormal return in
both eras. The ex-date effect is real but much weaker, and weakest of all in the
modern period, exactly the pattern the signaling view predicts.

| Panel | N events | AAR at τ = 0 | t-stat | Effect fades by |
|---|---:|---:|---:|---:|
| Announcement 1970-1999 | 11,782 | **+1.59%** | 41.9 | τ ≈ +5 |
| Announcement 2000-2024 | 3,076 | **+1.26%** | 13.2 | τ ≈ +6 |
| Ex-date 1970-1999 | 11,750 | **+1.45%** | 30.5 | τ ≈ +4 |
| Ex-date 2000-2024 | 3,121 | **+0.63%** | 6.7 | τ = 0 (clean cutoff) |

*AAR = average abnormal return on the event day, constant mean model, estimation
window [4, 43]. All four event-day effects are significant at the 1% level. N is
the number of split events in the subperiod; the analyzed event-day sample is
slightly smaller (roughly 11,200 / 2,380 / 11,240 / 2,420 firm-events after
requiring a complete return window), which is the N shown in the CAAR figures.*

![CAAR around stock splits, primary window](output/caar_plots_primary.png)

Re-estimating over the window [11, 50] moves the event-day CAAR by at most ~1.2
percentage points and leaves every sign and significance conclusion unchanged.

**What it means.** The announcement effect rejects H0 in both subperiods and is
consistent with the signaling and attention hypotheses: firms tend to split when
managers are optimistic, and the announcement draws attention the market reads as
credible information. The muted ex-date response supports the view that the split
execution itself is close to a non-event. A significant pre-announcement run-up
points to information leakage or self-selection (firms split after strong
returns), echoing Fama, Fisher, Jensen, and Roll (1969).

## Exploratory findings

- **Splits are far rarer since 2000.** Activity peaked in **1983 (857 splits)**
  and stayed high through the late 1990s, then fell sharply, dropping below ~80
  per year by the 2010s. This coincides with the rise of fractional-share
  trading, which weakened the accessibility rationale for splitting.
- **Splitting firms got much larger.** Median market cap of splitting firms rose
  from ~$0.12B in 1983 to ~$20B in 2024, with mean spikes in 2020, 2022, and 2024
  driven by mega-cap splits (Apple, Tesla, Amazon, NVIDIA).
- **Announcements cluster in calendar time.** The busiest day was **October 18,
  1989 with 35 announcements**, and 596 days carried five or more. Clustering
  induces cross-sectional correlation that inflates t-statistics, so the reported
  significance levels are best read as upper bounds.

## Repository structure

```
.
|- code/        event_study_stock_splits.ipynb + requirements.txt
|- data/        data dictionary and WRDS access notes (no raw data; CRSP is licensed)
|- output/      figures (PNG) and result tables (CSV) extracted from the full run
|- report/      written report (docx + pdf), slides (pptx + pdf), assignment prompt
|- README.md    this file
```

## Results in `output/`

- `splits_per_year.png`, `mktcap_by_year.png`, `announcement_clustering.png` — EDA
- `caar_plots_primary.png`, `caar_plots_robust.png` — the four CAAR plots, both windows
- `aar_table_*.csv` — the four AAR tables (τ ∈ [−10, 10]) for the primary window
- `aar_table_robust_*.csv` — the same four tables for the robustness window
- `event_counts.csv`, `robustness_window_comparison.csv` — panel sizes and the CAAR comparison

## Reproducing the analysis

The data is pulled live from CRSP through WRDS, which requires an **institutional
subscription**. With access:

```bash
pip install -r code/requirements.txt
jupyter notebook code/event_study_stock_splits.ipynb
```

The first cell calls `wrds.Connection()` and prompts for WRDS credentials. The
notebook then pulls the data, builds the panels, runs the event study, and writes
all figures and tables. Without WRDS access the code cannot be re-run, but the
notebook ships with its outputs intact, and everything in `output/` is extracted
directly from that run.

## Honest caveats

- **Reproducibility depends on WRDS.** CRSP is proprietary; the data is not (and
  cannot be) included here. The committed figures and tables come from the actual
  full run recorded in the notebook.
- **Announcement clustering inflates t-statistics.** The cross-sectional t-test
  assumes events are independent; clustered announcement dates violate that, so
  the very large t-values overstate true significance. The signs and economic
  magnitudes are robust; the exact p-values are not.
- **The CAAR level is partly a design artifact.** Because expected returns are
  estimated from a post-event window (as the project requires), the baseline sits
  below the elevated pre-event returns, so nearly every pre-event day carries a
  small positive abnormal return. Cumulating from τ = −40 lifts the event-day
  CAAR into the +10% to +12% range; the daily AAR at τ = 0 is the cleaner measure
  of the event itself.
- **Constant mean model only.** A market-model specification is implemented in the
  code as an alternative but is not part of the reported results; Fama-French
  adjustments and a direct look at liquidity around splits are left for future
  work.

## Reference

Grinblatt, M., Masulis, R. W., and Titman, S. (1984). "The valuation effects of
stock splits and stock dividends." *Journal of Financial Economics*, 13(4),
461-490.
