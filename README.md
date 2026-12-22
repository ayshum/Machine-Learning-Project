# Phishing website detection (reproduction of Alnemari & Alshammari, 2023)

Ayshum Butt, FA24-BCS-161. AIC354 Machine Learning Fundamentals, Lab Assignment 5.

## How to run
- Google Colab: upload `phishing_reproduction.ipynb` and `Training Dataset.arff`, then Run all. Colab already has the libraries.
- Laptop (Python 3.12): `pip install -r requirements.txt`, put the dataset next to the notebook, run `jupyter notebook`.

The submitted outputs were produced with Python 3.13 and the versions in `requirements.txt`. A full run took about 5 minutes. The ANN is the slow part. Outputs go in `results/`.

## Choices we made (the paper does not say)
- Stratified 80/20 split, 5 seeds (42, 0, 1, 2, 3).
- All 30 features kept in the main experiments. Section 7 tests dropping weak ones.
- ANN: one hidden layer of 100 neurons.
- Precision, recall and F1 use `1` (legitimate) as the positive class. TPR and TNR use `-1` (phishing). This matches the pattern in the paper's Tables 3 and 4.
- Scaler is fitted on training data only.

## Extra check (not in the paper)
Section 8 compares accuracy on test rows that also appear in the training set with accuracy on rows that do not.
