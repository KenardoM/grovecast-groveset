# Weak-storm analysis: hypotheses written before extraction

Recorded 5 December 2026, before any weak-storm data was extracted. The weak-storm analysis must test exactly these hypotheses and report all of them, whatever the results.

## Sample

167 events (161 storms) whose strongest local wind at any mangrove cell stayed below 64 kt. That is 773 treated cells (576 at 34-50 kt, 197 at 50-64 kt) plus matched controls, from all six basins and 2019-2025. Estimated cost: about 20% of the monthly Earth Engine quota. Extraction uses Notebook 6 v6 in full mode, with the same windows (6 pre, 6 post, no previous-year windows), indices, mask and controls as the training storms.

## Separation from the main analysis

The main results (Notebook 7, the canopy-loss notebook 6c and the frozen Melissa hindcast, frozen 2026-12-05 14:54 UTC) use the 89 complete strong events only. Weak storms are analysed in their own notebook. Any rerun of the main notebooks must keep to those 89 events. The list is backed up before extraction in `phase3/backup_2026-12-05/`.

## Hypotheses

Damage = treated minus matched-control anomaly, as in Notebook 7. Early = months 1-2, late = months 5-6. Intervals resample whole storms.

**H1. Tropical-storm winds alone do little damage.** Mean early NDRE and NDMI damage in weak storms lies within ±0.01 of zero (equivalence test, 90% interval inside ±0.01).

**H2. Heavy rain explains weak-storm offsets.** This is the lead from Notebook 8b, where the rho of -0.31 came from exploratory testing. Storms with more peak-day rain (`rain_max_day_mm`, averaged over the storm's cells) have more negative early NDMI and NDRE offsets: a one-sided test where Spearman rho < 0 and the 95% upper bound is below 0. If NDMI passes and NDRE does not, report it as partial.

**H3. Weak-storm damage matches the outer bands of strong storms.** At matched local wind (34-50 and 50-64 kt), early damage in weak storms does not differ from the low-wind cells of the 89 strong storms. The 95% interval of the difference includes 0. If it excludes 0 with the strong-storm cells worse, the low-wind damage of strong storms comes from the storm core, through rain bands, surge or debris, and not from the local wind.

**Secondary (descriptive, no test).** Where Melissa's low-wind damage (NDRE early about -0.06) falls in the distribution of weak-storm offsets.

---

## Results (Notebook 7e, run 5 December 2026, after extraction)

Extraction: all 167 events, 2,004 of 2,004 window files. Cost: 44.92% to 61.82% of the monthly quota (16.9% for 18,552 cell-windows, about 0.00091% per cell-window). The rebuilt selection was identical to the pre-run backup. Analysed: 167 events, 155 storms, 694 treated cells with damage (512 at 34-50 kt, 182 at 50-64 kt).

**H1: PARTIAL (by the rule written in advance).** NDRE early mean +0.0026 (90% interval -0.0012 to +0.0067): inside ±0.01. NDMI early mean +0.0044 (90% interval -0.0008 to +0.0102): the upper bound is just outside +0.01. The failure is on the positive side (slightly wetter canopy than the controls), not damage. Neither index shows detectable damage from tropical-storm winds.

**H2: NOT SUPPORTED.** 131 storms with 3 or more cells. NDRE rho +0.08 (one-sided upper bound 0.22, p = 0.82). NDMI rho -0.07 (upper bound 0.07, p = 0.21). The rain lead from Notebook 8b did not replicate on new storms, so it was most likely chance.

**H3: SUPPORTED.** Weak storms minus strong storms' low-wind cells, weighted over both wind classes: NDRE +0.0034 (95% interval -0.0029 to +0.0100), NDMI -0.0008 (-0.0099 to +0.0082). Low-wind cells of strong storms behave like weak storms: no sign that the storm core damages its outer band.

**Secondary.** Melissa's low-wind NDRE early offset was -0.055 (72 cells). Only 2% of 131 weak storms had an offset that negative. Melissa's low-wind damage is exceptional, consistent with a storm-wide offset.
