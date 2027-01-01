# Iris Flower Classification

A simple and beginner-friendly Machine Learning project that classifies Iris flowers into three species based on their measurements.

## Project Overview
This project trains a classification model using the classic **Iris dataset** to predict the species of an Iris flower (`Setosa`, `Versicolor`, or `Virginica`). The model was evaluated on a test set of **30 samples** and achieved **100% accuracy**.

## Dataset
The Iris dataset contains 150 flower samples with 4 features:
- Sepal length (cm)
- Sepal width (cm)
- Petal length (cm)
- Petal width (cm)

The target labels are encoded as:
- `0` — Iris Setosa (10 test samples)
- `1` — Iris Versicolor (9 test samples)
- `2` — Iris Virginica (11 test samples)

## Model Results

- **Accuracy:** `1.0` (100%)

### Classification Report
| Class | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **0** | 1.00 | 1.00 | 1.00 | 10 |
| **1** | 1.00 | 1.00 | 1.00 | 9 |
| **2** | 1.00 | 1.00 | 1.00 | 11 |
| **Accuracy** | | | **1.00** | **30** |
| **Macro Avg** | 1.00 | 1.00 | 1.00 | 30 |
| **Weighted Avg** | 1.00 | 1.00 | 1.00 | 30 |

### Confusion Matrix
```text
[[10  0  0]
 [ 0  9  0]
 [ 0  0 11]]
```
All 30 test samples were classified correctly with zero misclassifications.

## Technologies Used
- **Python**
- **Scikit-learn**
- **NumPy** / **Pandas**

## How to Run
1. Clone this repository:
   ```bash
   git clone <your-repository-url>
   ```
2. Install the required libraries:
   ```bash
   pip install scikit-learn pandas numpy
   ```
3. Run the Python script or Jupyter Notebook to train the model and view the classification report and confusion matrix.