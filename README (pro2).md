# Steel Defect Classification

**Task:** SIGAI_M03 -- Steel Defect Classification

## Project goal

Classify steel plate defects into the seven categories in the UCI Steel
Plates Faults dataset using supervised machine learning.

## 1. Dataset

This project uses the **Steel Plates Faults** dataset from the UCI
Machine Learning Repository (dataset ID 198).

-   1,941 records
-   27 numerical input features
-   7 defect categories:
    -   Pastry
    -   Z_Scratch
    -   K_Scatch
    -   Stains
    -   Dirtiness
    -   Bumps
    -   Other_Faults

The notebook downloads the dataset using the `ucimlrepo` package and
converts the seven one-hot target columns into one defect label.

Dataset page:
https://archive.ics.uci.edu/dataset/198/steel+plates+faults

**Do not include the dataset itself in the submission ZIP**, as
instructed in the assignment.

## 2. Models

The project trains and compares the two required classification models:

1.  Decision Tree Classifier
2.  Random Forest Classifier

Multiple hyperparameter settings are tested for each model. The best
setting is selected using weighted F1-score on the validation set. The
test set is kept separate for final evaluation.

## 3. Preprocessing

The notebook:

-   Checks missing values.
-   Checks duplicate feature rows.
-   Converts the seven target columns into a single class label.
-   Uses stratified training, validation, and test splits.
-   Uses a fixed random seed of `42`.

The split proportions are:

-   60% training
-   20% validation
-   20% testing

Decision Trees and Random Forests do not require feature scaling, so
scaling is not applied.

## 4. Evaluation

The models are evaluated using:

-   Accuracy
-   Weighted precision
-   Weighted recall
-   Weighted F1-score
-   Macro F1-score
-   Classification reports
-   Confusion matrices

Weighted and macro F1-scores are useful alongside accuracy because the
defect classes may not have equal numbers of records.

## 5. Visualizations and feature importance

The notebook creates six exploratory plots:

1.  Defect-class distribution
2.  Feature-correlation heatmap
3.  Histograms of selected features
4.  Boxplots of selected features
5.  Pixel area across defect types
6.  Pixel area versus sum of luminosity

It also displays the most important features for both Decision Tree and
Random Forest.

## 6. How to run in Google Colab

1.  Open Google Colab and create a new Python notebook.
2.  Rename it to `Steel_Defect_Classification.ipynb`.
3.  Copy the project code cells into the notebook in their given order.
4.  Run all cells from top to bottom.
5.  Keep an internet connection available so the UCI dataset can be
    downloaded.
6.  Review the plots, comparison table, classification reports, and
    feature-importance results.

## 7. Project files

The required repository files are:

-   `Steel_Defect_Classification.ipynb` -- notebook containing code,
    visible outputs, and written answers to Q1, Q2, and Q3.
-   `README.md` -- project overview and instructions.
-   `requirements.txt` -- Python dependencies.

When the final notebook cell is run, it also saves:

-   `model_comparison.csv`
-   `feature_importance.csv`

These are additional result files.

## 8. Findings

Write the three findings required by Q3 after running the notebook. Use
the actual class distribution, test-set model scores, and
feature-importance results produced by your run. Do not invent scores or
claim that one model is better before checking the results.

## 9. Reproducibility

The notebook uses the fixed random seed `42`. Run the notebook from top
to bottom in a fresh runtime to reproduce the workflow.
