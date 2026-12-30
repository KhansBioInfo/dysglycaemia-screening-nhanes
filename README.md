# Screening for dysglycaemia using non-laboratory measurements

Can age, body measurements and blood pressure help identify adults with elevated HbA1c who report no diabetes diagnosis? This research project will develop a screening model on NHANES 2017–2018 and evaluate it on August 2021–August 2023. It estimates current screening status. It does not predict future diabetes or establish a clinical diagnosis.

## Data and design

Download the public XPT files and consult the component codebooks in the [CDC NHANES catalogue](https://wwwn.cdc.gov/nchs/nhanes/search/datapage.aspx). Save the files in `data/raw/`.

| Component | Development | Temporal test |
| --- | --- | --- |
| Demographics | DEMO_J | DEMO_L |
| Body measurements | BMX_J | BMX_L |
| Oscillometric blood pressure | BPXO_J | BPXO_L |
| Diabetes questionnaire | DIQ_J | DIQ_L |
| Glycohaemoglobin | GHB_J | GHB_L |

Join each cycle separately by unique participant ID (SEQN), starting from demographics. Restrict to examined adults aged 18 or older with measured HbA1c (LBXGH). The original analysis retains DIQ010 = 2 (No). The proposed primary analysis also retains 3 (Borderline), with the original definition as a sensitivity analysis. Neither rule excludes everyone previously told they have prediabetes.

Use HbA1c only to define the outcome. Exclude participant ID, questionnaire responses, examination status, survey design variables and outcome-related fields from predictors. Treat sex and race/ethnicity codes as categorical. Reserve the later cycle for evaluation after model choices are fixed.

## Run the development notebook

1. From the repository root, create a Python virtual environment and install the dependencies with `python -m pip install -r requirements.txt` in that environment. Ensure pandas and ipykernel are installed.
2. Open `notebooks/01_explore_.ipynb` in VS Code, select the environment as the kernel and run the cells in order from the notebooks directory. Paths such as `../data/raw/` assume that working directory.
3. To audit selection, place `audit_cohort.py` in `src/`. After creating merged_j, run `%run -i ../src/audit_cohort.py` in a new notebook cell. Repeat after creating merged_l for the later cycle.
4. Review the unweighted selection and missingness tables in `results/`. Keep participant-level files in ignored data directories. Record the final outcome definition, blood pressure rule and cohort decisions in `reports/decisions.md` before weighted analysis.

## Analysis plan

Use survey weights, strata and sampling units for population summaries within each cycle. Compare logistic regression with gradient boosting, then assess discrimination, calibration and subgroup performance. Fit preprocessing and choose thresholds using development data only.
