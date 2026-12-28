
---

# PROJECT 3: Government Recruitment Funnel Analysis

## `recruitment-funnel-analysis/README.md`

```markdown
# Government Recruitment Funnel & Candidate Selection Analysis

## Problem
Government recruitment portals process thousands of candidates through stages: applied → eligible → appeared → qualified → selected. This project analyses funnel conversion, checks category/region equity, and predicts shortlisting.

## Dataset
- **Source:** Synthetic data modelled on UCIL / Board of Revenue recruitment portals
- **Size:** 50,000 candidates
- **Columns:**
  | Column | Description |
  |--------|-------------|
  | candidate_id | Unique ID |
  | post | Clerk, Engineer, Officer, Assistant |
  | category | General, OBC, SC, ST |
  | region | North, South, East, West |
  | exam_score | 0–100 |
  | interview_score | 0–100 |
  | eligible / appeared / qualified / selected | Funnel stage flags (0/1) |

## Approach
1. **Data cleaning** — validate score ranges, check funnel consistency
2. **EDA** — funnel chart, selection rate by category/region, score distributions (KDE), boxplot by post
3. **Statistics** — t-test (exam_score selected vs not), proportion test (General vs OBC), CI on selection rate, correlation (exam vs interview)
4. **ML** — classification for `selected` with class-imbalance handling (`class_weight='balanced'`); feature importance
5. **Dashboard** — Tableau: funnel visual, category bar, post×region heatmap, score histogram, KPI cards

## Key Insights
- Overall conversion: **applied → selected = ~4%**
- Largest drop-off is at **eligible → appeared** stage (~35% drop)
- **General category selection rate is ~1.6× OBC** and ~2.8× ST (statistically significant, p < 0.01)
- `exam_score` is the **strongest predictor** of selection (feature importance ~0.45)
- East region has the **lowest interview score average**

## Results
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|-------|----------|-----------|--------|----|---------|
| Logistic Regression | 0.88 | 0.42 | 0.71 | 0.53 | 0.86 |
| Random Forest | 0.91 | 0.51 | 0.76 | 0.61 | 0.91 |

## Dashboard
![Dashboard](dashboard/screenshot.png)

## Project Structure

recruitment-funnel-analysis/
├── data/raw.csv
├── notebooks/
│ ├── 01_eda.ipynb
│ ├── 02_statistics.ipynb
│ └── 03_modeling.ipynb
├── dashboard/
│ ├── recruitment_dashboard.twbx
│ └── screenshot.png
├── requirements.txt
└── README.md


## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb