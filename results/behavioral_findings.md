# Behavioral Analysis and Hypothesis Assessment

## Data and methods
The analysis uses the shared cleaned hourly (17,379 records) and daily (731 records) Capital Bikeshare datasets, covering 2011–2012. No missing values, duplicate rows or rental-count inconsistencies were found. Hourly and daily totals agree. There are 165 unrepresented calendar hours; hourly averages use observed records only. Registered rentals account for 81.2% of all rentals. Weekly block bootstrap (5,000 replicates) provides exploratory nominal 95% confidence intervals for specified contrasts.

## Hypothesis assessment

**H1 — Registered users exhibit commuting patterns: supported descriptively.** Working-day registered rental peaks occur around 08:00 and 17:00–18:00; registered peak hour is 17:00. The ratio of registered commuting/midday demand to the corresponding casual ratio is 2.9 (95% CI 2.8 to 3.0) ratio. Weekend relative to weekday demand changes by -23.9 (95% CI -27.2 to -20.6) % change for registered rentals and 124.3 (95% CI 107.9 to 141.6) % change for casual rentals. These patterns are consistent with commuting and leisure use, but trip purposes are not directly observed.

**H2 — Casual rentals are more sensitive to weather and season: supported for the selected contrasts.** Relative to clear weather, light rain/snow is associated with a registered reduction of 41.9 (95% CI 34.7 to 48.2) % reduction and a casual reduction of 60.4 (95% CI 50.9 to 68.3) % reduction; the difference is 18.5 (95% CI 11.8 to 24.3) percentage points. For season code 1 (approximately Dec–Mar) versus code 3 (approximately Jun–Sep), the casual-minus-registered reduction is 23.2 (95% CI 15.5 to 31.3) percentage points. These are unadjusted associations, not causal effects or proof that every weather/season category behaves similarly.

**H3 — Temperature is positively associated with demand up to a point: partially supported.** Total hourly rentals increase by 111.8 (95% CI 86.3 to 143.2) % change in the warm versus cool normalized temperature bins. The hottest bin versus the warm bin changes by 25.2 (95% CI 9.7 to 39.9) % change. No downturn is evident in these binned means; an upper threshold is not established. Hourly Pearson correlations for temperature are 0.335 (registered) and 0.460 (casual); humidity correlations are -0.274 and -0.347, respectively.

**H4 — Unfavorable weather reduces demand: supported as an association.** Light rain/snow compared with clear conditions is associated with a total-demand reduction of 45.5 (95% CI 38.4 to 51.8) % reduction. Heavy rain/snow has only three hourly observations and is not used for inference.

**H5 — Time of day and weekday are among the strongest predictors: pending modeling validation.** In-sample univariate eta squared for total hourly demand is 0.501 for hour of day and 0.001 for day of week. Hour of day shows a strong descriptive relationship; weekday alone is much weaker in this comparison. Predictive importance requires held-out model evaluation by the modeling workstream.

## Three findings for the team presentation
1. Registered and casual rentals follow different temporal patterns: registered demand is concentrated around working-day commuting hours; casual demand increases substantially on weekends.
2. Casual rental demand has larger relative reductions under adverse weather and in the colder season-code period than registered demand.
3. Demand increases across the observed temperature bins; humidity is negatively associated with both user groups. The data do not establish a high-temperature downturn.

## Limitations
- These records describe rentals, not distinct users or verified trip purposes.
- Observational, marginal comparisons do not identify causal effects; season, time, weather and the year trend may confound results.
- Weekly block resampling preserves within-week dependence but assumes weeks are approximately exchangeable; longer-term dependence and nonstationarity may remain. Confidence intervals are exploratory and not multiplicity-adjusted.
- Heavy-weather observations are sparse; absent hourly records are not automatically assigned zero counts.
- The shared season labels differ from the observed calendar periods; numeric season codes and approximate month ranges are retained in the analysis. Confirm final terminology with the team.
- H5 requires independent predictive validation; no predictive model was trained in this workstream.

## Outputs
- `notebooks/02_behavioral_analysis.ipynb` (reproducible analysis)
- `figures/behavior/` (five PNG figures)
- `results/hypothesis_testing.csv` (point estimates and confidence intervals)
- `results/behavioral_descriptive_effects.csv` (univariate eta squared)
- `results/behavioral_findings.md` (this summary)

Dataset citation: Fanaee-T, H., & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*. DOI: 10.1007/s13748-013-0040-3. UCI Bike Sharing Dataset: https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset.
