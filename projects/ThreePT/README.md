# ThreePT: NYC 311 Long-Delay Prediction

Business Intelligence, Fall 2026, Chung-Ang University

Not the most complaints, but the most likely to be left behind.
We predict, at the moment a NYC 311 request arrives, whether it will take much longer than usual
to be closed, so the staff in charge can look at those requests first.

## Team

| Name | Role |
| --- | --- |
| 이성재 (Lead) | Data collection, cleaning and model dataset; schedule and meetings; code review and merging; proposal presentation |
| 정민교 | Models, prediction explanations and review dashboard; final presentation and demo |
| 윤하울 | Baselines, evaluation metrics, model selection, final test evaluation and error analysis |
| All | Final report, cross-review through pull requests |

Each member works on a branch and opens a pull request to the team fork. The lead reviews and merges it.

## Problem and BI decision

| | |
| --- | --- |
| Stakeholder | Staff at city departments handling heating (HPD) and street condition (DOT) requests |
| Decision | Which of this week's new requests to check first |
| Current practice | Most complaints first, or oldest first |
| Our action | Rank new requests by predicted risk of a long delay |

Most-complaints-first misses places with few reports that stay open for weeks.
Oldest-first finds those requests only after they are already late.
Repeated reports about the same problem are a social signal, and we use them as model inputs.

## What is distinctive

- **Question**: we rank new requests by the risk of being left behind, not by volume or age,
  and compare against the rules staff actually use.
- **Information available at arrival only**: every input is computed as of the creation time.
  Report-history features (same-type reports in the ZIP in the last 7 days, nearby reports,
  same-type requests still open in the ZIP at arrival) require rebuilding the state at each request's timestamp.
  Closing date, resolution time and open status are never inputs.
- **Type-specific label**: heating and street requests close at very different speeds,
  so a long delay is the top 10% of 2023 resolution time within each type (81.5 h and 186.9 h).
  Requests still open after two years are counted as long delays.
- **Evaluation that matches the weekly decision**: each week, every method ranks that week's new requests
  and we measure how many real long delays fall inside a fixed review budget.
  The model is selected on 2024 H1 and scored once on 2024 H2.
- **Change over time**: we measured how much the long-delay rate moves between periods
  and how that affects the result (see Limitations).

## Data

- Source: NYC 311 Service Requests from 2020 to Present (NYC Open Data, dataset `erm2-nwe9`), official API
- Period: 2023-01-01 to 2024-12-31
- Collected: 1,307,259 requests (heating, residential noise, street condition); 1,307,128 after cleaning
- Model dataset: 620,458 requests (HEAT/HOT WATER 494,215, Street Condition 126,243)
- Noise is left out of the model: most noise requests close within an hour and its top 10% limit is 3.2 h,
  which does not match "left behind" requests. It is also half of all rows.
- No reporter personal information. Details: `docs/data_spec.md`, `docs/data_summary.md`, `docs/dataset_summary.md`

| Split | Period | Requests | Long-delay rate (heating, street) |
| --- | --- | ---: | --- |
| Train | 2023 | 288,968 | 10.0%, 10.0% |
| Validation | 2024 H1 | 171,016 | 4.0%, 12.2% |
| Test | 2024 H2 | 160,474 | 15.2%, 12.4% |

## Method

- Inputs: complaint type, descriptor, agency, borough, ZIP, latitude and longitude, location type, channel,
  hour, day of week, month, weekend flag and the three report-history features
- Models: Logistic Regression (simple baseline), Decision Tree, Random Forest, LightGBM,
  and LightGBM without the report-history features (ablation)
- All preprocessing is fitted on 2023 rows only. Settings are fixed; there is no broad hyperparameter search.
  Settings are listed in `docs/model_comparison.md`.
- Baselines:
  1. Count: same-type reports in the ZIP in the last 7 days, highest first
  2. Oldest: earliest arrival in the week first
  3. Historical delay: 2023 long-delay rate of the type and ZIP, highest first
- Metrics, computed per week and averaged over weeks:
  - Precision@K (K = 10, 50, 100, 200): share of the top K that are real long delays
  - Recall@N% (N = 5, 10, 20): share of the week's real long delays found in the top N% of that week's requests
  - **Primary metric: Recall@10%.** Weekly volume changes a lot, so the review budget is a share of the week.
- Evaluation unit: individual request. Results by repeated-report case are a secondary check in the notebooks.

## Key results

### Validation (2024 H1), used to select the model

| Method | Precision@10 | Precision@50 | Recall@10% | Recall@20% |
| --- | ---: | ---: | ---: | ---: |
| Count | 2.3% | 2.2% | 4.1% | 10.2% |
| Oldest | 5.8% | 5.3% | 8.7% | 16.1% |
| Historical delay | 16.5% | 11.5% | 12.1% | 26.0% |
| Logistic Regression | 91.5% | 46.0% | 23.8% | 36.6% |
| Decision Tree | 78.1% | 49.9% | 24.2% | 34.9% |
| Random Forest | 92.3% | 54.3% | 28.7% | 44.0% |
| LightGBM | 86.5% | 51.6% | **30.7%** | 44.0% |
| LightGBM without history | 85.0% | 49.2% | 29.6% | 42.9% |

LightGBM has the highest Recall@10% and is the final model.
Removing the report-history features lowers Recall@10% by 1.1 points.

### Test (2024 H2), scored once

| Method | Precision@10 | Precision@50 | Recall@10% | Recall@20% |
| --- | ---: | ---: | ---: | ---: |
| Count | 13.0% | 9.3% | 8.1% | 17.3% |
| Oldest | 9.6% | 12.7% | 9.7% | 18.2% |
| Historical delay | 26.3% | 23.6% | 13.9% | 25.1% |
| LightGBM | **88.1%** | **45.6%** | **18.0%** | **30.2%** |

- LightGBM beats all three baselines on every metric above. Selecting 10% of requests at random would find about 10%.
- Street condition: the model's weekly list finds 27.2% of street long delays (best baseline 11.5%).
- Heating: the model and the historical-delay baseline are about equal (precision 18.7% and 18.9%).
- The long-delay rate in the test period is 14.7%, so a 10% budget can find at most about 68% of them.
- The proposal target (weekly Recall@50 at least 10 points above the better of Count and Oldest) is not met:
  the gain is 4.4 points.

Per-type, per-borough and missed-request tables are in `notebooks/final_evaluation.ipynb`.

## Limitations

- **The long-delay rate changes over time.** Heating long delays were 4.0% in 2024 H1 and 15.2% in 2024 H2,
  while street condition stayed near 12%. The model learned from 2023 only, and Recall@10% fell from 30.7%
  in validation to 18.0% in test. Retraining on recent data is the first next step.
- Most long delays are still missed at a 10% budget (86% in the test period), for example 780 of 790 pothole delays.
- A closed request is not always a fixed problem, and some areas report more than others.
- The weekly lists rank new requests retrospectively. They are not a reconstruction of the live open backlog.
- Repeated-report groups are approximate (same type, within 100 m, within 7 days).
- The data cannot show why a delay happens, and the results do not prove an improvement in actual processing time.

## Review dashboard

`app.py` is a Streamlit dashboard with separate heating and street lists, monthly and weekly filters,
a map, Korean labels, LightGBM prediction explanations and CSV export. Staff can record review status,
next action and a memo locally in `outputs/review_workspace.sqlite3`; notes are not sent anywhere and
not used for training. The dashboard currently reads the 2024 H1 validation scores.

## How to run

Run every command from this folder (`projects/ThreePT`).

### Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install notebook          # only to open the notebooks
```

On macOS, LightGBM may need `brew install libomp`.

### Data

Data files are not on GitHub. Either:

- put the shared `dataset.parquet` (team Notion page) into `data/processed/`, or
- rebuild everything from the source:

```bash
export NYC_APP_TOKEN=your_token      # optional, free token from NYC Open Data
python src/collect.py                # monthly CSV files -> data/raw/ (safe to stop and rerun)
python src/clean.py                  # -> data/processed/requests.parquet, docs/data_summary.md
python src/build_dataset.py          # -> data/processed/dataset.parquet, docs/dataset_summary.md
```

### Models and evaluation

```bash
python src/train_baseline.py               # Logistic Regression
python src/train_lightgbm.py               # LightGBM
python src/train_experiments.py            # Decision Tree, Random Forest, LightGBM without history
python src/prepare_handoff.py              # validation evaluation data -> outputs/evaluation_handoff/
python src/evaluate_budgets.py             # weekly budget comparison on validation
python src/generate_test_predictions.py    # 2024 H2 scores -> outputs/test_predictions.csv
python -m unittest discover -s tests -v    # checks on predictions and evaluation data
```

Then open `notebooks/baseline_evaluation.ipynb` and `notebooks/final_evaluation.ipynb`.
The final notebook checks that `dataset.parquet` has the same SHA-256 as recorded by `prepare_handoff.py`,
so use the same dataset file for training and evaluation.

### Dashboard

```bash
python run_demo.py      # or: streamlit run app.py
```

Model files, predictions, evaluation data and notes stay in `outputs/`, which is ignored by git.

## Folder structure

```
README.md, requirements.txt, app.py, run_demo.py
src/
  config.py                     period, complaint types, columns
  collect.py                    1. download NYC 311 data month by month
  clean.py                      2. merge and clean
  build_dataset.py              3. label, features, time split
  train_baseline.py             4. Logistic Regression
  train_lightgbm.py             4. LightGBM
  train_experiments.py          4. Decision Tree, Random Forest, history ablation
  prepare_handoff.py            evaluation data with hashes
  evaluate_budgets.py           5. weekly budget comparison on validation
  evaluate_weekly.py            5. weekly top-50 comparison from the proposal
  generate_test_predictions.py  6. test period scores
  explain_prediction.py         LightGBM explanation for one request
  display_labels.py             Korean labels for the dashboard
  review_workspace.py           local review status and notes
notebooks/
  baseline_evaluation.ipynb     5. baselines and metrics
  final_evaluation.ipynb        5, 6. model comparison and final test evaluation
docs/                           plan, requirements, data spec and summaries, proposal slides
tests/test_delivery.py          checks on predictions and evaluation data
data/                           not on GitHub
outputs/                        not on GitHub
```

## Deliverables

- Proposal slides: `docs/proposal_slides.pdf`
- Source code and notebooks: `src/`, `notebooks/`
- Final presentation slides, final report and demo video: to be added

## Data and licensing

- NYC 311 data is public (NYC Open Data). The raw and processed files are not stored here;
  the scripts above rebuild them from the source.
- No credentials or personal information are committed. The NYC app token is read from `NYC_APP_TOKEN`.
