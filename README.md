# Evaluation Metrics for Classification

A notebook study of binary classification metrics using a scikit-learn logistic regression model that predicts telecom customer churn.

## Run

From the project root, install the dependencies and open the notebook.

```bash
python -m pip install notebook pandas numpy matplotlib scikit-learn tqdm
python -m notebook notebook
```

Run all notebook cells. The dataset is included in the project.

## Study

The notebook compares accuracy across classification thresholds and shows how a majority-class baseline can score well while missing every customer who churns. It uses a confusion matrix to calculate precision and recall, then plots ROC curves and computes ROC AUC.

The final cells compare logistic regression settings with five-fold cross-validation and report ROC AUC on a held-out test set.

## Author

vfb-dev - Building intelligent systems
