# Titanic ANN Workshop

A hands-on machine learning workshop that builds an Artificial Neural Network (ANN) to predict passenger survival on the Titanic dataset.

## Notebooks

| Notebook | Description |
|----------|-------------|
| `Basic_MLP_Titanic.ipynb` | Simple implementation: EDA, preprocessing, model building, evaluation and prediction |
| `Optimal_MLP_Titanic.ipynb` | A cleaner, more optimal version of the same pipeline (coming soon) |

Each notebook has English section titles with short Persian explanations.

## Project Structure

```
Titanic-Ann-Workshop/
├── dataset/
│   └── titanic.csv
├── Basic_MLP_Titanic.ipynb
├── requirements.txt
└── README.md
```

## What the Basic Notebook Covers

- Exploratory data analysis: class balance, missing values, distributions, outliers and correlations
- Preprocessing: imputation, encoding, train-test split and scaling
- A simple ANN with one hidden layer, built with Keras
- Evaluation with a confusion matrix and classification report
- Predictions for new passengers

## Getting Started

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Titanic-Ann-Workshop
   ```
2. (Optional) Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/Scripts/activate   # Git Bash on Windows
   ```
3. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
4. Open the notebook in Jupyter or VS Code and run the cells in order.

> **Note:** The dataset path in the notebook is set to a local folder. Update it to match the location of `dataset/titanic.csv` on your machine.

## Dataset

The Titanic passenger dataset, used to predict the `Survived` column.