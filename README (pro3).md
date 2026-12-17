# Hospital Stay and Readmission Prediction

**Assignment:** SIGAI_M02 — Task 2  
**Models:** Linear Regression and Logistic Regression

## Project overview

This project uses the Diabetes 130-US Hospitals dataset (1999–2008) to explore two supervised-learning tasks:

1. **Regression:** predict `time_in_hospital`.
2. **Classification:** predict a binary readmission label derived from `readmitted`.

The notebook includes dataset inspection, exploratory data analysis, model training, evaluation metrics, plots, and a training-versus-testing comparison.

## Dataset

- **Name:** Diabetes 130-US Hospitals for Years 1999–2008
- **Source:** UCI Machine Learning Repository
- **Dataset page:** https://archive.ics.uci.edu/dataset/296/diabetes+130+us+hospitals+for+years+1999-2008
- **CSV filename:** `diabetic_data.csv`

Download the dataset from UCI and make it available to the notebook. Do not include the dataset in the submission ZIP, as specified in the assignment instructions.

## Features

The seven input features used by both models are:

- `num_lab_procedures`
- `num_procedures`
- `num_medications`
- `number_outpatient`
- `number_emergency`
- `number_inpatient`
- `number_diagnoses`

## Targets and models

### 1. Linear Regression

- **Target:** `time_in_hospital`
- **Purpose:** predict the number of days spent in the hospital.
- **Evaluation:** MAE, MSE, RMSE, and R².
- **Visualizations:** actual-versus-predicted plot and residual plot.

Recorded test-set results from the notebook:

| Metric | Test result |
|---|---:|
| MAE | 1.9251 |
| MSE | 6.3637 |
| RMSE | 2.5226 |
| R² | 0.2689 |

The training and testing metrics were close, indicating similar performance on the two splits. The R² score also shows that the model explains a limited proportion of the variation in hospital stay.

### 2. Logistic Regression

- **Source column:** `readmitted`
- **Binary target created:** `readmission_binary`

The notebook maps the original categories as follows:

| Original value | Binary value |
|---|---:|
| `<30` | 1 |
| `>30` | 0 |
| `NO` | 0 |

The model uses `StandardScaler` and `LogisticRegression` in a scikit-learn pipeline. The notebook evaluates classification using accuracy, precision, recall, F1-score, a classification report, and a confusion matrix.

**Important target limitation:** The UCI dataset's `readmitted` field distinguishes readmission in less than 30 days (`<30`), after 30 days (`>30`), or no readmission (`NO`). It does not identify readmission specifically within one week. Therefore, the binary classification target in this project is a **less-than-30-day readmission proxy**, not an exact one-week readmission label. The assignment's one-week target cannot be directly measured from this column.

## Tools and libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn

## How to run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `Hospital_Prediction.ipynb`.
3. Download `diabetic_data.csv` from the UCI dataset page and upload it to the Colab session, or update the notebook's data-loading cell to match the location where the CSV is stored.
4. Run the notebook cells from top to bottom.
5. To verify reproducibility, restart the runtime and use **Runtime → Run all**.

The notebook uses a fixed random seed (`random_state=42` / `np.random.seed(42)`) for the relevant splitting and reproducibility steps.

## Repository contents

```text
Hospital-Stay-Readmission-Prediction/
├── Hospital_Prediction.ipynb
├── README.md
└── requirements.txt
```

Do not add the dataset to the submission ZIP.

## Conclusion

Linear Regression was used for the numerical hospital-stay target. Logistic Regression was used for a binary readmission proxy derived from the available `readmitted` categories. The notebook reports the models' evaluation results and documents the limitation that the dataset does not provide an exact one-week readmission label.
