# ML Final Project — Comparing Classification Models on a Retail Dataset

This was my final project for the Machine Learning Mastery Bootcamp (DevTown x Microsoft Student Chapter - GNIT). The idea was simple: take one dataset and throw three different ML models at it to see how they each perform.

## What's the project about?

I used a customer retail dataset (features: Quantity, UnitPrice, Country) and built three classifiers — Logistic Regression, Decision Tree, and KNN. The goal wasn't just to get good accuracy, but to actually understand *why* each model behaves differently on the same data.

## What I did, step by step

- Loaded and cleaned the dataset using Pandas (handled missing values, encoded categorical columns with LabelEncoder)
- Visualized the customer distribution to understand the data before touching any model
- Trained all three models and evaluated them using accuracy score and confusion matrix
- Plotted a side-by-side accuracy comparison graph

## Results

Honestly, all three models came out pretty close to each other — all hovering around 88-89%. Logistic Regression edged out slightly on top.

| Model | Accuracy |
|---|---|
| Logistic Regression | ~89% |
| Decision Tree | ~88% |
| KNN | ~88% |

The comparison graph is in the repo if you want to see it visually.

## What I actually learned

Going through this project, I got comfortable with the full ML workflow — not just fitting a model and calling it done. Figuring out why the models give similar results on this dataset was the most interesting part honestly.

## Tech used

Python, Pandas, scikit-learn, Matplotlib

---

Made by Imama Tahir | BS Artificial Intelligence, UET Lahore
