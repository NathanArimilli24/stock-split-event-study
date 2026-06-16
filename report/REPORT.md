# Stock Split Event Study: Written Report

This is the readable, web-native version of the written report. The formatted
deliverables are [`written_report.pdf`](written_report.pdf) and the slide deck
[`slides.pdf`](slides.pdf). All figures and tables below are drawn from the
actual run recorded in
[`../code/event_study_stock_splits.ipynb`](../code/event_study_stock_splits.ipynb).

## Economic motivation

A stock split divides a company's shares into more, smaller units without
changing market cap or any shareholder's percentage of ownership. Because it does
not materially change the equity, in a frictionless market it should have no
effect on value, and we should see no abnormal returns. In practice, several
empirical and behavioral channels could still move prices around a split. High
nominal prices can discourage retail investors (less of a barrier now that
fractional shares exist, but historically real), so a split that lowers the price
may widen the investor base and improve liquidity. There is also an attention and
signaling story: managers may choose to split when they believe the stock is
undervalued or will keep performing well, and the announcement draws scrutiny
that can lead the market to revalue the firm. This study tests the theoretical
non-effect against actual market behavior, separately at the announcement and at
the ex-date.

**Hypotheses.** H0: split events generate no abnormal return. H1: announcements
act as a positive signal and generate abnormal returns concentrated at the
declaration, while ex-dates, being administrative, show little to no effect.

## Dataset definitions

Two events are studied. The **announcement date** (`dclrdt`) is when the company
tells the market it intends to split and on what terms. The **ex-date** (`exdt`)
is when the split actually takes effect and current holders receive the new
shares. Both matter for different reasons: the announcement draws attention and
prompts research into the firm, while the ex-date is when the mechanical change
hits the market and the stock potentially becomes more accessible. The sample
runs 1970-2024 and is split at the year 2000 into two subperiods, 1970-1999 and
2000-2024. A striking difference between them is that splits were far more common
before 2000, which is consistent with the liquidity story: split activity fell as
fractional-share trading made high-priced stocks accessible to retail investors.

## Data inclusion and exclusion

Data comes from CRSP through WRDS. The sample period is 1970-2024, broken at 2000.
Only distribution code `5523` (stock splits) is kept, with split factor
`facshr > 0` to ensure a genuine forward split. Exchange codes 1, 2, and 3 (NYSE,
AMEX, NASDAQ) and share codes 10 and 11 (ordinary common stock) are retained.
Different share classes of the same firm have different `permno`s and are kept
separate rather than combined, which avoids problems when a firm splits only one
of its share classes. For missing values, records lacking a `permno`, `dclrdt`,
or `exdt` are dropped, CRSP's `-99.0` missing-return sentinel is set to missing,
and any firm-event that does not have returns across the full estimation window is
dropped so that expected returns are estimated on a complete and comparable basis.

## Design choices

Market reactions are examined over a broad event window of τ ∈ [−40, 40] and a
zoomed window of τ ∈ [−10, 10] for both event types. The broad window reveals any
run-up or post-event drift; the zoomed window isolates the immediate reaction at
τ = 0. Expected-return parameters are estimated over a **post-event** window. A
post-event window is used deliberately: there is a pronounced run-up into the
event that would bias a pre-event baseline. The primary window is τ ∈ [4, 43],
which begins after the bulk of the split reaction has settled (abnormal returns
historically fade within a few days), and τ ∈ [11, 50] is used as a robustness
check that keeps the estimation window further from the event with no overlap. The
window is kept close to the event so the baseline does not pick up noise from
unrelated events further out.

## Estimation model

Two standard models were considered. The **constant mean model** estimates a
firm's expected return as its own average return over the estimation window; it is
firm-specific and robust to model misspecification. The **market model** instead
expresses expected return as `alpha + beta * R_market`, controlling for
market-wide movements. The reported analysis uses the constant mean model, on the
view that the splitting firm's own return history is the most direct benchmark for
its behavior. The market model is implemented in the code as an alternative.

## Formula specification

For firm `i` on event-time day τ:

- **Abnormal return:** `AR_i(τ) = R_i(τ) − E[R_i]`, where under the constant mean
  model `E[R_i]` is firm `i`'s average return over the estimation window [4, 43].
- **Cumulative abnormal return:** `CAR_i(τ1, τ2) = sum of AR_i(s) for s in [τ1, τ2]`,
  computed per firm-event.
- **Average abnormal return:** `AAR(τ) = (1/N) * sum_i AR_i(τ)`, the
  cross-sectional mean at each τ (reported in percent).
- **Cumulative average abnormal return:** `CAAR(τ) = sum of AAR(s)` cumulated from
  τ = −40.
- **Standard error of AAR:** `SE_AAR(τ) = s(τ) / sqrt(N)`, where `s(τ)` is the
  cross-sectional standard deviation of abnormal returns at τ.
- **Standard error of CAAR:** propagated as `sqrt(sum of Var_AAR(s))`, assuming
  independence across days.
- **t-statistic:** `t(τ) = AAR(τ) / SE_AAR(τ)`, tested against H0: AAR(τ) = 0;
  `|t| > 1.96` rejects at the 5% level.

The day-independence assumption behind the CAAR standard error is standard in
cross-sectional event studies. Calendar clustering of announcements can induce
cross-event correlation and inflate t-statistics; this is assessed in the
clustering analysis below.

## Exploratory data analysis

### Splits over time

![Stock split frequency by year](../output/splits_per_year.png)

Split frequency peaked in **1983 with 857 events** and stayed high through the
late 1990s, with a second wave above 400 events per year. After 2000 activity
fell sharply, dropping below 300 almost immediately and continuing down to fewer
than ~80 per year by the 2010s. This break coincides with the rise of
fractional-share trading, which removed the accessibility rationale for splitting.
The early subperiod has 11,782 announcement events versus only 3,076 in
2000-2024, a 74% reduction.

### Announcement clustering

![Announcement clustering](../output/announcement_clustering.png)

The peak clustering date is **October 18, 1989, with 35 announcements**. Across
the sample the mean is 2.18 announcements per active day and the median is 2, but
596 days had five or more and 30 days had ten or more, a clearly right-skewed
distribution. Clustering is a concern for inference: when many firms announce on
the same calendar date, their τ = 0 abnormal returns share the same market-wide
shock, inducing cross-sectional correlation that the standard t-test ignores. The
result is that the standard error understates true sampling variance and inflates
t-statistics. This matters most in the dense 1970-1999 window and is treated as a
limitation of the standard-error approach.

### Market cap of splitting firms

![Market cap of splitting firms by year](../output/mktcap_by_year.png)

Median market cap of splitting firms trends up over time, from ~$0.04B in 1975 to
~$1.44B by 1999 and ~$20.05B in 2024, broadly tracking growth in overall market
size. The mean stays close to the median for most of the sample but spikes
dramatically in 2020 (~$196B mean vs ~$8B median), 2022 (~$214B vs ~$2B), and 2024
(~$177B vs ~$20B). These spikes are driven by a handful of mega-cap technology
splits (Apple and Tesla in 2020; Amazon, Alphabet, and Tesla in 2022; NVIDIA in
2024). The stability of the median confirms the outlier nature of these events and
underscores that the modern subperiod, while smaller in count, contains
qualitatively larger firms than the earlier one.

## Results

Across all four panels the same picture emerges: a large, highly significant
positive abnormal return on the event day, concentrated almost entirely at the
announcement, with weaker reactions at the ex-date.

![Four CAAR plots, primary estimation window](../output/caar_plots_primary.png)

The event counts below (N = 11,782 / 3,076 / 11,750 / 3,121) are the number of
split events in each subperiod. The analyzed event-day sample is slightly smaller
(roughly 11,200 / 2,380 / 11,240 / 2,420 firm-events after requiring a complete
return window), which is the N printed in the CAAR figures above.

**Announcement date.** In 1970-1999 (N = 11,782) the event-day AAR is **+1.59%
(t = 41.9)**, by far the largest single-day effect in the window. Abnormal returns
are already significantly positive in the run-up (about +0.21% to +0.35% per day
from τ = −10 to −1) and the effect fades quickly, becoming insignificant by about
τ = +5. Cumulated from τ = −40, the CAAR reaches +10.12% at the event day. In
2000-2024 (N = 3,076) the event-day AAR is **+1.26% (t = 13.2)**; despite a sample
74% smaller the effect is still highly significant, pre-event drift is again
present, and the event-day CAAR is +12.05%.

**Ex-date.** In 1970-1999 (N = 11,750) the event-day AAR is **+1.45% (t = 30.5)**,
but the pre-event drift is smaller than at the announcement and the effect
disappears by about τ = +4 (event-day CAAR +10.67%). In 2000-2024 (N = 3,121) the
event-day AAR falls to **+0.63% (t = 6.7)**, the weakest of the four panels, with
almost all surrounding days insignificant (event-day CAAR +10.95%).

**Robustness.** Re-estimating over τ ∈ [11, 50] leaves every conclusion intact.
The event-day CAAR moves by at most ~1.2 percentage points across the four panels,
and by less than 0.2 percentage points for both ex-date panels, so the direction
and significance of the results are not sensitive to the estimation window.

### AAR tables (τ ∈ [−10, 10], constant mean model, primary window [4, 43])

**Announcement, 1970-1999 (N = 11,782)**

| Tau | AAR (%) | Std Error (%) | t-statistic |
|---:|---:|---:|---:|
| -10 | 0.2457 | 0.0272 | 9.03 |
| -9 | 0.2205 | 0.0262 | 8.42 |
| -8 | 0.3136 | 0.0274 | 11.43 |
| -7 | 0.2203 | 0.0277 | 7.95 |
| -6 | 0.2485 | 0.0295 | 8.43 |
| -5 | 0.2414 | 0.0286 | 8.45 |
| -4 | 0.2064 | 0.0277 | 7.45 |
| -3 | 0.2462 | 0.0274 | 8.99 |
| -2 | 0.3089 | 0.0284 | 10.86 |
| -1 | 0.3523 | 0.0295 | 11.95 |
| 0 | 1.5925 | 0.038 | 41.92 |
| 1 | 1.156 | 0.0386 | 29.93 |
| 2 | 0.4206 | 0.0312 | 13.49 |
| 3 | 0.1283 | 0.0287 | 4.47 |
| 4 | 0.0655 | 0.0274 | 2.39 |
| 5 | 0.0378 | 0.0266 | 1.42 |
| 6 | 0.0553 | 0.0257 | 2.15 |
| 7 | -0.0143 | 0.0252 | -0.57 |
| 8 | -0.0393 | 0.0269 | -1.46 |
| 9 | -0.0152 | 0.0278 | -0.55 |
| 10 | 0.0131 | 0.0267 | 0.49 |

**Announcement, 2000-2024 (N = 3,076)**

| Tau | AAR (%) | Std Error (%) | t-statistic |
|---:|---:|---:|---:|
| -10 | 0.2341 | 0.0705 | 3.32 |
| -9 | 0.3818 | 0.0691 | 5.52 |
| -8 | 0.2893 | 0.069 | 4.19 |
| -7 | 0.2751 | 0.0688 | 4.0 |
| -6 | 0.2621 | 0.0711 | 3.69 |
| -5 | 0.2661 | 0.066 | 4.03 |
| -4 | 0.3647 | 0.0698 | 5.23 |
| -3 | 0.3479 | 0.0749 | 4.65 |
| -2 | 0.2479 | 0.0629 | 3.94 |
| -1 | 0.2141 | 0.0683 | 3.14 |
| 0 | 1.2591 | 0.0956 | 13.17 |
| 1 | 1.1751 | 0.0975 | 12.05 |
| 2 | 0.4414 | 0.081 | 5.45 |
| 3 | 0.257 | 0.0747 | 3.44 |
| 4 | 0.1374 | 0.0673 | 2.04 |
| 5 | 0.1682 | 0.0678 | 2.48 |
| 6 | 0.0536 | 0.0685 | 0.78 |
| 7 | 0.0569 | 0.0662 | 0.86 |
| 8 | 0.1413 | 0.0695 | 2.03 |
| 9 | -0.0006 | 0.0667 | -0.01 |
| 10 | 0.0032 | 0.0632 | 0.05 |

**Ex-date, 1970-1999 (N = 11,750)**

| Tau | AAR (%) | Std Error (%) | t-statistic |
|---:|---:|---:|---:|
| -10 | -0.0292 | 0.0261 | -1.12 |
| -9 | 0.0094 | 0.0264 | 0.36 |
| -8 | 0.0738 | 0.0262 | 2.82 |
| -7 | 0.1113 | 0.0271 | 4.11 |
| -6 | 0.0864 | 0.0264 | 3.27 |
| -5 | 0.0378 | 0.026 | 1.45 |
| -4 | 0.0837 | 0.026 | 3.22 |
| -3 | 0.1013 | 0.0257 | 3.95 |
| -2 | 0.2133 | 0.0257 | 8.31 |
| -1 | 0.3595 | 0.0278 | 12.94 |
| 0 | 1.4502 | 0.0476 | 30.45 |
| 1 | 0.539 | 0.0384 | 14.05 |
| 2 | 0.346 | 0.0359 | 9.65 |
| 3 | 0.1962 | 0.0351 | 5.59 |
| 4 | 0.0264 | 0.0329 | 0.8 |
| 5 | -0.0609 | 0.0324 | -1.88 |
| 6 | 0.039 | 0.032 | 1.22 |
| 7 | 0.0502 | 0.0318 | 1.58 |
| 8 | -0.0353 | 0.0312 | -1.13 |
| 9 | -0.0495 | 0.0315 | -1.57 |
| 10 | -0.0688 | 0.0313 | -2.19 |

**Ex-date, 2000-2024 (N = 3,121)**

| Tau | AAR (%) | Std Error (%) | t-statistic |
|---:|---:|---:|---:|
| -10 | 0.1294 | 0.082 | 1.58 |
| -9 | 0.0446 | 0.0737 | 0.6 |
| -8 | 0.1567 | 0.0977 | 1.6 |
| -7 | 0.0871 | 0.0678 | 1.28 |
| -6 | 0.205 | 0.0677 | 3.03 |
| -5 | 0.0088 | 0.0709 | 0.12 |
| -4 | -0.0139 | 0.0748 | -0.19 |
| -3 | 0.0893 | 0.0714 | 1.25 |
| -2 | 0.1806 | 0.0697 | 2.59 |
| -1 | 0.1799 | 0.0922 | 1.95 |
| 0 | 0.6272 | 0.0943 | 6.65 |
| 1 | 0.0197 | 0.094 | 0.21 |
| 2 | -0.0007 | 0.0883 | -0.01 |
| 3 | 0.0107 | 0.0835 | 0.13 |
| 4 | -0.1104 | 0.0718 | -1.54 |
| 5 | 0.0649 | 0.0843 | 0.77 |
| 6 | -0.025 | 0.0823 | -0.3 |
| 7 | 0.1317 | 0.077 | 1.71 |
| 8 | -0.0709 | 0.086 | -0.82 |
| 9 | -0.0861 | 0.0785 | -1.1 |
| 10 | 0.1023 | 0.0753 | 1.36 |

The robustness-window tables are in
[`../output/`](../output/) as `aar_table_robust_*.csv`, and the full CAAR
comparison at τ = 0 is in `robustness_window_comparison.csv`.

## Interpretation

The announcement results reject H0 in both subperiods. A sharp positive jump at
the declaration that the market prices within a few days is consistent with the
signaling and attention hypotheses: managers tend to split when they are
optimistic about the firm, and the announcement draws attention the market reads
as credible information. The ex-date effect is real but much weaker, especially
after 2000, supporting the view that the mechanical execution of the split carries
little new information once the announcement has been absorbed. The significant
pre-announcement drift points to either information leakage or self-selection,
with firms tending to split after a period of strong returns, echoing Fama,
Fisher, Jensen, and Roll (1969).

Two features of the design deserve emphasis. First, because expected returns are
estimated from a post-event window, the baseline sits below the elevated returns
that precede the event, so nearly every pre-event day carries a small positive
abnormal return; cumulating these from τ = −40 is what lifts the event-day CAAR
into the +10% to +12% range, so the daily AAR at τ = 0 is the cleaner measure of
the event itself. Second, announcements are heavily clustered in calendar time
(35 on October 18, 1989, and 596 days with five or more), which induces
cross-sectional correlation the standard t-statistic ignores. The reported
t-statistics are best read as upper bounds on significance: the sign and economic
magnitude of the announcement effect are robust, but the exact significance levels
are likely overstated.

## Conclusion

The evidence is clear that stock split announcements convey information while the
splits themselves do not. For announcement dates the null is rejected in both
subperiods, with a significant positive abnormal return at the declaration of
about +1.6% in 1970-1999 and +1.3% in 2000-2024 on the event day. For ex-dates the
discrete event-day effect is much weaker, and in the modern subperiod it is small
(+0.63%), consistent with the split execution being close to a non-event. These
conclusions are robust to the choice of estimation window and align with
Grinblatt, Masulis, and Titman (1984): split announcements carry positive
informational content that the market prices quickly.

The main limitations are the calendar clustering of announcements, which inflates
the cross-sectional t-statistics, and the independence assumption used to
propagate the CAAR standard error. The post-event estimation window required by
the project design also tends to inflate the cumulative CAAR relative to a
conventional pre-event window. The analysis uses the constant mean model; a
market-model specification is implemented in the code and could be reported
alongside Fama-French adjustments and a direct study of liquidity around splits in
future work.

## Reference

Grinblatt, M., Masulis, R. W., and Titman, S. (1984). "The valuation effects of
stock splits and stock dividends." *Journal of Financial Economics*, 13(4),
461-490.
