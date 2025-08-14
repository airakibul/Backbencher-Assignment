# Backbencher-Assignment

## Installation

1. Clone the Repository

```bash
git clone https://github.com/airakibul/Medical-ChatBot.git
```
2. Open "Backbancher_Assaingment.ipynb" file with google coolab
3. Select runtime T4 GPU to run the cells faster(Optional).
4. Run all


### Google colab link

```bash
https://colab.research.google.com/github/airakibul/Backbencher-Assignment/blob/main/Backbancher_Assaingment.ipynb
```

## Overview

This project implements a text classification pipeline using Logistic Regression. The workflow covers dataset loading, text preprocessing, feature extraction, model training, and evaluation. It also includes visualizations and saves the trained model for reuse. Additionally, it trains an LLM on the same dataset to predict sentiment from a given review.

## Approach

### 1. Data Preparation

- Load dataset into Python.
- Clean text by removing HTML tags, punctuation, numbers, converting to lowercase, and removing stopwords.
- Split data into training (80%) and testing (20%) sets.

### 2. Feature Engineering

- Convert cleaned text into numerical features suitable for machine learning models.

### 3. Model Training

- Train a Logistic Regression classifier on the training set.

### 4. Evaluation

- Calculate Accuracy, Precision, Recall, and F1-score.
- Generate and visualize a confusion matrix.

### 5. Model Saving

- Save the trained model as a .pkl file for deployment or future use.
- The trained LLM model save as folder.

### 6. Optional Extension

- Explore a deep learning-based approach for improved accuracy.

## Tools and Libraries

- Python
- pandas, numpy – data handling and numerical operations
- scikit-learn – model training, evaluation, preprocessing
- matplotlib, seaborn – visualization
- nltk – text preprocessing (stopword removal, tokenization)

## Results

- Model trained with Logistic Regression.
- Achieved performance metrics (Accuracy, Precision, Recall, F1-score) evaluated on the test set.
- Confusion matrix visualization provided for deeper insight.
- LLM trained on the same dataset to predict sentiment from a given review.
