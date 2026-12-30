# Task 2: Unemployment Analysis in India, with a Focus on the COVID-19 Impact

**Rene Twizerimana** | Oasis Infobyte Internship Programme (OIBSIP) | Data Science track

Notebook: `Rene_Twizerimana_Task2.ipynb`

## Problem statement

Unemployment is a core indicator of economic health. In this project I analysed how the unemployment rate in India behaved between May 2019 and June 2020, and in particular how much the COVID-19 lockdown, which began on 25 March 2020, changed it. I set out to answer four questions: which states had the highest unemployment before the pandemic, how the national rate moved month by month, whether rural and urban areas and the different regions were affected equally, and whether the rise is statistically convincing and robust to reasonable changes of method.

## Data

I used the CMIE "Unemployment in India" dataset from Kaggle. It contains the estimated unemployment rate, the estimated number of employed people and the labour participation rate for each state, in Rural and Urban areas, for 14 months. The raw file has 768 rows; 28 of them are empty separator rows, which leaves 740 usable records covering 28 regions.

## Approach

I followed a fixed sequence: problem definition, data acquisition, data understanding, cleaning, feature engineering, exploratory analysis, visualisation, statistical testing and interpretation.

**Cleaning.** I removed the 28 empty rows, renamed the columns, converted the dates and dropped the constant frequency column. There were no duplicates and no remaining missing values. I kept the extreme values (for example Puducherry and Jharkhand during the lockdown), because they are real survey estimates, and instead made my conclusions robust to them.

**Feature engineering.** The data give a rate and an employed count, so I recovered the labour force, the number of unemployed and the working-age population from them, and added the employment rate. I also defined three periods (Pre-COVID, May 2019 to February 2020; Transition, March 2020; COVID period, April to June 2020), two lockdown phases and five geographic zones.

**Why state-level rates are recomputed.** Averaging the Rural and Urban rates would give both areas equal weight even though their labour forces differ greatly. I therefore rebuilt each state-month rate from the summed employed and labour force figures. For the national series I used a balanced panel of the 20 states that have all 14 months complete, so that the national rate does not change merely because states enter or leave the sample.

**Measuring the COVID impact.** I compared the periods in three ways: the mean of all records, the weighted national rate, and a paired comparison in which each state is compared with itself. For the paired test I required at least 5 complete Pre-COVID months and at least 2 complete COVID-period months per state, which excludes Goa, Jammu and Kashmir, Puducherry and Sikkim from the main result. I report the paired t-test, the Wilcoxon signed-rank test, a bootstrap confidence interval (10,000 resamples) and Cohen's dz, and I repeat the analysis under two alternative choices as a sensitivity check.

## Key results

| Measure | Result |
|---|---|
| Weighted national rate before COVID | 7.57% (monthly range 7.05% to 8.14%) |
| Weighted national rate, April and May 2020 | 24.38% in each month |
| Weighted national rate, June 2020 | 11.29% |
| Mean of records, Pre-COVID versus COVID period | 9.51% versus 20.19% |
| Paired state-level change (23 states) | +10.02 percentage points, bootstrap 95% CI +6.47 to +13.85 |
| States whose rate rose | 20 of 23 |
| Paired t-test / Wilcoxon p-value | 3.56e-05 / 1.31e-05 |
| Effect size (Cohen's dz) | 1.08 |
| Change by area | Urban +12.10 points, rural +9.19 points |
| Employed people, April 2020 | 263.5 million, 30.87% below the Pre-COVID average |
| Participation rate | about 42.7% before COVID, 35.60% in April 2020, 40.57% in June 2020 |

Sensitivity checks. Counting March 2020 as a pre-COVID month gives a mean change of +9.92 points. Including all 27 states without the coverage rule gives +10.85 points with a wider interval (+5.62 to +17.53) and a smaller effect size (dz = 0.68), because states with a single COVID month, above all Puducherry, add noise. This is why I use the coverage rule for the main result.

## Findings

1. **The COVID-19 period coincided with a very large, short-lived increase in unemployment..** The national rate was stable at 7% to 8% before March 2020, reached 24.38% in April and May 2020, and fell to 11.29% in June.
2. **The rise is consistent across states and robust to method.** 20 of 23 states recorded a rise, and the conclusion holds under the alternative treatments above.
3. **Structural differences existed before the pandemic.** The ten states with the highest averages over all months are the same ten with the highest averages before COVID. Tripura (27.9% over all months) and Haryana (26.0%) lead both rankings.
4. **The impact was uneven.** Several states with low pre-COVID unemployment saw some of the largest increases: Tamil Nadu rose from 2.78% to 32.08%, Jharkhand by +30.61 points and Bihar by +25.99 points. By zone, the East (+18.22) and South (+16.59) were hit hardest and the Northeast was almost unchanged.
5. **Both rural and urban areas were affected.** The urban rise was larger, and both are statistically clear.
6. **The unemployment rate understates the damage.** Employment fell by about 31% in April 2020 and participation by about 7 points, since many people stopped looking for work.

## Error analysis and limitations

Three months of COVID data is a short window, so I can describe the first shock and the start of the recovery but not the full path. Some state estimates rest on small samples and are volatile, and Puducherry in particular produces extreme and zero values. Some state-months lack the rural or the urban record, which limits the state-level series. The analysis is descriptive: differences between states could reflect lockdown stringency, industry mix, migration or survey timing, and this dataset cannot separate those causes. The employment rate is derived from the participation and unemployment rates, so its correlation with them is partly arithmetic.

## Figures

| Figure | Description |
|---|---|
| `figures/01_distribution.png` | Distribution of the unemployment rate and its spread by period |
| `figures/02_zones.png` | Average unemployment rate by zone |
| `figures/03_national_trend.png` | Weighted national rate by month |
| `figures/04_rural_urban.png` | Rural versus urban rate by month |
| `figures/05_selected_states.png` | Five selected states over time |
| `figures/06_top10_states.png` | Ten states with the highest average rate |
| `figures/07_state_month_heatmap.png` | State by month heatmap |
| `figures/08_correlation_heatmaps.png` | Correlations for all records, Pre-COVID and COVID period |
| `figures/09_change_by_state.png` | Change in rate by state |
| `figures/10_zone_change.png` | Average change by zone |
| `figures/11_employment_participation.png` | Employed people and participation rate |

## Conclusion

The data show a severe but brief labour-market shock: the national unemployment rate more than tripled in April 2020 and was still above its earlier level in June. The shock reached nearly every state, but its size varied widely and was not predicted by a state's pre-COVID level. Alongside the unemployment rate, the fall in employment and participation gives the fuller picture, and any response to a shock of this kind needs to look at both.
