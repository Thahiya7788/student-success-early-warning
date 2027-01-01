# Student Success Early Warning

**How early is early enough? Fairness, calibration and false-alarm costs in
student-success prediction.**

By **Thahiya MM** — AI + education + institutional data. M.Tech Data Science
(BITS Pilani); academic trainer and IT HOD; institutional research and data
analytics in UAE higher education.

![ROC curves](results/figures/roc_curves.png)

## Problem

Universities want to support students *before* they fail or withdraw — but an
early-warning model is only useful if it is early enough to act on, accurate
enough to trust, and fair enough not to burden some groups with false alarms.
This project predicts at-risk students (final result **Fail** or **Withdrawn**)
using only information available in the **first 28 days** of a module, and
asks what is gained or lost by predicting at day 14 or day 42 instead.

## Data

[Open University Learning Analytics Dataset (OULAD)](https://research.stem.open.ac.uk/ouanalyse/dataset/)
— 32,593 anonymised enrolments across 7 modules (2013–2014), demographics,
registration and daily VLE click summaries. Released under **CC-BY 4.0**.

> Kuzilek, J., Hlosta, M., & Zdrahal, Z. (2017). Open University Learning
> Analytics dataset. *Scientific Data, 4*, 170171.
> https://doi.org/10.1038/sdata.2017.171

Raw data is **not committed** to this repository (size); run
`python src/download_data.py` to fetch it from the UCI Machine Learning
Repository mirror (dataset 349, DOI 10.24432/C5KK69). See
[`data/README.md`](data/README.md) and [`docs/data_dictionary.md`](docs/data_dictionary.md).
No real student or employer data is used anywhere in this project.

## Method

- **Target:** `at_risk = 1` if final result is Fail or Withdrawn (52.8% of enrolments).
- **Features (day-28 cutoff, no leakage):** demographics (module, gender,
  region, highest education, IMD band, age band, disability), prior attempts,
  studied credits, registration timing, and VLE engagement aggregated up to
  day 28 only — total clicks, active days, distinct resources, activity-type
  diversity, clicks per active day, last active day.
- **Models:** logistic regression, random forest, gradient boosting
  (scikit-learn pipelines: median/mode imputation, one-hot encoding).
- **Evaluation:** stratified 80/20 hold-out (seed 42); accuracy, precision,
  recall, ROC-AUC, Brier score, and **false alarms per true alert** — the
  staff-workload cost of acting on alerts.
- **Fairness:** true-positive and false-alarm rates by gender, IMD band and
  disability status. **Calibration:** predicted vs observed risk by decile.

## Results (hold-out test set, day-28 cutoff)

| Model | Accuracy | Precision | Recall | ROC-AUC | False alarms / true alert |
|---|---|---|---|---|---|
| Logistic regression | 0.740 | 0.781 | 0.706 | 0.815 | 0.28 |
| Random forest | 0.738 | 0.788 | 0.689 | 0.815 | 0.27 |
| **Gradient boosting** | **0.740** | 0.779 | **0.709** | **0.816** | 0.28 |

**How early is early enough?** ROC-AUC rises from ~0.80 at day 14 to ~0.82 at
day 28 and ~0.84 at day 42 — waiting buys accuracy but loses intervention
time. Day 28 is a reasonable operating point: by then the model catches about
71% of at-risk students, and roughly 4 in 5 alerts are correct.

![AUC by cutoff](results/figures/auc_by_cutoff.png)

**What drives predictions?** Early engagement dominates: last active day,
active days, total clicks and resource diversity are the top features —
students who stop showing up in the VLE in the first month are the strongest
early signal. Registration timing and studied credits also matter.

![Feature importance](results/figures/feature_importance.png)

## Fairness — read this before deploying anything

Alert rates and false-alarm rates are **not equal across groups**. At the 0.5
threshold (gradient boosting):

- **Gender:** false-alarm rate 21% (F) vs 23% (M); recall 68% vs 73%.
- **IMD band (deprivation):** students in the most deprived band (0–10%) have
  a 39% false-alarm rate vs 10% in the least deprived band (90–100%) — partly
  reflecting genuinely higher at-risk rates (64% vs 44%), but the burden of
  incorrect alerts falls unevenly.
- **Disability:** false-alarm rate 39% for students declaring a disability vs
  21% for others, alongside higher recall (81% vs 70%).

Full tables: [`results/fairness.csv`](results/fairness.csv). Any real
deployment must monitor these rates, consider group-aware thresholds or
removing sensitive features, and evaluate whether alerts lead to *support
received*, not just predictions made.

![Fairness by gender](results/figures/fairness_gender.png)

## Limitations & ethics

- OULAD is UK distance-learning data from 2013–14; transfer to other contexts
  (e.g. UAE campus/diploma programmes) must be validated locally.
- Clicks measure presence, not learning quality; offline study is invisible.
- The 0.5 threshold is illustrative — the right threshold depends on advisor
  capacity and the cost of a missed student vs a false alarm.
- **An alert is a prompt for supportive human outreach, never a judgement,
  penalty, or automated decision about a student.**

## Dashboard

- [`results/dashboard.html`](results/dashboard.html) — lightweight HTML dashboard
  (open in a browser after running the analysis).
- [`results/dashboard_summary.csv`](results/dashboard_summary.csv) —
  module-level summary, ready to load into Power BI/Tableau.
- [`results/test_predictions_sample.csv`](results/test_predictions_sample.csv) —
  hold-out predictions with risk scores.

## How to run

```bash
git clone https://github.com/<your-username>/student-success-early-warning.git
cd student-success-early-warning
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python src/download_data.py   # fetches OULAD into data/raw/ (~45 MB)
python src/analysis.py        # writes results/ (metrics, figures, dashboard)
```

Runtime is a few minutes; the 10.6M-row clickstream is read in chunks.

## Repository structure

```
├── data/            # data README; raw CSVs downloaded locally (git-ignored)
├── docs/            # project brief, data dictionary
├── notebooks/       # exploratory notebook
├── results/         # metrics, fairness, calibration, dashboard, figures
├── src/             # download_data.py, analysis.py
├── requirements.txt
└── README.md
```

## Next steps

- Threshold simulation by advisor capacity; SHAP explanations per alert.
- Compare models with sensitive attributes removed.
- Companion write-up: *“How early is early enough? Fairness, calibration and
  false-alarm costs in student-success prediction.”*

## Licence

Code: MIT (see `LICENSE`). Data: OULAD, CC-BY 4.0, © The Open University —
cite Kuzilek et al. (2017) if you reuse it.
