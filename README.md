# Near & Far

**How far is good health from your village?**

A data exploration and visualisation project on healthcare access, spending and life expectancy across age groups and the rural-urban divide in India.
**SDG 3: Good Health and Well-Being.**

**Live website: [samratsk.github.io/dev-web](https://samratsk.github.io/dev-web/)**

This repository holds the published website only.

## Team

| Name | USN |
|---|---|
| Samrat S K | 1BM24CS253 |
| Saikalyan C B | 1BM24CS252 |
| Sanjith Tarigopula Chowdhary | 1BM24CS257 |

## Data used

| Source | What it gave |
|---|---|
| SRS Abridged Life Tables 2020-24, Office of the Registrar General | Life expectancy by age, sex, state and rural/urban; trends since 1970 |
| NSS 80th round health survey, 2025 (MoSPI Report 596) | Medical spending, hospital stays, illness, insurance, childbirth |
| NFHS rounds 3 to 6, compiled by drpakhare/NFHS-6 (CC BY 4.0) | Healthcare access indicators by state |
| NFHS-6 official fact sheets (IIPS) | Checking the compiled values |
| NFHS-5 district data, compiled by SaiSiddhardhaKalla/NFHS | District models and breakdowns |
| NFHS-5 state data, compiled by pratapvardhan/NFHS-5 | Checking the district data |
| World Development Indicators, World Bank | Comparison with other countries |
| State boundaries, DataMeet India community (CC BY 4.0) | India maps |

## Project phases

### Phase 1: Data
Processing timeline, dataset and column dictionary, missing values, interpolation, transformations, outliers and validation.

### Phase 2: Insights
Trends since 1970, a state-by-state map, the rural-urban gap, age groups, illness, spending, access to care, correlations, a world comparison and a rural-urban scorecard.

### Phase 3: Predictions
Life expectancy forecast, district models, what the models rely on, a what-if simulator, a risk flag and the limits of each.

### ML lab
A logistic regression that trains in the browser. You choose the question, the inputs and the settings, then test it on states it has not seen.

## Results

**Data**
- 10,474 extracted values were compared with a second table or publication, and all matched.
- Linear interpolation had the lowest error of four methods (about 4% of the country average).
- 5,639 zeros in the district data were most likely missing values and were treated as missing.

**Findings**
- City residents live 3.8 years longer than village residents. The gap was 10.9 years in 1970-75.
- Ages 45 and over account for more than half of that gap.
- Women's schooling has the strongest link with life expectancy (r = 0.70).
- A private hospital stay costs about 7 times a public one out of pocket in rural areas, and 9 times in urban areas.
- Rural health insurance coverage rose from 14.1% of people in 2017-18 to 47.4% in 2025.

**Predictions**

| Task | Method | Result |
|---|---|---|
| India's life expectancy | Damped trend | About 71.5 years in 2025-29 and 72.1 in 2030-34 |
| Child stunting by district | Ridge regression | Explains 42% of the variation on unseen states |
| Births in a health facility | Gradient boosting | Explains 45% of the variation on unseen states |
| Flagging high-stunting districts | Logistic regression | AUC 0.80 |

## Limits

- The joined state table has only 44 rows (22 states, rural and urban).
- The sources cover different years (2020-24, 2023-24 and 2025).
- District data is from 2019-21 and comes from a community compilation.
- These are associations, not proof of cause and effect.
