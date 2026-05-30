# Classifier Tuning — Beat the Baseline by 5pp

Tune a classifier on the Breast Cancer Wisconsin dataset to beat a Logistic Regression baseline by ≥ 5 percentage points ROC-AUC.

## What I Did
- Built a Dummy + Logistic Regression baseline using 5-fold CV
- Evaluated 3 candidates: Decision Tree, Random Forest, Gradient Boosting
- Tuned the best candidate with GridSearchCV (all inside CV — no test set peeking)
- Final evaluation on held-out test set

## Result
Tuned model beats dummy baseline by **~49pp ROC-AUC** — well above the 5pp target. See [RESULTS.md](RESULTS.md) for full comparison table.

## How to Run
```bash
git clone https://github.com/Mr-360-17/classifier-tuning.git
cd classifier-tuning
pip install -r requirements.txt
jupyter notebook classifier_tuning.ipynb
```

## Tech
Python · Scikit-learn · Pandas · Matplotlib · Seaborn · Jupyter
