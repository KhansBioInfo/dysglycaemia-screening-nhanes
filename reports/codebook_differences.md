# NHANES variable crosswalk for dysglycaemia screening

Use Ctrl+F in each PDF. Find the full variable entry, then compare the label, question, eligible ages, units, response codes and missing codes. Read Analytic Notes for weights and method changes. Counts and ranges can differ even when definitions match.

| File and variable | 2017–18 (J) | Aug 2021–Aug 2023 (L) | Same? | Use |
|---|---|---|---|---|
| All five · SEQN | Participant ID | Participant ID | Yes | Join once per person within a cycle |
| DEMO · RIDAGEYR | Age in years, 80 means 80+ | Same | Yes | Keep 18+, predictor |
| DEMO · RIDSTATR | 1 interviewed only, 2 interviewed and examined | Same | Yes | Keep 2 |
| DEMO · RIAGENDR | 1 male, 2 female | Same | Yes | Categorical predictor |
| DEMO · RIDRETH3 | 1 Mexican American, 2 other Hispanic, 3 non-Hispanic White, 4 non-Hispanic Black, 6 non-Hispanic Asian, 7 other or multiracial | Same | Yes | Subgroup analysis |
| DEMO · WTMEC2YR | MEC exam weight | MEC exam weight | Same field | Keep for both cycles. Check cycle-specific guidance before weighting. |
| DEMO · SDMVPSU | Masked PSU 1–2 | Masked PSU 1–2 | Yes | Survey variance within strata |
| DEMO · SDMVSTRA | Masked strata 134–148 | Masked strata 173–187 | Same purpose, different IDs | Preserve original codes |
| BMX · BMXBMI | BMI, kg/m² | Same | Yes | Predictor |
| BMX · BMXWAIST | Waist circumference, cm | Same | Yes | Predictor |
| BPXO · BPXOSY1 | Systolic reading 1, mmHg | Same | Yes | Average available systolic readings |
| BPXO · BPXOSY2 | Systolic reading 2, mmHg | Same | Yes | As above |
| BPXO · BPXOSY3 | Systolic reading 3, mmHg | Same | Yes | As above |
| BPXO · BPXODI1 | Diastolic reading 1, mmHg | Same | Yes | Average available diastolic readings |
| BPXO · BPXODI2 | Diastolic reading 2, mmHg | Same | Yes | As above |
| BPXO · BPXODI3 | Diastolic reading 3, mmHg | Same | Yes | As above |
| DIQ · DIQ010 | 1 yes, 2 no, 3 borderline, 7 refused, 9 unknown, dot missing | Same | Yes | Keep 2 for primary cohort |
| GHB · LBXGH | HbA1c, % | HbA1c, % | Same units | Require a result. Label 1 at ≥5.7%, otherwise 0 |

## Decisions to record

- Use the oscillometric BPXO files in both periods. Derive avg_sbp and avg_dbp separately from available readings. All missing stays missing.
- GHB_L documents an instrument change and a bridging study. CDC states no adjustment was needed. Use published values.
- For 2021–23 weighted HbA1c estimates, join the recommended blood-sample weight separately from GHB_L by SEQN. Use each cycle's own weights and masked design variables. Keep full survey design data for domain variance estimation.
- Reproduce the existing DIQ010 = 2 cohort first. Evaluate codes 2 and 3 as a separate sensitivity analysis. A negative diabetes response does not establish absence of prior prediabetes awareness.
- Keep target, LBXGH, diagnosis, ID, raw readings, survey fields and selection flags outside the six predictors. Report sex as counts and percentages.
- Before the final report, complete the exclusion breakdown, missing HbA1c comparison and sensitivity analysis.

## CDC documentation

| Component | Development | Temporal test |
|---|---|---|
| DEMO | [DEMO_J](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DEMO_J.htm) | [DEMO_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/DEMO_L.htm) |
| BMX | [BMX_J](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BMX_J.htm) | [BMX_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/BMX_L.htm) |
| BPXO | [BPXO_J](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BPXO_J.htm) | [BPXO_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/BPXO_L.htm) |
| DIQ | [DIQ_J](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DIQ_J.htm) | [DIQ_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/DIQ_L.htm) |
| GHB | [GHB_J](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/GHB_J.htm) | [GHB_L](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/GHB_L.htm) |

[CDC weighting tutorial](https://wwwn.cdc.gov/nchs/nhanes/tutorials/weighting.aspx)
