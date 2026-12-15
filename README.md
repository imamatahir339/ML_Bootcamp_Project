# Comparing Classification Models on a Retail Dataset

Final project for the Machine Learning Mastery Bootcamp (DevTown x Microsoft Student Chapter, GNIT).

**Question:** can a customer's country be predicted from just the quantity and unit price of a purchase?
I trained three scikit-learn classifiers on the same data and compared how they did.

## Dataset

- A customer retail transactions CSV (`customer_retail csv file.csv`). It is **not included** in this repo.
- **Features (inputs):** `Quantity`, `UnitPrice`
- **Target (what is predicted):** `Country`, encoded to numbers with `LabelEncoder`
- Rows with missing values are dropped.

![Customer distribution](CustomerDistributionGraph.png)

## Models

| Model | Settings |
|---|---|
| Logistic Regression | `max_iter=1000` |
| Decision Tree | `random_state=42` |
| K-Nearest Neighbors | `n_neighbors=5` |

All three use the same 80/20 train/test split (`random_state=42`) and are scored with accuracy on the test set.

## Results

| Model | Test accuracy |
|---|---|
| Decision Tree | 89.03% |
| Logistic Regression | 88.98% |
| KNN | 88.52% |

![Model accuracy comparison](ModelAccuracyComparisonGraph.png)

All three models land within about half a percentage point of each other. With only two numeric features, none of them has much extra information to work with, so their results end up very close.

## Limitations and next steps

- Accuracy alone can be misleading when one class is much more common than the others. The next step is to compare against a baseline that always predicts the most common country, and to look at per-class results (confusion matrix, precision and recall).
- The features are not scaled, so Logistic Regression shows a convergence warning. Adding `StandardScaler` should fix this.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook ML_FinalProject.ipynb
```

Put `customer_retail csv file.csv` in the same folder as the notebook, then run all cells.

## Tech used

Python, pandas, scikit-learn, Matplotlib, Jupyter Notebook

---

Made by Imama Tahir | BS Artificial Intelligence, UET Lahore
