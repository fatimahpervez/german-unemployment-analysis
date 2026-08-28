# Does regional wealth and education explain unemployment differences across German regions?

## Question
Germany shows a persistent gap in unemployment rates between regions, particularly between the former East and West. This project investigates whether GDP per capita and education attainment can statistically explain that gap, using Eurostat data from 2000-2024.

## Hypothesis
Higher GDP per capita and higher education attainment would both predict lower regional unemployment.

## Data
- Unemployment rate by region, ages 20-64 (Eurostat lfst_r_lfu3rt), 1999-2025
- GDP per capita in EUR (Eurostat nama_10r_2gdp), 2000-2024
- Share of population 25-64 with tertiary+ education (Eurostat edat_lfse_04), 2000-2024
- All filtered to German NUTS1/NUTS2 regions, merged on region + year

## Method
Data was pulled via the Eurostat Python API, cleaned, and reshaped into long format. A SQLite database was used for regional aggregation queries. The final model is an OLS regression with GDP per capita (log-transformed) and education attainment as predictors, using cluster-robust standard errors (clustered by region) to account for repeated observations of the same regions over time.

## Findings
- GDP per capita alone explains about 41% of variation in regional unemployment (R² = 0.408).
- Adding education attainment improves this to R² = 0.492.
- Higher GDP per capita is associated with lower unemployment, as expected (p < 0.001).
- Higher education attainment is associated with HIGHER unemployment once GDP is controlled for (p < 0.001) — the opposite of the original hypothesis. This is a partial effect, not visible in the raw bivariate scatter plot, and warrants cautious interpretation rather than a causal claim.

## Limitations
- Unemployment data uses ages 20-64; education attainment data uses ages 25-64 — the two working-age definitions don't perfectly align.
- ~3% of unemployment rows and ~19% of education-attainment rows (after restricting to state-level regions) were missing and dropped; missingness in education data increased in recent years, a possible reporting change worth further investigation.
- Durbin-Watson statistic (0.627) indicates residual autocorrelation, expected given repeated observations of the same regions over time; cluster-robust standard errors were used to address this, but the model may still understate true uncertainty.
- The residual plot shows a non-random (curved) pattern, suggesting the true relationship may be non-linear or that GDP and education interact in ways this model doesn't capture.
- An earlier version of this analysis mistakenly used unemployment-by-education-level as a predictor of overall unemployment, which is a near-tautological relationship (the parts explaining the whole) rather than a genuine test of education's effect. This was caught via an implausibly high R² (0.977) and corrected by switching to population education-attainment share instead.
- This analysis is observational; the positive coefficient on education attainment should not be interpreted as causal.
