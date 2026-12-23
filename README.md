# Potential Customers Prediction: Which Leads Will Convert?

Project for the *Practical Data Science* elective of the MIT Professional Education *Applied AI & Data Science Program* (delivered with Great Learning), 2026.

An EdTech company, ExtraaLearn, receives thousands of leads and wants to know which of them are likely to buy a course, so that its sales team can focus on them. This project finds the factors that drive conversion and builds **decision tree** and **random forest** models to predict it.

## Problem

ExtraaLearn wants to:

1. Find the factors that drive lead conversion.
2. Build a model that predicts whether a lead will convert to a paid customer.
3. Describe the profile of the leads most likely to convert.

Missing a lead who would have converted is the costliest mistake, so the models are compared mainly on their **recall** for the converted leads.

## Data

4,612 leads with 15 columns: age, current occupation, first interaction channel (website or mobile app), profile completion, website visits, time spent on the website, page views per visit, last activity, five acquisition channels (newspaper, magazine, digital media, educational channels and referral) and the target, `status` (converted or not). Overall, 29.9% of the leads converted.

The dataset was provided by the course, so **it is not included in this repository**.

## Method

- **Exploratory analysis** of every variable and of its relationship with conversion, with chi-square tests for the categorical variables.
- **Preprocessing:** missing values, a feature engineering check, outliers, dummy encoding and a stratified 70/30 train-test split.
- **Models:** a default and a tuned Decision Tree, and a baseline and a tuned Random Forest, tuned with `GridSearchCV` on recall with class weights that favor the converters.
- **Interpretation:** the rules of the tuned tree, feature importances, and the workload each model would give the sales team.

## Results

| Model | Test recall | Test precision | Test F1 | Leads flagged | Converters found (of 413) |
|---|---|---|---|---|---|
| Decision Tree (default) | 0.67 | 0.68 | 0.68 | 404 | 276 |
| **Decision Tree (tuned)** | **0.89** | 0.58 | 0.70 | 629 | **367** |
| Random Forest (baseline) | 0.72 | 0.80 | 0.76 | 373 | 299 |
| Random Forest (tuned) | 0.85 | 0.65 | 0.74 | 539 | 351 |

The **tuned Decision Tree** is the final model. It has the highest recall in cross-validation (0.91) and on the test set (0.89), it does not overfit, and its 8 rules are easy for a sales team to apply. The tuned Random Forest is a good alternative when sales capacity is the main limit, since it flags 14% fewer leads.

Key drivers of conversion:

- **First interaction:** website leads convert at 45.6%, mobile app leads at 10.5%.
- **Time on the website:** the most important feature in both models.
- **Profile completion:** 7.5% (low), 18.9% (medium) and 41.8% (high). Website leads with a high profile convert at 66.5%.
- **Last activity:** website activity converts best (38.5%), then email (30.3%) and phone (21.3%).
- The number of website visits and pages per visit has no relationship with conversion, and most acquisition channels make no significant difference.

## Recommendations

The notebook ends with recommendations for ExtraaLearn: how to use the model to prioritize leads, how to improve the mobile app journey, how to encourage profile completion, and the limitations of the analysis.

## How to run

1. Open `Potential_Customers_Prediction.ipynb` in Google Colab or Jupyter.
2. Place `ExtraaLearn.csv` where the notebook can read it and update the path in the data-loading cell.
3. Run the cells from top to bottom. The random forest grid search takes a few minutes.

Main libraries: pandas, NumPy, SciPy, Matplotlib, seaborn and scikit-learn (see `requirements.txt`).

## Repository contents

| File | Description |
|---|---|
| `Potential_Customers_Prediction.ipynb` | Full analysis, models, results and recommendations, with outputs |
| `requirements.txt` | Python libraries used |

## Author

Eric Haas
